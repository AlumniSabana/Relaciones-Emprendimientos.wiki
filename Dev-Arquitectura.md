# Arquitectura

## Visión general

El proyecto no tiene base de datos ni servidor propio. Son tres piezas:

1. **Pipeline de datos (Python, se corre en el equipo del desarrollador).** Lee CSV y Excel, calcula las conexiones entre empresas y **genera archivos** (`graph.json`, `matches.json`, `_catalog.ts`). Vive en [`tools/`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/tree/main/tools).
2. **Aplicación web (React + TypeScript + Vite).** Una página de una sola vista (SPA, sin rutas) que importa `graph.json` y dibuja el grafo en el navegador. Vive en [`web/`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/tree/main/web).
3. **Una función de servidor** ([`web/api/chat.ts`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/api/chat.ts)) que recibe la pregunta del asistente, llama a Google Gemini con la llave guardada en una variable de entorno y devuelve la respuesta.

Los datos **no se calculan en producción**: se calculan localmente, se versionan en git y la página los sirve como archivos estáticos.

## Diagrama

```mermaid
flowchart LR
  subgraph Local["Equipo del desarrollador (Python, tools/)"]
    XLSX["Excel nuevo de emprendedores"] --> UD["update_data.py"]
    UD -->|"agrega filas"| BASE[("Base_emprendedores_2026_2_limpia.csv")]
    UD -->|"agrega filas"| SEC[("Sector_relacionado_ia.csv")]
    BASE --> BG["build_graph.py"]
    SEC --> BG
    VAL[("Conexiones_validadas.csv")] --> BG
    BG --> GJ["web/src/data/graph.json"]
    BG --> CX[("Conexiones_empresas.csv")]
    MX[("Empresas clasificadas y matches.xlsx")] --> BM["build_matches.py"]
    GJ --> BM
    BM --> MJ["web/src/data/matches.json"]
    BM --> CAT["web/api/_catalog.ts"]
    CE["certify.py"] -. "revisa" .-> GJ
    CE -. "revisa" .-> MJ
  end
  GJ --> GIT["git push a main"]
  MJ --> GIT
  CAT --> GIT
  GIT --> CI["GitHub Actions: pytest, certify, vitest, build"]
  GIT --> VERCEL["Vercel: npm run build"]
  subgraph Prod["Producción (Vercel)"]
    SPA["SPA React/Vite (archivos estáticos)"]
    API["Función /api/chat"]
  end
  VERCEL --> SPA
  VERCEL --> API
  SPA -->|"POST /api/chat"| API
  API -->|"generateContent"| GEM["Google Gemini"]
```

## Flujo de datos de extremo a extremo

1. **Entrada.** Una base de emprendedores (CSV limpio, ver [Datos y procesamiento](Dev-Datos-y-procesamiento)) más, cuando llega una tanda nueva, un Excel que `tools/update_data.py` suma a esa base.
2. **Cálculo.** `tools/build_graph.py` compara el texto de cada empresa con TF-IDF, une las parecidas (máximo 10 conexiones por empresa), quita las que `Conexiones_validadas.csv` rechazó y escribe `web/src/data/graph.json`.
3. **Matches y catálogo del chat.** `tools/build_matches.py` toma `Empresas clasificadas y matches.xlsx` y escribe `web/src/data/matches.json` y `web/api/_catalog.ts` (una línea por empresa, que lee el asistente).
4. **Certificación.** `tools/certify.py` comprueba 15 reglas sobre ambos JSON y falla si se rompe el contrato (ver [Datos y procesamiento](Dev-Datos-y-procesamiento#certificación-de-relaciones)).
5. **Publicación.** Se hace commit de los archivos generados y push a `main`. GitHub Actions corre las pruebas; Vercel (según la documentación del proyecto, *no verificado desde aquí*) compila `web/` y publica la página y la función.
6. **Uso.** El navegador descarga la página, calcula la disposición del grafo (d3-force, 120 pasos con semilla fija) y lo dibuja en SVG. Cuando la persona usa el asistente, el navegador hace `POST /api/chat`; la función arma el prompt con el catálogo, llama a Gemini y devuelve `{answer, ids}`; la página resalta en el grafo las empresas de `ids`.

## Decisiones de diseño no obvias

| Decisión | Por qué |
|---|---|
| El grafo se precalcula y se versiona (`graph.json`) | No hace falta backend ni base de datos para el grafo; la página es estática y rápida de servir. El costo: cada cambio de datos exige regenerar y hacer commit. |
| La disposición (posiciones) se calcula en el navegador con semilla fija ([`web/src/lib/layout.ts`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/src/lib/layout.ts)) | `graph.json` no guarda coordenadas; con la misma semilla la disposición es idéntica en cada carga y en las pruebas, y el filtrado por ubicación o tamaño puede recalcularla. |
| La llave de Gemini solo vive en el servidor (`web/api/chat.ts`) | Una llave en el navegador sería pública. La función la lee de `GEMINI_API_KEY`. |
| El catálogo del chat es un módulo TypeScript generado (`web/api/_catalog.ts`) y no un JSON leído en tiempo de ejecución | Se empaqueta con la función como cualquier `import`, sin depender de leer archivos en Vercel. Es una decisión de diseño; no se probó la alternativa de leer un JSON. |
| El catálogo va primero y sin cambios en cada petición, y el handler empieza por el último modelo que respondió | Aprovecha el caché implícito de Gemini (≈94 % de los ≈38 500 tokens de entrada salen de caché a partir de la segunda pregunta); el caché es por modelo. Ver [Backend y API](Dev-Backend-y-API). |
| El servidor prueba varios modelos de Gemini en orden y reintenta hasta 52 s | Google retira y satura modelos con frecuencia (se observaron 404 y 503 durante la verificación). Ver [Backend y API](Dev-Backend-y-API). |
| `matches.json` se carga de forma diferida (`React.lazy` en [`web/src/App.tsx`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/src/App.tsx)) | Pesa unos 430 kB y solo se usa al abrir el panel de matches. |
| La lógica de "respaldo por sector" existe dos veces: en Python (`tools/build_graph.py`) y en TypeScript (`web/src/lib/filters.ts`) | Al filtrar por ciudad o tamaño la página arma un grafo nuevo en el navegador y no puede llamar a Python. Hay riesgo de divergencia; ver [Problemas conocidos](Dev-Problemas-conocidos). |
| Los veredictos de validación se guardan en un CSV editable (`Conexiones_validadas.csv`) | Es la forma de corregir a mano una conexión: cambiar `Veredicto` y regenerar. |

## Lo que no existe (a propósito o por alcance)

- No hay base de datos, migraciones, autenticación, roles ni rutas de navegación: es una sola pantalla pública.
- No hay modo claro/oscuro: solo un tema claro.
- No hay caché en el cliente más allá de dos claves de `localStorage` (ver [Frontend](Dev-Frontend)).
