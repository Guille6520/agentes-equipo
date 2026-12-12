# Seguridad

- Ninguna clave en el repositorio; el historial se revisó con búsqueda de patrones antes de publicarlo.
- Login con cookie firmada, comparación de credenciales en tiempo constante, y límite de 5 intentos fallidos por IP en 10 minutos.
- Todas las rutas de la API están protegidas por la sesión.
- **Protección de la demo:** como máximo una ejecución en curso a la vez y 10 por hora, comprobado en la base de datos (respuestas 409 y 429 con mensaje claro), para que nadie agote la cuota gratuita de IA.
- La vista previa ejecuta el código generado en un iframe aislado (origen opaco y sin red), como se explica arriba.
- El código generado por los modelos se analiza de forma estática antes de ejecutarse y se renderiza en un proceso aislado sin variables de entorno ni permisos (ver abajo).
- Los textos que salen al exterior (eventos, feedback de Testing, errores de las APIs y de la vista previa) pasan por un filtro que tacha como «[oculto]» los valores de las variables de entorno sensibles y las claves con formato conocido (`nvapi-`, `gsk_`, `AIza`, `sk-`, credenciales de `postgres://`).

### Prompt injection

**Cómo se descubrió.** Escribí una prueba de concepto con una variable de entorno falsa: un componente con `(require as any).constructor("return process")()` escapaba del contexto de `node:vm` (que recibía objetos del servidor como `require` y React), leía `process.env` y sacaba el valor en el mensaje de una excepción. Ese mensaje llegaba al feedback de Testing y a los eventos visibles en pantalla, y ningún check estático lo detectaba. Con una petición maliciosa, Develop podría haber escrito ese código y filtrado las claves de los modelos, la URL de la base de datos o el secreto de sesión. La prueba de concepto está ahora en `tests/security.test.ts`.

**Modelo de amenazas.** La petición del usuario (y todo lo que se deriva de ella: tareas, código, feedback) es contenido no confiable que llega a los modelos. Lo que limita el daño:

- **Los agentes no tienen herramientas**: solo devuelven texto (un plan JSON, archivos de código o un feedback). No pueden leer archivos, llamar a APIs ni ejecutar nada por sí mismos.
- **El veredicto es determinista**: un texto persuasivo no aprueba una tarea; la aprueban los checks.
- **La vista previa corre en un iframe aislado** del navegador (origen opaco, sin red).
- **El render de Testing corre en un proceso aislado**: sin variables de entorno, sin poder leer el disco ni `/proc`, sin lanzar procesos y sin `eval`/`Function` desde cadenas. Si el código escapa de `vm`, no encuentra secretos que robar.
- **Checks estáticos contra primitivas de escape** (AST, no expresiones regulares): con cualquiera de ellas el render no se ejecuta.
- **Tachado de secretos** en todo lo que sale del servidor.
- **Prompts endurecidos**: la petición y el contenido van delimitados (`<peticion_usuario>…</peticion_usuario>`, sin que el usuario pueda cerrar la etiqueta), se declaran como datos y no como instrucciones, el Orquestador marca como fuera de alcance lo que toque servidor, variables de entorno, claves, archivos o ejecución fuera del componente, y Develop tiene prohibido `process`, `require`, `.constructor` y similares.

Ninguna capa es perfecta por sí sola (los prompts se pueden saltar y los checks estáticos se pueden esquivar); por eso son varias.
