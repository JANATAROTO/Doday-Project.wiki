# Sprint 4 Planning (Sprint final)

**Fechas del sprint:** <!-- completar: inicio – fin -->  
**Entrega final:** <!-- completar -->  
**Tablero:** https://github.com/users/JANATAROTO/projects/2/views/1

## 1. Objetivo del sprint

Cerrar el producto con el flujo de **eventos propuestos por la comunidad**: un gestor cultural envía un evento desde un formulario público y un administrador lo aprueba o lo rechaza antes de que aparezca en el catálogo y en el mapa. En paralelo, dejar lista la documentación y la demostración de la entrega final.

## 2. Estado de partida

Al terminar el Sprint 3, `main` contiene 26 de los 28 requisitos del backlog. Solo quedan sin implementar **REQ-24** y **REQ-25** (prioridad *Could*), y esos son los que toma Samuel Aguilar en este sprint.

## 3. Requisitos de Samuel Aguilar en este sprint

| Req. | Requisito | Prioridad | Tamaño | Issue |
|---|---|---|---|---|
| REQ-24 | **Community Event Submission** — The system COULD provide a public web form allowing local cultural managers to submit event proposals. | Could | M | [#38](https://github.com/JANATAROTO/Doday-Project/issues/38) |
| REQ-25 | **Admin Submission Moderation** — The system COULD provide administrative workflows to approve or reject community-submitted events. | Could | S | [#39](https://github.com/JANATAROTO/Doday-Project/issues/39) |

## 4. Diseño propuesto

- **Componente:** Events (donde ya viven la creación, edición y borrado de eventos, REQ-04/05/06).
- **Modelo de datos:** se agregan a `Event` un campo `status` (`pending`, `approved`, `rejected`; por defecto `approved`, así los eventos existentes y los creados por el administrador siguen visibles) y los datos de contacto de quien propone (`submitter_name`, `submitter_email`). Requiere una migración.
- **REQ-24:** vista y formulario público (`/events/submit/`) que guardan el evento con `status="pending"` y muestran un mensaje de confirmación. Se valida igual que la creación normal (fechas, precio, enlace de boletería).
- **REQ-25:** vista solo para el personal (`/events/moderation/`) con la lista de propuestas pendientes y los botones *Aprobar* y *Rechazar* (solo por POST). Las mismas acciones quedan también en el administrador de Django.
- **Visibilidad:** solo los eventos aprobados aparecen en el catálogo, la búsqueda, el mapa y los favoritos. El filtro se centraliza en un único punto para que ninguna pantalla lo olvide.
- **Pruebas:** la propuesta queda pendiente y oculta, aprobar la publica, rechazar la mantiene oculta, y solo el personal puede moderar.

## 5. Tareas

| # | Tarea | Req. | Estimado |
|---|---|---|---|
| 1 | Agregar `status` y datos del proponente a `Event` + migración | REQ-24 | 2 h |
| 2 | Filtro único de eventos aprobados en catálogo, búsqueda, mapa y favoritos | REQ-24 | 2 h |
| 3 | Formulario público de propuesta y confirmación (`/events/submit/`) | REQ-24 | 3 h |
| 4 | Pantalla de moderación para el personal (aprobar y rechazar) | REQ-25 | 3 h |
| 5 | Acciones de aprobar y rechazar en el administrador de Django | REQ-25 | 1 h |
| 6 | Pruebas automáticas de ambos requisitos | REQ-24, 25 | 3 h |
| 7 | Actualizar README, modelo de datos y diagrama de componentes | Todos | 2 h |
| 8 | Preparar la demostración y la documentación de la entrega final | Todos | 3 h |

## 6. Definición de terminado

- El código está integrado en `main` mediante Pull Request.
- Las pruebas automáticas pasan.
- Los requisitos se demuestran funcionando en la aplicación local.
- Las tarjetas del tablero pasan a *Done*.
- El README y los diagramas reflejan el estado final.

## 7. Riesgos

| Riesgo | Mitigación |
|---|---|
| Un formulario público puede recibir mensajes basura | Todo evento propuesto queda pendiente y oculto hasta que el personal lo apruebe. |
| La nueva columna rompe eventos existentes | Valor por defecto `approved` y una migración revisada antes de integrar. |
| Poco tiempo antes de la entrega final | Primero REQ-24 (el flujo mínimo), luego REQ-25. Las tareas 7 y 8 se hacen en paralelo con el equipo. |
