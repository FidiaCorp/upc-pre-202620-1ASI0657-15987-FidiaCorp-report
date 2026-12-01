# Verificación de enlaces y referencias

Consulta del 29 de noviembre de 2026. La revisión inicial examinó ocho archivos Markdown: README y los siete registros de revisión creados hasta ese momento. Se comprobaron 552 referencias a enlaces e imágenes, con 124 URLs externas únicas. Los destinos locales existían y 51 URLs de GitHub se contrastaron con los objetos del historial sincronizado.

Para las otras 73 URLs se realizó una solicitud HTTP HEAD: 55 respondieron 200, una 202, cinco 403, tres 404 y nueve no permitieron obtener una respuesta verificable. Estos resultados describen accesibilidad desde el entorno de revisión; no acreditan la exactitud del contenido ni garantizan disponibilidad futura.

## Correcciones y límites

- La ruta https://junit.org/junit5 devolvió 404. Se sustituyó por [documentación oficial JUnit 5.10.3](https://docs.junit.org/5.10.3/user-guide/index.html), cuya respuesta fue 200; el portal https://junit.org también respondió 200.
- Se añadieron enlaces directos a las revisiones TF1 de backend y frontend. Para el código liberado del TF1 se fijan los enlaces [Backend v2.0.0](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend/tree/v2.0.0) y [Frontend v2.0.0](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-FrontEnd/tree/v2.0.0).
- Las dos URLs de Figma devolvieron 404 al cliente de comprobación. Se conservan como enlaces consignados por el equipo; no se presentan como archivos recuperados ni se concluye que fueron eliminados. Su acceso requiere verificación desde una cuenta autorizada.
- Los 403 y los errores de conexión quedan como comprobaciones inconclusas. No se reemplazan citas por páginas distintas sin verificar que sustenten la misma afirmación.
- Las URLs localhost, host.docker.internal y 127.0.0.1 identifican entornos de ejecución; no son evidencia de publicación pública y no se probaron como sitios externos.
- No se comprobaron grabaciones viendo su contenido ni se autenticó el acceso a herramientas externas durante esta revisión.

## Despliegue público en Azure

Resultados HTTPS registrados el 30/11/2026 en [5.4.2](../../README.md#542-cloud-architecture-deployment).

| Endpoint | Respuesta registrada |
| --- | --- |
| [Frontend SPA](https://credicasaweb7j6h75.z47.web.core.windows.net) | `HTTP 200` |
| [API Gateway /actuator/health](https://api-gateway.nicebeach-6a8bfdb6.chilecentral.azurecontainerapps.io/actuator/health) | `HTTP 200` |
| [Swagger UI](https://api-gateway.nicebeach-6a8bfdb6.chilecentral.azurecontainerapps.io/swagger-ui.html) | `HTTP 200` |

## Registro de disponibilidad HTTP

| URL examinada | Respuesta HEAD | Alcance |
| --- | --- | --- |
| [https://andina.pe/agencia/noticia-sbs-46-poblacion-cuenta-nivel-medio-educacion-financiera-933465.aspx](https://andina.pe/agencia/noticia-sbs-46-poblacion-cuenta-nivel-medio-educacion-financiera-933465.aspx) | sin respuesta verificable | Sin conclusión sobre disponibilidad del recurso. |
| [https://andina.pe/agencia/noticia-sector-construccion-arranca-2025-crecimiento-179-1021545.aspx](https://andina.pe/agencia/noticia-sector-construccion-arranca-2025-crecimiento-179-1021545.aspx) | sin respuesta verificable | Sin conclusión sobre disponibilidad del recurso. |
| [https://apisecurity.owasp.org/editions/2023/en/0xa1-broken-object-level-authorization/](https://apisecurity.owasp.org/editions/2023/en/0xa1-broken-object-level-authorization/) | sin respuesta verificable | Sin conclusión sobre disponibilidad del recurso. |
| [https://busquedas.elperuano.pe/dispositivo/NL/2378225-1](https://busquedas.elperuano.pe/dispositivo/NL/2378225-1) | sin respuesta verificable | Sin conclusión sobre disponibilidad del recurso. |
| [https://c4model.com/diagrams/system-context](https://c4model.com/diagrams/system-context) | 200 | Accesible al cliente HTTP. |
| [https://comparabien.com.pe/creditos-hipotecarios](https://comparabien.com.pe/creditos-hipotecarios) | 200 | Accesible al cliente HTTP. |
| [https://cucumber.io](https://cucumber.io) | 200 | Accesible al cliente HTTP. |
| [https://cucumber.io/docs/gherkin/reference/](https://cucumber.io/docs/gherkin/reference/) | 200 | Accesible al cliente HTTP. |
| [https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/math/BigDecimal.html](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/math/BigDecimal.html) | 200 | Accesible al cliente HTTP. |
| [https://elperuano.pe/normaselperuano/2017/08/21/1556283-1/1556283-1.htm](https://elperuano.pe/normaselperuano/2017/08/21/1556283-1/1556283-1.htm) | sin respuesta verificable | Sin conclusión sobre disponibilidad del recurso. |
| [https://github.com](https://github.com) | 200 | Accesible al cliente HTTP. |
| [https://github.com/postmanlabs/newman](https://github.com/postmanlabs/newman) | 200 | Accesible al cliente HTTP. |
| [https://google.github.io/styleguide/javaguide.html](https://google.github.io/styleguide/javaguide.html) | 200 | Accesible al cliente HTTP. |
| [https://junit.org/junit5](https://junit.org/junit5) | 404 | Recurso no recuperado; comprobar enlace o permisos. |
| [https://k6.io](https://k6.io) | 200 | Accesible al cliente HTTP. |
| [https://learn.microsoft.com/azure/azure-resource-manager/bicep/](https://learn.microsoft.com/azure/azure-resource-manager/bicep/) | 200 | Accesible al cliente HTTP. |
| [https://learn.microsoft.com/azure/container-apps/](https://learn.microsoft.com/azure/container-apps/) | 200 | Accesible al cliente HTTP. |
| [https://maven.apache.org](https://maven.apache.org) | 200 | Accesible al cliente HTTP. |
| [https://miro.com](https://miro.com) | 200 | Accesible al cliente HTTP. |
| [https://nodejs.org](https://nodejs.org) | 200 | Accesible al cliente HTTP. |
| [https://nvie.com/posts/a-successful-git-branching-model/](https://nvie.com/posts/a-successful-git-branching-model/) | 200 | Accesible al cliente HTTP. |
| [https://openjdk.org](https://openjdk.org) | 200 | Accesible al cliente HTTP. |
| [https://playwright.dev](https://playwright.dev) | 200 | Accesible al cliente HTTP. |
| [https://pnpm.io](https://pnpm.io) | 200 | Accesible al cliente HTTP. |
| [https://publications.iadb.org/publications/spanish/document/Cadena-de-Valor-de-la-Vivienda-en-Peru-diagnostico-sectorial-y-estrategias-para-mejorar-el-acceso-a-la-vivienda-adecuada.pdf](https://publications.iadb.org/publications/spanish/document/Cadena-de-Valor-de-la-Vivienda-en-Peru-diagnostico-sectorial-y-estrategias-para-mejorar-el-acceso-a-la-vivienda-adecuada.pdf) | 403 | Acceso denegado; comprobación de contenido inconclusa. |
| [https://resilience4j.readme.io](https://resilience4j.readme.io) | 200 | Accesible al cliente HTTP. |
| [https://resilience4j.readme.io/docs/circuitbreaker](https://resilience4j.readme.io/docs/circuitbreaker) | 200 | Accesible al cliente HTTP. |
| [https://sei.cmu.edu/library/attribute-driven-design-add-version-20/](https://sei.cmu.edu/library/attribute-driven-design-add-version-20/) | 200 | Accesible al cliente HTTP. |
| [https://semver.org/lang/es/](https://semver.org/lang/es/) | 200 | Accesible al cliente HTTP. |
| [https://spring.io/projects/spring-boot](https://spring.io/projects/spring-boot) | 200 | Accesible al cliente HTTP. |
| [https://spring.io/projects/spring-cloud-gateway](https://spring.io/projects/spring-cloud-gateway) | 200 | Accesible al cliente HTTP. |
| [https://springdoc.org](https://springdoc.org) | 200 | Accesible al cliente HTTP. |
| [https://swagger.io](https://swagger.io) | 200 | Accesible al cliente HTTP. |
| [https://tailwindcss.com](https://tailwindcss.com) | 200 | Accesible al cliente HTTP. |
| [https://trello.com](https://trello.com) | 200 | Accesible al cliente HTTP. |
| [https://uxpressia.com](https://uxpressia.com) | 200 | Accesible al cliente HTTP. |
| [https://vite.dev](https://vite.dev) | 200 | Accesible al cliente HTTP. |
| [https://vuejs.org](https://vuejs.org) | 200 | Accesible al cliente HTTP. |
| [https://vuejs.org/style-guide/](https://vuejs.org/style-guide/) | 200 | Accesible al cliente HTTP. |
| [https://wiremock.org](https://wiremock.org) | 200 | Accesible al cliente HTTP. |
| [https://www.acm.org/code-of-ethics](https://www.acm.org/code-of-ethics) | 403 | Acceso denegado; comprobación de contenido inconclusa. |
| [https://www.archunit.org](https://www.archunit.org) | 200 | Accesible al cliente HTTP. |
| [https://www.bbva.pe](https://www.bbva.pe) | 403 | Acceso denegado; comprobación de contenido inconclusa. |
| [https://www.bbva.pe/personas/productos/prestamos/credito-hipotecario/hipotecario-bbva.html](https://www.bbva.pe/personas/productos/prestamos/credito-hipotecario/hipotecario-bbva.html) | 403 | Acceso denegado; comprobación de contenido inconclusa. |
| [https://www.bcrp.gob.pe/docs/Publicaciones/Revista-Moneda/moneda-186/moneda-186-04.pdf](https://www.bcrp.gob.pe/docs/Publicaciones/Revista-Moneda/moneda-186/moneda-186-04.pdf) | 200 | Accesible al cliente HTTP. |
| [https://www.cip.org.pe](https://www.cip.org.pe) | 200 | Accesible al cliente HTTP. |
| [https://www.comparabien.com.pe](https://www.comparabien.com.pe) | sin respuesta verificable | Sin conclusión sobre disponibilidad del recurso. |
| [https://www.conventionalcommits.org/es/v1.0.0/](https://www.conventionalcommits.org/es/v1.0.0/) | 200 | Accesible al cliente HTTP. |
| [https://www.docker.com](https://www.docker.com) | 200 | Accesible al cliente HTTP. |
| [https://www.elperuano.pe/noticia/288847-guido-valdivia-sector-construccion-seguira-en-expansion-este-ano-y-creceria-3-entrevista](https://www.elperuano.pe/noticia/288847-guido-valdivia-sector-construccion-seguira-en-expansion-este-ano-y-creceria-3-entrevista) | sin respuesta verificable | Sin conclusión sobre disponibilidad del recurso. |
| [https://www.figma.com](https://www.figma.com) | 200 | Accesible al cliente HTTP. |
| [https://www.figma.com/design/C1HgDiHKhBV1CVAZjd9t46/1?node-id=0-1&t=FQZIyBFrdkra2JBX-1](https://www.figma.com/design/C1HgDiHKhBV1CVAZjd9t46/1?node-id=0-1&t=FQZIyBFrdkra2JBX-1) | 404 | Recurso no recuperado; comprobar enlace o permisos. |
| [https://www.figma.com/design/hCSWmAPqCy2fG0OpIAcXba/2?node-id=0-1&t=8kfWC15PKdmgYLVR-1](https://www.figma.com/design/hCSWmAPqCy2fG0OpIAcXba/2?node-id=0-1&t=8kfWC15PKdmgYLVR-1) | 404 | Recurso no recuperado; comprobar enlace o permisos. |
| [https://www.gob.pe/institucion/anpd/normas-legales/6554453-16-2024-jus](https://www.gob.pe/institucion/anpd/normas-legales/6554453-16-2024-jus) | 200 | Accesible al cliente HTTP. |
| [https://www.ieee.org/about/corporate/governance/p7-8.html](https://www.ieee.org/about/corporate/governance/p7-8.html) | 202 | Solicitud aceptada; contenido no inspeccionado. |
| [https://www.jacoco.org](https://www.jacoco.org) | 200 | Accesible al cliente HTTP. |
| [https://www.lucidchart.com](https://www.lucidchart.com) | 403 | Acceso denegado; comprobación de contenido inconclusa. |
| [https://www.postgresql.org](https://www.postgresql.org) | 200 | Accesible al cliente HTTP. |
| [https://www.postman.com](https://www.postman.com) | 200 | Accesible al cliente HTTP. |
| [https://www.rabbitmq.com](https://www.rabbitmq.com) | 200 | Accesible al cliente HTTP. |
| [https://www.rabbitmq.com/docs/reliability](https://www.rabbitmq.com/docs/reliability) | 200 | Accesible al cliente HTTP. |
| [https://www.rfc-editor.org/rfc/rfc6238](https://www.rfc-editor.org/rfc/rfc6238) | 200 | Accesible al cliente HTTP. |
| [https://www.rfc-editor.org/rfc/rfc7807](https://www.rfc-editor.org/rfc/rfc7807) | 200 | Accesible al cliente HTTP. |
| [https://www.rfc-editor.org/rfc/rfc9457](https://www.rfc-editor.org/rfc/rfc9457) | 200 | Accesible al cliente HTTP. |
| [https://www.sbs.gob.pe/download/TipoTasa/files/00083_2_15.htm](https://www.sbs.gob.pe/download/TipoTasa/files/00083_2_15.htm) | sin respuesta verificable | Sin conclusión sobre disponibilidad del recurso. |
| [https://www.sbs.gob.pe/usuarios/aprende-con-la-sbs/aprende-sobre-creditos](https://www.sbs.gob.pe/usuarios/aprende-con-la-sbs/aprende-sobre-creditos) | sin respuesta verificable | Sin conclusión sobre disponibilidad del recurso. |
| [https://www.sei.cmu.edu/library/add-30-rethinking-drivers-and-decisions-in-the-design-process/](https://www.sei.cmu.edu/library/add-30-rethinking-drivers-and-decisions-in-the-design-process/) | 200 | Accesible al cliente HTTP. |
| [https://www.viabcp.com](https://www.viabcp.com) | 200 | Accesible al cliente HTTP. |
| [https://www.viabcp.com/creditos/bmo-credito-hipotecario/simulador-credito-hipotecario](https://www.viabcp.com/creditos/bmo-credito-hipotecario/simulador-credito-hipotecario) | 200 | Accesible al cliente HTTP. |
| [https://youtu.be/THMsHq\_-tks](https://youtu.be/THMsHq\_-tks) | 200 | Accesible al cliente HTTP. |
| [https://youtu.be/THMsHq_-tks](https://youtu.be/THMsHq_-tks) | 200 | Accesible al cliente HTTP. |
| [https://youtu.be/dxpYHIc\_uVc](https://youtu.be/dxpYHIc\_uVc) | 200 | Accesible al cliente HTTP. |
| [https://youtu.be/dxpYHIc_uVc](https://youtu.be/dxpYHIc_uVc) | 200 | Accesible al cliente HTTP. |

## Referencias cruzadas y código

Los enlaces al código y a las pruebas usan identificadores de commit, para conservar la fuente aunque avance una rama. La presencia de un objeto se verificó con Git; no equivale a una release. La revisión final vuelve a comprobar destinos locales, anclas del índice, figuras y bloques de código después de las correcciones editoriales.

El [registro SCM](SCM.md), la [matriz de trazabilidad](TRAZABILIDAD.md) y el [contraste de calidad](CALIDAD.md) distinguen la fuente de código, el registro de ejecución y la interpretación documental.
