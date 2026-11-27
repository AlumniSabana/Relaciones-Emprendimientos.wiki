# Problemas conocidos

Lista honesta, **ordenada por gravedad**. Cada fila indica cómo se supo: *verificado* (reproducido al documentar), *observado* (visto en uso durante el desarrollo) o *por lectura de código* (no reproducido).

## Alta

| # | Problema | Causa | Qué haría falta | Cómo se supo |
|---|---|---|---|---|
| 1 | **El asistente es público y sin límite de uso**: cualquiera con la URL puede gastar la cuota (y el costo) de la llave de Gemini | `POST /api/chat` no tiene autenticación ni control de uso; la función no guarda estado (anotado como `shortcut:` en `web/api/chat.ts`) | Límite por IP o por token (Vercel KV/Upstash o el firewall de Vercel), tope de gasto en la cuenta de Google, y/o CAPTCHA o inicio de sesión | Por lectura de código |
| 2 | **Datos de contacto públicos y datos personales versionados.** `graph.json` (descargable por cualquiera) incluye correo de 603 de 615 empresas y teléfono de 39. Además están en git `Graduados_participantes_Sem_Inn_2026_2.xlsx` (columnas con **nombres de personas** y programa de grado) y `Empresas_en_la_pagina.xlsx` (con correos) | La página sirve los datos completos al navegador y los Excel se subieron al repositorio | Definir con Alumni la base legal/consentimiento; quitar del bundle los campos sensibles o servirlos tras autenticación; sacar los Excel del repositorio (y evaluar limpiar el historial) | Verificado |
| 3 | **El asistente depende de Google y falla con frecuencia.** En la verificación, la mayoría de los intentos desde la interfaz terminaron en "El asistente no pudo responder" tras ≈50 s por errores 503 ("alta demanda") en todos los modelos; solo algunos respondieron (a veces tras 40 s). `gemini-2.5-flash` devolvió 404 ("no disponible para nuevos usuarios") | Lista de modelos fija en el código (`MODELS`), servicio externo saturado, reintentos secuenciales sin streaming; se envían ≈28 mil tokens por pregunta | Cuota o plan dedicado, otro proveedor de respaldo, respuesta en *streaming* o aviso de progreso, y reducir el contexto (ver #9) | Observado y verificado |
| 4 | **6 vulnerabilidades en dependencias de desarrollo** (2 críticas: `vitest`, `tinypool`; 1 alta: `vite`; 3 moderadas: `@vitest/mocker`, `esbuild`, `vite-node`). En producción: 0 | Vite 5.4 y Vitest 2.1 están fijados en esas versiones | Actualizar a Vite ≥6 (8.4 es la última) y Vitest ≥4/5 (son cambios que rompen compatibilidad) y volver a correr todo; mientras, no exponer el servidor de desarrollo a redes no confiables | Verificado (`npm audit`) |
| 5 | **El workflow de CI nunca se vio ejecutar** | Se escribió pero no se comprobó en GitHub | Hacer push y revisar la pestaña *Actions*; añadir un distintivo (badge) al README | No verificado |

## Media

| # | Problema | Causa | Qué haría falta | Cómo se supo |
|---|---|---|---|---|
| 6 | **Respuesta tardía del chat resalta empresas aunque se cerró el panel** | `Chat.tsx` llama a `onShow(ids)` tras `await fetch` sin comprobar que el componente sigue montado | `AbortController` al desmontar o una bandera de montaje | Verificado con una prueba temporal (ya borrada): 1 empresa resaltada con el panel cerrado |
| 7 | **El grafo queda descentrado si cambia el tamaño de la ventana** | El `ResizeObserver` de `Graph.tsx` se desconecta tras el primer encuadre | Reencuadrar al cambiar el tamaño mientras la persona no haya hecho zoom manual | Observado en el navegador integrado |
| 8 | **Peso de la descarga**: JavaScript principal de 820 kB (177 kB comprimido; Vite avisa por superar 500 kB), que incluye `graph.json` (630 kB); `matches.json` (431 kB) se carga bajo demanda | `graph.json` se importa de forma estática | Separar y comprimir los JSON, cargar la ficha completa de cada empresa bajo demanda | Verificado (salida de `npm run build`) |
| 9 | **El chat reenvía todo el catálogo en cada pregunta** (≈112 000 caracteres, ≈28 mil tokens) | El modelo recibe las 615 empresas como contexto | Preseleccionar candidatas (búsqueda léxica o embeddings) o usar caché de contexto del proveedor | Verificado (`_catalog.ts`) |
| 10 | **Las empresas nuevas no tienen matches** | El Excel de matches se generó aparte (con IA) y `update_data.py` no lo amplía | Un proceso reproducible (con revisión humana) que clasifique la oferta y genere matches de las nuevas | Verificado |
| 11 | **Los veredictos automáticos pueden quitar conexiones sin revisión humana** | `certify.py --registrar` guarda "dudosa" para textos idénticos o casi sin términos en común y las dudosas entre sectores distintos se eliminan; el pipeline lo usa por defecto | Revisar las filas "Automática" de `Conexiones_validadas.csv` o un criterio más robusto | Por lectura de código y verificado en la prueba de punta a punta |
| 12 | **Lógica duplicada en Python y TypeScript** (respaldo por sector, `rank`, `MAX_DEGREE`, `FALLBACK_LINKS`) | Al filtrar, el navegador arma un grafo nuevo y no puede llamar a Python | Precalcular los grafos filtrados en Python o añadir una prueba que compare ambas implementaciones | Por lectura de código |
| 13 | **El pipeline solo lee un formato de Excel** | `read_participants` busca la hoja `Lista graduados participantes` y la fila con `No.`; otro formato lanza `ValueError` | Un lector configurable o una plantilla oficial de entrega | Por lectura de código |
| 14 | **Python sin versiones fijadas** (sin `pyproject.toml` ni lockfile) | Las librerías se piden con `uv run --with …` | Crear `pyproject.toml` y `uv.lock`; en desarrollo ya se vio un `Pandas4Warning` con pandas reciente (corregido) | Observado |
| 15 | **Sin linter ni formateador** | No hay ESLint ni Prettier en `web/package.json`; solo `tsc` estricto | Añadirlos y ejecutarlos en el CI | Verificado |
| 16 | **Sin pruebas del handler `/api/chat`, del plugin de Vite ni en navegador real** | jsdom no calcula diseño; el handler llama a la red | Pruebas del handler con `fetch` simulado y una prueba de extremo a extremo (Playwright) para zoom, encuadre y paneles | Verificado |
| 17 | **La orquestación de los scripts no tiene pruebas** (`update_data.rebuild()` y los `main()` de `certify`, `build_matches`, `export_excel`, `build_graph`) | Solo se prueban las funciones internas | Una prueba de integración sobre una copia temporal de los datos | Verificado (se corrieron a mano) |
| 18 | **Diseño síncrono del grafo en el hilo principal**: 120 pasos de d3-force cada vez que cambia el grafo mostrado | `computeLayout` es síncrono | Medir en navegador y, si hace falta, mover a un *Web Worker* o cachear la disposición | Por lectura de código; no medido en navegador |

## Baja

| # | Problema | Causa | Qué haría falta | Cómo se supo |
|---|---|---|---|---|
| 19 | **Accesibilidad:** la ventana de instrucciones declara `aria-modal` pero no atrapa el foco ni lo devuelve al botón que la abrió | `Welcome.tsx` solo enfoca el botón principal y cierra con Escape | Trampa de foco y retorno del foco | Por lectura de código; no probado con lector de pantalla |
| 20 | **Editar `web/api/*.ts` en desarrollo recarga toda la página** | Vite no actualiza en caliente los módulos cargados con `ssrLoadModule` | Aceptarlo o separar la lógica del handler | Observado |
| 21 | **Muchos enlaces web de empresas están muertos o apuntan a otro sitio**: el informe `Revision_paginas_web.csv` registra 144 de 310 sitios que no abren y 17 con error HTTP; solo 6 dominios se bloquean en `Paginas_sin_enlace.csv` | Los datos son autodeclarados; el script que generó el informe **no está en el repositorio**, así que no es reproducible | Versionar el script de revisión, correrlo periódicamente y corregir o quitar los enlaces rotos | Verificado (conteo del CSV) |
| 22 | **"Armenia" es ambigua** (declarada en Antioquia y en Quindío) y `CITY_DEPARTMENT` se mantiene a mano | Datos mal declarados en el formulario | Validar contra el catálogo DANE al limpiar | Verificado (lo imprime `build_graph.py`) |
| 23 | **Código muerto:** la propiedad `onZoom` de `Graph.tsx` ya no la usa `App.tsx` (solo las pruebas) | Se quitó el desvanecimiento del encabezado | Quitarla junto con sus pruebas | Verificado |
| 24 | **Los logos blancos son aproximados** (derivados por un script puntual que no está en el repositorio) | No se tienen los archivos oficiales en blanco | Reemplazar `web/src/assets/*-blanco.png` por los oficiales | Por lectura del proceso |
| 25 | **`maxDuration: 60` puede no estar permitido por el plan de Vercel** | Depende del plan | Comprobar el plan; si hay un tope menor, bajar `TOTAL_MS` | No verificado |
| 26 | **Las decisiones del panel de matches solo viven en el navegador** (`localStorage`) | No hay cuenta ni almacenamiento compartido | Guardarlas en un backend cuando haya identidad de usuario | Por lectura de código |

No se encontraron condiciones de carrera al cambiar filtros rápido (el grafo filtrado se calcula de forma síncrona); la única de este tipo es la del chat (#6).

## Resuelto recientemente

Nada se corrigió en el código durante esta documentación. Cambios recientes que ya no son problemas: el encabezado ya no cubre el grafo (se reemplazó por una barra superior fija), las conexiones de respaldo duplicadas se eliminaron con conjuntos de parejas en Python y TypeScript, y `update_data.py` ya no emite el aviso de pandas al escribir filas (`astype(object)` antes de `fillna`).
