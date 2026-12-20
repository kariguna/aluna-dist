# Roadmap

> **Dónde está:** `v0.2.0` publicada (20 de diciembre de 2026): versión **candidata**, no estable;
> agrupa el trabajo de las candidatas `rc3` y `rc4`. El motor recorre ocho familias, la web está
> completa para uso local y el paquete de Windows se arma solo. Se publicó **sin firma de código**
> (pospuesta) y con las deudas declaradas: el criterio de velocidad queda en parte (OLMoE 18,8
> ms/paso frente a 18 ms y gpt-oss-20b 2,07-2,17× frente a 2×) y la prueba con alguien que no
> programa sigue pendiente. Por eso **todavía no es la 1.0**: el estado de los seis criterios está
> en §4.

Este roadmap no es una lista de deseos: cada punto dice **qué falta, por qué en ese orden y cómo se
sabrá que está hecho**. Lo que se descarta también se escribe, con su razón.

---

## 1. Lo hecho, con fechas

| Fecha | Qué |
|---|---|
| 15/11/2026 | Fase 0: viabilidad y sondeo del equipo. La RAM daba un 19 % menos y el SSD un 48 % menos que la ficha |
| 16/11 | Índice por experto y lectura directa; banco de pruebas de disco |
| 17-19/11 | Lector GGUF, oráculo de descuantización, caché y simulador, planificador, órdenes sin siglas |
| 20/11 | El proyecto pasa de `valdor` a `aluna`; magic `ALUNAIDX` |
| 21-23/11 | Motor de OLMoE y de gpt-oss-120b; continuación **token a token** igual que llama.cpp; muestreo; plantilla de armonía; ventana y YARN |
| 26-27/11 | Consola (TUI), estudio de interfaz, primera medida de GPU, plantilla de OLMoE |
| 28/11 | Multiplicar desde bloques (`bloques.rs`, `mapa.rs`); rediseño del chat con espacio y sesiones |
| 29-30/11 | DeepSeek-V2-Lite (MLA), Mixtral, prefill agrupado de OLMoE, gpt-oss-20b sin la pared del disco |
| 1/12 | GLM-4.5-Air; modelos partidos; índice formato 4; prefill de GLM en 233 s → 59-76 s |
| 2-3/12 | Kernel `Q5_K` AVX2; web v3 (chat, laboratorio, modelos); paquete Windows; **la web es la única interfaz**; modo ayuda; perplejidad sin BOS |
| 4-5/12 | Configuración centralizada; gestión de modelos con descargas; plan de herramientas como plugins; **refactor del motor**: un bucle y siete capas |
| 6/12 | Una sola hoja de estilo; mensaje de arranque que dice cómo abrir y cómo parar; `v0.1.0-rc1` |
| 7-12/12 | Almacén de expertos del 120b (búfer prestado, lectura solapada, caché de bytes): de 1,5 s a 0,46 s por token. OLMoE con la caché en `f16`, prefill de Qwen3 en 18 ms/token, el motor reproducible y la GPU opcional para la última capa; `v0.1.0-rc2` |
| 13/12 | rc3: los dos números de O1 con protocolo — OLMoE 18,65 ms/paso frente a 18,62 del testigo (**1,002×**) y gpt-oss-20b en 82,15; los md5 de los ids reconciliados |
| 16/12 | rc4: catálogo partido — una fila por modelo entero y descarga de N ficheros; **O3 cerrado** con GLM-4.5-Air (106 B, 68 GiB) bajado y abierto desde la web |
| 17/12 | FAM: `deepseek4` — testigo *tiny* reproducible y la familia en el motor con paridad de ids y log-probabilidades |
| 19/12 | FAM: el V4-Flash real de `deepseek4` de 34,6 s a 1,0 s por token · HAR: **fase 0 cerrada** — aprobación en el chat, plugins con manifiesto, acta en SQLite, memoria, presupuesto, `parar` cancela el permiso y presets |
| 19/12 | El marcador final de la 1.0: tabla A/B de cierre contra llama.cpp en la misma ventana (OLMoE 1,36× y 18,8 ms/token; 20b 2,07-2,17×; Qwen3 prefill 16,7 ms/token; 120b con almacén 5,07×), ids dorados y perplejidad 41,78. O1 en parte sin cumplir y dicho: el absoluto de OLMoE y el 2× del 20b |
| 20/12 | El acta de la 1.0: O2, O3 y O4 cerrados; O1 en parte; O5 y O6 abiertos. DeepSeek-V4 en la guía pública, el canal de actualización (manifiesto propio y `aluna --version`) y el arreglo CSRF de la web local; **`v0.2.0` publicada (candidata) sin firma de código**, con esas deudas declaradas |

El hito que resume estas tres semanas: **el motor calcula lo mismo que llama.cpp en las ocho
familias**, y cada familia tiene su id dorado en los tests.

---

## 2. Lo siguiente, en orden

**La velocidad es el primer criterio.** Un motor que coincide con llama.cpp pero tarda varias veces
más no sirve para conversar; el resto se ordena por dependencia y por tarea completa.

### 2.1 Rendimiento: cerrar la brecha con llama.cpp (primero)

**Estado (19/12/2026, la tabla de cierre de 1.0).** A/B intercalado contra llama.cpp en la misma
ventana, en el equipo de siempre (Core Ultra 9 275HX, 24 hilos, 31,4 GiB, NVMe):

| Modelo | Aluna | llama.cpp CPU | Razón | Criterio de O1 |
|---|---:|---:|---:|---|
| OLMoE-1B-7B Q4_K_M | 18,8 ms/paso | 13,82 | 1,36× | ≤2× ✓ · ≤18 ms/paso ✗ (a 0,8 ms) |
| gpt-oss-20b MXFP4 (residente / mapa) | 84,9 / 89,7 ms/paso | 41,1 | 2,07× / 2,17× | ≤2× ✗ (3-9 % por encima) |
| Qwen3-30B-A3B, prompt | 16,7 ms/token | 5,22 (referencia) | 3,2× | ≤60 ✓ |
| gpt-oss-120b (no cabe), almacén + 8 GiB | 343,3 ms/paso | 1.739,7 (`mmap`, hoy) | **5,07× a favor** | A/B medido ✓ (1,08× con el testigo caliente) |

El ≤18 de OLMoE se juzga contra el testigo de la misma ventana: solo cuenta cuando el testigo baja
de 18, como el 19/12 (13,82); ese día Aluna se quedó en 18,8 y **no se cumple**. Lo que queda es el
paso en `f32` (el techo de multiplicación de este equipo): la palanca es un kernel cuantizado con su
criterio de paridad, no un reparto más fino. El 1,3× del 120b con la caché caliente del testigo pide
24 GiB de RAM en un equipo de 32.

Lo que queda del frente, en este orden:

1. **Kernels cuantizados completos** (Q4_K, Q5_K, Q6_K, MXFP4) en las rutas que todavía pasan por
   `f32`, con el equipo de hilos que ya existe.
2. **Lote por bloques** en todas las familias: la densa del prompt y la cabeza de salida sin
   materializar `f32`, leyendo cada experto una vez para todos los tokens del prompt.
3. **Menos repartos por token**: el equipo persistente ya quitó los 65 arranques; medir los que
   quedan en la cabeza y en el lote.
4. **Prefill y disco**: el almacén reordenado y el catálogo de partidos (2.2) para leer menos bytes
   por token cuando el pool no cabe.

**Cómo se sabe que está:** misma continuación token a token y una tabla A/B **intercalada** en el
laboratorio. El objetivo publicado es ≤2× llama.cpp en CPU en OLMoE y gpt-oss-20b.

### 2.2 Catálogo de modelos partidos

**Cerrado (16/12/2026).** Un modelo de 100 B+ se busca, se baja y se abre desde la web sin tocar
nada a mano: GLM-4.5-Air Q4_K_M (106 B, `glm4moe`, partido en dos trozos, 68,0 GiB) en 18 min 59 s
a 64,1 MB/s, con 2,7 GiB de RAM y aviso de disco y memoria antes de empezar. Su continuación dorada
es la misma que la del testigo y que la del `.gguf` entero fusionado con `llama-gguf-split --merge`.
Quedaron hechos una fila por modelo entero con el tamaño sumado, la descarga de N ficheros con una
sola barra y la comprobación contra el modelo entero.

### 2.3 Las familias que faltan: DeepSeek-V4/V4.1 antes que Kimi

**Estado (19/12/2026): `deepseek4` está hecho** — testigo *tiny* reproducible, la familia en el
motor con paridad de ids y log-probabilidades (máximo 0,004) y el V4-Flash real a 1,0 s por token,
1,15× del testigo. Quedan `deepseek41`, `kimi-linear`, `kimi-k31` y `qwen4exp`.

| Orden | Familia | Estado | Por qué ahí |
|---|---|---|---|
| 1 | `deepseek4` → `deepseek41` | `deepseek4` **hecho**; `deepseek41` pendiente | Trae las tres piezas que **también** pide Qwen4: hyper-connections, memoria Engram (n-gramas) y atención dispersa con índice de bloques (CSA) |
| 2 | `kimi-linear` y `kimi-k31` | pendiente | El mecanismo dominante (delta net) ya está en `qwen35.rs`; K31 necesita hierro para validarse |
| 3 | `qwen4exp` | pendiente | Lo que no traiga de DeepSeek es solo su índice de atención y su plantilla |

**La condición, y no es negociable:** una familia no se escribe a ciegas. Con `deepseek4` se
cumplió con un testigo *tiny* convertido a GGUF (pesos aleatorios: la salida es basura, pero **basura
determinista**: si el grafo está bien, es la misma basura) antes de la primera línea, y después el
V4-Flash real sirvió para medir paridad y velocidad. La misma regla vale para `kimi` y `qwen4exp`.

### 2.4 Herramientas y plugins

**Estado (19/12/2026): la fase 0 está hecha.** El arnés ya se usa desde el producto: la web declara
las seis herramientas desde el catálogo del daemon —no desde el HTML—, la aprobación es una tarjeta
en el chat con **Aprobar** / **Denegar** y un plazo visible de 5 minutos, la política se elige por
espacio (solo lectura / preguntar / libre) y se recuerda, cada herramienta es un plugin con
manifiesto e interruptor, el daemon inyecta un preámbulo con lo encendido y su coste se cuenta con
el vocabulario del modelo, y cada llamada deja su rastro en la tabla `sucesos` (pestaña
**Actividad** del laboratorio).

El criterio quedó medido con `gpt-oss-20b`: **una llamada aprobada y otra denegada quedan las dos en
el acta** (`resumen.txt` escrito con 16 B; `otro.txt` sin crear); apagar `escribir_fichero` baja el
prompt de **852 a 707** tokens y las declaradas de 6 a 5; una llamada a lo apagado contesta «no
existe»; el preámbulo entra en las tres plantillas (armonía, ChatML y GLM). El modelo real se negó
a inventar la llamada apagada —el preámbulo se lo prohíbe—, así que esa rama la fijan las pruebas
del daemon y no un turno real.

**El modelo: toda herramienta es un plugin** con manifiesto (`id`, familia, nivel, `requiere`,
`por_defecto`, `peligro`, `toca`), estado por espacio e interruptor. Se declara solo lo encendido
—5-8 por turno, que es lo que un modelo local maneja— y el daemon genera el preámbulo con lo que
hay. Apagar no es denegar: lo apagado no se declara y su nombre no existe al ejecutar.

**Fase 0, bloqueante — hecha (19/12/2026)**

- Pintar `herramienta_pedida`, `herramienta_resultado` y `herramienta_fin` en el chat.
- Diálogo de aprobación con plazo visible y selector de política por espacio.
- Declarar las seis desde el catálogo, no desde el HTML.
- Acta de llamadas en SQLite, con las migraciones del esquema y copia previa (`sucesos`, esquema v4;
  la memoria del agente lo lleva a v5 y el presupuesto por espacio a v6).
- Manifiesto y `catalogo()`; estado en `plugins`; panel «Herramientas · plugins» con familias y
  coste en tokens.
- Presupuesto por encargo, hecho en #52: `[chat] pasos = 8` y `[chat] tope_tokens = 4096` de serie,
  cada espacio los puede pisar y, si el turno agota pasos o tokens, para y lo dice en la tarjeta y
  en Actividad con su número (esquema v6).
- `parar` con un permiso abierto lo cancela en el acto como `cancelada` (hecho en #53): la fila
  del acta lo dice, la llamada no se ejecuta ni cuenta como hecha y el turno termina diciéndolo.
  El plazo de cinco minutos sigue siendo para quien no contesta.
- Presets de plugins (Básico, Código, Equipo, Web, Todo), coste en tokens de cada interruptor,
  oferta de encender lo que pide `requiere` y la tarjeta del turno que ofrece activar un plugin
  apagado (hecho en #51): con eso la fase 0 queda cerrada.

**Se cumple con:** una llamada aprobada y otra denegada en el acta; apagar una herramienta la quita
del prompt y una llamada inventada contesta «no existe»; el preámbulo aparece en las tres plantillas
y su coste se cuenta con `contar`.

**Después, por dependencia y por tarea completa:**

1. **Ficheros completos:** `estado_fichero`, `listar_arbol`, `mover`, `copiar`, `borrar_fichero` y
   `borrar_carpeta` (con recibo y cuarentena; borrar es la única operación irreversible).
2. **`preguntar` y `ejecutar_verificador`:** desambiguar con una persona y disparar el comando que
   ya fijó el encargo, sin argumentos libres.
3. **`ejecutar` con jaula:** allowlist de programas, `argv` sin shell, `env_clear`, Job Object y
   timeout que mata el árbol. Es el sustrato de las dos fases siguientes.
4. **Equipo:** `app_instalada`, `listar_apps` y `proponer_instalacion` (winget tras aprobación,
   nunca en silencio).
5. **Red:** `leer_url` y `descargar` con `Nivel::Red`, allowlist de hosts y el contenido tratado
   como dato; `buscar_web` solo con proveedor decidido.
6. **Otros espacios:** concesión que caduca y se revoca, no una excepción en la jaula.
7. **Presupuesto medido y presets:** tokens por herramienta con `contar` y límite por ventana; MCP
   se evalúa después, no antes.

Cada fase se cierra con un encargo real terminado (reorganizar una carpeta, correr `git status`,
leer una URL permitida), no con una herramienta compilada.

### 2.5 GPU: kernels primero, backend después

La decisión está tomada y medida ([`07-rendimiento.md`](07-rendimiento.md#5-la-gpu-lo-que-se-gana-y-lo-que-no)):

1. **Kernels cuantizados en CPU** (Q4_K y el resto, como el `Q5_K` que ya está): son los mismos
   bloques que necesitará el kernel de GPU y ya se ganan ms/token sin GPU.
2. **Backend de GPU** (CUDA o `wgpu`) para las densas, la atención y el KV.
3. **Subir a VRAM** lo que quepa, empezando por lo que más pesa.

**Lo que no se hará:** mover el pool de gpt-oss-120b a la VRAM. Con 8 GB caben el 14 % y el techo es
el 13,2 % del tiempo. No es la palanca.

### 2.6 Distribución

**Estado (20/12/2026): el paquete de la 0.2.0 está publicado y la ficha de kariguna.com enlaza la
descarga con su huella; queda la firma pospuesta.** El ZIP (`aluna-0.2.0-win-x64.zip`) lleva su `sha256` y CRT estática, y la release
`v0.2.0` de `aluna-dist` es pública con su manifiesto de actualización: `aluna --version` lo lee
(dos segundos como mucho, sin token) y dice si hay una versión nueva. La actualización desde la
`rc2` está probada en un entorno aislado. La ficha de kariguna.com enlaza la release, el paquete y
su `sha256`.
La **firma de código** queda pospuesta (no es necesaria ahora) y la actualización automática también.

- **Instalador** (Inno Setup, por usuario, sin UAC) cuando haga falta. Hoy el ZIP es deliberado: el
  programa es una carpeta y los datos son del usuario.
- **Firma de código** (OV/EV o Azure Trusted Signing): pospuesta; quita el aviso de SmartScreen
  cuando se decida. La 0.2.0 sale sin firma y el LEEME explica cómo continuar.
- **Manifiesto de actualización propio**: hecho — un JSON público en `aluna-dist`, que se publica
  con cada release (versión, fecha, enlace, `sha256` del zip y notas) y `aluna --version` compara
  como SemVer. No consulta la API de GitHub ni lleva token: un token dentro de un `.exe` es un
  secreto regalado. La descarga y el reemplazo siguen siendo a mano.
- **`winget`** y catálogos públicos: solo con repositorio público y versión estable.

### 2.7 Usabilidad y documentación

**Estado (20/12/2026): sin medida; O6 abierto.** Las órdenes ya están escritas sin siglas y
`aluna ayuda` explica qué es un token, pero la sesión con una persona que no programa no se ha hecho.

- **La prueba con alguien que no sepa del tema.** Las órdenes ya están escritas sin siglas y `aluna
  ayuda` explica qué es un token; falta que una persona que no programa lo use y diga qué no
  entiende. Es la deuda más vieja del proyecto.
- **Pantallas de aprobación de herramientas** (2.4).
- **Un recorrido guiado** de la web para la primera vez (el modo ayuda ya tiene un recorrido de 60 s).

### 2.8 En qué release va cada cosa

Después de la `rc2` se planearon seis candidatas y la 1.0; en la práctica `rc3` y `rc4` no llegaron
a publicarse y su contenido entró en la **0.2.0**, publicada el 20/12/2026. Cada frente se publica
con sus tests y su paridad, y se cierra con su acta. El orden es de dependencia, no de calendario.

**Estado (20/12/2026):** la última publicada es la **`0.2.0`** (candidata, sin firma de código).
O2, O3 y O4 están cerrados con acta; O1 queda en parte (OLMoE 18,8 ms/paso frente a 18 y 20b
2,07-2,17× frente a 2×), O5 tiene el paquete, el manifiesto, el repositorio público y el enlace en
la ficha hechos, pero no la firma, y O6 sigue abierto. **Por eso la versión es 0.2.0 y no 1.0**: los
criterios de §4 no se cumplen enteros y se dice antes de etiquetar.

| Release | Qué entra | Se cierra cuando |
|---|---|---|
| **`rc3` · Rendimiento y determinismo** (no publicada; va en la 0.2.0) | La caché de expertos en el producto (configuración y web), gpt-oss-20b a ≤2×, OLMoE a ≤18 ms/token y la vía `i8` arreglada o retirada | O1 cumplido con A/B y los ocho ids — en parte: OLMoE 1,36× pero 18,8 ms/paso; 20b 2,07-2,17× |
| **`rc4` · Catálogo partido** (no publicada; va en la 0.2.0) | Una fila por modelo entero, descarga de N ficheros y un 100 B+ abierto sin tocar nada a mano | O3 cumplido — hecho (16/12/2026) |
| **`rc5` · Familias nuevas** | `deepseek4` con su testigo *tiny*, `kimi` y `qwen4exp` | Paridad con el *tiny* y con el real cuando se pueda — `deepseek4` hecho (19/12/2026); faltan `kimi` y `qwen4exp` |
| **`rc6` · Arnés de herramientas** | Aprobación en el chat, manifiesto de plugins, acta y memoria | Una llamada aprobada y otra denegada, las dos en el acta — O4 cumplido (19/12/2026); faltan las fases siguientes de 2.4 |
| **`rc7` · GPU** | Backend completo (atención y KV) o el alcance decidido con número | Medido, con A/B y paridad |
| **`rc8` · Distribución y uso** | Firma, actualizador propio, `aluna-dist` público y la prueba con alguien que no programa | O5 y O6 |
| **`0.2.0`** | Candidata: publica lo que hay y declara lo que falta | Publicada el 20/12/2026 sin firma de código; O1 en parte y O6 abierto declarados |
| **`1.0.0`** | Lo que falta de O1, la firma de código y la prueba con alguien que no programa | Cuando §4 se cumpla entero |

La velocidad va primero porque un motor correcto que tarda cuatro veces más no se usa; las
herramientas van antes de pedirle a nadie que lo use a diario; y la distribución se cierra la última,
cuando lo que se distribuye ya está terminado. Ninguna de estas releases adelanta el número de la
siguiente: si un frente no cierra su criterio, la release sale sin él y el criterio sigue abierto.

---

## 3. Lo que se ha descartado, y por qué

| Descartado | Razón |
|---|---|
| **Kernel MXFP4 propio** | Medido dos veces: 26 % más lento en el 20B y 6 % en el 120B caliente. Se borró con su prueba |
| **GPU para el 120B** | 14 % del pool en 8 GB; techo del 13,2 %. El disco es 15× más lento que el PCIe |
| **Reordenar el `.gguf` «a ojo»** | La mejora del 67 % era la caché del disco, no el formato. Con el disco asentado, era más lento. Solo compensa el almacén contiguo completo |
| **La consola como interfaz principal** | Se descontinúa: la web es la única interfaz mantenida. La TUI se retiró del paquete; el código se conserva en el repositorio y `--consola` solo contesta que está descontinuada |
| **Un framework web / Electron / Tauri** | Cinco rutas y SSE no justifican un árbol de dependencias ni un runtime. HTML/CSS/JS incrustados y un servidor de 400 líneas |
| **`serde` en el protocolo** | 2 MiB de binario para trece eventos. Se escribe a mano y se prueba |
| **Actualización automática vía GitHub** | Un token en el binario es un secreto regalado. Se hará con un manifiesto propio |
| **Modelos en la nube** | El proyecto es local por definición. Queda para «algún día», no para esta fase |
| **Cobrar por el producto** | No hay producto que vender: el motor es gratis para uso no comercial y el uso comercial se negocia aparte, con una licencia |

---

## 4. Qué haría falta para llamarlo 1.0

No es una promesa de fechas; es el criterio. **Estado (20/12/2026, con la 0.2.0 publicada como
candidata):** O2, O3 y O4 cerrados; O1 en parte (OLMoE 18,8 ms/paso frente a 18 y 20b 2,07-2,17×
frente a 2×); O5 con el paquete, el manifiesto, la actualización desde la rc2 y el enlace en la
ficha hechos, **sin firma de código por decisión del 20/12/2026**; O6 abierto. La 0.2.0 salió con
estas deudas declaradas en sus notas y en el acta; **la 1.0 no se etiqueta hasta que §4 se cumpla
entero**.

1. **Rendimiento**: ≤2× llama.cpp en CPU en los modelos que caben en RAM, y una mejora medida en los
   que leen del disco. Es el primer criterio, no el último. El ≤18 de OLMoE se juzga contra el
   testigo de la misma ventana, y solo cuando ese testigo baja de 18 (el 19/12 bajó a 13,82 y Aluna
   se quedó en 18,8: no se cumple).
2. **Catálogo de modelos partidos** (2.2): un modelo de 100 B+ descargable y abrible sin tocar
   nada a mano — **hecho** (16/12/2026).
3. **Herramientas usables** (2.4): plugins con manifiesto e interruptor, pantalla de aprobación,
   resultado a la vista y presupuesto medido — **hecho** (19/12/2026); las fases siguientes siguen
   en 2.4.
4. **Un paquete y una actualización que no dé miedo** — hecho en la 0.2.0: ZIP con su manifiesto,
   canal público y actualización desde la rc2 probada; **la firma de código queda pospuesta**.
5. **Una prueba con usuarios reales** que no sepan del tema, con los arreglos hechos — pendiente.
6. **Cero regresiones** en los ocho ids dorados y en las pruebas de perplejidad.

La velocidad **sí** es criterio de 1.0 y se prioriza: sin ella el motor es una demostración, no una
herramienta. Lo que no se negocia es la corrección: cada optimización conserva la comparación token
a token y su medida A/B intercalada.

## 5. Riesgos, por orden de probabilidad

1. **El préstamo en Rust.** El refactor del motor se atascó ahí; se resolvió con `Piezas` (campos
   sueltos, no `&mut Modelo`). La próxima familia grande volverá a chocar.
2. **Una salida que se mueve sin que nadie mire.** El refactor tocó siete familias a la vez. Sin la
   comparación token a token con los cuatro modelos en disco, un cambio de milésimas en el orden de
   las sumas se descubre tres semanas después.
3. **Escribir una familia sin poder validarla.** Es lo que costó caro con MXFP4. La regla del
   testigo *tiny* existe por eso.
4. **El disco.** Las medidas varían un 10-20 % entre pasadas. Un «antes y después» sin A/B
   intercalado es una anécdota.

---

## 6. Cómo se propone un cambio

- **Abre un issue** con el caso: qué modelo, qué familia, qué medida y con qué comando.
- **Para una familia nueva:** el `.gguf` que se puede validar aquí, el grafo leído de la tarjeta y
  la comparación contra llama.cpp que se espera.
- **Para una optimización:** la medida de antes y la de después, con el mismo fichero, la misma
  caché y A/B intercalado. Si el resultado cambia, no es una optimización: es otra cosa.

La regla del proyecto, en una línea: **si no se puede medir, no se promete; si no coincide con el
testigo, no cuenta.**
