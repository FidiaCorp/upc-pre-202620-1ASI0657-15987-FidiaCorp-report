# Contraste de los escenarios de calidad

La revisión del 29 de noviembre de 2026 contrasta los criterios de diseño con los registros existentes del backend `706fbff`. No constituye una nueva ejecución de k6, Newman, Docker ni Maven. El éxito de un experimento acotado no demuestra todas las condiciones del escenario arquitectónico.

| Escenario | Medida de diseño | Registro comprobado | Veredicto documental | Condición aún sin evidencia |
| --- | --- | --- | --- | --- |
| QA-01 | p95 < 400 ms, p99 < 800 ms, error < 0.5 %, 20 solicitudes/s durante 15 min; referencia 2 vCPU/4 GiB | 60 s de carga sostenida tras 15 s de calentamiento; p95 155.88 ms, mediana 114.27 ms, máximo 491.71 ms; 1201 solicitudes sostenidas y 0 % de error. Total de ambas fases: 1277 iteraciones y 5108 comprobaciones. | Umbrales satisfechos en la corrida local de 60 s; escenario completo no acreditado. | Duración de 15 min, recursos de referencia y medición interna de Pricing. |
| QA-02 | Timeout ≤ 1 s; fallback en OPEN p95 < 100 ms; procedencia visible; caída ≥ 10 min | 8/8 comprobaciones; circuito CLOSED → OPEN → HALF_OPEN → CLOSED, fallback p95 5.3 ms, cálculo 201 durante caída y una notificación tras reinicio. | Degradación y recuperación comprobadas en el experimento; duración completa no acreditada. | Caída sostenida de 10 min y medición del timeout máximo bajo carga. |
| QA-03 | Rechazo de todos los casos negativos, sin acceso indebido; evento de auditoría correlacionado por rechazo | 20 solicitudes y 21 aserciones, sin fallos; comprobaciones de BOLA, BFLA, JWT, rutas internas y traversal. | Casos adversariales aprobados en el registro; auditoría completa no acreditada. | Evento de auditoría propio y correlacionado para cada rechazo, además de la respuesta HTTP. |
| QA-04 | Cambio regulatorio compatible en ≤ 2 días hábiles; cambios limitados a Pricing; conservación histórica | 35 reglas en línea base; mutación bloqueada por 2 reglas en 2.341 s; build fallido en 11.45 s; restauración con 7 reglas de Pricing aprobadas. | Restricción estructural comprobada; plazo de cambio regulatorio no medido. | Caso de cambio aprobado, esfuerzo real, RuleSets y preservación de versiones en ese cambio. |

## QA-01 y límites de la medición

El script aplica un umbral experimental p95 < 350 ms, más estricto que los 400 ms del diseño. Los 155.88 ms corresponden exclusivamente a la fase sostenida; el p95 global de ambas fases es 155.11 ms. No deben mezclarse las muestras.

El resumen exportado no presenta un valor numérico independiente de p99. El máximo de 491.71 ms acota todos los percentiles de esa muestra por debajo de 800 ms; no se presenta ese máximo como si fuera el p99 medido. El script conserva la condición p99 < 800 ms.

La solicitud se envía a través del gateway e incluye el recorrido HTTP del cálculo y su persistencia. El diseño define además una latencia interna de Pricing: no se obtuvo una medición separada que permita equiparar ambas. El equipo local descrito en el informe no acredita un límite de 2 vCPU/4 GiB.

Fuentes: [script y umbrales](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend/blob/706fbffcd78e7db5d5e6ea0a7114bb0707223ac9/experiments/qa01-k6/qa01-simulation-load.js), [resumen JSON](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend/blob/706fbffcd78e7db5d5e6ea0a7114bb0707223ac9/experiments/qa01-k6/qa01-k6-summary.json), [salida de k6](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend/blob/706fbffcd78e7db5d5e6ea0a7114bb0707223ac9/experiments/qa01-k6/qa01-k6-output.txt).

## QA-02 y límites de la recuperación

El registro distingue caída del proveedor de tasas y caída del consumidor de notificaciones. La entrega de una notificación tras reinicio respalda el caso de outbox/inbox probado; no demuestra disponibilidad universal ni ausencia de pérdida bajo cualquier secuencia de fallos. La configuración de un TimeLimiter de un segundo es una decisión de implementación y no una medición exhaustiva del máximo observado.

Fuentes: [instrumento de caos](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend/blob/706fbffcd78e7db5d5e6ea0a7114bb0707223ac9/experiments/qa02-resilience/qa02-chaos-experiment.mjs), [resultados estructurados](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend/blob/706fbffcd78e7db5d5e6ea0a7114bb0707223ac9/experiments/qa02-resilience/qa02-results.json).

## QA-03 y límites de auditoría

Los registros SECURITY-AUDIT aparecen en suscripciones, verificación registral y control de conversaciones. El gestor general de errores retorna ProblemDetail para otros rechazos sin emitir por sí mismo un evento de auditoría específico para cada uno. Un correlationId en la respuesta no sustituye la persistencia o emisión comprobable de ese evento.

Fuentes: [reporte Newman](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend/blob/706fbffcd78e7db5d5e6ea0a7114bb0707223ac9/experiments/qa03-security/qa03-newman-report.json), [gestor de errores](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend/blob/706fbffcd78e7db5d5e6ea0a7114bb0707223ac9/credicasa-shared-kernel/src/main/java/com/fidiacorp/credicasa/shared/web/ProblemDetailExceptionHandler.java), [auditoría de conversaciones](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend/blob/706fbffcd78e7db5d5e6ea0a7114bb0707223ac9/communication-notification-service/src/main/java/com/fidiacorp/credicasa/communication/application/usecase/MessagingControlService.java).

## QA-04 y límites de modificabilidad

La mutación prueba que las reglas rechazan una dependencia concreta del dominio hacia aplicación. No simula una modificación normativa ni mide dos días hábiles de trabajo. La restauración registrada corresponde a las siete reglas de Pricing; no se convierte ese dato en una segunda ejecución completa de las 35 reglas.

Fuentes: [instrumento de mutación](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend/blob/706fbffcd78e7db5d5e6ea0a7114bb0707223ac9/experiments/qa04-archunit/qa04-mutation-experiment.ps1), [registro de la mutación](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend/blob/706fbffcd78e7db5d5e6ea0a7114bb0707223ac9/experiments/qa04-archunit/qa04-mutation-results.txt).

## Estado de la evidencia

Las capturas de [5.3.4.4](../../README.md#5344-execution-evidence-for-sprint-review) ilustran estos registros. Su fecha de ejecución se distingue de las fechas posteriores de commits y de esta revisión documental. Las cuatro brechas se controlan en el [registro de seguimiento](KANBAN.md); no se cierran mediante cambios de redacción.
