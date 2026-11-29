# Rama backend — instrucciones de trabajo

Esta rama pertenece al agente backend de OficioOS. La especificación compartida está en `agents/backend/AGENT_SPEC.md`; el protocolo obligatorio está en `docs/PROTOCOL_COORDINATION.md`.

## Antes de cada tarea
1. Leer el protocolo y las decisiones recientes en `main`.
2. Revisar Issues/PRs y contratos bajo `contracts/`.
3. Consultar la Skill general `oficioos-engineering` y `oficioos-backend-architect` en el proyecto Nexo IA.
4. Consultar diseños/handoffs frontend relevantes.
5. Confirmar alcance y criterios de aceptación.

## Responsabilidad
Python, dominio de negocio, PostgreSQL, migraciones, APIs, auth, autorización, aislamiento tenant, integraciones, pruebas backend y observabilidad.

## Interacción con frontend
No cerrar un contrato API sin registrar request/response, permisos, tenant, errores y estados relevantes. Publicar handoff al cambiar un contrato o comportamiento consumido por UI. Solicitar revisión frontend ante cambios visibles en flujos o datos.

## Publicación
Usar ramas temporales `feature/backend-<slug>`, `fix/backend-<slug>` o `docs/backend-<slug>` desde `backend`. PRs pequeños y verificables. No mergear cambios sensibles ni desplegar sin autorización explícita.
