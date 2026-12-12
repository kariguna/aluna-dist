# Contribuir

## 1. El código no es público

Aluna publica **la documentación y las releases**, no el árbol de Rust. Si quieres compilarlo,
integrarlo o acceder al código para evaluarlo, escribe a **contacto@kariguna.com**.

La licencia **no obliga** a publicar el código: PolyForm Noncommercial no es copyleft. Se puede usar
el binario, leer la documentación y aprender de ella sin que el fuente viaje con él.

Aun así, el proyecto se acepta ayuda. Estas son las vías.

## 2. Reportar un fallo

Abre un *issue* o escribe un correo con:

- `aluna-interfaces --version` (versión y commit).
- El modelo: nombre, cuantización y tamaño.
- La RAM, el tipo de disco y la gráfica, si la hay.
- Qué esperabas y qué pasó.
- Las últimas líneas de `%APPDATA%\aluna\motor.log`.
- Si es una diferencia con llama.cpp: los ids, el comando exacto y la versión del testigo.

Sin eso no se puede reproducir, y un fallo que no se reproduce no se arregla.

## 3. Proponer una idea

Para una familia nueva, una optimización o una pantalla, lo que hace falta es el caso concreto:

- **Familia:** el `.gguf` que se puede validar en un equipo normal, la arquitectura y la
  comparación con llama.cpp que se espera.
- **Optimización:** la medida de antes y la de después, con el mismo fichero, la misma caché y A/B
  intercalado.
- **Interfaz:** la pantalla, qué problema resuelve y qué no debe hacer.

La regla del proyecto: **si no se puede medir, no se promete; si no coincide con el testigo, no
cuenta.**

## 4. Contribuciones de código

Se aceptan **por invitación** y solo con el **acuerdo de contribución** ([`CLA.md`](../CLA.md)):

- El contribuyente **cede los derechos de explotación** al titular. Es lo que permite relicenciar
  el proyecto, también comercialmente, sin depender de terceros.
- Conserva la autoría moral que la ley no permita ceder.
- Sin el CLA, una contribución no se puede integrar, aunque sea brillante.

El motivo no es burocracia: si el proyecto concede una licencia comercial, tiene que poder hacerlo
sobre **todo** el código, no solo sobre el suyo.

Para firmarlo, envía el texto de `CLA.md` rellenado a contacto@kariguna.com.

## 5. Cómo se trabaja

Si entras al código, estas son las reglas que han costado más caro aprender:

### Primero la operación, después el testigo

Cada operación se escribe desde (i) la tarjeta del modelo, (ii) las formas y tipos de los tensores
leídos de la cabecera y (iii) una prueba a lápiz. El código de llama.cpp se abre **después**, y solo
para lo que la cabecera no contesta. Si una operación no se puede escribir sin mirar el testigo, es
que todavía no se entiende, y ese es el problema que hay que resolver antes.

llama.cpp se usa para tres cosas y solo tres:

1. **El formato.** `.gguf` y sus claves son de ggml-org; leerlas es leer un formato ajeno.
2. **El oráculo.** Mismos ids, mismos `top_logprobs`, misma perplejidad con su convención.
3. **Desempatar** donde la cabecera y las formas no bastan: una máscara, un *padding*, el orden de
   dos normas.

### La paridad es el suelo

Se puede cambiar **cómo** se ejecuta (cuándo se descuantiza, qué se cachea, cuántos hilos); nunca
**qué** se calcula. Si el resultado no coincide con la referencia, la mejora no cuenta.

### Cada familia deja un id dorado

Un test guarda la continuación medida contra llama.cpp. Un cambio en el grafo la mueve y el test
falla. Sin eso, un cambio de milésimas en el orden de las sumas se descubre tres semanas después.

### Las medidas se hacen con A/B intercalado

El disco de una máquina varía un 5-20 % entre pasadas. Un «antes y después» sin intercalar es una
anécdota, no una medida. Y una cifra sin su contexto (modelo, caché, prompt, memoria libre) no se
usa.

## 6. Qué se acepta y qué no

| Se acepta | No se acepta |
|---|---|
| Un fallo reproducible con su caso | «No funciona» sin versión ni modelo |
| Una familia validada contra el testigo | Una familia escrita «por parecido» y sin poder compararla |
| Una optimización con A/B y mismos ids | Una optimización que cambia la salida |
| Una pantalla con su modo ayuda | Un rediseño que no se ha mirado en 390 px |
| Documentación que corrige una cifra | Documentación que borra lo que salió mal |

Tampoco se aceptan: código copiado de llama.cpp, modelos o pesos, secretos, rutas personales en los
documentos y ficheros de más de un gigabyte.

## 7. Convenciones

- **Español** en comentarios, documentos, mensajes de la interfaz y *commits*. Los nombres técnicos
  (`token`, `prefill`, `router`, `MoE`) se quedan en inglés.
- **Un crate, una responsabilidad.** El motor no sabe de HTTP; la web no abre SQLite.
- **Sin dependencias que no se midan.** `aluna-core` y `aluna-api` están a cero dependencias
  externas a propósito.
- **Lo que no está medido se dice con la palabra, no con un cero.**
- **Los *commits* dicen qué y por qué**, en una línea, con el crate delante:
  `aluna-motor: el router de expertos, en un solo sitio`.
- **No reformatees lo que no tocas.** Un `cargo fmt` global llena el diff de ruido ajeno.

## 8. Si tienes acceso al repositorio

```bash
cargo build --release
cargo test --workspace                    # 503 pruebas (32 pesadas, con --ignored)
cargo test --release -p aluna-motor -- --ignored prefill_agrupado
cargo fmt --check -p aluna-motor
```

El paquete de Windows se arma con `scripts/empaquetar.ps1` (CRT estática, zip, `SHA256SUMS.txt`).
La versión se sube en un solo sitio: `[workspace.package] version` de `Cargo.toml`. La etiqueta
`vX.Y.Z` tiene que coincidir; una release `v0.2.0` con un binario `0.1.0` dentro es peor que no
publicar.

Antes de enviar un cambio:

- [ ] `cargo test --workspace` en verde.
- [ ] `cargo fmt --check` solo en los ficheros que tocas.
- [ ] Si toca el motor: mismos ids en los modelos de disco antes y después.
- [ ] Si toca una familia: su id dorado y la comparación con llama.cpp, con el comando exacto.
- [ ] Si toca una cifra: la medida de antes y la de después, con el mismo contexto.
- [ ] Si toca la interfaz: una captura y el modo ayuda actualizado.
- [ ] Sin secretos, sin rutas personales, sin modelos.

## 9. Contacto

Todo pasa por **contacto@kariguna.com**: fallos, ideas, CLA, licencia comercial y acceso al código.
El proyecto es pequeño y personal; un correo claro se lee antes que un issue sin contexto.
