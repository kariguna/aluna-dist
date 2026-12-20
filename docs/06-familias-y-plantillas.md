# Familias de modelos y plantillas

Un motor MoE no es genérico: cada familia de modelos tiene su grafo, su router, su rotación y su
tokenizador. Copiar la regla de una a otra da un modelo que **corre y contesta mal**, que es el
peor fallo posible porque no lanza ningún error. Este documento cuenta qué se escribió para cada
una, qué se verificó y qué trampa costó una corrida.

## El criterio: solo se escribe lo que se puede validar aquí

Una familia entra en la lista cuando hay un `.gguf` en este equipo con el que compararla contra
llama.cpp. No antes. La lista `FAMILIAS` promete «lo que el motor abre», y una fila que revienta al
pulsar ⏎ es peor que no ofrecerla.

## Resumen

| Familia | `arch` | Capas | Expertos | Fichero probado | Plantilla |
|---|---|---:|---|---|---|
| gpt-oss | `gptoss` | 36 | 128, top-4 | 120B MXFP4 (60 GB), 20B (12,1 GB) | armonía |
| OLMoE | `olmoe` | 16 | 64, top-8 | 1B-7B-Instruct Q4_K_M (3,9 GB) | `olmoe` |
| Qwen3-MoE | `qwen3moe` | 48 | 128, top-8 | 30B-A3B Q4_K_M (17,3 GB) | ChatML |
| Qwen3.5/3.6-MoE | `qwen35moe` | 40 | 256, top-8 + 1 | 35B-A3B Q4_K_M (21 GB) | ChatML |
| Mixtral | `llama` + expertos | 32 | 8, top-2 | 8x7B-Instruct Q4_K_M (26,5 GB) | `mistral` |
| GLM-4.5 | `glm4moe` | 47 | 128, top-8 + 1 | Air IQ1_M (35 GB) | `glmchat` |
| DeepSeek-V2 | `deepseek2` | 27 | 64, top-6 + 2 | Lite Q4_K_M (10,4 GB) | `deepseek` |
| DeepSeek-V4 | `deepseek4` | 43 | 256, top-6 + 1 (3 capas por hash) | V4-Flash MXFP4 (145,3 GiB) y testigo *tiny* (253 MB) | `deepseek4` |

Los ocho tokens dorados que se usan como referencia en los tests:

| Familia | Prompt | Continuación medida |
|---|---|---|
| gpt-oss-20b | — | `[12650, 3692, 279, 62915, 0, 44257]` |
| OLMoE | `The capital of France is` | `" Paris."` → `[7785, 15, 187]` |
| Qwen3 | `The capital of France is` | `[12095, 13, 576, 6722, 315, 279]` |
| Qwen3.6 | `Once upon a time there was a` | 24 tokens idénticos a llama.cpp |
| Mixtral | ` [INST] What is the capital of France? [/INST]` | `[264, 2990, 369, 349]` |
| GLM-4.5 | — | top-5 en orden, entre 0,06 y 0,17 nats |
| DeepSeek-V2-Lite | chat | `[8913, 13, 185, 185, 549]` |
| DeepSeek-V4 | testigo *tiny*, prompt de 5 tokens | `[40657, 84896, 1015, 7557, 7557, 7557, 7557, 7557]` |

---

## gpt-oss (`gptoss.rs`)

El modelo objetivo del proyecto: 36 capas, 128 expertos, 4 por token, MXFP4.

Lo que hay que saber y no se adivina:

- **Atención con *sinks*** (sumideros): unas posiciones aprendidas que siempre participan y no
  cuentan como tokens.
- **Ventana deslizante en las capas pares** (128 posiciones) y **YARN ×32** para extender el
  contexto. Las impares son completas.
- **Sesgos** en las proyecciones de atención: no todas las familias los llevan.
- **Cabeza de salida de 200.000 candidatos**: se calcula por bloques; en el 20B es el 19 % del
  tiempo del token.

**Verificación.** Con la misma entrada de once tokens, la salida es literalmente la misma:
`analysisWe need to answer:` y los mismos ocho identificadores. A textos largos se compara la
perplejidad: 56,73 frente a 60,12 con 593 tokens y 159,84 frente a 169,84 con 2.719. La diferencia
(−5,6 % y −5,9 %) **no crece con la longitud**; está en el arranque del primer trozo y es un sesgo
del arnés, no una deriva del cálculo.

**Trampa pagada.** Se escribió un kernel MXFP4 propio. Se midió dos veces: **26 % más lento** que
el camino por bloques en el 20B y 6 % en el 120B caliente. Se borró con su prueba. Dos veces
medido peor es deuda, no reserva.

**Plantilla: armonía.** Canales `<|channel|>analysis` y `<|channel|>final`. La primera pieza que
escribe un gpt-oss bien formateado es la marca de canal, no una letra. Con «Hola. ¿Quién eres?»
razona en `analysis` y contesta en `final`.

---

## OLMoE (`modelo.rs`)

El pequeño, 16 capas, 64 expertos, 8 por token. Es el que se usa para no regresionar: rápido de
cargar y de recorrer.

- **El router no renormaliza**: los ocho pesos suman menos de uno. Es la regla contraria a Qwen3 y
  Mixtral, y por eso el mismo código no vale.
- **Los marcadores de su plantilla no son especiales**: `<|user|>`, `<|assistant|>` y `<|system|>`
  no están en el vocabulario; los escribe el BPE como texto. `<|endoftext|>` (50279) es `bos` y
  `eos` a la vez.
- **Es el único que sigue token a token en la perplejidad** (su caché de expertos sí se llena, a
  diferencia de gpt-oss).

**Verificación.** `--texto "The capital of France is" --generar 3` → `" Paris."` y
`[7785, 15, 187]`. Ojo con el test: `--texto " Paris."` a secas da otro texto y su top-1 es 187;
no sirve de referencia.

**Plantilla: `olmoe`.** `<|endoftext|>` + por mensaje `<|papel|>` + salto + texto; el turno del
asistente cierra con el `eos`; el prompt termina en `<|assistant|>` **sin salto**. Con «¿Cuál es la
capital de Francia?» son 21 tokens, los mismos que cuenta llama.cpp.

---

## Qwen3-MoE (`qwen3.rs`)

48 capas, 2048 de oculto, 128 expertos, 8 por token.

Seis reglas leídas de la tarjeta y del código de referencia, ninguna adivinada:

1. **`q_norm`/`k_norm` por cabeza** (128 valores, no 2048) y **antes** de la rotación.
2. **La atención no es cuadrada**: 2048/32 daría 64 y el ancho es 128; la consulta va a 4096 y la
   salida vuelve a 2048. El ancho se lee de `attention.key_length`, no se divide.
3. **GQA 32/4**: ocho consultas por grupo, KV de 512.
4. **RoPE completo, base 1e7**, sin ventana ni YARN.
5. **El router renormaliza** los 8 elegidos: suman uno. OLMoE no; gpt-oss hace softmax solo entre
   los elegidos.
6. **Expertos sin sesgos**, activación SiLU, una sola norma por sub-bloque.

**Verificación.** `[12095, 13, 576, 6722, 315, 279]`, igual que llama.cpp. Y en conversación, con
«Hola. ¿Quién eres?»: 16 tokens de prompt y «¡Hola! Soy Qwen, un modelo de lenguaje de gran tamaño
desarrollado por Alibaba», **las mismas 20 piezas** que `llama-cli`.

**Plantilla: ChatML.** `<|im_start|>papel` + salto, texto, `<|im_end|>` + salto, turno del
asistente abierto. `<|im_end|>` (151645) es el `eos`, así que la generación para sola.

**Trampa medida.** Con el `int8` de serie, el lote multiplica en `f32` y la decodificación cuantiza
la entrada: el peor logit se separa 0,35 nats (el argmax no cambia). Un test de «mismos logits»
falla y parece un bug del kernel. La comparación fina se hace con `ALUNA_SIN_INT8=1`; después se
exige el mismo token con el `int8` puesto.

---

## Qwen3.6-MoE (`qwen35.rs`) — la híbrida

40 capas, 256 expertos, 8 por token más uno compartido. **No es un Qwen3 más grande**: de cada
cuatro capas, tres son **delta net** (atención lineal con estado recurrente) y la cuarta es
atención completa con compuerta.

1. **Qué capas son lineales**: `(capa + 1) % full_attention_interval != 0`. Con 40 capas e
   intervalo 4 salen 30 lineales y 10 completas.
2. **La atención completa no es cuadrada y lleva compuerta**: `attn_q` da 8192 salidas porque cada
   cabeza lleva su consulta **y** su compuerta pegadas (256 + 256); la compuerta pasa por sigmoide
   y multiplica la salida antes de `o`.
3. **Rotación parcial**: 64 de las 256 dimensiones de la cabeza. Girar la cabeza entera da un
   modelo que corre y contesta mal.
4. **El estado recurrente**: por cabeza de valor, una matriz 128 × 128 que se decae y se corrige
   con la regla delta. Vive en el cuerpo, **no** en la caché de claves: hay que ponerlo a cero en
   `reiniciar()` o el texto siguiente arrastra el anterior.
5. **Convolución causal de 4** sobre el `qkv` mezclado, con los tres tokens anteriores como estado.
6. **El experto compartido** se suma con su propia compuerta sigmoide.

**Verificación.** 24 tokens idénticos a llama.cpp con «Once upon a time there was a»; el candidato
más probable coincide en las cuatro pruebas y la diferencia de log-probabilidad es de 0,08 nats de
media (0,14 el peor). Se separa en un empate de puntuación («.» contra «,»), donde el testigo tiene
1,5 puntos entre los dos: no es un fallo de lectura, es que las probabilidades no coinciden bit a
bit.

**Plantilla: ChatML.** `Q5_K` tiene kernel AVX2 desde el 2/12/2026 (2,6× al descuantizar, 8,1× al
multiplicar en `int8`).

---

## Mixtral 8x7B (`mixtral.rs`) — la plana

32 capas, 8 expertos, 2 por token. En el GGUF es `general.architecture = llama` con
`expert_count = 8`: MoE plano, sin experto compartido, sin MLA y sin delta net. Es el contraste de
las otras siete.

- **El router renormaliza**: softmax sobre los ocho, top-2 y `w /= w.sum()`. Se escribió sin
  renormalizar —leyendo un `norm_w = false` que era de otra arquitectura— y **el primer token ya
  salía distinto**. El GGUF no trae `expert_weights_norm`: la única fuente es el código de
  `modeling_mixtral.py`.
- **La rotación es de pares consecutivos**, completa.
- **El ancho del experto está en `feed_forward_length`** (14336); `expert_feed_forward_length` no
  viene en este fichero.
- **El tokenizador es SentencePiece**, no BPE de GPT-2: piezas con puntuación y **sin merges**.
  `add_space_prefix` está en **falso**; suponerlo verdadero cambia el primer token de todos los
  textos. `add_bos_token` está en **verdadero** y el `<s>` va al principio del prompt (nunca dentro
  de `codificar`, que lo metería delante de cada trozo de una conversación).

**Verificación.** Ocho de ocho tokens con el prompt crudo y siete de ocho con `[INST]` (empate a
0,67 nats). Perplejidad **3,78 frente a 3,8011** de `llama-perplexity`: **−0,6 %**, el acuerdo más
fino de las ocho familias.

**Plantilla: `mistral`.** `<s> [INST] … [/INST] …</s>`, con el sistema dentro del primer `[INST]` y
**dos espacios** que la plantilla original pone y se pierden al copiar a ojo.

---

## GLM-4.5-Air (`glm.rs`)

47 capas (la 0 densa), 4096 de oculto, 96 cabezas de 128, 8 de KV, 128 expertos, 8 por token más
uno compartido. Cuantizado `IQ1_M` de bartowski, 35 GB.

Lo que no es como las otras siete:

- **No hay `ffn_norm`**: la norma del bloque denso es `post_attention_norm`, aplicada sobre la
  salida de la atención **ya sumada al residual**.
- **El router lleva sesgo** (`exp_probs_b`) y usa **sigmoide**, no softmax. Y el sesgo **no entra en
  los logits**: se suma después, **solo para elegir**. Los pesos salen de las probabilidades sin
  sesgar. Confundirlo llevó a « Paris» con un 34 % donde el testigo daba un 65 %.
- **El experto compartido se suma sin compuerta.**
- **Rotación parcial NEOX**: 64 de 128, no el intercalado de Mixtral.
- **Los tipos del cuantizado**: IQ1_M, IQ1_S, IQ2_XXS, IQ4_NL y Q2_K. `block_q2_K` guarda escalas y
  cuantos **primero** y `d`/`dmin` al final; con el orden contrario los números salen 454.593 en vez
  de 0,0075, **y sin error**.

**Verificación.** Los cinco candidatos del testigo coinciden en orden, con 0,06-0,17 nats de
diferencia (la misma horquilla que Mixtral). Prefill de 233 tokens: 233,0 s → 59,3-75,8 s.
Decodificación: 1.540 ms/token, 67 % en expertos.

**Plantilla: `glmchat`.** `[gMASK]<sop>` y turnos `<|papel|>`.

> Los GGUF de `ubergarm` (IQ1_KT, IQ2_KL) usan tipos ggml nuevos (139, 144…) que el lector no
> conoce: `token 'token_embd.weight' has invalid ggml type 139`. Los de bartowski y unsloth son
> estándar.

---

## DeepSeek-V2-Lite (`deepseek2.rs`) — la más difícil

27 capas, 2048 de oculto, 64 expertos, 6 por token más 2 compartidos. Lo que la hace distinta es
la **atención MLA** (Multi-head Latent Attention), comprimida:

- `attn_kv_a_mqa` proyecta a **576** = 512 de latente + 64 de `k_rope`. La caché guarda **576
  valores por token y capa**, no `n_kv_heads · (k + v)`: eso es lo que hace barata la caché.
- La rotación va **solo en los 64 últimos** (RoPE parcial, YARN factor 40).
- Para no recorrer `512 × 4096` por cada token cacheado, se usa la **forma absorbida**: `kv_b`
  entra dentro de la consulta una vez por consulta y se multiplica contra el latente; la `v` se
  reconstruye una vez por token al final.
- Capa 0 densa, sin `q_lora`, sin `ffn_gate_inp.bias`, sin routing por grupos, softmax de toda la
  vida y renormalización de los 6.

**Verificación.** `[8913, 13, 185, 185, 549]` y `« Paris.»`. Perplejidad **8,97 frente a 9,1698**
(−2,2 %, el mismo sesgo de arnés que gpt-oss). Prefill de 258 tokens: 44,5 s → 8,6 s (**5,1×**).

**Plantilla: `deepseek`.** `User:` / `Assistant:` con **CRLF**, no `\n`. Un salto de línea normal
cambia el prompt.

---

## DeepSeek-V4 (`deepseek4.rs`) — la de los compresores

43 capas, 4096 de oculto, 64 cabezas de 512, 1 de clave-valor (atención MLA), 256 expertos con 6
por token más uno compartido; las tres primeras capas eligen sus expertos por una tabla
(`tid2eid`), no por router. Fichero probado: el V4-Flash MXFP4 de `antirez` (145,3 GiB, un solo
`.gguf`) y el testigo *tiny* de 253 MB con pesos aleatorios.

Lo que no se adivina:

- **Hyper-connections**: cuatro flujos de estado que se mezclan antes y después de cada bloque; la
  matriz de mezcla sale de 20 pasos de Sinkhorn, y `hc_head` combina los cuatro al final.
- **Atención MLA con dos memorias comprimidas** (HCA, un bloque por cada 128 tokens; CSA, uno por
  cada 4 y solapado, con un índice que elige `top-k` bloques): la caché guarda bloques comprimidos,
  no cada token. La rotación es parcial (64 de 512; base 160000 en las capas con compresor) y la
  amplificación de YaRN se cancela sola.
- **Índice relámpago**: la consulta y las claves del índice llevan un Hadamard ortonormal de 128
  antes de elegir los bloques.
- **Sumideros** por cabeza (como gpt-oss) y **sesgos de router que solo eligen**: `exp_probs_b` se
  suma a las probabilidades para el top-6 y no entra en los pesos, que se normalizan y se escalan
  con el factor del `.gguf`.
- **MoE con `sqrtsoftplus`** (no softmax) y `swiglu_clamp` en la activación; el experto compartido
  se suma sin peso.
- **Tokenizador `joyai-llm`**: números de tres en tres, CJK aislado, signos con espacio opcional y
  saltos detrás.

**Verificación.** Contra el testigo *tiny* (pesos aleatorios: la salida es basura, pero
determinista): las dos prompts tokenizan con los mismos ids, las 8 continuaciones voraces son las
mismas y el top-5 de log-probabilidades del primer paso coincide dentro de **0,004** en las dos.
Con el V4-Flash real: tras la primera versión (34,6 s por token, 212,6 s el prompt de 6 tokens), la
parte densa leída por bloques del `.gguf` deja el paso en **1,0 s** (34,6×) y el prompt en 12,5 s
(17×), con los mismos ids y probabilidades; queda a ~1,15× del paso de llama.cpp.

**Trampa pagada.** La primera versión metía en `Vec<f32>` todas las matrices densas al cargar
(29,2 s por paso de prompt): la familia lee ahora los tramos cuantizados del `.gguf` por bloques,
sin materializarlos.

**Plantilla: `deepseek4`.** `<｜begin▁of▁sentence｜>` de cabecera; turnos `<｜User｜>` y
`<｜Assistant｜>` (son tokens del vocabulario, no texto); `<think>`/`</think>` como tokens, con el
razonamiento de los turnos pasados descartado (`drop_thinking`) y el turno que se contesta abierto
en `<think>`; cada turno del asistente cierra con `<｜end▁of▁sentence｜>`, que es el `eos`. No
declara herramientas (el fichero trae un bloque `<｜DSML｜tool_calls>` que esta plantilla no usa).

---

## Tokenizadores

Hay dos familias de tokenizador y confundirlas estropea todos los textos:

| Tokenizador | Modelos | Trampa |
|---|---|---|
| BPE de GPT-2 (con merges) | gpt-oss, Qwen3, Qwen3.6, GLM | Los prefijos de Qwen (`pre = qwen2`) caen en el patrón de GPT-2 y coinciden con `llama-tokenize` en números y contracciones |
| BPE con `pre = joyai-llm` (con merges) | DeepSeek-V4 | Números de tres en tres, CJK aislado, signos con espacio opcional y saltos detrás |
| SentencePiece (sin merges) | Mixtral, DeepSeek-V2 | Espacios como `▁`, sin troceado previo, fusión por la **puntuación más alta** de la pieza. `add_space_prefix` y `add_bos_token` se leen de la cabecera, no se suponen |

Y una regla que costó un bug: **el `eos` no siempre es especial**. En OLMoE los marcadores de
turno son texto que escribe el BPE; en ChatML `<|im_end|>` sí es un token de control.

## Las ocho plantillas

| Plantilla | Modelo | Cómo se reconoce | Fin de turno |
|---|---|---|---|
| `ninguna` | continuación | el prompt tal cual | el que ponga el usuario |
| `armonia` | gpt-oss | `arch = gptoss` | `<|return|>` / `eos` |
| `chatml` | Qwen3 / 3.6 | `arch = qwen3moe` / `qwen35moe` | `<|im_end|>` (151645) |
| `olmoe` | OLMoE | `arch = olmoe` | `<|endoftext|>` (50279) |
| `mistral` | Mixtral | `arch = llama` con expertos | `</s>` |
| `deepseek` | DeepSeek-V2 | `arch = deepseek2` | `<｜end▁of▁sentence｜>` |
| `deepseek4` | DeepSeek-V4 | `arch = deepseek4` | `<｜end▁of▁sentence｜>` (es el `eos`) |
| `glmchat` | GLM-4.5 | `arch = glm4moe` | `<|end|>` (no hay marca de cierre entre turnos) |

La plantilla se deduce de la arquitectura (`aluna_api::plantilla_de`): contiene «olmoe» → `olmoe`,
«qwen» → `chatml`, «llama» → `mistral`, «glm» → `glmchat`, `deepseek4` exacto → `deepseek4` (V4 no
habla el formato de V2), el resto con «deepseek» → `deepseek`, lo demás → `armonia`, y **sin
arquitectura → `ninguna`** (no se adivina). `--plantilla` la fija a mano.

> **Trampa de mantenimiento:** la lista de plantillas vive en `aluna_api::PLANTILLAS` y se repite en
> `web/chat.html` (el `<option>`) y en el `const USO` de `aluna-interfaces`. Añadir una plantilla
> toca los tres sitios, o el selector y la ayuda mienten.

## Cómo se valida una familia

1. **Leer el grafo** de la tarjeta del modelo, la cabecera del `.gguf` y la especificación de los
   tensores. No se adivina por parecido.
2. **Escribir las operaciones** con una prueba a lápiz y el oráculo de descuantización.
3. **Comparar con llama.cpp**: mismos ids con `--temp 0` y los cinco `top_logprobs` en orden.
4. **Perplejidad** si el texto es largo, con la misma convención y el mismo tamaño de trozo.
5. **Guardar un id dorado** en el test. Un cambio en el grafo lo mueve y el test falla.

La regla de método, para que el port no sea un calco: **primero la operación, después el testigo**.
El código de llama.cpp se abre solo para lo que la cabecera no contesta, y se cierra.

## Lo que no se puede validar aquí todavía

`deepseek41`, `kimi-linear`, `kimi-k31` y `qwen4exp` siguen en el roadmap. La regla es la misma
que cumplió `deepseek4`: una familia **no se escribe a ciegas**; antes de la primera línea hay un
testigo a escala pequeña (un modelo *tiny* convertido a GGUF) y se compara contra él. Con pesos
aleatorios la salida es basura, pero **basura determinista**: si el grafo está bien, es la misma
basura. Escribir el grafo sin poder compararlo es exactamente lo que costó caro con MXFP4.
