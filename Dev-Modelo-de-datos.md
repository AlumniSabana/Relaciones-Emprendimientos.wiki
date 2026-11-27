# Modelo de datos

**No hay base de datos ni migraciones.** El "modelo" son archivos: CSV y Excel de entrada, y tres artefactos generados que consume la aplicación. Un cambio de esquema se aplica **regenerando los artefactos** (ver [Datos y procesamiento](Dev-Datos-y-procesamiento)) y actualizando el contrato en [`specs/001-grafo-empresas-similares/contracts/graph-data.md`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/specs/001-grafo-empresas-similares/contracts/graph-data.md) y los tipos de [`web/src/types.ts`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/src/types.ts).

La **clave de empresa** es `Eloqua Unique Identifier` (en los artefactos, `id`): `DUNID…` para la base original y `SIE-AAAA-S-NN` para las tandas de la Semana de Innovación.

## Entradas

| Archivo | Columnas | Filas (hoy) | Quién lo edita |
|---|---|---|---|
| `Base_emprendedores_2026_2_limpia.csv` | 29: `Mapped to Contact`, `Cargo`, `ID de Empresa (NIT)`, `Nombre de empresa`, `Razón Social`, `Dirección de correo electrónico`, `Fecha de Fundación`, `Tipo de Empresa`, `Sector`, `Volumen de Ingresos`, `Volumen`, `Tamaño`, `Tamaño Empresa`, `ODS`, `Página Web`, `Redes Sociales`, `Servicio que ofrece`, `Descripción`, `País`, `Departamento`, `Ciudad`, `Incubado en la Universidad`, `Emprendimiento activo`, `Empresa propia`, `Teléfono`, `Dirección`, `Eloqua Unique Identifier`, `Descripción completa`, `Sector relacionado` | 609 | A mano o con `update_data.py` (agrega al final) |
| `Emprendedores_nuevos_2026_2_limpia.csv` | Las mismas 29 | 12 | Se generaba con `clean_new_companies.py`; hoy se lee tal cual |
| `Sector_relacionado_ia.csv` | `Eloqua Unique Identifier`, `Nombre de empresa`, `Sector relacionado` | 621 | A mano o con `update_data.py` |
| `Conexiones_validadas.csv` | `Id empresa A`, `Id empresa B`, `Empresa A`, `Empresa B`, `Sector A`, `Sector B`, `Similitud`, `Veredicto` (`ok`/`dudosa`/`mala`), `Motivo` | 1 702 | A mano o con `certify.py --registrar` |
| `Descripciones_corregidas.csv` | `Eloqua Unique Identifier`, `Nombre de empresa`, `Descripción`, `Servicio que ofrece`, `Sector` | 499 | A mano |
| `Datos_adicionales_nuevas.csv` | `Eloqua Unique Identifier`, `Nombre de empresa`, `País`, `Departamento`, `Ciudad` (admite cualquier columna de la base) | 1 | A mano |
| `Paginas_sin_enlace.csv` | `Dominio`, `Motivo` | 6 | A mano |
| `Empresas clasificadas y matches.xlsx` | Hojas `Empresas` (incluye `Id empresa`, `Producto o servicio resumido`, `Naturaleza de la oferta`, `Tipo de producto o servicio`), `Matches complementarios` (`ID match`, `ID empresa origen`, `Empresa origen`, `Oferta origen`, `Relación para origen`, `ID contraparte`, `Empresa contraparte`, `Oferta contraparte`, `Afinidad estimada`, `Motivo del match`, `Validación previa`), `Conexiones` y `Criterios y revisión` | 615 empresas, 1 350 matches | Generado aparte (con IA); lo lee `build_matches.py` |
| Excel de una tanda nueva | Hoja `Lista graduados participantes`; fila de encabezados con `No.`, `Nombre`, `Programa de grado`, `Cargo`, `Nombre de emprendimiento`, `Descrición`. **Solo se usan** `No.`, `Nombre de emprendimiento`, `Cargo` y la descripción; los nombres de personas no se guardan | 12 (2026-2) | Lo entrega Alumni |

## Salidas que consume la aplicación

### `web/src/data/graph.json`

```json
{
  "generated": "2026-11-05",
  "sectors": [{ "name": "Moda y textiles", "color": "#000075" }],
  "nodes": [{
    "id": "DUNID000002657169", "name": "Meuf By Ana Paternina", "sector": "Moda y textiles", "rank": 0.2508,
    "fields": [["Servicio que ofrece", "Venta de ropa"]],
    "department": "Cundinamarca", "city": "Bogotá, D.C.", "size": "Pequeña (1-50 empleados)", "nolink": true
  }],
  "edges": [{ "a": "DUNID…", "b": "DUNID…", "w": 0.471 }, { "a": "DUNID…", "b": "DUNID…", "w": 0, "fallback": true }]
}
```

| Campo | Significado |
|---|---|
| `sectors` | 16 entradas, orden alfabético, color único |
| `nodes[].rank` | Completitud relativa de 0 (más campos con dato) a 1 (menos); desempate por id. Controla la posición radial |
| `nodes[].fields` | Pares `[etiqueta, valor]` en el orden de `FIELD_ORDER` ([`tools/build_graph.py`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/tools/build_graph.py)); **solo los que tienen dato real**. Nunca incluye `Descripción`, `Eloqua Unique Identifier`, `Mapped to Contact`, `Volumen de Ingresos`, `Tamaño Empresa` ni `Sector relacionado` |
| `department`, `city`, `size` | Para los filtros; presentes solo si hay dato. Bogotá cuenta como Cundinamarca; el tamaño se agrupa en 3 niveles |
| `nolink` | `true` si el dominio de su página web está en `Paginas_sin_enlace.csv` |
| `edges[].w` | Similitud coseno (0–1). `a < b`; sin repetidos |
| `edges[].fallback` | Conexión por sector (punteada), con `w` bajo o 0 |

Hoy: 615 nodos, 1 541 aristas (180 de respaldo). Pesa ≈630 kB y viaja completo al navegador. **Incluye correo (603 de 615 empresas) y teléfono (39)**; ver [Problemas conocidos](Dev-Problemas-conocidos).

### `web/src/data/matches.json`

```json
{
  "generated": "2026-11-19",
  "offers": { "<id>": { "summary": "…", "nature": "Producto|Servicio|Producto y servicio|Por precisar", "category": "…" } },
  "matches": [{ "id": "M0001", "a": "<id origen>", "b": "<id sugerido>", "rel": "Proveedor", "aff": "Alta", "why": "…", "check": "…" }]
}
```

`rel` ∈ {`Proveedor`, `Posible cliente`, `Alianza comercial`} y se lee **desde `a`**: "`b` podría ser proveedor de `a`". `aff` ∈ {`Alta`, `Media`}. La aplicación invierte la relación para la otra empresa (`INVERSE` en [`web/src/lib/matches.ts`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/src/lib/matches.ts)). Hoy: 1 350 matches y 615 empresas con oferta clasificada.

### `web/api/_catalog.ts`

```ts
export const CATALOG = "<id>|<nombre>|<sector>|<ciudad>|<departamento>|<tamaño>|<categoría>|<oferta (≤200 caracteres)>\n…";
```

Una línea por empresa, sin correos ni teléfonos (verificado: no contiene `@`). Los `|` dentro de un valor se reemplazan por `/`.

### Salidas auxiliares

- `Conexiones_empresas.csv`: una fila por empresa y vecina (cada conexión aparece dos veces): `Empresa`, `Sector`, `Empresa conectada`, `Sector de la conectada`, `Similitud`, `Tipo` (`Similitud` o `Mismo sector (respaldo)`), `Validación` (`ok`, `dudosa`, `sin revisar` o `no aplica (respaldo)`), `Id empresa`, `Id conectada`.
- `Empresas_en_la_pagina.xlsx`: hoja `Empresas` (37 columnas: datos de la tarjeta, datos de la base que la tarjeta no muestra, número de conexiones y empresas conectadas) y hoja `Conexiones`.
- `Conexiones_por_revisar.csv` (solo existe si hay conexiones sin veredicto): mismas columnas que `Conexiones_validadas.csv`, con veredicto automático propuesto.

## Índices y relaciones

No hay índices: la aplicación recorre arreglos en memoria (≈600 empresas). Las relaciones entre archivos son por `id`: `Sector_relacionado_ia.csv` ↔ base, `Conexiones_validadas.csv` (`Id empresa A/B`) ↔ aristas (`a`/`b`, con `a < b`), `matches.json` (`a`/`b`) ↔ nodos.
