# Variables de entorno

Solo nombres y propósito. **Nunca** se documentan ni se versionan valores.

| Variable | Propósito | ¿Obligatoria? | Dónde se usa |
|---|---|---|---|
| `GEMINI_API_KEY` | Llave de la API de Google Gemini con la que la función del asistente llama al modelo | **Obligatoria solo para el asistente.** Sin ella `POST /api/chat` responde `503` y el resto de la página funciona normal | [`web/api/chat.ts`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/api/chat.ts) (`process.env.GEMINI_API_KEY`) |
| `GEMINI_MODEL` | Nombre de un modelo de Gemini para probar **primero**, antes de la lista de modelos de respaldo | Opcional | [`web/api/chat.ts`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/api/chat.ts) (lista `MODELS`) |

## Dónde se configuran

| Entorno | Cómo |
|---|---|
| Desarrollo local | Archivo `web/.env.local` con líneas `NOMBRE=valor`. El plugin de Vite lo carga al arrancar con `loadEnv(mode, root, "GEMINI_")`: **solo se leen variables con prefijo `GEMINI_`**. Reiniciar `npm run dev` tras cambiarlo |
| Producción | Panel de Vercel → *Settings → Environment Variables*, y volver a desplegar. *No verificado desde este entorno* (no hay acceso al panel) |
| CI (GitHub Actions) | No usa ninguna; el workflow no tiene secretos y ninguna prueba llama a Gemini |

## Qué no existe

- No hay variables `VITE_*`: **nada se expone al navegador**. No uses ese prefijo para secretos: Vite incrusta las `VITE_*` en el JavaScript público.
- Los scripts de Python (`tools/`) y sus pruebas no leen variables de entorno.
- `.gitignore` ignora `.env*`; en los archivos versionados no se encontraron llaves ni tokens (se buscaron patrones de claves de Google, OpenAI y GitHub).
