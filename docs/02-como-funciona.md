# Cómo funciona

Este documento explica el recorrido completo de una palabra, desde que la escribes hasta que
aparece la siguiente. No hace falta saber de modelos de lenguaje: cada palabra técnica se define
la primera vez que aparece. Al final hay un glosario y un mapa de dónde vive cada cosa en el
código.

---

## 1. Un token no es una palabra

El modelo no lee letras ni palabras: lee **tokens**, que son trozos de texto. «Hola» es un token;
«extraordinariamente» pueden ser tres o cuatro; un espacio con la palabra siguiente, otro. La
frase «The capital of France is» son cinco tokens.

Se genera **de uno en uno**: para decidir el siguiente token, el modelo mira todos los anteriores.
Por eso la velocidad se mide en **milisegundos por token** (o tokens por segundo), y por eso el
primer token de una respuesta tarda más que los siguientes: hay que leer el prompt entero antes de
escribir nada. A esa primera pasada se la llama **prefill**; a las siguientes, **decodificación**.

En español, una palabra son aproximadamente 1,3 tokens. En estos documentos se usa **0,75 palabras
por token** al convertir, para no prometer de más.

---

## 2. Qué es un experto y qué es un MoE

Un modelo **denso** usa todos sus parámetros para cada token. Uno de 70.000 millones tiene que
recorrer 70.000 millones de números cada vez, aunque la frase sea «hola».

Un modelo **MoE** está dividido en grupos de parámetros llamados **expertos**. Para cada token, un
mecanismo pequeño —el **router**— puntúa a todos los expertos y elige los `k` mejores. Solo esos
se multiplican; el resto no se toca.

| Modelo | Expertos por capa | Usa por token | Compartido |
|---|---:|---:|---|
| gpt-oss-120b | 128 | 4 | no |
| OLMoE-1B-7B | 64 | 8 | no |
| Qwen3-30B-A3B | 128 | 8 | no |
| Qwen3.6-35B-A3B | 256 | 8 | sí, uno |
| Mixtral-8x7B | 8 | 2 | no |
| GLM-4.5-Air | 128 | 8 | sí, uno |
| DeepSeek-V2-Lite | 64 | 6 | sí, dos |
| DeepSeek-V4-Flash | 256 | 6 | sí, uno |

El router no es igual en todas las familias, y esa es una de las trampas del proyecto: unos
renormalizan los pesos elegidos para que sumen uno, otros no; GLM elige con sigmoide y un sesgo
que **solo** se usa para seleccionar; gpt-oss hace softmax **solo entre los elegidos**. Copiar la
regla de una familia a otra da un modelo que corre y contesta mal.

**La consecuencia que hace posible Aluna:** si por token solo se usan 4 de 128 expertos, los otros
124 pueden quedarse en el disco. El modelo deja de tener que caber entero en memoria.

---

## 3. Cuantización y GGUF

Los números de un modelo se guardan normalmente con 32 bits. La **cuantización** los guarda con
menos precisión —4 bits, 5, 8—, como pasar una foto en bruto a JPEG: el fichero pesa mucho menos y
el resultado casi no cambia. `Q4_K_M`, `Q5_K`, `Q6_K` o `MXFP4` son formatos concretos.

Un modelo de 7.000 millones en 16 bits pesa ~14 GB; en 4 bits, ~4 GB. Cuanto más se comprime,
menos memoria y disco pide y algo peor responde.

El fichero es un **GGUF**: una cabecera con metadatos (arquitectura, capas, expertos, formas de
cada tensor, tipo de cuantización, tokenizador, plantilla de chat) y detrás los pesos. Aluna lee
la cabecera y construye un **índice**: para cada experto, en qué posición del fichero empieza y
cuánto ocupa. Un experto no es un tensor con nombre: es una rebanada del eje exterior de tres
tensores (`ffn_gate_exps`, `ffn_up_exps`, `ffn_down_exps`), más sesgos si los lleva. Por eso el
índice guarda **tres trozos por experto**, no uno.

Aluna descuantiza a mano, contra la especificación, `Q4_0`, `Q4_K`, `Q5_0`, `Q5_K`, `Q6_K`,
`Q8_0`, `Q2_K`, `IQ1_S`, `IQ1_M`, `IQ2_XXS`, `IQ3_S`, `IQ4_NL` y `MXFP4`. No todos los ficheros
usan todos; el tipo se lee de la cabecera y se comprueba con el oráculo.

---

## 4. Leer por expertos, no por ficheros

El modelo es un fichero de decenas de gigabytes. Hay que poder leer «el experto 47 de la capa 12»
sin leer lo de en medio. Eso son dos piezas:

- **El índice** (`aluna-index`), formato 4: cada span es `(trozo, offset, largo)` y la cabecera
  lleva el tamaño de cada fichero de datos. También entiende un **modelo partido** en varios
  `.gguf`: cada tensor recuerda en qué trozo vive.
- **La lectura directa** (`aluna-store`), con `FILE_FLAG_NO_BUFFERING`: el sistema operativo no
  hace de intermediario ni mete la lectura en su caché de páginas. Sin eso se mide la caché del
  sistema, no el disco.

Lo que se aprendió midiendo: **leer un trozo pequeño tiene un coste fijo que domina**, así que
leer grande es más barato que leer muchas veces pequeño. Y reordenar el fichero «a ojo» no
compensa: la mejora del 67 % que se midió al principio era la caché del disco, no el formato. Con
el disco asentado, era incluso un poco más lento.

Lo que sí compensa, para el modelo grande, es un **almacén reordenado**: un fichero nuevo con los
trozos de cada experto contiguos, escrito por `aluna-repack`. Así se hace **una lectura por
experto** en vez de tres o seis. Medido con gpt-oss-120b y un prompt de 239 tokens: **70,0 s →
57,1 s**. El almacén de gpt-oss ocupa 56,9 GiB; el `.gguf` original no se toca.

---

## 5. Los cuatro niveles de memoria

| Nivel | Tamaño en el equipo de desarrollo | Velocidad medida | Qué se pone ahí |
|---|---:|---:|---|
| VRAM (RTX 5070 Laptop) | 8.151 MiB | 336 GB/s | nada, todavía: no hay backend de GPU |
| RAM (DDR5-5600, 2 canales) | 31,4 GiB | 72,9 GB/s | densas, caché de expertos, KV |
| SSD (NVMe Gen4) | lo que haya | 3,67 GB/s | el `.gguf` y el almacén |
| Disco lento / red | — | — | no se usa |

La distancia entre niveles es el problema entero: la VRAM es **4,6 veces** más rápida que la RAM,
y el disco es **15 veces más lento** que el PCIe. Por eso el reparto importa y por eso el plan se
mide en el equipo donde se va a ejecutar, no en una tabla.

El **planificador** (`aluna-planner`) calcula qué cabe en cada nivel y cuánto se tardará por
palabra. Su número clave —lo que cuesta leer del disco— no lo toma de una ficha: lo mide sobre el
fichero concreto, en el disco concreto, con el patrón de acceso real (lecturas dispersas de unos
pocos MiB, no secuenciales). Da una **horquilla**, no un número: el disco de una máquina varía un
5-10 % entre pasadas, y enseñar un número único sería más bonito y sería mentira.

---

## 6. Recorrer una capa

Un modelo es una pila de capas iguales (36 en gpt-oss, 16 en OLMoE, 48 en Qwen3, 40 en Qwen3.6…).
Cada capa hace lo mismo, con sus variantes:

```mermaid
flowchart TB
    X[entrada de la capa] --> N1[norma]
    N1 --> A[atención: cada token mira los anteriores]
    A --> R[suma residual]
    R --> N2[norma]
    N2 --> RT[router: puntúa los expertos y elige k]
    RT --> EX[expertos elegidos: leer del disco, descuantizar, multiplicar]
    EX --> S[suma ponderada de los expertos]
    S --> R2[suma residual]
    R2 --> OUT[siguiente capa]
```

Y después de la última capa:

```mermaid
flowchart LR
    L[última capa] --> N[out_norm] --> H[cabeza: una probabilidad por token del vocabulario] --> M[muestreo] --> T[siguiente token]
```

La **cabeza** es la parte que convierte el vector en probabilidades para todo el vocabulario:
200.000 candidatos en gpt-oss, 2,3 GB de `f32` por token si se materializa. Por eso también va por
bloques y tiene su propia fase en el perfil: en gpt-oss-20b es el **19 %** del tiempo.

La **atención** es la parte donde cada token «mira» los anteriores. Se calcula por bloques de 32
consultas, con las puntuaciones bit a bit iguales que a pie: bajó de 18,8 a 7,6 ms por token y sigue
siendo barata mientras el 77 % del tiempo sea leer expertos.

---

## 7. Multiplicar sin descuantizar

La forma obvia de multiplicar un experto es: leer sus bytes, convertirlos a `f32`, multiplicar. La
forma de Aluna (`bloques.rs`, `mapa.rs`) es multiplicar **desde los bloques cuantizados**: se
descuantiza un bloque de filas, se multiplica por todos los tokens que lo necesitan, y se tira. No
hay matriz `f32` que guardar.

Medido en OLMoE: la fase de multiplicar pasa de **434 a 29 ms/token**. Y como no hay matriz que
guardar, la caché de expertos de gpt-oss deja de llenarse: no hay nada que cachear. Eso explica
que el laboratorio diga «sin accesos» en vez de un 0 % engañoso.

El camino tiene dos variantes y las dos se miden:

- **`f32` exacto**, para comparar con la referencia bit a bit.
- **`int8`**, que cuantiza la entrada de la matriz para multiplicar más rápido. Introduce una
  diferencia de centésimas de nat; el token elegido no cambia, pero un test que exija `1e-4`
  falla. Las comparaciones finas se hacen con `ALUNA_SIN_INT8=1`, y después se exige que con el
  `int8` de serie el token siga siendo el mismo.

---

## 8. El prompt agrupado (prefill)

Si el prompt tiene 1.186 tokens, hacerlo token a token significa leer **1.186 veces** las mismas
matrices. El prefill agrupado lo hace **capa a capa**: por capa, la norma, las proyecciones y la
atención de todos los tokens de una vez, y las matrices se leen una sola vez para todos.

Lo que se gana, medido:

| Modelo | Prompt | Antes | Ahora | Ganancia |
|---|---:|---:|---:|---:|
| Qwen3-30B | 182 tokens | 127,6 s | 32,1 s | 4,0× |
| Mixtral-8x7B | 133 tokens | ~186 s | 19,2 s | 9,7× |
| DeepSeek-V2-Lite | 258 tokens | 44,5 s | 8,6 s | 5,1× |
| GLM-4.5-Air | 233 tokens | 233,0 s | 59,3-75,8 s | ~3,5× |
| Qwen3.6-35B | 182 tokens | 215,3 ms/token | 119,2 ms/token | 1,8× |
| OLMoE | 130 tokens | 25 ms/token | 11 ms/token | 2,3× |

La ganancia crece con el prompt, que es justo el caso del chat. **La excepción deliberada** es
Qwen3.5/3.6: tres de cada cuatro capas son *delta net* recursivo, donde el estado del token anterior
es la entrada del siguiente y no hay nada que agrupar; allí se agrupa solo lo que se puede —norma,
`qkv` y `o` de todos los tokens— y el MoE va token a token, que además es el 79 % del coste.

---

## 9. La caché y el acantilado

Si el router pide siempre los mismos expertos, guardarlos en memoria ahorra lecturas
(`aluna-cache`). Pero hay un umbral: **por debajo de cierto tamaño, la caché acierta exactamente
cero**. No es un fallo. Un token necesita tantos expertos que la caché se llena y se vacía antes
del token siguiente; el «conjunto de trabajo» es mayor que la caché.

Se calcula y se avisa. Con gpt-oss-120b el pool son 57 GiB y por token se leen **1,9 GB** de
expertos: con 25 GiB de memoria no hay forma de leer menos sin más memoria, un disco más rápido o
una GPU. Con Qwen3.6 el conjunto de trabajo son 3.840 MiB y la caché de 256 MiB acierta cero. La
caché no es una varita: es una cuenta que se puede hacer antes de comprar RAM.

---

## 10. Conversar no es continuar texto

Un motor que solo continúa texto no conversa: si le dices «Hola», sigue el documento. Hacen falta
dos cosas.

**Muestreo.** En vez de elegir siempre la palabra más probable —que da respuestas planas y
repetitivas—, se elige con azar controlado: temperatura (cuánto), `top-p` y `top-k` (entre cuántos
candidatos), penalización (evitar repetirse) y semilla (para repetir la misma tirada). Con
temperatura 0 el resultado es exactamente el greedy de siempre, y eso se comprobó token a token.

**Plantilla de conversación.** Cada modelo se entrenó con un formato concreto, y hay que hablarle
en ese formato o contesta algo que parece una respuesta y no lo es. Aluna escribe ocho:

| Plantilla | Modelo | Forma |
|---|---|---|
| `ninguna` | continuación de texto | el prompt tal cual |
| `armonia` | gpt-oss | canales `<|channel|>analysis` / `final` |
| `chatml` | Qwen3 y Qwen3.6 | `<|im_start|>papel` … `<|im_end|>` |
| `olmoe` | OLMoE-Instruct | `<|user|>`, `<|assistant|>` como texto |
| `mistral` | Mixtral | `<s> [INST] … [/INST] …</s>` |
| `deepseek` | DeepSeek-V2 | `User:` / `Assistant:` con CRLF |
| `glmchat` | GLM-4.5 | `[gMASK]<sop>` y turnos `<|papel|>` |
| `deepseek4` | DeepSeek-V4 | `<｜User｜>` / `<｜Assistant｜>` con `<think>` |

La plantilla se deduce de la arquitectura del fichero (`aluna_api::plantilla_de`) y se puede fijar
a mano con `--plantilla`.

---

## 11. Herramientas: el modelo pide, el daemon ejecuta

El motor **no ejecuta nada**, a propósito. Declara las herramientas, el modelo las pide —en
`<tool_call>` o en el canal que use su plantilla—, el turno termina en «llamada» y la petición
viaja por el protocolo. Quien ejecuta es el daemon (`aluna-daemon/src/bucle.rs`), con:

- un **registro**: `listar`, `leer_fichero`, `buscar`, `escribir_fichero`, `aplicar_parche`,
  `crear_carpeta`;
- una **jaula**: solo se toca la carpeta del espacio;
- una **política**: `solo-lectura` de fábrica, `preguntar` (lo que escribe espera a una persona con
  plazo) y `libre`.

Medido con Qwen3-30B: «crea resumen.txt con hola desde aluna» → permiso → **16 bytes en disco**.
Lo que falta son las pantallas que aprueban y que enseñan los pasos, que son de la fase de
interfaz.

---

## 12. El viaje completo de un turno

```mermaid
sequenceDiagram
    participant U as Tú (web)
    participant D as aluna-daemon
    participant M as aluna-motor
    participant B as SQLite
    participant S as Disco
    U->>D: POST /orden {conversar, texto}
    D->>B: guarda tu mensaje
    D->>M: orden conversar (socket local)
    M->>S: lee cabecera e índice (una vez)
    M->>S: prefill: pesos por capa, expertos del prompt
    M-->>D: eventos: token, medida, fin
    D->>B: guarda la respuesta
    D-->>U: eventos por /eventos (SSE)
```

Un turno deja tres cosas: la respuesta, las **medidas** (ms/token, fases, ruta de expertos, caché)
y el estado del espacio. Las medidas se ven en el laboratorio; la respuesta, en el chat; el
espacio, en la cabecera.

---

## Glosario

- **Token**: trozo de texto. Los modelos leen y escriben tokens, no letras.
- **MoE**: modelo dividido en expertos; cada token usa unos pocos.
- **Experto**: subconjunto de parámetros especializado; el router decide cuáles entran.
- **Router**: el mecanismo que elige los expertos de cada token.
- **Capa**: una etapa del modelo; se pasa por todas, en orden.
- **Atención**: el mecanismo con el que cada token mira los anteriores.
- **KV**: lo que la atención guarda de los tokens anteriores para no recalcularlos.
- **Prefill**: la primera pasada, la que lee el prompt. **Decodificación**: las siguientes.
- **Cuantización**: guardar los números con menos precisión para que el fichero pese menos.
- **GGUF**: el formato de fichero: cabecera con metadatos y pesos cuantizados.
- **Descuantizar**: convertir un bloque cuantizado a números `f32` para multiplicar.
- **RAM / VRAM / SSD**: memoria principal, memoria de la gráfica y disco. De rápida y escasa a
  lenta y grande.
- **MiB / GiB**: 1024² y 1024³ bytes, para memoria. **MB / GB**: 1000² y 1000³, para discos y
  ficheros.
- **ms/token**: milisegundos por token. 1.000 ms = 1 segundo.
