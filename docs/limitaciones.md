# Limitaciones y hoja de ruta

- **No integra el código en un proyecto real**: genera y valida componentes, pero no abre pull requests ni modifica un repositorio.
- **Testing comprueba estructura, no diseño**: no juzga si el resultado es bonito, correcto en contraste de color ni accesible con lector de pantalla; la accesibilidad es estática.
- **El sandbox de Testing es un proceso de Node, no un contenedor ni una microVM.** No tiene secretos ni permisos de disco o procesos, pero el modelo de permisos de Node 22 **no restringe la red**: un código que escapara de `vm` podría abrir conexiones (aunque ya no tendría secretos que enviar). Si la versión de Node no tuviera modelo de permisos, el hijo se ejecuta solo con el entorno vacío y deja un aviso en los registros y en el resultado del check. El de la vista previa sí es una frontera fuerte (iframe aislado del navegador).
- **La vista previa depende de dos CDN** (esm.sh y jsDelivr) para cargar React y Tailwind en el navegador; si no responden, muestra un error legible en lugar de la página.
- **Los criterios del Orquestador solo ven el estado inicial** del componente renderizado (no simulan clics ni envíos) y leen el HTML con expresiones regulares, suficiente para la salida de `renderToStaticMarkup`. Un criterio poco razonable puede hacer que una tarea agote sus 3 intentos.
- **Los límites de uso no son atómicos**: dos peticiones exactamente simultáneas podrían pasar las dos.
- **Dependencia de planes gratuitos**: pueden cambiar sus modelos, devolver 503 o saturarse; ya ocurrió con `gemini-2.5-flash` (retirado) y con `gemini-3.1-flash-lite` (503, hoy fuera de la cadena). El límite de tokens por minuto de Groq es ajustado para varios runs a la vez. Se mitiga con la cadena de respaldo (el primer respaldo está en otro proveedor) y los timeouts.
- **Muestras pequeñas** en el benchmark y en las ejecuciones de ejemplo (una por prueba), con heurísticas y sin revisión humana de la calidad.
- **Límite de intentos del login en memoria**: no se comparte entre instancias serverless.
- **Las pruebas automáticas cubren las piezas puras**, no el motor completo con base de datos: el flujo de extremo a extremo se prueba con un script que llama a los modelos reales, fuera de la integración continua.
- El comportamiento depende de los modelos, que no son deterministas: una misma petición puede tardar distinto o necesitar más intentos.

## Hoja de ruta

- **Evaluación de modelos continua y más rigurosa**: varias muestras por prueba y a distintas horas, revisión humana de la calidad, medición de coste y cuotas, y reevaluar modelos grandes (Kimi, GLM, Mistral) cuando haya menos congestión. Hoy esos modelos no se pudieron medir por timeouts.
- Sandbox de Testing con aislamiento de sistema operativo (contenedor o microVM, sin red), un paso más allá del proceso con permisos actual.
- Tests de comportamiento en Testing: simular el envío del formulario vacío y válido y comprobar los mensajes.
- Streaming en vivo del razonamiento de cada agente.
- Salida hacia un repositorio real (rama y pull request) con integración continua.
- Cola de tareas duradera para trabajos más largos.
