# Preguntas frecuentes

## ¿Qué es Aluna, en una frase?

Un motor en Rust que ejecuta modelos MoE grandes en un PC normal leyendo del disco solo los
expertos que cada token necesita, con una web local para conversar, mirar el motor por dentro y
descargar modelos.

## ¿En qué se diferencia de llama.cpp, Ollama o LM Studio?

En el objetivo, no en la calidad de la inferencia.

- **llama.cpp** es la referencia del sector: rápido, maduro, con GPU y con más familias que nadie.
  Aluna usa su formato (`.gguf`) y su salida como testigo, pero **no es un derivado**: no enlaza
  ggml ni copia su grafo.
- **Ollama / LM Studio** son productos cómodos para usar modelos que ya caben. Aluna está pensada
  para el caso contrario: un modelo que **no cabe**, y para medir qué pasa cuando se lee del disco.

Lo propio de Aluna es: índice por experto, lectura directa sin caché del sistema, almacén
reordenado, multiplicación desde bloques cuantizados, plan de reparto medido en tu equipo y un
laboratorio que enseña la ruta de expertos y las fases del token. El resto —la conversación, el
historial, las descargas— es aplicación alrededor.

**Para el uso diario, hoy llama.cpp es mejor herramienta.** Aluna es más lenta y tiene menos
familias. Si lo que quieres es chatear rápido, usa llama.cpp o LM Studio. Si quieres ejecutar un
modelo que no cabe, entender dónde se va el tiempo o construir sobre un motor que trata el disco
como un nivel de memoria, Aluna es eso.

## ¿Es más rápido que llama.cpp?

**En los modelos que caben, sí; en el resto, no**: en la ventana del 19/12/2026 Aluna quedó a
1,36× de llama.cpp en OLMoE, 2,07× en gpt-oss-20b y 3,2× en el prompt de Qwen3-30B; en el 120b,
que no cabe, va por delante con su almacén de expertos (5,07× con el testigo leyendo del disco,
1,08× con su caché de páginas caliente). La causa está medida: descuantiza a `f32` (8× más bytes)
y la GPU solo se usa de forma experimental. Está en el roadmap y no se esconde. Los números, el
protocolo y la fecha están en [`07-rendimiento.md`](07-rendimiento.md).

## ¿Por qué no usa la GPU si el equipo tiene una?

Porque se midió y no compensa para el modelo objetivo. Con 8 GB de VRAM caben el 14 % del pool de
gpt-oss-120b y el techo teórico es el 13,2 % del tiempo: el disco es 15 veces más lento que el
PCIe. Para los modelos que caben enteros, la GPU sí explica el 4,9× de llama.cpp, y por eso el
roadmap la aborda **después** de los kernels cuantizados en CPU, que son la misma base.

Desde la rc2 hay una vía opcional (`ALUNA_GPU=1`): la última capa de OLMoE se calcula en la tarjeta,
con los mismos resultados y un 7 % menos de tiempo por token. Va apagada por defecto y sin backend
completo; el resto del modelo sigue en el procesador.

## ¿Qué modelo elijo para empezar?

- **OLMoE-1B-7B (3,9 GB)**: el más rápido de cargar y el que menos RAM pide. Empieza por aquí.
- **DeepSeek-V2-Lite (9,7 GB)**: el más rápido en decodificación (118 ms/token); plantilla
  `User:`/`Assistant:`.
- **gpt-oss-20b (12,1 GB)**: la misma familia que el 120B, cabe en 16 GB de RAM.
- **Qwen3-30B (17,3 GB)**: buen equilibrio si tienes 32 GB.
- **gpt-oss-120b (60 GB)**: el objetivo del proyecto. Necesita 32 GB de RAM holgados y mucha
  paciencia; no es para conversar.

## ¿Funciona en mi equipo?

Si es Windows 10 1803+ o Windows 11 de 64 bits, sí. No hace falta GPU, ni Visual C++, ni Python.
Para modelos de 12 GB, 16 GB de RAM; para los de 30-60 GB, 32 GB. El disco importa más de lo que
parece: un SSD cambia la experiencia. `aluna.exe equipo` mide tu máquina y dice qué te cabe.

## ¿Cuánto disco necesito?

El tamaño del modelo, y nada más. Aluna no copia el `.gguf` al abrirlo. El almacén reordenado
opcional ocupa otro tanto (56,9 GiB en gpt-oss-120b), así que solo se hace si hay sitio.

## ¿Por qué la primera respuesta tarda tanto?

Porque es el **prefill**: hay que leer el prompt entero y, en un modelo de 60 GB, eso mueve decenas
de gigabytes del disco. Un prompt de 180 tokens puede tardar entre 30 segundos y varios minutos.
Los tokens siguientes van a la velocidad de la tabla de rendimiento. El laboratorio enseña en qué
se está yendo el tiempo mientras ocurre.

## La caché dice «sin accesos» o 0 %. ¿Es un fallo?

No. Con gpt-oss, el motor lee cada experto una vez por token y no guarda matrices: no hay nada que
acertar. Y por debajo del «conjunto de trabajo», una caché acierta exactamente cero. La app lo dice
con la palabra y explica por qué, en vez de enseñar un 0 % engañoso.

## He descargado un modelo y «no se puede abrir». ¿Por qué?

Tres causas, por orden:

1. **No es MoE.** Un modelo denso (Llama 3, Mistral 7B…) se puede inspeccionar pero no recorrer: el
   motor no lo abre. La ficha lo dice.
2. **Su familia no está escrita.** Hay ocho. La lista aparece en el laboratorio, pestaña
   Familias, con su estado real.
3. **No cabe en la RAM** o el fichero está incompleto. El plan y la ficha lo dicen antes de abrirlo.

## ¿Es seguro? ¿Sale algo de mi equipo?

- La web escucha en `127.0.0.1`: no está expuesta a la red.
- No hay cuenta ni telemetría. Las peticiones a internet son las que tú pides —buscar en Hugging
  Face y descargar un modelo— más una sola cuando ejecutas `aluna.exe --version`: lee el manifiesto
  público del proyecto (dos segundos como máximo, sin token) para decir si hay versión nueva. Si no
  la ejecutas, no sale nada.
- Las herramientas están enjauladas en la carpeta del espacio y con política `solo-lectura` de
  fábrica. Un `..` que se salga se rechaza.
- El binario no está firmado: Windows avisa la primera vez. El `SHA256SUMS.txt` permite comprobar
  la descarga.

## El modelo dice cosas falsas. ¿Es un fallo de Aluna?

No necesariamente. Un modelo de lenguaje alucina, y Aluna no añade una capa de verificación. Lo que
Aluna garantiza es que **calcula lo mismo** que llama.cpp con el mismo fichero: si el modelo dice
una tontería, la dice también en la referencia. La calidad es del modelo y de su cuantización.

## ¿Puedo usar un modelo que no esté en la lista?

Puedes descargarlo y abrirlo para inspeccionarlo: `aluna.exe modelo fichero.gguf` enseña capas,
expertos y arquitectura. Para conversar hace falta que su familia esté escrita. Añadir una está
documentado en [`06-familias-y-plantillas.md`](06-familias-y-plantillas.md), y la condición es
poder validarla contra llama.cpp en un equipo normal. Añadirla al motor es trabajo del proyecto, no
algo que se pueda hacer desde fuera.

## ¿Qué licencia tiene? ¿Puedo usarlo en el trabajo?

**PolyForm Noncommercial 1.0.0**: puedes usarlo, modificarlo y compartirlo gratis para uso
personal, estudio, investigación, docencia y organizaciones sin ánimo de lucro. **No puedes usarlo
comercialmente** —venderlo, empaquetarlo, ofrecerlo como servicio ni usarlo dentro de una empresa
con ánimo de lucro— sin una licencia aparte: escribe a **contacto@kariguna.com**
([`LICENCIA-COMERCIAL.md`](../LICENCIA-COMERCIAL.md)). Las donaciones no dan licencia
comercial. La licencia **no** obliga a publicar el código.

**Los modelos no:** cada uno tiene la suya (gpt-oss, Qwen, Mixtral, GLM, DeepSeek y OLMoE no
comparten licencia). Consúltala en su ficha de Hugging Face antes de usarlo en algo serio. Aluna no
incluye pesos ni los distribuye.

## ¿Es open source?

No: es **source-available**. La definición de open source no permite restringir el uso comercial, y
esta licencia lo restringe. La documentación es pública; el código, no. Se puede leer la
documentación, usar el binario y aprender de cómo está hecho, pero el fuente no se distribuye.

## ¿Por qué está en español?

Porque es el idioma de quien lo escribe y del proyecto. El código, los comentarios, los mensajes de
la aplicación y la documentación están en español; los nombres técnicos se quedan en inglés. No hay
interfaz en otros idiomas.

## ¿Por qué se llama Aluna? ¿Y valdor?

El proyecto se llamó **valdor** hasta el 20/11/2026. El nombre cambió con el repositorio y los
crates; si un documento viejo dice `valdor-*`, es el mismo crate con `aluna-*`. Los índices
anteriores al cambio no se leen (`ALUNAIDX`, formato 4).

## ¿Habrá versión para Linux, macOS o móvil?

Hoy el paquete es Windows x64 y el lector de expertos usa `FILE_FLAG_NO_BUFFERING`. El código no
está atado a Windows en todas partes, pero no hay paquete ni CI para otros sistemas. Móvil no:
un modelo de 60 GB no cabe en un teléfono, y el proyecto trata del disco de un PC.

## ¿Por qué un ZIP y no un instalador?

Porque el programa es una carpeta y no toca el registro ni pide administrador. Un instalador tendría
que preguntar por una carpeta de modelos de 60 GB y añadiría un desinstalador que la gente espera
que borre cosas que **no** debe borrar. La 0.2.0 sale como ZIP portable; un instalador por usuario
(sin UAC) que conserve los datos queda para más adelante.

## ¿Cómo borro el historial y los modelos?

- Historial: borra `%APPDATA%\aluna` (con la app cerrada).
- Modelos: desde `/modelos` → **Eliminar**, o bórralos a mano. Aluna no tiene papelera: la
  confirmación dice exactamente qué se pierde.

## ¿Cómo reporto un fallo?

Abre un *issue* con: `aluna-interfaces --version`, el modelo (nombre y cuantización), la RAM, el
tipo de disco, lo que esperabas y lo que pasó, y las últimas líneas de `%APPDATA%\aluna\motor.log`.
Si es una diferencia con llama.cpp, añade los ids y el comando exacto: sin eso no se puede
reproducir.

## ¿Puedo contribuir?

Sí, pero con matices. El código **no es público**, así que no hay un repositorio abierto donde mandar
un *pull request*. Los fallos y las ideas se mandan por *issue* o por correo y **no** necesitan
CLA. Las contribuciones de código se aceptan **por invitación** y con el
[`CLA.md`](../CLA.md): el contribuyente cede los derechos de explotación para que el proyecto
pueda relicenciarse, también comercialmente.

La regla de trabajo es la del proyecto: **primero la operación, después el testigo**; si no se
puede medir, no se promete; si no coincide con la referencia, no cuenta. Está explicada en
[`10-contribuir.md`](10-contribuir.md).
