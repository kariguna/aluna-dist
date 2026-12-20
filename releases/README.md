# Releases

Aquí se guarda una copia de cada paquete publicado, con su suma de comprobación. La vía oficial de
descarga es la página de **Releases** de GitHub de este repositorio; esta carpeta deja el artefacto
versionado y permite comprobar el `sha256` sin salir del árbol.

| Versión | Fecha | Fichero | SHA-256 |
|---|---|---|---|
| `v0.2.0` | 20/12/2026 | [`aluna-0.2.0-win-x64.zip`](v0.2.0/aluna-0.2.0-win-x64.zip) | en `aluna-0.2.0-win-x64.zip.sha256` |
| `v0.1.0-rc2` | 12/12/2026 | [`aluna-0.1.0-rc2-win-x64.zip`](v0.1.0-rc2/aluna-0.1.0-rc2-win-x64.zip) | en `aluna-0.1.0-rc2-win-x64.zip.sha256` |
| `v0.1.0-rc1` | 6/12/2026 | [`aluna-0.1.0-rc1-win-x64.zip`](v0.1.0-rc1/aluna-0.1.0-rc1-win-x64.zip) | en `aluna-0.1.0-rc1-win-x64.zip.sha256` |

## Comprobar la descarga

```bash
sha256sum -c aluna-0.2.0-win-x64.zip.sha256
```

En Windows, con PowerShell:

```powershell
Get-FileHash .\aluna-0.2.0-win-x64.zip -Algorithm SHA256
```

El `SHA256SUMS.txt` que va **dentro** del paquete cubre los ficheros que contiene, no el ZIP.

## Reglas de esta carpeta

- Un directorio por versión, con el nombre exacto de la etiqueta (`v0.1.0-rc1`).
- El ZIP y su `.sha256`, nada más. Los modelos **no** se versionan: pesan entre 2 y 70 GB y se
  descargan desde la app.
- Una versión publicada no se reemplaza. Si hay que corregir algo, se publica una versión nueva con
  un número mayor y la anterior se marca como retirada. La `v1.0.0` del 20/12/2026 es la excepción:
  se retiró el mismo día (era pronto para llamarla 1.0) y se republicó el mismo contenido como
  `v0.2.0`, candidata.
- La etiqueta de Git, el nombre del directorio y la versión de `Cargo.toml` tienen que coincidir.
