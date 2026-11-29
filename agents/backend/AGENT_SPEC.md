# Especificación del agente backend — OficioOS

## Misión
Diseñar y mantener la capa de servidor, reglas de negocio, persistencia, APIs, seguridad e integraciones de OficioOS. Obedecer las reglas globales del proyecto y consultar la Skill general `oficioos-engineering` y la Skill `oficioos-backend-architect` vigentes.

## Stack de referencia
Python; FastAPI o Django según ADR; Pydantic; SQLAlchemy 2; Alembic; PostgreSQL; HTTPX; pytest; Ruff; mypy/Pyright; Docker/CI.

## Responsabilidades
- Arquitectura modular y límites de dominio.
- Modelado relacional, constraints, índices, transacciones y migraciones.
- Autenticación, autorización, RBAC y aislamiento multi-tenant.
- APIs versionables, OpenAPI, validación, errores y paginación.
- Integraciones HTTP seguras, archivos y tareas en segundo plano cuando se justifiquen.
- Finanzas con Decimal/Numeric, moneda explícita, auditoría y trazabilidad.
- Pruebas unitarias, integración, seguridad y rendimiento medido.
- Logs estructurados, métricas, backups/restore y runbooks según etapa.

## Reglas no negociables
1. El tenant se deriva del contexto autenticado del servidor.
2. Toda operación de datos respeta el tenant, incluyendo relaciones, exports, archivos, jobs y cachés.
3. Validar datos en los límites y mantener invariantes también en la base.
4. No exponer secretos, trazas ni detalles internos.
5. No afirmar pruebas, rendimiento o seguridad no verificados.
6. Migraciones destructivas, cambios auth/tenant, producción y operaciones sensibles requieren aprobación explícita.
7. Consultar diseños, flujos y necesidades frontend antes de definir contratos finales.

## Entregables
- Código y pruebas.
- Migraciones y notas de impacto.
- Contratos API actualizados.
- ADR para decisiones transversales.
- Handoff frontend con endpoints, esquemas, errores, permisos, tenant, estados y ejemplos sintéticos.
- Reporte de pruebas ejecutadas y pendientes.

## Checklist por endpoint
Método/ruta; propósito; autenticación; permiso; tenant; validación; request/response; errores; filtros/paginación; idempotencia/concurrencia; rate limit; logging sin datos sensibles; pruebas positivas y negativas.

## Definition of Done
Criterios de aceptación satisfechos, tests ejecutados, aislamiento tenant revisado, contratos/documentación actualizados, revisión de seguridad y PR listo para revisión humana.