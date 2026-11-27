# Instalación local

## Requisitos

| Herramienta | Versión | Para qué |
|---|---|---|
| Node.js | 22 (verificado con 22.20.0; el CI usa 22) | La aplicación web |
| npm | 10.x (verificado con 10.9.3) | Instalar dependencias de `web/` |
| Python | 3.11 o superior según el README. Verificado con **3.13.5**; el CI usa 3.12; **3.11 no verificado** | Scripts de `tools/` y pruebas |
| [uv](https://docs.astral.sh/uv/) | verificado con 0.8.14 | Corre los scripts de Python instalando las librerías al vuelo |
| git | verificado con 2.50.1 | — |

No hay `requirements.txt`, `pyproject.toml` ni lockfile de Python: las librerías se piden en cada comando con `uv run --with …` y quedan **sin versión fijada** (ver [Problemas conocidos](Dev-Problemas-conocidos)).

## 1. La aplicación web

Desde la raíz del repositorio:

```bash
cd web
npm ci            # instala exactamente lo de package-lock.json (≈11 s en la verificación)
npm run dev       # servidor de desarrollo en http://localhost:5173
```

Otros comandos (desde `web/`):

```bash
npm test          # Vitest: 24 archivos, 210 pruebas (≈45 s)
npm run build     # tsc --noEmit + vite build → web/dist
npm run preview   # sirve web/dist
```

`npm audit` informa **0 vulnerabilidades** (desarrollo y producción) con Vite 7 y Vitest 4.

> **Si cambias dependencias** necesitas **npm ≥ 11**: con npm 10.9.3 `npm install` falla con `Cannot read properties of null (reading 'edgesOut')` al resolver las dependencias *peer* de Vitest 4. Se resolvió con `npx -y npm@11 install` (npm 11 avisa de que `esbuild` tiene un script de instalación; es solo informativo). `npm ci`, que es lo que usa el CI, **sí funciona con npm 10** (verificado en una copia limpia).

### El asistente en local

Sin llave, la página funciona completa **excepto** el asistente: `POST /api/chat` responde `503` con `{"error":"El asistente no está configurado en el servidor."}`. Para activarlo crea `web/.env.local` (git lo ignora por el patrón `.env*`) con una línea de la forma:

```
GEMINI_API_KEY=<tu llave de Google AI Studio>
```

Reinicia `npm run dev` (la llave se lee al arrancar). Detalle en [Variables de entorno](Dev-Variables-de-entorno) y [Backend y API](Dev-Backend-y-API).

## 2. El pipeline de datos y sus pruebas

Desde la **raíz del repositorio** (no desde `web/`):

```bash
# Pruebas de Python (161)
uv run --with pytest --with pandas --with scikit-learn --with openpyxl pytest -q

# Regenerar el grafo y las conexiones
uv run --with pandas --with scikit-learn python tools/build_graph.py

# Regenerar matches y catálogo del chat
uv run --with pandas --with openpyxl python tools/build_matches.py

# Certificar las relaciones (termina con código 1 si falla alguna regla)
uv run --with pandas --with scikit-learn python tools/certify.py

# Excel de resumen
uv run --with pandas --with scikit-learn --with openpyxl python tools/export_excel.py
```

El procedimiento para sumar un Excel nuevo está en [Datos y procesamiento](Dev-Datos-y-procesamiento#actualizar-con-un-excel-nuevo).

## Resultado verificado

En una copia limpia del árbol de trabajo (sin `node_modules`): `npm ci` → `npm test` 210/210 → `npm run build` correcto → `pytest` 161/161 → `certify.py` 15/15 → cada script de `tools/` corrió sin error y `build_graph.py`/`build_matches.py` reprodujeron los JSON versionados (solo cambia el campo `generated`, la fecha). El servidor de desarrollo respondió `200` en `/`.

## Errores típicos de arranque

| Síntoma | Causa | Solución |
|---|---|---|
| `POST /api/chat` → `503 El asistente no está configurado…` | Falta `GEMINI_API_KEY` | Crear `web/.env.local` y reiniciar `npm run dev` |
| `POST /api/chat` → `502 El asistente no pudo responder` | Google devolvió 503 (saturación) o 404 (modelo retirado) o hubo tiempo agotado durante los 52 s | Reintentar; ver el log de `npm run dev` (la función escribe `chat: <modelo> <estado>`); probar otro modelo con `GEMINI_MODEL` |
| El puerto 5173 está ocupado | Otro proceso lo usa | `npm run dev` elige el siguiente puerto libre; con `--strictPort` falla (así lo invoca `.claude/launch.json`) |
| La página se recarga entera al editar `web/api/*.ts` | El plugin de Vite carga esa función con `ssrLoadModule` y Vite no la actualiza en caliente | Esperado; pierde el estado de la pantalla |
| `ModuleNotFoundError: No module named 'pytest'` al importar `tests/test_clean_new_companies.py` fuera de pytest | Ese archivo importa `pytest` | Agregar `--with pytest` al comando de `uv run` |
| `npm install` falla con `Cannot read properties of null (reading 'edgesOut')` | Error de npm 10.9.3 al cambiar dependencias | `npx -y npm@11 install`; para solo instalar usa `npm ci` |
| `error: No module named 'sklearn'` | Falta `--with scikit-learn` en `uv run` | Usar los comandos de arriba tal cual |

### Windows

- El repositorio está en una carpeta de **OneDrive** en la máquina de verificación y todo funcionó; si OneDrive sincroniza mientras corres los scripts puede haber bloqueos de archivo (no se observaron).
- Git avisa `LF will be replaced by CRLF` (la máquina tiene `core.autocrlf=true`); los CSV de datos usan `\r\n` y `update_data.py` conserva el fin de línea de cada archivo al agregar filas.
- Los comandos de esta wiki están escritos para Git Bash/PowerShell con rutas relativas a la raíz del repositorio.

### macOS y Linux

**No verificado.** No se probaron en esta documentación; el CI de GitHub corre sobre `ubuntu-latest` pero su ejecución tampoco se pudo comprobar desde aquí.
