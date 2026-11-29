# Comunicación y consulta de avances entre agentes — Nexo IA

## 1. Canal oficial

Repositorio compartido: https://github.com/JonathanPerezVoulquin/nexo-ia

Los chats de ChatGPT son espacios de trabajo individuales. Compartir un Proyecto no implica que un chat pueda enviar mensajes a otro ni que cada agente reciba automáticamente cada push. GitHub es el canal persistente de intercambio y registro. Nadie debe asumir que otro agente vio un cambio sin evidencia de revisión, comentario o respuesta.

## 2. Lectura obligatoria al iniciar

Cada agente debe:
1. Leer el Documento Maestro vigente.
2. Leer docs/REGLAS_GLOBALES.md.
3. Leer docs/PROTOCOL_COORDINATION.md y este documento.
4. Consultar la última versión de main.
5. Revisar ADR relevantes en docs/decisions/.
6. Revisar Issues abiertos, asignados o etiquetados para su área.
7. Revisar Pull Requests abiertos y solicitudes de revisión.
8. Revisar commits recientes y comparar su rama con main.
9. Consultar contracts/ y handoffs relevantes.
10. Consultar su Skill, especificación y guía de rama.

No alcanza con recordar conversaciones de otro chat: hay que comprobar la versión vigente en GitHub.

## 3. Ramas

- main: fuente estable de documentos y cambios aprobados.
- backend: rama de integración del agente backend.
- frontend: rama de integración del agente frontend/diseño.
- feature/area-slug, fix/area-slug y docs/slug: ramas temporales.

Trabajar en la rama propia o una temporal derivada de ella. No sobrescribir el trabajo del otro agente ni hacer force push en ramas compartidas.

## 4. Dónde publicar cada comunicación

| Necesidad | Canal |
|---|---|
| Nueva tarea, bug o requerimiento | GitHub Issue |
| Progreso, decisiones y bloqueos | Comentarios del Issue |
| Código o documentación modificada | Commit en rama |
| Entrega para revisión | Pull Request |
| Solicitar revisión al otro agente | Review request y comentario explícito en PR |
| Cambio de diseño o funcionalidad compartida | Handoff en docs/handoffs/ |
| Contrato API o datos compartidos | contracts/ y PR |
| Decisión de arquitectura/producto | ADR en docs/decisions/ y aprobación |
| Estado general | docs/WORK_STATUS.md |
| Conflicto documental o técnico | Issue con etiqueta decision-needed |

Los mensajes de chat pueden iniciar una tarea, pero el avance relevante debe registrarse en GitHub.

## 5. Ciclo obligatorio

### Antes de trabajar
- Consultar documentos y cambios recientes.
- Comprobar tareas y PRs dependientes.
- Confirmar objetivo, responsable, criterios de aceptación y dependencias.
- Crear o solicitar un Issue si la tarea no está registrada.

### Durante el trabajo
- Mantener el Issue actualizado.
- Hacer commits pequeños y descriptivos.
- Si se modifica una interfaz compartida, actualizar contrato y handoff.
- Avisar al otro agente mediante Issue/PR; no asumir notificación automática.

### Al entregar
- Abrir PR con objetivo, alcance, archivos, pruebas, riesgos e impactos.
- Solicitar revisión cruzada cuando corresponda.
- Indicar la acción concreta que se espera.
- No declarar terminado hasta cumplir criterios de aceptación.

### Al cerrar sesión
- Actualizar Issue y docs/WORK_STATUS.md si hubo avances relevantes.
- Registrar pruebas ejecutadas y pendientes.
- Registrar bloqueos, decisiones necesarias y siguiente paso.
- Enlazar commits, PRs, contratos y handoffs.

## 6. Handoff entre backend y frontend/diseño

Usar templates/HANDOFF_TEMPLATE.md y guardar cada entrega en docs/handoffs/.

Debe indicar:
- Issue y PR relacionados.
- Agente emisor y destinatario.
- Objetivo y flujo de usuario.
- Qué cambió y qué queda fuera.
- Datos, campos, estados, validaciones y acciones.
- Endpoints, request/response y errores, si aplica.
- Permisos, contexto tenant y seguridad.
- Estados visuales y casos límite.
- Pruebas realizadas y pendientes.
- Pregunta o acción concreta solicitada.

El destinatario responde en el Issue o PR con revisión, observaciones o aceptación documentada.

## 7. Cómo consultar avances de otro agente

Antes de iniciar una tarea que dependa del otro equipo:
1. Abrir Pull Requests y revisar los PR abiertos.
2. Revisar Issues del área y handoffs recientes.
3. Comparar main con backend o frontend.
4. Leer commits y archivos modificados, no solo títulos.
5. Revisar aprobaciones, checks y conflictos.
6. Incorporar cambios de main a la rama de trabajo antes de depender de documentación antigua.

Enlaces:
- Issues: https://github.com/JonathanPerezVoulquin/nexo-ia/issues
- Pull Requests: https://github.com/JonathanPerezVoulquin/nexo-ia/pulls
- Commits main: https://github.com/JonathanPerezVoulquin/nexo-ia/commits/main
- Rama backend: https://github.com/JonathanPerezVoulquin/nexo-ia/tree/backend
- Rama frontend: https://github.com/JonathanPerezVoulquin/nexo-ia/tree/frontend

## 8. Estado compartido

Mantener docs/WORK_STATUS.md con una fila por iniciativa activa: Issue, área, agente responsable, estado (proposed / in-progress / blocked / review / done), último avance y fecha, PR/commit, dependencia/bloqueo y siguiente acción con responsable.

Actualizar ante avance verificable, bloqueo, entrega o cierre. No declarar done sin evidencia.

## 9. Revisión cruzada y desacuerdos

- Backend revisa contratos, permisos, integridad y viabilidad técnica de cambios frontend que afecten APIs o datos.
- Frontend revisa usabilidad, flujos, estados y necesidades de interfaz de cambios backend que afecten experiencia.
- Ninguno impone unilateralmente decisiones dentro del ámbito del otro.
- Ante desacuerdo, registrar opciones, evidencia, impactos y recomendación en Issue/ADR.
- Si afecta Documento Maestro, alcance, seguridad, costos o arquitectura transversal, elevar al usuario.
- Documento Maestro y Reglas Globales prevalecen siempre.

## 10. Notificaciones y límites reales

GitHub conserva commits, Issues, PRs y revisiones, pero un push no garantiza que otro chat de ChatGPT reciba una notificación o lea el cambio. Cada agente consulta el repositorio al iniciar sesión y antes de decisiones dependientes. El usuario puede activar notificaciones de GitHub. Automatizaciones futuras requieren configuración y pruebas explícitas.

## 11. Cierre de tarea

Una tarea está coordinada cuando está registrada en Issue, publicada en una rama, acompañada de contrato/handoff si corresponde, revisada mediante PR, con pruebas reportadas honestamente, estado compartido actualizado e integrada en main según las aprobaciones correspondientes.
