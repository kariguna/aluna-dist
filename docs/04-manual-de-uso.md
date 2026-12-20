# Manual de uso

> **Versión:** 0.2.0 (20 de diciembre de 2026), candidata. Todavía no es la 1.0; lo que falta está
> en el roadmap. El paquete es un ZIP portable para Windows 10/11 x64 y sale sin firma de código.

Aluna se usa desde el navegador. La web se sirve desde el propio programa en
`http://127.0.0.1:8090/` y tiene cuatro superficies:

| Superficie | Ruta | Para qué |
|---|---|---|
| **Chat** | `/chat` | conversar, con espacio, historial y medidas del último turno |
| **Laboratorio** | `/lab` | ver el motor por dentro: ruta del token, familias, plan, registro y actividad guardada |
| **Modelos** | `/modelos` | buscar en Hugging Face, descargar, borrar y elegir carpeta |
| **Texto** | `/texto` | escribir un documento con el modelo, con versiones y fuentes |

La consola de terminal que había en la rc1 **se retiró**: `--consola` solo contesta que está
descontinuada. La web es la única interfaz y la que se documenta aquí. El motor sí se puede usar
suelto, sin la web; está al final de este manual (§11).

---

## 1. La barra superior

Siempre dice lo mismo, en cualquier pantalla:

- **`local · sin red`** — el motor está en este equipo y no hay nada expuesto a internet.
- **El modelo** — nombre, arquitectura (`qwen35moe`, `gptoss`, `glm4moe`…) y el botón para
  cambiarlo.
- **El contexto** — `262 144` es la ventana del modelo en tokens, no lo que ocupa en disco.
- **`?`** — abre el modo ayuda (también `F1`).
- **`⌘K`** — el buscador de órdenes (en Windows, `Ctrl+K`): escribe lo que quieres hacer y te lleva.

---

## 2. Chat

La pantalla se divide en tres columnas.

### Izquierda: espacio y conversaciones

- **El espacio** es un nombre y una carpeta. Arriba se ve la carpeta
  (`D:\trabajo\mi-proyecto`); el botón **Elegir carpeta…** la cambia.
- **Buscar en este espacio** filtra las conversaciones por título y texto.
- **+ Nueva conversación** (`Ctrl+N`) empieza un chat vacío en el espacio actual.
- Las conversaciones se agrupan por **HOY**, **AYER** y anteriores. La × de cada fila la borra, con
  confirmación.
- Cambiar de espacio **cambia la lista**, no la conversación que estás leyendo. Las conversaciones
  de un espacio no se mezclan con las de otro: lo impide la base, no solo la pantalla.

### Centro: la conversación

- El título es el primer mensaje del turno.
- Debajo, `1 turno · Qwen3.6-35B-A3B · chatml`: cuántos turnos, con qué modelo y con qué plantilla.
- **Guardar .md** exporta la conversación a Markdown.
- Cada turno tuyo se puede **editar** (✎). Editarlo descarta la respuesta y todo lo que vino
  después; no hay ramas.
- El botón ⧉ copia el mensaje.
- Si el modelo pide una herramienta, la llamada aparece en un bloque aparte con su JSON. No se
  ejecuta sola: depende de la política del espacio.

### Derecha: lo que costó el turno

Mientras no hay turno, la tarjeta dice **sin turno medido** y enseña la ficha del modelo: contexto,
capas, plantilla, arquitectura, KV, ms/token y fases.

Cuando termina un turno, la misma tarjeta trae:

- **ms/token** de ese turno y la mediana;
- **en qué se fue el tiempo**: leer y descuantizar expertos, multiplicar, atención, proyecciones,
  cabeza;
- **la ruta del token**: qué expertos eligió el router en cada capa;
- **la caché**: qué acertó (o «sin accesos», cuando no hay nada que cachear).

**Abrir en el laboratorio** lleva a la vista completa de esas mismas cifras.

### Abajo: el compositor

- Escribes y **⏎ envía**; **⇧⏎** hace salto de línea.
- La fila de debajo son los diales del turno: **plantilla** (`chatml`, `armonia`, `mistral`…),
  **salida** (tope de tokens), **herramientas** (cuántas lleva declaradas), **top-p** y **top-k**.
- **Enviar** y, mientras genera, **parar**. Parar guarda lo que ya se escribió.
- Abajo a la derecha: **«se guarda en el espacio al terminar el turno»**. La pregunta se guarda en
  cuanto la envías; la respuesta, al terminar (o al cortarla).

> **El primer token tarda**: es el prefill. En un modelo de 60 GB puede ser un minuto. El
> laboratorio te dice en qué se está yendo.

---

## 3. Espacios

Un espacio es una carpeta de trabajo con nombre. Sirve para dos cosas:

1. **Separar conversaciones.** La lista de la izquierda cambia con el espacio, y la base impide
   mezclarlas.
2. **Dar una jaula a las herramientas.** Cuando el modelo pide `escribir_fichero` o `buscar`, solo
   puede tocar lo que esté dentro de la carpeta del espacio. No hay forma de pedirle
   `C:\Windows`.

El espacio por defecto es `%USERPROFILE%\Documents\Aluna`. Se cambia con **Elegir carpeta…** en el
chat; la elección se recuerda.

---

## 4. Modelos

`/modelos` tiene dos columnas.

**Izquierda: Hugging Face.**

- **Buscar en Hugging Face**: por nombre o por usuario (`qwen3 30b gguf`). Solo trae repositorios
  con `.gguf` y marca los que no se pueden abrir.
- **Recomendados**: una lista corta de lo que cabe en un equipo normal. Cada tarjeta dice el
  tamaño, la arquitectura y el tamaño del fichero; **Características del modelo** despliega la
  ficha antes de descargar.
- **Descargar** empieza la descarga con `curl`, reanudable. Se ve la barra, la velocidad y el
  tiempo; se puede **pausar** y **descartar**.
- Las descargas van **en paralelo** si pides varias.

**Derecha: el disco.**

- **En el disco** lista los `.gguf` de las carpetas elegidas, con su tamaño y la arquitectura, y
  qué modelos están **Eliminar**.
- La **estrella** fija el modelo que se carga al arrancar.
- **Borrar** pregunta antes y dice exactamente qué se pierde: el fichero, lo que ocupa, la ruta y
  la descarga a medias si la hay. **No hay papelera.** Solo borra `.gguf` dentro de las carpetas de
  modelos y nunca el que el motor tiene abierto.
- **Carpetas de modelos**: añadir y quitar carpetas, con el espacio libre de cada una. La carpeta
  que elige la web es la misma que ve la consola.

---

## 5. La mesa de texto

`/texto` no es un chat: es un documento.

- **Izquierda**: la conversación de la mesa, con su espacio. En reposo, dice que está en reposo.
- **Centro**: el documento. Título, recuento de palabras y estado (`estable`, `borrador`). Si está
  vacío, «Aquí no hay documento».
- **Abajo**: el compositor. Pides algo («escribe una introducción sobre…», «corrige este párrafo»)
  y **la respuesta se aplica al documento**, no a una burbuja.
- **Derecha**: **Fuentes** (lo que el documento puede citar), **Esquema** y **Versiones**. Cada
  cambio deja una versión; se puede volver a una anterior.

Es la diferencia entre «hablar de un texto» y «trabajar sobre un texto».

---

## 6. El laboratorio

`/lab` es de solo lectura. Tiene siete pestañas.

### Ruta

La vista que justifica el proyecto. Enseña **el token actual** mientras se genera:

- **ms/token** del turno, con la mediana y el peor caso.
- **La rejilla de expertos**: una fila por capa, una columna por experto (40 × 256 en Qwen3.6).
  Los expertos elegidos se encienden; el resto queda apagado. Debajo, la leyenda y la caché.
- **La frase que hay que leer primero**: «la ruta de expertos no se adivina». Detalla el motor y
  publica qué expertos eligió el router en cada capa y qué reparto sale cada token. Mirando cada
  token publicado se sube a la luz y se repite.

### Familias

Una tarjeta por familia con su estado real:

- **activa** — el motor la recorre;
- **en el motor ahora** — es la que está cargada;
- **sí en disco** — hay un fichero y el equipo puede con él;
- **no** — no hay fichero o no cabe.

Cada tarjeta dice la plantilla, si lleva herramientas y una nota con lo que no se puede suponer.
Abajo, «lo que no se puede suponer» de la familia elegida: capas lineales, compuertas, rotación
parcial, estado recurrente… Las reglas que, si se copian de otra familia, dan un modelo que corre y
contesta mal.

### Herramientas

- **Capacidad de este modelo**: si la familia permite herramientas, cuántas se declaran y con qué
  plantilla e idioma.
- **Modo de permiso**: `solo-lectura` (de fábrica), `preguntar` o `libre`.
- **Plugin por herramienta**: una fila por cada una de las seis (`listar`, `leer_fichero`, `buscar`,
  `escribir_fichero`, `aplicar_parche`, `crear_carpeta`) con su familia, nivel, lo que toca, su
  peligro y su firma. Las de escritura se encienden o se apagan por espacio; las de lectura son
  fijas. Apagada no se declara al modelo y su nombre contesta «no existe». El chip del chat dice
  cuántas hay activas de las seis y el coste del preámbulo se cuenta cuando hay modelo cargado.
- **Presets**: Básico, Código, Equipo, Web y Todo. Un preset enciende su lista de una vez y apaga
  lo que no está en ella; el que coincide con los interruptores de ahora sale marcado y su globo
  dice lo que el preset nombra y el binario todavía no trae.
- **El coste de cada interruptor**: cada fila dice cuántos tokens suma al encenderla o ahorra al
  apagarla, y el total del panel cambia al instante. Si el plugin necesita otro encendido
  (`requiere`), la interfaz ofrece encenderlo también tras confirmar; nunca lo hace sola.
- **En el chat**: si el turno pide una herramienta que está apagada, su tarjeta dice «hace falta
  `X`, que está apagada · nivel · toca» con un botón **activar** para el turno siguiente.
- **La declaración que viaja al prompt**: el JSON exacto que se le manda al modelo.
- **Lo que el modelo sabe hoy**: la tabla familia → plantilla → idioma → herramientas.
- **El arnés**: qué binarios de desarrollo se pueden lanzar desde aquí (`aluna-index`,
  `aluna-repack`, `aluna-moe-bench`, `aluna-plan`, `--perfilar`, `aluna-tokenizar`, `aluna-oraculo`,
  `aluna-cache-sim`). Ninguno toca el modelo por dentro de la interfaz: se lanzan al lado, como
  procesos, y su salida va al registro.

### Plan

El reparto calculado para el modelo abierto:

- **Reporte por nivel**: qué cabe en RAM y qué en disco, con la horquilla de ms/token.
- **Tiempo de primera respuesta** y **ms/token de cada fase**.
- **Expertos por fase**: cuántos se leen, cuántos se multiplican y cuánto suma.
- **Avisos del plan**, en letra pequeña y sin adornos: lo que los expertos no miden (la memoria del
  sistema operativo y las cachés), lo que no incluye el modelo (I/O y otros procesos) y **lo que no
  hace falta**. Un plan engañoso es peor que no tener plan.

### Registro

El registro del motor, con lo que ha pedido y lo que ha contestado. Es el sitio al que mirar
cuando algo no cuadra.

### Actividad

El acta guardada en la base (`aluna.db`, tabla `sucesos`), no solo en la página. Cada suceso lleva
hora, origen, nivel, espacio, sesión y, si toca, un detalle JSON:

- **Cifras**: acciones y errores de las últimas 24 horas, sucesos guardados y versión del esquema.
- **Herramientas**: una fila por herramienta compilada, con su nivel, si está encendida en el
  espacio, si viajó declarada en el último turno, cuántas veces se llamó y cómo fue la última (bien
  o error, con sus ms). Un clic en una fila filtra el registro por esa herramienta.
- **El registro**: filtros por origen, nivel, herramienta y texto. Las filas se piden al daemon
  (`actividad_listar`), no se guardan en la página; pulsar una abre su detalle a la derecha con el
  JSON formateado (argumentos, ok, ms, resumen).
- **Podar > 90 días**: copia la base entera al lado (`VACUUM INTO`) y después borra lo anterior a
  90 días, diciendo cuántas filas se llevó. Nada se poda solo.
- **No se anota** cada token ni cada lectura de experto: solo la acción y su resultado. El registro
  es local y no pide contraseña; el servidor solo escucha en 127.0.0.1.

### Memoria

Lo que el agente sabe de **este espacio**: frases durables (preferencia, hecho, decisión o proyecto)
guardadas en la base e indexadas con FTS5, que se recuperan por búsqueda y entran en el prompt solo
cuando el último mensaje del usuario las pide. Arriba, las cifras (activas, propuestas,
recuperaciones de 24 h) y el presupuesto del bloque (384 tokens y 6 recuerdos, contados con `contar`
del motor).

- **Interruptor y alta**: apagar la memoria deja el prompt como sin memoria y no captura; «guardar
  memoria» da de alta una frase a mano con su tipo, importancia, clave y si es **fija** (se inyecta
  siempre que quepa). Una memoria es una frase de 240 caracteres como mucho. En el chat, «recuerda
  que…» o «prefiero…» se guardan solos con su sesión y turno; una pregunta no.
- **El conjunto**: lista con filtros por tipo, estado y texto; propuestas arriba y después por
  importancia y uso. El detalle enseña el texto, su procedencia exacta (origen, sesión, turno,
  papel), sus usos, su clave y cuándo se usó por última vez. Se puede editar la frase, cambiar su
  importancia, hacerla fija, archivarla o **olvidarla**.
- **Olvidar es borrar**: la memoria se va de la tabla, del índice FTS y del prompt del turno
  siguiente; el acta guarda que se olvidó, sin su texto. Archivar no borra: solo deja de recuperarse.
- **Cómo se inyecta**: el bloque `<memoria espacio="…" hasta="…">` va al final del mensaje de
  sistema, antes de recortar el historial; se cuenta con `contar` y cada turno con memoria deja su
  fila en `contexto_log`, sus usos en `memoria_usos` y una línea en el registro.
- **Lo que no hace todavía**: el modelo no propone memorias ni hay consolidación automática
  («aprender solo»); la memoria la marca el usuario. La web escucha en 127.0.0.1 sin contraseña: se
  dice en el panel.

---

## 7. El modo ayuda

`F1` o `?` convierten la pantalla en un **mapa**: seis zonas numeradas, cada una con una línea de
qué hace y qué no.

- **Flechas** para recorrer las zonas, **⏎** para abrir la ficha de una.
- **Esc**, `F1` o `?` para salir.
- Un clic **inspecciona**, no ejecuta: en modo ayuda nada de lo que pulses dispara una acción.

Es la respuesta a «¿y esto para qué es?» sin salir de la pantalla y sin abrir un manual.

---

## 8. Atajos

| Atajo | Dónde | Qué hace |
|---|---|---|
| `Ctrl+K` | chat | Buscador de órdenes |
| `Ctrl+N` | chat | Nueva conversación |
| `⏎` | compositor | Enviar |
| `⇧⏎` | compositor | Salto de línea |
| `Esc` | generando | Parar y quedarse con lo escrito |
| `Esc` | ayuda | Cerrar |
| `F1` / `?` | todas | Modo ayuda |
| `←` `→` | recorrido | Paso anterior / siguiente |
| `Esc` | recorrido | Salir del recorrido |

---

## 9. Las herramientas, con cuidado

Las herramientas son lo que convierte a Aluna en algo más que un chat: el modelo puede pedir
`listar`, `leer_fichero`, `buscar`, `escribir_fichero`, `aplicar_parche` o `crear_carpeta`, y el
daemon las ejecuta dentro de la carpeta del espacio.

Lo que hay que saber:

- **De fábrica, `solo-lectura`.** Leer, listar y buscar sí; escribir no. La negativa vuelve al
  modelo como texto («Denegado: … No se ha ejecutado nada»), no como un error del sistema.
- **`preguntar`** deja que lo que escribe espere a una persona, con plazo. Si nadie responde, no se
  hace.
- **`libre`** ejecuta sin preguntar. Es cómodo y es peligroso; se elige a sabiendas.
- **La jaula es la carpeta del espacio.** Un `..` que se salga se rechaza.
- **El motor no ejecuta nada.** Solo pide. Quien ejecuta es el daemon, que es el que tiene la
  política y la jaula.

Medido con Qwen3-30B: «crea resumen.txt con hola desde aluna» → pide permiso → **16 bytes en
disco**. En el chat, cada llamada deja su tarjeta: lo que el modelo pidió, la tarjeta de permiso con
su plazo de cinco minutos y el recibo con el resultado. La política se elige en el chip **política**
del compositor (o en el desplegable de herramientas) y se guarda **por espacio**: `solo lectura`,
`preguntar` o `libre`.

Con la tarjeta de permiso esperando, **■ parar** la cierra en el acto como **cancelada por el
usuario**: no se ejecuta nada, la fila del registro dice `cancelada` y el turno termina diciéndolo.
El plazo de cinco minutos es para quien no contesta; al vencer, se deniega.

**El encargo tiene presupuesto.** Cuántos pasos (vueltas del modelo) y cuántos tokens generados
puede gastar: de serie **8 pasos y 4096 tokens**, y cada espacio puede poner los suyos en el mismo
desplegable de herramientas, en **presupuesto del encargo** (vacío = hereda el fichero). Si el turno
agota los pasos o el tope de tokens, para y lo dice: la tarjeta **presupuesto … cortado** lleva el
número y en el laboratorio, pestaña **Actividad**, queda el aviso con su detalle.

---

## 10. Lo que la web todavía no hace

- No hay propuestas de memoria del modelo ni consolidación automática: la memoria se guarda porque
  el usuario la marca (en el panel o con «recuerda que…» en el chat).
- No hay adjuntar ficheros al chat: se pide con `leer_fichero` y la jaula del espacio.
- No hay ramas en la conversación: editar un turno descarta lo posterior.
- No hay temas claro/oscuro: la web es oscura, y es una decisión de diseño.
- No hay idiomas: la interfaz está en español.

---

## 11. El motor sin la web

La web es la interfaz, pero el motor es un programa aparte y se puede usar solo. Sirve para medir y
para comprobar una salida; la conversación con historial, espacios y herramientas es de la web.

```bash
# Una generación suelta, del .gguf
aluna-motor.exe modelo.gguf --texto "The capital of France is" --generar 8

# Por el almacén de expertos, con su caché de 8 GiB (el camino más rápido del 120b)
aluna-motor.exe modelo.gguf --almacen expertos-contiguos.bin \
    --cache-expertos-mb 8192 --texto "The capital of France is" --generar 32 --perfilar

# En modo servidor: escucha en un puerto y la web se conecta a él
aluna-motor.exe --tcp 127.0.0.1:8098
```

En el fichero de configuración, el almacén se fija en `[motor] almacen` y la web lo usa al abrir el
modelo. La caché de expertos en bytes crudos se enciende de dos maneras: con `--cache-expertos-mb`
desde la línea de órdenes, o con `[motor] cache_expertos_mib = 8192` en el fichero, y entonces la
usa la web. También se enciende y se apaga en caliente desde el laboratorio, en la pestaña Ruta: el
botón `encender · 8 GiB` pide al motor el tamaño recomendado y, debajo, el panel enseña el acierto y
las lecturas igual que `--perfilar`. 0 es apagada, que es lo de serie; solo sirve con el almacén.
