# Índice de la documentación

Esta carpeta es la **puerta pública** de Aluna. Explica qué es, cómo se instala, cómo se usa, cómo
está hecho por dentro y qué falta, sin dar por sabido nada de modelos de lenguaje.

Estos documentos son la **puerta pública** del proyecto. El diario de ingeniería —las medidas
crudas, los intentos que no funcionaron y las trampas que costaron una corrida— no se distribuye:
es material de trabajo.

---

## Tres recorridos de lectura

**Si solo quieres probarlo** (30 minutos, contando la descarga del modelo):

1. [`03-instalacion-y-primeros-pasos.md`](03-instalacion-y-primeros-pasos.md) — de la descarga a
   la primera respuesta.
2. [`04-manual-de-uso.md`](04-manual-de-uso.md) — qué es cada pantalla y cada atajo.
3. [`09-preguntas-frecuentes.md`](09-preguntas-frecuentes.md) — cuando algo no cuadra.

**Si quieres entender qué es** (una hora, sin instalar nada):

1. [`01-que-es-aluna.md`](01-que-es-aluna.md) — el problema y la idea.
2. [`02-como-funciona.md`](02-como-funciona.md) — expertos, cuantización, índice, prefill.
3. [`07-rendimiento.md`](07-rendimiento.md) — qué se midió y qué significa.
4. [`08-roadmap.md`](08-roadmap.md) — dónde está y hacia dónde va.

**Si quieres saber cómo está hecho por dentro:**

1. [`05-arquitectura.md`](05-arquitectura.md) — los 17 crates y sus fronteras.
2. [`06-familias-y-plantillas.md`](06-familias-y-plantillas.md) — las reglas que no se adivinan.
3. [`10-contribuir.md`](10-contribuir.md) — cómo se trabaja, cómo se valida y el CLA.

---

## Los documentos

| # | Documento | Para quién | Qué responde |
|---|---|---|---|
| — | [`README.md`](../README.md) | todos | Qué es, cómo se abre, qué hace y qué no, en una página |
| 00 | este índice | todos | Por dónde empezar |
| 01 | [`01-que-es-aluna.md`](01-que-es-aluna.md) | todos | Por qué existe, a quién sirve, qué no es |
| 02 | [`02-como-funciona.md`](02-como-funciona.md) | curiosos | Cómo se ejecuta un MoE leyendo del disco |
| 03 | [`03-instalacion-y-primeros-pasos.md`](03-instalacion-y-primeros-pasos.md) | usuarios | Instalar, descargar un modelo, arrancar, configurar |
| 04 | [`04-manual-de-uso.md`](04-manual-de-uso.md) | usuarios | Chat, espacios, modelos, texto, laboratorio, ayuda |
| 05 | [`05-arquitectura.md`](05-arquitectura.md) | ingenieros | Crates, protocolo, flujo de un turno, decisiones |
| 06 | [`06-familias-y-plantillas.md`](06-familias-y-plantillas.md) | ingenieros | Siete familias, sus reglas y su validación |
| 07 | [`07-rendimiento.md`](07-rendimiento.md) | todos | Cifras medidas, fases del token, GPU |
| 08 | [`08-roadmap.md`](08-roadmap.md) | todos | Hecho, en curso, siguiente, descartado |
| 09 | [`09-preguntas-frecuentes.md`](09-preguntas-frecuentes.md) | todos | Las dudas que aparecen siempre |
| 10 | [`10-contribuir.md`](10-contribuir.md) | todos | Reportar, proponer, el CLA y cómo se trabaja |
| 11 | [`11-licencia-y-creditos.md`](11-licencia-y-creditos.md) | todos | Licencia, terceros, licencias de los modelos |
| 12 | [`12-el-nombre.md`](12-el-nombre.md) | todos | De dónde viene *Aluna*: el pueblo kogui, la palabra y sus límites |

---

## Convenciones de estos documentos

- **Español**, también en el código y en los mensajes de la aplicación. Los nombres técnicos se
  quedan en inglés: *token*, *prefill*, *router*, *MoE*.
- **Lo que no está medido se dice con la palabra, no con un cero.** Cuando una cifra es una
  estimación, se escribe «estimado»; cuando es una medida, se dice en qué equipo y con qué
  comando. Un número sin contexto no se usa.
- **Las cifras llevan su unidad y su vara.** `GB` es 1000³ bytes para discos y ficheros; `GiB` es
  1024³ para memoria. `ms/token` es lo que tarda en decidir la siguiente pieza de texto; para
  pasar a palabras por segundo se usa 0,75 palabras por token, no 1,3.
- **Las fechas son las del trabajo**, no las de publicación. El proyecto empezó el 15/11/2026.
- **Un documento no se reescribe para que quede bonito**: si una medida se corrigió, se dice cuál
  era la vieja y por qué estaba mal. Eso está en los documentos de ingeniería.
