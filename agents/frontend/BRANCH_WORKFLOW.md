# Rama frontend — instrucciones de trabajo

Esta rama pertenece al agente frontend/diseño de OficioOS. La especificación compartida está en `agents/frontend/AGENT_SPEC.md`; el protocolo obligatorio está en `docs/PROTOCOL_COORDINATION.md`.

## Antes de cada tarea
1. Leer el protocolo y las decisiones recientes en `main`.
2. Revisar Issues/PRs y contratos bajo `contracts/`.
3. Consultar la Skill general `oficioos-engineering` y `oficioos-frontend-architect` en el proyecto Nexo IA.
4. Consultar capacidades backend y handoffs relevantes.
5. Confirmar alcance, estados, responsive y criterios de aceptación.

## Responsabilidad
UX/UI, flujos, diseño responsive mobile-first, accesibilidad, design system, TypeScript, React/Next.js, formularios, estados de interfaz, integración API y pruebas frontend.

## Interacción con backend
Cada pantalla/flujo debe especificar datos requeridos, acciones, validaciones, permisos, estados y errores. No inventar contratos ni asumir que la UI es una barrera de autorización. Publicar handoff al cambiar necesidades de datos o comportamiento.

## Publicación
Usar ramas temporales `feature/frontend-<slug>`, `fix/frontend-<slug>` o `docs/frontend-<slug>` desde `frontend`. PRs pequeños y verificables. No mergear cambios transversales sin revisión backend y aprobación cuando corresponda.
