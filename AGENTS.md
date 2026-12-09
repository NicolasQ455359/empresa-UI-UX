# Instrucciones compartidas

## Inicio y autoridad
- GitHub y los Markdown versionados son la fuente compartida de verdad; el historial privado de chats no sustituye decisiones.
- Antes de actuar, identificar acceso real, herramientas y permisos. No asumir que ChatGPT web o Gemini web ejecutan comandos locales. Sin acceso al repositorio, solicitar solo los archivos necesarios.
- Leer `docs/STATUS.md` y `docs/TASKS.md` al comenzar; `docs/HANDOFF.md` al retomar trabajo. Cargar el resto únicamente según la tarea y el índice del README.
- Aplicar estas instrucciones una sola vez aunque varios adaptadores las carguen. No importar automáticamente todos los documentos.

## Alcance y eficiencia
- No avanzar de fase sin autorización. El alcance vigente está en STATUS.
- Leer archivos necesarios con búsquedas dirigidas y lecturas parciales; evitar recorridos completos, planes redundantes y auditorías ya realizadas.
- Reutilizar componentes, decisiones y soluciones existentes. Hacer llamadas MCP solo si aportan evidencia necesaria; en Figma consultar la sección afectada y evitar capturas repetidas.
- No instalar dependencias anticipadamente. Ejecutar pruebas proporcionales y las validaciones obligatorias de integración definidas en ARCHITECTURE antes de incorporar cambios.
- Tras tres intentos razonados fallidos sobre un mismo problema, documentar evidencia y solicitar orientación. Evitar ciclos ilimitados.
- Mantener documentación y respuestas finales breves. Cada dato tiene un documento propietario; enlazarlo en vez de copiarlo.

## Colaboración y Git
- Verificar directorio, estado, rama y remoto antes de editar. Ante cambios ajenos sin guardar, detenerse e informar.
- Nunca desarrollar en main. Una rama por tarea; no sobrescribir ramas existentes. Registrar responsable humano, alcance y archivos en TASKS antes de editar.
- Respetar asignaciones; no editar simultáneamente los mismos archivos ni revertir cambios ajenos. Informar conflictos de integración.
- No usar force push ni comandos destructivos. No almacenar secretos ni compartir credenciales.
- No hacer commit, push o merge sin autorización expresa. Integrar mediante Pull Request; nunca hacer merge automáticamente.
- Delegar solo si se solicita y si existen subtareas independientes con archivos y responsables claros; no duplicar trabajo.

## Continuidad
- Actualizar STATUS y TASKS al cambiar el estado; registrar decisiones en DECISIONS distinguiendo aprobadas, propuestas y pendientes.
- En una transferencia real, actualizar HANDOFF: objetivo, responsable, rama y commit base, estado, archivos, validaciones, problemas y siguiente acción.
- Los archivos de proveedor son adaptadores mínimos. No crear configuraciones o skills específicas sin comprobar compatibilidad. Las skills futuras usan Agent Skills (`SKILL.md`), referencias específicas y carga bajo demanda.
