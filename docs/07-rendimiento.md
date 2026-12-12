# Rendimiento

> **La frase que hay que llevarse:** Aluna ejecuta modelos que no caben y, en casi todo, lo hace
> **más despacio que llama.cpp**. En el modelo de 120b con su almacén de expertos ya va **por
> delante** en este equipo: 0,46 s por token frente a 0,50 del testigo. Cada cifra está medida, con
> la causa localizada y el camino para mejorarla escrito.

Todas las cifras de este documento se midieron en el equipo de desarrollo, con el binario de
release, sobre los ficheros que se indican. No son una comparación limpia entre modelos: cambian
con el prompt, la caché, la memoria libre y el estado del disco. Sirven para saber el orden de
magnitud y para que puedas contrastarlas en tu equipo con el laboratorio.

---

## 1. La máquina, y por qué se mide

| Magnitud | Ficha | Medido | Error de la ficha |
|---|---:|---:|---:|
| RAM (DDR5-5600, 2 canales) | 89,6 GB/s | **72,9 GB/s** | −19 % |
| NVMe (Micron 2500 Gen4) secuencial | ~7,1 GB/s | **3,67 GB/s** | −48 % |
| NVMe, lectura aleatoria de 3 MiB | — | **0,67 ms p50** → 4,68 GB/s | — |
| ISA | — | AVX2, **sin AVX-512 ni AMX** | — |
| VRAM (RTX 5070 Laptop) | «8 GB» | **8.151 MiB** (7,96 GiB) | — |
| RAM total | — | **31,4 GiB** | — |
| Procesador | — | 24 hilos | — |

Los nominales se equivocan un 19 % en la RAM y un 48 % en el SSD. Planificar con ellos produce
planes bonitos y falsos. Por eso `aluna-probe` mide en **tu** equipo, y el planificador mide el
coste de lectura **sobre el fichero concreto**, con el patrón real (lecturas dispersas, no
secuenciales).

La VRAM se añadió con una regla: **la capacidad se mide, la velocidad no se promete**. El campo de
velocidad se quedó vacío a propósito, en vez de rellenarlo con los 384 GB/s de la ficha; después se
midió por otra vía: **336 GB/s** de dispositivo a dispositivo, el 87 % del techo nominal y **4,6× la
RAM**. La tarjeta se usa hoy de forma **experimental y opcional** (`ALUNA_GPU=1`): la última capa
de OLMoE se calcula en ella y el token baja un 7 %, con los mismos resultados. El resto sigue en el
procesador.

---

## 2. Decodificación y prompt, por modelo

| Modelo | Fichero | Decodificación | Prompt agrupado | Carga |
|---|---:|---:|---:|---:|
| DeepSeek-V2-Lite Q4_K_M | 9,7 GB | **118 ms/token** | 33-34 ms/token | — |
| OLMoE-1B-7B Q4_K_M | 3,9 GB | **28-29 ms/token** | 11 ms/token | — |
| gpt-oss-20b MXFP4 | 12,1 GB | 235-237 ms/token | 154-165 ms/token | — |
| Qwen3-30B-A3B Q4_K_M | 17,3 GB | 326 en frío · 87-89 en caliente | 176 ms/token | — |
| Qwen3.6-35B-A3B Q4_K_M | 21 GB | 522 en frío · 321 en caliente | 119 ms/token | 5,4 s |
| Mixtral-8x7B Q4_K_M | 26,5 GB | 1,29-1,36 s/token | 144 ms/token | — |
| GLM-4.5-Air IQ1_M | 35 GB | 1,54 s/token | 344 ms/token | 1,4 s |
| gpt-oss-120b MXFP4 | 60 GB | **0,46-0,86 s/token**¹ | 239 ms/token | — |

¹ Con el **almacén de expertos**: 0,86 s sin caché y **0,46 s con 8 GiB de caché de expertos**
(`--cache-expertos-mb 8192`, acierta el 41 %). Por el `.gguf`, sin almacén, 0,58 s. El testigo
llama.cpp hace 0,50 s con el mismo fichero en este equipo.

Dos cosas que sorprenden y tienen explicación:

- **DeepSeek-V2-Lite es el más rápido en decodificación** aunque no es el más pequeño: tiene 2,4
  mil millones de parámetros activos y una caché KV comprimida (MLA) de 576 valores por token y
  capa. Menos bytes por token es menos tiempo.
- **gpt-oss-120b (60 GB) es más rápido que GLM-4.5-Air (35 GB)**: el primero va en MXFP4 (4 bits)
  y el segundo en IQ1_M (1,75 bits), que descuantiza por una vía más lenta. El tamaño del fichero
  no dicta el tiempo; lo dicta cuántos bytes hay que mover y cómo se descuantizan.

---

## 3. ¿Dónde se va el tiempo?

Con gpt-oss-120b, un prompt de 1.186 tokens y caché de 256 MiB, **por token de prompt**:

| Fase | Tiempo | Parte |
|---|---:|---:|
| Traer y descuantizar expertos | 134,7 ms | **77 %** |
| Proyección de salida (cabeza) | 16,8 ms | 10 % |
| Proyecciones q/k/v | 14,5 ms | 8 % |
| Atención | 7,6 ms | 4 % |
| Router | 0,5 ms | 0,3 % |
| **Total** | **174 ms** | |

Con gpt-oss-20b (sin la pared del disco) el reparto es otro: **expertos 57 %**, cabeza de salida
19 % (2,3 GB de `f32` por token, 62,6 ms), q/k/v 11 %, salida 9 %.

En la decodificación del 120b, con la copia de los expertos ya fuera del camino, el reparto queda en
**traer y descuantizar expertos 74 %**, multiplicar 11 %, proyecciones 10 % y cabeza y atención 5 %.
El kernel ya no es la pared: manda el disco.

**La conclusión práctica:** el cuello de botella es leer y descuantizar expertos. Repartir el
trabajo entre más hilos no ayuda: el equipo ya mueve memoria a su velocidad máxima. Solo se arregla
moviendo menos bytes —más memoria, una caché que acierte o una GPU—.

> **Ojo con comparar fases entre corridas.** Las dos cifras de «expertos» (134,7 y 168,1) son de
> corridas distintas y el disco de este equipo mueve el total un 10-20 %. No se restan ni se
> comparan entre sí. Lo que no cambia: un prompt de 239 tokens mueve los 57 GiB del pool entero, y
> con 25 GiB de memoria para 57 GiB de pool no hay forma de leer menos.

---

## 4. Por qué es más lento que llama.cpp

Comparación directa con el mismo fichero:

| | Aluna | llama.cpp CPU | llama.cpp GPU |
|---|---:|---:|---:|
| OLMoE, decodificación | 28-29 ms/token | **18,7 ms/token** | **3,8 ms/token** |
| OLMoE, prefill | — | 443 tok/s | 668 tok/s |
| gpt-oss-20b, decodificación | 235-237 ms/token | **52 ms/token** | — |
| gpt-oss-20b, prompt de 180 tokens | 154-165 ms/token | **10 ms/token** | — |
| gpt-oss-120b, decodificación con almacén | **0,46-0,86 s/token** | 0,50 s (con `mmap`) · 0,93 (sin él) | — |
| Mixtral 8x7B, decodificación | 1,29-1,36 s/token | **847 ms/token** | — |
| GLM-4.5-Air, decodificación | 1,54 s/token | **~1,1 s/token** | — |

La causa está medida y es la misma en todos:

1. **Se descuantiza a `f32`** para multiplicar por la vía de a pie: 8 veces más bytes que un kernel
   cuantizado. La vía por bloques (`bloques.rs`) ya evita materializar la matriz entera, pero la
   multiplicación de la fila sigue en `f32` salvo en los tipos con kernel `int8`.
2. **Se multiplica en `f32`** salvo en los tipos con kernel `int8`. El reparto por hilos ya existe
   (equipo persistente, `--hilos`), pero no borra el coste de mover ocho veces más bytes.
3. **La GPU apenas se usa**: solo la última capa de OLMoE, y hay que pedirla con `ALUNA_GPU=1`. Con
   backend completo, llama.cpp gana 4,9× en OLMoE.

Lo que Aluna hace distinto —índice por experto, lectura directa, almacén reordenado, multiplicación
desde bloques, plan medido— no compensa hoy esa diferencia salvo en el modelo grande, donde el
almacén con su caché ya gana al testigo. La paridad con llama.cpp es de **resultado**, no de
velocidad, y la velocidad se gana sin cambiar la aritmética.

---

## 5. La GPU: lo que se gana y lo que no

Medido con el runtime CUDA que ya había en el equipo, llamado por `ctypes` sin instalar nada:

| Medida | Resultado |
|---|---:|
| VRAM de dispositivo a dispositivo | **336 GB/s** (87 % del nominal de 384) |
| PCIe Gen5 ×8, ida | **27,6-27,9 GB/s** |
| RAM del sistema | 72,9 GB/s |
| Disco | 3,67 GB/s |

La cuenta para gpt-oss-120b: lo que se mueve por token son 68-73 ms sobre 1.244, un **5,8 %**. El
disco es **15× más lento que el PCIe**. Con el **14 % del pool** residente en los 8.151 MiB, el
techo teórico es **165 ms por token (13,2 %)**. Es decir: **la GPU no salva al 120B**. Para los
modelos que caben enteros, sí explica el 4,9× de llama.cpp.

Lo que la rc2 sí trajo, ya medido: el driver de CUDA llamado directamente desde el motor, sin
dependencias nuevas, y la última capa de OLMoE calculada en la tarjeta — 412 MB a 329,9 GB/s, un
**7 % menos** de tiempo por token y los mismos tokens. Va apagado por defecto y sin la variable no
se toca la tarjeta. El backend completo (atención, KV, todas las capas) es lo que falta para que el
resto del modelo se aproveche; con las piezas medidas, bajar de 7 ms por token no se alcanza en
este portátil.

Orden sensato, y es el que está en el roadmap:

1. **Kernels cuantizados en CPU** (los mismos bloques que necesitará el kernel de GPU).
2. **Backend de GPU** (CUDA o `wgpu`) para las densas, la atención y el KV.
3. **Reparto de tres niveles** con migración de expertos.

El detalle de la decisión está en el diario de ingeniería del proyecto, que no se distribuye con
estas guías.

---

## 6. El disco, que es la pared

- **El pool de gpt-oss-120b son 57 GiB.** Por token se leen **1,9 GB** de expertos. Con 25 GiB de
  RAM no hay caché que lo cubra: el «conjunto de trabajo» es mayor que la memoria.
- **La caché de expertos, por debajo del conjunto de trabajo, acierta cero.** No es un fallo; es
  una cuenta que se puede hacer antes de comprar RAM (con Qwen3.6: 3.840 MiB de conjunto de trabajo
  y 256 MiB de caché → cero aciertos). Con 8 GiB en el 120b acierta el 41 %, y sube al 56 % en
  respuestas largas; con más de 8 GiB en un equipo de 32 GB empeora, porque el sistema empieza a
  recortar páginas del modelo.
- **La lectura se solapa con la cuenta.** El motor lee el experto siguiente mientras multiplica el
  actual: −31,5 % en el token. Y los expertos ya no se copian a un búfer intermedio: −42 %.
- **El almacén reordenado sí compensa** en el modelo grande: expertos contiguos, una lectura por
  experto en vez de tres o seis. De 1,5 s por token a 0,86 s, y a 0,46 s con la caché de 8 GiB;
  misma continuación, token a token.
- **El prompt agrupado es la otra palanca grande** y ya está en las siete familias: 2,3× a 9,7×
  según el modelo (ver [`02-como-funciona.md`](02-como-funciona.md#8-el-prompt-agrupado-prefill)).

---

## 7. ¿Es usable?

Depende del modelo.

| Modelo | Velocidad | Sensación |
|---|---|---|
| DeepSeek-V2-Lite | ~8,5 tok/s | se puede leer mientras escribe |
| OLMoE | ~35 tok/s | conversación |
| gpt-oss-20b | ~4 tok/s | lento pero se sigue |
| Qwen3-30B | ~3 tok/s en frío · ~11 en caliente | hay que esperar la primera respuesta |
| Mixtral / GLM | ~0,7 tok/s | una respuesta de 100 tokens son 2-3 minutos |
| gpt-oss-120b | ~1,2-2,2 tok/s | **no es para chatear**; es para demostrar que cabe |

En palabras: el 120b escribe entre 0,9 y 1,7 palabras por segundo, así que un párrafo de 100
palabras son uno o dos minutos. No es una herramienta de conversación cómoda; es una forma de
ejecutar en casa un modelo que de otra forma no arranca, y un banco de pruebas para entender dónde
se va el tiempo. OLMoE y el 20b sí se usan a diario.

---

## 8. Cómo se reproduce una medida

```bash
# El equipo, medido (no la ficha)
aluna.exe equipo

# El modelo y su plan
aluna.exe modelo modelo.gguf
aluna.exe plan modelo.gguf --con-vram

# Una medida de verdad, con el perfil por fases
aluna-motor modelo.gguf --texto "The capital of France is" \
            --generar 8 --perfilar --cache-mb 256
```

En la web, el **laboratorio** enseña las mismas cifras por turno: ms/token, fases, ruta de
expertos y caché. La regla es la misma en los dos sitios: **un número sin su contexto no se usa**.
