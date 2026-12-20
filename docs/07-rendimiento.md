# Rendimiento

> **La frase que hay que llevarse:** Aluna ejecuta modelos que no caben y, en los que caben, va
> **más despacio que llama.cpp**: 1,36× en OLMoE y 2,07× en gpt-oss-20b en la ventana del
> 19/12/2026. En el 120b con su almacén de expertos va **por delante**: 0,34 s por token frente a
> 1,74 s del testigo en esa misma ventana (1,08× cuando el testigo tiene su caché de páginas
> caliente). Cada cifra está medida, con la causa localizada y el camino para mejorarla
> escrito.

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

## 2. La tabla de cierre de la 1.0 (19/12/2026)

Medido en el equipo de desarrollo (Intel Core Ultra 9 275HX de 24 hilos, 31,4 GiB de RAM, NVMe
Micron 2500), con `aluna-motor 0.1.0-rc2` de `main` y llama.cpp build 12849 **en la misma ventana**,
en pares intercalados (se descarta la primera corrida de cada brazo), a 24 hilos y con
`--cache-mb 256`. Se publica la mediana de cada brazo; los ids son los de siempre (24 tokens en
OLMoE, 64 en el 20b, 32 en el 120b) y no se movieron. El detalle y los comandos están en el acta
interna.

| Modelo | Configuración de Aluna | Aluna | llama.cpp CPU | Razón |
|---|---|---:|---:|---:|
| OLMoE-1B-7B Q4_K_M (3,9 GB, cabe) | copia residente | **18,8 ms/token** | 13,82 ms/token | 1,36× |
| gpt-oss-20b MXFP4 (12,1 GB, cabe) | mapa | **89,7 ms/token** | 41,1 ms/token | 2,17× |
| gpt-oss-20b MXFP4 | copia residente | **84,9 ms/token** | 41,1 ms/token | 2,07× |
| Qwen3-30B-A3B Q4_K_M (17,3 GB) | prompt de 49 ids, en proceso vivo | **16,7 ms/token de prompt** | 5,22 (referencia) | 3,2× |
| gpt-oss-120b MXFP4 (59 GiB, no cabe) | almacén + 8 GiB de caché de expertos | **343,3 ms/token** | 1.739,7 ms/token | **5,07× a favor** |

- **OLMoE**: 18,8 ms/token de mediana en 20 corridas (18,3-20,4). El testigo de la misma ventana
  está en su estado rápido (13,82); el criterio de ≤2× se cumple (1,36×) y el absoluto de
  18 ms/token **no** (queda a 0,8 ms; en ventanas anteriores el mismo protocolo dio 16,10 y 18,65).
- **gpt-oss-20b**: 84,9 ms/token con copia residente y 89,7 con mapa, frente a 41,1 del testigo:
  2,07× y 2,17×, **por encima del 2×** por un 3-9 %. El prompt (88 ids) tarda 35,3 ms/token frente
  a 5,97 del testigo. La causa es el paso en `f32` (el techo de multiplicación de este equipo).
- **Qwen3-30B-A3B**: el prompt de 49 ids se pasa a **16,7 ms/token** (mediana de nueve prefills en
  un proceso vivo, 16,0-19,0; el primero, en frío, paga 33,8-94,2). Cumple de sobra los 60 ms/token
  que pedía el objetivo.
- **gpt-oss-120b, que no cabe**: con el almacén de expertos y la caché de 8 GiB hace **343,3
  ms/token** (acierta el 41 % de la caché y sirve 0,42 GB por token), mientras el testigo con
  `mmap` hizo 1.739,7 en esta ventana. El régimen «no cabe» depende de la caché de páginas del
  sistema: en una ventana anterior el testigo iba a 496,9 ms y Aluna a 459,9 (1,08×); hoy el
  testigo leyó del disco (1,5-1,9 s por token) y el almacén gana 5×. Las dos cifras son verdad y
  la ventana decide.
- **Perplejidad y paridad**: el gpt-oss-20b da **41,78** con 1.186 tokens y la misma perplejidad
  que en la medición anterior; sus 64 ids y los 24 de OLMoE salen idénticos en todas las corridas,
  y frente al testigo la familia gpt-oss queda un 5-6 % por debajo (mejor) en perplejidad.

### Las medidas de las fases anteriores (actas de noviembre-diciembre; no repetidas el 19/12)

| Modelo | Fichero | Decodificación | Prompt agrupado | Carga |
|---|---:|---:|---:|---:|
| DeepSeek-V2-Lite Q4_K_M | 9,7 GB | **118 ms/token** | 33-34 ms/token | — |
| Qwen3-30B-A3B Q4_K_M | 17,3 GB | 326 en frío · 87-89 en caliente | 176 ms/token | — |
| Qwen3.6-35B-A3B Q4_K_M | 21 GB | 522 en frío · 321 en caliente | 119 ms/token | 5,4 s |
| Mixtral-8x7B Q4_K_M | 26,5 GB | 1,29-1,36 s/token | 144 ms/token | — |
| GLM-4.5-Air IQ1_M | 35 GB | 1,54 s/token | 344 ms/token | 1,4 s |

La fila del 120b de las actas antiguas (0,46-0,86 s/token) queda sustituida por la de la tabla de
cierre de arriba; las condiciones (almacén + 8 GiB) son las mismas.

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

| Medida (ventana del 19/12/2026 salvo donde se diga) | Aluna | llama.cpp CPU |
|---|---:|---:|
| OLMoE, decodificación | 18,8 ms/token | **13,82 ms/token** |
| OLMoE, prefill (referencia `llama-bench -p 512`) | — | 1,82 ms/token |
| gpt-oss-20b, decodificación | 84,9 ms/token (residente) · 89,7 (mapa) | **41,1 ms/token** |
| gpt-oss-20b, prompt de 88 ids | 35,3 ms/token | 5,97 ms/token (referencia `pp512`) |
| gpt-oss-120b, con almacén y 8 GiB de caché | **343,3 ms/token** | 1.739,7 (hoy, `mmap` sin caché de páginas) · 496,9 en una ventana anterior |
| Mixtral 8x7B, decodificación (acta anterior) | 1,29-1,36 s/token | **847 ms/token** |
| GLM-4.5-Air, decodificación (acta anterior) | 1,54 s/token | **~1,1 s/token** |

La causa está medida y es la misma en todos:

1. **Se descuantiza a `f32`** para multiplicar por la vía de a pie: 8 veces más bytes que un kernel
   cuantizado. La vía por bloques (`bloques.rs`) ya evita materializar la matriz entera, pero la
   multiplicación de la fila sigue en `f32` salvo en los tipos con kernel `int8`.
2. **Se multiplica en `f32`** salvo en los tipos con kernel `int8`. El reparto por hilos ya existe
   (equipo persistente, `--hilos`) y desde rc3 reparte **todo** el equipo: el tamaño del trabajo se
   pide por familia, porque con 256 filas una matriz de 2880 dejaba 12 trozos para 24 hilos y la
   mitad esperaba. Solo eso bajó el 20b de 209 a 164 ms/token, sin mover un id.
3. **La GPU apenas se usa**: solo la última capa de OLMoE, y hay que pedirla con `ALUNA_GPU=1`. Con
   backend completo, llama.cpp gana 4,9× en OLMoE.

Lo que Aluna hace distinto —índice por experto, lectura directa, almacén reordenado, multiplicación
desde bloques, plan medido— no compensa hoy esa diferencia salvo en el modelo grande, donde el
almacén con su caché ya gana al testigo. La paridad con llama.cpp es de **resultado**, no de
velocidad, y la velocidad se gana sin cambiar la aritmética.

### El `.gguf` y el almacén dan textos distintos en OLMoE (y no es un fallo)

Con el mismo modelo y la misma pregunta, las dos formas de servir los expertos multiplican de forma
distinta y la respuesta cambia desde el **primer token**:

| OLMoE-1B-7B Q4_K_M, 24 hilos, 32 tokens | ms/token | primera palabra |
|---|---:|---|
| desde el `.gguf` | **23** | « Each tier is faster than the one before it…» |
| desde un almacén de expertos reordenado | 361 | « The faster the data can be accessed…» |

**No es un error de lectura**: los bytes que sirve el almacén son los mismos. Es que el `.gguf`
multiplica por bloques con el GEMM entero (la entrada se redondea a ocho bits) y la ruta del almacén
descuantiza el experto entero a `f32`; sus últimas cifras no coinciden y el primer token —que está
casi empatado entre « Each» y « The»— cae para un lado o para el otro. Cada vía es reproducible:
corriendo dos veces la misma, da exactamente lo mismo.

En los modelos MXFP4 (gpt-oss) las dos vías usan la misma aritmética, así que **dan el mismo
texto**. Para OLMoE, la vía recomendada es el `.gguf`: el almacén es 16× más lento y además escribe
otra cosa. (Los tiempos de la tabla son de esta comparación, con 32 tokens; los de arriba, con
el protocolo largo de la sección 2.)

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
- **El prompt agrupado es la otra palanca grande** y ya está en siete de las ocho familias (en
  `deepseek4` el prompt va todavía token a token: los compresores encadenan un token con el
  siguiente): 2,3× a 9,7× según el modelo (ver
  [`02-como-funciona.md`](02-como-funciona.md#8-el-prompt-agrupado-prefill)).

---

## 7. ¿Es usable?

Depende del modelo.

| Modelo | Velocidad | Sensación |
|---|---|---|
| DeepSeek-V2-Lite | ~8,5 tok/s | se puede leer mientras escribe |
| OLMoE | ~53 tok/s | conversación |
| gpt-oss-20b | ~11-12 tok/s | se sigue bien |
| Qwen3-30B | ~3 tok/s en frío · ~11 en caliente | hay que esperar la primera respuesta |
| Mixtral / GLM | ~0,7 tok/s | una respuesta de 100 tokens son 2-3 minutos |
| gpt-oss-120b | ~2,9 tok/s (con almacén y caché de 8 GiB) | **no es para chatear**; es para demostrar que cabe |

En palabras: el 120b escribe unas dos palabras por segundo, así que un párrafo de 100 palabras
son cerca de un minuto. No es una herramienta de conversación cómoda; es una forma de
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
