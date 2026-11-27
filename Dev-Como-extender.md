# Cómo extender

Recetas paso a paso. Antes de cualquier cambio: instala (ver [Instalación local](Dev-Instalacion-local)) y confirma que las pruebas pasan. Al terminar, corre **todas** las suites y `tools/certify.py` (ver [Pruebas automáticas](Dev-Pruebas-automaticas)).

## 1. Sumar empresas nuevas (un Excel de la Semana de Innovación)

1. Deja el Excel en la raíz (el nombre debe terminar en `_AAAA_S.xlsx`, por ejemplo `…_2027_1.xlsx`, o usa `--prefix`).
2. `uv run --with pandas --with scikit-learn --with openpyxl python tools/update_data.py NUEVO_2027_1.xlsx --dry-run` y revisa qué entra, qué se deja fuera y qué sectores se asignan con `?`.
3. Si hace falta, corrige descripciones en `Descripciones_corregidas.csv` y datos como la ciudad en `Datos_adicionales_nuevas.csv` (por ID, p. ej. `SIE-2027-1-03`).
4. Corre el mismo comando sin `--dry-run`.
5. Corrige a mano los sectores dudosos en `Sector_relacionado_ia.csv` y regenera (`build_graph.py`, `build_matches.py`).
6. `git diff --stat`, pruebas y commit. Detalle y límites en [Datos y procesamiento](Dev-Datos-y-procesamiento#actualizar-con-un-excel-nuevo).

## 2. Sumar otra fuente de empresas (un CSV con las columnas de la base)

1. El CSV debe tener las 29 columnas de `Base_emprendedores_2026_2_limpia.csv` (ver [Modelo de datos](Dev-Modelo-de-datos)) y un `Eloqua Unique Identifier` único.
2. Agrégalo a `EXTRA_CSVS` en [`tools/build_graph.py`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/tools/build_graph.py) (hoy contiene `Emprendedores_nuevos_2026_2_limpia.csv`).
3. Agrega cada empresa a `Sector_relacionado_ia.csv`: **sin sector, la empresa se excluye** del grafo (se cuenta como "sin sector" al correr `build_graph.py`).
4. Regenera y certifica.

## 3. Mostrar un campo nuevo en la tarjeta

1. La columna debe existir en la base. Añade su etiqueta a `FIELD_ORDER` en `tools/build_graph.py`: la **posición en la lista es el orden en la tarjeta**.
2. Si su "sin dato" usa un texto de relleno nuevo, agrégalo a `PLACEHOLDERS`.
3. Regenera `graph.json`; la tarjeta ([`web/src/components/Card.tsx`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/src/components/Card.tsx)) muestra todos los pares de `fields` sin cambios de código.
4. Si el campo **no** debe mostrarse (dato interno), añádelo a la lista de excluidos de las pruebas (`EXCLUDED_LABELS` en `tests/test_build_graph.py`) en lugar de a `FIELD_ORDER`.

## 4. Añadir un filtro o un panel a la pantalla

No hay router: una "pantalla nueva" es un panel dentro de `App.tsx`.

1. Crea `web/src/components/<MiPanel>.tsx` con las props que necesite (recibe el grafo ya filtrado, `shown`, como `Chat` y `Matches`).
2. En [`web/src/App.tsx`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/src/App.tsx) añade una variante al tipo `Panel` (`{ type: "mipanel" }`), un botón en el bloque `.tools` que llame a `toggle({ type: "mipanel" })` y el renderizado condicional junto a `Chat`.
3. Estilos: usa la clase `panel` (posición y marco) y agrega las reglas propias en [`web/src/panels.css`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/src/panels.css) con las variables de [`styles.css`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/src/styles.css).
4. Si necesita datos pesados, impórtalo con `React.lazy` como `Matches`.
5. Prueba en `web/src/__tests__/<MiPanel>.test.tsx` (ver [Pruebas automáticas](Dev-Pruebas-automaticas#añadir-una-prueba)).

Para un **filtro nuevo del grafo**: añade la clave a `GraphFilter` y a `KEYS` en [`web/src/lib/filters.ts`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/src/lib/filters.ts), el atributo al nodo en `filter_attributes` de `tools/build_graph.py` y a `Company` en `web/src/types.ts`, y una etiqueta en `LABELS` de `Filters.tsx`.

## 5. Añadir un endpoint

Hoy solo existe `/api/chat`. El plugin de desarrollo está **fijado a esa ruta**.

1. Crea `web/api/<nombre>.ts` que exporte `POST` (o el método que uses) como `chat.ts`: recibe un `Request` web y devuelve una `Response`. Pon la lógica pura en `web/api/_<nombre>.ts` (los archivos con `_` no son endpoints) para poder probarla.
2. Para correrlo en local hay que **generalizar** el plugin `chatApi()` de [`web/vite.config.ts`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/vite.config.ts) *(cambio propuesto, no probado)*: montar `server.middlewares.use("/api", …)`, cargar el módulo con `ssrLoadModule(`/api${path}.ts`)` según la ruta pedida y llamar a la función exportada con el nombre del método (`mod[req.method]`).
3. Valida la entrada en el servidor (tamaño, tipos) y no confíes en lo que llegue del navegador; recuerda que **no hay autenticación**: decide si el endpoint necesita límite de uso (ver [Backend y API](Dev-Backend-y-API)).
4. Pruebas de la lógica pura en `web/src/__tests__/` y documenta el endpoint en la tabla de [Backend y API](Dev-Backend-y-API).

## 6. Cambiar las reglas del grafo

1. Las constantes están al inicio de `tools/build_graph.py`: `MIN_SIMILARITY`, `MIN_SIMILARITY_CROSS`, `MAX_DEGREE`, `FALLBACK_LINKS`, `STOPWORDS`, `GENERIC_WORDS`, `STEM_LENGTH`, `PALETTE`.
2. `MAX_DEGREE` y `FALLBACK_LINKS` **también están duplicadas** en `web/src/lib/filters.ts`: cámbialas en los dos lugares.
3. Regenera, corre `pytest` (varias pruebas fijan los umbrales) y `certify.py` (usa las constantes de `build_graph.py`, así que sigue consistente).
4. Un sector nuevo: la paleta tiene exactamente **16** colores y `assign_colors` lanza `ValueError` si hay más sectores; agrega colores a `PALETTE` y ajusta las pruebas y el contrato que suponen 16.

## 7. Corregir una conexión o bloquear un enlace

- **Conexión mala o dudosa:** en `Conexiones_validadas.csv` cambia `Veredicto` a `mala` (o `dudosa` entre sectores distintos) y corre `build_graph.py`: la pareja se quita y no se repone con otra sin revisar.
- **Sitio web que no debe abrirse desde la tarjeta:** agrega `Dominio,Motivo` a `Paginas_sin_enlace.csv` y corre `build_graph.py`; la dirección sigue visible como texto.

## 8. Añadir una variable de entorno

1. Léela **solo en el servidor** (`process.env.NOMBRE` en `web/api/…`). No uses el prefijo `VITE_` para secretos (Vite lo incrusta en el JavaScript público).
2. En local, agrégala a `web/.env.local`; si debe cargarla el servidor de desarrollo, el plugin solo lee las que empiezan por `GEMINI_` (cambia el prefijo en `loadEnv` de `vite.config.ts` para otras).
3. Configúrala en Vercel y vuelve a desplegar.
4. Documéntala (solo nombre y propósito) en [Variables de entorno](Dev-Variables-de-entorno).

## 9. Cambiar el modelo de IA

Edita la lista `MODELS` de [`web/api/chat.ts`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/api/chat.ts) (o define `GEMINI_MODEL`). Lista los modelos disponibles para tu llave con la API de modelos de Google antes de fijarlos: se retiran y se saturan con frecuencia. Prueba con una pregunta real y revisa el log del servidor (`chat: <modelo> <estado>` y `chat: <modelo> tokens=… en caché=…`). Cada modelo tiene su propio caché implícito: tras un cambio, la primera pregunta vuelve a procesar todo el catálogo.

## 10. Migraciones

No hay base de datos, por lo que no hay migraciones. El equivalente es un **cambio de esquema de los archivos**: actualiza las columnas de la base y de las pruebas, `FIELD_ORDER`, los tipos de `web/src/types.ts`, el contrato `specs/001-grafo-empresas-similares/contracts/graph-data.md`, regenera los artefactos y comprueba con `certify.py`.
