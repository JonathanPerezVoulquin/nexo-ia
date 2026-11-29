# Nexo IA — OficioOS

Repositorio central de documentación, coordinación y desarrollo de OficioOS.

## Autoridad documental
El **Documento Maestro vigente de Nexo IA** es la máxima autoridad estratégica y funcional y coordina todo el proyecto. Ninguna Skill, regla operativa, rama o decisión individual puede contradecirlo.

Lectura obligatoria:
1. Documento Maestro vigente.
2. docs/REGLAS_GLOBALES.md.
3. docs/PROTOCOL_COORDINATION.md.
4. docs/COMUNICACION_ENTRE_AGENTES.md.
5. Skill y especificación del rol correspondiente.

## Objetivo
Construir una plataforma SaaS multiempresa para pequeñas y medianas empresas de servicios a domicilio. Primera implementación piloto: Advance Clean, con un núcleo configurable para otros rubros.

## Estructura
- docs/: visión, reglas, comunicación, decisiones y estado.
- agents/backend/: alcance y reglas del agente backend.
- agents/frontend/: alcance y reglas del agente frontend/diseño.
- contracts/: contratos API compartidos.
- templates/: plantillas para tareas, decisiones y handoffs.

## Ramas
- main: documentación común aprobada y referencia estable.
- backend: trabajo del agente backend; se integra mediante Pull Request.
- frontend: trabajo del agente frontend/diseño; se integra mediante Pull Request.

## Coordinación
Los chats no se envían mensajes automáticamente. Los agentes publican y consultan avances mediante GitHub Issues, commits, Pull Requests, handoffs, ADR y docs/WORK_STATUS.md. Cada agente consulta el repositorio al iniciar sesión y antes de cambios dependientes.

## Seguridad
No subir secretos, credenciales, datos reales de clientes ni archivos .env. No desplegar ni ejecutar cambios productivos sensibles sin autorización explícita.

Documentación operativa en español.
