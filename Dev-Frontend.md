# Frontend

## Stack

| Pieza | Detalle | Archivo |
|---|---|---|
| React 18.3 + TypeScript 5 (estricto) | Una sola pantalla, **sin router** | [`web/package.json`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/package.json), [`web/tsconfig.json`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/tsconfig.json) |
| Vite 7 (y Vitest 4) | Servidor de desarrollo, compilación y pruebas | [`web/vite.config.ts`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/vite.config.ts) |
| d3-force, d3-zoom, d3-selection | Disposición del grafo (fuerzas) y zoom/arrastre directo sobre el SVG. **No** se usa d3 para dibujar: React dibuja los nodos | [`web/src/lib/layout.ts`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/src/lib/layout.ts), [`web/src/components/Graph.tsx`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/src/components/Graph.tsx) |
| `@fontsource-variable/libre-franklin` y `playfair-display` | Tipografías empaquetadas (no se piden a Google) | [`web/src/main.tsx`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/src/main.tsx) |
| CSS plano con variables | Sin Tailwind ni CSS-in-JS | [`web/src/styles.css`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/src/styles.css), [`web/src/panels.css`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/src/panels.css) |

## Pantalla y componentes

La pantalla es una barra superior de ancho completo y, debajo, la barra lateral (siempre visible) y el lienzo con el grafo. Los paneles (asistente y matches) y la tarjeta de empresa flotan sobre el lienzo.

![Grafo con el sector Alimentos y bebidas resaltado: sus empresas en verde, con el nombre de las 10 con más información, y el resto atenuado](images/app-sector-resaltado.jpg)

| Componente | Responsabilidad | Archivo |
|---|---|---|
| `App` | Todo el estado de la pantalla y la composición | [`App.tsx`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/src/App.tsx) |
| `Header` | Barra superior: logo TalentHub, título, logo La Sabana | [`components/Header.tsx`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/src/components/Header.tsx) |
| `Search` | Búsqueda por nombre, sector o palabras de la descripción | [`components/Search.tsx`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/src/components/Search.tsx) |
| `Filters` | Departamento, ciudad y tamaño; arma un grafo nuevo con las empresas que cumplen | [`components/Filters.tsx`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/src/components/Filters.tsx) |
| `Legend`, `LineKey` | Sectores con conteo (clic = resaltar sector) y explicación de línea continua/punteada | `components/Legend.tsx`, `components/LineKey.tsx` |
| `Graph` | SVG: nodos, aristas, zoom, arrastre, etiquetas y estados de selección | [`components/Graph.tsx`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/src/components/Graph.tsx) |
| `Card`, `ConnectionFilters` | Tarjeta de la empresa seleccionada (solo campos con dato) y filtro de sus conexiones | `components/Card.tsx`, `components/ConnectionFilters.tsx` |
| `Chat` | Panel del asistente; hace `POST /api/chat` | [`components/Chat.tsx`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/src/components/Chat.tsx) |
| `Matches` | Panel de matches "tipo citas"; carga diferida | [`components/Matches.tsx`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/src/components/Matches.tsx) |
| `Welcome` | Ventana de instrucciones al iniciar y desde el botón del final de la barra lateral | [`components/Welcome.tsx`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/src/components/Welcome.tsx) |

### Capturas de las pantallas clave

Todas tomadas de la aplicación en ejecución con datos del grafo; ninguna muestra tarjetas de empresa (que incluyen correo y teléfono).

![Ventana de instrucciones que se abre al iniciar: ocho pasos numerados sobre cómo usar la herramienta, casilla "No mostrar al iniciar" y botón "Entendido, empezar"](images/app-guia-de-uso.jpg)

![Grafo filtrado por la ciudad de Cajicá: 24 de 615 empresas, con el desplegable de departamento, ciudad y tamaño abierto en la barra lateral](images/app-filtro-por-ciudad.jpg)

![Panel de matches para la empresa Postres Lirole: la candidata Cremas Vegetales con la etiqueta "Podría ser tu proveedor", afinidad alta, el motivo y los botones Pasar y Me interesa](images/app-matches.jpg)

![Panel del asistente de IA recién abierto, con tres preguntas de ejemplo y el cuadro de texto para escribir](images/app-asistente.jpg)

Lógica sin React, con pruebas propias, en `web/src/lib/`: `search.ts` (ranking y fragmentos), `filters.ts` (filtro del grafo y opciones con conteo), `connections.ts` (filtro de conexiones de una empresa), `layout.ts` (posiciones), `matches.ts` (candidatos y relación invertida), `links.ts` (qué direcciones web se enlazan), `graph.ts` (utilidades de sectores).

## Estado

No hay librería de estado: todo es `useState` en `App.tsx`.

| Estado | Tipo | Qué controla |
|---|---|---|
| `chosen` | `Selection` (`company` \| `sector` \| `group` \| `null`, en [`types.ts`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/src/types.ts)) | Qué está resaltado. `group` es la respuesta del asistente (lista de ids) |
| `focus` | `{id, key}` | Petición de centrar una empresa; `key` cambia en cada petición para poder repetirla |
| `filter` | `GraphFilter` | Departamento, ciudad, tamaño. `applyFilter` produce el grafo mostrado (`shown`) |
| `neighborFilter` | `NeighborFilter` | Cercanía mínima y "mismo tamaño" de las conexiones de la empresa seleccionada; se reinicia al cambiar la selección |
| `panel` | `{type:"chat"} \| {type:"matches", id?} \| null` | Panel abierto |
| `welcome` | `boolean` | Ventana de instrucciones |

Cuando hay filtro activo, **grafo, búsqueda, leyenda, asistente y matches trabajan solo con las empresas filtradas** (reciben `shown`). Una empresa seleccionada que el filtro deja fuera deja de estar seleccionada.

## El grafo (`Graph.tsx` y `layout.ts`)

- **Disposición.** `computeLayout` corre d3-force síncrono: 120 pasos, semilla fija (generador congruencial), fuerza radial por `rank` (las empresas con más campos con dato quedan al centro), `forceLink`, `forceManyBody` y `forceCollide`. Luego `equalizeAngles` reparte los ángulos por anillos para que el grafo quede parejo. El radio crece con la raíz cuadrada del número de empresas (`layoutRadius`).
- **Zoom y arrastre.** `d3-zoom` se aplica directo al grupo SVG; **no pasa por el estado de React** (si pasara, cada movimiento volvería a dibujar ~600 nodos). El factor de zoom se publica en la variable CSS `--k` para que las etiquetas conserven tamaño en pantalla (`font-size: calc(12px / var(--k))`).
- **Encuadre.** Un `ResizeObserver` vigila el lienzo todo el tiempo. Se encuadra cuando el SVG tiene tamaño por primera vez, al cambiar el grafo (filtros) y al redimensionar **mientras la persona no haya movido la vista**. Si ya la movió (rueda o arrastre: el evento de d3-zoom trae `sourceEvent`) o se centró una empresa, un cambio de tamaño conserva el mismo centro y el mismo zoom (se desplaza media diferencia de ancho y de alto). La bandera es `touchedRef` en [`Graph.tsx`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/src/components/Graph.tsx); un encuadre del programa (`fit`) la apaga.
- **Selecciones.** Empresa: ella y sus vecinas con el color de su sector. Sector: todas las empresas del sector y sus conexiones internas, con el nombre de las 10 de `rank` más bajo. Grupo: las empresas del asistente, todas con nombre. Lo demás va a un grupo `.dimmed` (opacidad 0,35 y desenfoque).
- **Aristas de respaldo** (`fallback: true`) se dibujan punteadas.

## Estilos y tokens de diseño

Los tokens están en `:root` de [`styles.css`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/src/styles.css) y copian los de la página de TalentHub (herramientas-cdp):

| Variable | Valor | Uso |
|---|---|---|
| `--brand` / `--brand-900` | `#00135b` | Barra superior, botones principales, títulos |
| `--brand-950`, `--brand-700`, `--brand-300`, `--brand-100`, `--brand-50` | `#000e42`, `#00387d`, `#93aac9`, `#d9e1ef`, `#eef2f8` | Hover, estado activo, bordes y fondo |
| `--line` | `#d9e1ef` | Bordes de la interfaz |
| `--bg`, `--text`, `--muted` | `#eef2f8`, `#364153`, `#5f6b76` | Fondo, texto, texto secundario |
| `--gray`, `--gray-edge` | `#c8ccd0`, `#d9dce0` | Nodos y aristas sin color |
| `--font-sans`, `--font-display` | Libre Franklin Variable; Playfair Display Variable (cursiva) | Texto y títulos |
| `--topbar-h` | `64px` (56 px en pantallas de ≤760 px) | Alto de la barra superior |

- Los **colores de sector** no están en CSS: salen de `graph.json` (`sectors[].color`, 16 colores de la paleta `PALETTE` de `tools/build_graph.py`).
- **Modo claro/oscuro: no existe.**
- **Responsive:** por debajo de 760 px la barra lateral pasa arriba (máx. 45 % del alto) y se oculta el logo de La Sabana. En ventanas de unos 800 px o menos el panel del asistente o de matches se monta sobre la tarjeta de empresa.

## Llamadas a la API y almacenamiento en el cliente

- Única llamada: `fetch("/api/chat", {method: "POST"})` en `Chat.tsx`, con los últimos 8 mensajes (`HISTORY`) como contexto. **No hay caché de respuestas**; el historial vive en el estado del componente y se pierde al cerrar el panel. Contrato en [Backend y API](Dev-Backend-y-API).
- `localStorage` (siempre dentro de `try/catch`; la página funciona sin él):

| Clave | Quién la escribe | Contenido |
|---|---|---|
| `welcome-seen-v1` | `Welcome.tsx` | `"1"` si la persona marcó "No mostrar al iniciar"; se borra si no |
| `matches-v1` | `Matches.tsx` | JSON `{<idEmpresa>: {liked: [ids], passed: [ids]}}` con las decisiones del panel de matches |

## Seguridad en el cliente

- La columna "Página Web" se enlaza solo si `webUrl()` ([`lib/links.ts`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/src/lib/links.ts)) la reconoce como `http`/`https`; nunca `javascript:`, `data:` ni `mailto:`. Los enlaces llevan `rel="noopener noreferrer"`. Las empresas marcadas `nolink` (dominios de `Paginas_sin_enlace.csv`) muestran la dirección como texto.
- Las respuestas del asistente se muestran como texto plano (React escapa); nunca se inyecta HTML.

## Pruebas del frontend

Ver [Pruebas automáticas](Dev-Pruebas-automaticas). Las pruebas de componentes usan jsdom, que **no calcula diseño**: el zoom real y los estilos no se prueban ahí (el encuadre sí, con un tamaño de lienzo y un `ResizeObserver` simulados en `Graph.resize.test.tsx`).
