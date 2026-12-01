# Registro de seguimiento documental de CrediCasa

Corte de revisión: 30/11/2026. Este archivo registra el estado comprobable del producto y de la entrega. Las referencias de cierre técnico corresponden a backend y frontend `v2.0.0`. Las capturas conservan su corte histórico. Los estados describen esta revisión; no reconstruyen movimientos ni reuniones anteriores.

El tablero de trabajo de los sprints corresponde a Trello. El repositorio conserva este registro como anexo documental de la revisión del TF1.

## Estados y criterio de cierre

- **To-do:** actividad sin resultado acreditado en las fuentes de la entrega.
- **In-Process:** actividad con ejecución en curso registrada. No se asigna este estado a tareas solo propuestas.
- **To-Review:** capacidad con código o evidencia técnica que requiere completar criterios o registrar aceptación.
- **Done:** entregable documental incorporado y comprobado, o actividad con criterio de cierre y aceptación acreditados.

Una captura histórica con tarjetas en Done no prueba la aceptación de la historia completa. La atribución personal requiere un registro independiente del autor del commit.

## Estado de la entrega

| ID | Trabajo | Estado | Dependencia | Evidencia y condición de cierre |
| --- | --- | --- | --- | --- |
| DOC-BASE | Sincronización del Word a Markdown | Done | Ninguna | [Integración bacd2b8](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-report/commit/bacd2b8). |
| DOC-01 | Registro de seguimiento versionado | Done | DOC-BASE | Este archivo y enlaces desde los cuatro sprints. |
| PROD-S2 | US01–US04, US07–US08, US10–US11, US13–US14 | To-Review | Registro de aceptación | [Sprint 2](../../README.md#532-sprint-2), código y escenarios de los microservicios. |
| PROD-S3 | US05–US06, US09, US12, US15–US18 | To-Review | Registro de aceptación | [Sprint 3](../../README.md#533-sprint-3), pruebas Gherkin y recorridos web. |
| PROD-S4 | US19, US21 y US22 | To-Review | Registro de aceptación por criterio | [Sprint 4](../../README.md#534-sprint-4). |
| GAP-US20 | Escenario de indicador no calculable | Done | Evidencia técnica | [CA-US20-2](TRAZABILIDAD.md) y [escenario @US20](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend/blob/823ef5ff9606bad57190c5b07638a5b932115d5b/mortgage-pricing-service/src/test/resources/features/mortgage-pricing.feature). |
| GAP-QA01 | Carga sostenida de 15 minutos en entorno de referencia | Done | Evidencia técnica | [Resumen de k6](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend/blob/5e5521e17dbd7e88520214e2874f25cfae60c840/experiments/qa01-k6/qa01-k6-summary.json) y [medición de recursos](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend/blob/5e5521e17dbd7e88520214e2874f25cfae60c840/experiments/qa01-k6/qa01-run.json). |
| GAP-QA02 | Indisponibilidad sostenida de 10 minutos | Done | Evidencia técnica | [Resultados de resiliencia](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend/blob/5e5521e17dbd7e88520214e2874f25cfae60c840/experiments/qa02-resilience/qa02-results.json). |
| GAP-QA03 | Auditoría comprobable por rechazo | Done | Evidencia técnica | [20/20 correlaciones](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend/blob/5e5521e17dbd7e88520214e2874f25cfae60c840/experiments/qa03-security/qa03-audit-correlation-report.json). |
| GAP-QA04 | Medición del cambio regulatorio | Done | Evidencia técnica | [Registro de modificabilidad](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend/blob/5e5521e17dbd7e88520214e2874f25cfae60c840/experiments/qa04-archunit/qa04-mutation-results.txt). |
| EXT-CLOUD | Operación pública en Azure | Done | Recursos, credenciales y despliegue | Despliegue ejecutado el 30/11/2026 en `rg-credicasa-prod` (`chilecentral`, backend `76652d5`): 7 Container Apps `Running`, PostgreSQL 16 con 5 BDs y SPA pública en [Frontend Azure](https://credicasaweb7j6h75.z47.web.core.windows.net), [API Gateway Health](https://api-gateway.nicebeach-6a8bfdb6.chilecentral.azurecontainerapps.io/actuator/health) y [Swagger UI](https://api-gateway.nicebeach-6a8bfdb6.chilecentral.azurecontainerapps.io/swagger-ui.html). Ver [5.4.2](../../README.md#542-cloud-architecture-deployment). |
| EXT-INT | COM-02, COM-03, INM-02 e INM-03 | To-do | Participantes y grabaciones reales | [Registro de entrevistas](../../README.md#222-registro-de-entrevistas). |
| EXT-UX | Artefactos y enlaces de herramientas de investigación | To-do | Acceso a UXPressia y herramientas utilizadas | Se conservan mapas locales; se requiere evidencia de la herramienta exigida. |
| EXT-VIDEO | Sprint Reviews y About-the-Team | To-do | Grabación y publicación | No hay enlaces de video acreditados para esas revisiones. |
| EXT-PERF | Performance Reports TB4 y TF1 | To-do | Evaluación y aprobación del equipo | [Anexo C](../../README.md#anexo-c--individual-member-performance-report). |
| EXT-ACCEPT | Aceptación del incremento por el equipo | To-do | Revisión por criterio | Código y pruebas no sustituyen una decisión de aceptación registrada. |
| EXT-BOARD | Tablero de CrediCasa en Trello | Done documental | Enlace directo en Trello | 18 tarjetas del Sprint 4 verificadas el 29/11/2026. Se incorporaron dos capturas del estado al 30/11/2026. La captura del cierre original sigue sin verificarse. [Tablero de Trello](https://trello.com/b/fG7FzBvK/kanban-fidiacorp) · [Evidencias del Sprint 4](../../README.md#5348-kanban-board) |

No hay ejecución en curso acreditada para las actividades To-do de este corte.

## Sprint 1

Alcance original: US01, US05, US07, US13 y US16. El corte TP1 mostró componentes técnicos, sin aceptación completa registrada. US01, US07 y US13 tienen evidencia posterior en Sprint 2; US05 y US16, en Sprint 3. La captura histórica se conserva en [5.3.1.8](../../README.md#5318-kanban-board).

## Sprint 2

El incremento reúne las siete historias planificadas y las dependencias recuperadas del Sprint 1. Las evidencias técnicas se conservan en [5.3.2](../../README.md#532-sprint-2). La aceptación y el despliegue público se controlan como actividades independientes.

## Sprint 3

La evidencia cubre pagos sandbox, consulta registral simulada, exportación XLSX, asistencia determinista y mensajería. El Quality Gate 1 documentado no equivale a aceptación organizativa ni a publicación remota.

## Sprint 4

La implementación incorpora cinco microservicios, gateway, outbox/inbox y las capacidades financieras ampliadas. El cierre técnico se evalúa por criterio. CA-US20-2 y los cuatro experimentos de calidad cuentan con resultados registrados. Los experimentos de calidad y la operación cloud mantienen estados propios.

## Fuentes

- [Estructura Maven del backend](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend/blob/706fbffcd78e7db5d5e6ea0a7114bb0707223ac9/pom.xml).
- [Recorridos del Sprint 4](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-FrontEnd/blob/e8fbd7566711090ff63168c521125ed6baec68bf/tests/e2e/sprint4-acceptance.spec.js).
- [Instrumentos y registros de calidad](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend/blob/706fbffcd78e7db5d5e6ea0a7114bb0707223ac9/experiments/README.md).

## Revisión documental del 29 de noviembre

Las doce tareas solicitadas se completan como cambios del repositorio. Done documental no significa que se hayan ejecutado los despliegues, las entrevistas o las pruebas técnicas abiertas del tablero.

| ID | Tarea | Estado | Rama de trabajo | Evidencia |
| --- | --- | --- | --- | --- |
| DOC-01 | Completar el Kanban en Markdown | Done documental | feature/report-kanban | [Resultado](KANBAN.md); [Integración 5603561](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-report/commit/5603561). |
| DOC-02 | Consolidar la trazabilidad del backlog | Done documental | feature/report-traceability | [Resultado](TRAZABILIDAD.md); [Integración 8386e11](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-report/commit/8386e11). |
| DOC-03 | Corregir las afirmaciones de cierre | Done documental | feature/report-acceptance-review | [Resultado](../../README.md#34-product-backlog); [Integración a0d66b2](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-report/commit/a0d66b2). |
| DOC-04 | Precisar los resultados de calidad | Done documental | feature/report-quality-evidence | [Resultado](CALIDAD.md); [Integración 7739157](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-report/commit/7739157). |
| DOC-05 | Actualizar la documentación de GitFlow | Done documental | feature/report-scm-update | [Resultado](SCM.md); [Integración 0cf8138](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-report/commit/0cf8138). |
| DOC-06 | Consolidar las evidencias de colaboración | Done documental | feature/report-collaboration | [Resultado](COLABORACION.md); [Integración c9b3e33](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-report/commit/c9b3e33). |
| DOC-07 | Depurar los apartados históricos | Done documental | feature/report-sprint-history | [Resultado](../../README.md#53-microservices-implementation); [Integración f7ac9b1](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-report/commit/f7ac9b1). |
| DOC-08 | Revisar arquitectura frente a implementación | Done documental | feature/report-architecture-review | [Resultado](ARQUITECTURA.md); [Integración 47e2d70](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-report/commit/47e2d70). |
| DOC-09 | Ordenar la evidencia de investigación | Done documental | feature/report-research-review | [Resultado](INVESTIGACION.md); [Integración fa7b610](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-report/commit/fa7b610). |
| DOC-10 | Revisar enlaces y referencias | Done documental | feature/report-links-review | [Resultado](ENLACES.md); [Integración dcb434c](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-report/commit/dcb434c). |
| DOC-11 | Revisar conclusiones y roadmap | Done documental | feature/report-conclusions | [Resultado](../../README.md#conclusiones); [Integración 29d4edd](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-report/commit/29d4edd). |
| DOC-12 | Realizar la revisión editorial final | Done documental | feature/report-editorial-review | [Resultado](../../README.md#registro-de-versiones-del-informe); [Historial de integración](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-report/commits/develop/). |
