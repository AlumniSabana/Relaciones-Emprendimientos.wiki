# Datos y procesamiento

## De dónde vienen los datos

1. **Encuesta de emprendedores Alumni** (CSV crudo `Base_emprendedores_2026_2 .csv`, codificación `cp1252`). El cuaderno [`Data_relaciones.ipynb`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/Data_relaciones.ipynb) la limpia (quita columnas y filas inactivas, normaliza ciudades y departamentos —usa el servicio de datos abiertos de Colombia `datos.gov.co` (DANE) por URL—, unifica "Tipo de Empresa", descarta valores de relleno, aplica `Descripciones_corregidas.csv`, y asigna el **sector relacionado** con IA) y escribe `Base_emprendedores_2026_2_limpia.csv`.
2. **Tandas de la Semana de Innovación y Emprendimiento**: un Excel con nombre del emprendimiento, cargo y descripción. Se suma con `tools/update_data.py` (ver abajo).
3. **Clasificación y matches**: `Empresas clasificadas y matches.xlsx`, hecho aparte con IA (ver [Problemas conocidos](Dev-Problemas-conocidos) sobre su alcance).

## Reglas de limpieza al construir el grafo (`tools/build_graph.py`)

| Regla | Detalle |
|---|---|
| Empresas válidas | Sin ID duplicado; nombre de ≥3 caracteres que no empiece por "no tiene nombre"; con sector asignado |
| Valores de relleno | `No informa`, `No tiene`, `N/A`, `Ninguno`, etc. (y guiones o puntos sueltos) cuentan como "sin dato" y **no se muestran**. `No` es un dato real solo en `Empresa propia`, `Incubado en la Universidad` y `Emprendimiento activo` |
| Bogotá | Es una ciudad de Cundinamarca: toda empresa de Bogotá cuenta como del departamento de Cundinamarca |
| Ciudad manda | `CITY_DEPARTMENT` corrige el departamento de ciudades inequívocas (Medellín → Antioquia, Cartagena de Indias → Bolívar). Las ciudades declaradas en más de un departamento (hoy **Armenia**: Antioquia y Quindío) se imprimen para revisarlas a mano |
| Tamaño | Texto de `Tamaño` (Pequeña 1-50, Mediana 50-500, Grande >500) o, si falta, el código `T1`–`T4`; si se contradicen gana el texto. Los códigos "1", "2", "3" **no se interpretan** |
| Páginas web sin enlace | Dominios de `Paginas_sin_enlace.csv` (y subdominios) marcan `nolink: true`: la tarjeta muestra la dirección como texto |
| Completitud (`rank`) | Posición relativa por número de campos con dato |

## Cómo se calculan las conexiones

1. **Texto comparado**: solo `Servicio que ofrece` + `Descripción` (`SIMILARITY_COLUMNS`). Se excluyen forma legal, sector declarado y código de actividad, que son trámites y no oferta.
2. **Tokens** (`similarity_tokens`): minúsculas sin tildes, sin palabras vacías (`STOPWORDS`) ni genéricas de comercio (`GENERIC_WORDS`: venta, servicios, empresa…), **raíz de 7 letras** (`STEM_LENGTH`) y pares de raíces consecutivas dentro de una misma frase.
3. **Similitud**: `TfidfVectorizer(analyzer=similarity_tokens, sublinear_tf=True, min_df=2, max_df=0.1)` y coseno.
4. **Umbrales**: `MIN_SIMILARITY = 0.15` en el mismo sector; `MIN_SIMILARITY_CROSS = 0.30` entre sectores distintos.
5. **Selección voraz** de mayor a menor similitud con **máximo 10 conexiones por empresa** (`MAX_DEGREE`).
6. **Validación**: se quitan las parejas que `Conexiones_validadas.csv` marcó `mala`, y, entre sectores distintos, también las `dudosa`. Las `dudosa` del mismo sector se conservan. *No se reponen con otras sin revisar.*
7. **Respaldo por sector**: a cada empresa que queda sin conexiones se le unen hasta 3 (`FALLBACK_LINKS`) de su sector, prefiriendo las ya conectadas y, en empate, las más completas. Llevan `fallback: true`.

**Límites y heurísticas conocidas.** La raíz de 7 letras no es lematización ("hotel/hotelería" se unen, pero también puede unir palabras que no deberían). Las listas de palabras vacías y genéricas se hicieron a mano con los datos de 2026-2 (`shortcut:` en el código). Una descripción corta, vacía o copiada da conexiones pobres: de ahí el campo `Motivo` "Texto idéntico copiado" en `Conexiones_validadas.csv`. Agregar empresas cambia los pesos TF-IDF y por tanto puede crear conexiones nuevas entre empresas antiguas que **no tienen veredicto** todavía.

## Actualizar con un Excel nuevo

Un solo comando (desde la raíz del repositorio):

```bash
# 1. Ver qué haría, sin escribir nada
uv run --with pandas --with scikit-learn --with openpyxl python tools/update_data.py NUEVO_2027_1.xlsx --dry-run

# 2. Hacerlo
uv run --with pandas --with scikit-learn --with openpyxl python tools/update_data.py NUEVO_2027_1.xlsx
```

El prefijo de los IDs sale del nombre del archivo (`…_2027_1.xlsx` → `SIE-2027-1-`); si no se puede deducir, usar `--prefix SIE-2027-1-`.

```mermaid
flowchart TD
  A["Excel nuevo"] --> B["Limpiar: texto en una línea, sin emojis"]
  B --> C["Dejar fuera: ID o nombre ya existente, sin descripción"]
  C --> D["Aplicar Descripciones_corregidas.csv y Datos_adicionales_nuevas.csv por ID"]
  D --> E["Sector por votación de las 5 empresas más parecidas"]
  E --> F["Agregar filas AL FINAL de la base y de Sector_relacionado_ia.csv"]
  F --> G["build_graph.py"]
  G --> H["certify.py --registrar: veredictos automáticos para conexiones nuevas"]
  H --> I["build_graph.py de nuevo, para aplicarlos"]
  I --> J["build_matches.py y export_excel.py"]
  J --> K["certify.py (informe final)"]
```

Detalles de [`tools/update_data.py`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/tools/update_data.py):

- Solo lee el formato del Excel de graduados (hoja `Lista graduados participantes`, fila de encabezados con `No.`). **Otro formato falla**; habría que adaptar `tools/clean_new_companies.py`.
- **Dedupe**: se compara el ID (`prefijo + No`, 2 dígitos) y el nombre sin tildes ni mayúsculas contra la base y los archivos extra. Correr el mismo Excel dos veces no duplica nada (comprobado en `tests/test_update_data.py`).
- **Sector**: se vota con las `NEIGHBORS = 5` empresas más parecidas por TF-IDF (misma tokenización); si ninguna se parece, `Otros servicios`; si el sector ganador reúne menos del 50 % de los votos (`CONFIDENT`) se marca con `?` en la salida para revisarlo en `Sector_relacionado_ia.csv`.
- **Escritura**: `append_rows` agrega al final de cada CSV, conservando fin de línea y sin reescribir lo anterior.
- **Qué no hace**: no genera matches para las empresas nuevas (el Excel de matches se hizo aparte), no rellena NIT, correo ni ciudad (usar `Datos_adicionales_nuevas.csv`), y no hace commit.
- Después: revisar `git diff --stat`, correr las pruebas y hacer commit de los archivos que cambiaron.

## Certificación de relaciones

`tools/certify.py` corre 15 pruebas sobre `graph.json` y `matches.json` y **termina con código 1** si alguna falla (el CI también la ejecuta):

| # | Prueba |
|---|---|
| 1–2 | Ids de empresa únicos y con nombre; todo sector está en la leyenda |
| 3–5 | Toda conexión une empresas que existen; sin repetir y con `a < b`; ninguna empresa conectada consigo misma |
| 6 | Ninguna empresa pasa de 10 conexiones |
| 7 | Similitud mínima (0,15 / 0,30); el respaldo une solo empresas del mismo sector |
| 8 | Ninguna conexión que la validación rechazó sigue en el grafo |
| 9 | Toda empresa tiene conexiones (salvo la única de su sector) |
| 10–15 | Matches: entre empresas del grafo; sin una empresa consigo misma ni con otra del mismo nombre; sin repetir; relación y afinidad conocidas; con motivo; la oferta clasificada es de empresas del grafo |

Además reporta cuántas conexiones **por similitud** no tienen veredicto en `Conexiones_validadas.csv` y las escribe en `Conexiones_por_revisar.csv` con un veredicto automático: **texto idéntico → `dudosa`; ≥2 términos en común (`MIN_SHARED_TERMS`) → `ok`; si no → `dudosa`**. Con `--registrar` se guardan en `Conexiones_validadas.csv` con `Motivo` que empieza por "Automática". Es una regla simple, no una revisión humana; las `dudosa` entre sectores distintos se eliminan del grafo al regenerar.

## Matches y catálogo del chat

`tools/build_matches.py` lee las hojas `Empresas` y `Matches complementarios`, descarta filas con ids fuera del grafo, relación o afinidad desconocidas, pares repetidos o de una empresa consigo misma, y escribe `matches.json` y `_catalog.ts` (oferta limitada a 200 caracteres por empresa). Las empresas que no están en el Excel (por ejemplo las agregadas después) quedan en el catálogo con el servicio o la descripción de la base, pero **sin matches**.
