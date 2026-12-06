<p align="center">
  <img src="images/aluna-banner.svg" alt="Aluna — motor MoE en Rust" width="520">
</p>

# Aluna

**Un motor de inferencia en Rust que ejecuta modelos MoE grandes en un PC normal, leyendo del
disco solo los expertos que cada token necesita.**

`v0.1.0-rc1` · Windows 10/11 x64 · desarrollo avanzado · `PolyForm Noncommercial 1.0.0`

Aluna no es un chat más: es el motor y la aplicación que lo rodea. Abre un `.gguf` de decenas de
gigabytes, recorre sus capas, elige los expertos para cada palabra y escribe la siguiente. La web
local sirve para conversar, mirar el motor por dentro y descargar modelos. Todo ocurre en tu
equipo: no hay cuenta, no hay nube y no hay telemetría.

> **Lo que se ha demostrado:** que un modelo de 120.000 millones de parámetros (60 GB) se puede
> ejecutar en un portátil con 32 GB de RAM a partir de un `.gguf`, con la misma salida que
**Lo que falta:** ser rápido. Hoy es más lento que llama.cpp y mejorarlo es el primer punto
del roadmap.

> **El nombre.** *Aluna* es una palabra **kogui**: el pensamiento, el lugar donde todo existe antes
> de tomar forma. Se toma prestada con respeto y sin ningún vínculo con el pueblo que la usa.
> [De dónde viene →](docs/12-el-nombre.md)

**Este repositorio es el de distribución.** Reúne las releases y la documentación del proyecto. El
código fuente no es público. La ficha con capturas e historia está en
[kariguna.com/apps/aluna](https://kariguna.com/apps/aluna/).

---

## Estado en una línea

El motor recorre **siete familias** de modelos MoE, conversa con siete plantillas de chat, mide
cada turno y tiene una **web local** con chat, espacios, un laboratorio y un gestor de modelos. La
jerarquía completa SSD → RAM → VRAM todavía no está en marcha: los expertos se leen del fichero y
se guardan en una caché de memoria. La GPU se mide, pero no se usa para calcular.

| | |
|---|---|
| Versión | `0.1.0-rc1` (candidata; no hay estable todavía) |
| Plataforma del paquete | Windows 10 1803+ / Windows 11, x64 |
| Interfaz | web local en `http://127.0.0.1:8090/` (la consola existe con `--consola`) |
| Modelos | `.gguf` MoE: gpt-oss, OLMoE, Qwen3-MoE, Qwen3.5/3.6-MoE, Mixtral, GLM-4.5-Air, DeepSeek-V2-Lite |
| Pruebas | 584 pruebas automatizadas (las pesadas, con `--ignored`) |
| Dependencias de ejecución | ninguna: ni Visual C++, ni CUDA, ni Python |
| Licencia | `PolyForm Noncommercial 1.0.0`: gratis para uso no comercial; el uso comercial, con licencia aparte |

---

## Descargar y abrir (Windows)

1. Descarga `aluna-0.1.0-rc1-win-x64.zip` de la página de **Releases** de este repositorio. El
   mismo paquete y su suma de comprobación están en
   [`releases/v0.1.0-rc1/`](releases/v0.1.0-rc1/).
2. Clic derecho en el `.zip` → **Propiedades** → **Desbloquear**, y descomprímelo donde quieras
   (`C:\aluna` vale).
3. Doble clic en **`aluna-interfaces.exe`**. Imprime la dirección y sirve la web:

   ```
   aluna-interfaces: web en http://127.0.0.1:8090/
   ```

4. Abre esa dirección. Sin modelos, el botón **Modelos** lleva a `/modelos`, donde se elige la
   carpeta y se descarga el que quieras (gpt-oss-20b son 12 GB; gpt-oss-120b, 60 GB).

Si Windows avisa de que el programa no está firmado: **Más información → Ejecutar de todas
formas**. Es normal en un binario sin firma de código; el `LEEME.txt` del paquete lo explica y el
`SHA256SUMS.txt` permite comprobar la descarga.

> **Los modelos no viajan en el paquete.** Pesan entre 2 y 70 GB, tienen su propia licencia y se
> descargan desde la app, con reanudación, a la carpeta que elijas.

Los detalles de instalación, configuración y desinstalación están en
[`docs/03-instalacion-y-primeros-pasos.md`](docs/03-instalacion-y-primeros-pasos.md).

---

## Qué hace hoy

- **Conversar.** Chat con historial guardado en SQLite, agrupado por hoy, ayer y anteriores.
  Editar un turno descarta lo que vino después; exportar a Markdown con un botón.
- **Espacios.** Un espacio es un nombre y una carpeta. Cada espacio tiene sus conversaciones y
  su carpeta de trabajo; cambiar de espacio cambia la lista, no la conversación abierta.
- **Siete familias de modelos**, validadas contra `llama.cpp`: mismos tokens, o la misma perplejidad (la
  diferencia es del arnés, no del cálculo). Ver la tabla más abajo.
- **Medir.** El laboratorio enseña, por turno, los ms/token, en qué se fue el tiempo (leer
  expertos, multiplicar, atención, cabeza), la ruta de expertos del token y el plan de reparto.
- **Gestionar modelos.** Catálogo de Hugging Face, búsqueda, ficha antes de descargar, descargas
  reanudables y en paralelo, borrado con confirmación, varias carpetas de modelos.
- **Escribir con el modelo.** Una mesa de texto con documento, título y versiones: se le pide algo
  y la respuesta se aplica al documento, no a un chat.
- **Herramientas.** El modelo puede pedir `listar`, `leer_fichero`, `buscar`, `escribir_fichero`,
  `aplicar_parche` y `crear_carpeta`. Las ejecuta el daemon dentro de la carpeta del espacio y con
  una política (`solo-lectura` de fábrica, `preguntar`, `libre`).
- **Ayuda dentro de la app.** `F1` o `?` convierten la pantalla en un mapa: cada zona se puede
  inspeccionar sin actuar.

Lo que **no** hace, con la misma claridad, está en [`docs/01-que-es-aluna.md`](docs/01-que-es-aluna.md#lo-que-no-hace).

Las capturas de cada pantalla están en la ficha de
[kariguna.com/apps/aluna](https://kariguna.com/apps/aluna/), para no duplicarlas aquí.

---

## Cómo funciona, en cinco líneas

1. **Un modelo MoE** está dividido en *expertos*. Para cada token, un *router* elige unos pocos
   (4 de 128, 8 de 256…) y los demás no se tocan. Por eso el modelo puede ser enorme sin que cada
   palabra cueste recorrerlo entero.
2. **Un `.gguf`** es un fichero con una cabecera (capas, expertos, formas, tipos) y los pesos
   cuantizados. Aluna construye un **índice por experto** para leer «el experto 47 de la capa 12»
   sin leer lo de en medio, con I/O directo (`FILE_FLAG_NO_BUFFERING`).
3. **El motor** recorre las capas: norma, atención, router, expertos y suma residual. Los expertos
   se multiplican **desde sus bloques cuantizados**, sin materializarlos en `f32` (`bloques.rs`).
4. **El prompt se agrupa por capas**: las matrices se leen una vez para todos los tokens del
   prompt, no una vez por token. Es lo que hace usable un prompt largo.
5. **El daemon** pone alrededor el chat, la base SQLite, las carpetas, las descargas y la web. El
   motor y la interfaz hablan por un protocolo de eventos y órdenes, una línea JSON por mensaje.

La explicación larga, sin jerga y con las decisiones, está en
[`docs/02-como-funciona.md`](docs/02-como-funciona.md). La arquitectura por crates, en
[`docs/05-arquitectura.md`](docs/05-arquitectura.md).

---

## Rendimiento medido (y qué significa)

Todo lo de esta tabla se midió en el equipo de desarrollo: Windows 11, 24 hilos, **31,4 GiB de
RAM**, NVMe de **3,67 GB/s** medidos y una RTX 5070 Laptop de 8 GB (que no se usa para calcular).
El disco real es la pared: la RAM nominal daba un 19 % menos de lo que decía la ficha y el SSD un
48 % menos.

| Modelo | Fichero | Decodificación | Prompt (agrupado) |
|---|---:|---:|---:|
| DeepSeek-V2-Lite Q4_K_M | 9,7 GB | **118 ms/token** | 33-34 ms/token |
| OLMoE-1B-7B Q4_K_M | 3,9 GB | 28-29 ms/token | 11 ms/token |
| gpt-oss-20b MXFP4 | 12,1 GB | 235-237 ms/token | 154-165 ms/token |
| Qwen3-30B-A3B Q4_K_M | 17,3 GB | 326 ms/token en frío · 87-89 en caliente | 176 ms/token |
| Qwen3.6-35B-A3B Q4_K_M | 21 GB | 522 en frío · 321 en caliente | 119 ms/token |
| Mixtral-8x7B Q4_K_M | 26,5 GB | 1,29-1,36 s/token | 144 ms/token |
| GLM-4.5-Air IQ1_M | 35 GB | 1,54 s/token | 344 ms/token |
| gpt-oss-120b MXFP4 | 60 GB | 837 ms/token¹ | 239 ms/token |

¹ Con el **almacén reordenado** (expertos contiguos, una lectura por experto). Sin él, 1,9-2,4
s/token en las corridas de prompt largo.

**No son cifras comparables entre sí**: cambian con el prompt, la caché, la memoria libre y el
estado del disco. Y **no son mejores que las de llama.cpp**: en OLMoE, llama.cpp hace 18,7 ms/token
en CPU y 3,8 ms en GPU; Aluna hace 28-29 ms. En gpt-oss-20b, 52 frente a 235-237. La distancia
crece cuando el modelo no cabe en memoria y manda el disco. El motor ya reparte las filas entre
hilos con un equipo persistente (`--hilos`, 0 = todos), pero sigue descuantizando a `f32` y no usa
la GPU para calcular; por eso pierde en CPU. El proyecto mide para saber dónde está, no para
presumir. La cuenta completa, con las fases de cada token y la decisión sobre la GPU, está en
[`docs/07-rendimiento.md`](docs/07-rendimiento.md).

---

## Familias de modelos

| Familia | `general.architecture` | Modelos probados | Plantilla de chat |
|---|---|---|---|
| gpt-oss | `gptoss` | 20B y 120B | armonía |
| OLMoE | `olmoe` | OLMoE-1B-7B-Instruct | `olmoe` |
| Qwen3-MoE | `qwen3moe` | Qwen3-30B-A3B | ChatML |
| Qwen3.5/3.6-MoE | `qwen35moe` | Qwen3.6-35B-A3B (híbrida, delta net) | ChatML |
| Mixtral | `llama` con expertos | Mixtral-8x7B-Instruct | `[INST]` |
| GLM-4.5 | `glm4moe` | GLM-4.5-Air | `glmchat` |
| DeepSeek-V2 | `deepseek2` | DeepSeek-V2-Lite (MLA) | `User:` / `Assistant:` |

Un modelo que no sea de estas familias se abre igual para inspeccionarlo, pero el motor no lo
recorre: la lista de lo que se abre es una promesa, y una fila que revienta al pulsar ⏎ es peor
que no ofrecerla. Las reglas de cada familia y cómo se validaron están en
[`docs/06-familias-y-plantillas.md`](docs/06-familias-y-plantillas.md).

---

## Roadmap

El roadmap detallado —lo hecho, lo siguiente en orden, lo descartado y el criterio para llamarlo
1.0— está en [`docs/08-roadmap.md`](docs/08-roadmap.md). En corto, lo que queda:

1. **Rendimiento**, primero: kernels cuantizados completos, lote por bloques y menos repartos por
   token. Objetivo ≤2× llama.cpp en CPU en los modelos que caben en RAM.
2. Catálogo de modelos partidos (un modelo de 100 B+ descargable sin tocar nada a mano).
3. Herramientas como plugins: cerrar el arnés (declarar las seis, aprobación, acta) y después el
   catálogo: ficheros completos, preguntar/verificar, ejecutar con jaula, equipo, red y espacios.
4. Las familias que faltan: DeepSeek-V4/V4.1, Kimi y Qwen4, con un testigo a escala pequeña antes
   de escribir la primera línea.
5. GPU en el orden correcto: kernels cuantizados en CPU, backend y, al final, VRAM.
6. Instalador, firma y actualización automática.

La velocidad **sí** es criterio de 1.0 y se prioriza; sin ella el motor es una demostración. La
corrección no se negocia: cada optimización conserva la comparación token a token.

---

## Código fuente

**El código no es público.** Este repositorio publica la documentación y las releases (el paquete
para Windows), no el árbol de Rust. La licencia tampoco obliga a publicarlo: PolyForm Noncommercial
no es copyleft.

Si necesitas compilarlo, integrarlo en un producto o acceder al código para una evaluación, escribe
a **contacto@kariguna.com**. Cómo se trabaja, cómo se valida y qué se acepta como contribución está
en [`docs/10-contribuir.md`](docs/10-contribuir.md).

---

## Documentación

| Documento | Qué cuenta |
|---|---|
| [`docs/00-indice.md`](docs/00-indice.md) | Índice y tres recorridos de lectura (usuario, curioso, ingeniero) |
| [`docs/01-que-es-aluna.md`](docs/01-que-es-aluna.md) | El problema, la idea, qué hace y qué no, para quién es |
| [`docs/02-como-funciona.md`](docs/02-como-funciona.md) | Token, experto, cuantización, GGUF, índice, jerarquía, prefill, muestreo, plantillas |
| [`docs/03-instalacion-y-primeros-pasos.md`](docs/03-instalacion-y-primeros-pasos.md) | Requisitos, zip, avisos de Windows, modelos, configuración, desinstalar |
| [`docs/04-manual-de-uso.md`](docs/04-manual-de-uso.md) | Chat, espacios, sesiones, modelos, mesa de texto, laboratorio, ayuda y atajos |
| [`docs/05-arquitectura.md`](docs/05-arquitectura.md) | Los 17 crates, sus fronteras, el protocolo y el flujo de un turno |
| [`docs/06-familias-y-plantillas.md`](docs/06-familias-y-plantillas.md) | Cada familia, sus reglas y su validación; las siete plantillas |
| [`docs/07-rendimiento.md`](docs/07-rendimiento.md) | La máquina, las cifras, las fases, la GPU y qué se puede esperar |
| [`docs/08-roadmap.md`](docs/08-roadmap.md) | Lo hecho, lo que está en curso, lo siguiente y lo descartado |
| [`docs/09-preguntas-frecuentes.md`](docs/09-preguntas-frecuentes.md) | ¿Corre en mi equipo? ¿Por qué es lento? ¿Usa la GPU? ¿Es llama.cpp? |
| [`docs/10-contribuir.md`](docs/10-contribuir.md) | Cómo se trabaja, cómo se valida, el CLA y qué se acepta como contribución |
| [`docs/11-licencia-y-creditos.md`](docs/11-licencia-y-creditos.md) | Licencia, terceros de los que se aprende y licencias de los modelos |
| [`docs/12-el-nombre.md`](docs/12-el-nombre.md) | De dónde viene *Aluna*: el pueblo kogui, qué significa y cómo se usa con respeto |

El diario de ingeniería —medidas crudas, intentos que no salieron y trampas— **no se distribuye**:
es material de trabajo. Lo que sí se publica es el resultado: estas guías y el roadmap.

---

## El nombre

**Aluna** no es una palabra inventada. Es una palabra del pueblo **kogui** (kággaba), de la Sierra
Nevada de Santa Marta, en Colombia: significa **pensamiento**, **espíritu**, el mundo de lo que no
se ve, el lugar donde todo existe antes de tomar forma. La dio a conocer Alan Ereira en sus
documentales, y en 2026 el propio pueblo kogui publicó una declaración sobre la inteligencia
artificial que empieza justo ahí: «Antes de existir como materia, una cosa existe primero en el
pensamiento, y ese pensamiento está vivo. A ese pensamiento vivo lo llamamos Aluna».

Para este motor el nombre es un recordatorio: el modelo existe entero en el disco, pero solo se
manifiesta lo que el router piensa en cada palabra; y una inteligencia artificial es un espejo de
quien la construye. **No hay vínculo ni respaldo del pueblo kogui**; el logo es una abstracción
del tejido de las mochilas y de una red neuronal, no una copia de un motivo kogui; y, si algún día
piden que se deje de usar, se cambia.

El origen, las citas, las fuentes y los límites están en
[`docs/12-el-nombre.md`](docs/12-el-nombre.md).

---

## Licencia

**PolyForm Noncommercial 1.0.0**: gratis para uso personal, investigación, educación y
organizaciones sin ánimo de lucro. El uso comercial —vender, empaquetar, ofrecerlo como servicio o
usarlo dentro de una empresa— necesita una licencia aparte
([`LICENCIA-COMERCIAL.md`](LICENCIA-COMERCIAL.md), contacto@kariguna.com). Las donaciones no
conceden licencia comercial y la licencia **no** obliga a publicar el código.

Los modelos que descargues tienen **su propia licencia**: la de gpt-oss, por ejemplo, no es la de
Aluna. Aluna no incluye pesos ni los distribuye.
