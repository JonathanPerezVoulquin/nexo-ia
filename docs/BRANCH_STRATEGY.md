# Estrategia de ramas y Pull Requests

## Ramas permanentes
- `main`: rama predeterminada; documentación y código integrados y revisados.
- `backend`: integración de trabajo del agente backend.
- `frontend`: integración de trabajo del agente frontend/diseño.

## Ramas temporales
Usar `feature/<area>-<slug>`, `fix/<area>-<slug>`, `docs/<slug>` o `chore/<slug>` desde la rama de equipo correspondiente. Evitar commits directos a `main`.

## Flujo recomendado
1. Actualizar rama de equipo desde `main`.
2. Crear rama temporal para cada cambio de alcance acotado.
3. Commits pequeños y descriptivos.
4. Abrir PR a la rama de equipo para cambios de implementación; cuando el trabajo esté listo, PR de equipo a `main`.
5. Revisar impacto cruzado, CI y criterios de aceptación.
6. Merge con squash/rebase preferentemente; no forzar push.

## Reglas
- `main` es la referencia estable.
- Ninguna rama sustituye a `main` como fuente aprobada.
- No reescribir historia compartida con force push.
- No hacer merge si hay conflictos sin resolver, checks fallidos o revisión pendiente.
- La protección de ramas y CI se habilitarán cuando existan checks configurados y el flujo de colaboradores esté definido; no exigir checks inexistentes que bloqueen el trabajo.
- Los agentes no deben fusionar cambios sensibles o transversales sin aprobación del responsable.