# Cómo funciona por dentro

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

### Estado en base de datos, no en memoria

Vercel ejecuta funciones efímeras, así que **todo el estado vive en Postgres** y cada paso es idempotente:

- `runs`: la petición y su estado (`running`, `passed`, `failed`).
- `tasks`: estado (`pending`, `running`, `failed`, `passed`), intentos, fase (`develop`/`testing`), perfil de checks, criterios de aceptación del Orquestador (con el resultado de la última revisión) y último feedback.
- `files`: archivos generados, con versión igual al número de intento.
- `events`: el registro que muestra la pantalla.

### Una unidad de trabajo por llamada

`advanceRun(runId)` hace **una sola cosa** y devuelve si queda trabajo: planificar, generar o corregir una tarea, revisarla, o cerrar el run. Las escrituras de cada paso son atómicas (`db.batch`), así que un paso que muere a medias se repite sin duplicar nada.

### Bloqueo (lease) para que no corran dos avances a la vez

Antes de avanzar, el motor toma un _lease_ en la base de datos con un `UPDATE` atómico sobre `locked_until` y `lock_token`. Dura 60 s y se renueva cada 20 s mientras el paso trabaja; si la función muere, caduca y otro avance retoma el run. Se comprueba justo antes de cada escritura, aunque no es una exclusión perfecta: queda una ventana de carrera mínima.

### Dos disparadores, un mismo motor

1. Al crear el run, `POST /api/runs` lanza un bucle con `after()` (hasta 300 s; solo empieza pasos nuevos durante los primeros 200 s).
2. Si la pantalla ve un run en curso que lleva 20 s sin eventos, llama a `POST /api/runs/[id]/advance`. Sirve para recuperar un bucle cortado o un run abierto tras recargar.

Ambos pasan por la misma función y el mismo lease.

### Fallos de modelo

Cada llamada tiene timeout (30 s Orquestador y Testing, 45 s Develop), un reintento con espera y, si sigue fallando, una **cadena de respaldos**: Laguna (NVIDIA, otro proveedor) y después `gpt-oss-120b` (Groq), con un intento cada uno. Cada salto queda registrado como evento visible («X falla; uso Y como respaldo»), y un proveedor sin clave configurada se salta sin parar la cadena. Si fallan todos los modelos 3 pasos seguidos, el run se detiene.

## El agente Testing

**El veredicto lo dan comprobaciones deterministas, no un LLM.** El modelo solo redacta el mensaje de corrección a partir de los fallos. Así el mismo código da siempre el mismo resultado, y un modelo no puede aprobar por error código defectuoso.

| Check | Qué comprueba |
|---|---|
| Sintaxis y tipos | Compila en memoria con la API de `typescript` (`strict`, `jsx: react-jsx`); informa de archivo y línea |
| Accesibilidad | Recorre el AST: label asociado a cada campo, botones con texto, `alt` en imágenes, `aria-*` válidos, sin `tabIndex` positivo |
| Formulario | `onSubmit`, validación de cada campo, `type="email"` en emails y región `role="alert"`/`status` |
| Seguridad | Sin `dangerouslySetInnerHTML`, `eval`, `new Function`, claves con patrón conocido ni `fetch` a dominios externos. Recorre el AST y bloquea las primitivas para escapar del sandbox: `.constructor`, `__proto__`, `process`, `globalThis`, `Function`, `Reflect`, `require`, `import()` dinámico, `with`… |
| Render aislado | Renderiza el componente con `react-dom/server` en un **proceso hijo sin variables de entorno y con el modelo de permisos de Node** (timeout 2 s) y comprueba que no lanza y produce HTML |
| Criterios del Orquestador | Verifica sobre ese HTML los criterios de la tarea: texto visible, elementos (con mínimo), campos (y si son obligatorios), encabezados y enlaces |

Los criterios usan un **vocabulario cerrado** (`text`, `element`, `field`, `heading`, `link`) validado con zod: el Orquestador no puede pedir algo que Testing no sepa comprobar, y los criterios inválidos se descartan sin tumbar el plan. Si el render no se ejecuta (por un error de sintaxis o de seguridad), los criterios quedan **omitidos**, nunca aprobados.

Hay tres perfiles según la tarea: **contact-form** (exige nombre, email y mensaje, solo para formularios de contacto), **form** (cualquier otro formulario: newsletter, registro, login…) y **basic** (sin formulario). Los checks estáticos de seguridad y sintaxis se ejecutan **antes**, y el render, que es el único paso que ejecuta código, solo corre si esos dos están limpios.

> **Sandbox del render.** El código se transpila en el servidor y se ejecuta en un proceso de Node aparte: `env: {}` (no hereda ninguna clave), modelo de permisos (solo puede leer React; no puede leer el resto del disco ni `/proc`, ni lanzar procesos o workers), sin `eval`/`Function` desde cadenas, con límite de memoria y con el proceso matado si no responde. Dentro, `node:vm` sigue cargando los módulos, pero ya no es la frontera: lo es el proceso. No es un contenedor ni una microVM (ver [Limitaciones](limitaciones.md)). Detalles en [`src/lib/testing/README.md`](../src/lib/testing/README.md).

### Pruebas automáticas

- **19 casos de los checks de Testing** (componentes correctos y con un fallo plantado, incluidos un bucle infinito y criterios incumplidos): `npx tsx src/lib/testing/run-fixtures.ts`.
- **79 tests** con el runner nativo de Node para las piezas puras del motor: interpretación de las respuestas de los modelos, clasificación de errores, orden y saltos de la cadena de respaldo (con un modelo simulado), perfiles de checks, inyección del defecto del modo demo, límites de uso y la **regresión de seguridad del render** (la prueba de concepto de fuga de secretos, el aislamiento del proceso, los checks contra primitivas de escape y el tachado de secretos; el test de `/proc` solo se ejecuta en Linux): `npm test`.
- **Integración continua** en GitHub Actions en cada push y pull request a `main`: tipos, lint, tests y build en Linux, sin secretos ni llamadas a modelos.

## Funciones extra: vista previa, modo demo y evaluación de modelos

**Vista previa en vivo.** El panel de archivos tiene dos pestañas, _Vista previa_ y _Código_. La vista previa transpila en el servidor la última versión de los archivos de la tarea (por defecto, la última aprobada; si se muestra una que Testing aún no ha aprobado, lo indica), resuelve los imports entre ellos y monta el componente dentro de una web de ejemplo, con React cargado desde un CDN y Tailwind. Va en un `<iframe sandbox>` **sin** `allow-same-origin`, con una Content-Security-Policy que prohíbe cualquier conexión de red (`connect-src 'none'`). Así el código generado corre con un origen opaco: no puede leer las cookies de la app, ni su almacenamiento, ni llamar a ningún servidor. A diferencia de `node:vm`, esto sí es una frontera de seguridad real del navegador.

**Demo con fallo inicial.** Con buenos modelos casi todo pasa a la primera, así que el bucle de corrección apenas se ve. Una casilla junto a «Nueva petición» hace que Develop entregue, a propósito, una primera versión con un defecto real (un campo sin etiqueta). Testing lo detecta, devuelve el feedback y Develop lo corrige en el segundo intento. El defecto lo inserta el código de forma determinista, se registra como _«Modo demo… No es un error del modelo»_ y el run lleva una etiqueta «Demo».

**Evaluación de modelos (`/evals`).** Una página con la tabla del benchmark y un botón para **relanzar la evaluación de los tres finalistas** (Laguna, Gemini y `gpt-oss-20b`; Gemini hoy está fuera de la cadena) desde la app: 9 pasos (3 pruebas por modelo), uno por llamada para caber en los límites serverless, sin respaldo entre proveedores para medir cada modelo por separado. Hay un límite de una evaluación cada 10 minutos, comprobado en la base de datos, para proteger la cuota gratuita.
