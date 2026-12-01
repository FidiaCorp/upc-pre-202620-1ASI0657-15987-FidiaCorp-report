# Contraste de los escenarios de calidad

Corte de verificación del 30/11/2026. Los experimentos corresponden al entorno local de CrediCasa. Las capturas del informe conservan sus fechas originales.

| Escenario | Medida de diseño | Evidencia del cierre | Veredicto |
| --- | --- | --- | --- |
| QA-01 | 20 solicitudes/s durante 15 min. Pricing con 2 vCPU y 4 GiB. HTTP P95 < 400 ms, P99 < 800 ms y error < 0.5 %. | 17998 solicitudes en la fase sostenida, 0 fallos HTTP, 89990/89990 comprobaciones aprobadas y 3 iteraciones descartadas por k6. HTTP por gateway P95 119.31 ms, P99 169.11 ms. Pricing interno P95 108.64 ms, P99 146.04 ms. | Cumplió los umbrales del laboratorio. |
| QA-02 | 600 s de caída. TimeLimiter configurado a 1000 ms, fallback P95 < 100 ms y entrega diferida a MS-5. | 600.014 s de caída, 285 respuestas `FALLBACK_CACHED`, P95 en `OPEN` de 7.1 ms y 19/19 simulaciones HTTP 201 con saldo final `0.00`. El proveedor lento de 3000 ms produjo 2 eventos TimeLimiter y un máximo HTTP de 1074.3 ms. Recuperación `OPEN → HALF_OPEN → CLOSED` y 1 notificación tras reiniciar MS-5. 9/9 controles aprobados. | Degradación y recuperación verificadas. |
| QA-03 | Una respuesta rechazada y un evento de auditoría correlacionado por caso. | 20/20 solicitudes Newman y 21/21 aserciones aprobadas. Los 20 identificadores `X-Correlation-Id` se encontraron en los eventos `SECURITY-AUDIT` del mismo intervalo en Docker local. | Correlación verificada en los 20 casos. |
| QA-04 | Cambio regulatorio representativo aislado en Pricing en hasta dos días hábiles. | Cambio `SBS-2026.1` en 7 min 8 s. Los 13 archivos de [f0b64aa](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend/commit/f0b64aaff0653b008d516b7991e0d4ec9a0fcc20) pertenecen a Pricing. ArchUnit obtuvo 35/35 en línea base y 35/35 tras restaurar. La ejecución de pruebas de arquitectura de Pricing con la mutación quedó bloqueada en 1.931 s. | Aislamiento y plazo acreditados en el cambio ensayado. |

## QA-01 y límites de la medición

La fase sostenida excluye el calentamiento de 15 s. Docker confirmó `NanoCpus=2000000000` y `MemoryBytes=4294967296` para el servicio Pricing. El P95 de HTTP frente al umbral de 350 ms de la presentación también se cumplió. La cabecera `X-Pricing-Processing-Ms` permite medir Pricing por separado de la solicitud al gateway.

[Script](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend/blob/5e5521e17dbd7e88520214e2874f25cfae60c840/experiments/qa01-k6/qa01-simulation-load.js) · [Recursos y tiempos de ejecución](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend/blob/5e5521e17dbd7e88520214e2874f25cfae60c840/experiments/qa01-k6/qa01-run.json) · [Resumen de k6](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend/blob/5e5521e17dbd7e88520214e2874f25cfae60c840/experiments/qa01-k6/qa01-k6-summary.json).

## QA-02 y límites de la recuperación

El reloj de la caída empezó con WireMock detenido. Los eventos de error del circuito confirmaron 2 expiraciones de TimeLimiter con el proveedor retrasado 3000 ms. El circuito registró duraciones internas de 1000 ms a 1000 ms para esos eventos. El máximo HTTP de 1074.3 ms incluye el recorrido por el gateway y la respuesta de respaldo. El P95 de todas las ventanas fue 1006.4 ms, incluyendo las sondas de recuperación del circuito. La verificación posterior del mismo ensayo contrastó la duración del TimeLimiter y las cinco respuestas de respaldo. También recuperó las transiciones que la lectura inicial omitió por el sufijo de zona horaria. La prueba de RabbitMQ verificó una entrega diferida al reiniciar MS-5 en el caso ensayado.

[Resultados](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend/blob/5e5521e17dbd7e88520214e2874f25cfae60c840/experiments/qa02-resilience/qa02-results.json) · [Instrumento y captura de eventos](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend/blob/5e5521e17dbd7e88520214e2874f25cfae60c840/experiments/qa02-resilience/qa02-chaos-experiment.mjs).

## QA-03 y límites de auditoría

Se cotejaron las 20 respuestas del registro Newman con los logs de los contenedores durante el intervalo de esa misma ejecución. Los identificadores de correlación son distintos y cada uno tiene un evento verificable. La evidencia versionada omite credenciales, encabezados de autenticación y cuerpos.

[Resumen Newman](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend/blob/5e5521e17dbd7e88520214e2874f25cfae60c840/experiments/qa03-security/qa03-newman-report.json) · [Correlación 20/20](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend/blob/5e5521e17dbd7e88520214e2874f25cfae60c840/experiments/qa03-security/qa03-audit-correlation-report.json).

## QA-04 y límites de modificabilidad

El cambio `SBS-2026.1` incorporó un RuleSet y la migración Flyway V3 en Pricing. La prueba `RegulatoryRuleSetChangeIT` confirma que se preservan cotizaciones históricas y se aplican los nuevos límites a las simulaciones posteriores. El registro separa el esfuerzo de 7 min 8 s de la fase de mutación de ArchUnit de 1.931 s.

[Cambio regulatorio](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend/commit/f0b64aaff0653b008d516b7991e0d4ec9a0fcc20) · [Prueba de preservación histórica](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend/blob/f0b64aaff0653b008d516b7991e0d4ec9a0fcc20/mortgage-pricing-service/src/test/java/com/fidiacorp/credicasa/pricing/interfaces/rest/RegulatoryRuleSetChangeIT.java) · [Registro de ArchUnit](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend/blob/5e5521e17dbd7e88520214e2874f25cfae60c840/experiments/qa04-archunit/qa04-mutation-results.txt).

## Estado de la evidencia

El [registro de seguimiento](KANBAN.md) refleja el cierre técnico de las cuatro QA. La aceptación del incremento por el equipo se documenta aparte.
