# Roadmap

> **Dónde está:** `v0.1.0-rc2`, 12 de diciembre de 2026. El motor recorre siete familias, la web
> está completa para uso local y el paquete de Windows se arma solo. No hay versión estable.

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

El hito que resume estas tres semanas: **el motor calcula lo mismo que llama.cpp en las siete
familias**, y cada familia tiene su id dorado en los tests.

---

## 2. Lo siguiente, en orden

**La velocidad es el primer criterio.** Un motor que coincide con llama.cpp pero tarda varias veces
más no sirve para conversar; el resto se ordena por dependencia y por tarea completa.

### 2.1 Rendimiento: cerrar la brecha con llama.cpp (primero)

Punto de partida medido: OLMoE en **28-29 ms/token** frente a 18,7 de llama.cpp en CPU (≈1,5×);
gpt-oss-20b en **235-237** frente a 52 (≈4,5×); y cuando el modelo no cabe en memoria, manda el
disco. Objetivo de la fase: **≤2×** en los modelos que caben en RAM y una mejora medida en los que
leen del disco.

En este orden:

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

El lector ya recorre un `.gguf` partido en N trozos y el índice ya dice en qué trozo vive cada
experto. Lo que falta es la mitad del catálogo:

- `Remoto` lleva **un** fichero; necesita `partes` o la lista de `siblings` de la ficha.
- `busqueda::filas_de_repo` tira los modelos partidos a propósito; hay que ofrecer **una fila por
  modelo entero**, con el tamaño sumado.
- `Descarga` lanza un `curl` por fichero; necesita N ficheros con una sola barra y una fracción
  calculada sobre la suma.

**Por qué ahora:** convierte «no cabe por tamaño» en «no cabe por RAM», que es la única restricción
que debería haber. Desbloquea todos los MoE de 100 B o más y es parte del rendimiento: sin partir,
el modelo no entra ni leyendo del disco.

**Cómo se sabe que está:** `llama-gguf-split` sobre un `.gguf` ya en disco, y la misma continuación
y la misma carga útil que el entero.

### 2.3 Las familias que faltan: DeepSeek-V4/V4.1 antes que Kimi

| Orden | Familia | Por qué ahí |
|---|---|---|
| 1 | `deepseek4` → `deepseek41` | Trae las tres piezas que **también** pide Qwen4: hyper-connections, memoria Engram (n-gramas) y atención dispersa con índice de bloques (CSA) |
| 2 | `kimi-linear` y `kimi-k31` | El mecanismo dominante (delta net) ya está en `qwen35.rs`; K31 necesita hierro para validarse |
| 3 | `qwen4exp` | Lo que no traiga de DeepSeek es solo su índice de atención y su plantilla |

**La condición, y no es negociable:** `deepseek4` **no se puede validar con el modelo real en este
equipo** —el cuantizado más pequeño publicado son 340 GiB partidos en 10 ficheros—. Antes de la
primera línea hay que montar un testigo a escala pequeña: un modelo *tiny* convertido a GGUF y
comparado contra él. Con pesos aleatorios la salida es basura, pero **basura determinista**: si el
grafo está bien, es la misma basura.

### 2.4 Herramientas y plugins

El arnés ya ejecuta seis herramientas, pero el producto no las usa: la web declara tres, nadie
cambia la política, la aprobación no se pinta y el acta no se guarda. **Cerrar eso es bloqueante**:
cada herramienta nueva sin ese sustrato es un privilegio que nadie puede ver ni retirar.

**El modelo: toda herramienta es un plugin** con manifiesto (`id`, familia, nivel, `requiere`,
`por_defecto`, `peligro`, `toca`), estado por espacio e interruptor. Se declara solo lo encendido
—5-8 por turno, que es lo que un modelo local maneja— y el daemon genera el preámbulo con lo que
hay. Apagar no es denegar: lo apagado no se declara y su nombre no existe al ejecutar.

**Fase 0, bloqueante**

- Pintar `herramienta_pedida`, `herramienta_resultado` y `herramienta_fin` en el chat.
- Diálogo de aprobación con plazo visible y selector de política por espacio.
- Declarar las seis desde el catálogo, no desde el HTML.
- Acta de llamadas en SQLite, con la primera migración del esquema y copia previa.
- Manifiesto y `catalogo()`; estado en `plugins`; panel «Herramientas · plugins» con familias,
  presets, coste en tokens y el botón de activar cuando el turno pide algo apagado.

**Se cierra cuando:** una llamada aprobada y otra denegada quedan las dos en el acta; apagar una
herramienta la quita del prompt y una llamada inventada contesta «no existe»; el preámbulo aparece
en las tres plantillas y su coste se cuenta.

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

- **Instalador** (Inno Setup, por usuario, sin UAC) cuando haya versión estable. Hoy el ZIP es
  deliberado: el programa es una carpeta y los datos son del usuario.
- **Firma de código** (OV/EV o Azure Trusted Signing): quita el aviso de SmartScreen.
- **Manifiesto de actualización propio** (un JSON en un dominio del proyecto). Nunca consultar la
  API de GitHub desde el binario: un token dentro de un `.exe` es un secreto regalado.
- **`winget`** y catálogos públicos: solo con repositorio público y versión estable.

### 2.7 Usabilidad y documentación

- **La prueba con alguien que no sepa del tema.** Las órdenes ya están escritas sin siglas y `aluna
  ayuda` explica qué es un token; falta que una persona que no programa lo use y diga qué no
  entiende. Es la deuda más vieja del proyecto.
- **Pantallas de aprobación de herramientas** (2.4).
- **Un recorrido guiado** de la web para la primera vez (el modo ayuda ya tiene un recorrido de 60 s).

### 2.8 En qué release va cada cosa

Después de la `rc2` vienen seis candidatas y la 1.0\. Cada una agrupa un frente, se publica con sus
tests y su paridad, y se cierra con su acta. El orden es de dependencia, no de calendario.

| Release | Qué entra | Se cierra cuando |
|---|---|---|
| **`rc3` · Rendimiento y determinismo** | La caché de expertos en el producto (configuración y web), gpt-oss-20b a ≤2×, OLMoE a ≤18 ms/token y la vía `i8` arreglada o retirada | O1 cumplido con A/B y los siete ids |
| **`rc4` · Catálogo partido** | Una fila por modelo entero, descarga de N ficheros y un 100 B+ abierto sin tocar nada a mano | O3 cumplido |
| **`rc5` · Familias nuevas** | `deepseek4` con su testigo *tiny*, `kimi` y `qwen4exp` | Paridad con el *tiny* y con el real cuando se pueda |
| **`rc6` · Arnés de herramientas** | Aprobación en el chat, manifiesto de plugins, acta y memoria | Una llamada aprobada y otra denegada, las dos en el acta |
| **`rc7` · GPU** | Backend completo (atención y KV) o el alcance decidido con número | Medido, con A/B y paridad |
| **`rc8` · Distribución y uso** | Firma, actualizador propio, `aluna-dist` público y la prueba con alguien que no programa | O5 y O6 |
| **`1.0.0`** | Nada nuevo: cerrar los seis criterios con su acta y el marcador final | O1–O6 |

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

No es una promesa de fechas; es el criterio.

1. **Rendimiento**: ≤2× llama.cpp en CPU en los modelos que caben en RAM, y una mejora medida en los
   que leen del disco. Es el primer criterio, no el último.
2. **Catálogo de modelos partidos** (2.2): un modelo de 100 B+ descargable y abrible sin tocar
   nada a mano.
3. **Herramientas usables** (2.4): plugins con manifiesto e interruptor, pantalla de aprobación,
   resultado a la vista y presupuesto medido.
4. **Un paquete firmado** y una actualización que no dé miedo.
5. **Una prueba con usuarios reales** que no sepan del tema, con los arreglos hechos.
6. **Cero regresiones** en los siete ids dorados y en las pruebas de perplejidad.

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
