# Despliegue

> **Estado de la verificación.** No hay acceso al panel de Vercel ni a la pestaña Actions desde este entorno. Lo que sigue describe lo que **el código y la documentación del proyecto implican**; lo que depende del panel está marcado *no verificado*.

## Dónde se despliega

| Parte | Plataforma | Cómo |
|---|---|---|
| Página (archivos estáticos) | Vercel *(no verificado)* | Proyecto con *Root Directory* `web` y preset Vite, según la documentación del proyecto. Compila con `npm run build` (`tsc --noEmit` + `vite build`) y publica `web/dist` |
| Función `/api/chat` | Vercel Functions *(no verificado)* | Cada archivo de `web/api/` que **no** empiece por `_` es un endpoint (convención de Vercel); `_chat.ts` y `_catalog.ts` son módulos de apoyo. `chat.ts` exporta `POST` y `config.maxDuration = 60` |
| Datos | Dentro del repositorio | `graph.json`, `matches.json` y `_catalog.ts` se **versionan**; no se generan en el despliegue |

En el repositorio **no hay** `vercel.json`: la configuración vive en el panel de Vercel.

## Pipeline

1. Regenerar datos si cambiaron (ver [Datos y procesamiento](Dev-Datos-y-procesamiento)) y correr `tools/certify.py`.
2. Correr las pruebas (ver [Pruebas automáticas](Dev-Pruebas-automaticas)) y `npm run build`.
3. Commit y push a `main`.
4. **GitHub Actions** ([`.github/workflows/ci.yml`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/.github/workflows/ci.yml)) corre en cada push y pull request:
   - Job `datos` (Ubuntu, Python 3.12): `pip install pandas scikit-learn openpyxl pytest`, `pytest -q` y `python tools/certify.py`.
   - Job `web` (Ubuntu, Node 22, en `web/`): `npm ci`, `npm test`, `npm run build`.
   - *El workflow nunca se vio ejecutar durante esta documentación (no verificado).*
5. Vercel despliega el push a `main` *(no verificado)*.

## Variables que hay que configurar

Solo `GEMINI_API_KEY` (y opcionalmente `GEMINI_MODEL`) en Vercel. Ver [Variables de entorno](Dev-Variables-de-entorno).

## Cómo verificar un despliegue

1. Abrir la URL: debe aparecer la ventana de instrucciones y, al cerrarla, el grafo con 615 empresas (el contador de la barra lateral muestra los totales por sector).
2. Probar la función sin gastar cuota (no llega a llamar a Gemini):

   ```bash
   curl -s -X POST https://<tu-dominio>/api/chat -H "Content-Type: application/json" -d '{"messages":[]}'
   ```

   | Respuesta | Significa |
   |---|---|
   | `{"error":"Escribe una pregunta."}` (400) | Función desplegada **y** `GEMINI_API_KEY` presente |
   | `{"error":"El asistente no está configurado en el servidor."}` (503) | Función desplegada pero falta la variable |
   | 404 | La función no se desplegó (revisar *Root Directory* y que `web/api/chat.ts` esté en el despliegue) |

   Este comportamiento se verificó en local (sin llave → 503; con llave → 400); en Vercel *no verificado*.
3. En la página, abrir **Preguntar al asistente** y usar uno de los ejemplos. Puede tardar hasta ~50 s si Google está saturado; ver [Problemas conocidos](Dev-Problemas-conocidos).

## Riesgos de despliegue conocidos

- `maxDuration = 60` requiere que el plan de Vercel lo permita *(no verificado)*; si el plan tiene un tope menor, el reintento largo de modelos se cortará antes.
- Cualquier cambio en `web/api/_catalog.ts` o en los JSON cambia el tamaño de la función y del bundle; `graph.json` (≈630 kB) está dentro del JavaScript principal.
- No hay despliegues de prueba documentados (previews por rama): no se verificó si Vercel los crea.
