# Licencia y créditos

## La licencia de Aluna

**PolyForm Noncommercial 1.0.0**. El texto viaja en el repositorio y en el paquete:

- [`LICENSE`](../LICENSE)

Es una licencia **source-available**, no open source. En corto:

- **Sí** para uso personal, estudio, hobby, investigación, docencia, organizaciones sin ánimo de
  lucro, sanidad pública, medio ambiente e instituciones públicas. La propia licencia lo detalla.
- **No** para uso comercial: ni vender copias, ni empaquetarlo con otro producto, ni ofrecerlo como
  servicio, ni usarlo dentro de una empresa con ánimo de lucro, ni cobrar soporte o integración.
- Se puede **leer, modificar y compartir** para uso no comercial, conservando la licencia y el aviso
  de copyright.
- **No obliga a publicar el código.** No es copyleft: si distribuyes el binario, no tienes que
  entregar el fuente ni tus cambios. El código de Aluna, además, **no es público** hoy.

El software se ofrece **sin garantía**: ni el autor ni los colaboradores responden de daños.

## Uso comercial

El uso comercial necesita una licencia aparte, concedida por el titular. El proceso, qué se puede
negociar y qué no, está en [`LICENCIA-COMERCIAL.md`](../LICENCIA-COMERCIAL.md).

En resumen: se escribe a **contacto@kariguna.com** con quién eres, para qué lo quieres, cuántas
personas o instalaciones lo van a usar y si vas a cobrar por ello. La licencia comercial **no**
obliga a publicar el código ni a ceder nada; es una autorización de uso.

## Donaciones

Las donaciones son bienvenidas y se destinan a seguir desarrollando el proyecto, pero **no son una
licencia comercial**:

- No conceden derecho a usar Aluna comercialmente.
- No dan soporte, prioridad ni desarrollo a medida.
- No convierten al donante en cliente ni en socio.
- No son deducibles como donativo benéfico: el titular no es una entidad de la Ley 49/2002 (España).

Todavía no hay formulario de donaciones. Cuando lo haya, se publicará aquí y en el README. Si una
empresa quiere usar Aluna comercialmente, la vía es la licencia comercial, no la donación.

## Contribuciones

El código **no es público** por ahora. Las contribuciones de código se aceptan por invitación y
solo con el **acuerdo de contribución** de [`CLA.md`](../CLA.md): el contribuyente cede los
derechos de explotación al titular, que puede así relicenciar el proyecto, también comercialmente.
Sin ese acuerdo, una contribución no se puede integrar.

Las ideas, los fallos y las propuestas no necesitan CLA: basta con escribirlos.

## Qué no cubre la licencia

- **Los modelos.** Los `.gguf` que descargas tienen **su propia licencia**, distinta de la de Aluna
  y distinta entre ellos. gpt-oss, Qwen, Mixtral, GLM, DeepSeek y OLMoE no comparten términos.
  Consúltala en la ficha de Hugging Face del modelo, sobre todo si vas a usarlo en algo comercial.
- **Aluna no distribuye pesos.** No hay modelos en el repositorio, ni en el paquete, ni en las
  releases. La app solo descarga lo que el usuario pide, a la carpeta que elige.
- **Los datos del usuario.** Conversaciones, espacios y documentos son de quien los escribe.

## Terceros de los que se aprende o se usa el formato

Aluna no enlaza ggml ni copia el grafo de llama.cpp, pero sería deshonesto no decir de dónde sale
el terreno:

- **[llama.cpp / ggml-org](https://github.com/ggml-org/llama.cpp)** — el formato `.gguf` y sus
  claves son suyos; leerlas es leer un formato ajeno, como leer un JPEG. También es el **testigo**
  con el que se valida cada familia: mismos ids, mismos `top_logprobs`, misma convención de
  perplejidad. Y es la fuente para desempatar lo que la cabecera no cuenta (una máscara, un
  *padding*, el orden de dos normas). Uso: formato, oráculo y consulta puntual; nunca dependencia ni
  copia de estructura.
- **[gguf-py](https://github.com/ggml-org/llama.cpp/tree/master/gguf-py)** — oráculo independiente
  de la descuantización: los bloques reales se comparan valor a valor con lo que dice su lector.
- **[Hugging Face](https://huggingface.co)** — el catálogo y la API de búsqueda y descarga. Los
  modelos son de sus autores; los cuantizados que se probaron, de `ggml-org`, `unsloth`,
  `bartowski`, `mradermacher` y `allenai`, entre otros.
- **Las tarjetas de los modelos y su código de referencia** (`modeling_*.py`) — la primera fuente de
  cada familia. Es lo que permite escribir la operación antes de mirar el testigo.

## Dependencias de Rust

Las que compila el binario, con su licencia habitual (MIT/Apache-2.0 salvo que se indique):

| Crate | Para qué |
|---|---|
| `clap` | Argumentos y ayuda de los binarios |
| `comfy-table` | Las tablas de la CLI |
| `ratatui` (y `crossterm`) | La consola de terminal |
| `rusqlite` con `bundled` | SQLite dentro del binario; SQLite es de dominio público |
| `libc` / APIs de Windows | I/O directo y detalles de plataforma |

El resto —motor, protocolo, planificador, caché, almacén, web— es código propio sobre la
biblioteca estándar. `aluna-core` y `aluna-api` no tienen dependencias externas.

## La web

- HTML, CSS y JavaScript **propios**, incrustados en el binario (`include_str!`).
- Sin framework, sin fuentes descargadas, sin analítica, sin CDN. La tipografía es la del sistema.
- Los logos y banners son SVG propios (`images/`), con la paleta del proyecto:
  verde `#10B981` → `#A7F3D0` sobre `#091310`.

## La marca

**Aluna** y el rombo con la X son la identidad del proyecto dentro de
[Kariguna](https://kariguna.com). El nombre viene del **kogui** *aluna* —pensamiento, el mundo
donde todo existe antes de tomar forma— y se usa con respeto: no hay vínculo ni respaldo del pueblo
kogui, y el logo es una abstracción geométrica del tejido de las mochilas y de una red neuronal,
no una copia de un motivo. El origen y los límites están en
[`12-el-nombre.md`](12-el-nombre.md). El proyecto se llamó `valdor` hasta el 20/11/2026.

Si quieres usar el logo en un artículo o en un paquete derivado, hazlo sin modificarlo y sin
sugerir que el proyecto te respalda; para cualquier otra cosa, pregunta.

## Cómo citar

Si Aluna te sirve para un trabajo, un enlace al repositorio basta:

> Aluna — motor MoE en Rust que ejecuta modelos grandes leyendo los expertos del disco.
> https://github.com/kariguna/aluna

## Agradecimientos

A la comunidad de llama.cpp y ggml, por el formato, por el código de referencia y por un testigo que
no perdona. A los autores de los modelos y de los cuantizados, que ponen el trabajo pesado. Y a
quien pruebe Aluna en su equipo y diga qué no entiende: esa es la deuda que este proyecto todavía
no ha pagado.
