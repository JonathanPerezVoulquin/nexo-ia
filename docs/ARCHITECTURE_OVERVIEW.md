# OficioOS — visión y arquitectura inicial

## Producto
OficioOS es un SaaS de gestión para empresas de servicios a domicilio. Primera empresa piloto: Advance Clean, limpieza de sillones, alfombras, colchones y tapizados. Debe adaptarse a piscinas, jardinería, plomería, electricidad, refrigeración, fumigación, mantenimiento, instalaciones y reparaciones.

## Objetivos
- Núcleo funcional común configurable por rubro y empresa.
- Aislamiento estricto de datos entre tenants.
- Web responsive mobile-first.
- Seguridad, integridad, mantenibilidad y facilidad de operación.
- Preparar evolución gradual sin complejidad prematura.

## Dominios funcionales
1. Finanzas: ingresos, gastos, costos, cobros, deudas, caja y rentabilidad.
2. Clientes: contactos, ubicaciones, historial, notas y saldos.
3. Presupuestos: servicios, precios, reglas, estados, aprobación y seguimiento.
4. Agenda: turnos, trabajos, asignaciones, recurrencias y estados.
5. Trabajos/operaciones, catálogo de servicios, empleados/equipos, reportes, configuración y asistente IA.

Finanzas debe distinguir facturación, cobros reales, importes pendientes, costos, margen y ganancia. No etiquetar una estimación como ganancia neta real sin incluir los conceptos necesarios.

## Arquitectura de referencia
- Preferencia inicial: monolito modular con límites de dominio claros.
- Backend: Python; evaluar FastAPI como primera opción y Django si sus capacidades integradas justifican la elección.
- Validación: Pydantic.
- Persistencia: SQLAlchemy 2 y Alembic si se adopta FastAPI/SQLAlchemy.
- Base relacional: PostgreSQL.
- HTTP externo: HTTPX.
- Frontend: TypeScript, React y Next.js como referencia; CSS/Tailwind según evaluación de accesibilidad y mantenimiento.
- Pruebas: pytest, Vitest/Testing Library y Playwright según capa.
- CI: lint, type checks, pruebas y escaneo de dependencias/secretos.

Estas son preferencias iniciales, no decisiones irreversibles. Registrar en ADR cualquier elección que cambie el stack o el límite de dominios.

## Multi-tenancy
Cada recurso de negocio debe estar asociado inequívocamente a una empresa. El tenant se obtiene del contexto autenticado del servidor, nunca se acepta como autorización desde el cliente. Todas las lecturas, escrituras, relaciones, exports, archivos, tareas y cachés deben aplicar el aislamiento. Evaluar PostgreSQL RLS como defensa adicional y probar intentos de acceso cruzado.

## Seguridad
Adoptar OWASP ASVS, OWASP Top 10 y API Security Top 10 como referencias. Autenticación robusta, autorización server-side, validación en límites, rate limits, CORS restrictivo, protección CSRF/XSS/SQLi/SSRF/IDOR, gestión segura de archivos y secretos fuera del repositorio. Las salidas de IA se consideran no confiables; limitar permisos, consumo y costo por tenant.

## Finanzas y datos
Usar Decimal/Numeric para dinero, moneda explícita y auditoría. Definir políticas de borrado/retención. No eliminar movimientos financieros confirmados sin trazabilidad. Migraciones pequeñas, revisables y con estrategia de recuperación; probar en copias representativas.

## No objetivos iniciales
No introducir microservicios, Kubernetes, colas, múltiples bases de datos, app nativa o infraestructura compleja sin necesidad demostrada. No asumir despliegue productivo ni cumplimiento normativo formal por el mero hecho de seguir estas guías.

## Decisiones pendientes
- Framework backend definitivo (FastAPI vs Django).
- Estrategia de autenticación y proveedor de identidad.
- Estrategia concreta de tenant (shared schema + tenant key/RLS u otra).
- Modelo de roles/permisos.
- Moneda(s), impuestos y jurisdicciones iniciales.
- Proveedor cloud, almacenamiento de archivos, email y observabilidad.
- Límites, proveedor y política de costos de IA.
- Alcance MVP y criterios de salida del piloto.