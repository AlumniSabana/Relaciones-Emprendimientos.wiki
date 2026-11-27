# Estructura del repositorio

Rama única observada: `main`. Todo está en la raíz del repositorio; no hay monorepo con gestor de paquetes (solo `web/` tiene `package.json`).

```
Relaciones-Emprendimientos/
├── README.md                              Resumen del proyecto, instalación y enlace a esta wiki
├── .github/workflows/ci.yml               CI: pytest + certify (Python) y vitest + build (web)
├── .gitignore                             Ignora node_modules, dist, .env*, __pycache__, .venv, *.log
│
├── Base_emprendedores_2026_2 .csv         Base cruda de la encuesta (entrada del cuaderno; nombre con espacio final)
├── Base_emprendedores_2026_2_limpia.csv   BASE EN USO: empresas limpias (29 columnas). update_data.py le agrega filas
├── Emprendedores_nuevos_2026_2_limpia.csv Tanda de la Semana de Innovación 2026-2 (se lee junto con la base)
├── Sector_relacionado_ia.csv              Sector de cada empresa (id, nombre, sector). update_data.py le agrega filas
├── Conexiones_validadas.csv               Veredicto por conexión (ok/dudosa/mala). Editable a mano
├── Descripciones_corregidas.csv           Descripciones revisadas a mano, por id
├── Datos_adicionales_nuevas.csv           Datos que el Excel no trae (ciudad, departamento…), por id
├── Paginas_sin_enlace.csv                 Dominios cuya dirección se muestra sin enlace en la tarjeta
├── Empresas clasificadas y matches.xlsx   Clasificación de la oferta y matches complementarios (generado aparte)
├── Graduados_participantes_Sem_Inn_2026_2.xlsx  Excel de la tanda 2026-2 (trae nombres de personas)
├── Catálogo_de_actividades_económicas_20261030.csv  Catálogo de actividades económicas (insumo del cuaderno)
├── Data_relaciones.ipynb                  Cuaderno que produjo la base limpia (limpieza inicial)
├── Conexiones_empresas.csv                SALIDA de build_graph.py: una fila por empresa y vecina
├── Empresas_en_la_pagina.xlsx             SALIDA de export_excel.py: empresas con todos sus datos y conexiones
├── Revision_paginas_web.csv               Informe de una revisión de enlaces (lo generó un script que no está en el repo)
├── talenthub.jpeg                         Logo original de TalentHub (fuente de las versiones blancas)
│
├── tools/                                 Pipeline de datos (Python)
│   ├── build_graph.py                     Calcula el grafo → web/src/data/graph.json y Conexiones_empresas.csv
│   ├── build_matches.py                   Excel de matches → web/src/data/matches.json y web/api/_catalog.ts
│   ├── clean_new_companies.py             Limpia el Excel de graduados (funciones reutilizadas por update_data.py)
│   ├── update_data.py                     Un Excel nuevo → base + sectores + regenera todo + certifica
│   ├── certify.py                         15 pruebas sobre graph.json y matches.json + cola de revisión
│   └── export_excel.py                    Empresas_en_la_pagina.xlsx
│
├── tests/                                 Pruebas de tools/ (pytest)
│
├── web/                                   Aplicación web
│   ├── package.json, package-lock.json    Dependencias (npm)
│   ├── tsconfig.json                      TypeScript estricto; incluye src, api y vite.config.ts
│   ├── vite.config.ts                     Vite + Vitest + plugin que sirve /api/chat en desarrollo
│   ├── index.html                         Punto de entrada HTML
│   ├── api/                               Función de servidor (Vercel)
│   │   ├── chat.ts                        Endpoint POST /api/chat (llama a Gemini)
│   │   ├── _chat.ts                       Lógica pura del chat (limpieza de mensajes, prompt, validación)
│   │   └── _catalog.ts                    GENERADO: catálogo de empresas para el prompt
│   └── src/
│       ├── main.tsx                       Arranque, fuentes y hojas de estilo
│       ├── App.tsx                        Estado de la pantalla y composición de componentes
│       ├── types.ts                       Tipos del contrato de graph.json
│       ├── components/                    Card, Chat, ConnectionFilters, Filters, Graph, Header, Legend, LineKey, Matches, Search, Welcome
│       ├── lib/                           Lógica sin React: connections, filters, graph, layout, links, matches, search
│       ├── data/graph.json, matches.json  GENERADOS por tools/
│       ├── assets/                        Logos (sabana.jpeg, sabana-blanco.png, talenthub-blanco.png)
│       ├── styles.css, panels.css         Estilos
│       ├── setupTests.ts, __tests__/      Pruebas (Vitest + Testing Library)
│
├── specs/001-grafo-empresas-similares/    Especificación, plan, tareas y contrato (Spec Kit)
├── .specify/, .claude/                    Andamiaje de Spec Kit y configuración del asistente de código
```

## Qué no se debe editar a mano

| Archivo | Por qué | Cómo se cambia |
|---|---|---|
| `web/src/data/graph.json` | Lo escribe `tools/build_graph.py` | Editar las bases CSV y regenerar |
| `web/src/data/matches.json` y `web/api/_catalog.ts` | Los escribe `tools/build_matches.py` | Editar el Excel de matches y regenerar |
| `Conexiones_empresas.csv` y `Empresas_en_la_pagina.xlsx` | Salidas de los scripts | Regenerar |
| `web/dist/`, `web/node_modules/` | Ignorados por git | `npm run build`, `npm ci` |
| `.specify/`, `.claude/skills/` | Andamiaje de Spec Kit | Se actualiza con la herramienta `specify` |

Los CSV de entrada (`Base_…_limpia.csv`, `Sector_relacionado_ia.csv`, `Conexiones_validadas.csv`, `Descripciones_corregidas.csv`, `Datos_adicionales_nuevas.csv`, `Paginas_sin_enlace.csv`) **sí se editan a mano** cuando hay que corregir un dato; después hay que regenerar (ver [Datos y procesamiento](Dev-Datos-y-procesamiento)).

## Dónde está cada cosa (atajos)

| Quiero ver… | Archivo |
|---|---|
| Reglas del grafo (umbrales, tokens, respaldo) | [`tools/build_graph.py`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/tools/build_graph.py) |
| Cómo entra un Excel nuevo | [`tools/update_data.py`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/tools/update_data.py) |
| Las 15 pruebas de certificación | [`tools/certify.py`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/tools/certify.py) |
| El estado de la pantalla | [`web/src/App.tsx`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/src/App.tsx) |
| Dibujo, zoom y selección del grafo | [`web/src/components/Graph.tsx`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/src/components/Graph.tsx) |
| El endpoint del asistente | [`web/api/chat.ts`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/api/chat.ts) |
| El contrato de `graph.json` | [`specs/001-grafo-empresas-similares/contracts/graph-data.md`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/specs/001-grafo-empresas-similares/contracts/graph-data.md) |
| Requisitos, tareas y decisiones | [`specs/001-grafo-empresas-similares/`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/tree/main/specs/001-grafo-empresas-similares) (`spec.md`, `plan.md`, `tasks.md`, `research.md`) |

> Los archivos `web/src/assets/sabana-blanco.png`, `web/src/assets/talenthub-blanco.png` y los cambios de estilo recientes pueden no estar aún en `main` si no se ha hecho commit; el árbol de arriba describe el árbol de trabajo.
