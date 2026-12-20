# Qué es Aluna

## El problema

Un modelo de lenguaje grande no cabe en un ordenador normal. Uno de 120.000 millones de parámetros
ocupa unos 60 GB en cuantización de 4 bits; un portátil tiene 16 o 32 GB de memoria y una tarjeta
gráfica de 8. La respuesta habitual es la nube: alquilar una máquina con memoria de sobra y pagar
por token. La respuesta de Aluna es la contraria: **ejecutarlo aquí, trayendo del disco solo la
parte del modelo que hace falta en cada palabra**.

Que eso sea posible no es magia: depende de cómo esté construido el modelo.

## La idea

Los modelos **MoE** (*mixture of experts*, mezcla de expertos) están divididos en grupos de
parámetros llamados expertos. Para cada token, un pequeño mecanismo —el **router**— elige unos
pocos y los demás no se tocan. gpt-oss-120b tiene 128 expertos por capa y usa 4; OLMoE tiene 64 y
usa 8; Qwen3.6 tiene 256 y usa 8 más uno compartido.

Eso cambia la cuenta: un modelo enorme puede mover solo una fracción de sus pesos por palabra. Y
lo que no se mueve **puede quedarse en el disco**.

Aluna es el programa que hace ese viaje: lee del `.gguf` exactamente los expertos que el router
pide, los descuantiza, los multiplica, los olvida y sigue con la capa siguiente. Alrededor hay una
aplicación —chat, espacios, historial, un laboratorio de medidas— para que eso se pueda usar y
ver, no solo medir.

> **La frase que resume el proyecto:** SSD, RAM y VRAM son una sola jerarquía de memoria, y la
> unidad de reparto es el experto, no el fichero.

Hoy la jerarquía está **a medias**: el planificador calcula el reparto y el motor lee del fichero
con una caché de memoria, pero todavía no obedece un reparto de tres niveles a la vez. Lo que sí
está hecho es la parte difícil de comprobar: que el motor calcula **lo mismo** que llama.cpp.

## Lo que se ha demostrado

Esto no es un prototipo que «escribe cosas que suenan bien». Se valida contra el programa de
referencia del sector, con tres instrumentos:

1. **Token a token.** Se le da a llama.cpp y a Aluna la misma secuencia de tokens, en modo greedy
   (sin azar), y tienen que continuar con **los mismos identificadores, uno a uno**. Pasa en las
   ocho familias.
2. **Perplejidad.** Para textos largos, donde un empate se rompe al otro lado y la comparación
   token a token deja de ser fiable, se mide cuánto se sorprenden los dos con el mismo texto. Las
   diferencias medidas van del −0,6 % (Mixtral) al −5,6 % (gpt-oss), y **no crecen con la
   longitud**: es un sesgo del arnés, no una deriva.
3. **El oráculo.** Se descodifica un número del fichero y se compara con el valor original del
   modelo. Si la diferencia pasa de medio paso de cuantización, hay un fallo. No vale «se parece».

Con gpt-oss-120b, el modelo objetivo, la coincidencia es literal: misma entrada de once tokens,
misma salida `analysisWe need to answer:`, mismos identificadores. Con Qwen3 y Qwen3.6, veinticuatro
tokens idénticos. Con DeepSeek-V2-Lite, `[8913, 13, 185, 185, 549]`. Con Mixtral, ocho de ocho. Con DeepSeek-V4
(su testigo *tiny*), ocho continuaciones iguales y log-probabilidades dentro de 0,004.

## Qué hace que esto sea distinto de «otro motor de inferencia»

- **Está construido para el disco.** El índice es por experto, la lectura es con I/O directo, el
  almacén reordenado junta los trozos de un experto y la multiplicación se hace desde los bloques
  cuantizados, sin materializar la matriz en `f32`. El formato de almacenamiento y el reparto son
  parte del producto, no un detalle de implementación.
- **Mide su propio equipo.** Antes de prometer nada, `aluna-probe` mide la RAM, el disco y la ISA.
  Las fichas técnicas se equivocan: en este equipo la RAM daba un 19 % menos de lo anunciado y el
  SSD un 48 % menos. Planificar con los números del catálogo produce planes bonitos y falsos.
- **Dice lo que no sabe.** Si una caché acierta cero, el laboratorio escribe «sin accesos» y explica
  por qué, en vez de enseñar un 0 % engañoso. Si una medida no existe, el campo queda vacío con
  una nota. Es una regla de producto, no un estilo.
- **No depende de nada.** El paquete no lleva Visual C++, ni CUDA, ni Python. Es un zip de 3,9 MB
  con tres `.exe`, una configuración y un LEEME. No escribe en el registro ni pide administrador.
- **Todo es local.** La web escucha en `127.0.0.1`. No hay cuenta, ni telemetría, ni una petición
  a internet salvo la que tú pidas: buscar en Hugging Face o descargar un modelo.

## Lo que no hace

Esta lista importa tanto como la anterior. Si algo de aquí es lo que buscas, Aluna todavía no es
tu herramienta.

- **No usa la GPU para calcular.** Se mide cuánta VRAM hay y a qué velocidad se mueve, pero el
  cálculo es todo de procesador. No hay backend CUDA, Vulkan ni Metal. La decisión está tomada y
  documentada en [`07-rendimiento.md`](07-rendimiento.md#la-gpu-lo-que-se-gana-y-lo-que-no).
- **No tiene la jerarquía completa en marcha.** El planificador reparte entre VRAM, RAM y disco y
  estima el coste; el motor todavía lee del fichero y cachea en RAM. No hay migración de expertos
  entre niveles durante la generación.
- **No es rápido.** En los modelos que caben es más lento que llama.cpp: 1,36× en OLMoE y 2,07× en
  gpt-oss-20b (ventana del 19/12/2026). La causa está medida: descuantizar a `f32` mueve 8 veces
  más bytes que un kernel cuantizado, y la GPU solo se usa de forma experimental. En el modelo de
  120b con su almacén de expertos va por delante del testigo. Está en el roadmap, no escondido.
- **No sirve una API compatible con OpenAI.** El protocolo es propio (eventos y órdenes, JSON por
  línea) y la web es su única interfaz pensada para usar. No hay `/v1/chat/completions`.
- **No entrena, no convierte y no cuantiza modelos.** Consume `.gguf` ya hechos. No hay
  `convert_hf_to_gguf` ni fine-tuning.
- **No es multimodal.** Solo texto. Ni imagen, ni audio, ni vídeo.
- **No es multiusuario ni un servidor.** Un modelo por proceso, un usuario, `127.0.0.1`. No hay
  autenticación porque no hay red expuesta.
- **No es multiplataforma en el paquete.** El binario publicado es `x86_64-pc-windows-msvc`; el
  lector de expertos usa `FILE_FLAG_NO_BUFFERING` y el arranque asume rutas de Windows. El código
  no está atado a Windows en todas partes, pero no hay paquete para Linux ni macOS.
- **No tiene actualización automática ni firma de código.** `aluna.exe --version` dice si hay una
  versión nueva (lee el manifiesto público del proyecto, sin cuenta ni token), pero el zip se
  descarga y se reemplaza a mano, y Windows SmartScreen avisa la primera vez. El LEEME explica cómo
  pasar el aviso.
- **No abre todas las familias de modelos.** Ocho, y validadas. Una familia nueva se escribe solo
  si se puede comprobar en este equipo; prometer una fila que revienta es peor que no ofrecerla.

## Para quién es

- **Para quien quiera ejecutar un modelo grande en su casa** y acepte que hoy sea lento a cambio de
  que sea suyo, local y gratis.
- **Para quien quiera entender cómo funciona un MoE por dentro**, con las cifras de cada fase y un
  laboratorio que las enseña en vivo.
- **Para quien construya herramientas de inferencia** y quiera ver un diseño alternativo: índice
  por experto, lectura directa, multiplicación desde bloques, reparto medido.

**No es** para quien quiera un asistente rápido y cómodo —para eso hay aplicaciones comerciales y
llama.cpp bien afinado—, ni para producción, ni para servidores.

## De dónde viene el nombre

**Aluna** no es una palabra inventada: es una palabra **kogui** (kággaba), el pueblo de la Sierra
Nevada de Santa Marta, en Colombia. Significa **pensamiento**, **espíritu**, **conciencia cósmica**: el mundo
de lo que no se ve, el lugar donde todo existe antes de tomar forma. Su lengua es de la familia chibcha, y sus
autoridades espirituales —los mamos— trabajan precisamente en *aluna*.

El nombre se dio a conocer fuera de Colombia por los documentales de Alan Ereira, y en 2026 el
propio pueblo kogui publicó una declaración sobre la inteligencia artificial que empieza justo ahí:
«Antes de existir como materia, una cosa existe primero en el pensamiento, y ese pensamiento está
vivo. A ese pensamiento vivo lo llamamos Aluna».

Para este proyecto el nombre es un recordatorio de dos cosas: un modelo existe entero en el disco,
pero solo se manifiesta lo que el router piensa en cada palabra; y una inteligencia artificial es
un espejo de quien la construye. No hay vínculo ni respaldo del pueblo kogui; el logo es una abstracción del tejido de las
mochilas y de una red neuronal, no una copia de un motivo kogui.

Todo el origen, las citas, las fuentes y los límites de uso están en
[`12-el-nombre.md`](12-el-nombre.md).

El proyecto se llamó **valdor** hasta el 20/11/2026. Ese nombre ya no aparece en el código, en los
binarios ni en el repositorio; si un documento viejo dice `valdor-*`, es el mismo crate con
`aluna-*`. El magic del índice pasó a `ALUNAIDX` y los índices anteriores no se leen.

## Los principios, escritos

1. **Primero medir, después prometer.** Ninguna cifra de esta documentación viene de una ficha
   técnica; todas se midieron con el binario que se publica.
2. **Lo que no está medido se dice con la palabra, no con un cero.** Un campo vacío con una nota
   es más honesto que un número inventado.
3. **Local por defecto.** Nada sale del equipo salvo lo que el usuario pide.
4. **La paridad es el suelo.** Si el resultado no coincide con la referencia, la mejora no cuenta.
   Se puede cambiar *cómo* se ejecuta; no *qué* se calcula.
5. **La interfaz no le quita recursos al motor.** La consola ocupaba 7,5 MiB y no consumía CPU
   quieta; la web son recursos incrustados servidos por el mismo proceso.
6. **Un documento no se borra cuando deja de ser cierto**: se corrige y se dice por qué estaba
   mal. Los intentos fallidos son parte del resultado.
