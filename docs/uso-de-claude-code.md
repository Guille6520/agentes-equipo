# Cómo usé Claude Code

Programé el proyecto con **Claude Code** (desde su app de escritorio), no como autocompletado sino como compañero de trabajo con un método:

- **Decisiones guiadas.** Antes de cada paso importante, Claude me planteaba opciones con ventajas e inconvenientes y una recomendación ajustada a los requisitos (base de datos, modelos, alcance del trabajo de los agentes, orquestación, interfaz, acceso). Yo decidía. Las decisiones y sus motivos quedaron escritos.
- **Memoria del proyecto.** El archivo [`CLAUDE.md`](../CLAUDE.md) recoge el stack, las convenciones y los comandos, para que cada sesión empiece con el mismo contexto.
- **Configuración reutilizable.** En [`.claude/`](../.claude) están el comando `/verify` (tipos, lint, tests, checks, build, comprobación del bundle de Vercel y búsqueda de secretos) y el subagente `code-reviewer`, que recoge los criterios con los que se revisó cada entrega.
- **Revisión crítica antes de entregar.** Con el proyecto ya funcionando, pedí a Claude Code que lo contrastara con los requisitos y señalara sus puntos débiles. De ahí salieron los criterios de aceptación (el Orquestador no repartía trabajo a Testing), la vista previa (el resultado no se veía como una página), la integración continua y los límites de uso.
- **Subagentes por dificultad.** Repartí el trabajo entre subagentes de Claude Code, con un modelo más potente para lo difícil (el motor de agentes) y modelos más ligeros para lo mecánico (login, pantalla, checks, benchmark). Los lancé **en paralelo sobre archivos distintos** para que no se pisaran.
- **Verificación independiente.** No acepté ninguna entrega sin comprobarla: ejecutaba `tsc`, `lint`, el build, las pruebas de los checks y ejecuciones reales con los modelos, y repasaba el código. Esa revisión encontró problemas reales que los propios subagentes no habían visto:
  - **Un fallo silencioso en Vercel:** sin incluir las librerías de TypeScript y React en el bundle, Testing habría suspendido todas las tareas en producción. El primer arreglo no cubría la ruta de Evals (el patrón con `[id]` no casaba) y lo detecté leyendo el trazado del build.
  - **Una decisión de modelos que no se sostenía:** tras desplegar, Gemini daba 503 repetidos; lo medí, invertí el reparto y documenté el cambio.
  - **Un Orquestador demasiado rígido:** exigía 2 tareas como mínimo y fallaba con peticiones pequeñas, aunque los dos modelos respondían bien con 1.
  - **Un perfil de checks mal aplicado:** un formulario de newsletter se evaluaba como formulario de contacto y obligaba a añadir campos que nadie había pedido. Se separó en un perfil genérico.
  - **Un cortafuegos de alcance demasiado estricto:** la primera versión rechazaba también un logotipo en SVG, que sí es un componente válido. Se ajustó el prompt y se probó con los dos casos.
  - **Un error falso en la vista previa:** las extensiones del navegador (MetaMask) inyectan scripts en el iframe y sus errores aparecían como si el código de los agentes hubiera fallado. El primer arreglo ocultaba también los errores reales; lo detecté probando los dos casos en el navegador antes de subirlo.
  - **La fuga de secretos del sandbox** (ver [Prompt injection](seguridad.md#prompt-injection)), descubierta con una prueba de concepto y cerrada con varias capas.
  - **Fallos que solo aparecían en la integración continua:** los tipos que Next genera en `.next/` no existían en un checkout limpio, y un test de seguridad de Linux partía de una suposición falsa sobre `/proc`. Los dos los detectó la CI antes de que llegaran a la entrega.
- **Seguridad en el proceso.** Las claves nunca pasaron por el chat ni por los commits; las introduje yo en `.env.local` y en Vercel. Cuando una orden tocaba credenciales y el sistema pidió confirmación, se respetó. Los commits incluyen la co-autoría de Claude Code.
- **Transparencia.** Las limitaciones y las mediciones se documentan tal cual, incluidas las que no salieron bien.
