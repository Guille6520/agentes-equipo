# Ejecutar en local y desplegar

## Ejecutar en local

Requisitos: Node 22 (el render de Testing usa su modelo de permisos) y una base de datos Neon gratuita, más claves gratuitas de Groq, NVIDIA y Google (la de Google solo la usa `/evals`; si falta una clave, ese eslabón de la cadena se salta).

```bash
npm install
cp .env.example .env.local      # rellena las variables (ver abajo)
npx drizzle-kit push            # crea las tablas en Neon
npx tsx scripts/seed-demo.ts    # run de ejemplo (opcional)
npx tsx scripts/seed-evals.ts   # resultados del benchmark manual (opcional)
npm run dev
```

| Variable | Para qué |
|---|---|
| `DATABASE_URL` | Cadena de conexión de Neon (con pooling) |
| `GROQ_API_KEY` | API de Groq (principal `openai/gpt-oss-20b` y último respaldo `openai/gpt-oss-120b`) |
| `NVIDIA_API_KEY` | API de NVIDIA (primer respaldo, Laguna) |
| `GOOGLE_GENERATIVE_AI_API_KEY` | API de Gemini (solo `/evals`) |
| `DEMO_USER`, `DEMO_PASSWORD` | Usuario de prueba del login |
| `SESSION_SECRET` | Firma de la cookie de sesión |

**Nunca se suben claves al repositorio:** `.env.local` está ignorado y `.env.example` solo lleva marcadores.

Comprobaciones: `npm run typecheck`, `npm run lint`, `npm test` y `npm run build` (lo mismo que ejecuta la integración continua).

Scripts útiles: `npx tsx scripts/e2e-engine.ts "<petición>"` ejecuta el motor de principio a fin con los modelos reales (añade `--demo-failure` para el modo demo) y `npx tsx src/lib/testing/run-fixtures.ts` prueba los checks.

## Despliegue

Desplegado en **Vercel (plan Hobby)** con las variables de entorno configuradas en el proyecto. Dos detalles que importan:

- **Región `iad1` (Washington D.C.)**, la más cercana a la base de datos de Neon (AWS US East 2, Ohio): el motor hace muchas consultas por paso.
- **`next.config.ts` incluye en el bundle** las definiciones de TypeScript y de React que Testing necesita en tiempo de ejecución para compilar y renderizar, y el script del proceso hijo del render (`src/lib/testing/sandbox/render-child.cjs`). El trazado automático de Next no los detecta y, sin ellos, Testing suspendería todas las tareas en producción.
