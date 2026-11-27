# Pruebas automáticas

El repositorio tiene dos suites y un workflow de CI.

| Suite | Herramienta | Dónde | Cuántas | Cómo correrla |
|---|---|---|---|---|
| Python | pytest | [`tests/`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/tree/main/tests) | 161 | `uv run --with pytest --with pandas --with scikit-learn --with openpyxl pytest -q` (desde la raíz) |
| Web | Vitest 4 + Testing Library + jsdom | [`web/src/__tests__/`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/tree/main/web/src/__tests__) | 210 (24 archivos) | `npm test` (desde `web/`) |
| Certificación de relaciones | `tools/certify.py` | sobre los datos reales | 15 comprobaciones | `uv run --with pandas --with scikit-learn python tools/certify.py` |
| Tipos | `tsc --noEmit` | dentro de `npm run build` | — | `npm run build` |

Todas pasaron en una copia limpia del árbol de trabajo. Ninguna prueba usa red, credenciales reales ni bases de datos; el `fetch` del chat se simula.

## Qué cubren

| Área | Archivo(s) | Cubre |
|---|---|---|
| Reglas del grafo | `tests/test_build_graph.py` (108) | Limpieza y valores de relleno, tokens, similitud y umbrales, grado máximo, respaldo por sector, validación y rechazo de parejas, departamento/ciudad/tamaño, sitios sin enlace, `rank`; y que el grafo **calculado con los CSV reales** cumple el contrato (esas pruebas recalculan el grafo, no leen el `graph.json` versionado) |
| Matches y catálogo | `tests/test_build_matches.py` (3) | Filtro de filas inválidas, oferta, formato de línea del catálogo |
| Certificación | `tests/test_certify.py` (24) | Cada prueba **falla** cuando debe, veredictos automáticos, cola de revisión, `register` sin reescribir el archivo, y **los datos reales pasan todo** |
| Excel nuevo | `tests/test_clean_new_companies.py` (18), `tests/test_update_data.py` (8) | Lectura y limpieza del Excel, prefijo del ID, dedupe por ID y nombre, voto de sector, `append_rows` (fin de línea), idempotencia, `--dry-run` |
| Grafo (UI) | `Graph.selection.test.tsx`, `Graph.group.test.tsx`, `Graph.resize.test.tsx`, `layout.test.ts` | Colores y atenuado por selección, sector, grupo del asistente, etiquetas, encuadre, disposición y **reencuadre al redimensionar** (se simulan el tamaño del lienzo y el `ResizeObserver`; dos de sus pruebas fallan sin el arreglo) |
| Búsqueda y filtros | `search*.test.ts*`, `Search.test.tsx`, `filters*.test.ts*`, `Filters.test.tsx`, `connections.test.ts` | Orden de resultados, fragmentos, filtros combinados, opciones con conteo, filtro de conexiones |
| Tarjeta y enlaces | `Card.test.tsx`, `links.test.ts` | Campos mostrados, enlaces `http(s)` seguros, `nolink`, valores peligrosos |
| Asistente | `Chat.test.tsx`, `chat.api.test.ts`, `chat.handler.test.ts` | Envío y historial, errores, ids descartados, resaltado en el grafo; limpieza de mensajes y respuesta del modelo (`web/api/_chat.ts`); **handler `POST /api/chat` con `fetch` simulado**: 503 sin llave, 400 sin pregunta, ids válidos, llave en cabecera, catálogo como prefijo idéntico (caché), modelo preferido, registro de tokens en caché, error de llave sin reintentos |
| Matches | `Matches.test.tsx`, `matches.test.ts` | Relación invertida, orden por afinidad, decisiones guardadas, `matches.json` real consistente |
| Otros | `Welcome.test.tsx`, `header.test.tsx`, `Legend.test.tsx`, `LineKey.test.tsx`, `reset.test.tsx`, `sector-search.test.tsx` | Ventana de instrucciones, barra superior, leyenda, reinicio de la selección |

**Tiempos.** Las pruebas que montan `<App />` calculan la disposición de ~600 nodos y tardan ≈5 s cada una, por eso `vite.config.ts` fija `testTimeout: 20_000` y la prueba de matches espera hasta 10 s la carga diferida del panel.

`web/src/setupTests.ts` marca la guía de uso como "ya vista" antes de cada prueba (`localStorage`), salvo en `Welcome.test.tsx` que la limpia.

## Qué NO cubren

Esto no es deliberado en todos los casos; es el estado real:

- La **llamada real a Gemini**: el handler se prueba con `fetch` simulado; el comportamiento del caché de Google solo se comprobó a mano con la API real. Tampoco se prueban el plazo total de 52 s ni la espera entre rondas de reintentos.
- El **plugin de desarrollo** de `vite.config.ts`.
- **Navegador real:** jsdom no calcula diseño, así que el zoom real, los estilos y la composición de paneles se comprobaron a mano (el encuadre al redimensionar se probó además en el navegador integrado: de 620×586 a 1120×736 el centro quedó en la mitad exacta).
- La **orquestación** de los scripts: `update_data.rebuild()`, y los `main()` de `certify.py`, `build_matches.py`, `export_excel.py` y `build_graph.py` no tienen pruebas; se corrieron a mano para esta documentación.
- El **cuaderno** `Data_relaciones.ipynb` y la revisión de enlaces web.
- El **workflow de CI** en sí (nunca se vio correr).

## Añadir una prueba

**Python** (`tests/test_<tema>.py`):

```python
import sys
from pathlib import Path

ROOT = Path(__file__).resolve().parents[1]
sys.path.insert(0, str(ROOT / "tools"))   # los scripts se importan como módulos

import build_graph as bg  # noqa: E402

def test_mi_regla():
    assert bg.normalize("Ñandú") == "nandu"
```

Para datos de entrada usa archivos temporales (`tmp_path`) con las columnas de la base, como en `tests/test_update_data.py`; no modifiques los CSV reales.

**Web** (`web/src/__tests__/<Tema>.test.tsx`):

```tsx
import { render, screen } from "@testing-library/react";
import App from "../App";

it("muestra el título", () => {
  render(<App />);
  expect(screen.getByRole("heading", { level: 1, name: "Emprendedores Alumni" })).toBeInTheDocument();
});
```

`vitest` corre con `globals: true` (no hace falta importar `it`/`expect`/`vi`). Para simular la red usa `vi.stubGlobal("fetch", …)` como en `Chat.test.tsx` y restáuralo con `vi.unstubAllGlobals()`.

## CI

[`.github/workflows/ci.yml`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/.github/workflows/ci.yml) corre en cada `push` y `pull_request`, sin secretos: job `datos` (pytest + `certify.py`) y job `web` (`npm ci`, `npm test`, `npm run build`). *No verificado en GitHub.* Como las pruebas de certificación leen los datos reales, **un CSV editado a mano que rompa una regla hace fallar el CI**.
