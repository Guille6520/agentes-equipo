# Equipo de agentes de IA: Orquestador, Develop y Testing

[![CI](https://github.com/Guille6520/agentes-equipo/actions/workflows/ci.yml/badge.svg)](https://github.com/Guille6520/agentes-equipo/actions/workflows/ci.yml) [![Licencia MIT](https://img.shields.io/badge/licencia-MIT-green)](LICENSE)

Tres agentes de IA que colaboran sobre una petición escrita en lenguaje natural. El **Orquestador** la divide en tareas, **Develop** escribe el código de cada tarea y **Testing** lo comprueba de forma automática y devuelve lo que falla, hasta que todo pasa. En pantalla se ve en directo qué hace cada agente y en qué estado está cada tarea.

- **App desplegada:** https://agentes-equipo.vercel.app. Tiene login para proteger la cuota gratuita de IA; si quieres probarla, pídeme acceso por [LinkedIn](https://www.linkedin.com/in/guillermo-blas-aizpuru-ab5460426/) y te paso un usuario de prueba. Mientras tanto, el vídeo de abajo enseña una ejecución completa.
- **Repositorio:** https://github.com/Guille6520/agentes-equipo
- **Vídeo de demostración (75 s):** pulsa la imagen para verlo.

[![Vídeo de 75 segundos: una petición, el Orquestador reparte el trabajo con criterios, Testing detecta un fallo, Develop lo corrige y la página aparece en la vista previa](docs/video/portada.png)](https://agentes-equipo.vercel.app/demo.webm)

_Grabación automática de la app con rótulos (sin voz): login, petición con modo demo, bucle de corrección Testing → Develop con los criterios del Orquestador, vista previa interactiva, código generado y evaluación de modelos._

Hecho con Next.js, Neon (Postgres), Vercel AI SDK y modelos gratuitos. Programado con Claude Code ([cómo lo usé](docs/uso-de-claude-code.md)).

## Qué hace exactamente

Escribes una petición como _«Añade una página de contacto a esta web»_ y ocurre esto:

1. **Orquestador** la divide en 1-4 tareas ordenadas por dependencia (por ejemplo: _formulario de contacto_ y _página que lo integra_) y **reparte el trabajo a los otros dos**: a Develop le asigna cada tarea y a Testing le define, por tarea, de 1 a 5 **criterios de aceptación verificables** (por ejemplo: encabezado «Contacto», campo email obligatorio, texto «Enviar»).
2. **Develop** toma cada tarea, con sus criterios, y genera archivos React/TypeScript (`components/ContactForm.tsx`, …), que guarda versionados.
3. **Testing** ejecuta comprobaciones automáticas sobre esos archivos y verifica los criterios del Orquestador. Si algo falla, redacta un feedback con el fallo, el archivo y la línea, y devuelve la tarea a Develop. Si todo pasa, la tarea queda aprobada.
4. El ciclo Develop ↔ Testing se repite hasta **3 intentos por tarea**. El run termina `passed` si todas las tareas pasan, o `failed` si alguna agota los intentos.

**Qué es y qué no es.** El resultado son **componentes React generados, verificados y visibles en funcionamiento dentro de una web de ejemplo**. No modifica un repositorio ni una web real: no hay integración con Git ni despliegue automático de lo que genera. Es una demostración del patrón multiagente (reparto de trabajo, verificación y bucle de corrección), no un sustituto de un asistente de código sobre un proyecto existente.

## Cómo funciona

```mermaid
flowchart LR
  U[Usuario] -->|petición| API["POST /api/runs"]
  API --> DB[("Neon Postgres")]
  API -->|after| L["Bucle de avance"]
  UI["Pantalla (polling 1,5 s)"] -->|lee| DB
  UI -.->|"sin eventos 20 s"| ADV["POST /api/runs/id/advance"]
  L --> S["advanceRun: una unidad de trabajo"]
  ADV --> S
  S --> O["Orquestador"]
  S --> D["Develop"]
  S --> T["Testing"]
  O & D & T --> DB
  O & D & T --> M["gpt-oss-20b (principal) → Laguna → gpt-oss-120b (respaldos)"]
```

El veredicto de Testing lo dan comprobaciones deterministas, no un LLM, y el código generado se ejecuta aislado.

- [Arquitectura, checks y vista previa](docs/como-funciona.md)
- [Elección de modelos](docs/modelos.md)
- [Seguridad y prompt injection](docs/seguridad.md)
- [Ejecutar en local y desplegar](docs/local-y-despliegue.md)

## Limitaciones principales

- No integra el código en un repositorio real: genera y valida componentes.
- Testing comprueba estructura, no diseño.
- El sandbox es un proceso de Node, no un contenedor.

La lista completa: [docs/limitaciones.md](docs/limitaciones.md).

## Licencia

MIT, ver [LICENSE](LICENSE).
