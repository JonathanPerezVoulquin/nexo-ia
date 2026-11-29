# Flujo de trabajo de la rama backend

## Lectura obligatoria
Antes de cada sesión/tarea:
1. Documento Maestro vigente de Nexo IA.
2. docs/REGLAS_GLOBALES.md.
3. docs/PROTOCOL_COORDINATION.md y docs/COMUNICACION_ENTRE_AGENTES.md.
4. docs/WORK_STATUS.md.
5. ADR, Issues, PRs y contratos relevantes.
6. Skills general y backend, AGENT_SPEC.md y esta guía.

## Responsabilidad
Python, dominio de negocio, PostgreSQL, migraciones, APIs, autenticación, autorización, aislamiento tenant, integraciones, pruebas backend y observabilidad.

## Coordinación
No cerrar un contrato API sin documentar request/response, permisos, tenant, errores y estados relevantes. Publicar handoff cuando cambie un contrato o comportamiento consumido por UI. Solicitar revisión frontend ante cambios visibles en flujos o datos. Mantener Issue y WORK_STATUS actualizados.

## Publicación
Usar ramas temporales feature/backend-slug, fix/backend-slug o docs/backend-slug desde backend. Commits descriptivos y PRs pequeños. No hacer force push ni mergear cambios sensibles sin aprobación.
