# Nexo IA — OficioOS

Repositorio central de documentación, coordinación y desarrollo de OficioOS.

## Objetivo
Construir una plataforma SaaS multiempresa para pequeñas y medianas empresas de servicios a domicilio. La primera implementación piloto será Advance Clean (limpieza de sillones, alfombras, colchones y tapizados), con un núcleo configurable para otros rubros.

## Estado del repositorio
Este repositorio contiene la base documental y el protocolo de trabajo. No representa todavía una aplicación desplegable ni certifica que exista infraestructura productiva.

## Estructura
- `docs/`: visión, arquitectura, decisiones y coordinación.
- `agents/backend/`: alcance y reglas del agente backend.
- `agents/frontend/`: alcance y reglas del agente frontend/diseño.
- `contracts/`: contratos API compartidos.
- `templates/`: plantillas para tareas, decisiones y handoffs.

## Ramas
- `main`: documentación común aprobada y referencia estable.
- `backend`: trabajo del agente backend; se integra a `main` mediante Pull Request.
- `frontend`: trabajo del agente frontend/diseño; se integra a `main` mediante Pull Request.

## Reglas esenciales
1. Seguridad, privacidad e integridad de datos primero.
2. Aislamiento multi-tenant obligatorio y probado en servidor.
3. Backend en Python; TypeScript/React/Next.js como preferencia frontend; PostgreSQL como base relacional preferida.
4. Monolito modular antes que microservicios prematuros.
5. Ningún agente presume conocer cambios no documentados.
6. `main` es la fuente de verdad aprobada. Las ramas de trabajo no se consideran integradas hasta mergear su PR.
7. Nunca subir secretos, credenciales, datos reales de clientes ni archivos `.env`.

## Cómo empezar
Leer `docs/PROTOCOL_COORDINATION.md`, `docs/ARCHITECTURE_OVERVIEW.md` y el documento del rol correspondiente antes de modificar código o contratos.

## Idioma
Documentación operativa en español. Identificadores técnicos y nombres de archivos en inglés cuando resulte conveniente.