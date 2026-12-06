# Roadmap

> **Dónde está:** `v0.1.0-rc1`, 6 de diciembre de 2026. El motor recorre siete familias, la web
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

El hito que resume estas tres semanas: **el motor calcula lo mismo que llama.cpp en las siete
familias**, y cada familia tiene su id dorado en los tests.

---

## 2. Lo siguiente, en orden

### 2.1 Catálogo de modelos partidos (el más rentable)

El lector ya recorre un `.gguf` partido en N trozos y el índice ya dice en qué trozo vive cada
experto. Lo que falta es la mitad del catálogo:

- `Remoto` lleva **un** fichero; necesita `partes` o la lista de `siblings` de la ficha.
- `busqueda::filas_de_repo` tira los modelos partidos a propósito; hay que ofrecer **una fila por
  modelo entero**, con el tamaño sumado.
- `Descarga` lanza un `curl` por fichero; necesita N ficheros con una sola barra y una fracción
  calculada sobre la suma.

**Por qué primero:** convierte «no cabe por tamaño» en «no cabe por RAM», que es la única restricción
que debería haber. Desbloquea todos los MoE de 100 B o más.

**Cómo se sabe que está:** `llama-gguf-split` sobre un `.gguf` ya en disco, y la misma continuación
y la misma carga útil que el entero.

### 2.2 Las familias que faltan: DeepSeek-V4/V4.1 antes que Kimi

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

### 2.3 Herramientas: del registro a la pantalla

El daemon ya ejecuta (`listar`, `leer_fichero`, `buscar`, `escribir_fichero`, `aplicar_parche`,
`crear_carpeta`), con jaula y política. Lo que falta, en fases:

1. **El arnés visible y el catálogo de plugins** (bloqueante): ver qué herramientas hay, cuáles
   están declaradas y qué sabe el modelo de ellas.
2. **El laboratorio de la base**: cuatro vistas del turno y de la base, sin escribir SQL.
3. **Ficheros completos**: leer por tramos, escribir, parchear con verificación.
4. **Preguntar y verificar**: la pantalla que aprueba, con plazo y con el resultado a la vista.
5. **Ejecutar con jaula**: procesos, con límites y sin red por defecto.
6. **El equipo y la red, con lista blanca**: lo último, porque es lo que más superficie abre.
7. **Presupuesto medido y presets**: cuánto cuesta cada herramienta en tokens y en tiempo.

**Por qué en ese orden:** sin el arnés visible no se puede depurar una herramienta, y sin la
pantalla de aprobación no se puede usar `preguntar` con una persona delante.

### 2.4 GPU: kernels primero, backend después

La decisión está tomada y medida ([`07-rendimiento.md`](07-rendimiento.md#5-la-gpu-lo-que-se-gana-y-lo-que-no)):

1. **Kernels cuantizados en CPU** (Q4_K y el resto, como el `Q5_K` que ya está): son los mismos
   bloques que necesitará el kernel de GPU y ya se ganan ms/token sin GPU.
2. **Backend de GPU** (CUDA o `wgpu`) para las densas, la atención y el KV.
3. **Subir a VRAM** lo que quepa, empezando por lo que más pesa.

**Lo que no se hará:** mover el pool de gpt-oss-120b a la VRAM. Con 8 GB caben el 14 % y el techo es
el 13,2 % del tiempo. No es la palanca.

### 2.5 Distribución

- **Instalador** (Inno Setup, por usuario, sin UAC) cuando haya versión estable. Hoy el ZIP es
  deliberado: el programa es una carpeta y los datos son del usuario.
- **Firma de código** (OV/EV o Azure Trusted Signing): quita el aviso de SmartScreen.
- **Manifiesto de actualización propio** (un JSON en un dominio del proyecto). Nunca consultar la
  API de GitHub desde el binario: un token dentro de un `.exe` es un secreto regalado.
- **`winget`** y catálogos públicos: solo con repositorio público y versión estable.

### 2.6 Usabilidad y documentación

- **La prueba con alguien que no sepa del tema.** Las órdenes ya están escritas sin siglas y `aluna
  ayuda` explica qué es un token; falta que una persona que no programa lo use y diga qué no
  entiende. Es la deuda más vieja del proyecto.
- **Pantallas de aprobación de herramientas** (2.3.4).
- **Un recorrido guiado** de la web para la primera vez (el modo ayuda ya tiene un recorrido de 60 s).

---

## 3. Lo que se ha descartado, y por qué

| Descartado | Razón |
|---|---|
| **Kernel MXFP4 propio** | Medido dos veces: 26 % más lento en el 20B y 6 % en el 120B caliente. Se borró con su prueba |
| **GPU para el 120B** | 14 % del pool en 8 GB; techo del 13,2 %. El disco es 15× más lento que el PCIe |
| **Reordenar el `.gguf` «a ojo»** | La mejora del 67 % era la caché del disco, no el formato. Con el disco asentado, era más lento. Solo compensa el almacén contiguo completo |
| **La consola como interfaz principal** | Se descontinúa: la web es la única interfaz mantenida. La TUI sigue con `--consola`, pero no recibe trabajo nuevo |
| **Un framework web / Electron / Tauri** | Cinco rutas y SSE no justifican un árbol de dependencias ni un runtime. HTML/CSS/JS incrustados y un servidor de 400 líneas |
| **`serde` en el protocolo** | 2 MiB de binario para trece eventos. Se escribe a mano y se prueba |
| **Actualización automática vía GitHub** | Un token en el binario es un secreto regalado. Se hará con un manifiesto propio |
| **Modelos en la nube** | El proyecto es local por definición. Queda para «algún día», no para esta fase |
| **Cobrar por el producto** | No hay producto que vender: el motor es gratis para uso no comercial y el uso comercial se negocia aparte, con una licencia |

---

## 4. Qué haría falta para llamarlo 1.0

No es una promesa de fechas; es el criterio.

1. **Catálogo de modelos partidos** (2.1): un modelo de 100 B+ descargable y abrible sin tocar
   nada a mano.
2. **Herramientas usables**: pantalla de aprobación, resultado a la vista y presupuesto medido.
3. **Un paquete firmado** y una actualización que no dé miedo.
4. **Una prueba con usuarios reales** que no sepan del tema, con los arreglos hechos.
5. **Cero regresiones** en los siete ids dorados y en las pruebas de perplejidad.

La velocidad **no** es criterio de 1.0. Es criterio de 1.x: primero que sea correcto y usable;
después, que sea rápido.

---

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
