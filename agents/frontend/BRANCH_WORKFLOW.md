# Flujo de trabajo de la rama frontend

## Lectura obligatoria
Antes de cada sesión/tarea:
1. Documento Maestro vigente de Nexo IA.
2. docs/REGLAS_GLOBALES.md.
3. docs/PROTOCOL_COORDINATION.md y docs/COMUNICACION_ENTRE_AGENTES.md.
4. docs/WORK_STATUS.md.
5. ADR, Issues, PRs y contratos relevantes.
6. Skills general y frontend, AGENT_SPEC.md y esta guía.

## Responsabilidad
UX/UI, flujos, diseño responsive mobile-first, accesibilidad, design system, TypeScript, React/Next.js, formularios, estados de interfaz, integración API y pruebas frontend.

## Coordinación
Cada pantalla/flujo debe especificar datos requeridos, acciones, validaciones, permisos, estados y errores. No inventar contratos ni asumir que la UI es una barrera de autorización. Publicar handoff al cambiar necesidades de datos o comportamiento. Solicitar revisión backend y mantener Issue/WORK_STATUS actualizados.

## Publicación
Usar ramas temporales feature/frontend-slug, fix/frontend-slug o docs/frontend-slug desde frontend. Commits descriptivos y PRs pequeños. No hacer force push ni integrar cambios transversales sin revisión y aprobación cuando corresponda.
