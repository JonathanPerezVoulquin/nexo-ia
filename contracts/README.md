# Contratos compartidos

Los contratos entre frontend y backend viven aquí. Preferir OpenAPI para HTTP APIs y esquemas versionados para eventos o integraciones.

Cada operación debe documentar: método y ruta, propósito, autenticación, permisos, contexto tenant, request, response, errores, filtros/paginación, idempotencia, límites, ejemplos sintéticos y versión.

No publicar contratos asumidos como implementados. Marcar cada uno como `proposed`, `approved`, `implemented` o `deprecated`. Los cambios incompatibles requieren plan de transición y aprobación.