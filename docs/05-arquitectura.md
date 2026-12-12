# Arquitectura

## La forma general

Aluna es un **workspace de Cargo con 17 crates**. Cada uno tiene una responsabilidad y no puede
invadir la del vecino: el motor no sabe de HTTP, la web no abre SQLite, el catálogo no dibuja
nada. Esa disciplina es lo que permite probar el motor sin interfaz y la interfaz sin motor.

```mermaid
flowchart TB
    subgraph Entrada
        CLI[aluna.exe · CLI]
        IF[aluna-interfaces.exe]
    end
    subgraph Interfaces
        WEB[aluna-daemon · web + HTTP]
        TUI[aluna-consola · TUI]
    end
    subgraph Núcleo
        MOT[aluna-motor]
        PLAN[aluna-planner]
        CACHE[aluna-cache]
        STORE[aluna-store]
        GGUF[aluna-gguf]
        REPACK[aluna-repack]
    end
    subgraph Base
        CORE[aluna-core]
        PANT[aluna-pantalla]
        HW[aluna-hwprobe]
        CONF[aluna-config]
        SES[aluna-sesiones]
        MOD[aluna-modelos]
        API[aluna-api]
    end
    IF --> WEB
    IF --> TUI
    WEB --> SES
    WEB --> MOD
    WEB --> CONF
    WEB --> API
    TUI --> API
    API <--> MOT
    MOT --> STORE
    MOT --> GGUF
    MOT --> PLAN
    MOT --> CACHE
    MOT --> REPACK
    STORE --> CORE
    GGUF --> STORE
    PLAN --> CACHE
    PLAN --> HW
    STORE --> HW
    MOT --> HW
    MOD --> API
```

## Los crates, uno a uno

| Crate | Tipo | Responsabilidad |
|---|---|---|
| `aluna-core` | lib | Tipos compartidos, modelo de coste, búferes alineados. **Cero dependencias externas** |
| `aluna-pantalla` | lib | Cómo se escribe en pantalla: tablas, bloques, números. `comfy-table` y el color |
| `aluna-hwprobe` | lib + `aluna-probe` | Mide el equipo: RAM, disco, ISA, VRAM. No cree fichas técnicas |
| `aluna-store` | lib + `aluna-moe-bench` | Índice por experto y lectura con I/O directo (`FILE_FLAG_NO_BUFFERING`) |
| `aluna-planner` | lib | Reparte entre VRAM, RAM y disco y estima ms/token con una horquilla |
| `aluna-gguf` | lib + `aluna-index` | Lector de la cabecera GGUF, partido o entero; escribe el índice |
| `aluna-cache` | lib + `aluna-cache-sim` | Caché de expertos descuantizados y simulador de aciertos |
| `aluna-repack` | lib + `aluna-repack` | Almacén reordenado: expertos contiguos, una lectura por experto |
| `aluna-motor` | lib + `aluna-motor` | El corazón: recorre capas, descuantiza, multiplica, muestrea |
| `aluna-api` | lib | La frontera motor-interfaz: eventos y órdenes, JSON por línea. **Cero dependencias** |
| `aluna-sesiones` | lib | SQLite del chat: espacios, sesiones y mensajes. `rusqlite` con `bundled` |
| `aluna-modelos` | lib | Catálogo, búsqueda en Hugging Face y descarga. Sin interfaz |
| `aluna-config` | lib | El `.cfg`: claves, valores y error con número de línea |
| `aluna-consola` | lib | La TUI con `ratatui`, descontinuada: el código se conserva y no se compila |
| `aluna-daemon` | lib | El proceso de fondo: motor, base, carpetas, descargas y web |
| `aluna-interfaces` | bin | `aluna-interfaces.exe`: arranca el daemon y sirve la web |
| `aluna-cli` | bin | `aluna.exe`: sondeo, ficha de un `.gguf`, ayuda y órdenes sueltas |

Dos decisiones de dependencias que se ven en la tabla:

- **`aluna-core` y `aluna-api` no tienen ninguna dependencia externa.** Se pueden leer, probar y
  auditar sin arrastrar un árbol de crates. En `aluna-api` es deliberado: un `serde` con `derive`
  son unos 2 MiB de binario para escribir trece eventos y once órdenes; el protocolo se escribe a
  mano.
- **`aluna-sesiones` compila SQLite dentro** (`rusqlite` con `bundled`). No hay servidor, no hay
  DLL, no hay instalación: un archivo.

## Los tres procesos (y por qué hay más de uno)

```
aluna-interfaces.exe   ← lo que abres (web + TUI)
      │
      ├── aluna-daemon    (hilos: HTTP, motor, herramientas, descargas)
      │        │
      │        └── aluna-motor.exe   (el proceso que carga el modelo)
      │
      └── aluna-consola   (descontinuada: fuera del paquete, no se compila)
```

- **El motor va en su propio proceso.** Un modelo de 60 GB tarda minutos en cargarse y ocupa toda
  la RAM. Si la interfaz se cierra o se cuelga, el motor puede seguir con el modelo cargado y la
  siguiente sesión se lo encuentra listo. `aluna-interfaces` lo busca al lado del `.exe` y lo lanza
  si no está.
- **El daemon no calcula.** Reparte órdenes, guarda en SQLite, sirve la web y ejecuta herramientas.
  El cálculo es del motor.
- **La TUI es opcional.** Comparte la misma API que la web, así que no hay dos comportamientos.

Hay una trampa de esta arquitectura, escrita porque costó una sesión: **un motor que sobrevive a la
interfaz se hereda**. `conectar_o_lanzar` prueba el puerto antes de lanzar; si hay un motor viejo
escuchando, la sesión nueva habla con la compilación anterior. Por eso la interfaz mata el suyo al
cerrarse y el motor se cierra a los 15 s sin clientes.

## La frontera: `aluna-api`

El motor y la interfaz no comparten memoria ni tipos de Rust. Hablan por un **socket TCP local** y
un protocolo de **una línea JSON por mensaje**, con un campo `v` de versión.

- **Órdenes** (interfaz → motor): cargar un modelo, conversar, contar tokens sin gastarlos, parar,
  ajustar la caché, pedir el plan, tokenizar, activar el perfilado, apagar.
- **Eventos** (motor → interfaz): perfil del equipo, progreso de carga, avance del prefill, cada
  token con su tiempo, medidas por fase, llamada a herramienta, fin, error.

Por qué así y no una librería enlazada:

1. **El motor sobrevive a la interfaz.** Con una llamada en el mismo proceso, cerrar la web se
   lleva el modelo.
2. **La interfaz no le quita memoria al motor.** El invariante del diseño: la web y la TUI no
   reservan los gigabytes que necesita la caché de expertos.
3. **Se puede probar con `nc` o con un cliente de veinte líneas.** El ejemplo de `aluna-api` es
   justo eso.

## La web

No hay framework, ni Node, ni build. El daemon sirve **recursos incrustados en el binario** con
`include_str!`: `chat.html`, `lab.html`, `modelos.html`, `texto.html`, `web.css`, `ayuda.js` y los
logos. El servidor HTTP está escrito a mano sobre `TcpListener` (`aluna-daemon/src/http.rs`), en
hilos del sistema.

- `GET /eventos` es **SSE** (Server-Sent Events): el navegador recibe los eventos del motor según
  llegan.
- `POST /orden` manda una orden y devuelve el acuse.
- `POST /carpeta/elegir` abre el diálogo de carpetas de Windows.
- `/modelos/*` resuelve catálogo, descargas, borrado y carpetas.

El estado de la interfaz no se guarda en el navegador: la fuente de verdad es el daemon. Si
recargas, vuelves a lo que hay.

## El motor por dentro

```mermaid
flowchart LR
    A[token] --> B[embedding]
    B --> C{por capa}
    C --> D[atención + RoPE]
    D --> E[router]
    E --> F[expertos: leer, descuantizar, multiplicar]
    F --> G[residual]
    G --> C
    C --> H[out_norm]
    H --> I[cabeza]
    I --> J[muestreo]
    J --> K[siguiente token]
```

Los módulos que importan:

| Módulo | Qué hace |
|---|---|
| `esqueleto.rs` | El bucle común: embeber, capas, residual, `out_norm`, cabeza, perfil |
| `gptoss.rs`, `qwen3.rs`, `qwen35.rs`, `glm.rs`, `mixtral.rs`, `deepseek2.rs`, `modelo.rs` | Una capa por familia; lo que las distingue |
| `ops.rs` | `top_k`, softmax de expertos, productos, matmul por lotes |
| `bloques.rs` | Multiplicar desde bloques cuantizados, con `int8` y prefetch |
| `mapa.rs` | El mapa de bloques por filas |
| `descuant.rs` | Descuantización a mano de cada tipo (1.279 líneas con sus pruebas) |
| `simd.rs` | Kernels AVX2 (Q5_K, `int8`, cuantización de la entrada) |
| `carga.rs` | Pedir un tensor, en un solo sitio |
| `perfil.rs` | Las fases del token: quién gastó qué |
| `cache.rs` (en `aluna-cache`) | Expertos descuantizados en RAM, LRU o LFU |

El refactor del 5/12/2026 dejó **un solo bucle** y **siete capas**: `Familia::capa` recibe las
piezas sueltas en `Piezas` (motor, rope, KV, perfil, observación, posición, caché, trozo) en vez
de `&mut Modelo`, porque el cuerpo de la familia vive dentro de `Modelo::capas` y el préstamo no
compila de otra forma. Antes había cinco copias del bucle; ahora hay una.

## El almacenamiento

| Pieza | Qué es |
|---|---|
| `.gguf` | El modelo original, tal como se descarga. No se modifica nunca |
| `.idx` | Índice por experto, formato 4: `(trozo, offset, largo)` y tamaño de cada fichero |
| almacén `.bin` + `.bin.idx` | Opcional: expertos contiguos, una lectura por experto (`aluna-repack`) |
| `.parte` | Descarga a medias, reanudable |
| `aluna.db` | SQLite: espacios, sesiones, mensajes, versiones de documento |

Un `.gguf` partido se abre igual: `gguf::leer` junta las cabeceras de los N trozos en una tabla de
tensores, cada uno recordando su fichero; `ExpertReader::open_trozos` abre un `File` por trozo y
**rechaza** un índice partido en el lector simple en vez de leer del primero. Los índices de
versiones anteriores no se leen: dan «versión desconocida» y se rehacen en segundos con
`aluna-index`; el `.bin` no se toca.

## El flujo de un turno

1. La web manda `POST /orden {conversar, mensajes, herramientas, muestreo, plantilla}`.
2. El daemon guarda tu mensaje en SQLite y arma el contexto: con `Contar` sabe cuántos tokens
   gasta **sin ejecutar** el modelo y recorta el historial a la ventana.
3. Manda la orden al motor por el socket.
4. El motor hace el prefill (agrupado por capas), emite `PrefillAvance` y luego un `Token` por cada
   pieza, con su tiempo.
5. El daemon reenvía los eventos por SSE y, al `Fin`, guarda la respuesta.
6. Las medidas quedan asociadas al turno y se ven en la tarjeta derecha y en el laboratorio.

Si el turno termina en una llamada a herramienta, el daemon la ejecuta (registro, jaula, política),
mete el resultado como un mensaje más y vuelve a llamar al motor. El bucle tiene plazo y un tope de
pasos.

## Decisiones, y su porqué

| Decisión | Por qué |
|---|---|
| **Rust** | El proyecto mide memoria y ms/token; un GC en medio de una lectura de 3 MB por experto es una variable que no se quiere. Y `unsafe` acotado es auditable |
| **Sin runtime async** | El trabajo es CPU y disco; hilos del sistema y un `AtomicBool` de parada bastan. Un executor añade una capa que no se mide |
| **Sin `serde` en el protocolo** | 2 MiB de binario y una dependencia para un formato de trece eventos. Se escribe a mano y se prueba |
| **Sin framework web** | Cinco rutas y SSE. Un framework trae un árbol de dependencias y un servidor que no se necesita |
| **HTML/CSS/JS incrustados** | Un `.exe` y nada más: sin `node_modules`, sin build, sin carpetas que se pierdan |
| **SQLite embebido** | Un archivo, transacciones y WAL, con claves foráneas. Sin servidor ni permisos |
| **ZIP portable, no instalador** | El programa es una carpeta; los modelos y las conversaciones son del usuario y no se borran al desinstalar |
| **Un modelo por proceso** | Dos motores no caben en la RAM. El segundo arranque falla con un aviso claro, no con OOM |
| **El motor no ejecuta herramientas** | La jaula y la política viven donde vive el usuario y la base, no donde vive el cálculo |

## Lo que la arquitectura todavía no tiene

- **Backend de GPU.** No hay `wgpu`, `cuda` ni `vulkan`. Se mide la VRAM, no se usa (ver
  [`07-rendimiento.md`](07-rendimiento.md)).
- **Jerarquía de tres niveles en marcha.** El plan la calcula; el motor todavía lee del fichero y
  cachea en RAM. No hay migración de expertos entre VRAM, RAM y disco durante la generación.
- **API compatible con OpenAI.** El protocolo es propio y no hay servidor HTTP de inferencia más
  allá del que sirve la web.
- **Multiusuario.** Un motor, un usuario, `127.0.0.1`.

## Cómo se prueba

En el repositorio de desarrollo:

| Instrumento | Qué fija |
|---|---|
| `cargo test --workspace` | **503 pruebas, 32 de ellas pesadas.** Tipos, descuantización bloque a bloque, índice, protocolo, rutas HTTP, plantillas y capas |
| Pruebas `#[ignore]` | Las pesadas: prefill agrupado contra token a token, perplejidad, comparaciones de familia. Se corren a mano en release |
| El oráculo (`aluna-oraculo`) | Descuantizar y comparar con el valor original; si pasa de medio paso, fallo |
| El testigo | llama.cpp con el mismo fichero y los mismos ids: mismos tokens o la misma perplejidad (la diferencia es del arnés) |
| Los ids dorados | Cada familia tiene una continuación medida y guardada; un cambio en el grafo la mueve y el test falla |

La regla de método: **primero la operación, después el testigo.** La operación se escribe desde la
tarjeta del modelo, las formas de los tensores y una prueba a lápiz; el código de llama.cpp se abre
después, y solo para lo que la cabecera no contesta. Así el port no se convierte en un calco, y se
nota: `aluna-motor` no tiene grafo ni tensores de ggml, recorre `Vec<f32>` con kernels por filas.
