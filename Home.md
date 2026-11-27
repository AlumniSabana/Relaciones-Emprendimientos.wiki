# Relaciones-Emprendimientos — manual técnico para desarrolladores

**Emprendedores Alumni** es una página web que muestra, como un grafo, unos 600 emprendimientos de graduados de la Universidad de La Sabana. Cada punto es una empresa y cada línea une dos empresas que ofrecen cosas parecidas según lo que escribieron en su descripción. Además incluye filtros, búsqueda, un asistente de IA (Google Gemini) para preguntar en lenguaje natural y un buscador de *matches* (proveedores, clientes y alianzas posibles).

![Vista general de la aplicación: barra superior azul, barra lateral con herramientas, filtros y leyenda de sectores, y el grafo de empresas en gris](images/app-vista-general.jpg)

Esta wiki es **solo para desarrolladores**: explica cómo está construido el proyecto, cómo correrlo, probarlo, desplegarlo y extenderlo. La guía de uso está en la propia página (ventana de instrucciones al iniciar) y, resumida, en el [README del repositorio](https://github.com/AlumniSabana/Relaciones-Emprendimientos/blob/main/README.md).

## Índice

| Página | Para qué sirve |
|---|---|
| [Arquitectura](Dev-Arquitectura) | Componentes, flujo de datos de extremo a extremo y diagramas |
| [Estructura del repositorio](Dev-Estructura-del-repositorio) | Qué vive en cada carpeta y qué no se debe editar a mano |
| [Instalación local](Dev-Instalacion-local) | Requisitos, instalación, cómo correr cada parte y errores típicos |
| [Frontend](Dev-Frontend) | React, componentes, estado, estilos, grafo y llamadas a la API |
| [Backend y API](Dev-Backend-y-API) | La función `/api/chat`, el plugin de desarrollo y el acceso |
| [Modelo de datos](Dev-Modelo-de-datos) | Formato de cada CSV, de `graph.json`, `matches.json` y el catálogo del chat |
| [Datos y procesamiento](Dev-Datos-y-procesamiento) | Origen de los datos, reglas, heurísticas, pipeline con un Excel nuevo y certificación |
| [Variables de entorno](Dev-Variables-de-entorno) | Nombre, propósito y dónde se usa cada variable |
| [Despliegue](Dev-Despliegue) | Vercel, CI y cómo verificar un despliegue |
| [Pruebas automáticas](Dev-Pruebas-automaticas) | Cómo correrlas, qué cubren y qué no, cómo añadir una |
| [Cómo extender](Dev-Como-extender) | Recetas paso a paso para los cambios más comunes |
| [Convenciones](Dev-Convenciones) | Idioma, estilo, comentarios, Spec Kit y flujo de trabajo observado |
| [Problemas conocidos](Dev-Problemas-conocidos) | Lista honesta de fallos, deuda técnica y límites |

## Cómo se verificó este manual

Los comandos de instalación, pruebas, compilación y ejecución de los scripts se corrieron en una **copia limpia del árbol de trabajo** (sin `node_modules` ni archivos ignorados) en Windows 11 con Node 22.20.0, npm 10.9.3, Python 3.13.5 y uv 0.8.14. Resultado: `npm ci`, `npm test` (199 pruebas), `npm run build`, `pytest` (161 pruebas), `tools/certify.py` (15 de 15) y cada script de `tools/` funcionaron. La función `/api/chat` se probó sin llave (responde 503) y con llave (responde 400 a una petición vacía y respuestas reales de Gemini en algunas pruebas).

Quedó **sin verificar** (no hay acceso desde este entorno): la configuración real del proyecto en Vercel, la ejecución del workflow de GitHub Actions, macOS y Linux, y Python 3.11 (el CI configura 3.12; se probó 3.13.5). Cada página marca explícitamente lo no verificado.
