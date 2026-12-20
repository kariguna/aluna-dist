# Instalación y primeros pasos

Esta es la guía corta: de la descarga a la primera respuesta. Dura entre cinco minutos y una hora,
según el modelo que elijas y lo rápido que vaya tu conexión.

---

## 1. Lo que hace falta

| Requisito | Detalle |
|---|---|
| Sistema | **Windows 10 (1803 o posterior) o Windows 11**, 64 bits |
| Runtime | **Ninguno.** No hace falta Visual C++, ni .NET, ni CUDA, ni Python, ni Rust |
| Gráfica | **No hace falta.** Todo el cálculo es del procesador |
| Memoria | 16 GB para modelos pequeños; **32 GB** para gpt-oss-120b con holgura |
| Disco | El tamaño del modelo, y un SSD ayuda mucho. gpt-oss-120b son 60 GB |
| Red | Solo para descargar modelos. `curl.exe` viene con Windows (System32) |

Aluna **no** pide permisos de administrador, **no** escribe en el registro de Windows y **no**
instala servicios. Es una carpeta que se abre.

---

## 2. Descargar y descomprimir

1. Ve a la página de **Releases** del repositorio y descarga
   `aluna-<versión>-win-x64.zip` (unos 4 MB).
2. **Antes de descomprimir**, si Windows marca el archivo como «de otro equipo»: clic derecho en el
   `.zip` → **Propiedades** → marca **Desbloquear** → Aplicar. Si no lo haces, cada `.exe` hereda la
   marca y el aviso de SmartScreen aparece más veces.
3. Descomprime donde quieras. La carpeta puede ser `C:\aluna` o un pendrive; no hay rutas fijas.

Dentro encontrarás:

```
aluna-interfaces.exe   la web (empieza por aquí)
aluna-motor.exe        el motor; lo arranca la web sola
aluna.exe              diagnóstico: qué puede este equipo, qué hay en un .gguf
aluna-config.cfg       la configuración
LEEME.txt              instalación, rutas y problemas
LICENSE                PolyForm Noncommercial 1.0.0
LICENCIA-COMERCIAL.md  cómo pedir permiso para uso comercial
SHA256SUMS.txt         huellas de los ficheros
```

**No hay modelos dentro**, y no los habrá: pesan entre 2 y 70 GB y cada uno tiene su licencia.

La licencia de Aluna es **PolyForm Noncommercial 1.0.0** (`LICENSE`): gratis para uso personal y no
comercial. Si lo vas a usar en una empresa, en un producto o cobrando por ello, necesitas una
licencia aparte (`LICENCIA-COMERCIAL.md`, contacto@kariguna.com). Las donaciones no conceden
licencia comercial.

Comprobar la descarga, si quieres (PowerShell, dentro de la carpeta):

```powershell
Get-FileHash .\aluna-interfaces.exe -Algorithm SHA256
# comparar con la línea de SHA256SUMS.txt
```

---

## 3. Primera vez

Doble clic en **`aluna-interfaces.exe`**. Se abre una ventana de terminal que dice:

```
aluna-interfaces: configuración C:\aluna\aluna-config.cfg
aluna-interfaces: web en http://127.0.0.1:8090/
```

Abre esa dirección en el navegador. No hace falta internet: la web se sirve desde el propio
programa, con los recursos incrustados en el `.exe`.

Si Windows muestra «Windows protegió tu PC», es porque el binario **no está firmado**:
**Más información → Ejecutar de todas formas**. El paquete es portable y no tiene firma de código
todavía; el aviso es esperado y está explicado en el LEEME.

### Sin modelos, el chat está vacío

Es lo normal. En la barra superior, **Modelos** (o `http://127.0.0.1:8090/modelos`) abre el gestor:

1. **Carpetas de modelos**: elige una carpeta con sitio. Aluna no la copia; la recuerda en
   `%APPDATA%\aluna\carpetas.txt`.
2. **Recomendados**: hay una lista corta con lo que cabe en un equipo normal. Cada ficha dice el
   tamaño, la arquitectura y si el equipo puede abrirlo.
3. **Descargar**: se baja de Hugging Face con `curl`, con reanudación si se corta y varias a la vez.
   Verás la barra, la velocidad y el tiempo restante; se puede pausar y descartar.

Cuando el modelo esté en disco, aparece en la columna **En el disco** con su tamaño y un botón para
abrirlo. La estrella fija el modelo que se carga al arrancar.

| Modelo | Fichero | Para qué |
|---|---:|---|
| OLMoE-1B-7B-Instruct Q4_K_M | 3,9 GB | el más rápido para probar; ~90 tok/s de prompt y 2 tok/s de respuesta |
| DeepSeek-V2-Lite Q4_K_M | 9,7 GB | el más rápido en decodificación (118 ms/token); plantilla `User:`/`Assistant:` |
| gpt-oss-20b MXFP4 | 12,1 GB | la misma familia que el 120B, pero cabe en 16 GB de RAM |
| Qwen3-30B-A3B Q4_K_M | 17,3 GB | buen equilibrio; conversa en ChatML |
| Qwen3.6-35B-A3B Q4_K_M | 21 GB | híbrida (delta net); la más exigente de las medianas |
| Mixtral-8x7B Q4_K_M | 26,5 GB | la familia plana; tokenizador SentencePiece |
| GLM-4.5-Air IQ1_M | 35 GB | 128 expertos y uno compartido; lenta pero cabe en 32 GB |
| gpt-oss-120b MXFP4 | 60 GB | el objetivo del proyecto; 1,9-2,4 s/token sin almacén reordenado |

> **La primera respuesta tarda.** El prefill lee el prompt entero y, en un modelo de 60 GB, mueve
> decenas de gigabytes del disco. Un prompt de 180 tokens puede tardar entre 30 s y varios minutos.
> Después, cada token va a la velocidad de la tabla de [`07-rendimiento.md`](07-rendimiento.md).

---

## 4. La configuración

Todo lo ajustable está en **`aluna-config.cfg`**, al lado del `.exe`. Se edita con el Notepad y se
cierra y abre el programa para que se relea.

Dónde se busca, en este orden:

1. `%APPDATA%\aluna\aluna-config.cfg` — **tus cambios**; sobrevive a las actualizaciones.
2. Al lado de `aluna-interfaces.exe` — el que viaja en el paquete.
3. La carpeta actual — cómodo si compilas.

También vale `--config <ruta>` o la variable `ALUNA_CONFIG`. Al arrancar se imprime
`configuración <ruta>`: es la forma de saber cuál se está leyendo.

Una clave mal escrita **detiene el arranque** con su número de línea. No se ignora en silencio, a
propósito: un ajuste que no se aplica y no avisa hace perder una tarde.

### Las claves que se tocan de verdad

| Clave | De serie | Qué hace |
|---|---|---|
| `[interfaces] web` | `127.0.0.1:8090` | Dirección de la web |
| `[motor] puerto` | `8098` | Puerto del motor. Fijo: dos motores no caben en la RAM |
| `[motor] cache_mib` | `0` | RAM de la caché de expertos en MiB. `0` = que la calcule el motor |
| `[motor] cache_expertos_mib` | `0` | Caché de expertos en bytes crudos (solo con `almacen`). `0` = apagada; 8192, el tamaño recomendado |
| `[motor] hilos` | `0` | Hilos para multiplicar. `0` = todos |
| `[motor] almacen` | vacío | Almacén reordenado de `aluna-repack` (vacío = leer del `.gguf`) |
| `[chat] modelo` | vacío | Modelo que se carga al arrancar; la estrella de la web lo escribe |
| `[chat] plantilla` | vacío | Forzar plantilla; vacío = deducir de la arquitectura |
| `[muestreo] temperatura` | `0.7` | 0 = siempre el más probable |
| `[muestreo] top_p` / `top_k` | `0.95` / `0` | Recorte del muestreo |
| `[muestreo] max_salida` | `8192` | Tope de tokens por turno |
| `[rutas] modelos` | vacío | Carpetas separadas por `;` |
| `[rutas] base_datos` | vacío | SQLite del chat; vacío = `%APPDATA%\aluna\aluna.db` |

La línea de órdenes manda sobre el fichero: `--web`, `--motor`, `--dir`, `--cache`, `--modelo`,
`--plantilla`, `--generar`. Y una variable de entorno puesta a mano
(`ALUNA_MODELOS`, `ALUNA_DB`, `ALUNA_ESPACIO`, `ALUNA_HILOS`) manda sobre las dos.

> **Rendimiento:** no toques `prefetch`, `sin_int8`, `sin_bloques` ni `sin_vectores` para
> «acelerar». Son interruptores de experimentación y algunos **cambian el resultado**, no solo la
> velocidad. Están documentados en los documentos de ingeniería. Si tu `.cfg` trae una clave
> retirada (por ejemplo `mxfp4_int8`, de la rc2), el arranque lo avisa, la ignora y sigue: puedes
> borrarla del fichero cuando quieras.

---

## 5. Dónde guarda las cosas

| Ruta | Qué hay |
|---|---|
| `%APPDATA%\aluna\aluna.db` | conversaciones, espacios y mensajes (SQLite) |
| `%APPDATA%\aluna\aluna-config.cfg` | tu configuración, si la copias ahí |
| `%APPDATA%\aluna\carpetas.txt` | las carpetas de modelos que elegiste |
| `%APPDATA%\aluna\motor.log` | registro del motor |
| `%APPDATA%\aluna\trabajos\` | trabajos del daemon |
| `%USERPROFILE%\Documents\Aluna\` | espacio de notas por defecto |
| Donde tú digas | los `.gguf` |

Nada de eso se borra al «desinstalar», porque no hay instalador que lo sepa. Es tu decisión.

---

## 6. Cerrar y desinstalar

- **Cerrar la web:** `Ctrl+C` en la ventana del terminal, o cerrar la ventana.
- **El motor puede seguir vivo** con el modelo cargado (es lo que permite reabrir la web sin
  volver a cargarlo). Para apagarlo: Administrador de tareas → `aluna-motor.exe` → Finalizar
  tarea.
- **Desinstalar:** cierra todo y borra la carpeta del programa. Nada más.
- **Borrar también el historial:** borra `%APPDATA%\aluna`. Los modelos no se tocan.

---

## 7. Si algo no arranca

| Síntoma | Qué hacer |
|---|---|
| «Windows protegió tu PC» | Más información → Ejecutar de todas formas. Es un binario sin firma |
| Antivirus lo marca | Exclusión de la carpeta. Un `.exe` nuevo, sin firma, que lanza un hijo y abre un puerto local dispara heurísticas |
| «Acceso denegado (os error 5)» al actualizar | Cierra la web **y** el motor antes de reemplazar los `.exe` |
| Los puertos están ocupados | Cambia `web` en el `.cfg`, o arranca con `--web 127.0.0.1:8190` |
| «línea N» con una ruta | Hay una clave mal escrita o un valor que no vale. El mensaje dice la línea |
| No veo mis modelos | Añade la carpeta en `/modelos` → Carpetas de modelos. Se guarda en `carpetas.txt` |
| Va lentísimo | Es el disco. Mira el laboratorio: si «leer y descuantizar expertos» es el 70-80 %, es lo esperado |
| ¿Qué versión tengo? | `aluna.exe --version`: dice la versión, el commit y si hay una más nueva; `aluna-interfaces.exe --version` da la versión y el commit (`1.0.0 · <commit>`) |
| «no encuentro aluna-motor.exe» | Los tres `.exe` tienen que estar en la **misma** carpeta |

Si nada de esto lo resuelve, abre un *issue* con: la versión (`--version`), el modelo, el tamaño de
la RAM, el tipo de disco y lo que dice `%APPDATA%\aluna\motor.log`. Con eso se puede reproducir.

---

## 8. Actualizar

Para saber si hay una versión nueva, `aluna.exe --version` pregunta al manifiesto público del
proyecto —sin cuenta ni token, con un plazo de dos segundos— y lo dice: la versión que hay, su
fecha y el enlace de descarga (o «No hay ninguna versión más nueva publicada»). Si no hay red o el
manifiesto no se entiende, solo enseña la versión.

Cuando la haya:

1. Descarga el zip nuevo del enlace y comprueba su huella:
   `sha256sum -c aluna-<versión>-win-x64.zip.sha256` (en PowerShell, `Get-FileHash`); tiene que ser
   la misma que anuncia el manifiesto.
2. Cierra la web (`Ctrl+C`) **y** el motor (Administrador de tareas). Reemplazar un `.exe` en
   ejecución da «Acceso denegado».
3. Descomprime el zip nuevo encima, aceptando reemplazar.
4. `%APPDATA%\aluna` y los modelos no se tocan; los ficheros de la carpeta se comprueban con
   `SHA256SUMS.txt`, que va dentro.

No hay actualización automática: la descarga y el reemplazo son a mano. La comprobación usa un
manifiesto propio, no la API de GitHub: un token dentro de un `.exe` es un secreto regalado.
