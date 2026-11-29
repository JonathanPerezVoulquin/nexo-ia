# Protocolo oficial de coordinación — Nexo IA / OficioOS

**Autoridad rectora:** Documento Maestro vigente de Nexo IA. **Responsable final:** usuario.

## 1. Jerarquía documental
1. Documento Maestro: máxima autoridad estratégica y funcional; coordina todo el proyecto.
2. docs/REGLAS_GLOBALES.md: reglas comunes de comportamiento, subordinadas al Documento Maestro.
3. Skills generales y especializadas: ejecución por rol, subordinadas a los dos niveles anteriores.
4. Protocolo y documentos operativos: coordinación y trazabilidad.
5. Especificaciones de agentes, contratos, ADR, Issues, PRs y ramas: ejecución concreta.
6. Mensajes informales y supuestos: contexto auxiliar.

Ante contradicción, detener la parte afectada, documentar referencias y elevarla al usuario. Nadie puede reescribir unilateralmente el Documento Maestro ni reconstruirlo desde recuerdos o fragmentos.

## 2. Responsabilidades
- Usuario: director y autoridad final; define prioridades, alcance y aprobaciones.
- Backend: Python, dominio, datos, PostgreSQL, migraciones, APIs, autenticación/autorización, aislamiento tenant, integraciones y pruebas backend.
- Frontend/diseño: UX/UI, flujos, diseño responsive, accesibilidad, componentes, TypeScript/React/Next.js, estados e integración API.
- Futuros agentes: declaran alcance, entregables, dependencias y responsable; no redefinen reglas comunes.

Backend y frontend son equipos coordinados, no autoridades jerárquicas entre sí. Cada uno respeta el ámbito del otro y revisa impactos cruzados.

## 3. Canal oficial
Repositorio: https://github.com/JonathanPerezVoulquin/nexo-ia

Los chats no se comunican automáticamente por compartir un Proyecto. GitHub es el medio común para publicar y consultar avances. Nadie presume que otro vio un push sin evidencia.

## 4. Flujo de trabajo
1. Leer Documento Maestro, Reglas Globales, protocolo, Skill propia, especificación, ADR, Issues, PRs y contratos relevantes.
2. Consultar main y comparar la rama propia con la última versión.
3. Registrar la tarea en Issue con objetivo, alcance, aceptación, dependencias y riesgos.
4. Trabajar en rama temporal derivada de backend o frontend.
5. Actualizar contratos y handoffs si se afecta al otro agente.
6. Publicar commits descriptivos y abrir PR.
7. Solicitar revisión cruzada cuando corresponda.
8. Integrar a main según revisiones y aprobación requeridas.
9. Actualizar docs/WORK_STATUS.md y cerrar el Issue con evidencia.

## 5. Canales de comunicación
- Tareas/bugs: GitHub Issues.
- Avances y bloqueos: comentarios del Issue y docs/WORK_STATUS.md.
- Cambios: commits y Pull Requests.
- Revisión: comentarios y review requests en PR.
- Diseño/funcionalidad compartida: docs/handoffs/.
- Contratos: contracts/.
- Decisiones: docs/decisions/.
- Estado global: docs/WORK_STATUS.md.

El detalle está en docs/COMUNICACION_ENTRE_AGENTES.md.

## 6. Seguridad y control humano
No publicar secretos, credenciales, datos personales ni información real de clientes. No confiar en tenant enviado por el cliente como autorización. Producción, migraciones productivas, cambios sensibles de auth/tenant, borrados masivos, costos, cobros y comunicaciones reales requieren aprobación explícita.

## 7. Criterios de aceptación
Requisitos documentados; contratos actualizados; validaciones y errores explícitos; pruebas ejecutadas y reportadas; seguridad y aislamiento tenant revisados; accesibilidad/responsive cuando aplique; documentación actualizada; PR revisado y aprobación obtenida cuando corresponda.

## 8. Limitación operativa
GitHub comparte documentos y trazabilidad, pero no garantiza notificaciones automáticas a cada chat. Cada agente consulta el repositorio al iniciar y antes de decisiones dependientes. Automatizaciones futuras requieren configuración y pruebas explícitas.
