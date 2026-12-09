# Arquitectura y compatibilidad

Stack, frameworks, hosting e integraciones: sin definir. No se instalaron herramientas ni dependencias.

## Lectura de instrucciones
- Codex: AGENTS.md como punto de entrada; esta entrega se preparó con acceso local al repositorio.
- Gemini CLI: GEMINI.md importa AGENTS.md mediante `@./AGENTS.md`, sintaxis respaldada por la [documentación oficial](https://geminicli.com/docs/reference/memport/). No configurar simultáneamente ambos como archivos de contexto; revisar `/memory show` en el equipo de destino para comprobar una sola carga. No se ejecutó Gemini CLI aquí.
- Antigravity: contenido Markdown utilizable mediante lectura explícita de AGENTS.md. No se ha comprobado su descubrimiento automático ni importación; no se añadieron configuraciones específicas.
- Clientes web: entregar únicamente los documentos necesarios si no tienen acceso al repositorio. No presumir ejecución local.

Compatibilidad documental preparada; la ejecución y carga automática en cada instalación requieren comprobación allí. Las skills propuestas no se han implementado ni validado.

## Validación obligatoria antes de incorporar esta entrega
Comprobar los diez documentos, referencias locales, ausencia de duplicaciones importantes, instrucciones sin dependencia fundamental de proveedor y estado/diff de Git. No instalar herramientas. Para futuras tareas de código, definir aquí las comprobaciones pertinentes antes de su integración.
