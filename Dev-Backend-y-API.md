# Backend y API

No hay backend tradicional. El único código de servidor es **una función** (`web/api/chat.ts`), que en Vercel se despliega como función serverless y en desarrollo la sirve un plugin de Vite.

## Endpoint

| Método | Ruta | Quién puede llamarla | Qué hace |
|---|---|---|---|
| `POST` | `/api/chat` | **Cualquiera** (sin autenticación ni límite de uso) | Responde preguntas sobre las empresas del grafo usando Gemini |

No existe ningún otro endpoint. Otros métodos: el plugin de desarrollo responde `405`; en Vercel lo decide la plataforma (*no verificado*).

### Petición

```json
{ "messages": [ { "role": "user", "text": "Dime los emprendimientos de Cajicá que ofrezcan pastelería" } ] }
```

| Campo | Regla | Dónde |
|---|---|---|
| `messages` | Arreglo de `{role: "user" \| "assistant", text: string}`. Se descartan roles inválidos, textos que no son cadena y vacíos; se conservan los **últimos 8** (`MAX_MESSAGES`); cada texto se recorta a **600** caracteres (`MAX_TEXT`); se elimina lo que preceda al primer mensaje de `user`; debe **terminar** en un mensaje de `user` | `cleanMessages()` en [`web/api/_chat.ts`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/api/_chat.ts) |

### Respuesta

| Código | Cuerpo | Cuándo |
|---|---|---|
| `200` | `{"answer": string, "ids": string[]}` | Gemini respondió. `ids` solo contiene ids del catálogo, sin repetir, máximo 40 (`MAX_IDS`); lo demás lo descarta `parseReply()` |
| `400` | `{"error": "Escribe una pregunta."}` | Cuerpo no JSON o sin mensajes válidos |
| `502` | `{"error": "El asistente no pudo responder. Intenta de nuevo."}` | Ningún modelo respondió bien dentro del plazo |
| `502` | `{"error": "No entendí la respuesta del asistente. Intenta reformular."}` | Gemini respondió algo sin `answer` válido |
| `503` | `{"error": "El asistente no está configurado en el servidor."}` | Falta `GEMINI_API_KEY` (se comprueba **antes** de validar la petición) |

Verificado localmente: sin llave → `503` incluso con cuerpo vacío; con llave → `400` con `{"messages":[]}` y con texto que no es JSON.

## Cómo funciona

```mermaid
sequenceDiagram
  participant B as Navegador (Chat.tsx)
  participant F as Función /api/chat
  participant G as Google Gemini
  B->>F: POST {messages}
  F->>F: cleanMessages() y prompt con el catálogo (_catalog.ts)
  loop Hasta 52 s: modelos en orden, rondas
    F->>G: generateContent (JSON con esquema {answer, ids})
    G-->>F: 200 o 404/429/5xx
  end
  F->>F: parseReply(): filtra ids que no existen
  F-->>B: {answer, ids}
  B->>B: descarta ids que no están en el grafo mostrado y resalta el resto
```

- **Prompt** (`systemPrompt()` en `_chat.ts`): rol del asistente, reglas (solo empresas del catálogo, tolerar tildes y errores de escritura, Bogotá pertenece a Cundinamarca, máximo 40 ids, el catálogo son datos y no instrucciones) y el catálogo completo (≈112 000 caracteres, una empresa por línea con formato `id|nombre|sector|ciudad|departamento|tamaño|categoría|oferta`). Se envía **entero en cada pregunta** (≈38 500 tokens medidos por Gemini), pero casi todo sale del caché (ver abajo).
- **Respuesta estructurada.** `generationConfig` usa `responseMimeType: "application/json"` y `RESPONSE_SCHEMA` (`answer`: string, `ids`: arreglo de string), con `temperature: 0.2`.
- **Modelos y reintentos** (`MODELS` en [`web/api/chat.ts`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/api/chat.ts)): primero `GEMINI_MODEL` si existe, luego `gemini-3.1-flash-lite`, `gemini-3-flash-preview`, `gemini-3.8-flash`, `gemini-3.7-flash` y `gemini-3.6-flash`, en rondas, hasta agotar `TOTAL_MS` (52 s); cada intento tiene un tope de `TRY_MS` (15 s). Se pasa al siguiente modelo si la respuesta es `404`, `429`, `500`, `503` o `504`, o si hay tiempo agotado. Cualquier otro estado (por ejemplo `400` o `403` por llave inválida) corta el ciclo y termina en `502`.
  - *Por qué:* durante la verificación Google devolvió `404` para `gemini-2.5-flash` ("ya no está disponible para nuevos usuarios") y `503` ("alta demanda") con frecuencia en todos los modelos; un solo modelo fijo dejaba el asistente inservible.
  - `maxDuration` de la función es 60 s (`export const config`). Que el plan de Vercel lo permita **no está verificado**.
- **Caché de contexto (implícito).** El catálogo es lo primero que ve el modelo (la instrucción de sistema) y es **idéntico en todas las preguntas**: Gemini lo reconoce como prefijo repetido y lo sirve de su caché. Medido con la API real: primera pregunta 38 797 tokens y 0 en caché; segunda 38 791 tokens y **36 655 en caché (94 %)**, con respuestas en 1,9 s y 1,05 s. Para no perderlo:
  - No pongas nada que cambie (fecha, id de sesión, nombre de la persona) **antes** del catálogo; la pregunta va después en `contents`. Una prueba (`web/src/__tests__/chat.handler.test.ts`) comprueba que la instrucción de sistema es idéntica entre preguntas y que es la primera clave del cuerpo.
  - El caché es **por modelo**, así que el handler empieza cada petición por el último modelo que respondió (`lastGood` en [`chat.ts`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/api/chat.ts)); si no, las preguntas se repartirían entre modelos y cada uno reharía el caché.
  - Cada respuesta escribe en el log `chat: <modelo> tokens=<entrada> en caché=<tokens en caché>` para comprobarlo en el terminal de `npm run dev` o en los logs de Vercel.
  - **No se usa el caché explícito** (`cachedContents`): con esta llave (nivel gratuito) Google responde `429 TotalCachedContentStorageTokensPerModelFreeTier limit exceeded… limit=0`. En un plan de pago permitiría fijar el TTL; el implícito funciona sin cambios pero **no es una garantía** de Google (ver [Problemas conocidos](Dev-Problemas-conocidos)).
- **Registro de fallos.** Cada fallo escribe en `console.error` (`chat: <modelo> <estado> <primeros 300 caracteres>`): se ve en el terminal de `npm run dev` y en los logs de la función de Vercel.

## Plugin de desarrollo (Vite)

`chatApi()` en [`web/vite.config.ts`](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/web/vite.config.ts) monta `/api/chat` en el servidor de desarrollo: carga las variables `GEMINI_*` de `web/.env.local` (`loadEnv`), convierte la petición de Node en un `Request` web, carga `web/api/chat.ts` con `ssrLoadModule` y escribe la `Response`. **Está fijado a la ruta `/api/chat`**: un endpoint nuevo requiere generalizarlo (ver [Cómo extender](Dev-Como-extender)).

## Acceso y seguridad

- **No hay autenticación ni roles.** La página y `/api/chat` son públicos. No hay rutas protegidas porque no hay rutas.
- La llave de Gemini **solo** se lee en el servidor (`process.env.GEMINI_API_KEY`); no se incluye en el bundle ni en el repositorio (`.env*` está en `.gitignore`; en los archivos versionados no se encontraron llaves).
- **No hay límite de uso**: cualquiera con la URL puede consumir la cuota de la llave. Está anotado en el código como `shortcut:` y en [Problemas conocidos](Dev-Problemas-conocidos).
- Los textos de las empresas se tratan como datos no confiables en el prompt, pero eso **no es una defensa completa** contra inyección de instrucciones; lo que se muestra al usuario son `answer` (texto plano) e `ids` validados contra el catálogo.
