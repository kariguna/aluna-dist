# Manual de uso

Aluna se usa desde el navegador. La web se sirve desde el propio programa en
`http://127.0.0.1:8090/` y tiene cuatro superficies:

| Superficie | Ruta | Para qué |
|---|---|---|
| **Chat** | `/chat` | conversar, con espacio, historial y medidas del último turno |
| **Laboratorio** | `/lab` | ver el motor por dentro: ruta del token, familias, plan, registro |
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

`/lab` es de solo lectura. Tiene cinco pestañas.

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
- El **selector** de herramientas: `listar`, `leer_fichero`, `buscar`, `escribir_fichero`,
  `aplicar_parche`, `crear_carpeta`.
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
disco**. La pantalla que aprueba y que enseña los pasos es lo que falta de esta fase; hoy la
política se ve y se cambia en el laboratorio.

---

## 10. Lo que la web todavía no hace

- No hay pantalla de aprobación de herramientas (la política se cambia en el laboratorio y la
  negativa es automática).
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
modelo. La caché de expertos (`--cache-expertos-mb`, en MiB) todavía solo se enciende arrancando el
motor a mano. `--perfilar` enseña el mismo perfil por fases que el laboratorio.
