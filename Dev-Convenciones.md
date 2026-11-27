# Convenciones

Solo se documenta lo que se observa de forma consistente en el repositorio.

## Idioma

- **Español** para comentarios, mensajes de la interfaz, mensajes de error de los scripts y documentación; los nombres de variables, funciones y componentes están en inglés (`applyFilter`, `candidatesFor`, `load_validation`) y las columnas de datos en español (se respetan tal cual vienen de la base).
- Los **nombres de las pruebas** están en inglés (`it("shows the name, the sector…")`, `test_a_bad_edge_is_caught`).

## Estilo de código

- **TypeScript estricto** (`"strict": true`); las comprobaciones de tipos corren en `npm run build`. **No hay ESLint ni Prettier configurados** (no están en `web/package.json`); el formato observado es comillas dobles, punto y coma, comas finales y líneas de hasta ≈120 caracteres.
- Python sin formateador ni linter configurados; funciones con docstring en español, comentarios que explican el **porqué**.
- Los atajos con límite conocido se marcan con un comentario `shortcut: <límite>, <cuándo mejorar>` (7 en el código, p. ej. en `web/api/chat.ts` y `tools/build_graph.py`). Búscalos con `grep -rn "shortcut:"` antes de reemplazar una solución provisional.
- La lógica sin React va en `web/src/lib/` y los componentes en `web/src/components/`; los scripts de Python se importan entre sí como módulos (`sys.path.insert(0, …/tools)`).

## Datos

- Los CSV de entrada usan UTF-8 con BOM (`utf-8-sig`) y fin de línea `\r\n`; `update_data.py` conserva el fin de línea de cada archivo al agregar filas.
- Los artefactos generados (`graph.json`, `matches.json`, `_catalog.ts`, `Conexiones_empresas.csv`) se **versionan** y no se editan a mano.
- Las correcciones manuales viven en CSV por ID (`Descripciones_corregidas.csv`, `Datos_adicionales_nuevas.csv`, `Conexiones_validadas.csv`, `Paginas_sin_enlace.csv`), nunca dentro de los scripts.

## Especificación y tareas (Spec Kit)

El proyecto se desarrolló con [Spec Kit](https://github.com/github/spec-kit): `specs/001-grafo-empresas-similares/` contiene `spec.md` (requisitos `FR-0NN`), `plan.md`, `research.md` (decisiones `D…`), `data-model.md`, `contracts/graph-data.md`, `quickstart.md` y `tasks.md` (tareas `T0NN`). Cada cambio funcional relevante se registró allí (requisito + tarea). `.specify/` y `.claude/skills/` son el andamiaje de esa herramienta; `.claude/launch.json` define el servidor de desarrollo para la vista previa del asistente de código (puerto 5173).

## Commits y ramas

- Hay **una sola rama** (`main`) y 11 commits con mensajes cortos y libres, en español o inglés (`Links allowed`, `Hot fix ciudades`, `cambios finales`). **No hay una convención de commits ni de ramas documentada**; si el equipo adopta una, regístrala aquí.
- No hay plantilla de pull requests ni revisión obligatoria configurada en el repositorio (lo que se configure en GitHub no se pudo verificar desde aquí).
