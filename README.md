<div align="center">

  <img src="Resources/UPC_logo.png" alt="Logo-UPC" width="150">

**Universidad Peruana de Ciencias Aplicadas**

**Ingeniería de Software**

**1ASI0657 | Fundamentos de Arquitectura de Software**<br>
**202620**

**NRC: 15987**


**Profesor: Wilder Aurelio Vega Calero**

## Trabajo Final

**Nombre del producto: CrediCasa**

**Integrantes:**

| Código | Apellidos y nombres |
|---|---|
| u202312912 | Jonseck Choque, Oliver |
| u20251c350 | Godoy Santillan, Jesus Andres |
| u202219266 | Pumahualcca Garcia, Diego Rodrigo |
| u202224130 | Ramos Hinostroza, Diego Antonio |
| u202310349 | Rubio Ortiz, Luis Sebastián |

<div align="justify">


<div style="page-break-after: always;"></div>

# Registro de Versiones del Informe

| Versión | Fecha | Autor(es) | Descripción de modificación |
|---|---|---|---|
| 1.0 | 03/09/2026 | Diego Antonio Ramos Hinostroza | Creación del documento y estructura base |
| 1.0.0.1 | 03/09/2026 | Luis Sebastián Rubio Ortiz | Modificación de nombre y agregado de código de estudiante |
| 1.0.0.2 | 06/09/2026 | Diego Antonio Ramos Hinostroza | Se añadió todo el contenido del Capitulo I |
| 1.0.0.3 | 17/09/2026 | Grupo FidiaCorp | Se completó las últimas mejoras con formato y capítulos pendientes AV1 |
| 1.0.0.4 | 22/09/2026 | Grupo FidiaCorp | Se completo las ultimas mejoras con formato e capitulos pendientes AV2. |
| 1.0.0.5 | 08/10/2026 | Grupo FidiaCorp | Se completo las ultimas mejoras con formato e capitulos pendientes TP1. |
| 1.0.0.6 | 25/10/2026 | Grupo FidiaCorp | Incorporación de la planificación del Sprint 2: objetivo, alcance, dependencias, criterios de aceptación y backlog propuesto para el Avance 3. |
| 1.0.0.7 | 02/11/2026 | Grupo FidiaCorp | Incorporación de evidencias de implementación del Sprint 2: backlogs oficiales de 8 columnas, desarrollo GitFlow, suites de testing (BDD Gherkin, JUnit 5, Playwright E2E), OpenAPI 3.0 (24 endpoints), despliegue de contenedores y migraciones Flyway V1-V7, collaboration insights y video About-The-Team. |
| 1.0.0.8 | 15/11/2026 | Grupo FidiaCorp | Incorporación integral del Avance 4 (Sprint 3): 18 tareas técnicas en Sprint Backlog 3 (US06, US09, US12, US15, US17, US18), desarrollo GitFlow con hashes reales en backend y frontend, suites de testing BDD Cucumber (12/12) y pruebas unitarias/E2E frontend (42/42), OpenAPI 3.0 con 37 operaciones documentadas, despliegue con Flyway V8 y V9, reflexiones Student Outcome TB4 y tablero Kanban de cierre. |

## **Project Report Collaboration Insights**

El equipo organizó y distribuyó de forma colaborativa la investigación, el diseño arquitectónico y la redacción del informe técnico a través de reuniones de sincronización semanales y revisiones cruzadas de pull requests en GitHub:

- **TB1 (17/09/2026):** El equipo definió la visión del producto FinTech/PropTech CrediCasa, distribuyendo la investigación y redacción de los Capítulos I, II y III. Se realizaron entrevistas a profundidad en ambos segmentos (compradores residenciales y promotoras inmobiliarias) y se estructuraron los User Personas, Empathy Mapping, User Journey, As-Is/To-Be Scenario Mapping y el Product Backlog inicial priorizado.
- **TB2 (22/09/2026):** El equipo ejecutó el diseño arquitectónico bajo la metodología Attribute-Driven Design (ADD 3.0), estructurando 3 iteraciones formales (estructura global, motor financiero determinista y trazabilidad de cotizaciones). Se modelaron diagramas C4 (Contexto, Contenedores, Componentes), diagramas de secuencia UML, máquinas de estado y modelos de datos relacionales, compilando el código fuente Mermaid reproducible en el Anexo A.
- **TP1 (08/10/2026):** Se inició la implementación del núcleo financiero determinista bajo Arquitectura Hexagonal en Spring Boot 3.3.4 (Java 21). Se construyó el motor de amortización francés (`FrenchAmortizationEngine`), resolviendo la liquidación del saldo a 0.00 exacto (AC-02), períodos de gracia, cuotas balón y métricas TCEA/TIR por bisección. Se automatizaron las primeras 9 pruebas (JUnit 5 y ArchUnit) y se preparó la base del frontend en Vue 3.
- **TB3 / Avance 3 (02/11/2026):** Se implementaron 7 historias de usuario del Sprint 2 (US02, US03, US04, US08, US10, US11, US14), incorporando autenticación 2FA TOTP con cifrado AES-256-GCM, revocación persistente de JWT en logout, filtros combinados AND en el catálogo inmobiliario, centro de notificaciones con sondeo reactivo cada 5s y cronogramas de oferta persistidos. Se documentaron 24 endpoints OpenAPI 3.0 y se integraron 7 migraciones Flyway con PostgreSQL 16.
- **TB4 / Avance 4 (15/11/2026):** El equipo ejecutó y documentó el incremento completo del Sprint 3 (US06, US09, US12, US15, US17, US18), consolidando la monetización SaaS con verificación de comprobantes bancarios, la interoperabilidad registral con SUNARP mediante certificados SHA-256, el motor nativo OpenXML para exportación de hojas de cálculo .xlsx, el motor heurístico determinista de recomendación hipotecaria alineado a la normativa prudencial de la SBS (ratio cuota/ingreso no mayor al 35%), y los controles de privacidad y bloqueo en mensajería privada con exportación de historiales en texto y JSON. Se expandió la API a 37 operaciones y se alcanzó una cobertura automatizada del 100% con 12 escenarios BDD Cucumber y 42 pruebas frontend.
- **TB3 / Avance 3 (02/11/2026):** El equipo completó la implementación integral del Sprint 2: autenticación con persistencia de cuentas, gestión de perfil propio, segundo factor TOTP (RFC 6238 con cifrado AES-256-GCM), revocación persistente de tokens JWT al cerrar sesión, catálogo de inmuebles con filtros AND y borrado lógico autorizado, emisión de ofertas bancarias DEMO con notificaciones en tiempo real por sondeo (polling de 5 segundos), y generación idempotente de cronogramas. Se automatizaron suites de pruebas BDD Gherkin (`sprint2.feature`), 36 pruebas unitarias en Node.js, 6 recorridos de aceptación E2E con Playwright, y la documentación OpenAPI 3.0 de 24 endpoints.




<div style="page-break-after: always;"></div>

# Contenido

- [Project Report Collaboration Insights](#project-report-collaboration-insights)
- [Student Outcome](#student-outcome)
- [Capítulo I: Introducción](#capítulo-i-introducción)
	- [1.1. Startup Profile](#11-startup-profile)
		- [1.1.1. Descripción de la startup](#111-descripción-de-la-startup)
		- [1.1.2. Perfiles de integrantes del equipo](#112-perfiles-de-integrantes-del-equipo)
	- [1.2. Solution Profile](#12-solution-profile)
		- [1.2.1. Nombre del producto](#121-nombre-del-producto)
		- [1.2.2. Antecedentes y problemática](#122-antecedentes-y-problemática)
		- [1.2.3. Lean UX Process](#123-lean-ux-process)
			- [1.2.3.1. Lean UX Problem Statement](#1231-lean-ux-problem-statement)
			- [1.2.3.2. Lean UX Assumptions](#1232-lean-ux-assumptions)
			- [1.2.3.3. Lean UX Hypothesis](#1233-lean-ux-hypothesis)
			- [1.2.3.4. Lean UX Canvas](#1234-lean-ux-canvas)
	- [1.3. Segmentos objetivo](#13-segmentos-objetivo)
- [Capítulo II: Requirements Elicitation & Analysis](#capítulo-ii-requirements-elicitation--analysis)
	- [2.1. Competidores](#21-competidores)
		- [2.1.1. Análisis competitivo](#211-análisis-competitivo)
		- [2.1.2. Estrategias y tácticas frente a competidores](#212-estrategias-y-tácticas-frente-a-competidores)
	- [2.2. Entrevistas](#22-entrevistas)
		- [2.2.1. Diseño de entrevistas](#221-diseño-de-entrevistas)
		- [2.2.2. Registro de entrevistas](#222-registro-de-entrevistas)
		- [2.2.3. Análisis de entrevistas](#223-análisis-de-entrevistas)
	- [2.3. Needfinding](#23-needfinding)
		- [2.3.1. User Personas](#231-user-personas)
		- [2.3.2. User Task Matrix](#232-user-task-matrix)
		- [2.3.3. User Journey Mapping](#233-user-journey-mapping)
		- [2.3.4. Empathy Mapping](#234-empathy-mapping)
		- [2.3.5. As-Is Scenario Mapping](#235-as-is-scenario-mapping)
	- [2.4. Big Picture EventStorming](#24-big-picture-eventstorming)
	- [2.5. Ubiquitous Language](#25-ubiquitous-language)
- [Capítulo III: Requirements Specification](#capítulo-iii-requirements-specification)
	- [3.1. To-Be Scenario Mapping](#31-to-be-scenario-mapping)
	- [3.2. User Stories](#32-user-stories)
	- [3.3. Impact Map](#33-impact-map)
	- [3.4. Product Backlog](#34-product-backlog)
- [Capítulo IV: Product Architecture Design](#capítulo-iv-product-architecture-design)
	- [4.1. Design Concepts, ViewPoints & ER Diagrams](#41-design-concepts-viewpoints--er-diagrams)
		- [4.1.1. Principles Statements](#411-principles-statements)
		- [4.1.2. Approaches Statements Architectural Styles & Patterns](#412-approaches-statements-architectural-styles--patterns)
		- [4.1.3. Context Diagram](#413-context-diagram)
		- [4.1.4. Approach Driven ViewPoints Diagrams](#414-approach-driven-viewpoints-diagrams)
		- [4.1.5. Relational/Non Relational Database Diagram](#415-relationalnon-relational-database-diagram)
		- [4.1.6. Design Patterns](#416-design-patterns)
		- [4.1.7. Tactics](#417-tactics)
	- [4.2. Architectural Drivers](#42-architectural-drivers)
		- [4.2.1. Design Purpose](#421-design-purpose)
		- [4.2.2. Primary Functionality](#422-primary-functionality)
		- [4.2.3. Quality Attribute Scenarios](#423-quality-attribute-scenarios)
		- [4.2.4. Constraints](#424-constraints)
		- [4.2.5. Architectural Concerns](#425-architectural-concerns)
	- [4.3. ADD Iterations — Attribute-Driven Design](#43-add-iterations--attribute-driven-design)
		- [4.3.1. Iteration 1: Estructura Global del Sistema y Asignación de Responsabilidades](#431-iteration-1-estructura-global-del-sistema-y-asignación-de-responsabilidades)
		- [4.3.2. Iteration 2: Diseño y Refinamiento del Núcleo Financiero](#432-iteration-2-diseño-y-refinamiento-del-núcleo-financiero)
		- [4.3.3. Iteration 3: Trazabilidad, Versionado y Exportación de Cotizaciones](#433-iteration-3-trazabilidad-versionado-y-exportación-de-cotizaciones)
- [Capítulo V: Product Implementation, Validation & Deployment](#capítulo-v-product-implementation-validation--deployment)
	- [5.1. Testing Suites & General Patterns](#51-testing-suites--general-patterns)
		- [5.1.1. Backend Application Core Testing Suite](#511-backend-application-core-testing-suite)
		- [5.1.2. Pattern Based Backend Application(s)](#512-pattern-based-backend-applications)
		- [5.1.3. Pattern Based Custom Software Library](#513-pattern-based-custom-software-library)
		- [5.1.4. Framework Pattern Driven Refactoring Report](#514-framework-pattern-driven-refactoring-report)
	- [5.2. Software Configuration Management](#52-software-configuration-management)
		- [5.2.1. Software Development Environment Configuration](#521-software-development-environment-configuration)
		- [5.2.2. Source Code Management](#522-source-code-management)
		- [5.2.3. Source Code Style Guide & Conventions](#523-source-code-style-guide--conventions)
		- [5.2.4. Software Deployment Configuration](#524-software-deployment-configuration)
	- [5.3. Microservices Implementation](#53-microservices-implementation)
		- [5.3.1. Sprint 1](#531-sprint-1)
			- [5.3.1.1. Sprint Backlog 1](#5311-sprint-backlog-1)
			- [5.3.1.2. Development Evidence for Sprint Review](#5312-development-evidence-for-sprint-review)
			- [5.3.1.3. Testing Suite Evidence for Sprint Review](#5313-testing-suite-evidence-for-sprint-review)
			- [5.3.1.4. Execution Evidence for Sprint Review](#5314-execution-evidence-for-sprint-review)
			- [5.3.1.5. Microservices Documentation Evidence for Sprint Review](#5315-microservices-documentation-evidence-for-sprint-review)
			- [5.3.1.6. Software Deployment Evidence for Sprint Review](#5316-software-deployment-evidence-for-sprint-review)
			- [5.3.1.7. Team Collaboration Insights during Sprint](#5317-team-collaboration-insights-during-sprint)
			- [5.3.1.8. Kanban Board → TP1](#5318-kanban-board--tp1)
		- [5.3.2. Sprint 2](#532-sprint-2)
			- [5.3.2.1. Sprint Backlog 2](#5321-sprint-backlog-2)
			- [5.3.2.2. Development Evidence for Sprint Review](#5322-development-evidence-for-sprint-review)
			- [5.3.2.3. Testing Suite Evidence for Sprint Review](#5323-testing-suite-evidence-for-sprint-review)
			- [5.3.2.4. Execution Evidence for Sprint Review](#5324-execution-evidence-for-sprint-review)
			- [5.3.2.5. Microservices Documentation Evidence for Sprint Review](#5325-microservices-documentation-evidence-for-sprint-review)
			- [5.3.2.6. Software Deployment Evidence for Sprint Review](#5326-software-deployment-evidence-for-sprint-review)
			- [5.3.2.7. Team Collaboration Insights during Sprint](#5327-team-collaboration-insights-during-sprint)
			- [5.3.2.8. Kanban Board → Avance 3](#5328-kanban-board--avance-3)
		- [5.3.3. Sprint 3](#533-sprint-3)
			- [5.3.3.1. Sprint Backlog 3](#5331-sprint-backlog-3)
			- [5.3.3.2. Development Evidence for Sprint Review](#5332-development-evidence-for-sprint-review)
			- [5.3.3.3. Testing Suite Evidence for Sprint Review](#5333-testing-suite-evidence-for-sprint-review)
			- [5.3.3.4. Execution Evidence for Sprint Review](#5334-execution-evidence-for-sprint-review)
			- [5.3.3.5. Microservices Documentation Evidence for Sprint Review](#5335-microservices-documentation-evidence-for-sprint-review)
			- [5.3.3.6. Software Deployment Evidence for Sprint Review](#5336-software-deployment-evidence-for-sprint-review)
			- [5.3.3.7. Team Collaboration Insights during Sprint](#5337-team-collaboration-insights-during-sprint)
			- [5.3.3.8. Kanban Board → Avance 4](#5338-kanban-board--avance-4)
- [Conclusiones](#conclusiones)
- [Recomendaciones](#recomendaciones)
- [Video About-The-Team](#video-about-the-team)
- [Referencias Bibliográficas](#referencias-bibliográficas)
- [Anexos](#anexos)
	- [Anexo A — Código fuente de los diagramas Mermaid](#anexo-a--código-fuente-de-los-diagramas-mermaid)
- [Links](#links)

<div style="page-break-after: always;"></div>

# Student Outcome

ABET – EAC - Student Outcome 7: Aprendizaje Continuo y Autónomo

Criterio: La capacidad de adquirir y aplicar nuevos conocimientos según sea necesario, utilizando estrategias de aprendizaje apropiadas.

| **Criterio específico** | **Acciones Realizadas** | **Conclusiones** |
| --- | --- | --- |
| Actualiza conceptos y conocimientos necesarios para su desarrollo profesional y en especial para su proyecto en soluciones de software. | **Jonseck Choque, Oliver:<br>TB1:** Realicé los primeros bocetos e ideas de la startup; junto a ello, desarrollé la documentación acerca de los diferentes requerimientos necesarios y las necesidades del cliente.<br>**TB2:** Investigué patrones de diseño de interfaces FinTech y flujos de interacción multiplataforma para elaborar los prototipos de CrediCasa en Figma (web y móvil Android) y los User Flow Diagrams, alineando las pantallas con el modelo de contexto y las rutas propuestas del API Gateway.<br>**TP1:** Actualicé mis conocimientos en Vue 3.5, Vue Router, Vite 8 y Tailwind CSS 4 para estructurar la base del repositorio FidiaCorp-FrontEnd (layout, enrutamiento y vista inicial) y contrastar los contratos JSON expuestos en Swagger UI para la futura integración.<br>**TB3:** Profundicé en el consumo de APIs REST autenticadas con Bearer JWT y manejo de estados en el navegador para implementar las vistas funcionales del Sprint 2 (registro, perfil, configuración TOTP, catálogo con filtros AND, ofertas DEMO, polling de avisos cada 5 segundos y tabla de cronogramas), respaldadas con 36 pruebas unitarias web.**<br>TB4:** Revisé los contratos reales del backend antes de ajustar las vistas de suscripciones, verificación registral y mensajería. Aprendí a leer la documentación OpenAPI y a interpretar los errores que devuelve la API para mostrarlos de forma clara al usuario.**<br>TF1:** Trabajé sobre las vistas del Sprint 4 (selector TEA/TNA, comparador de escenarios e historial de versiones) y estudié cómo el API Gateway centraliza rutas y CORS, lo que simplificó la configuración del frontend.<br><br>**Godoy Santillan, Jesus Andres:<br>TB1:** Investigué y apliqué de manera autónoma metodologías avanzadas de diseño centrado en el usuario (UCD) y análisis de requerimientos para optimizar la experiencia en la plataforma CrediCasa. Conduje las entrevistas a profundidad correspondientes al segmento 1, lo que me permitió extraer insights reales del mercado para estructurar el Mapa de Empatía y definir los User Personas. A partir de estos hallazgos, elaboré el User Task Matrix, el Scenario Mapping y el User Journey Mapping, traduciendo las necesidades de los clientes en mejoras estratégicas y funcionales directas para los flujos de interacción del usuario con los servicios del sistema.<br>**TB2:** Estudié la especificación de requisitos de calidad bajo el enfoque SEI (escenarios de seis partes QA-01 a QA-04) y traduje los hallazgos de negocio del TB1 en las historias conductoras (US19–US22) y los flujos de trazabilidad comercial modelados en las iteraciones ADD 1 y 3.<br>**TP1:** Apliqué prácticas de gestión ágil y de configuración de software (SCM, GitFlow y Conventional Commits) para estructurar el Sprint Backlog 1, definir criterios de aceptación verificables por historia (CA-US01 a CA-US16), organizar el tablero Kanban y documentar el entorno de desarrollo.<br>**TB3:** Investigué pruebas de aceptación end-to-end con Playwright y especificación ejecutable en Gherkin para coordinar la integración entre el backend persistente y la aplicación Vue, validando en Chrome los seis recorridos reales del Sprint 2 contra la API sin mocks de respuesta.**<br>TB4:** Coordiné la integración del Sprint 3 entre backend y frontend y ejecuté el Quality Gate 1 en Windows. Para cerrar los hallazgos de la auditoría estudié OWASP API Security (BOLA/IDOR) y comprendí por qué cada consulta debe validar al propietario del recurso.**<br>TF1:** Estudié la descomposición de un monolito en microservicios con bases de datos independientes y el patrón Transactional Outbox. Apliqué ese conocimiento al integrar los cinco servicios y al ejecutar el Quality Gate 2 con Docker Compose.<br><br>**Pumahualcca Garcia, Diego Rodrigo:<br>TB1:** Investigué y actualicé de manera autónoma mis conocimientos en patrones de arquitectura orientados a microservicios y despliegue en la nube (Cloud Computing), evaluando su aplicabilidad específica para el entorno SaaS de CrediCasa. Además, me documenté sobre la integración segura de APIs financieras, lo cual fue clave para estructurar la comunicación entre el simulador de cuotas y el motor de cálculo, garantizando la correcta aplicación del método francés y los lineamientos de la SBS.<br>**TB2:** Profundicé en modelado de datos para arquitecturas distribuidas y tácticas de disponibilidad y seguridad, diseñando los diagramas entidad-relación por bounded context y la política inicial de Circuit Breaker con Resilience4j.<br>**TP1:** Apliqué conceptos de contenerización reproducible e integración desacoplada mediante Anti-Corruption Layers y patrón Cache-Aside en los adaptadores bancarios simulados (BCP, Interbank y SBS).<br>**TB3:** Incorporé migraciones de esquema versionadas con Flyway (V1–V7) y validación estricta de Hibernate (ddl-auto: validate), comprobando la adopción de esquema sobre PostgreSQL 16 (PostgresMigrationIT) y definiendo la configuración de despliegue SPA con proxy Nginx y manejo de variables de entorno.**<br>TB4:** Investigué los servicios de Microsoft Azure para contenedores y bases de datos administradas y comparé su costo con la suscripción Azure for Students, como insumo para la arquitectura cloud de la sección 5.4.1.**<br>TF1:** Revisé la infraestructura como código en Bicep para Azure Container Apps y PostgreSQL Flexible Server, y analicé cómo Resilience4j protege la consulta de tasas bancarias cuando el proveedor externo no responde.<br><br>**Ramos Hinostroza, Diego Antonio:<br>TB1**: Investigué y actualicé de manera autónoma conceptos avanzados de arquitectura empresarial y descomposición por microservicios basados en Domain-Driven Design (DDD). Asimismo, asimilé la normativa técnica y financiera de la SBS relativa a la transparencia en créditos hipotecarios, lo que me permitió traducir reglas de negocio complejas (método francés, conversión de regímenes de capitalización, VAN, TIR y TCEA) en especificaciones directas para el modelado del motor de cálculo y el diseño preliminar de los bounded contexts de la plataforma CrediCasa.<br>**TB2:** Apliqué formalmente la metodología Attribute-Driven Design (ADD 3.0) a lo largo de tres iteraciones arquitectónicas, formalizando las vistas C4 y UML, las ecuaciones del modelo financiero (conversión de tasas, método francés, gracia, cuotas dobles, balón y solver Newton-Raphson con bisección) y los registros ADR-001 a ADR-003.<br>**TP1:** Implementé el núcleo del backend en Java 21 y Spring Boot 3.3.4 bajo Arquitectura Hexagonal (Ports & Adapters), desarrollando el motor francés con conciliación determinista de saldo final a 0.00 (AC-02), seguridad stateless con Spring Security 6 y JWT y los contratos iniciales en OpenAPI 3.0.<br>**TB3:** Desarrollé la persistencia relacional de cuentas, perfil y revocación selectiva de tokens en cierre de sesión (US01–US04), autenticación de dos pasos TOTP cifrada con AES-256-GCM (US03), catálogo con borrado lógico y etiquetas AND (US07–US08, US13–US14), emisión atómica de ofertas DEMO con avisos privados (US10) y migración del motor financiero a precisión decimal estricta (US11).**<br>TB4:** Implementé en ramas feature las historias del Sprint 3 (verificación de pagos, legitimidad SUNARP, exportación XLSX, asistente IA y controles de mensajería) junto con sus escenarios Cucumber, cuidando que el asistente use BigDecimal y no mezcle monedas.**<br>TF1:** Refiné los bounded contexts del capítulo IV al pasar a microservicios y contrasté la conversión TNA→TEA y el comparador de escenarios (US19–US20) con las fórmulas de transparencia de la SBS.<br><br>**Rubio Ortiz, Luis Sebastián:<br>** **TB1:** Investigué técnicas de pruebas automatizadas con JUnit 5 y pruebas de arquitectura con ArchUnit para verificar que el motor financiero cumpla las reglas del método francés antes de integrarlo con otros componentes.<br>**TB2:** Investigué tácticas de verificabilidad arquitectónica y estrategias de oráculo numérico independiente para definir la matriz de validación financiera y de recuperación que respalda las iteraciones ADD 2 y 3 (tasas equivalentes, gracia, balón, redondeo acumulado e idempotencia).<br>**TP1:** Estructuré la estrategia de Pirámide de Testing y consolidé las pruebas unitarias del motor financiero en JUnit 5 junto con las cinco reglas automatizadas de gobernanza arquitectónica en bytecode con ArchUnit 1.3.0.<br>**TB3:** Amplié la verificación del backend a 77 pruebas automatizadas, incorporando 9 escenarios contrastados contra referencias decimales independientes, pruebas de integración MockMvc por módulo y los siete escenarios BDD en Cucumber.**<br>TB4:** Revisé los informes de cobertura JaCoCo y las pruebas adversariales del Sprint 3. Aprendí a convertir un hallazgo de seguridad en una prueba que falla antes de aplicar la corrección.**<br>TF1:** Me enfoqué en la validación de los atributos de calidad: revisé los experimentos QA-01 a QA-04 (k6, caos con Docker, Newman y mutación ArchUnit) y la interpretación de sus métricas. | **TB1:** El equipo identificó los conocimientos de dominio (método francés, TCEA, VAN, TIR y normativa SBS) y de diseño centrado en el usuario necesarios para plantear CrediCasa.<br>**TB2:** El equipo consolidó el diseño arquitectónico de CrediCasa aplicando ADD 3.0, vistas C4/UML y decisiones documentadas (ADR-001 a ADR-003), traduciendo los requisitos funcionales y los escenarios de calidad (QA-01 a QA-04) en cinco bounded contexts, un modelo de datos con precisión decimal y tácticas concretas de seguridad, disponibilidad y modificabilidad.<br>**TP1:** El grupo trasladó los conceptos de Arquitectura Hexagonal, patrones de diseño y gestión de configuración (GitFlow, Docker y OpenAPI) a un primer núcleo ejecutable en Java 21 / Spring Boot 3.3 y una base web en Vue 3, comprobando mediante JUnit 5 y ArchUnit que la separación de capas y el cierre de saldo a cero se sostienen en código real.<br>**TB3:** En el Sprint 2 el equipo incorporó prácticas de seguridad aplicativa (TOTP cifrado con AES-256-GCM y revocación persistente de JWT), migraciones versionadas con Flyway, precisión matemática pura con BigDecimal y pruebas multinivel (77 pruebas backend con Cucumber, 36 unitarias web y 6 recorridos Playwright), logrando un recorrido integrado y verificable de extremo a extremo.<br>**TB4:** Para el Sprint 3 el grupo incorporó conocimientos de seguridad de APIs (OWASP), contratos OpenAPI y errores RFC 7807, y los aplicó al cerrar brechas de autorización y alinear frontend y backend.**<br>TF1:** En el cierre, el grupo aplicó microservicios, mensajería asíncrona, tolerancia a fallos e infraestructura como código, y verificó las decisiones con 301 pruebas automatizadas y cuatro experimentos de atributos de calidad. |
| Reconoce la necesidad del aprendizaje permanente para el desempeño profesional y el desarrollo de proyectos en soluciones de software. | **Jonseck Choque, Oliver:<br>TB1:** Descubrí la importancia de entender al cliente y sus necesidades al momento de realizar pagos de suma importancia.<br>**TB2:** Comprendí que el diseño de interfaces en soluciones financieras no puede desligarse de la arquitectura del sistema; necesito continuar formándome en sistemas de diseño y flujos orientados a contratos para que los prototipos reflejen fielmente las reglas y restricciones del backend.<br>**TP1:** Al iniciar el proyecto con versiones recientes de Vue 3, Vite y Tailwind CSS y detectar errores de importación y configuración, reconocí que el ecosistema frontend evoluciona con rapidez y exige consultar documentación actualizada de forma constante.<br>**TB3:** Integrar flujos con segundo factor TOTP, estados de error controlados y polling de notificaciones me mostró que el desarrollo frontend profesional requiere actualización continua en manejo seguro de sesiones, resiliencia en cliente y pruebas automatizadas de interfaz.**<br>TB4:** Entendí que una pantalla depende de lo que realmente devuelve el servidor; cuando el contrato cambió tuve que estudiarlo de nuevo y ajustar la interfaz, algo que seguirá ocurriendo en cualquier proyecto.**<br>TF1:** Reconozco que debo seguir aprendiendo sobre accesibilidad y pruebas de interfaz, porque los recorridos E2E detectaron detalles que una revisión visual no muestra.<br><br>**Godoy Santillan, Jesus Andres:<br>** **TB1:** Reconocí que la evolución constante de las expectativas y comportamientos del usuario en el ecosistema financiero y proptech exige una mentalidad de aprendizaje permanente. Al enfrentarme al reto de traducir los hallazgos de las entrevistas en artefactos de diseño centrado en el usuario (Mapa de Empatía, User Journey Mapping y Scenario Mapping), comprendí que mi desempeño profesional requiere una actualización continua en nuevas metodologías de investigación (User Research) y psicología del consumidor. Asimilé que, para garantizar el éxito y la adopción de nuestras soluciones de software, debo investigar y adoptar proactivamente nuevos estándares de usabilidad y accesibilidad que me permitan anticiparme a las demandas dinámicas del mercado.<br>**TB2:** Al vincular las necesidades de los usuarios con atributos de calidad medibles y decisiones de diseño ADD, reconocí que un ingeniero de software debe actualizarse permanentemente para tender puentes entre la experiencia de usuario y las restricciones técnicas de la arquitectura.<br>**TP1:** Al contrastar el avance técnico del backend con los criterios de aceptación pendientes del Sprint 1, comprendí que la gestión ágil y la disciplina de configuración exigen aprendizaje continuo en trazabilidad, control de alcance y documentación honesta del estado real del producto.<br>**TB3:** Coordinar la validación integrada con Gherkin y Playwright me hizo ver que los flujos reales de usuario revelan fallos de contrato y entorno que las revisiones aisladas omiten, reafirmando mi necesidad de seguir formándome en automatización de pruebas de aceptación.**<br>TB4:** Reconocí que la seguridad no se agrega al final: las vulnerabilidades encontradas me obligaron a estudiar estándares que no conocía y a aplicarlos en poco tiempo.<br>**TF1:** La migración a microservicios me mostró que cada decisión de arquitectura trae herramientas nuevas (RabbitMQ, Spring Cloud Gateway, Docker Compose). Mantenerme actualizado es parte del trabajo del ingeniero.<br><br>**Pumahualcca Garcia, Diego Rodrigo:<br>** **TB1**: Comprendí que el desarrollo de soluciones dentro del ecosistema financiero y proptech exige una actualización tecnológica y regulatoria constante. Al enfrentarme a los cálculos de TCEA, VAN y TIR, reconocí que como ingeniero de software debo integrar proactivamente nuevas herramientas de la industria, arquitecturas escalables y estándares de seguridad para asegurar que la plataforma pueda adaptarse rápidamente a futuros cambios en el mercado inmobiliario y las normativas peruanas.<br>**TB2:** Al evaluar tácticas de resiliencia y aislamiento de datos para un entorno SaaS financiero, reconocí que las buenas prácticas de persistencia distribuida y tolerancia a fallos cambian continuamente y requieren estudio constante más allá de los fundamentos académicos.<br>**TP1:** Preparar contenedores Docker y adaptadores bancarios me mostró que la portabilidad y la interoperabilidad dependen de detalles de configuración que evolucionan con cada versión de los frameworks, lo que exige una actualización técnica permanente.<br>**TB3:** Verificar migraciones Flyway y validar esquemas reales en PostgreSQL 16 me demostró que administrar la evolución de bases de datos sin perder integridad histórica requiere perfeccionamiento continuo en ingeniería de datos y prácticas DevOps.**<br>TB4:** Al comparar proveedores cloud noté lo rápido que cambian sus servicios y precios; debo apoyarme en la documentación oficial vigente y no solo en lo aprendido antes.<br>**TF1:** Preparar el despliegue en Azure me hizo ver que aún me falta práctica operativa en monitoreo, gestión de secretos y control de costos, por lo que planeo seguir formándome en certificaciones cloud.<br><br>**Ramos Hinostroza, Diego Antonio:<br>** **TB1**: Reconocí la importancia de la autoformación continua al enfrentar la brecha entre los requerimientos funcionales del dominio inmobiliario-financiero y la definición de requerimientos de calidad arquitectónicos (ASRs). Comprendí que el rol de arquitecto de software exige investigar activamente estándares emergentes de la industria, metodologías de diseño como Attribute-Driven Design (ADD) y patrones cloud nativos para garantizar soluciones escalables, auditables y con alta mantenibilidad frente a entornos regulatorios dinámicos.<br>**TB2:** Desarrollar las tres iteraciones de ADD y documentar trade-offs en los ADR me confirmó que la arquitectura de software no ofrece recetas fijas; exige aprendizaje permanente sobre estilos, patrones y normativa financiera para justificar cada decisión con rigor técnico.<br>**TP1:** Al implementar el motor financiero y detectar los límites de mezclar aritmética en punto flotante con BigDecimal o desalineaciones 400/404 en contratos REST, comprobé que mantener la calidad del código requiere estudio continuo en precisión numérica, seguridad y diseño de APIs.<br>**TB3:** Implementar cifrado AES-256-GCM para TOTP, revocación de JWT y migración completa a BigDecimal reforzó mi convicción de que la ingeniería backend en dominios regulados demanda actualizarse constantemente en criptografía aplicada y pruebas de integración.**<br>TB4:** Trabajar con la normativa de la SBS y con requisitos de seguridad me confirmó que el dominio financiero exige estudiar regulación y técnica al mismo tiempo.<br>**TF1:** Al validar empíricamente los drivers comprendí que un diseño se sostiene con evidencia medible; seguiré aprendiendo métodos de evaluación de arquitectura como ATAM.<br><br>**Rubio Ortiz, Luis Sebastián:<br>TB1**: Comprendí que las pruebas automatizadas evolucionan junto con sus herramientas y que debo actualizarme de forma continua para sostener la calidad de un sistema financiero.<br>**TB2:** Al definir los criterios de verificación para el motor financiero y las cotizaciones inmutables, reconocí que diseñar arquitecturas comprobables exige aprender de forma continua técnicas de validación matemática y análisis de riesgos de calidad.<br>**TP1:** Comprobar cómo cinco reglas de ArchUnit detectan acoplamientos indebidos pero no cubren seguridad ni integración me llevó a reconocer que debo seguir capacitándome en pruebas de contrato, pruebas de seguridad y gobernanza automatizada.<br>**TB3:** Construir suites con oráculos financieros independientes, escenarios Cucumber y pruebas de integración me confirmó que el aseguramiento de calidad evoluciona junto con la complejidad del sistema y requiere formación permanente en pruebas automatizadas multinivel.**<br>TB4:** Aprendí que una cobertura alta no garantiza ausencia de errores; necesito seguir estudiando diseño de casos de prueba y pruebas basadas en riesgo.**<br>TF1:** Las pruebas de carga y de caos eran nuevas para mí. Los sistemas distribuidos fallan de formas que las pruebas unitarias no cubren, por lo que debo seguir practicándolas. | **TB1:** El equipo reconoció que el dominio financiero y proptech cambia de forma constante y exige aprendizaje continuo.**<br>TB2:** El diseño formal bajo ADD 3.0 y la redacción de ADR demostraron al equipo que tomar decisiones arquitectónicas con trade-offs explícitos exige una actualización permanente en estándares de diseño, modelado y regulación del dominio financiero.<br>**TP1:** El paso del diseño a la primera implementación evidenció brechas reales entre los diagramas y el código ejecutable (pruebas de seguridad, alineación de contratos y arranque frontend), confirmando que el aprendizaje continuo es indispensable para detectar y cerrar deudas técnicas de forma temprana.<br>**TB3:** La consolidación del Sprint 2 mostró que incorporar seguridad robusta, migraciones controladas y pruebas automatizadas de extremo a extremo requiere aprender nuevas herramientas y estándares en cada iteración, afianzando en el equipo una cultura de autoaprendizaje constante.<br>**TB4:** Las correcciones de seguridad y de contratos mostraron que una parte importante del trabajo consiste en aprender estándares durante el propio desarrollo.<br>**TF1:** La adopción de herramientas nuevas en poco tiempo (Spring Cloud Gateway, RabbitMQ, Resilience4j, k6, Bicep) confirmó que el aprendizaje permanente es una condición del ejercicio profesional y no una actividad aislada. |

# Capítulo I: Introducción

## 1.1. Startup Profile

### 1.1.1. Descripción de la startup

**FidiaCorp** es una iniciativa tecnológica concebida y desarrollada por estudiantes de la carrera de Ingeniería de Software de la Universidad Peruana de Ciencias Aplicadas (UPC). La propuesta se materializa a través de CrediCasa, un ecosistema digital y plataforma FinTech/PropTech orientada a transformar radicalmente el proceso de simulación, estructuración y originación de créditos hipotecarios en el mercado peruano, transitando desde modelos de asesoría financiera tradicionales, lentos y asimétricos hacia un esquema digital, transparente y analíticamente riguroso.

CrediCasa articula una arquitectura empresarial moderna basada en microservicios y servicios en la nube, integrando un motor financiero especializado capaz de computar cronogramas de amortización mediante el método francés vencido ordinario (bajo convención de meses de 30 días o año bancario de 360 días). El sistema soporta operaciones multimoneda (Soles y Dólares), maneja conversión estricta entre tasas de interés efectivas y nominales con períodos variables de capitalización, incorpora períodos de gracia total o parcial, y procesa esquemas de financiamiento estructurado con cuotas balón. Asimismo, automatiza la evaluación de rentabilidad y costo financiero para el prestatario mediante el cálculo del Valor Actual Neto (VAN), la Tasa Interna de Retorno (TIR) desde la óptica del deudor, y la Tasa de Costo Efectivo Anual (TCEA), transparentando primas de seguro de desgravamen y seguros multirriesgo del bien inmueble conforme a las disposiciones normativas de la Superintendencia de Banca, Seguros y AFP (SBS).

**Misión:** Transformar la experiencia de adquisición de vivienda y estructuración de crédito hipotecario en el Perú mediante el desarrollo de software confiable, auditable y escalable, eliminando la asimetría informativa financiera y optimizando la toma de decisiones económicas tanto para familias compradoras como para entidades promotoras e intermediarias.

**Visión:** Consolidarnos como la plataforma PropTech/FinTech de referencia a nivel nacional y regional en la simulación, evaluación y orquestación arquitectónica de créditos hipotecarios e inversión inmobiliaria, promoviendo la bancarización transparente, la eficiencia operativa en el sector de la construcción y el acceso universal a instrumentos financieros justos y comprensibles.

### 1.1.2. Perfiles de integrantes del equipo

| **Integrante** | **Perfil** | **Imagen** |
| --- | --- | --- |
| Godoy Santillan, Jesus Andres - u20251c350 | Estudiante de la carrera de Ingeniería de Software en la Universidad Peruana de Ciencias Aplicadas (UPC), de 22 años. Cuenta con experiencia práctica en programación orientada a proyectos personales, eventos digitales interactivos y desarrollo de sistemas de soporte para una empresa vinculada al sector agroindustrial, además de brindar asesoría técnica en resolución de incidencias tecnológicas. En CrediCasa aporta en análisis de requisitos, diseño centrado en el usuario (UCD) e integración de flujos. | ![Ilustración de CrediCasa](Resources/tf1/word-5bdb26afdb20.png) |
| Pumahualcca Garcia, Diego Rodrigo - u202219266 | Estudiante de sexto ciclo de la carrera de Ingeniería de Software en la Universidad Peruana de Ciencias Aplicadas (UPC). Cuenta con conocimientos en diseño de arquitectura de software, desarrollo backend e infraestructura en la nube. En el desarrollo de CrediCasa, enfoca su trabajo en el diseño de contratos, la arquitectura cloud y la transparencia matemática en los créditos hipotecarios. | ![Ilustración de CrediCasa](Resources/tf1/word-1836061b178b.png) |
| Jonseck Choque, Oliver - u202312912 | Estudiante de la carrera de Ingeniería de Software en la Universidad Peruana de Ciencias Aplicadas (UPC), de 21 años. Posee sólida motivación por la programación, desarrollando proyectos personales desde el inicio de su formación universitaria y desempeñándose periódicamente como desarrollador freelance. En CrediCasa contribuye en el desarrollo de interfaces web y la integración con las APIs del backend. | ![Ilustración de CrediCasa](Resources/tf1/word-d4c5ba4ecc90.png) |
| Ramos Hinostroza, Diego Antonio - u202224130 | Estudiante de sexto ciclo de la carrera de Ingeniería de Software en la Universidad Peruana de Ciencias Aplicadas (UPC). Cuenta con dominio en diseño de arquitectura de software, desarrollo backend y consumo/integración de servicios web bajo estándares de la industria. Posee experiencia técnica en la construcción e integración de APIs REST utilizando Java (Spring Boot), C# y Python, así como en el diseño y modelado de bases de datos relacionales y NoSQL. En CrediCasa se desempeña como Team Leader y aporta en el diseño de la arquitectura de software, definición de contratos API y consolidación técnica del proyecto. | ![Ilustración de CrediCasa](Resources/tf1/word-cb2a12a4557d.png) |
| Rubio Ortiz, Luis Sebastián - u202310349 | Estudiante de la carrera de Ingeniería de Software en la Universidad Peruana de Ciencias Aplicadas (UPC), de 20 años. Destaca por su orientación al trabajo en equipo y al aprendizaje continuo en programación y aseguramiento de la calidad. Cuenta con conocimientos en C#, C++, JavaScript, Python y TypeScript, aportando en CrediCasa en el diseño de pruebas automatizadas y validación de atributos de calidad. | ![Ilustración de CrediCasa](Resources/tf1/word-a9898766d929.png) |

## 1.2. Solution Profile

### 1.2.1. Nombre del producto

**CrediCasa** es la denominación comercial y técnica de nuestra plataforma digital. El nombre surge de la integración conceptual de dos pilares esenciales: el prefijo "Credi-", que remite tanto al concepto de crédito hipotecario como a su raíz etimológica latina credere (creer, confiar y dar fe), y el sustantivo "-Casa", que simboliza el anhelo patrimonial y habitacional central de las familias peruanas.

### 1.2.2. Antecedentes y problemática

El sector inmobiliario peruano experimenta una paradoja estructural. Por un lado, más de un millón y medio de hogares viven en condiciones de déficit habitacional (Espinoza Benza et al., 2024); el Ministerio de Vivienda, Construcción y Saneamiento (MVCS) estimó ese déficit en 1 584 000 unidades, de las cuales 567 000 corresponden al déficit cuantitativo y 1 017 000 al cualitativo (MVCS, 2020, como se citó en Valdivia Rodríguez, 2021). Por otro, el acceso al crédito hipotecario enfrenta barreras de entrada relevantes: la principal es la calificación como sujeto de crédito (Espinoza Benza et al., 2024), a la que se suman la complejidad de los productos financieros y la desconfianza del usuario frente al sistema bancario.

La Encuesta Nacional de Capacidades Financieras 2022, elaborada por la Superintendencia de Banca, Seguros y AFP (SBS) y CAF, encontró que solo el 13 % de la población peruana tiene un nivel adecuado de educación financiera y que apenas el 21 % de los encuestados pudo calcular correctamente un interés simple (Agencia Andina, 2023). En ese contexto, es previsible que muchos solicitantes de crédito para vivienda tengan dificultades para interpretar las hojas de liquidación y los factores que integran la Tasa de Costo Efectivo Anual (TCEA), y que confundan la Tasa Efectiva Anual (TEA) contractual con el desembolso total periódico. Esta opacidad se agudiza por la incorporación de conceptos como primas de seguro de desgravamen (con tasas fijas o porcentuales sobre saldo insoluto), pólizas multirriesgo obligatorias, comisiones de estructuración y esquemas de amortización con cuotas dobles o cuotas balón diferidas.

Asimismo, las empresas inmobiliarias y promotoras pueden perder prospectos calificados durante el proceso de preventa debido a los extensos tiempos de respuesta y la falta de herramientas inmediatas de precalificación que permitan modelar en tiempo real distintos escenarios financieros adaptados al perfil del comprador (financiamiento en Soles o Dólares, tasas fijas o mixtas, y períodos de gracia total o parcial). La magnitud de esta pérdida se plantea como hipótesis de trabajo y se contrasta con las entrevistas del Capítulo II.

| **Pregunta** | **Respuesta** |
| --- | --- |
| **What (qué)** | La existencia de asimetría informativa, falta de transparencia y lentitud en la simulación, estructuración y evaluación matemática de créditos hipotecarios en el Perú, impidiendo que el comprador visualice el costo real del financiamiento (TCEA, VAN, TIR) y que la empresa inmobiliaria concrete colocaciones de forma ágil y fidedigna. |
| **Why (por qué)** | Debido a la dispersión de la información bancaria, la complejidad de las fórmulas financieras aplicadas (conversiones entre tasas nominales/efectivas con capitalizaciones no estándar, cálculo francés de cuota constante con gracia e inclusión de seguros) y la dependencia de simuladores web bancarios cerrados, desactualizados y con omisión sistemática de gastos colaterales obligatorios. |
| **Who (quién)** | Afecta en primera instancia a las familias y profesionales peruanos con intención de compra de su primer inmueble (deudores), y en segunda instancia a las empresas promotoras, constructoras e inmobiliarias que necesitan cerrar compromisos de venta sustentados en la viabilidad crediticia de sus clientes. |
| **When (cuándo)** | Se suscita durante la etapa crítica de preventa y evaluación crediticia inicial, momento en el cual el comprador explora opciones de inmuebles y requiere definir su estructura de financiamiento a mediano o largo plazo (de 5 a 25 años) sin contar con certezas sobre su carga financiera mensual futura. |
| **Where (dónde)** | El entorno de estudio se focaliza en el mercado inmobiliario de Lima Metropolitana, principal mercado de vivienda nueva del país: según la Cámara Peruana de la Construcción, alrededor del 60 % de las ventas de vivienda nueva se concentra en Lima (Domínguez Domínguez, 2026). Se mantiene una visión de escalabilidad e integración a nivel nacional en las principales urbes del país. |
| **How (cómo)** | A través de una plataforma web y móvil empresarial basada en microservicios que ofrece un motor de cálculo financiero auditable. Este motor modela el plan de pagos por el método francés vencido ordinario a 30 días, calcula indicadores financieros clave de decisión (VAN y TIR del deudor, TCEA oficial), evalúa opciones de configuración multimoneda, regímenes de tasa y períodos de gracia, y provee comparativas directas frente a benchmarks del sistema financiero autorizado. |
| **How much (cuánto)** | A nivel de mercado, la caída de operaciones de preventa por falta de financiamiento viable representa pérdidas comerciales para el sector constructor limeño cuya magnitud no se cuantifica en este informe por falta de una fuente pública verificable. A nivel técnico, el desarrollo e implementación de la arquitectura cloud de CrediCasa proyecta, como estimación propia del equipo, un presupuesto de inversión inicial acotado entre S/. 35,000 y S/. 65,000 para su fase de MVP y despliegue sobre infraestructura serverless y contenedores de alta disponibilidad. |

### 1.2.3. Lean UX Process

#### 1.2.3.1. Lean UX Problem Statement

**Problem Statement 1: Segmento Demandante - Comprador de Vivienda**

El acceso a la primera vivienda en el Perú representa una de las decisiones patrimoniales más trascendentales de un individuo o grupo familiar; no obstante, el proceso de obtención de un crédito hipotecario está marcado por la opacidad en el cálculo de las cuotas y la desinformación en torno al costo total del crédito. Los postulantes a financiamiento habitacional se enfrentan a cronogramas bancarios difíciles de auditar, donde la Tasa de Costo Efectivo Anual (TCEA) real no es transparente desde el inicio y los períodos de gracia (totales o parciales) o cuotas extraordinarias son presentados sin desglosar su impacto matemático en los intereses acumulados.

*¿Cómo podemos diseñar una solución digital intuitiva y rigurosa que permita a los futuros propietarios simular, personalizar y comprender con precisión matemática y transparencia legal el plan de amortización, el costo efectivo real y la viabilidad económica de su crédito hipotecario antes de contraer un compromiso crediticio a largo plazo?*

**Problem Statement 2: Segmento Oferente - Empresas Inmobiliarias y Asesores**

Las empresas promotoras e inmobiliarias peruanas enfrentan una alta tasa de deserción de compradores potenciales durante la etapa de cotización debido a la incapacidad de calcular de forma instantánea y fidedigna planes de financiamiento estructurado adaptados a la capacidad económica real de cada cliente. La necesidad de derivar al comprador a múltiples agentes bancarios para cotizaciones manuales genera fricción operativa, tiempos muertos y pérdida de reservas de compra. La magnitud de esas demoras se plantea como hipótesis por validar; la entrevista INM-01 reporta un caso de 15 días de espera de la respuesta bancaria que terminó en la pérdida de una venta (2.2.2).

*¿Cómo podemos proveer a las inmobiliarias y gestores comerciales de un sistema centralizado de simulación y evaluación hipotecaria multientidad que acelere la pre-calificación crediticia, optimice el cierre de ventas y genere cronogramas normativos en cuestión de minutos?*

#### 1.2.3.2. Lean UX Assumptions

**Business Assumptions**

1.  Lograr una tasa de adopción de más de 1,500 simulaciones mensuales durante los primeros 4 meses de operaciones en Lima Metropolitana.

2.  Alcanzar alianzas con al menos 10 empresas promotoras inmobiliarias para integrar el motor de simulación de CrediCasa en sus salas de venta.

3.  Monetizar la plataforma a través de un modelo SaaS B2B para inmobiliarias (licenciamiento por sala de ventas y gestión de leads pre-calificados) y comisiones de referenciación con entidades financieras aliadas.

4.  Posicionar la marca FidiaCorp como líder tecnológico en soluciones FinTech y PropTech en el ámbito académico y profesional.

**User Assumptions**

**¿Quién es el usuario?:** Individuos y familias con capacidad de ahorro y estabilidad laboral que buscan adquirir una vivienda mediante crédito hipotecario (B2C), así como asesores comerciales y gestores de venta de proyectos inmobiliarios (B2B).

**¿Dónde encaja el producto en su rutina?:** Como una plataforma de autoservicio y asesoría comercial accesible desde dispositivos móviles y navegadores web durante la fase de búsqueda de inmuebles, cotización y negociación de condiciones de crédito.

**¿Cuándo y cómo se utiliza?:** Al momento de evaluar un proyecto inmobiliario específico, cotizar cuotas iniciales y plazos, comparar alternativas de tasa (efectiva vs. nominal con distintas capitalizaciones) o definir la pertinencia de solicitar meses de gracia.

**¿Qué problemas resuelve la solución?:** Elimina la opacidad financiera, evita sobrecostos imprevistos derivados de primas y comisiones ocultas, y automatiza la generación de cronogramas de pagos bajo el método francés vencido con balance a saldo cero verificado matemáticamente.

**¿Qué características son prioritarias?:**

- Gestión de Identidades

- Registro de propietario e inmobiliario

- Consulta de entidades bancarias

- Cálculo de métricas de decisión de inversión

- Generación de cronogramas y ayudas contextuales

**¿Cómo debe comportarse la plataforma?:** La interfaz debe ser limpia, libre de tecnicismos bancarios confusos, con visualizaciones gráficas del flujo de amortización vs. intereses, y con tiempos de respuesta sub-segundo en el cálculo dinámico de cuotas.

#### 1.2.3.3. Lean UX Hypothesis

1.  **H1:** Creemos que proporcionar a los compradores de vivienda una herramienta interactiva de simulación en tiempo real que transparente la TCEA y el cronograma de amortización francés aumentará su confianza y determinación de compra. Sabremos que hemos tenido éxito cuando alcancemos una tasa de conversión superior al 25% entre los usuarios que configuran una simulación completa y aquellos que solicitan la formalización de su expediente de crédito.

2.  **H2:** Creemos que al permitir a los promotores inmobiliarios estructurar planes de financiamiento con tasas nominales/efectivas, cuotas dobles y períodos de gracia total y parcial desde una sola plataforma se reducirán drásticamente los tiempos de cotización. Sabremos que hemos tenido éxito cuando el tiempo de atención y emisión de una propuesta de financiamiento en salas de venta disminuya de 45 minutos a menos de 5 minutos, validado en encuestas de satisfacción técnica de nuestros socios B2B.

3.  **H3:** Creemos que incorporar los indicadores VAN y TIR evaluados estrictamente desde la óptica del deudor permitirá a los usuarios comparar objetivamente las ofertas entre entidades financieras. Sabremos que esto es cierto cuando el 70% de los usuarios recurrentes utilicen la función de comparación multientidad antes de definir la entidad financiera para su solicitud formal.

#### 1.2.3.4. Lean UX Canvas

| **Business Problem**<br>El mercado de financiamiento hipotecario en Lima Metropolitana presenta una severa asimetría informativa y opacidad financiera, en la que solo el 13 % de la población peruana tiene un nivel adecuado de educación financiera (Agencia Andina, 2023); se plantea como hipótesis que una parte relevante de los solicitantes no comprende la composición real de la TCEA, los seguros obligatorios ni el impacto de los períodos de gracia. A su vez, se plantea como hipótesis que las empresas inmobiliarias pierden reservas debido a la lentitud en la evaluación crediticia y a la falta de herramientas ágiles de simulación en salas de venta.<br><br>¿Cómo podríamos facilitar un ecosistema digital confiable y auditable que automatice la simulación financiera hipotecaria multientidad, acelerando la pre-calificación comercial y transparentando el costo efectivo real (TCEA, VAN y TIR) para el deudor? | **Solutions**<br>Desarrollar un motor financiero cloud nativo que compute cronogramas de pago bajo el método francés ordinario vencido (meses de 30 días), soportando cuotas balón y períodos de gracia total o parcial.<br>Implementar un módulo de configuración financiera flexible para operaciones multimoneda (PEN y USD) con conversión de tasas efectivas y nominales según su capitalización.<br>Construir un dashboard interactivo de simulación para compradores que desglose en tiempo real cuotas, primas de seguros y métricas de rentabilidad (VAN y TIR desde la óptica del deudor).<br>Integrar un módulo de gestión de ventas para promotoras e inmobiliarias que permita generar cotizaciones formales, exportar cronogramas normativos en PDF/Excel y contrastar ofertas frente a benchmarks de la SBS. | **Business Outcomes**<br>Alcanzar un volumen superior a las 1,500 simulaciones mensuales completadas durante los primeros 4 meses de despliegue en Lima Metropolitana.<br>Concretar alianzas estratégicas con al menos 10 empresas promotoras e inmobiliarias para integrar CrediCasa en sus salas de venta en el primer semestre.<br>Reducir el tiempo promedio de estructuración y emisión de cotizaciones hipotecarias en sala de ventas de 45 minutos a menos de 5 minutos.<br>Lograr una tasa de conversión igual o mayor al 25% entre usuarios que configuran una simulación completa y aquellos que inician su pre-calificación formal. |
| --- | --- | --- |
| **Users**<br>**Empresas inmobiliarias y promotores de vivienda en Lima (B2B):** Jefes de venta y asesores comerciales que necesitan pre-calificar clientes y emitir cotizaciones financieras fidedignas al instante.<br>**Compradores de vivienda y deudores hipotecarios (B2C):** Familias y profesionales bancarizados que buscan certidumbre sobre el desembolso mensual, tasas reales y costos colaterales de su financiamiento patrimonial. | **User Outcomes & Benefits**<br>**Inmobiliarias:** Reducción de la tasa de cancelación de reservas, cierre ágil de preventas y asesoría comercial respaldada en cálculos financieros exactos y normativos.<br>**Compradores:** Claridad absoluta del costo total de la deuda (TCEA), mitigación del sobreendeudamiento y visualización de la evolución real del saldo insoluto con balances a cero.<br>**Ambos:** Eliminación de fricciones comerciales y asimetrías de información mediante cotizaciones estandarizadas y verificables frente al sistema bancario. |  |
| **Hypotheses**<br>Creemos que la plataforma CrediCasa incrementará la colocación de viviendas y la certidumbre del deudor al transparentar el cronograma francés, la TCEA real y los indicadores VAN/TIR mediante un motor analítico en tiempo real.<br><br>Sabremos que esto es cierto cuando al menos el 70% de los usuarios recurrentes comparen ofertas financieras en la plataforma y se registre una conversión superior al 25% de simulaciones hacia solicitudes crediticias formalizadas en las salas de venta aliadas. | **What's the most important thing we need to learn first?**<br>Validar si los compradores comprenden la diferencia e impacto económico entre una tasa nominal/efectiva y la TCEA con seguros de desgravamen incluidos.<br>Comprobar si los asesores inmobiliarios están dispuestos a sustituir sus plantillas locales en Excel por una solución web integrada para atender al cliente en sala.<br>Determinar qué indicadores de decisión (cuota mensual, TCEA o VAN/TIR) resultan más determinantes para que el usuario elija una entidad financiera. | **What's the least amount of work we need to do to learn the next most important thing?**<br>Desplegar un MVP funcional del simulador con el motor de cálculo francés, opciones de gracia total/parcial y desglose de TCEA conforme a la SBS.<br>Realizar pruebas piloto de usabilidad y cotización en vivo con 10 compradores potenciales y 5 asesores de proyectos inmobiliarios en Lima.<br>Auditar la concordancia matemática entre los cronogramas generados por la plataforma y liquidaciones bancarias reales para garantizar error cero. |

## 1.3. Segmentos objetivo

La propuesta de valor de FidiaCorp mediante el ecosistema CrediCasa se estructura bajo un modelo de mercado bilateral (two-sided market) dentro del sector inmobiliario y financiero de Lima Metropolitana. Este modelo articula a dos segmentos interdependientes cuyas operaciones son armonizadas mediante servicios cloud nativos y aplicaciones digitales:

**Segmento 1: Compradores de Inmuebles Residenciales y Deudores Hipotecarios**

**Definición y Perfil Demográfico**

Este segmento está constituido por hombres y mujeres de 25 a 48 años de edad, pertenecientes a los niveles socioeconómicos A, B y C de Lima Metropolitana. Se trata de profesionales dependientes o independientes con ingresos mensuales formales demostrables superiores a los S/. 3,500 (individual o mancomunado), que se encuentran en la búsqueda activa de adquisición de su primer departamento o casa para vivienda familiar. Poseen alta bancarización, mantienen cuentas de ahorro o tarjetas de crédito y utilizan de forma cotidiana aplicaciones móviles bancarias, canales digitales y plataformas web.

**Sustento Estadístico y Problemática del Dominio**

La adquisición de un inmueble representa el pasivo financiero más prolongado y demandante para una persona o núcleo familiar (plazos promedio de 15 a 25 años). Pese a contar con educación superior o técnica, el comprador promedio presenta importantes vacíos de educación financiera en materia crediticia. La Encuesta Nacional de Capacidades Financieras 2022 de la SBS y CAF ofrece una referencia de esa brecha (Agencia Andina, 2023):

- Solo el 13 % de la población tiene un nivel adecuado de educación financiera, el 46 % alcanza un nivel medio y el 41 % carece de ella; además, solo el 21 % pudo calcular un interés simple, operación previa a distinguir una Tasa Efectiva Anual (TEA) de una Tasa de Costo Efectivo Anual (TCEA).

- El seguro de desgravamen y los seguros contra todo riesgo del inmueble modifican la cuota mensual y el costo total del crédito; además, en 2025 se actualizaron las reglas de contratación del seguro de desgravamen (Superintendencia de Banca, Seguros y Administradoras Privadas de Fondos de Pensiones \[SBS\], 2025), lo que añade una variable más que el comprador debe comparar.

- Evaluar si un período de gracia parcial o total resulta financieramente conveniente a largo plazo, o si representa una capitalización onerosa de intereses sobre el saldo adeudado, exige cálculos que superan el nivel de educación financiera descrito.

- Como hipótesis a validar en las entrevistas del Capítulo II, se plantea la frustración por la discrepancia entre los simuladores bancarios genéricos de internet y la hoja de liquidación final entregada por los funcionarios bancarios al momento del cierre contractual.

**Articulación con la Solución CrediCasa**

CrediCasa entrega al comprador de vivienda una plataforma transparente, auditable e interactiva. El usuario no solo simula su cuota bajo el método francés tradicional en soles o dólares, sino que comprende la arquitectura de su deuda: visualiza la evolución del saldo insoluto, experimenta el efecto de capitalizaciones de tasas nominales a efectivas, proyecta periodos de gracia y analiza de manera comprensible el Valor Actual Neto (VAN) y la Tasa Interna de Retorno (TIR) de su financiamiento desde su propia perspectiva como deudor. Adicionalmente, cuenta con tooltips y asistentes contextuales en cada campo financiero, mitigando la brecha de conocimiento y empoderando al ciudadano en la negociación de su crédito hipotecario.

**Fuentes de referencia:**

- Agencia Andina. (2023, 20 de marzo). SBS: 46% de población cuenta con nivel medio de educación financiera. https://andina.pe/agencia/noticia-sbs-46-poblacion-cuenta-nivel-medio-educacion-financiera-933465.aspx

- Superintendencia de Banca, Seguros y Administradoras Privadas de Fondos de Pensiones. (2025, 12 de marzo). Resolución SBS N.° 00890-2025: Modifica los Reglamentos de Gestión de Conducta de Mercado del Sistema Financiero y del Sistema de Seguros en materia de seguro de desgravamen. Diario Oficial El Peruano. https://busquedas.elperuano.pe/dispositivo/NL/2378225-1

**Segmento 2: Empresas Inmobiliarias y Promotoras de Vivienda**

**Definición y Perfil Demográfico**

Este segmento comprende a empresas medianas y grandes dedicadas al desarrollo inmobiliario, construcción y comercialización de proyectos de vivienda multifamiliar en distritos de Lima Top y Lima Moderna (Miraflores, San Isidro, Surco, Jesús María, Magdalena, Lince y San Miguel). El perfil del usuario operativo corresponde a jefes de ventas, ejecutivos comerciales y asesores inmobiliarios de entre 26 y 52 años, orientados al cumplimiento de metas de colocación mensual, habituados al uso de CRMs de ventas pero limitados tecnológicamente al manejo de hojas de cálculo aisladas para confeccionar cotizaciones crediticias preliminares.

**Sustento Estadístico y Problemática del Dominio**

El mercado de vivienda nueva en Lima Metropolitana se encuentra impulsado en buena medida por el financiamiento hipotecario y los programas del Fondo MIVIVIENDA. Según la Cámara Peruana de la Construcción (CAPECO), la venta de viviendas en Lima Metropolitana creció 23.3 % en 2024, impulsada por la vivienda social, y el segmento Mivivienda lideró con un alza de 31.0 % (Agencia Andina, 2025); en diciembre de 2025, las operaciones del Fondo Mivivienda aumentaron 24.2 % frente al mismo mes de 2024 (Domínguez Domínguez, 2026). Del lado de la oferta crediticia, cuatro bancos concentran más del 90 % de las colocaciones de la banca comercial en este rubro, y la principal barrera de acceso al Nuevo Crédito MIVIVIENDA es la calificación como sujeto de crédito (Espinoza Benza et al., 2024). Por ello, los desarrolladores inmobiliarios dependen de que la evaluación crediticia de sus clientes avance a tiempo, y el embudo de conversión de sus salas de venta enfrenta las siguientes fricciones:

- Parte de las intenciones de reserva puede cancelarse en las primeras semanas cuando la calificación crediticia del cliente no se obtiene oportunamente; este efecto se plantea como hipótesis a validar con las entrevistas del Capítulo II.

- Los asesores comerciales carecen de herramientas para simular estructuras complejas requeridas por el cliente (como financiamientos con períodos de gracia o amortización extraordinaria) en el momento exacto de la visita, perdiendo el impulso de compra.

- Existe desconexión entre la lista de precios y cotizaciones de la promotora y las políticas de evaluación de las entidades financieras de crédito hipotecario.

**Articulación con la Solución CrediCasa**

CrediCasa proporciona a este segmento un módulo especializado de gestión comercial que permite a los asesores inmobiliarios simular planes de crédito personalizados en presencia del cliente en menos de tres minutos. Al estar configurado con parámetros financieros vigentes (normativa SBS, tipos de tasa, seguros obligatorios y opciones de gracia total/parcial), el asesor emite cotizaciones verificables con cálculo de TCEA y cuota final exacta, permitiendo formalizar pre-calificaciones y reservas comerciales de manera inmediata y reduciendo la tasa de deserción en preventa.

**Fuentes de referencia:**

- Agencia Andina. (2025, 8 de marzo). Sector construcción arranca el 2025 con crecimiento de 17.9%. https://andina.pe/agencia/noticia-sector-construccion-arranca-2025-crecimiento-179-1021545.aspx

- Domínguez Domínguez, S. (2026, 9 de febrero). Guido Valdivia: Sector construcción seguirá en expansión este año y crecería 3% \[Entrevista\]. El Peruano. https://www.elperuano.pe/noticia/288847-guido-valdivia-sector-construccion-seguira-en-expansion-este-ano-y-creceria-3-entrevista

- Espinoza Benza, Á., Rossbach, A., Silva, P., Lew, S., Márquez, J., Tórcida, I., Ruiz, A., Ruiz, F. de J., Porcuna, Á., Ceballos, F., & Amico, C. (2024). Cadena de valor de la vivienda en Perú: Diagnóstico sectorial y estrategias para mejorar el acceso a una vivienda adecuada (Nota Técnica N.° IDB-TN-02729). Banco Interamericano de Desarrollo. https://publications.iadb.org/publications/spanish/document/Cadena-de-Valor-de-la-Vivienda-en-Peru-diagnostico-sectorial-y-estrategias-para-mejorar-el-acceso-a-la-vivienda-adecuada.pdf

# Capítulo II: Requirements Elicitation & Analysis

Este capítulo desarrolla el análisis de necesidades de CrediCasa, producto de FidiaCorp, a partir de la problemática y las hipótesis del capítulo I. Comprende el análisis competitivo, el diseño de entrevistas y la identificación de necesidades de los usuarios en el proceso de simulación y cotización de créditos hipotecarios.

Se consideran dos segmentos objetivo: **Comprador**, personas que buscan financiar una vivienda en Lima Metropolitana, e **Inmobiliaria/Banca**, asesores inmobiliarios, responsables comerciales y ejecutivos hipotecarios. Dentro del segundo segmento se distinguen responsabilidades: la inmobiliaria prepara propuestas y acompaña la venta; la banca evalúa y decide sobre el otorgamiento del crédito.

**Estado de la investigación: el análisis competitivo utiliza fuentes públicas consultadas el 10 de septiembre de 2026. Se incorporan dos registros de entrevistas con enlaces a sus grabaciones; el reclutamiento restante y la validación de los modelos continúan pendientes. Las personas y mapas mantienen su condición preliminar. Los porcentajes del capítulo I no representan resultados obtenidos por esta muestra.**

## 2.1. Competidores

CrediCasa participa en el espacio de simulación, comparación y preparación de propuestas hipotecarias. Se identifican tres alternativas relevantes:

- **Comparabien:** competidor directo en comparación de financiamiento. Su formulario hipotecario permite indicar moneda, valor del inmueble, inicial, plazo e ingresos, y presenta un recorrido de comparación, elección y solicitud. [<u>Fuente: Comparabien</u>](https://comparabien.com.pe/creditos-hipotecarios).

- **BCP:** competidor indirecto mediante la simulación de sus propios productos. Su herramienta permite variar inicial, plazo y tipo de cuota; señala que los resultados son referenciales y que el crédito está sujeto a evaluación. [<u>Fuente: simulador hipotecario BCP</u>](https://www.viabcp.com/creditos/bmo-credito-hipotecario/simulador-credito-hipotecario).

- **BBVA Perú:** competidor indirecto mediante su oferta y simulación hipotecaria. Publica un flujo de estimación y contacto con ejecutivos, así como opciones de cuotas dobles y períodos de gracia según las condiciones del producto. [<u>Fuente: Hipotecario BBVA</u>](https://www.bbva.pe/personas/productos/prestamos/credito-hipotecario/hipotecario-bbva.html).

Las hojas de cálculo y la coordinación por correo o mensajería se consideran sustitutos operativos planteados en el capítulo I. Su uso efectivo y sus limitaciones se contrastarán en entrevistas.

### 2.1.1. Análisis competitivo

El análisis busca identificar oportunidades para combinar comprensión del financiamiento y continuidad del trabajo comercial. Las capacidades de CrediCasa son propuestas. Las limitaciones de los competidores describen el alcance observado en sus páginas públicas, no una auditoría de sus sistemas internos.

<table>
<thead>
<tr>
<th colspan="5"><strong>Competitive Analysis Landscape</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2"><strong>¿Por qué llevar a cabo este análisis?</strong></td>
<td colspan="3">Este análisis permite contrastar las capacidades, canales, modelos de acceso y brechas de las principales alternativas digitales de simulación y comparación hipotecaria en el Perú (Comparabien, BCP y BBVA Perú; Banco BBVA Perú, s.f.; Banco de Crédito del Perú, s.f.; Comparabien, s.f.), a fin de identificar oportunidades diferenciadoras para articular transparencia financiera (TCEA, VAN y TIR) con continuidad comercial B2B en CrediCasa.</td>
</tr>
<tr>
<td><strong>Dimensión</strong></td>
<td><strong>CrediCasa — propuesta</strong></td>
<td><strong>Comparabien</strong></td>
<td><strong>BCP</strong></td>
<td><strong>BBVA Perú</strong></td>
</tr>
<tr>
<td>Perfil</td>
<td>Plataforma de simulación y estructuración hipotecaria.</td>
<td>Comparador de productos financieros.</td>
<td>Entidad financiera con simulación propia.</td>
<td>Entidad financiera con simulación y asesoría propias.</td>
</tr>
<tr>
<td>Mercado objetivo</td>
<td>Comprador e Inmobiliaria/Banca.</td>
<td>Personas que comparan alternativas de crédito.</td>
<td>Personas interesadas en financiamiento BCP.</td>
<td>Personas interesadas en financiamiento BBVA.</td>
</tr>
<tr>
<td>Productos y servicios</td>
<td>Escenarios, cronogramas, indicadores y cotizaciones versionadas.</td>
<td>Comparación, selección y solicitud.</td>
<td>Estimación hipotecaria y acceso a solicitud.</td>
<td>Estimación y contacto comercial.</td>
</tr>
<tr>
<td>Ventaja relevante</td>
<td>Integración propuesta entre explicación financiera y preparación comercial.</td>
<td>Consulta de alternativas desde un mismo formulario.</td>
<td>Configuración de inicial, plazo y cuota simple o doble.</td>
<td>Opciones de pago y acompañamiento comercial.</td>
</tr>
<tr>
<td>Estrategias de marketing y canales</td>
<td>Web y móvil propuestas; demostraciones y pilotos en salas de venta.</td>
<td>Comparador web con llamadas a solicitar productos.</td>
<td>Web con simulador y solicitud.</td>
<td>Web con simulación y contacto con ejecutivos.</td>
</tr>
<tr>
<td>Precios y costos</td>
<td>SaaS B2B y referenciación planteados en el capítulo I; tarifas por validar.</td>
<td>Formulario público; no se infiere su modelo comercial completo.</td>
<td>Canal público asociado a contratación bancaria.</td>
<td>Canal público asociado a contratación bancaria.</td>
</tr>
<tr>
<td>Debilidad o límite observado</td>
<td>Prototipo académico validado en entorno técnico, aún sin adopción comercial ni integración con APIs bancarias productivas.</td>
<td>La página revisada no permite confirmar un flujo B2B de cotizaciones versionadas.</td>
<td>El recorrido revisado corresponde a productos de la propia entidad.</td>
<td>El recorrido revisado corresponde a productos de la propia entidad.</td>
</tr>
<tr>
<td>Oportunidad para CrediCasa</td>
<td>Unificar escenarios, explicación y seguimiento.</td>
<td>Explorar mayor detalle y continuidad del trabajo del asesor.</td>
<td>Comparar escenarios de distintas entidades con supuestos explícitos.</td>
<td>Vincular opciones de pago con explicación de efectos y versiones.</td>
</tr>
</tbody>
</table>

Las descripciones de las alternativas se sustentan en las fuentes enlazadas en 2.1. Las oportunidades son interpretaciones del equipo; la ausencia de una función en una página no demuestra su inexistencia en el producto.

**Análisis SWOT de CrediCasa y competidores**

| **Componente SWOT** | **CrediCasa (FidiaCorp)** | **Comparabien** | **BCP** | **BBVA Perú** |
| --- | --- | --- | --- | --- |
| **Fortalezas** | Especialización hipotecaria, cálculo determinista explicable (TEA/TNA, TCEA, VAN, TIR), versionado inmutable y atención a comprador y asesor. | Alto reconocimiento como comparador web, tráfico orgánico consolidado y formulario rápido multientidad. | Líder en participación de mercado hipotecario peruano, alta confianza de marca y vínculo directo con evaluación crediticia. | Sólida oferta hipotecaria, opciones flexibles de pago (cuotas dobles y gracia) y red amplia de ejecutivos comerciales. |
| **Debilidades** | Marca nueva, recursos acotados, dependencia de parámetros referenciales y ausencia actual de despliegue productivo con bancos reales. | Orientado a generación de leads B2C; no evidencia en su portal público un flujo B2B de cotizaciones versionadas ni exportación de cronogramas auditables. | Simulador limitado exclusivamente a productos propios y con resultados referenciales sin comparación multientidad. | Simulador restringido al portafolio propio del banco; no facilita comparar condiciones equivalentes frente a otras entidades. |
| **Oportunidades** | Demanda de transparencia financiera bajo lineamientos SBS, digitalización de salas de venta inmobiliarias y comparación estandarizada de escenarios. | Incorporar mayor desglose financiero y herramientas de seguimiento para intermediarios inmobiliarios. | Integrar simuladores más transparentes y APIs abiertas con portales PropTech e inmobiliarias aliadas. | Profundizar herramientas interactivas de educación financiera y precalificación digital en tiempo real. |
| **Amenazas** | Evolución de simuladores bancarios, cambios normativos de la SBS y resistencia inicial de asesores a sustituir hojas de cálculo locales. | Competencia de fintechs especializadas, comparadores de bancos y cambios en costos de adquisición de leads. | Entrada de soluciones fintech/proptech independientes que reduzcan la asimetría informativa en la elección del banco. | Alta competencia por tasas hipotecarias y mayor exigencia regulatoria en conducta de mercado y transparencia. |

### 2.1.2. Estrategias y tácticas frente a competidores

| **Estrategia** | **Tácticas propuestas** |
| --- | --- |
| Facilitar la comprensión | Desglosar capital, intereses, seguros y gastos; incorporar ayudas y gráficos de saldo. |
| Comparar escenarios equivalentes | Mostrar monto, moneda, plazo, fecha y fuente; señalar diferencias de supuestos. |
| Agilizar la cotización | Reutilizar datos del inmueble y generar propuestas exportables y versionadas. |
| Construir confianza | Conservar entradas y reglas; contrastar cronogramas con casos de referencia. |
| Facilitar la adopción | Realizar pilotos y recoger necesidades diferenciadas de inmobiliaria y banca. |

El énfasis en explicar el costo se sustenta en la orientación de la SBS: la TCEA incorpora intereses, comisiones y gastos y se distingue de la tasa de interés. [<u>Fuente: SBS, Aprende sobre créditos</u>](https://www.sbs.gob.pe/usuarios/aprende-con-la-sbs/aprende-sobre-creditos).

## 2.2. Entrevistas

### 2.2.1. Diseño de entrevistas

**Objetivo general:** comprender cómo ambos segmentos buscan, elaboran, comparan y explican propuestas hipotecarias, identificando obstáculos y criterios de decisión antes de validar CrediCasa.

Se realizarán entrevistas semiestructuradas de 30 a 40 minutos, presenciales o virtuales, mediante selección intencional. La guía exige de tres a cinco entrevistas por segmento. Se planifican tres compradores (COM-01 a COM-03) y tres profesionales de Inmobiliaria/Banca (INM-01 a INM-03): dos asesores o responsables inmobiliarios y un ejecutivo hipotecario. Esta distribución profesional es una propuesta de reclutamiento; Daniel representa al asesor inmobiliario y las respuestas de banca se analizarán por separado. La muestra es exploratoria y no representa estadísticamente al mercado.

| **Segmento** | **Criterios de selección** | **Variación buscada** | **Objetivo específico** |
| --- | --- | --- | --- |
| Comprador | Mayor de edad, vinculado a Lima Metropolitana, buscando financiamiento o con una cotización hipotecaria solicitada en los últimos doce meses. | Etapa de compra, trabajo dependiente o independiente y familiaridad financiera. | Identificar dudas, información necesaria y criterios de comparación. |
| Inmobiliaria/Banca | Profesional que cotiza, asesora o evalúa créditos hipotecarios en Lima Metropolitana, con al menos seis meses en estas tareas. | Inmobiliarias y bancos; responsabilidades comerciales y de evaluación. | Reconstruir procesos, controles y traspasos de información. |

**Procedimiento**

1.  Explicar el propósito académico y solicitar consentimiento para participar, grabar y compartir la evidencia en YouTube para la entrega. Si no se autoriza, la conversación solo podrá utilizarse como exploración con permiso; no cubrirá el requisito de entrevista registrada en video.

2.  Registrar código, nombres, apellidos, edad, distrito, segmento, rol y contexto de experiencia, con autorización para incluirlos en el informe. No solicitar claves ni copias de documentos identificatorios.

3.  Preguntar primero por una experiencia reciente sin presentar la solución, para reducir respuestas inducidas.

4.  Presentar después el concepto o prototipo y observar una tarea breve. Separar opiniones de comportamientos observados.

5.  Cerrar con prioridades y dudas. Conservar evidencias anonimizadas con acceso controlado y publicar solo extractos autorizados.

**Guion de conducción**

| **Momento** | **Duración orientativa** | **Intervención del entrevistador** |
| --- | --- | --- |
| Apertura y consentimiento | 3 minutos | «Somos estudiantes y buscamos comprender cómo se comparan o preparan propuestas hipotecarias. ¿Nos autorizas a grabar y compartir la entrevista como evidencia académica en YouTube?» Explicar previamente qué datos y fragmentos se incluirán. |
| Contexto personal o profesional | 5 minutos | Recoger la ficha de contexto y la experiencia reciente que se reconstruirá. |
| Experiencia real | 15–20 minutos | Seguir las preguntas del segmento y profundizar en ejemplos, herramientas, dificultades y decisiones. |
| Concepto y tarea exploratoria | 5–8 minutos | Presentar CrediCasa después de explorar el problema. Usar material ficticio preparado por el equipo y registrar las reacciones espontáneas. |
| Cierre | 2–4 minutos | «¿Qué dificultad sería más importante resolver? ¿Qué no te preguntamos y deberíamos conocer?» Confirmar qué evidencia se puede compartir. |

El guion organiza las preguntas del entrevistador. Cada participante responderá desde su experiencia; los ensayos internos y las tareas con datos ficticios se identificarán como tales y se separarán de las entrevistas de investigación.

**Ficha de contexto y preguntas complementarias para ambos segmentos**

- ¿Qué edad tienes, en qué distrito resides y a qué te dedicas? ¿Cómo describirías tu experiencia con créditos hipotecarios?

- Si deseas compartirlo: ¿con qué género te identificas, cuál es tu estado civil y con quiénes tomas decisiones de vivienda o de presupuesto familiar?

- ¿Qué dispositivos y canales digitales utilizas para buscar, guardar y compartir información financiera?

- ¿Qué herramientas o marcas consultas habitualmente y por qué? ¿Qué personas o fuentes influyen en tus decisiones?

- ¿Cómo prefieres evaluar una alternativa: revisar detalles por tu cuenta, conversar con alguien o combinar ambas opciones? Cuéntanos un ejemplo.

- Para profesionales: ¿cuánto tiempo llevas en tu rol y qué partes de una cotización dependen de ti o de otra persona?

Se registrará «prefiere no responder» cuando corresponda, sin completar datos por suposición. Como repreguntas neutrales se usarán «¿qué ocurrió después?», «¿puedes dar un ejemplo reciente?», «¿cómo lo resolviste?» y «¿qué información te faltó?».

**Preguntas para Comprador**

1.  Cuéntanos cómo fue la última vez que buscaste financiamiento para una vivienda. ¿En qué etapa estás?

2.  ¿Cómo determinaste la cuota inicial y el pago mensual que podrías asumir?

3.  ¿Qué bancos, simuladores u otras herramientas consultaste y qué hiciste con sus resultados?

4.  ¿Qué información comparaste entre propuestas? ¿Qué datos te faltaron?

5.  ¿Cómo interpretaste la tasa y la cuota recibidas? ¿Qué entendiste por TEA y TCEA?

6.  ¿Qué conceptos adicionales aparecieron y cuáles necesitaste que te explicaran?

7.  ¿Recibiste opciones con cuotas dobles, balón o gracia? ¿Cómo las evaluaste?

8.  ¿Encontraste diferencias entre una simulación y una propuesta posterior? ¿Cómo las aclaraste?

9.  ¿Cómo guardaste o compartiste alternativas con quienes participan en tu decisión?

10. ¿Qué te hizo avanzar, detenerte o descartar una oferta? Describe un caso.

11. ¿Qué respaldo necesitarías para confiar en un simulador independiente?

12. Tras revisar CrediCasa, ¿qué parte te resultaría útil y cuál no usarías? ¿Por qué?

**Tarea exploratoria del Comprador:** presentar dos propuestas ficticias con igual moneda, monto y plazo, pero distintos intereses y gastos. Pedir que explique qué pagaría, qué incluye cada alternativa y qué consultaría antes de decidir. Registrar dudas y ayuda requerida.

**Preguntas para Inmobiliaria/Banca**

1.  ¿Cuál es su rol y en qué etapas de la operación participa?

2.  Describa la última cotización que preparó o revisó, desde la solicitud hasta la entrega.

3.  ¿Qué datos recibe del comprador y del inmueble? ¿Cuáles suelen faltar?

4.  ¿Qué herramientas utiliza y dónde vuelve a ingresar la misma información?

5.  ¿De dónde obtiene tasas, seguros y condiciones? ¿Cómo comprueba su vigencia?

6.  ¿Cómo maneja monedas distintas, gracia o pagos extraordinarios?

7.  ¿Qué revisa antes de entregar una propuesta y quién valida el resultado?

8.  ¿Qué dudas repiten los compradores y cómo las explica?

9.  ¿En qué etapas se producen esperas o correcciones? Describa un caso reciente.

10. ¿Cómo comunica la diferencia entre simulación, cotización y aprobación crediticia?

11. ¿Cómo conserva versiones, identifica responsables y comparte información con la otra organización?

12. ¿Qué requisitos de acceso, exportación o integración necesita para adoptar una herramienta?

13. ¿Qué condiciones justificarían contratar CrediCasa y quién tomaría esa decisión?

14. Tras revisar el concepto, ¿qué parte no encaja con su trabajo?

**Repreguntas por rol:** consultar a la inmobiliaria cómo vincula la propuesta con el inmueble y la reserva; a la banca, qué información necesita para evaluar y qué condiciones solo puede confirmar dentro de su proceso autorizado.

**Tarea exploratoria de Inmobiliaria/Banca:** entregar datos ficticios de un inmueble y un comprador, solicitar una propuesta y luego cambiar el plazo. Observar preparación, comprobación, explicación y conservación de ambas versiones. Comparar con el proceso habitual cuando pueda demostrarse sin revelar datos de clientes.

### 2.2.2. Registro de entrevistas

El registro reúne las fichas de Carlos y Wen con enlaces de video. Su incorporación no cubre todavía la muestra prevista de tres participantes por segmento ni acredita una entrevista con un ejecutivo bancario. La revisión de consentimientos, fechas, marcas de tiempo y la codificación completa se consolida con las grabaciones.

| **Códigos previstos** | **Segmento y rol** | **Sesiones** | **Estado** | **Evidencia** |
| --- | --- | --- | --- | --- |
| COM-01 | Comprador | 1 | Registro descrito | Ficha y enlace de Carlos. |
| COM-02 | Comprador | 1 prevista | Pendiente de ejecución | Sin ficha desarrollada en este corte. |
| COM-03 | Comprador | 1 prevista | Pendiente de ejecución | Sin ficha desarrollada en este corte. |
| INM-01 | Inmobiliaria/Banca — asesor inmobiliario | 1 | Registro descrito | Ficha y enlace de Wen. |
| INM-02 | Inmobiliaria/Banca | 1 prevista | Pendiente de ejecución | Sin ficha desarrollada en este corte. |
| INM-03 | Inmobiliaria/Banca — ejecutivo hipotecario | 1 prevista | Pendiente | Sin ficha desarrollada en este corte. |

Por sesión se registrarán código, nombres y apellidos autorizados, edad, distrito, fecha, entrevistador, duración, rol, consentimiento, captura de un cuadro del video, URL de YouTube y tiempo de inicio de la entrevista. También se redactará un resumen descriptivo de las principales respuestas y se conservarán marcas de tiempo para cada hallazgo. Los datos de contacto se mantendrán separados del informe público.

**Entrevistado \#1 – segmento 1**

- **Sexo:** Masculino

- **Edad:** 30 años

- **Distrito en el que vive:** San Borja

- **Ocupación:** Arquitecto

- **Link:** [<u>https://youtu.be/dxpYHIc_uVc</u>](https://youtu.be/dxpYHIc_uVc)

**Resumen:**

Carlos, arquitecto de 30 años residente en San Borja, compartió su experiencia durante la búsqueda de su primer crédito hipotecario para financiar un departamento en planos. Carlos señaló que el proceso resultó pesado y confuso debido a la falta de transparencia bancaria, las letras pequeñas y cargos imprevistos como los seguros de desgravamen y del inmueble. Aunque él define de forma autónoma el diseño y la ubicación por su profesión, consulta el presupuesto con su familia, fijando como meta dar un 20% de cuota inicial y no comprometer más del 30% de sus ingresos mensuales. Para evaluar opciones, utilizó simuladores web (BCP y Scotiabank) y armó comparativas en Excel; sin embargo, experimentó frustración al ver que la cuota real en agencia se elevó notablemente frente a la simulación inicial por su perfil de riesgo. Además, descartó ofertas con cuotas dobles o condiciones atadas a otros productos financieros debido a la variabilidad de sus ingresos por proyectos. Finalmente, Carlos destacó que para confiar en un simulador independiente este debería estar respaldado por la SBS y presentar desgloses gráficos precisos del destino del dinero mes a mes.

**Entrevistado \#2 – segmento 2**

- **Sexo:** Femenino

- **Edad: no consignada por inconsistencia entre las fichas disponibles.**

- **Distrito en el que vive:** Miraflores

- **Ocupación:** Arquitecta experta / Jefa de Proyectos y Ventas Inmobiliarias

- **Link: [<u>https://youtu.be/THMsHq\_-tks</u>](https://youtu.be/THMsHq_-tks)**

**Resumen:**

Wen, arquitecta residente en Miraflores y actual Jefa de Proyectos y Ventas, compartió su experiencia diaria gestionando créditos hipotecarios desde la perspectiva comercial inmobiliaria. Señaló que su mayor frustración es la lentitud en la evaluación de los bancos, mencionando un caso reciente donde perdió una venta asegurada por una demora de 15 días en la respuesta del analista. Su flujo de trabajo actual presenta serias deficiencias operativas, ya que implica un "triple trabajo" manual: ingresar datos del cliente en el CRM, luego en hojas de Excel desactualizadas para simular cuotas con o sin periodos de gracia, y finalmente en los formularios del banco. Además, lidia constantemente con clientes que omiten sus verdaderas deudas y se molestan cuando la cuota final del banco es superior a la simulada debido a seguros y tasas de riesgo no contemplados. Wen destacó que, para adoptar y sustentar la contratación de una plataforma como CrediCasa ante su gerencia, la herramienta debe integrarse directamente con los bancos para eliminar el reingreso de datos, generar PDFs formales con el logo de su constructora y, sobre todo, garantizar que sus cálculos estén 100% sincronizados con la SBS para no poner en riesgo la reputación de la inmobiliaria por ofrecer tasas erróneas.

El registro disponible comprende dos entrevistas con enlaces de video. Las sesiones COM-02, COM-03, INM-02 e INM-03 y las marcas de tiempo y capturas de las entrevistas no están incorporadas en esta versión.

### 2.2.3. Análisis de entrevistas

Se aplicará codificación temática y agrupación por afinidad sobre notas y transcripciones. Cada hallazgo tendrá evidencia identificable, distinguirá declaraciones de conductas observadas e incluirá casos contradictorios. La recurrencia se expresará como número de participantes y porcentaje sobre el total de respuestas válidas del segmento para esa pregunta: porcentaje = participantes con la característica / participantes con respuesta válida × 100. Se indicarán las no respuestas y, dentro de Inmobiliaria/Banca, los resultados por rol. Los porcentajes describirán únicamente la muestra entrevistada, sin extrapolar al mercado.

**Comprador — hipótesis por contrastar**

| **ID** | **Hipótesis del capítulo I** | **Evidencia buscada** | **Necesidad candidata** |
| --- | --- | --- | --- |
| HC-01 | La cuota aislada no permite comprender todos los pagos. | Interpretación espontánea y dudas sobre componentes. | Desglose comprensible de cuota, seguros y gastos. |
| HC-02 | Comparar ofertas exige reconstruir datos de varias fuentes. | Pasos y documentos de una comparación reciente. | Escenarios guardados con supuestos visibles. |
| HC-03 | El efecto de gracia y pagos extraordinarios es difícil de anticipar. | Explicación del cronograma antes y después de modificar condiciones. | Visualizar cambios en pagos, saldo y costo. |

**Inmobiliaria/Banca — hipótesis por contrastar**

| **ID** | **Hipótesis del capítulo I** | **Evidencia buscada** | **Necesidad candidata** |
| --- | --- | --- | --- |
| HI-01 | Reingresar información retrasa cotizaciones. | Secuencia, repeticiones y tiempos por rol. | Reutilizar datos y reducir pasos manuales. |
| HI-02 | Identificar condiciones y versiones facilita revisar propuestas. | Procedimiento de actualización y resolución de discrepancias. | Registrar fuente, fecha, parámetros y responsable. |
| HI-03 | El traspaso entre inmobiliaria y banca pierde contexto. | Casos de derivación y solicitudes de corrección. | Compartir una propuesta identificable con estado claro. |

**Síntesis cruzada preliminar:** ambos segmentos necesitan comprender la misma propuesta. El Comprador prioriza sus compromisos de pago; Inmobiliaria/Banca necesita preparar, revisar y explicar la información. Esta interpretación orienta el diseño y todavía no constituye un hallazgo de campo. Los resultados de asesores inmobiliarios y ejecutivos bancarios se conservarán diferenciados dentro del segmento.

**Análisis preliminar (n = 1 por segmento).** Las dos entrevistas registradas en 2.2.2 permiten un primer contraste de las hipótesis a partir de sus resúmenes. Como todavía no se dispone de marcas de tiempo ni transcripciones, la evidencia se cita como resumen de la ficha y no como cita literal. Cada recurrencia se expresa sobre un participante por segmento (1/1) y no es generalizable hasta completar las seis entrevistas previstas (COM-01 a COM-03 e INM-01 a INM-03).

**Comprador (COM-01, Carlos):**

• HC-01, consistente (1/1): COM-01 describe cargos imprevistos (seguros de desgravamen y del inmueble) y una cuota real en agencia mayor que la simulada; la cuota aislada no le permitió anticipar el pago final.

• HC-02, consistente (1/1): para comparar utilizó los simuladores web de BCP y Scotiabank y armó comparativas en Excel, es decir, reconstruyó datos de varias fuentes.

• HC-03, sin evidencia directa (0/1): COM-01 descartó ofertas con cuotas dobles por la variabilidad de sus ingresos, pero su resumen no aborda la gracia ni los pagos extraordinarios; la hipótesis queda abierta.

• Confianza: COM-01 condiciona su confianza en un simulador independiente al respaldo de la SBS y a desgloses gráficos mes a mes, lo que refuerza la necesidad candidata de HC-01.

**Inmobiliaria/Banca (INM-01, Wen, asesora inmobiliaria):**

• HI-01, consistente (1/1): describe un «triple trabajo» manual al ingresar los datos del cliente en el CRM, en hojas de Excel desactualizadas y en los formularios del banco.

• HI-02, parcial (1/1): exige que los cálculos estén sincronizados con la SBS para no ofrecer tasas erróneas, lo que respalda registrar la fuente y vigencia de las condiciones; el resumen no aborda el manejo de versiones.

• HI-03, consistente (1/1): relata una venta perdida por una espera de 15 días de la respuesta del analista y clientes que se molestan cuando la cuota final del banco supera la simulada por seguros y tasas de riesgo no contemplados.

• Requisitos de adopción: integración directa con los bancos, PDF formal con el logo de la constructora y cálculos sincronizados con la SBS. La integración bancaria real queda fuera del MVP (adaptadores simulados, 5.3) y el PDF formal se atiende parcialmente con US22.

Estas observaciones orientan la priorización de US19 a US22, pero no validan las hipótesis. La validación requiere las sesiones COM-02, COM-03, INM-02 e INM-03 (esta última con el ejecutivo hipotecario); los casos contradictorios se registrarán al completarlas.

Cada hallazgo posterior incluirá identificador, evidencia, rol, interpretación, necesidad, prioridad y vínculo con las historias de usuario del capítulo III. Las hipótesis podrán confirmarse, modificarse o descartarse.

## 2.3. Needfinding

Los siguientes artefactos sintetizan el capítulo I como modelos preliminares. Los perfiles son ficticios y sus comportamientos, emociones y frecuencias deberán contrastarse mediante entrevistas.

Las fichas y mapas gráficos disponibles en Resources se incorporan como borradores. Las frases en primera persona, rasgos y cifras que contienen son ilustraciones o supuestos de diseño; no constituyen testimonios ni mediciones. Falta validar su contenido y confirmar su elaboración en las herramientas exigidas: UXPressia para personas y empatía, Lucidchart/Miro para escenarios. La numeración actual conserva User Journey Mapping como sección adicional; Empathy Mapping y As-Is corresponden a los puntos 2.3.3 y 2.3.4 del cronograma.

### 2.3.1. User Personas

Las fichas relacionan las necesidades candidatas HC-01 a HC-03 con el Comprador y HI-01 a HI-03 con el asesor inmobiliario. El análisis competitivo orienta la exploración de comparación y continuidad de cotizaciones. La relación con resultados de entrevistas se incorporará cuando existan evidencias; actualmente son proto-personas.

**Persona 1: Lucía Torres — Comprador**

![*Persona 2: Daniel Rojas — Inmobiliaria/Banca*](Resources/tf1/word-b790e9d375ab.png)

**Persona 2: Daniel Rojas — Inmobiliaria/Banca**

![Ilustración de CrediCasa](Resources/tf1/word-708afbefc73c.png)

### 2.3.2. User Task Matrix

La matriz compara a Lucía (Comprador) y Daniel (asesor inmobiliario del segmento Inmobiliaria/Banca). Las tareas describen objetivos que pueden realizarse con herramientas actuales, antes de CrediCasa. La frecuencia es una estimación durante la búsqueda activa de Lucía y la jornada habitual de Daniel: **alta**, varias veces en ese contexto; **media**, en determinados momentos; **baja**, ocasional. La importancia es **alta** cuando la tarea condiciona la comparación o preparación de la propuesta y **media** cuando apoya una decisión específica. Ambas escalas están pendientes de validación.

| **Tarea** | **Lucía: frecuencia** | **Lucía: importancia** | **Daniel: frecuencia** | **Daniel: importancia** |
| --- | --- | --- | --- | --- |
| Registrar datos de inmueble y financiamiento | Media | Alta | Alta | Alta |
| Modificar inicial, moneda o plazo | Alta | Alta | Alta | Alta |
| Consultar condiciones financieras | Media | Alta | Alta | Alta |
| Comparar escenarios | Alta | Alta | Alta | Alta |
| Interpretar cuota, seguros, gastos y TCEA | Alta | Alta | Alta | Alta |
| Revisar cronograma y saldo | Media | Alta | Alta | Alta |
| Explorar gracia, cuotas dobles o balón | Baja | Media | Media | Alta |
| Consultar VAN y TIR | Baja | Media | Media | Media |
| Guardar y recuperar propuestas | Media | Alta | Alta | Alta |
| Preparar y compartir una copia de la cotización | Baja | Media | Alta | Alta |
| Derivar una propuesta para evaluación | Baja | Alta | Alta | Alta |
| Revisar versiones y responsables | Baja | Media | Alta | Alta |

La aprobación crediticia pertenece al proceso de la banca y no se considera una tarea automática de CrediCasa. La relevancia de VAN y TIR se comprobará: su inclusión en el alcance del capítulo I no demuestra que sean los indicadores principales del usuario.

**Lectura preliminar:** comparar alternativas, ajustar el financiamiento e interpretar los pagos reúnen frecuencia e importancia altas para ambas personas. Daniel necesitaría registrar datos, recuperar propuestas y revisar responsables con mayor frecuencia por la atención a varios compradores. Lucía realizaría esas tareas de forma ocasional durante su búsqueda. La coincidencia orienta la comparación y explicación del costo; las diferencias orientan la continuidad del trabajo comercial. Esta interpretación se revisará con las entrevistas.

### 2.3.3. User Journey Mapping

Los recorridos describen la experiencia actual supuesta, previa a CrediCasa. Las oportunidades servirán de entrada al To-Be Scenario Mapping del capítulo III.

**Recorrido del Comprador**

| **Etapa** | **Acción y contacto** | **Emoción o pregunta prevista** | **Dolor supuesto** | **Oportunidad** |
| --- | --- | --- | --- | --- |
| Explorar vivienda | Consulta anuncios y visita proyectos. | Ilusión: ¿qué vivienda puedo financiar? | Precio desconectado de su presupuesto de pagos. | Relacionar precio, inicial y financiamiento. |
| Buscar crédito | Consulta páginas y bancos. | Incertidumbre sobre requisitos. | Información dispersa. | Reunir condiciones y fuentes. |
| Simular | Introduce datos en varias herramientas. | Duda sobre lo que incluye la cuota. | Repetición y dificultad de interpretación. | Desglosar componentes del pago. |
| Comparar | Revisa capturas y cotizaciones. | Inseguridad al elegir. | Diferentes supuestos entre propuestas. | Mostrar diferencias y guardar alternativas. |
| Solicitar evaluación | Entrega información y aclara condiciones. | Expectativa por la respuesta. | Confusión entre estimación y oferta confirmada. | Identificar estado y supuestos. |

**Recorrido de Inmobiliaria/Banca**

| **Etapa** | **Acción y contacto** | **Emoción o pregunta prevista** | **Dolor supuesto** | **Oportunidad** |
| --- | --- | --- | --- | --- |
| Atender | Inmobiliaria recoge datos del comprador y del inmueble. | Interés por orientar la venta. | Información incompleta o repartida. | Estructurar datos iniciales. |
| Preparar | Asesor consulta condiciones y calcula. | Presión por responder pronto. | Cambios manuales y fuentes difíciles de rastrear. | Reutilizar datos y registrar parámetros. |
| Explicar | Presenta cuota y cronograma. | Necesidad de transmitir confianza. | Dudas que exigen repetir cálculos. | Facilitar revisión y explicación. |
| Derivar | Comparte la propuesta con la banca. | Incertidumbre sobre datos faltantes. | Pérdida de contexto. | Conservar propuesta, versión y responsable. |
| Revisar y continuar | Banca evalúa y pide aclaraciones; inmobiliaria da seguimiento. | Necesidad de conocer el avance. | Retrabajo y estados poco visibles. | Diferenciar revisión comercial de evaluación bancaria. |

### 2.3.4. Empathy Mapping

**Mapa de empatía preliminar — Comprador**

![*Mapa de empatía preliminar — Inmobiliaria/Banca*](Resources/tf1/word-eafb776d5e4b.png)

**Mapa de empatía preliminar — Inmobiliaria/Banca**

![Ilustración de CrediCasa](Resources/tf1/word-e2ced56c2dd4.png)

### 2.3.5. As-Is Scenario Mapping

**Los gráficos existentes organizan las fases en columnas y las filas Phases, Doing, Thinking y Feeling. El de Lucía cubre explorar vivienda, buscar crédito, simular escenarios y comparar/decidir. El de Daniel cubre atender, preparar cotización, explicar y derivar al banco. Las frases representan pensamientos supuestos.**

**Segmento 1 — Comprador**

![*Segmento 2 — Inmobiliaria/Banca*](Resources/tf1/word-ac21a12a2c4b.png)

**Segmento 2 — Inmobiliaria/Banca**

![Ilustración de CrediCasa](Resources/tf1/word-1a9b5dfb9f45.png)

## 2.4. Big Picture EventStorming

Se propone un primer mapa de eventos para revisar en un taller con representantes de ambos segmentos. Es un modelo elaborado a partir del capítulo I y las necesidades candidatas, no el resultado de un taller realizado. Los eventos se nombran en pasado y los comandos expresan acciones que los provocan.

![Ilustración de CrediCasa](Resources/tf1/word-9e2f39c71176.png)

| **Actor** | **Comando** | **Evento** | **Regla o información propuesta** |
| --- | --- | --- | --- |
| Comprador o asesor | Registrar escenario | Datos del escenario registrados | Precio, inicial, monto, moneda y plazo coherentes. |
| Usuario autorizado | Seleccionar condiciones | Condiciones seleccionadas | Tasa, capitalización, seguros, gastos y pagos; conservar fuente y fecha. |
| Comprador o asesor | Solicitar simulación | Simulación calculada | Entradas válidas y versión del motor identificable. |
| Motor financiero | Generar cronograma | Cronograma generado | Desglose según condiciones y convenciones declaradas. |
| Motor financiero | Calcular indicadores | Indicadores calculados | Flujos del deudor y supuestos explícitos; informar indicadores no calculables. |
| Comprador o asesor | Guardar escenario | Escenario guardado | Conservar entradas, resultados y versión. |
| Comprador o asesor | Comparar escenarios | Escenarios comparados | Exponer diferencias de monto, moneda, plazo y costos. |
| Asesor o ejecutivo autorizado | Emitir cotización | Cotización emitida | Autor, versión, fecha y carácter referencial. |
| Comprador con apoyo del asesor | Solicitar derivación | Derivación solicitada | Destinatario y autorización sobre datos compartidos. |
| Ejecutivo o canal acordado | Confirmar recepción | Solicitud recibida por la banca | Registrar solo con evidencia de recepción; no asumir una integración disponible. |

**Excepciones y puntos por resolver en el taller**

- Si existen datos inconsistentes, informar qué corregir antes de calcular.

- Al cambiar condiciones, crear una nueva versión conservando la propuesta anterior.

- Definir quién incorpora y valida parámetros y cómo comunica su vigencia.

- Acordar reglas de gracia, cuotas dobles, balón, redondeo y ajuste final del saldo.

- Determinar qué intercambio con la banca será manual y cuál requerirá integración futura.

- Tratar aprobación y rechazo como resultados del proceso bancario externo, registrables solo mediante comunicación verificable.

Se plantean como agrupaciones preliminares la configuración financiera, la simulación, la gestión de escenarios y la cotización/derivación. Estas agrupaciones orientan el análisis del dominio sin fijar todavía una arquitectura de microservicios.

## 2.5. Ubiquitous Language

El siguiente vocabulario se utilizará en entrevistas, modelos e historias de usuario. Las definiciones operativas se basan en el alcance del capítulo I y deberán ajustarse al validar reglas con especialistas.

| **Término** | **Significado dentro de CrediCasa** |
| --- | --- |
| Comprador | Persona que explora o solicita financiamiento para adquirir vivienda. |
| Inmobiliaria/Banca | Segmento profesional que agrupa preparación comercial y evaluación bancaria con responsabilidades distintas. |
| Asesor inmobiliario | Usuario que prepara y explica propuestas de un inmueble y acompaña su derivación. |
| Ejecutivo bancario | Representante que revisa solicitudes dentro del proceso de su entidad. |
| Inmueble | Vivienda cuyo precio y características contextualizan la simulación. |
| Cuota inicial | Aporte inicial del comprador utilizado para determinar el financiamiento. |
| Monto financiado | Capital del escenario; debe explicitar si incorpora gastos financiados. |
| Escenario | Conjunto de entradas y supuestos de una alternativa hipotecaria. |
| Simulación | Cálculo referencial del escenario; no constituye aprobación crediticia. |
| Moneda | Unidad del escenario: PEN o USD según el alcance del proyecto. |
| Tasa nominal | Tasa que se interpreta junto con su período y frecuencia de capitalización. |
| Tasa efectiva / TEA | Tasa de un período que refleja capitalización; TEA designa su expresión anual. |
| TCEA | Medida anual del costo efectivo que incorpora intereses, comisiones y gastos aplicables, distinta de la TEA. |
| Método francés vencido | Esquema base con pago al final del período y cuota de capital e intereses constante bajo condiciones fijas, antes de ajustes por esquemas especiales. |
| Cronograma | Detalle periódico de saldo, amortización, intereses, seguros, gastos y pago total. |
| Amortización | Parte del pago que reduce el capital adeudado. |
| Saldo insoluto | Capital pendiente de amortizar. |
| Gracia total | En el modelo propuesto, intervalo sin pago de capital ni intereses, con tratamiento explícito de intereses acumulados y cargos. |
| Gracia parcial | En el modelo propuesto, intervalo sin amortización de capital, con pago de intereses y cargos según condiciones. |
| Cuota doble | Pago programado superior al ordinario en períodos definidos; su composición debe especificarse. |
| Cuota balón | Pago extraordinario concentrado en una fecha y reflejado en el cronograma. |
| Seguros y gastos | Componentes adicionales con importe o tasa, base de cálculo y periodicidad identificables. |
| Flujo del deudor | Entradas y salidas desde el comprador: financiamiento recibido y pagos por realizar. |
| VAN del deudor | Valor de flujos descontados a una tasa declarada; su interpretación depende de esa tasa y del escenario. |
| TIR del deudor | Tasa que hace cero el VAN; debe indicarse periodicidad y advertirse si no existe una solución única interpretable. |
| Cotización | Documento referencial de una versión del escenario, con autor, fecha y condiciones. |
| Versión | Registro de entradas, reglas y resultados que permite reconstruir una propuesta. |
| Precalificación comercial | Orientación preliminar distinta de la decisión crediticia de la entidad. |
| Derivación | Traspaso autorizado de información para iniciar o continuar la atención bancaria. |
| Aprobación crediticia | Decisión de la entidad financiera, externa al motor de simulación. |
| Partida registral SUNARP y huella SHA-256 | Número de partida (PE-XXXXXXXX) que solo el propietario del inmueble puede verificar. El resultado (VERIFIED\_GENUINE o FLAGGED\_ANOMALY) se sella con una huella SHA-256 que permite comprobar que el certificado no fue alterado. |
| Ratio DTI 35 % (SBS) | Umbral prudencial de endeudamiento usado por el asistente: la cuota estimada no debe superar el 35 % del ingreso mensual neto. Se calcula con BigDecimal y por moneda, sin mezclar PEN y USD. |
| Pasarela sandbox y referencia HMAC | Procesador de pagos de prueba (Culqi, Izipay o Stripe en modo sandbox) que valida la tarifa exacta del plan, permite rechazos (402) y reintentos, y emite una referencia firmada con HMAC que el backend verifica. |
| Conversación privada con UUID | Hilo de mensajes identificado por un UUID con dos participantes fijos. Un tercero no puede leer ni escribir en él (403) y un bloqueo activo impide nuevos mensajes (409). |
| TNA capitalizable (US19) | Tasa nominal anual que se capitaliza m veces al año (1 ≤ m ≤ 365; por ejemplo, 12 mensual, 360 diaria comercial o 365 diaria calendario). El simulador la convierte a TEA con TEA = (1 + TNA/m)^m − 1 antes de calcular el cronograma; esa conversión es independiente de la convención 30/360 que el motor aplica después para obtener la TEM y los períodos del cronograma. |
| Versión de cotización y snapshot hash (US21) | Versión numerada (v1, v2, …) e inmutable de una oferta. Su contenido canónico se sella con SHA-256; emitir una nueva versión nunca modifica las anteriores y la exportación PDF/XLSX parte siempre de ese snapshot. |
| Outbox / Inbox con RabbitMQ | Mensajería confiable: quotation-deal-service guarda la oferta y su evento en la misma transacción y luego lo publica en RabbitMQ; communication-notification-service descarta duplicados por identificador de evento y envía los mensajes inválidos a una cola de errores (DLQ). |
| Circuit Breaker (Resilience4j) | Mecanismo que corta las llamadas al proveedor bancario externo cuando falla de forma repetida (CLOSED → OPEN → HALF\_OPEN → CLOSED) y responde con la referencia SBS en caché, indicada con X-Data-Source: FALLBACK\_CACHED. |
| Quotation (homónimo entre contextos) | En mortgage-pricing-service, la entidad persistida Quotation (tabla quotations de pricing\_db) representa una simulación guardada con su cronograma. En quotation-deal-service, la cotización comercial es CreditOffer más sus QuotationVersion inmutables. Ambos términos se traducen en el contrato interno entre servicios y no deben confundirse. |

La distinción entre tasa de interés y TCEA se apoya en la [<u>orientación de la SBS sobre créditos</u>](https://www.sbs.gob.pe/usuarios/aprende-con-la-sbs/aprende-sobre-creditos) (SBS, s.f.). El carácter referencial y la separación de la evaluación crediticia se explicitan también en el [<u>simulador BCP</u>](https://www.viabcp.com/creditos/bmo-credito-hipotecario/simulador-credito-hipotecario). Las demás convenciones describen el modelo del proyecto y no presuponen condiciones idénticas en todas las entidades.

# Capítulo III: Requirements Specification

## 3.1. To-Be Scenario Mapping

Los escenarios proponen cómo Lucía y Daniel realizarían sus tareas con CrediCasa. Se elaboran a partir de los As-Is preliminares de 2.3.5 y las necesidades candidatas HC-01 a HC-03 e HI-01 a HI-03. Las acciones, pensamientos y emociones describen una experiencia deseada; todavía no son resultados de pruebas con usuarios.

**Preparación y revisión:** se conservan las cuatro fases de cada As-Is para comparar el proceso actual supuesto con el propuesto. Para cada fase se especifica qué haría la persona, qué necesitaría comprender y cómo se espera que se sienta. La lluvia de ideas individual, el acuerdo de fases por el equipo y la revisión con participantes quedan pendientes. Los gráficos locales permiten revisar el contenido antes de elaborarlo en Lucidchart/Miro y adjuntar las capturas exigidas por la guía.

**Escenario propuesto de Lucía — Comprador**

**Situación:** Lucía ha encontrado una vivienda y quiere comparar alternativas de financiamiento antes de solicitar una evaluación. El escenario termina con una alternativa guardada y las condiciones pendientes de confirmar identificadas.

| **Phases** | **Explorar vivienda** | **Buscar crédito** | **Simular escenarios** | **Comparar y decidir** |
| --- | --- | --- | --- | --- |
| Doing | Registra precio, moneda e inicial de la vivienda que está evaluando. | Revisa condiciones disponibles, fuente y fecha; identifica datos que debe confirmar con la entidad. | Ajusta plazo y condiciones; consulta cuota, seguros, gastos y cronograma. | Compara escenarios con sus diferencias visibles, guarda la alternativa y prepara sus consultas al asesor. |
| Thinking | ¿Qué monto necesitaría financiar con mis ahorros? | ¿Estas condiciones corresponden a mi caso y siguen vigentes? | ¿Qué incluye el pago y cómo cambia si modifico el plazo o la gracia? | ¿Qué cambia entre las alternativas y qué falta confirmar antes de solicitar evaluación? |
| Feeling | Orientación inicial al relacionar vivienda y presupuesto. | Cautela informada sobre el origen de las condiciones. | Mayor comprensión al revisar el detalle de los pagos. | Mayor claridad para decidir el siguiente paso. |

**Escenario propuesto de Daniel — Asesor inmobiliario**

**Situación:** Daniel atiende a un comprador interesado en un inmueble y prepara una propuesta para explicarla y, si el comprador lo solicita, compartirla con el canal bancario acordado. La evaluación crediticia ocurre fuera del simulador.

| **Phases** | **Atender al cliente** | **Preparar cotización** | **Explicar propuesta** | **Derivar al banco** |
| --- | --- | --- | --- | --- |
| Doing | Reúne los datos necesarios del inmueble y del financiamiento; identifica información faltante. | Reutiliza los datos, verifica fuente y fecha de parámetros y genera un escenario con versión identificable. | Revisa con el comprador el desglose y las alternativas; conserva la versión elegida. | Obtiene autorización para compartir, entrega la cotización identificada y registra el envío; confirma recepción solo con evidencia. |
| Thinking | ¿Tengo los datos suficientes para una propuesta referencial? | ¿Puedo explicar de dónde salen estas condiciones y reconstruir el cálculo? | ¿El comprador comprende los pagos y el carácter referencial de la propuesta? | ¿Qué envié, a quién y qué falta para que la entidad lo evalúe? |
| Feeling | Mayor orden al iniciar la atención. | Confianza condicionada a parámetros verificables. | Claridad para explicar y responder preguntas. | Mayor control del seguimiento, sin anticipar la decisión bancaria. |

![*Cambios propuestos frente al As-Is*](Resources/tf1/word-5e3383d6748f.png)

**Cambios propuestos frente al As-Is**

| **Persona y fase** | **Dificultad supuesta en el As-Is** | **Cambio propuesto en el To-Be** | **Comprobación futura** |
| --- | --- | --- | --- |
| Lucía: explorar y buscar | Consulta precio y condiciones por separado. | Relaciona precio, inicial y monto; revisa procedencia y vigencia de condiciones. | Observar si identifica monto y datos pendientes de confirmar. |
| Lucía: simular | Desconoce qué costos incluye el resultado. | Accede al desglose y al efecto de modificar condiciones. | Pedir que explique los componentes de un pago con sus propias palabras. |
| Lucía: comparar | Reconstruye diferencias desde capturas. | Compara escenarios guardados y reconoce supuestos distintos. | Observar si identifica diferencias de monto, plazo y gastos. |
| Daniel: atender y preparar | Reingresa información y pierde referencia de parámetros. | Reutiliza datos y conserva fuente, fecha y versión. | Medir preparación y comprobar si recupera el contexto de la cotización. |
| Daniel: explicar y derivar | Comunica un resultado aislado y comparte documentos dispersos. | Explica el detalle y comparte una versión identificada con autorización. | Revisar comprensión del comprador e integridad de la información compartida. |

![*Excepciones que deben contemplarse:*](Resources/tf1/word-d76cba7a1a27.png)

**Excepciones que deben contemplarse:** datos incompletos o incompatibles requieren corrección antes del cálculo; condiciones sin fecha o fuente se señalan como pendientes de confirmación; modificar un escenario guardado genera una nueva versión; un envío sin acuse no se presenta como recibido; ninguna simulación representa una aprobación bancaria. El canal de derivación y los parámetros financieros concretos requieren definición posterior con los responsables correspondientes.

## 3.2. User Stories

**E01 - Gestión de cuentas y autenticación**

**Descripción: Como usuario, requiero de un sistema de autenticación que me permita registrarme, iniciar sesión, modificar y cerrar sesión, para acceder de manera segura a la plataforma.\
\
Objetivo: Proveer al usuario con un sistema sencillo, capaz y seguro para ingresar.\
\
Criterios de aceptación:**

- **Ingresar a la plataforma mediante correo y contraseña.**

- **Actualización de la información del perfil.**

- **Autenticación de dos pasos.**

**E02 - Pago de la suscripción**

**Descripción: Como usuario, requiero de un sistema de pagos simple que me permita ingresar mis datos bancarios de manera segura, para pagar mi suscripción.\
\
Objetivo: Proveer al usuario una página fácil de utilizar para realizar un pago.\
\
Criterios de aceptación:**

- **Pago por medio de diversos procesadores de pago.**

- **Verificación del estado del pago.**

**E03 - Gestión de los bienes inmobiliarios**

**Descripción: Como usuario, deseo un sistema que me permita registrar mis bienes inmobiliarios de manera fácil y rápida, además de verificar la legitimidad de este.\
\
Objetivo: Proveer al usuario con un sistema intuitivo que permita registrar y autenticar los bienes.\
\
Criterios de aceptación:**

- **Registrar un bien inmobiliario.**

- **Eliminar un bien inmobiliario ya registrado.**

- **Verificar que se trate de un bien genuino.**

**E04 - Revisión del crédito ofrecido**

**Descripción: Como usuario, deseo que el sistema me avise una vez el banco me haya ofrecido el crédito, junto a su tasa, frecuencia de pago, etc.\
\
Objetivo: Crear un sistema que ayude al cliente cuando ya se le haya ofrecido un crédito por el inmueble.\
\
Criterios de aceptación:**

- **Notificación cuando se haya ofrecido un crédito por un bien.**

- **Creación de un cronograma de pagos.**

- **Botón para descargar el cronograma como un archivo .xlsx.**

**E05 - Sistema de búsqueda**

**Descripción: Como usuario, deseo que el aplicativo me permita revisar también otros inmuebles, el crédito que podría recibir por estos e información al respecto.\
\
Objetivo: Crear un sistema que permita al usuario buscar inmuebles según diversos «tags».\
\
Criterios de aceptación:**

- **Implementar una barra de búsqueda.**

- **Búsqueda de inmuebles por tags.**

- **Implementar una IA para apoyar al usuario en su búsqueda.**

**E06 - Mensajería**

**Descripción: Como usuario, deseo poseer un sistema de mensajería para comunicarme con los bancos o propietarios del inmueble.\
\
Objetivo: Implementar un sistema de mensajería que apoye al usuario.\
\
Criterios de aceptación:**

- **Implementar un sistema de mensajería.**

- **Implementar una opción para bloquear a otros usuarios.**

- **Implementar un botón para descargar la conversación.**

**Ampliación propuesta del catálogo**

US01–US18 conservan su alcance original. US19–US22 representan las cuatro capacidades financieras descritas en el capítulo IV; se implementaron y verificaron en el Sprint 4 (sección 5.3.4).

**E07 — Simulación y comparación financiera**

Objetivo: simular el crédito con tasas y moneda identificadas y comparar escenarios mediante indicadores financieros. Incluye US19 y US20.

**E08 — Cotizaciones versionadas y exportación**

Objetivo: conservar las condiciones de una propuesta por versión y compartir documentos equivalentes con acceso autorizado. Incluye US21 y US22. US12 conserva su descarga de cronograma XLSX; US22 comprende la cotización versionada en dos formatos y su seguimiento.

| **ID** | **Título** | **Descripción (User Story)** | **Criterios de Aceptación** | **Epic ID** |
| --- | --- | --- | --- | --- |
| US01 | Inicio de sesión | Como usuario, quiero utilizar mi correo y contraseña, para ingresar a mi cuenta. | **Escenario 1: credenciales correctas.** Dado que el usuario posee correo y contraseña correctos, cuando ingresa sus datos para acceder a la plataforma, entonces ingresa de manera exitosa.<br>**Escenario 2: credenciales incorrectas.** Dado que el usuario ingresa un correo o contraseña incorrectos, cuando intenta acceder a la plataforma, entonces el sistema muestra el mensaje de error «correo o contraseña incorrectos». | E01 |
| US02 | Actualizar perfil | Como usuario, quiero modificar los datos de mi perfil, para mantener mi información actualizada. | **Escenario 1: actualización exitosa de datos.** Dado que el usuario está autenticado en su perfil, cuando modifica sus datos personales y guarda los cambios, entonces el sistema persiste la nueva información y muestra un mensaje de éxito.<br>**Escenario 2: campos obligatorios vacíos.** Dado que el usuario está editando su perfil, cuando deja un campo obligatorio vacío e intenta guardar, entonces el sistema no guarda los cambios y muestra un mensaje de error. | E01 |
| US03 | Autenticación en dos pasos | Como usuario, quiero habilitar la autenticación de dos pasos, para añadir una capa extra de seguridad a mi cuenta. | **Escenario 1: configuración exitosa del segundo factor.** Dado que el usuario solicita activar la autenticación de dos pasos, cuando vincula su método TOTP e ingresa el código de verificación correcto, entonces el sistema activa la función y exige OTP en futuros ingresos.<br>**Escenario 2: código incorrecto o expirado.** Dado que el usuario está configurando o validando el segundo factor, cuando ingresa un código incorrecto o expirado, entonces el sistema deniega la operación y solicita un nuevo código. | E01 |
| US04 | Cerrar sesión | Como usuario, quiero cerrar mi sesión activa, para proteger mi cuenta al dejar de usar la plataforma. | **Escenario 1: cierre de sesión exitoso.** Dado que el usuario tiene una sesión activa en el sistema, cuando selecciona la opción de cerrar sesión, entonces el sistema revoca el token de esa sesión y redirige al usuario a la pantalla de inicio. | E01 |
| US05 | Elegir procesador de pago | Como usuario, quiero seleccionar entre diversos procesadores de pago, para realizar la transacción con mi método preferido. | **Escenario 1: pago procesado con éxito.** Dado que el usuario selecciona un procesador de pago disponible, cuando ingresa los datos requeridos y confirma la transacción, entonces el procesador autoriza el movimiento y se completa el pago.<br>**Escenario 2: rechazo de pasarela.** Dado que el usuario intenta pagar con un método seleccionado, cuando el procesador rechaza la transacción por falta de fondos o datos inválidos, entonces el sistema notifica el fallo (HTTP 402) y permite reintentar con otro procesador. | E02 |
| US06 | Consultar estado de pago | Como usuario, quiero verificar el estado de mi pago, para confirmar que mi suscripción está activa. | **Escenario 1: visualización de pago exitoso.** Dado que el sistema verifica la confirmación de la pasarela de pago para la tarifa del plan, cuando el usuario consulta el estado de su suscripción, entonces el sistema muestra el estado como «Activo».<br>**Escenario 2: pago pendiente o fallido.** Dado que la transacción fue rechazada o no coincide con la tarifa del plan, cuando el usuario revisa el módulo de pagos, entonces el sistema mantiene la suscripción inactiva y detalla el error correspondiente. | E02 |
| US07 | Registrar inmueble | Como usuario, quiero registrar un bien inmobiliario, para guardarlo en mi cuenta y gestionar sus detalles. | **Escenario 1: registro exitoso del inmueble.** Dado que el usuario completa todos los datos obligatorios del inmueble, cuando presiona el botón de registrar, entonces el sistema guarda la propiedad y la muestra en el catálogo.<br>**Escenario 2: campos obligatorios incompletos.** Dado que el usuario deja campos requeridos vacíos o inválidos, cuando intenta registrar el inmueble, entonces el sistema muestra alertas de validación y no procesa el registro. | E03 |
| US08 | Eliminar inmueble | Como usuario, quiero eliminar un bien inmobiliario ya registrado, para quitar de mi lista las propiedades que ya no poseo. | **Escenario 1: eliminación confirmada por propietario.** Dado que el usuario selecciona un inmueble propio de su lista, cuando presiona eliminar y confirma la acción, entonces el sistema realiza el borrado lógico y actualiza la vista.<br>**Escenario 2: cancelación de la eliminación.** Dado que el usuario presiona eliminar por error, cuando cancela la acción en la ventana de confirmación, entonces el sistema mantiene el inmueble intacto en la lista. | E03 |
| US09 | Verificar legitimidad | Como usuario, quiero verificar la legitimidad de mi bien inmobiliario, para demostrar que es un inmueble genuino y legal. | **Escenario 1: verificación aprobada.** Dado que el propietario ingresa el número de partida registral solicitado, cuando el sistema procesa la validación SUNARP, entonces el inmueble recibe el estado verificado junto con su huella SHA-256.<br>**Escenario 2: rechazo por acceso ajeno o datos inválidos.** Dado que un tercero intenta verificar un inmueble ajeno o la partida resulta inválida, cuando se procesa la solicitud, entonces el sistema deniega la operación (403/404) o marca la anomalía indicando el motivo. | E03 |
| US10 | Notificar oferta de crédito | Como usuario, quiero recibir una notificación inmediata cuando un banco o asesor me ofrezca un crédito, para enterarme al instante de las oportunidades disponibles. | **Escenario 1: recepción de notificación in-app.** Dado que se emite una oferta crediticia DEMO para el comprador, cuando la oferta se procesa en el sistema, entonces el destinatario recibe una notificación privada con los detalles clave (banco, monto, tasa y plazo). | E04 |
| US11 | Visualizar cronograma | Como usuario, quiero visualizar el cronograma de pagos detallado del crédito ofrecido, para planificar mis finanzas con precisión. | **Escenario 1: generación correcta del cronograma.** Dado que el usuario abre los detalles de la oferta de crédito recibida, cuando navega a la sección de pagos, entonces el sistema despliega una tabla completa con fechas de vencimiento, amortización, interés, seguros y saldo final conciliado en 0.00. | E04 |
| US12 | Descargar cronograma XLSX | Como usuario, quiero descargar el cronograma de pagos en un archivo .xlsx, para revisarlo sin conexión o compartirlo fácilmente. | **Escenario 1: descarga exitosa del archivo Excel.** Dado que el usuario está visualizando el cronograma de pagos propio, cuando hace clic en el botón de descargar archivo .xlsx, entonces el sistema genera y descarga automáticamente el libro de Excel formateado. | E04 |
| US13 | Buscar inmuebles | Como usuario, quiero utilizar una barra de búsqueda en el aplicativo, para localizar inmuebles específicos de manera rápida. | **Escenario 1: búsqueda con resultados coincidentes.** Dado que el usuario ingresa un término o palabra clave en la barra de búsqueda, cuando ejecuta la consulta, entonces el sistema muestra el listado con todos los inmuebles coincidentes.<br>**Escenario 2: búsqueda sin resultados.** Dado que el usuario busca un término que no existe en el catálogo, cuando ejecuta la búsqueda, entonces el sistema muestra un mensaje indicando que no se encontraron coincidencias. | E05 |
| US14 | Filtrar por tags | Como usuario, quiero buscar inmuebles utilizando filtros por tags, para encontrar propiedades que se adapten a mis preferencias específicas. | **Escenario 1: filtrado exitoso por tags.** Dado que el usuario selecciona uno o varios tags (ej. «terraza», «estacionamiento»), cuando aplica los filtros en la búsqueda, entonces el sistema reduce la lista y muestra únicamente los inmuebles que cumplen con todas las etiquetas seleccionadas (lógica AND). | E05 |
| US15 | Asistencia mediante IA | Como usuario, quiero interactuar con una IA de apoyo en la búsqueda, para recibir recomendaciones personalizadas y resolver dudas sobre los inmuebles. | **Escenario 1: consulta exitosa al asistente.** Dado que el usuario abre el módulo de asistencia hipotecaria, cuando ingresa su ingreso mensual, cuota inicial, moneda y preferencias, entonces el asistente evalúa el límite prudencial DTI del 35 % (SBS) sin mezclar monedas y responde con sugerencias compatibles ordenadas por puntaje. | E05 |
| US16 | Mensajería integrada | Como usuario, quiero utilizar un sistema de mensajería integrado, para comunicarme directamente con los bancos o propietarios de los inmuebles. | **Escenario 1: envío y recepción de mensajes.** Dado que el usuario inicia una conversación privada (UUID) desde la ficha de un inmueble, cuando escribe y envía un mensaje al propietario o asesor, entonces el mensaje se persiste y se visualiza correctamente en el hilo exclusivo de ambos participantes. | E06 |
| US17 | Bloquear contactos | Como usuario, quiero tener la opción de bloquear a otros usuarios en la mensajería, para evitar comunicaciones no deseadas o molestas. | **Escenario 1: bloqueo exitoso de un contacto.** Dado que el usuario está dentro de una conversación activa, cuando selecciona la opción de bloquear al otro participante y confirma, entonces el sistema impide el envío de nuevos mensajes (HTTP 409) hasta que el bloqueo sea revertido. | E06 |
| US18 | Descargar conversación | Como usuario, quiero descargar el historial de una conversación en un botón dedicado, para mantener un respaldo de los acuerdos o charlas sostenidas. | **Escenario 1: descarga completa del historial.** Dado que el usuario es participante de una conversación, cuando hace clic en exportar conversación (.txt o .json), entonces el sistema genera y descarga el archivo con los mensajes en orden cronológico. | E06 |
| US19 | Simular crédito | Como comprador, deseo simular un crédito en PEN o USD con tasa nominal o efectiva, para conocer su cronograma y pago total. | **Escenario 1: cálculo válido.** Dado un crédito en PEN o USD, tasa nominal (TNA con capitalización) o efectiva (TEA) y seguros identificados, cuando se solicita la simulación, entonces se explicitan las conversiones y se genera el cronograma francés con desglose y saldo final conciliado en 0.00.<br>**Escenario 2: entrada incompatible.** Dadas unidades, montos o períodos inválidos, cuando se calcula, entonces se rechaza la solicitud (HTTP 400) con un mensaje claro y no se guarda una cotización inválida. | E07 |
| US20 | Comparar escenarios | Como comprador, deseo comparar escenarios con gracia y pagos extraordinarios utilizando TCEA, VAN y TIR, para evaluar su costo desde mi perspectiva. | **Escenario 1: comparación consistente.** Dados entre 2 y 3 escenarios con gracia o pagos extraordinarios, cuando se comparan, entonces se muestran TCEA, VAN y TIR con moneda, bases temporales, flujos y escenario ganador por criterio.<br>**Escenario 2: indicador no calculable.** Dados flujos que no permiten obtener un indicador, cuando se procesa el escenario, entonces se explica la causa y no se presenta un valor engañoso. | E07 |
| US21 | Versionar cotización | Como asesor inmobiliario, deseo emitir y versionar una cotización vinculada a una propiedad, para conservar las condiciones propuestas a cada cliente. | **Escenario 1: emisión y nueva versión.** Dada una propiedad y condiciones completas, cuando el asesor emite y luego modifica la propuesta, entonces se conservan snapshots inmutables con huella SHA-256, autor, fecha y vigencia, generando otra versión sin sobrescribir la anterior.<br>**Escenario 2: aislamiento.** Dado un usuario sin permiso sobre la oferta (tercero no participante, ADR-006), cuando intenta consultar o modificar la cotización, entonces se deniega el acceso sin exponer su contenido. | E08 |
| US22 | Exportar y compartir cotización | Como asesor inmobiliario, deseo exportar y compartir una versión de cotización en PDF y XLSX, para explicar la propuesta y dar seguimiento a su entrega. | **Escenario 1: exportación equivalente.** Dada una versión autorizada de cotización, cuando se exporta a PDF y XLSX, entonces ambos formatos representan exactamente el mismo snapshot inmutable y cada generación se registra en el historial de exportaciones.<br>**Escenario 2: fallo y control de acceso.** Ante un fallo o reintento de exportación, se conserva la versión sin duplicarla y se informa el estado real; toda descarga o consulta sin autorización se deniega. | E08 |

## 3.3. Impact Map

**El mapa conecta objetivos de negocio, cambios deseados en el comportamiento de las proto-personas y entregables propuestos. Se basa en las hipótesis del capítulo I y los escenarios de 3.1. Las metas son propuestas para medir después del lanzamiento o piloto; no son resultados obtenidos ni compromisos cuya viabilidad ya esté demostrada.**

**Objetivos de negocio propuestos**

| **ID** | **Objetivo medible y plazo** | **Medición propuesta** | **Relación con el capítulo I** |
| --- | --- | --- | --- |
| **BG-01** | **Lograr que al menos el 25% de compradores que completen una simulación soliciten continuar con una evaluación durante el cuarto mes desde el lanzamiento.** | **Compradores únicos con simulación completa y solicitud de continuación / compradores únicos con simulación completa en ese mes × 100. Si no hay casos, informar «sin datos».** | **H1: conversión de simulación a solicitud. Solicitar evaluación no equivale a obtener crédito.** |
| **BG-02** | **Conseguir que al menos el 70% de compradores recurrentes compare dos o más escenarios durante el cuarto mes desde el lanzamiento.** | **Compradores recurrentes que comparan escenarios / compradores recurrentes del mes × 100. Se define recurrente como quien utiliza la plataforma en dos o más días distintos del mes.** | **H3: uso de comparación antes de decidir. El plazo y la definición operativa se proponen para esta medición.** |
| **BG-03** | **Alcanzar un tiempo mediano inferior a cinco minutos para preparar y emitir una cotización referencial completa al finalizar el tercer mes del piloto con asesores.** | **Medir desde que están disponibles los datos requeridos hasta emitir la cotización; reportar mediana, número de tareas, errores e intentos incompletos. La rapidez solo se considera junto con la revisión de integridad de la propuesta.** | **H2: agilizar cotizaciones. El plazo y la mediana son propuestas; la referencia de 45 minutos necesita una medición inicial real.** |

**Las metas tienen actor, comportamiento, umbral y plazo definidos. Su factibilidad y los tamaños de muestra se revisarán con el equipo y el piloto. Los indicadores solo se calcularán a partir de observaciones o eventos reales.**

**Actores, impactos y entregables**

| **Business Goal** | **Actor / Persona** | **Impacto: cambio esperado de comportamiento** | **Entregable propuesto** | **User Stories** |
| --- | --- | --- | --- | --- |
| **BG-01** | **Lucía — Comprador** | **Comprende los pagos y distingue simulación de evaluación antes de solicitar el siguiente paso.** | **D-01: resumen explicable de cuota, seguros, gastos y cronograma; D-02: solicitud de continuación asociada al escenario elegido.** | **US19: simulación financiera; US11: visualización del cronograma; US12: descarga XLSX; US21: cotización versionada; US16: contacto por mensajería.** |
| **BG-02** | **Lucía — Comprador** | **Contrasta alternativas con supuestos visibles y recupera sus opciones antes de decidir.** | **D-03: comparación de monto, moneda, plazo y costos; D-04: conservación y recuperación de escenarios.** | **US20: comparación de escenarios; US19: cálculo; US13: búsqueda de inmuebles; US14: filtros por tags; US07: registro de propiedades.** |
| **BG-03** | **Daniel — Asesor inmobiliario** | **Reutiliza información y revisa parámetros antes de emitir la cotización.** | **D-05: preparación de cotizaciones con reutilización de datos y procedencia de parámetros.** | **US07: registro de propiedades; US19: cálculo de escenarios; US21: emisión y conservación de cotizaciones.** |
| **BG-03** | **Daniel — Asesor inmobiliario** | **Explica y comparte una versión reconocible para evitar reconstruir la propuesta.** | **D-06: cotización exportable con versión, autor, fecha y condiciones.** | **US21: versiones de cotización; US22: exportación y envío PDF/XLSX; US12: descarga de cronograma; US18: respaldo de conversaciones.** |

![*Estado del entregable:*](Resources/tf1/word-0bc60e9ee4aa.png)

**Estado del entregable:** el mapa dispone de relaciones con las historias del catálogo 3.2, incluidas las cuatro capacidades financieras incorporadas como propuesta. Falta trasladarlo a UXPressia, incorporar la captura y validar las relaciones con el equipo. D-01 a D-06 identifican entregables del mapa y no sustituyen IDs de historias.

## 3.4. Product Backlog

**Estado:** el Product Backlog consolida las 22 historias del catálogo 3.2 (105 Story Points en total), ordenadas por valor de negocio. Las historias US19–US22 formalizan las cuatro capacidades financieras conductoras del capítulo IV, ejecutadas en el Sprint 4.

**Priorización por valor de negocio:** primero se consideran la simulación del crédito y la comprensión del cronograma (US19 y US11, BG-01), seguidas por comparación de escenarios (US20, BG-02), cotizaciones versionadas y exportación (US21 y US22, BG-03), y descarga del cronograma (US12). Después se ubican catálogo, búsqueda, contacto y soporte comercial; las capacidades de suscripción, cuenta y asistencia complementan ese flujo. La autenticación y autorización son dependencias transversales obligatorias para las operaciones protegidas y no determinan el primer lugar del backlog.

**Estimación:** se utiliza la escala 1, 2, 3, 5, 8 Story Points para comparar complejidad, incertidumbre e integración. US01=3, US05=5, US07=5, US13=3 y US16=5 suman los 21 puntos de Sprint 1. Las estimaciones del resto de historias sirven de referencia para los Sprint Backlogs de la sección 5.3; una historia que exceda ocho puntos debe descomponerse. Los puntos no equivalen a horas trabajadas ni a velocidad.

La ejecución debe resolver las dependencias antes de entregar el recorrido completo: US11 requiere un cronograma vinculado al crédito ofrecido; US20 requiere resultados comparables de US19; US21 necesita datos de propiedad y reglas de versión; US22 requiere la versión emitida por US21. Autenticación y permisos deben integrarse antes de exponer recursos privados. Estas dependencias condicionan tareas y entregas, aunque su posición en el backlog responda al valor para el usuario.

**Product Backlog: catálogo y estimaciones iniciales propuestas**

| **N.º** | **ID** | **Título** | **Descripción** | **SP** |
| --- | --- | --- | --- | --- |
| 1 | US19 | Simular crédito | Como comprador, deseo simular un crédito en PEN o USD con tasa nominal o efectiva, para conocer su cronograma y pago total. | 5 |
| 2 | US11 | Visualizar cronograma | Como usuario, quiero visualizar el cronograma de pagos detallado del crédito ofrecido, para planificar mis finanzas con precisión. | 5 |
| 3 | US20 | Comparar escenarios | Como comprador, deseo comparar escenarios con gracia y pagos extraordinarios utilizando TCEA, VAN y TIR, para evaluar su costo desde mi perspectiva. | 8 |
| 4 | US21 | Versionar cotización | Como asesor inmobiliario, deseo emitir y versionar una cotización vinculada a una propiedad, para conservar las condiciones propuestas a cada cliente. | 8 |
| 5 | US22 | Exportar y compartir cotización | Como asesor inmobiliario, deseo exportar y compartir una versión de cotización en PDF y XLSX, para explicar la propuesta y dar seguimiento a su entrega. | 8 |
| 6 | US12 | Descargar cronograma XLSX | Como usuario, quiero descargar el cronograma de pagos en un archivo .xlsx, para revisarlo sin conexión o compartirlo fácilmente. | 3 |
| 7 | US07 | Registrar inmueble | Como usuario, quiero registrar un bien inmobiliario, para guardarlo en mi cuenta y gestionar sus detalles. | 5 |
| 8 | US13 | Buscar inmuebles | Como usuario, quiero utilizar una barra de búsqueda en el aplicativo, para localizar inmuebles específicos de manera rápida. | 3 |
| 9 | US14 | Filtrar por tags | Como usuario, quiero buscar inmuebles utilizando filtros por tags, para encontrar propiedades que se adapten a mis preferencias específicas. | 3 |
| 10 | US16 | Mensajería integrada | Como usuario, quiero utilizar un sistema de mensajería integrado, para comunicarme directamente con los bancos o propietarios de los inmuebles. | 5 |
| 11 | US10 | Notificar oferta de crédito | Como usuario, quiero recibir una notificación inmediata cuando un banco me ofrezca un crédito, para enterarme al instante de las oportunidades disponibles. | 5 |
| 12 | US18 | Descargar conversación | Como usuario, quiero descargar el historial de una conversación en un botón dedicado, para mantener un respaldo de los acuerdos o charlas sostenidas. | 3 |
| 13 | US09 | Verificar legitimidad | Como usuario, quiero verificar la legitimidad de mi bien inmobiliario, para demostrar que es un inmueble genuino y legal. | 8 |
| 14 | US08 | Eliminar inmueble | Como usuario, quiero eliminar un bien inmobiliario ya registrado, para quitar de mi lista las propiedades que ya no poseo. | 2 |
| 15 | US05 | Elegir procesador de pago | Como usuario, quiero seleccionar entre diversos procesadores de pago, para realizar la transacción con mi método preferido. | 5 |
| 16 | US06 | Consultar estado de pago | Como usuario, quiero verificar el estado de mi pago, para confirmar que mi suscripción está activa. | 3 |
| 17 | US02 | Actualizar perfil | Como usuario, quiero modificar los datos de mi perfil, para mantener mi información actualizada. | 3 |
| 18 | US04 | Cerrar sesión | Como usuario, quiero cerrar mi sesión activa, para proteger mi cuenta al dejar de usar la plataforma. | 1 |
| 19 | US01 | Inicio de sesión | Como usuario, quiero utilizar mi correo y contraseña, para ingresar a mi cuenta. | 3 |
| 20 | US03 | Autenticación en dos pasos | Como usuario, quiero habilitar la autenticación de dos pasos, para añadir una capa extra de seguridad a mi cuenta. | 8 |
| 21 | US17 | Bloquear contactos | Como usuario, quiero tener la opción de bloquear a otros usuarios en la mensajería, para evitar comunicaciones no deseadas o molestas. | 3 |
| 22 | US15 | Asistencia mediante IA | Como usuario, quiero interactuar con una IA de apoyo en la búsqueda, para recibir recomendaciones personalizadas y resolver dudas sobre los inmuebles. | 8 |

**Prioridad y sprint son campos distintos.** El número de orden representa el valor esperado para el producto, mientras que la clasificación MoSCoW indica necesidad funcional. La matriz siguiente documenta el sprint planificado y, cuando difiere, el sprint en que la historia se cerró: US01, US07 y US13 se cerraron en el Sprint 2, y US05 y US16 en el Sprint 3 (5.3.1 a 5.3.3). US19–US22 se planificaron y cerraron en el Sprint 4.

| **ID** | **Prioridad MoSCoW** | **Sprint planificado → cierre** |
| --- | --- | --- |
| US19 | Must | Sprint 4 |
| US11 | Should | Sprint 2 |
| US20 | Must | Sprint 4 |
| US21 | Must | Sprint 4 |
| US22 | Must | Sprint 4 |
| US12 | Could | Sprint 3 |
| US07 | Must | Sprint 1 → Sprint 2 |
| US13 | Must | Sprint 1 → Sprint 2 |
| US14 | Should | Sprint 2 |
| US16 | Must | Sprint 1 → Sprint 3 |
| US10 | Should | Sprint 2 |
| US18 | Could | Sprint 3 |
| US09 | Should | Sprint 3 |
| US08 | Should | Sprint 2 |
| US05 | Must | Sprint 1 → Sprint 3 |
| US06 | Should | Sprint 3 |
| US02 | Should | Sprint 2 |
| US04 | Must | Sprint 2 |
| US01 | Must | Sprint 1 → Sprint 2 |
| US03 | Should | Sprint 2 |
| US17 | Could | Sprint 3 |
| US15 | Could | Sprint 3 |

**Story Points por sprint:** planificados 21 / 27 / 28 / 29 y cerrados 0 / 38 / 38 / 29 en los Sprints 1 a 4. El Sprint 1 no registró aceptación de historias; sus cinco historias (21 SP) se cerraron en los Sprints 2 y 3. Ambos repartos suman los 105 Story Points del Product Backlog.

Estado al cierre del Sprint 4 (25 de noviembre de 2026): las 22 historias del Product Backlog (US01–US22, 105 Story Points según la estimación de la tabla anterior) quedaron implementadas y verificadas con pruebas automatizadas en los cinco microservicios y con recorridos E2E en el navegador. Las secciones 5.3.3 y 5.3.4 detallan la evidencia de los Sprints 3 y 4.

# Capítulo IV: Product Architecture Design

## 4.1 Design Concepts, ViewPoints & ER Diagrams

La arquitectura propuesta utiliza microservicios delimitados mediante Domain-Driven Design (Newman, 2021; Richardson, 2018). Cada servicio posee sus reglas de negocio, contratos de integración y almacenamiento. Dentro de los servicios se aplica Clean Architecture para separar el dominio de los mecanismos de comunicación, persistencia y despliegue.

El dominio financiero constituye el núcleo del producto. La autenticación, el catálogo inmobiliario, las cotizaciones y las notificaciones colaboran con ese núcleo mediante interfaces explícitas, sin incorporar las fórmulas de amortización en componentes de presentación o infraestructura.

### 4.1.1. Principles Statements

Se establecen cinco principios arquitectónicos que orientan la descomposición del sistema y la evaluación de sus decisiones.

| **ID** | **Principio** | **Declaración arquitectónica** | **Aplicación en CrediCasa** | **Evidencia de cumplimiento** |
| --- | --- | --- | --- | --- |
| PA-01 | Single Responsibility | Cada componente debe concentrar responsabilidades que cambien por una misma razón de negocio. | El simulador administra reglas financieras; cotizaciones administra propuestas y versiones; identidad administra autenticación y membresías. | Matriz de responsabilidades y ausencia de fórmulas financieras duplicadas en otros servicios. |
| PA-02 | Determinismo Matemático | Las mismas entradas y versiones de reglas deben producir el mismo resultado financiero canónico. | Toda simulación registra datos normalizados, convención temporal, política de redondeo, versión del motor y condiciones utilizadas. | Reejecución de escenarios y comparación de resultados financieros y hashes canónicos. |
| PA-03 | API-First | Los contratos se definen y revisan antes de desarrollar las integraciones. | APIs REST documentadas con OpenAPI; eventos documentados con esquemas versionados; errores y reglas de compatibilidad explícitos. | Contratos publicados, pruebas de contrato y revisión de cambios incompatibles. |
| PA-04 | Security by Design | La autorización, la minimización de datos y la protección de información forman parte del diseño inicial. | Autenticación centralizada; autorización por objeto y tenant en cada servicio; cifrado y auditoría de operaciones sensibles. | Matriz de permisos y pruebas negativas de acceso entre usuarios e inmobiliarias. |
| PA-05 | Autonomía de Datos | Cada bounded context administra sus datos y sus invariantes mediante su propio servicio. | Ningún microservicio consulta directamente tablas de otro; las referencias externas se resuelven mediante APIs, eventos o snapshots. | Credenciales separadas, restricciones locales y ausencia de joins entre bases de servicios. |

**Nota de alcance:** En la implementación del MVP, el aislamiento de acceso (PA-04) se aplica por propietario y participante mediante JWT HS256 propio en lugar de entidades Tenant y OIDC/PKCE (ver ADR-006 y ADR-007).

**Aplicación del determinismo.** La reproducibilidad financiera comprende importes, tasas, cronogramas e indicadores. Los identificadores técnicos y las fechas de registro pueden variar entre ejecuciones. Por ello, el hash financiero excluye metadatos operativos y se calcula sobre una representación canónica de entradas, reglas y resultados.

**Aplicación de la autonomía.** La independencia de datos no elimina la necesidad de consistencia. Las invariantes internas se protegen mediante transacciones ACID; los procesos entre servicios utilizan estados explícitos, idempotencia y consistencia eventual.

### 4.1.2. Approaches Statements Architectural Styles & Patterns

#### Estilo arquitectónico de microservicios

CrediCasa adopta microservicios para separar capacidades con reglas, riesgos y ritmos de cambio diferentes. El motor financiero requiere precisión decimal y validación matemática; el catálogo inmobiliario necesita búsqueda y administración de propiedades; las cotizaciones requieren conservación histórica; las notificaciones dependen de proveedores externos.

Esta separación permite desplegar cambios del motor financiero sin modificar necesariamente el catálogo o los canales de comunicación. También permite asignar recursos adicionales al simulador cuando aumenta la demanda, mientras la exportación y las notificaciones se procesan de forma asíncrona.

El estilo introduce costos operativos: comunicación de red, observabilidad distribuida, administración de contratos y tratamiento de fallos parciales. Para contenerlos, el diseño limita la descomposición inicial a cinco bounded contexts y evita crear un microservicio por entidad o por operación CRUD.

#### Domain-Driven Design

DDD permite organizar el sistema alrededor de conceptos del negocio y de un lenguaje ubicuo. Se distinguen los siguientes términos:

- **Escenario de simulación:** conjunto de entradas financieras que define una alternativa hipotecaria.

- **Cronograma:** secuencia de obligaciones, intereses, amortizaciones, seguros y saldos.

- **Condición financiera:** tasa, plazo, seguro, cargo y regla comercial de un producto identificado.

- **Cotización:** propuesta comercial construida a partir de una simulación y una propiedad.

- **Versión de cotización:** representación histórica inmutable de una propuesta.

- **Tenant:** ámbito de una inmobiliaria o espacio personal de un comprador.

El lenguaje diferencia la **cuota financiera**, compuesta por capital e intereses, del **pago total**, que incorpora seguros y cargos aplicables. Asimismo, distingue una propuesta referencial de una aprobación bancaria.

#### Clean Architecture

Cada servicio se organiza en cuatro capas:

1.  **Dominio:** entidades, value objects, invariantes y políticas de negocio.

2.  **Aplicación:** casos de uso, coordinación transaccional y puertos.

3.  **Adaptadores:** controladores REST, consumidores de eventos y repositorios.

4.  **Infraestructura:** bases de datos, RabbitMQ, almacenamiento de archivos y clientes externos.

Las dependencias del código apuntan hacia el dominio. En particular, el núcleo financiero no depende de Spring MVC, de una base de datos ni de RabbitMQ para ejecutar sus fórmulas.

#### Comunicación híbrida REST/Event-Driven

REST se utiliza cuando el solicitante necesita una respuesta inmediata: consultar una propiedad, ejecutar una simulación o recuperar una cotización.

La comunicación Event-Driven con RabbitMQ se utiliza para acciones desacopladas: notificar la emisión de una propuesta, generar documentos y propagar cambios de estado.

| **Operación** | **Mecanismo** | **Justificación** |
| --- | --- | --- |
| Ejecutar una simulación | REST síncrono | El usuario necesita resultados para ajustar y comparar parámetros. |
| Obtener una propiedad para cotizar | REST síncrono | Debe comprobarse su existencia, acceso y versión antes de emitir la propuesta. |
| Crear una versión de cotización | REST síncrono | El asesor necesita confirmación de la persistencia de la propuesta. |
| Generar PDF/XLSX | Evento asíncrono | La generación puede tardar y no debe prolongar la transacción comercial. |
| Enviar una notificación | Evento asíncrono | Un fallo del proveedor no debe invalidar una cotización persistida. |
| Informar una actualización de reglas | Evento asíncrono | Permite actualizar consumidores sin depender de una llamada simultánea. |

**Nota de reconciliación (TF1):** en el MVP la exportación PDF/XLSX es síncrona y cada ejecución se registra en export_jobs (ADR-003). Los eventos asíncronos implementados son credit.offer.issued.v1 y quotation.version.issued.v1, que quotation-deal-service publica mediante Transactional Outbox y communication-notification-service consume con Idempotent Inbox y DLQ; el evento de actualización de reglas queda en el Roadmap junto con los RuleSets (ADR-002).

Se adopta entrega **al menos una vez**. Los consumidores deben tolerar duplicados. RabbitMQ distingue las confirmaciones del productor de los acknowledgements del consumidor (RabbitMQ, s.f.); ambas participan en la confiabilidad, pero no sustituyen la idempotencia de negocio.

Para publicar eventos relacionados con cambios de negocio se utiliza **Transactional Outbox**: la actualización del agregado y el registro del evento se confirman en la misma transacción local (Richardson, 2018). Un publicador posterior remite el evento al broker.

#### API Gateway

El API Gateway constituye el punto de entrada para Web y Android. Sus responsabilidades son:

- Enrutar solicitudes.

- Validar tokens y aplicar controles generales de acceso.

- Limitar consumo y tamaño de solicitudes.

- Propagar identificadores de correlación.

- Estandarizar respuestas de infraestructura.

- Aplicar políticas CORS para el cliente Web.

El Gateway no ejecuta fórmulas, no modifica cotizaciones y no reemplaza la autorización dentro de los servicios. Cada microservicio comprueba los permisos sobre los objetos que administra.

### 4.1.3. Context Diagram

La vista C4 de nivel 1 (C4 Model, s.f.) delimita CrediCasa, sus usuarios y las dependencias externas relevantes. El contexto evita detalles de implementación y presenta las relaciones necesarias para comprender el alcance del producto.

![Ilustración de CrediCasa](Resources/capitulo-4/figura1_c4_context.png)

Figura 1 — Diagrama de contexto C4, nivel 1 (diseño v1.0). Código Mermaid en el Anexo A.

**Comprador.** Configura escenarios, revisa costos, compara alternativas y consulta propuestas compartidas con su cuenta.

**Asesor inmobiliario.** Selecciona propiedades, estructura financiamiento y emite cotizaciones versionadas dentro de su inmobiliaria.

**SBS.** Proporciona el marco normativo y fuentes públicas pertinentes. La actualización de reglas se realiza mediante revisión e incorporación controlada de documentos; no se presupone una API que apruebe simulaciones.

**RENIEC.** Representa una integración de validación de identidad condicionada a acceso autorizado. En TB2 puede utilizarse un adaptador simulado identificado como tal. Esta integración no acredita propiedad ni situación registral de un inmueble.

**Pasarela de Pagos.** Procesa suscripciones de CrediCasa. No participa en el desembolso ni en el cobro del crédito hipotecario.

**Notificaciones.** Provee canales transaccionales. Deben distinguirse los estados de solicitud, aceptación del proveedor y entrega confirmada.

**Vista de contexto actualizada (v2.0)**

Al cierre del TF1 el contexto incorpora los sistemas externos que se integraron en los Sprints 3 y 4: el registro SUNARP para la verificación de partidas y las pasarelas de pago en modo sandbox. Las tasas bancarias se consultan mediante una capa anticorrupción protegida por Resilience4j.

![Figura 1b — Contexto del sistema v2.0 con SUNARP, pasarelas sandbox y proveedores bancarios.](Resources/tf1/word-46b572c25669.png)

*Figura 1b — Contexto del sistema v2.0 con SUNARP, pasarelas sandbox y proveedores bancarios.*

### 4.1.4. Approach Driven ViewPoints Diagrams

#### Vista C4 de nivel 2: contenedores

La vista de contenedores identifica aplicaciones, servicios, broker y almacenes. El término “contenedor C4” representa una unidad ejecutable o almacén de datos; no implica que cada elemento sea necesariamente un contenedor Docker.

![Ilustración de CrediCasa](Resources/capitulo-4/figura2a_c4_containers_core.png)

Figura 2a — Contenedores: canales, servicios y bases propietarias.

![Ilustración de CrediCasa](Resources/capitulo-4/figura2b_c4_containers_integrations.png)

Figura 2b — Contenedores: integraciones, eventos y notificaciones. Modelo completo en el Anexo A. Nota TF1: vista de diseño v1.0; en la implementación, Notification es communication-notification-service en Java 21/Spring Boot 3.3 (ADR-004).

El procesamiento de exportaciones se realiza mediante un worker perteneciente al bounded context de cotizaciones. Puede desplegarse en un proceso independiente del API para aislar consumo de CPU y memoria, conservando la misma propiedad funcional.

La interacción con pagos se encapsula inicialmente en un módulo de suscripciones de Identity & Access. Si su alcance aumenta, puede evaluarse un bounded context específico de facturación mediante un ADR posterior.

#### Mapeo de bounded contexts

| **Bounded context** | **Responsabilidades** | **Agregados o conceptos principales** | **Interfaces** |
| --- | --- | --- | --- |
| Identity & Access | Identidad, autenticación, MFA, membresías, roles y acceso a la plataforma. | User, Tenant, Membership, Session. | OIDC/OAuth 2.0; consulta de membresías; eventos de cambios de acceso. |
| Mortgage Pricing & Simulator | Condiciones financieras, conversión de tasas, cronogramas y evaluación de costos. | SimulationScenario, FinancialProductVersion, RuleSet, AmortizationSchedule. | API de simulaciones; lectura autorizada de snapshots; eventos de publicación de reglas. |
| Property & Project | Proyectos, propiedades, precios publicados y disponibilidad comercial. | Project, Property. | API de catálogo; consulta de versión de propiedad. |
| Quotation & Deal | Propuestas comerciales, versiones, snapshots, estados y exportación. | Quotation, QuotationVersion, Deal, ExportJob. | API de cotizaciones; eventos de emisión y exportación. |
| Notification | Preferencias de canal, solicitudes de envío, reintentos y confirmaciones. | NotificationRequest, DeliveryAttempt. | Consumo de eventos; adaptadores de proveedores; callbacks verificados. |

**La tabla anterior es el diseño v1.0. En la versión 2.0 cada bounded context es un microservicio con su propia base; Identity & Access no gestiona tenants ni membresías (ADR-006, ADR-007) y Property & Project se implementó sin la entidad Project.**

#### Mapeo de bounded contexts implementado (v2.0)

| **Microservicio (v2.0)** | **Responsabilidades** | **Agregados implementados** | **Interfaces implementadas** |
| --- | --- | --- | --- |
| identity-subscription-service (:8081, identity\_db) | Registro, perfil, inicio y cierre de sesión con JWT, segundo factor TOTP, suscripciones y pasarelas sandbox; API interna de cuentas. | Account, Subscription, SubscriptionPlan, PaymentRecord. | /api/v1/auth, /api/v1/users/me, /api/v1/users/me/two-factor, /api/v1/payments, /api/v1/subscriptions/status; /api/v1/internal/accounts y /api/v1/internal/tokens/status. |
| property-catalog-service (:8082, property\_db) | Catálogo de propiedades del asesor, filtros, legitimidad registral SUNARP y asistente de recomendación. | Property, PropertyLegitimacyReport, AiPropertyRecommendation. | /api/v1/properties, /api/v1/ai; /api/v1/internal/properties. |
| mortgage-pricing-service (:8083, pricing\_db) | Simulación con método francés, TEA/TNA, gracia, balón, prepagos, métricas, historial, comparador y referencias bancarias con circuit breaker. | Quotation, Installment, FinancialMetrics, RateTerms, ScenarioComparison, BankRateBenchmark. | /api/v1/simulations, /api/v1/banking/benchmarks. |
| quotation-deal-service (:8084, quotation\_db) | Ofertas del asesor al comprador, versiones inmutables con SHA-256, exportación PDF/XLSX y publicación de eventos por Transactional Outbox. | CreditOffer, QuotationVersion, ExportJob, OutboxEvent. | /api/v1/offers y subrecursos; publica credit.offer.issued.v1 y quotation.version.issued.v1. |
| communication-notification-service (:8085, communication\_db) | Avisos de ofertas, conversaciones entre participantes, bloqueo de usuarios y exportación de transcripciones. | OfferNotification, Conversation, ChatMessage, UserBlock, InboxEntry. | /api/v1/notifications, /api/v1/messages; consume los eventos con Idempotent Inbox y DLQ. |

#### Relaciones estratégicas de DDD

**Pricing → Quotation.** Pricing publica un contrato estable de resultado financiero. Quotation conserva un snapshot de ese resultado. No interpreta nuevamente las fórmulas.

**Property → Quotation.** Property proporciona información comercial versionada. Quotation copia los datos necesarios para mantener la propuesta aunque cambie el catálogo.

**Identity → otros contextos.** Identity proporciona identidad y membresía mediante contratos de seguridad. Cada contexto determina si ese principal puede ejecutar la operación sobre su objeto.

**Quotation → Notification.** Quotation publica hechos comerciales. Notification traduce esos hechos en mensajes y administra la entrega.

**Sistemas externos → adaptadores.** Los contratos de RENIEC, pagos y proveedores de mensajes se aíslan mediante Anti-Corruption Layers. Una modificación del proveedor debe afectar principalmente al adaptador correspondiente.

#### Vista de aislamiento por tenant

Toda información privada pertenece a un ámbito de acceso. En B2B, el tenant representa una inmobiliaria. En B2C, puede representar un espacio personal. Compartir una propuesta con un comprador requiere un permiso explícito, revocable y auditable.

El tenantId enviado por el cliente nunca se acepta sin validación. El servicio lo obtiene o contrasta con el contexto autenticado y verifica la membresía. Las consultas incluyen filtros de tenant y, cuando corresponda, propietario o permiso de compartición.

**Nota de implementación (TF1):** el MVP no implementa la entidad Tenant. El aislamiento se aplica por propietario y por participante (owner_id, issuer_id/recipient_id, participant_a_id/participant_b_id), tomando el identificador del JWT validado. La decisión y su alcance se registran en ADR-006; esta vista describe el diseño objetivo para la fase B2B multi-inmobiliaria.

**Vistas implementadas en la versión 2.0**

Las vistas siguientes corresponden a la implementación del Sprint 4: cinco microservicios Spring Boot detrás de api-gateway, una librería compartida (credicasa-shared-kernel), PostgreSQL con una base por servicio y RabbitMQ para los eventos entre cotizaciones y notificaciones. Las vistas de proceso y de desarrollo siguen el modelo 4+1.

![Figura 2c — Contenedores v2.0: SPA, API Gateway, cinco microservicios, PostgreSQL y RabbitMQ.](Resources/tf1/word-3ad0afe9a605.png)

*Figura 2c — Contenedores v2.0: SPA, API Gateway, cinco microservicios, PostgreSQL y RabbitMQ.*

![Figura 2d — Componentes de los cinco bounded contexts implementados.](Resources/tf1/word-aa2443dc214a.png)

*Figura 2d — Componentes de los cinco bounded contexts implementados.*

![Figura 2e — Vista de proceso (4+1): emisión de oferta, evento y notificación.](Resources/tf1/word-1449758434b6.png)

*Figura 2e — Vista de proceso (4+1): emisión de oferta, evento y notificación.*

![Figura 2f — Vista de desarrollo (4+1): módulos Maven y dependencias permitidas.](Resources/tf1/word-10241543d72a.png)

*Figura 2f — Vista de desarrollo (4+1): módulos Maven y dependencias permitidas.*

**Mapa de vistas 4+1**

La tabla relaciona cada vista del modelo 4+1 con las figuras del informe que la representan.

| **Vista 4+1** | **Artefactos del informe** |
| --- | --- |
| Lógica | Fig. 6 (Strategy y Factory Method, diseño v1.0), Fig. 6b (clases consolidadas v2.0) y diagramas entidad-relación de 4.1.5 (Fig. 3a a 3f). |
| Proceso | Fig. 2e (emisión de oferta, evento y notificación), Fig. 4 (acceso autorizado a una cotización) y Fig. 8a/8b (emisión y exportación). |
| Desarrollo | Fig. 2f (módulos Maven y dependencias permitidas), verificada por las reglas ArchUnit (35/35). |
| Física | Fig. 5.11 (despliegue contenerizado de diez contenedores) y Fig. 5.40 (arquitectura en Microsoft Azure, 5.4.1). |
| Escenarios (+1) | QA-01 a QA-04 (4.2) y US19 a US22 (3.2), contrastados en los experimentos de 5.3.4.4. |

### 4.1.5. Relational/Non Relational Database Diagram

#### Estrategia de persistencia

Se propone PostgreSQL para los datos transaccionales. Los escenarios, cronogramas y versiones de cotización requieren restricciones, relaciones internas y atomicidad.

Los snapshots financieros se almacenan en JSONB dentro de registros relacionales. Esto permite preservar estructuras versionadas sin renunciar a transacciones ACID. Los archivos PDF y XLSX se almacenan en un repositorio de objetos privado; sus metadatos y estados permanecen en Quotation DB.

No se introduce inicialmente una base documental independiente porque el caso de uso puede resolverse con almacenamiento relacional y JSONB.

#### Diagrama entidad-relación

El diagrama representa el modelo integrado del dominio. Las relaciones entre contextos son **referencias lógicas**, no claves foráneas físicas entre bases de datos.

El modelo integrado se presenta por bases propietarias para facilitar su lectura. Las referencias a otros contextos son lógicas; el código completo se conserva en el Anexo A.

![Ilustración de CrediCasa](Resources/capitulo-4/figura3_er_identity.png)

Figura 3a — Diagrama entidad-relación (diseño v1.0): identidad y membresías.

![Ilustración de CrediCasa](Resources/capitulo-4/figura3_er_property.png)

Figura 3b — Diagrama entidad-relación (diseño v1.0): proyectos y propiedades.

![Ilustración de CrediCasa](Resources/capitulo-4/figura3_er_pricing_products.png)

Figura 3c — Diagrama entidad-relación (diseño v1.0): pricing, productos.

![Ilustración de CrediCasa](Resources/capitulo-4/figura3_er_pricing_schedule.png)

Figura 3d — Diagrama entidad-relación (diseño v1.0): pricing, cronograma.

![Ilustración de CrediCasa](Resources/capitulo-4/figura3_er_quotations.png)

Figura 3e — Diagrama entidad-relación (diseño v1.0): cotizaciones y exportaciones.

**Interpretación de relaciones.** Las líneas continuas representan relaciones locales. Las líneas discontinuas representan asociaciones lógicas entre servicios. Una simulación puede ejecutarse sin una propiedad seleccionada; una cotización comercial requiere identificar la propiedad propuesta.

#### Tipos y restricciones físicas

| **Elemento** | **Especificación propuesta** |
| --- | --- |
| Identificadores | UUID. |
| Importes contabilizados | NUMERIC(19,2). |
| Tasas | NUMERIC(24,16), expresadas como fracción decimal. |
| Valores intermedios | BigDecimal con precisión de 34 dígitos; no se redondean prematuramente a centavos. |
| Fechas de vencimiento | DATE. |
| Instantes operativos | TIMESTAMPTZ, almacenados en UTC. |
| Moneda | Restricción CHECK para PEN o USD. |
| Secuencia del cronograma | UNIQUE(simulation\_id, installment\_number). |
| Versiones de cotización | UNIQUE(quotation\_id, version\_number). |
| Membresías | UNIQUE(tenant\_id, user\_id). |
| Principal y plazo | Principal mayor que cero y plazo dentro del rango admitido por el producto. |
| Control de concurrencia | row\_version para optimistic locking. |

La información ampliada de versiones y políticas se conserva en snapshots JSONB. Los campos utilizados en búsquedas y restricciones se mantienen también en columnas tipadas.

#### Integridad y conservación histórica

El escenario y sus filas de cronograma se persisten en una transacción local. La cotización, su versión emitida y su evento outbox se persisten en otra transacción local del servicio de cotizaciones.

No se emplean transacciones distribuidas entre Pricing y Quotation. Antes de confirmar la propuesta, Quotation obtiene un resultado autorizado, comprueba su integridad y copia el snapshot.

Las versiones emitidas no se actualizan. Una modificación origina una nueva versión. La conservación histórica debe coexistir con políticas de retención, minimización y tratamiento de datos personales; no justifica almacenar información identificatoria indefinidamente.

**Modelo implementado: una base de datos por microservicio**

En la versión 2.0 cada microservicio administra su propia base PostgreSQL 16 con un usuario y migraciones Flyway independientes. Las referencias entre contextos se guardan como UUID lógicos y se validan por la API interna; no existen claves foráneas entre bases (PA-05, ADR-001).

![Ilustración de CrediCasa](Resources/tf1/word-d92c77ed6652.png)

<span id="_Toc246866071" class="anchor"></span>*Figura 3f — Modelo relacional Database-per-Service: cinco bases aisladas sin claves foráneas cruzadas.*

### 4.1.6. Design Patterns

#### Strategy Pattern para algoritmos de amortización

Se define la interfaz AmortizationStrategy, que recibe un escenario normalizado y devuelve un cronograma financiero.

La implementación inicial FrenchOrdinaryStrategy aplica el Método Francés Vencido Ordinario. Las variantes de gracia y pagos extraordinarios se expresan mediante políticas que colaboran con la estrategia, evitando una proliferación de clases para cada combinación de parámetros.

El patrón permite sustituir un algoritmo completo cuando exista una necesidad de negocio validada. CrediCasa mantiene el método francés como alcance del núcleo solicitado.

**Justificación:** separa el algoritmo de los casos de uso, permite pruebas aisladas y evita condicionales de selección distribuidos en controladores.

#### Factory Method para cronogramas

Se utiliza un creador abstracto ScheduleCreator con el método fábrica createScheduleBuilder(). El creador concreto FrenchScheduleCreator devuelve un constructor de cronogramas compatible con la estrategia francesa.

El creador administra el proceso común de preparación; el objeto creado administra la construcción del cronograma. Los productos resultantes incorporan moneda, precisión, reglas temporales y política de redondeo.

**Justificación:** centraliza la creación de objetos coherentes y evita que los clientes ensamblen cronogramas con políticas incompatibles. Una clase con un único método estático de selección sería una fábrica simple; la propuesta utiliza un método de creación redefinible para conservar la semántica de Factory Method.

#### Repository Pattern para persistencia

Las interfaces SimulationRepository y QuotationRepository pertenecen al límite de aplicación/dominio. Sus implementaciones utilizan PostgreSQL.

Los repositorios trabajan con agregados: no obligan a los casos de uso a conocer tablas ni sentencias SQL. La unidad de trabajo confirma el escenario completo o la versión de cotización junto con su outbox.

**Justificación:** desacopla persistencia, facilita pruebas y concentra el acceso autorizado a los agregados. Los métodos filtran por el ámbito de propietario o participante obtenido del JWT validado en el MVP (ADR-006) y están preparados para incorporar el ámbito de tenant en la fase B2B multi-inmobiliaria.

#### Circuit Breaker con Resilience4j

Los adaptadores Java de APIs externas utilizan Resilience4j (Resilience4j, s.f.). El circuito transita por los estados CLOSED, OPEN y HALF_OPEN según los resultados y umbrales configurados.

Configuración inicial propuesta para una consulta externa:

| **Parámetro** | **Valor inicial** |
| --- | --- |
| Ventana por número de llamadas | 20 |
| Mínimo de llamadas para evaluar | 10 |
| Umbral de fallos | 50 % |
| Tiempo en OPEN | 30 segundos |
| Llamadas de prueba en HALF\_OPEN | 3 |
| Timeout por consulta | 1 segundo |

Estos valores deben ajustarse mediante pruebas y contratos del proveedor. El Circuit Breaker se complementa con timeout y bulkhead; por sí solo no limita duración ni concurrencia.

**Fallback por operación:**

• Condiciones referenciales: utilizar una versión previamente validada y permitida por la política de vigencia, identificando su fecha y fuente.

• RENIEC: registrar PENDING_VERIFICATION; no afirmar identidad validada.

• Pagos: registrar estado pendiente de conciliación; no conceder una suscripción pagada por un timeout.

• Notificaciones: conservar el envío para reintento.

Los fallback no crean resultados positivos ficticios ni modifican el costo financiero para ocultar un fallo.

### 4.1.7. Tactics

Las tácticas se seleccionan del catálogo de tácticas por atributo de calidad (Bass et al., 2021) y se vinculan con los escenarios QA-01 a QA-04 de 4.2; las notas de reconciliación indican cómo se implementó cada una en el MVP.

| **Atributo** | **Táctica** | **Aplicación concreta** | **Compromiso o costo** | **Verificación** |
| --- | --- | --- | --- | --- |
| Rendimiento | Reducir dependencias del camino crítico | Calcular con reglas locales versionadas, sin consultas externas durante el motor. | Requiere gestión explícita de vigencia. | Medición de latencia e inspección de trazas. |
| Rendimiento | Limitar demanda | Rate limiting y límite de períodos y tamaño del escenario. | Solicitudes excesivas reciben rechazo controlado. | Pruebas de saturación y respuestas 429. |
| Rendimiento | Procesamiento asíncrono | Generar PDF/XLSX mediante jobs. | El archivo no está disponible inmediatamente. | Tiempo de finalización y estados del job. |
| Rendimiento | Caché selectiva | Cachear condiciones públicas por versión. | Riesgo de datos desactualizados si la clave es incompleta. | Pruebas de invalidación y versionado. |
| Disponibilidad | Detección y contención de fallos | Timeout, Circuit Breaker y bulkhead en adaptadores. | Mayor configuración operativa. | Inyección de fallos externos. |
| Disponibilidad | Persistencia de mensajes | Outbox, colas durables y confirmaciones. | Almacenamiento y procesamiento adicional. | Reinicios y recuperación de eventos. |
| Disponibilidad | Recuperación idempotente | Deduplicación por eventId y clave de negocio. | Requiere tabla inbox o registro equivalente. | Reentrega deliberada de mensajes. |
| Disponibilidad | Redundancia | Réplicas de servicios sin estado y respaldo de datos. | Costo de infraestructura. | Failover y restauración documentada. |
| Seguridad | Autorización por objeto | Validar tenant, rol y permiso sobre cotización y archivo. | Evaluación adicional por operación. | Pruebas de IDOR/BOLA. |
| Seguridad | Mínimo privilegio | Usuarios de base y permisos de broker por servicio. | Administración de credenciales. | Revisión de permisos. |
| Seguridad | Protección de información | TLS, cifrado en reposo y almacenamiento privado. | Gestión de claves. | Inspección de configuración y acceso. |
| Seguridad | Auditoría | Registrar actor, operación, versión y correlación. | Retención y protección de logs. | Reconstrucción de una operación. |
| Modificabilidad | Encapsular reglas variables | RuleSets y políticas de seguros versionadas. | Mayor disciplina de publicación. | Incorporación de una regla sin alterar contextos ajenos. |
| Modificabilidad | Estabilizar interfaces | OpenAPI y eventos con compatibilidad explícita. | Administración de versiones. | Pruebas de contrato. |
| Modificabilidad | Aislar proveedores | Anti-Corruption Layers. | Código de adaptación adicional. | Sustitución de un proveedor por un mock. |
| Verificabilidad | Controlar entradas | Núcleo puro sin reloj ni llamadas de red implícitas. | Más parámetros explícitos. | Repetición de casos financieros. |
| Verificabilidad | Observar decisiones | Versiones, hash y diagnósticos del solver. | Datos técnicos adicionales. | Reejecución y comparación. |
| Verificabilidad | Comprobar invariantes | Balance, pagos, monotonicidad esperada y saldo final. | Desarrollo de un oráculo independiente. | Pruebas de propiedades y casos de referencia. |

**Nota de reconciliación (TF1):** La táctica «Autorización por objeto» se describe aquí según el diseño v1.0. En el MVP se implementó validando el propietario o participante del recurso y el rol obtenidos del JWT HS256 propio, sin entidades Tenant ni permisos por inmobiliaria (ADR-006 y ADR-007). Las operaciones publicadas y sus contratos se detallan en 5.3.4.5. Del mismo modo, la táctica «Procesamiento asíncrono» de exportaciones se implementó de forma síncrona con registro en export_jobs (ADR-003).

## 4.2. Architectural Drivers

Los architectural drivers son los requisitos que tienen una influencia significativa sobre la estructura del sistema. Para CrediCasa se consideran el propósito del diseño, las funciones principales, los escenarios de calidad, las restricciones y las inquietudes arquitectónicas.

| **Categoría** | **Identificadores** |
| --- | --- |
| Funcionalidad principal | US19 a US22 |
| Escenarios de calidad | QA-01 a QA-04 |
| Restricciones | CON-01 a CON-06 |
| Inquietudes arquitectónicas | AC-01 a AC-05 |

### 4.2.1. Design Purpose

El propósito del diseño es establecer una arquitectura implementable que permita simular y comparar créditos hipotecarios con resultados reproducibles y transformar esos resultados en propuestas comerciales versionadas.

El diseño debe proporcionar:

1\. Un núcleo financiero independiente de presentación y persistencia.

2\. Contratos explícitos entre capacidades de negocio.

3\. Protección de información personal y comercial.

4\. Conservación de la evidencia utilizada en cada propuesta.

5\. Adaptación controlada a cambios de reglas y condiciones.

6\. Criterios medibles para evaluar rendimiento, seguridad y recuperación.

Para TB2, el resultado arquitectónico comprende límites de servicios, modelos de datos, interfaces, decisiones ADR y criterios de validación. La arquitectura no demuestra por sí misma que las métricas se hayan alcanzado; estas se comprueban con la implementación.

### 4.2.2. Primary Functionality

Las cuatro historias conductoras corresponden a US19–US22 del catálogo 3.2 y del Product Backlog 3.4. Estas capacidades financieras guiaron las tres iteraciones de ADD y fueron implementadas y verificadas en el Sprint 4 (sección 5.3.4). La tabla de equivalencias conserva los antiguos alias (HU-ARQ-01 a HU-ARQ-04) para trazabilidad con entregas previas.

| **ID** | **Historia conductora** | **Criterios de aceptación esenciales** | **Relación con el catálogo 3.2** |
| --- | --- | --- | --- |
| **Alias anterior** | **ID del catálogo** | **Capacidad financiera propuesta** |  |
| US19 | Como comprador, deseo simular un crédito en PEN o USD con tasa nominal o efectiva, para conocer su cronograma y pago total. | Conversión de tasas explícita; método francés; desglose de seguros; rechazo de entradas incompatibles; saldo final conciliado. | E07 / US19: cálculo financiero; US11 mantiene la visualización del crédito ofrecido. |
| US20 | Como comprador, deseo comparar escenarios con gracia y pagos extraordinarios utilizando TCEA, VAN y TIR, para evaluar su costo desde mi perspectiva. | Mismas bases temporales; moneda identificada; flujos completos; diagnóstico de indicadores no calculables; reglas visibles. | E07 / US20: comparación financiera; US13 y US14 mantienen búsqueda y filtros de inmuebles. |
| US21 | Como asesor inmobiliario, deseo emitir y versionar una cotización vinculada a una propiedad, para conservar las condiciones propuestas a cada cliente. | Snapshot inmutable; autor y fecha; vigencia; cambio mediante nueva versión; aislamiento de tenant. | E08 / US21: propuesta versionada; US07 mantiene el registro del inmueble. |
| US22 | Como asesor inmobiliario, deseo exportar y compartir una versión de cotización en PDF y XLSX, para explicar la propuesta y dar seguimiento a su entrega. | Ambos formatos usan el mismo snapshot; estados de exportación y envío; reintentos sin duplicar versiones; acceso autorizado. | E08 / US22: cotización en PDF y XLSX y seguimiento; US12 mantiene descarga del cronograma XLSX. |
| HU-ARQ-01 | US19 | Simular crédito |  |
| HU-ARQ-02 | US20 | Comparar escenarios |  |
| HU-ARQ-03 | US21 | Versionar cotización |  |
| HU-ARQ-04 | US22 | Exportar y compartir cotización |  |

La identidad y la autorización son dependencias transversales de estas historias. Otras capacidades del TB1 pueden conservarse en el product backlog sin convertirse en drivers de las tres iteraciones desarrolladas.

### 4.2.3. Quality Attribute Scenarios

Los escenarios siguientes incluyen las seis partes estándar y definen medidas verificables.

#### QA-01. Rendimiento del cálculo financiero

| **Parte** | **Especificación** |
| --- | --- |
| Fuente del estímulo | Comprador o asesor autenticado. |
| Estímulo | Envía un escenario válido de hasta 360 períodos mensuales, con gracia, seguros y pagos extraordinarios. |
| Artefacto | Endpoint de cálculo de Mortgage Pricing & Simulator Service. |
| Entorno | Operación estable, servicio precalentado, reglas locales; instancia de referencia de 2 vCPU y 4 GiB; carga sostenida de 20 solicitudes por segundo. |
| Respuesta | Normaliza entradas, calcula cronograma e indicadores y devuelve el resultado sin consultar proveedores externos. |
| Medida de respuesta | Latencia p95 menor de 400 ms y p99 menor de 800 ms en una prueba de 15 minutos; errores técnicos menores de 0,5 %. |

**Nota de verificación (TF1):** el escenario de diseño se mantiene (p95 \< 400 ms y p99 \< 800 ms durante 15 minutos). El experimento k6 de 5.3.4 aplicó un umbral más estricto para p95 (\< 350 ms; p99 \< 800 ms) en una fase sostenida de 60 s, precedida por una fase inicial de 15 s, en un equipo local de laboratorio (Intel Core i5-14400 de 16 hilos lógicos, 31.8 GiB de RAM y Windows 10 Pro), con medición extremo a extremo a través de api-gateway. La corrida de 15 minutos sobre la instancia de referencia se ejecutará en el entorno Azure.

La latencia se mide desde la recepción HTTP en Pricing hasta completar su respuesta. Excluye Internet, el cliente, exportaciones y persistencia opcional del escenario. El tiempo extremo a extremo se registra como una métrica adicional.

#### QA-02. Disponibilidad mediante degradación controlada

| **Parte** | **Especificación** |
| --- | --- |
| Fuente del estímulo | Proveedor externo consultado por un adaptador de condiciones referenciales. |
| Estímulo | Presenta timeouts o errores de servidor que superan el umbral del circuito. |
| Artefacto | Adaptador externo y resolución de condiciones utilizadas en una simulación. |
| Entorno | Operación normal con una versión local previamente validada y permitida por su política de vigencia. |
| Respuesta | Abre el circuito, utiliza la versión local y comunica fuente, fecha y condición de fallback. Si no existe una versión permitida, devuelve indisponibilidad controlada. |
| Medida de respuesta | Timeout máximo de 1 segundo en CLOSED; en OPEN, selección del fallback en menos de 100 ms p95; ninguna respuesta etiqueta datos desactualizados como actuales. |

**Nota de verificación (TF1):** el experimento de caos de 5.3.4.4 detuvo external-bank-mock y verificó la transición CLOSED → OPEN (60 % de fallos), el fallback FALLBACK_CACHED con P95 de 5.3 ms (umbral 100 ms), el TimeLimiter de 1 s, el etiquetado de la fuente en X-Data-Source y la recuperación OPEN → HALF_OPEN → CLOSED; también emitió una oferta con communication-notification-service detenido y comprobó la entrega de exactamente una notificación al reiniciarlo (8/8 comprobaciones). La caída se mantuvo solo lo necesario para esas comprobaciones; la caída sostenida de diez minutos queda para el entorno Azure.

La prueba debe incluir una caída de al menos diez minutos y comprobar que las simulaciones con parámetros locales continúan disponibles. La verificación de identidad y el pago no utilizan un fallback de aprobación.

#### QA-03. Seguridad contra IDOR/BOLA

| **Parte** | **Especificación** |
| --- | --- |
| Fuente del estímulo | Usuario autenticado sin permiso sobre el recurso solicitado. |
| Estímulo | Sustituye IDs de cotizaciones, simulaciones, versiones o archivos por IDs de otro usuario. |
| Artefacto | APIs y mecanismos de descarga de Pricing y Quotation. |
| Entorno | Operación normal con varias cuentas de comprador y de asesor, cada una con recursos propios (aislamiento por propietario y participante, ADR-006). |
| Respuesta | Comprueba permisos sobre cada objeto; rechaza lectura y modificación; registra el intento sin revelar datos sensibles. |
| Medida de respuesta | El 100 % de casos negativos de la matriz de pruebas se rechaza; cero lecturas, modificaciones o descargas no autorizadas; evento de auditoría correlacionado para cada rechazo. |

**Nota de verificación (TF1):** el aislamiento se aplica por propietario y participante (ADR-006), no por inmobiliaria. Newman ejecutó 20 vectores BOLA/IDOR (Open Worldwide Application Security Project \[OWASP\], 2023), BFLA, JWT inválido o revocado, API interna y path traversal (20/20 solicitudes y 21/21 aserciones aprobadas, sin fugas de datos ni trazas de pila), y las suites \*AdversarialIT de cada servicio repiten esos casos en cada build. El registro \[SECURITY-AUDIT\] cubre los rechazos de suscripciones, legitimidad registral y mensajería; los demás rechazos se registran con su correlationId en el formato RFC 7807, sin un evento de auditoría propio.

La autenticación no acredita acceso a cualquier objeto. OWASP exige controles de autorización en las operaciones que reciben identificadores; utilizar UUID tampoco sustituye esos controles.

#### QA-04. Modificabilidad frente a cambios regulatorios

| **Parte** | **Especificación** |
| --- | --- |
| Fuente del estímulo | Responsable de cumplimiento y analista financiero. |
| Estímulo | Solicita incorporar una disposición aplicable que modifica una regla de seguro, cargo o presentación del costo. |
| Artefacto | RuleSet, políticas financieras y pruebas de Pricing. |
| Entorno | Plataforma operativa con cotizaciones históricas y contratos públicos vigentes. |
| Respuesta | Crea una nueva versión, valida casos de referencia y activa su vigencia sin sobrescribir resultados históricos. |
| Medida de respuesta | Para un cambio compatible con las extensiones previstas: implementación y validación técnica en un máximo de dos días hábiles desde la recepción de una especificación aprobada; cambios limitados a Pricing y sus pruebas; cero modificaciones de snapshots emitidos. |

**Nota de verificación (TF1):** el experimento de 5.3.4.4 verificó la parte estructural del escenario: una dependencia ilegal del dominio de mortgage-pricing-service hacia application.dto hizo fallar la regla en 2.34 s (2 violaciones) y el build terminó en FAILURE (11.45 s) y, al revertirla, las siete reglas volvieron a aprobarse. Los RuleSets versionados de ADR-002 aún no existen (fase 2 del Roadmap), por lo que el plazo de dos días hábiles para un cambio regulatorio no se ha medido con un caso real.

El umbral excluye interpretación legal y aprobación de la especificación. Un cambio que exija nuevas capacidades o un contrato incompatible requiere una estimación y revisión arquitectónica propias.

### 4.2.4. Constraints

| **ID** | **Restricción** | **Implicación arquitectónica** |
| --- | --- | --- |
| CON-01 | Transparencia conforme al marco financiero peruano aplicable (SBS, 2017). | Registrar condiciones, fuentes, vigencias y componentes del costo; gestionar reglas versionadas. |
| CON-02 | Protección de datos personales. | Minimización, control de acceso, retención y tratamiento conforme a base jurídica identificada. |
| CON-03 | Plataforma Docker/Spring Boot (Java 21). | Servicios Java 21/Spring Boot 3.3 para todos los bounded contexts, incluido communication-notification-service (enmienda ADR-004); despliegue reproducible con Docker Compose y, en la nube, con Azure Container Apps. |
| CON-04 | Precisión decimal y convención 30/360 del proyecto. | BigDecimal, políticas de redondeo y períodos normalizados explícitos. |
| CON-05 | Integridad ACID local. | Persistencia atómica de agregados y outbox; consistencia eventual entre servicios. |
| CON-06 | Integraciones sujetas a acceso real y autorizado. | Adaptadores y mocks diferenciados; ninguna capacidad depende de una API pública no confirmada. |

#### Restricciones normativas

El Reglamento de Gestión de Conducta de Mercado del Sistema Financiero, aprobado mediante Resolución SBS N.º 3274-2017 y sus modificatorias, constituye una referencia para el tratamiento transparente de condiciones financieras. Su aplicabilidad concreta depende del rol de CrediCasa y de las entidades participantes; una plataforma de simulación no adquiere automáticamente la condición de entidad supervisada.

La TCEA representa el costo del crédito considerando los componentes aplicables al cliente. El motor conserva una política explícita de inclusión y exclusión de flujos, sustentada en las condiciones del producto y la normativa pertinente. No incorpora indiscriminadamente cualquier gasto asociado a la compra de una vivienda.

La Resolución SBS N.º 00890-2025 modificó disposiciones sobre el seguro de desgravamen. Esta evolución confirma la necesidad de versionar políticas y evitar reglas generales aplicadas a todos los créditos sin distinguir el producto.

El tratamiento de datos considera la Ley N.º 29733 y su reglamento aprobado mediante Decreto Supremo N.º 016-2024-JUS (Congreso de la República del Perú, 2011; Ministerio de Justicia y Derechos Humanos, 2024). La arquitectura debe facilitar el ejercicio de derechos, la seguridad y la administración de retención según las obligaciones aplicables.

El método francés y la convención 30/360 son restricciones financieras del proyecto. No se presentan como la única modalidad legalmente admitida para cualquier crédito hipotecario peruano.

#### Restricciones técnicas

• Los servicios financieros y transaccionales se desarrollan en Spring Boot.

• communication-notification-service se implementó en Java 21/Spring Boot 3.3 (enmienda ADR-004) y no recalcula importes.

• Docker encapsula la ejecución y la configuración por ambiente.

• PostgreSQL conserva los datos transaccionales.

• RabbitMQ administra los eventos y trabajos asíncronos.

• Los importes y tasas se transmiten como cadenas decimales, junto con moneda y semántica.

• Los clientes presentan los resultados del servidor y no generan cronogramas oficiales mediante aritmética binaria.

#### Restricciones ACID

La atomicidad se aplica al límite de cada servicio. Una caída del broker no debe revertir una cotización confirmada: el evento queda pendiente en outbox.

Una consulta fallida a Pricing antes de obtener el snapshot impide emitir la cotización. Una caída posterior de notificaciones no invalida la versión ya emitida.

### 4.2.5. Architectural Concerns

#### AC-01. Auditoría de fórmulas

Cada escenario debe identificar:

• Entradas originales y normalizadas.

• Tipo de tasa y período de capitalización.

• Convención temporal.

• Versión del motor y RuleSet.

• Políticas de seguros, cargos y redondeo.

• Resultado y hash financiero.

• Estado, tolerancias y método del solver.

La auditoría debe reconstruir el cálculo sin depender de condiciones bancarias actuales.

#### AC-02. Ajuste del saldo final

El redondeo de pagos y componentes puede producir diferencias acumuladas. Se conserva precisión extendida en el cálculo y se construye después un cronograma monetario consistente.

El último pago de deuda se determina a partir del saldo anterior y del interés final conforme a la política publicada. El ajuste se registra; no se asigna simplemente 0.00 al saldo para ocultar una diferencia.

Se verifican:

• Balance de cada período.

• Relación entre deuda, pagos y capitalización.

• Saldo final igual a 0.00.

• Correspondencia entre cronograma mostrado y flujos de TCEA/TIR.

• Ajuste dentro del límite previsto por la política de redondeo.

Si el ajuste supera ese límite, el escenario se rechaza para revisión.

#### AC-03. Aislamiento multi-tenancy

El tenant se verifica en APIs, repositorios, eventos y exportaciones. Los consumidores no confían en un tenantId sin comprobar su asociación con el agregado local.

Los índices y claves de unicidad incluyen el tenant cuando corresponda. Las pruebas deben cubrir lectura, escritura, listado, búsqueda y descarga entre inmobiliarias.

Para documentos sensibles se prefiere una descarga autenticada. Los enlaces temporales de acceso requieren una política explícita porque pueden actuar como credenciales de portador.

**Nota de implementación:** Conforme al ADR-006, el MVP resuelve el aislamiento a nivel de cuenta propietaria y participante (owner_id, issuer_id/recipient_id, participant_a_id/participant_b_id) verificado contra el JWT en cada microservicio y comprobado por los 20 vectores de QA-03. La jerarquía multi-inmobiliaria (Tenants/Projects) se planifica para la fase 2 del Roadmap.

#### AC-04. Riesgo numérico de TCEA/TIR

Newton-Raphson puede no converger, salir del dominio válido o encontrar una raíz no pertinente. Se utiliza como método acelerador dentro de un solver acotado, con respaldo por bisección cuando exista un intervalo válido.

Se informa un resultado no calculable cuando no se cumplen las condiciones matemáticas. Los flujos con varios cambios de signo requieren análisis adicional; no deben producir una TIR aparentemente única por defecto.

#### AC-05. Consistencia comercial

Una cotización debe describir lo que se ofreció en una fecha determinada. Cambios de precio, tasas o disponibilidad no modifican versiones emitidas.

La vigencia comercial se almacena por separado de la integridad histórica. Una propuesta íntegra puede estar vencida y debe mostrarse con ese estado.

## 4.3. ADD Iterations — Attribute-Driven Design

Se emplea ADD 3.0 (Software Engineering Institute, 2016) como marco de diseño guiado por drivers, manteniendo la trazabilidad y la descomposición presentes en ADD 2.0 (Software Engineering Institute, 2006). El método permite seleccionar elementos y conceptos arquitectónicos de acuerdo con funciones, calidad y restricciones.

La estructura solicitada por el curso incorpora el backlog como primera subsección. La revisión de entradas de ADD se registra en ese backlog; la definición de interfaces se incluye junto con la asignación de responsabilidades. Así se mantienen las actividades del método y los siete apartados exigidos.

Las tres iteraciones refinan sucesivamente la estructura global, el núcleo financiero y el proceso comercial.

### 4.3.1. Iteration 1: Estructura Global del Sistema y Asignación de Responsabilidades

#### 4.3.1.1. Architectural Design Backlog 1

| **ID** | **Elemento de diseño** | **Driver** | **Prioridad** | **Criterio de salida** |
| --- | --- | --- | --- | --- |
| AD-01 | Delimitar bounded contexts | US19 a US22; PA-01 | Alta | Cinco contextos con responsabilidades y propietarios de datos. |
| AD-02 | Definir contexto y contenedores | Propósito de diseño | Alta | Vistas C4 de niveles 1 y 2 consistentes. |
| AD-03 | Diseñar autenticación y acceso | QA-03; CON-02 | Alta | Flujo de identidad y autorización por objeto. |
| AD-04 | Definir Gateway y contratos | PA-03; CON-03 | Alta | Rutas, errores y contexto de seguridad definidos. |
| AD-05 | Definir aislamiento de datos | PA-05; AC-03 | Alta | Sin acceso directo entre bases de servicios. |
| AD-06 | Delimitar integraciones externas | QA-02; CON-06 | Media | Adaptadores, estados pendientes y mocks identificados. |

**Revisión de entradas.** Se consideran los segmentos del TB1, las cuatro historias conductoras, los escenarios de calidad y las restricciones técnicas. Se identifica que la evaluación crediticia bancaria permanece fuera del sistema.

#### 4.3.1.2. Establish Iteration Goal by Selecting Drivers

**Objetivo:** definir una estructura que permita implementar el recorrido de autenticación, simulación y cotización con responsabilidades separadas y aislamiento de información.

Drivers seleccionados:

• US19 y US21.

• QA-03: autorización frente a IDOR/BOLA.

• CON-02, CON-03 y CON-06.

• AC-03: multi-tenancy.

La seguridad se selecciona porque condiciona el modelo de datos, los contratos y las consultas. Incorporarla después exigiría modificar transversalmente el sistema.

**Resultado esperado:** toda operación privada debe ejecutarse bajo un principal y un tenant verificados; ningún servicio requiere acceso a las tablas de otro.

#### 4.3.1.3. Choose One or More Elements of the System to Refine

Se refina el sistema completo y se identifican:

• Canales Web y Android.

• API Gateway.

• Identity & Access.

• Pricing, Property, Quotation y Notification.

• Almacenes de datos por contexto.

• Adaptadores externos.

Identity se refina con mayor detalle. Los algoritmos del simulador y las exportaciones se mantienen como interfaces que serán desarrolladas en las siguientes iteraciones.

#### 4.3.1.4. Choose One or More Design Concepts That Satisfy the Selected Drivers

| **Concepto** | **Driver atendido** | **Aplicación** |
| --- | --- | --- |
| Microservicios y DDD | PA-01, PA-05 | Separación por capacidades de negocio. |
| API Gateway | PA-03, CON-03 | Entrada y políticas generales. |
| OIDC/OAuth 2.0 con PKCE | QA-03 | Autenticación segura de Web y Android. |
| RBAC y políticas por objeto | QA-03, AC-03 | Rol, membresía, propiedad y compartición. |
| Database per Service | PA-05 | Autonomía y credenciales independientes. |
| Clean Architecture | Modificabilidad | Dominio separado de adaptadores. |
| Anti-Corruption Layer | CON-06, QA-02 | Encapsulamiento de integraciones. |

En Web se recomienda mantener el access token en memoria y proteger el mecanismo de renovación. Android utiliza almacenamiento protegido del sistema. No se implementa criptografía propia; se utilizan librerías estándar. Enmienda (TF1, ADR-007): la versión implementada no usa OIDC/OAuth 2.0 con PKCE ni JWKS; identity-subscription-service emite un JWT HS256 y un segundo factor TOTP propios, construidos sobre esas librerías, que validan el gateway y cada servicio, el segundo factor es TOTP y la SPA guarda el token en sessionStorage.

#### 4.3.1.5. Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

| **Elemento** | **Responsabilidad** | **Interfaz** |
| --- | --- | --- |
| Identity Provider y su adaptador | Autenticar, emitir tokens y publicar claves. | Endpoints OIDC/OAuth 2.0 y JWKS. |
| Membership Application Service | Resolver membresías y roles. | GET<br>/api/v1/me/memberships. |
| API Gateway | Validar contexto general y enrutar. | Rutas /api/v1/\*. |
| Resource Authorization Policy | Decidir acceso sobre objetos. | Puerto authorize(principal, action, resource). |
| Pricing API | Ejecutar y guardar simulaciones. | POST<br>/api/v1/simulations/calculate; POST<br>/api/v1/simulations. |
| Property API | Consultar propiedades autorizadas. | GET<br>/api/v1/properties/{id}. |
| Quotation API | Administrar propuestas. | POST<br>/api/v1/quotations; GET<br>/api/v1/quotations/{id}. |

**Nota de reconciliación (TF1):** La tabla conserva la instanciación del diseño v1.0. El MVP no incorpora un Identity Provider OIDC/OAuth 2.0 con JWKS ni la operación GET /api/v1/me/memberships: la autenticación emite y valida JWT HS256 propios con segundo factor TOTP (ADR-007) y el acceso se decide por propietario y participante (ADR-006). Las operaciones efectivamente publicadas se listan en 5.3.4.5.

El contexto interno incluye subject (UUID de la cuenta), roles, jti y correlationId. Los servicios verifican la firma HS256 y el vencimiento del token; no validan emisor ni audiencia (ADR-007).

**Política de errores:**

• 400: solicitud mal formada.

• 401: autenticación ausente o inválida.

• 404: recurso inexistente o no visible, según política.

• 409: conflicto de versión o de idempotencia.

• 422: escenario financiero incompatible.

• 429: límite de consumo.

• 503: dependencia necesaria indisponible.

#### 4.3.1.6. Sketch Views — C4 & UML — and Record Design Decisions

Las vistas C4 globales corresponden a 4.1.3 y 4.1.4. La siguiente secuencia UML refina el acceso a una cotización.

![Ilustración de CrediCasa](Resources/capitulo-4/figura4_sequence_access_quotation.png)

Figura 4 — Secuencia UML de acceso autorizado a una cotización (diseño v1.0). Código Mermaid en el Anexo A.

**ADR-001: Separación por bounded contexts y autorización distribuida**

| **Campo** | **Registro** |
| --- | --- |
| Estado | Aceptada e implementada (TF1), con enmiendas: ADR-004 (cinco microservicios Maven y Notification en Java/Spring Boot) y ADR-006 (aislamiento por propietario y participante en lugar de tenant). |
| Contexto | CrediCasa combina datos personales, cálculos y propuestas privadas de varias inmobiliarias. |
| Decisión | Implementar cinco servicios delimitados por DDD, con Gateway y autorización por objeto dentro de cada servicio. |
| Alternativas | Monolito modular; autorización exclusivamente en Gateway; microservicios por entidad CRUD. |
| Justificación | Los límites propuestos corresponden a reglas y cambios de negocio; la autorización local protege recursos conocidos por cada contexto. |
| Consecuencias | Se requieren contratos, trazas y pruebas distribuidas. Aumenta el costo operativo. |
| Criterio de revisión | Revisar la descomposición si el equipo no puede operar los servicios o si los límites generan llamadas excesivas. |

El monolito modular es una alternativa válida para un equipo pequeño. La elección de microservicios responde al enfoque solicitado y a la necesidad de explorar límites independientes; sus beneficios deben evaluarse frente al costo real de operación.

#### 4.3.1.7. Analysis of Current Design and Review Iteration Goal

**Análisis.** El diseño asigna propietarios de datos y diferencia autenticación de autorización. El Gateway concentra controles generales y los servicios conservan decisiones de acceso sobre sus recursos.

Persisten riesgos relacionados con la configuración del proveedor de identidad, revocación de membresías y operación de múltiples servicios. Estos requieren pruebas; no se consideran resueltos por la existencia del diagrama.

**Kanban de cierre de diseño:**

| **Por hacer** | **En curso** | **En revisión** | **Hecho de diseño** |
| --- | --- | --- | --- |
| Implementar acceso y pruebas entre tenants. | Preparar contratos ejecutables. | ADR-001 y matriz de permisos. | Vistas C4, límites y responsabilidades. |

**Revisión de la meta:** satisfecha a nivel de especificación. Su aceptación técnica requiere demostrar que los accesos cruzados se rechazan y que los servicios no acceden a bases ajenas.

### 4.3.2. Iteration 2: Diseño y Refinamiento del Núcleo Financiero

#### 4.3.2.1. Architectural Design Backlog 2

| **ID** | **Elemento de diseño** | **Driver** | **Prioridad** | **Criterio de salida** |
| --- | --- | --- | --- | --- |
| AD-07 | Normalizar tasas y períodos | US19; CON-04 | Alta | Fórmulas y unidades sin ambigüedad. |
| AD-08 | Diseñar método francés y gracia | US19 / US20 | Alta | Recurrencias y reglas definidas. |
| AD-09 | Incorporar cuotas extraordinarias | US20 | Alta | Calendario, pesos y balón explícitos. |
| AD-10 | Diseñar TCEA, VAN y TIR | US20; AC-04 | Alta | Flujos y solver definidos. |
| AD-11 | Definir precisión y conciliación | PA-02; AC-02 | Alta | Política decimal y saldo final. |
| AD-12 | Diseñar versionado y auditoría | QA-04; AC-01 | Alta | Snapshot y reproducción histórica. |
| AD-13 | Definir presupuesto de latencia | QA-01 | Alta | Camino crítico y prueba reproducible. |

#### 4.3.2.2. Establish Iteration Goal by Selecting Drivers

**Objetivo:** diseñar un motor financiero reproducible que genere cronogramas e indicadores consistentes con los flujos del deudor y con el objetivo de cálculo inferior a 400 ms p95.

Drivers seleccionados:

• US19 y US20.

• QA-01 y QA-04.

• CON-01, CON-04 y CON-05.

• AC-01, AC-02 y AC-04.

La exactitud tiene prioridad sobre la entrega de un indicador aparente. Si el escenario no permite construir un cronograma válido o una raíz financiera admisible, el servicio debe explicar el problema y detener la emisión del resultado correspondiente.

#### 4.3.2.3. Choose One or More Elements of the System to Refine

Se refina Mortgage Pricing & Simulator Service en:

• Normalizador y validador.

• Conversor de tasas.

• Resolución de condiciones y RuleSet.

• Estrategia de amortización.

• Políticas de gracia y pagos extraordinarios.

• Políticas de seguros y cargos.

• Constructor de flujos.

• Solver de TIR/TCEA.

• Política de redondeo.

• Repositorio y snapshot financiero.

Quotation y los clientes se mantienen como consumidores del contrato.

#### 4.3.2.4. Choose One or More Design Concepts That Satisfy the Selected Drivers

Se aplican Strategy, Factory Method, value objects, cálculo decimal, núcleo funcional y políticas versionadas.

Los value objects principales son:

• Money(amount, currency).

• InterestRate(value, type, referencePeriod, capitalizationPeriod).

• LoanTerm(totalPeriods, graceSequence).

• PaymentPlan(weights, balloonPayments).

• CalculationPolicy(dayCount, precision, roundingVersion).

• FinancialResult(schedule, indicators, diagnostics, versions).

**Precisión decimal.** Se propone MathContext.DECIMAL128 para operaciones intermedias y una política monetaria explícita para presentación. BigDecimal permite controlar precisión y redondeo (Oracle Corporation, s.f.), pero su pow estándar utiliza exponentes enteros; las conversiones con exponentes fraccionarios requieren una implementación decimal validada.

#### Modelo financiero

**a. Conversión de tasas**

Para una TEA y un período de d días bajo base 360:

``` math
i_{d} = (1 + TEA)^{\frac{d}{360}} - 1
```

Para el mes de 30 días:

``` math
i_{m} = (1 + TEA)^{\frac{1}{12}} - 1
```

Para una tasa nominal anual $`j`$, capitalizable $`m`$ veces al año:

``` math
TEA = \left( 1 + \frac{j}{m} \right)^{m} - 1
```

Por tanto:

``` math
i_{d} = \left( 1 + \frac{j}{m} \right)^{md/360} - 1
```

En capitalización mensual se utiliza $`m = 12`$; en capitalización diaria sobre año comercial, $`m = 360`$. Una tasa nominal referida a otro período se normaliza usando su período declarado.

Los contratos no aceptan “12 %” sin indicar tipo de tasa, referencia temporal y capitalización.

**b. Método francés vencido ordinario**

Para principal $`P`$, tasa mensual $`i`$ y $`n`$ pagos regulares:

``` math
A = P\frac{i}{1 - (1 + i)^{- n}}
```

Para $`i = 0`$:

``` math
A = \frac{P}{n}
```

En un período ordinario:

``` math
I_{t} = B_{t - 1}i
```

``` math
M_{t} = A - I_{t}
```

``` math
B_{t} = B_{t - 1} - M_{t}
```

Donde $`I_{t}`$ es el interés, $`M_{t}`$ la amortización y $`B_{t}`$ el saldo.

La cuota $`A`$ no incluye automáticamente seguros ni cargos. El pago total es:

``` math
C_{t} = D_{t} + SD_{t} + SI_{t} + G_{t}
```

Donde $`D_{t}`$ es el servicio de deuda completo del período; $`SD_{t}`$, desgravamen; $`SI_{t}`$, seguro de inmueble; y $`G_{t}`$, cargos aplicables.

**c. Gracia total**

Durante un período de gracia total:

``` math
I_{t} = B_{t - 1}i
```

``` math
K_{t} = I_{t}
```

``` math
D_{t} = 0
```

``` math
B_{t} = B_{t - 1} + K_{t}
```

Los intereses se capitalizan. La ausencia de servicio de deuda no implica que todos los seguros o cargos se difieran: esa condición pertenece al producto.

**d. Gracia parcial**

Durante un período de gracia parcial:

``` math
D_{t} = I_{t},M_{t} = 0,K_{t} = 0
```

``` math
B_{t} = B_{t - 1}
```

Al terminar la gracia se determina la cuota de amortización con el saldo resultante y el plazo restante. El plazo de entrada indica expresamente si incluye la gracia; la propuesta adopta por defecto plazo total inclusivo.

**e. Cuotas dobles y balón**

Para representar pagos programados se utiliza:

``` math
D_{t} = w_{t}A + E_{t}
```

Donde $`w_{t}`$ es el peso de la cuota regular y $`E_{t}`$ un pago extraordinario fijo. Para julio y diciembre puede utilizarse $`w_{t} = 2`$, de acuerdo con el calendario y las condiciones del producto.

En la etapa de amortización, la cuota base satisface:

``` math
P' = \sum_{t = 1}^{n}\frac{w_{t}A + E_{t}}{(1 + i)^{t}}
```

De donde:

``` math
A = \frac{P' - \sum_{t = 1}^{n}\frac{E_{t}}{(1 + i)^{t}}}{\sum_{t = 1}^{n}\frac{w_{t}}{(1 + i)^{t}}}
```

$`P'`$ representa el saldo al inicio de esa etapa. El cronograma se obtiene mediante la recurrencia de saldos y debe comprobar que ningún pago genera un saldo negativo no previsto.

Una cuota doble no se implementa duplicando una cuota calculada bajo un calendario diferente. La estructura completa debe participar en la determinación de la cuota base.

Para un balón final fijo $`F`$:

``` math
P' = A\frac{1 - (1 + i)^{- n}}{i} + \frac{F}{(1 + i)^{n}}
```

El contrato distingue si el balón se añade al pago regular final o lo sustituye. La ecuación anterior corresponde al caso adicional.

**f. Seguros**

El desgravamen se calcula conforme a la política del producto: puede depender del saldo, de una base asegurada o de condiciones personales declaradas.

El seguro de inmueble utiliza el valor asegurable definido por el producto, que no debe confundirse automáticamente con el precio comercial ni con el principal.

Cada política especifica:

• Base de cálculo.

• Tasa y período.

• Forma de prorrateo.

• Condiciones de vigencia.

• Tratamiento durante gracia.

• Inclusión en los flujos de costo.

**g. Flujos del deudor**

El desembolso neto recibido constituye un flujo positivo $`CF_{0}`$. Los pagos posteriores constituyen flujos negativos.

Para una tasa de descuento mensual $`k`$:

``` math
VAN_{\text{deudor}}(k) = CF_{0} + \sum_{t = 1}^{n}\frac{CF_{t}}{(1 + k)^{t}}
```

La tasa $`k`$ debe ser explícita y compatible con moneda y período. El VAN financiero del préstamo no representa por sí solo el valor económico integral de adquirir la vivienda.

La TIR mensual satisface:

``` math
f(r) = CF_{0} + \sum_{t = 1}^{n}\frac{CF_{t}}{(1 + r)^{t}} = 0
```

Su equivalente anual sobre períodos mensuales es:

``` math
TIR_{\text{anual}} = (1 + r)^{12} - 1
```

La TCEA utiliza los flujos incluidos por la política de costo aplicable. Si TIR y TCEA emplean exactamente los mismos flujos y convención, sus valores anualizados coinciden; no se inventa una diferencia conceptual para mostrar indicadores distintos.

**h. Newton-Raphson con respaldo**

Se calcula:

``` math
f'(r) = - \sum_{t = 1}^{n}\frac{tCF_{t}}{(1 + r)^{t + 1}}
```

``` math
r_{q + 1} = r_{q} - \frac{f(r_{q})}{f'(r_{q})}
```

El solver:

1\. Verifica flujos y cambios de signo.

2\. Busca un intervalo permitido con cambio de signo.

3\. Ejecuta Newton-Raphson dentro de límites válidos.

4\. Sustituye pasos inseguros por bisección.

5\. Evalúa convergencia y residual.

6\. Devuelve un estado explícito si no encuentra una solución admisible.

Se propone una tolerancia de tasa de $`10^{- 12}`$, residual monetario máximo de 0.01 y límite de 100 iteraciones, sujetos a verificación con casos de referencia.

#### 4.3.2.5. Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

| **Elemento** | **Responsabilidad** | **Interfaz interna** |
| --- | --- | --- |
| InputNormalizer | Normalizar moneda, tasas, períodos y pagos. | normalize(request) |
| ScenarioValidator | Verificar compatibilidad y límites. | validate(scenario, rules) |
| RateConverter | Convertir tasas mediante aritmética decimal. | toPeriodicRate(rate, dayCount) |
| RuleSetResolver | Seleccionar versiones aplicables. | resolve(productVersion, calculationDate) |
| FrenchOrdinaryStrategy | Construir la evolución de deuda. | calculate(scenario, policies) |
| InsurancePolicy | Calcular primas por período. | premium(periodContext) |
| CashFlowBuilder | Construir flujos según propósito. | build(schedule, inclusionPolicy) |
| FinancialIndicatorSolver | Resolver VAN, TIR y TCEA. | evaluate(cashFlows, settings) |
| RoundingPolicy | Crear cronograma monetario conciliado. | reconcile(rawSchedule) |
| SnapshotAssembler | Generar resultado canónico y hash. | assemble(inputs, results, versions) |
| SimulationRepository | Persistir escenario y cronograma. | save(aggregate, tenantContext) |

**Contrato de cálculo**

POST /api/v1/simulations/calculate

La solicitud contiene principal, moneda, plazo, tasa, fecha inicial, secuencia de gracia, pagos extraordinarios y versiones de condiciones.

La respuesta contiene:

• Cronograma y componentes por período.

• TEA normalizada.

• TCEA/TIR y su periodicidad.

• VAN y tasa de descuento.

• Versiones y hash.

• Diagnósticos y advertencias.

• Estado de cada indicador.

**Contrato de persistencia**

POST /api/v1/simulations

Persiste un escenario y su resultado. El servidor recalcula o verifica un token de resultado emitido por Pricing; no acepta un cronograma arbitrario proporcionado por el cliente.

**Nota de reconciliación (TF1):** el MVP no utiliza tenantContext (ADR-006): SimulationRepository persiste la simulación con el identificador del propietario obtenido del JWT. POST /api/v1/simulations/calculate calcula y persiste la simulación en una sola operación (tabla quotations de pricing_db) y no se implementó un POST /api/v1/simulations separado; el historial se consulta con GET /api/v1/simulations y GET /api/v1/simulations/{id}. Ver 5.3.4.5.

**Presupuesto de latencia orientativo**

| **Etapa** | **Presupuesto** |
| --- | --- |
| Validación y normalización | 30 ms |
| Resolución local de reglas | 20 ms |
| Cronograma y seguros | 100 ms |
| Flujos y solver | 150 ms |
| Serialización y margen | 100 ms |

El presupuesto guía el perfilado. No representa mediciones ni permite sumar percentiles independientes para demostrar el p95 total.

**Caso numérico de referencia**

Para $`P = 100000`$, tasa mensual de 1 %, 12 pagos y ausencia de seguros, cargos o gracia:

``` math
TEA = (1.01)^{12} - 1 = 0.126825030131969720661201
```

``` math
A \approx 8884.87886783417
```

Este caso verifica la fórmula base. El cronograma a centavos debe aplicar la política de conciliación y ajustar el último pago de manera trazable.

#### 4.3.2.6. Sketch Views — C4 & UML — and Record Design Decisions

**Vista C4 de componentes del simulador**

![Ilustración de CrediCasa](Resources/capitulo-4/figura5_c4_component_simulator.png)

Figura 5 — Vista C4 de componentes del simulador (diseño v1.0). Código Mermaid en el Anexo A.

**Vista UML de Strategy y Factory Method**

![Ilustración de CrediCasa](Resources/capitulo-4/figura6_uml_strategy_factory.png)

Figura 6 — Clases UML de Strategy y Factory Method en el simulador (diseño v1.0). Código Mermaid en el Anexo A.

**ADR-002: Núcleo decimal determinista y reglas versionadas**

| **Campo** | **Registro** |
| --- | --- |
| Estado | Aceptada parcialmente (TF1): el núcleo decimal determinista con BigDecimal está implementado en mortgage-pricing-service; el versionado formal de reglas (RuleSets) no se implementó en el MVP y queda en el Roadmap. Ajuste del solver: la TIR, y con ella la TCEA, se resuelve por bisección acotada en BigDecimal (MathContext.DECIMAL128, tolerancia 10⁻²⁸, hasta 256 iteraciones), y FinancialMetricsCalculator.solveIrr lanza IllegalArgumentException cuando los flujos no cambian de signo o no convergen; Newton se usa solo para la raíz duodécima de la TEM. Se priorizó la robustez sobre la velocidad de convergencia y QA-01 se cumple igualmente. No existe todavía una prueba automatizada del caso «indicador no calculable» (US20, Escenario 2); queda en el Roadmap. |
| Contexto | Tasas, gracia y redondeo pueden afectar materialmente el costo y el saldo. |
| Decisión | Implementar un núcleo puro con BigDecimal, estrategias y políticas versionadas; resolver indicadores con Newton-Raphson acotado y respaldo por bisección. |
| Alternativas | Aritmética double; cálculo en el cliente; fórmulas ligadas al controlador; Newton-Raphson sin protección. |
| Justificación | Facilita reproducción, auditoría, pruebas y gestión de cambios. |
| Consecuencias | Requiere funciones decimales validadas y una política consistente de precisión. |
| Criterio de revisión | Revisar implementación o precisión si falla un caso de referencia o el perfilado demuestra incumplimiento de QA-01. |

**Vista UML de clases consolidada (v2.0)**

El diagrama reúne los agregados, value objects, puertos y estrategias implementados en los cinco contextos y en la librería compartida, incluida la interfaz AmortizationStrategy que implementa FrenchAmortizationEngine.

![Figura 6b — Clases principales de los cinco contextos y del shared kernel.](Resources/tf1/word-cfd5dbdb1211.png)

*Figura 6b — Clases principales de los cinco contextos y del shared kernel.*

#### 4.3.2.7. Analysis of Current Design and Review Iteration Goal

**Análisis.** El diseño diferencia deuda, seguros, cargos y flujos del deudor. La gracia se incorpora a la evolución del saldo y los pagos extraordinarios participan en la determinación de la cuota.

La estructura permite cambiar una política sin sobrescribir resultados anteriores. El riesgo principal pendiente es la verificación del motor con un oráculo independiente.

**Validación requerida:**

• Tasas nominales y efectivas equivalentes.

• Tasa cero.

• Gracia total, parcial y secuencias admitidas.

• Cuotas dobles según fecha inicial.

• Balón adicional y sustitutorio.

• Seguros sobre bases diferentes.

• Redondeo acumulado.

• Solver sin convergencia o sin raíz admisible.

• Reproducción de versiones históricas.

• Prueba de carga definida en QA-01.

**Kanban de cierre de diseño:**

| **Por hacer** | **En curso** | **En revisión** | **Hecho de diseño** |
| --- | --- | --- | --- |
| Implementar y ejecutar validación financiera y de carga. | Preparar datos de referencia independientes. | Política de redondeo, seguros y flujos. | Componentes, fórmulas, contratos y ADR-002. |

**Revisión de la meta:** completa como diseño; pendiente de aceptación matemática y de rendimiento. El caso numérico base no sustituye las pruebas del conjunto de variantes.

### 4.3.3. Iteration 3: Trazabilidad, Versionado y Exportación de Cotizaciones

#### 4.3.3.1. Architectural Design Backlog 3

| **ID** | **Elemento de diseño** | **Driver** | **Prioridad** | **Criterio de salida** |
| --- | --- | --- | --- | --- |
| AD-14 | Diseñar snapshots inmutables | US21; AC-01/05 | Alta | Versiones independientes de condiciones actuales. |
| AD-15 | Definir concurrencia y estados | US21; CON-05 | Alta | Sin sobrescritura ni duplicación de versiones. |
| AD-16 | Diseñar exportaciones | US22; QA-01 | Alta | Jobs asíncronos vinculados a una versión. |
| AD-17 | Diseñar publicación confiable | US22; QA-02 | Alta | Outbox y consumidores idempotentes. |
| AD-18 | Diseñar acceso a documentos | QA-03; AC-03 | Alta | Descarga autorizada por recurso. |
| AD-19 | Diseñar auditoría comercial | AC-01/05 | Alta | Reconstrucción de emisión, exportación y envío. |

#### 4.3.3.2. Establish Iteration Goal by Selecting Drivers

**Objetivo:** conservar la evidencia de cada propuesta y producir documentos consistentes sin depender de datos actuales ni de la disponibilidad inmediata de proveedores.

Drivers seleccionados:

• US21 y US22.

• QA-02 y QA-03.

• CON-05.

• AC-01, AC-03 y AC-05.

La emisión se considera exitosa cuando la versión y su outbox se confirman localmente. La exportación y la entrega tienen estados propios, posteriores a esa confirmación.

**Resultado esperado:** una versión emitida puede reconstruirse y exportarse; los reintentos no crean versiones adicionales; usuarios sin permiso no acceden a sus archivos.

#### 4.3.3.3. Choose One or More Elements of the System to Refine

Se refinan:

• Agregado Quotation.

• Entidad inmutable QuotationVersion.

• Snapshot comercial y financiero.

• Máquina de estados.

• Outbox y publicador.

• Worker de exportación.

• Registro de deduplicación.

• Almacenamiento de archivos.

• Notification Service.

La simulación se utiliza mediante su contrato; no se trasladan fórmulas a los generadores de documentos.

#### 4.3.3.4. Choose One or More Design Concepts That Satisfy the Selected Drivers

| **Concepto** | **Aplicación** |
| --- | --- |
| Snapshots inmutables | Conservar condiciones y resultados emitidos. |
| Optimistic Locking | Detectar cambios concurrentes del agregado. |
| Idempotency Key | Repetir solicitudes sin duplicar la operación. |
| Transactional Outbox | Confirmar datos y evento en la misma transacción. |
| Idempotent Consumer | Evitar efectos duplicados ante reentregas. |
| Procesamiento asíncrono | Separar exportación de la emisión. |
| Estados explícitos | Diferenciar emisión, generación y entrega. |
| Almacenamiento privado | Controlar acceso a documentos comerciales. |

La inmutabilidad de versiones no equivale a Event Sourcing. El sistema conserva snapshots y auditoría sin exigir reconstruir todo el estado a partir de una secuencia de eventos.

#### 4.3.3.5. Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

**Contenido mínimo del snapshot**

| **Grupo** | **Contenido** |
| --- | --- |
| Identificación | Cotización, versión, tenant, autor y fecha. |
| Propiedad | Código, descripción, precio, moneda y versión del catálogo. |
| Financiamiento | Principal, inicial, plazo, tasa, capitalización y fecha inicial. |
| Estructura | Gracia, cuotas dobles, balón y pagos extraordinarios. |
| Costos | Seguros, cargos, bases y políticas utilizadas. |
| Resultados | Cronograma, TCEA, VAN, TIR y diagnósticos. |
| Reproducibilidad | Versiones del motor, reglas y redondeo; hash canónico. |
| Condiciones comerciales | Vigencia, supuestos y alcance referencial. |

Se conserva solo la información personal necesaria. El snapshot no debe incluir datos de identidad ajenos al propósito de la propuesta.

**Interfaces REST**

| **Operación** | **Endpoint** | **Comportamiento** |
| --- | --- | --- |
| Crear borrador | POST<br>/api/v1/quotations | Crea el agregado dentro del tenant. |
| Emitir versión | POST<br>/api/v1/quotations/{id}/versions | Obtiene snapshots autorizados y confirma la versión. |
| Consultar versión | GET<br>/api/v1/quotations/{id}/versions/{number} | Devuelve el snapshot histórico permitido. |
| Solicitar exportación | POST<br>/api/v1/quotation-versions/{id}/exports | Registra un job y devuelve 202 Accepted. |
| Consultar job | GET<br>/api/v1/exports/{jobId} | Informa progreso y resultado. |
| Descargar archivo | GET<br>/api/v1/exports/{jobId}/file | Reevalúa permisos y transmite el archivo. |
| Compartir propuesta | POST<br>/api/v1/quotation-versions/{id}/shares | Registra destinatario y permiso explícito. |

Las operaciones de creación aceptan Idempotency-Key. Si una clave se reutiliza con otro contenido, el servicio devuelve conflicto. La emisión incluye la versión esperada del agregado para detectar concurrencia.

**Nota de reconciliación (TF1):** la tabla y el párrafo anterior describen el diseño v1.0. El MVP publica POST y GET /api/v1/offers/{offerId}/versions, GET /api/v1/offers/{offerId}/versions/{versionNumber}, GET /api/v1/quotations/versions/{versionId}/verify, GET /api/v1/offers/{offerId}/schedule/export/pdf y /xlsx, y GET /api/v1/offers/{offerId}/exports. La exportación es síncrona con registro en export_jobs, no existe el recurso /shares y no se implementó el encabezado Idempotency-Key; la concurrencia de versiones se controla con UNIQUE(offer_id, version_number) (ADR-003). Ver 5.3.4.5.

**Contratos de eventos**

| **Evento** | **Productor** | **Consumidor** | **Contenido mínimo** |
| --- | --- | --- | --- |
| QuotationVersionIssued.v1 | Quotation | Notification | Evento, tenant, versión, destinatario autorizado y correlación. |
| QuotationExportRequested.v1 | Quotation | Export Worker | Job, versión, formato y hash esperado. |
| QuotationExportCompleted.v1 | Quotation | Notification | Job, versión y referencia de descarga autorizada. |
| NotificationDeliveryUpdated.v1 | Notification | Quotation | Notificación, estado, referencia de proveedor y correlación. |

Cada evento incluye eventId, eventType con la versión en la clave (por ejemplo credit.offer.issued.v1), occurredAt, correlationId y recipientId; no transporta tenantId (ADR-006). Se evita transportar datos personales y cronogramas completos cuando basta una referencia.

**Nota de reconciliación (TF1):** solo se emiten credit.offer.issued.v1 y quotation.version.issued.v1, publicados por quotation-deal-service mediante Transactional Outbox y consumidos por communication-notification-service con Idempotent Inbox y DLQ. QuotationExportRequested, QuotationExportCompleted y NotificationDeliveryUpdated quedan en el Roadmap junto con la cola de exportaciones (ADR-003).

**Entrega e idempotencia**

El worker utiliza una clave de negocio como (quotationVersionId, format, templateVersion). Antes de generar un archivo comprueba si ya existe un resultado válido.

El consumidor confirma el mensaje después de persistir su efecto. Los fallos transitorios se reintentan con espera creciente; los fallos permanentes se trasladan a una Dead Letter Queue con diagnóstico.

El envío de mensajes externos utiliza una clave de idempotencia cuando el proveedor la admite. Si no la admite y un timeout deja el resultado incierto, se registra ese estado y se reconcilia antes de repetir, evitando asumir entrega exactamente una vez.

**Consistencia de PDF y XLSX**

Ambos formatos se generan desde la misma versión. No consultan tasas actuales ni recalculan el préstamo.

El PDF presenta condiciones, indicadores, cronograma y alcance de la propuesta. El XLSX conserva importes y puede incorporar hojas de entradas, resultados y trazabilidad. Las fórmulas auxiliares, si se incluyen, no reemplazan el resultado emitido.

Como objetivos iniciales de exportación se proponen p95 menor de 15 segundos para PDF y menor de 20 segundos para XLSX de hasta 360 períodos, bajo carga de referencia definida para el worker.

#### 4.3.3.6. Sketch Views — C4 & UML — and Record Design Decisions

**Vista de componentes del contexto de cotizaciones**

![Ilustración de CrediCasa](Resources/capitulo-4/figura7_c4_component_quotation.png)

Figura 7 — Vista C4 de componentes del contexto de cotizaciones (diseño v1.0). Código Mermaid en el Anexo A.

**Secuencia UML de emisión y exportación**

![Ilustración de CrediCasa](Resources/capitulo-4/figura8a_sequence_quotation_emission.png)

Figura 8a — Emisión transaccional de la cotización.

![Ilustración de CrediCasa](Resources/capitulo-4/figura8b_sequence_async_export.png)

Figura 8b — Publicación y exportación asíncrona. Código completo en el Anexo A.

**Máquina de estados de cotización**

![Ilustración de CrediCasa](Resources/capitulo-4/figura9_state_machine_quotation.png)

Figura 9 — Máquina de estados UML de la cotización (diseño v1.0). Código Mermaid en el Anexo A.

Accepted representa aceptación comercial de la propuesta y no aprobación bancaria. Los estados de exportación y entrega se gestionan por separado.

**ADR-003: Snapshots inmutables y exportación asíncrona**

| **Campo** | **Registro** |
| --- | --- |
| Estado | Aceptada con ajuste (TF1): los snapshots inmutables con huella SHA-256 están implementados (quotation\_versions, US21); la exportación PDF/XLSX es síncrona y cada ejecución se registra en export\_jobs (COMPLETED/FAILED). La cola asíncrona queda en el Roadmap. Concurrencia e idempotencia: el bloqueo optimista con @Version (campo version) protege AccountJpaEntity, TwoFactorJpaEntity y CreditOfferJpaEntity; la unicidad e inmutabilidad de las versiones se garantiza con UNIQUE(offer\_id, version\_number) (uk\_quotation\_version) y se prueba en QuotationVersionImmutabilityIT; la idempotencia de eventos se prueba en OutboxRelayIT.publishesPendingEventsInOrderWithIdempotencyKeys() junto con la tabla inbox\_events de communication-notification-service. El encabezado HTTP Idempotency-Key del diseño v1.0 no se implementó. |
| Contexto | Las condiciones cambian y los proveedores pueden fallar después de emitir una propuesta. |
| Decisión | Persistir versiones inmutables; confirmar emisión y outbox localmente; generar documentos y notificaciones de forma asíncrona e idempotente. |
| Alternativas | Actualizar cotizaciones emitidas; exportar con tasas actuales; generar documentos dentro de la transacción; publicar sin outbox. |
| Justificación | Conserva evidencia histórica y separa fallos comerciales, de exportación y de entrega. |
| Consecuencias | Mayor almacenamiento, jobs y estados visibles; necesidad de deduplicación y recuperación. |
| Criterio de revisión | Revisar costos y retención si el volumen crece; reevaluar contratos si el flujo exige nuevas garantías regulatorias. |

#### 4.3.3.7. Analysis of Current Design and Review Iteration Goal

**Análisis.** La emisión posee un límite transaccional definido. Los documentos dependen de una versión concreta y los reintentos no necesitan recalcular el crédito.

La arquitectura distingue la durabilidad de la cotización de la disponibilidad del archivo y de la entrega al destinatario. El hash detecta divergencias, pero no sustituye una firma digital ni aporta por sí solo no repudio.

**Validación requerida:**

• Emitir versiones concurrentes sin sobrescritura.

• Repetir una solicitud idempotente.

• Reiniciar el publicador antes y después de una confirmación.

• Reentregar mensajes al worker.

• Fallar después de guardar un archivo y antes de confirmar el job.

• Cambiar tasas y propiedades sin alterar una versión histórica.

• Comparar importes entre snapshot, PDF y XLSX.

• Rechazar descargas y comparticiones no autorizadas.

• Diferenciar envío pendiente, aceptación del proveedor y entrega.

**Kanban de cierre de diseño:**

| **Por hacer** | **En curso** | **En revisión** | **Hecho de diseño** |
| --- | --- | --- | --- |
| Implementar workers y pruebas de recuperación. | Preparar formatos de exportación. | Eventos, retención y política de compartición. | Snapshots, estados, interfaces y ADR-003. |

**Revisión de la meta:** satisfecha como especificación. La aceptación operativa requiere pruebas de duplicación, concurrencia, recuperación y equivalencia documental.

**Trazabilidad consolidada de las iteraciones**

| **Driver** | **Iteración principal** | **Decisión o mecanismo** | **Evidencia requerida / Verificada** |
| --- | --- | --- | --- |
| US19 | 2 | Motor francés, conversión y políticas. | Casos financieros de referencia. |
| US20 | 2 | Flujos del deudor y solver protegido. | Comparación de indicadores y escenarios. |
| US21 | 1 y 3 | Autorización y versiones inmutables. | Acceso por objeto y preservación histórica. |
| US22 | 3 | Exportación PDF/XLSX desde snapshot inmutable (export\_jobs) y notificación asíncrona por Outbox/RabbitMQ (ADR-003). | Equivalencia PDF/XLSX, registro de exportaciones y entrega diferida (OfferLifecycleIT, QA-02). |
| QA-01 | 2 | Núcleo local y camino crítico acotado. | Prueba de carga reproducible. |
| QA-02 | 1 y 3 | Adaptadores resilientes y outbox. | Inyección de fallos. |
| QA-03 | 1 y 3 | Políticas por objeto y propietario/participante (ADR-006) con validación JWT HS256 (ADR-007). | Matriz negativa de acceso (\*AdversarialIT y 20/20 vectores Newman en QA-03). |
| QA-04 | 2 | Arquitectura Hexagonal verificada con ArchUnit (35/35 reglas); RuleSets versionados en Roadmap (ADR-002). | Mutación arquitectónica bloqueada en 2.34 s (QA-04); snapshots históricos intactos. |
| AC-01/02 | 2 y 3 | Auditoría y conciliación. | Reproducción y balance del cronograma. |
| AC-03/05 | 1 y 3 | Aislamiento por propietario/participante (ADR-006) y versiones inmutables con huella SHA-256. | Pruebas cruzadas entre usuarios y verificación criptográfica de versiones (US21). |

**Decisiones registradas durante la implementación (Sprints 3 y 4)**

Las decisiones siguientes se tomaron al implementar el diseño de las tres iteraciones y conservan el formato de los ADR anteriores.

**ADR-004: Descomposición en cinco microservicios Maven multi-módulo y librería compartida**

| **Campo** | **Registro** |
| --- | --- |
| Estado | Aceptada e implementada en el Sprint 4 (TF1). |
| Contexto | Hasta el Sprint 3 el backend era un monolito hexagonal con una sola base de datos y claves foráneas entre contextos. El diseño del capítulo IV proponía cinco bounded contexts desplegables por separado y el TB2 consideraba Node.js para el contexto de comunicación. |
| Decisión | Convertir el backend en un agregador Maven con siete módulos: credicasa-shared-kernel, api-gateway (Spring Cloud Gateway, :8080) y cinco microservicios (identity :8081, catalog :8082, pricing :8083, quotation :8084 y communication :8085), cada uno con su base PostgreSQL. El contexto de comunicación se implementa también en Java 21 / Spring Boot 3.3. |
| Alternativas | Mantener el monolito modular; repositorios separados por servicio; Node.js para MS-5. |
| Justificación | Un solo lenguaje permite reutilizar la librería compartida —JWT, errores RFC 7807 (Nottingham & Wilde, 2016; Nottingham et al., 2023), correlación y eventos— y aplicar las mismas reglas ArchUnit en todos los servicios. El agregador conserva un único build reproducible. |
| Consecuencias | Despliegue, datos y pruebas independientes por servicio (301 pruebas; 91.73 %–100 % de líneas por módulo). Aumenta la operación: diez contenedores, contratos internos y consistencia eventual en las notificaciones. |
| Criterio de revisión | Revisar si un servicio necesita un ciclo de versiones propio o si el costo operativo supera el beneficio para el equipo. |

**ADR-005: Resiliencia con Resilience4j, mensajería RabbitMQ Outbox/Inbox y nube Microsoft Azure**

| **Campo** | **Registro** |
| --- | --- |
| Estado | Aceptada; resiliencia y mensajería implementadas en el Sprint 4, nube definida como IaC pendiente de despliegue. |
| Contexto | La consulta de tasas depende de un proveedor externo que puede fallar (QA-02) y la emisión de ofertas no debe depender de que el servicio de notificaciones esté disponible. Además se necesita una nube objetivo con costo acotado. |
| Decisión | Proteger la consulta bancaria con @CircuitBreaker y @TimeLimiter de 1000 ms y responder con la referencia SBS en caché. Publicar los eventos de oferta mediante Transactional Outbox hacia RabbitMQ y consumirlos con Idempotent Inbox y DLQ. Describir el despliegue en Microsoft Azure con Bicep (Container Apps, PostgreSQL Flexible Server, ACR y Key Vault; Microsoft, s.f.-a, s.f.-b). |
| Alternativas | Reintentos sin circuito; llamada síncrona de quotation a communication; Kubernetes administrado (AKS); AWS o Google Cloud. |
| Justificación | El circuito evita esperas largas cuando el proveedor cae; el outbox garantiza que un evento confirmado no se pierda. Azure for Students cubre un despliegue acotado a la demostración (costo en 5.4.1) y Container Apps evita administrar un clúster. |
| Consecuencias | QA-02 verificado (CLOSED → OPEN → HALF\_OPEN → CLOSED; fallback con P95 de 5.3 ms; entrega diferida de exactamente una notificación). Se incorpora un broker más y la IaC aún debe aplicarse con una suscripción activa. Deuda aceptada de la IaC académica (infra/azure/main.bicep): las bases comparten el usuario administrador credicasa\_admin; PostgreSQL Flexible Server tiene acceso público restringido por reglas de firewall; Key Vault no se usa para los secretos; y rabbitmqApp (0.25 vCPU, 0.5 GiB, una réplica) no monta un volumen persistente, por lo que su almacenamiento es efímero. Estos compromisos contradicen parcialmente las tácticas de mínimo privilegio y protección de información de 4.1.7 y se aceptan solo para el despliegue de demostración. |
| Criterio de revisión | Revisar umbrales del circuito con datos de producción y el costo mensual tras el primer despliegue real. Antes de un piloto: un usuario de base por servicio, red privada para PostgreSQL, secretos en Key Vault y broker con almacenamiento persistente o servicio administrado. |

**ADR-006: Aislamiento por propietario y participante en el MVP (enmienda del modelo multi-tenant)**

| **Campo** | **Registro** |
| --- | --- |
| Estado | Aceptada e implementada en el Sprint 4 (TF1). Enmienda el modelo multi-tenant de 4.1.4, AC-03 y el diagrama ER de diseño del Anexo A. |
| Contexto | El diseño v1.0 definía Tenants, TenantMemberships y Projects, con tenant\_id en todas las tablas, para representar inmobiliarias (B2B) y espacios personales (B2C). El alcance del TF1 (US01–US22) opera con cuentas individuales de comprador y de asesor, sin administración de inmobiliarias ni de proyectos. |
| Decisión | Aislar los datos por propietario y por participante dentro de la base de cada servicio: owner\_id en properties (property\_db) y en quotations (pricing\_db); issuer\_id y recipient\_id en credit\_offers (quotation\_db); participant\_a\_id y participant\_b\_id en conversations y recipient\_id en offer\_notifications (communication\_db); account\_id en subscriptions (identity\_db). Cada servicio toma el identificador del JWT validado, nunca de un parámetro enviado por el cliente. |
| Alternativas | Implementar Tenants, TenantMemberships y Projects en el TF1; autorizar solo en el API Gateway; una base compartida con Row-Level Security de PostgreSQL. |
| Justificación | Ninguna historia del TF1 requiere administrar inmobiliarias ni proyectos. El aislamiento por propietario atiende la amenaza de QA-03 (acceso a objetos ajenos) con menos tablas y sin datos de membresía sin uso. |
| Consecuencias | QA-03 se verificó con 20 vectores en Newman y con las pruebas E2E de aislamiento entre destinatarios (5.3.4). La jerarquía multi-inmobiliaria aún no existe: el ER de 4.1.4 y el Anexo A describen el diseño objetivo, no el esquema implementado. |
| Criterio de revisión | Incorporar Tenants, TenantMemberships y Projects, con tenant\_id y migraciones Flyway, cuando se habilite el piloto B2B con varias inmobiliarias (fase 2 del Roadmap). |

**ADR-007: Identidad con JWT HS256 y TOTP propios (enmienda de OIDC/PKCE/JWKS)**

| **Campo** | **Registro** |
| --- | --- |
| Estado | Aceptada e implementada en el Sprint 4 (TF1). Enmienda los elementos OIDC/OAuth 2.0 con PKCE, JWKS y consulta de membresías de 4.1.4 y 4.3.1. |
| Contexto | El diseño v1.0 preveía un Identity Provider OIDC/OAuth 2.0 con PKCE, publicación de claves JWKS y validación de emisor y audiencia en cada servicio. El TF1 tiene un único cliente web propio, sin federación con terceros ni aplicación Android publicada. |
| Decisión | identity-subscription-service emite un JWT HS256 propio (sujeto UUID, roles, jti, email y expiración, 24 h por defecto) firmado con JWT\_SECRET de al menos 32 bytes. El api-gateway y los cinco servicios lo validan con JwtTokenValidator de credicasa-shared-kernel (firma y expiración) y el gateway consulta al servicio de identidad si el token fue revocado (/api/v1/internal/tokens/status, con caché corta). El segundo factor es TOTP propio (M'Raihi et al., 2011) con secretos cifrados con AES-256-GCM. La SPA guarda el token en sessionStorage. |
| Alternativas | Identity Provider OIDC externo o autoalojado (Keycloak, Microsoft Entra ID) con PKCE y JWKS; JWT RS256 con clave pública distribuida; token en memoria con renovación por cookie HttpOnly. |
| Justificación | Las historias US01–US04 se cubren con un solo emisor y un solo cliente, sin el costo de operar un proveedor de identidad adicional en el stack de diez contenedores ni en Azure for Students. |
| Consecuencias | Todos los servicios comparten el secreto de firma, por lo que uno comprometido podría emitir tokens; no se validan iss ni aud; sessionStorage expone el token a un XSS en la misma pestaña, aunque no persiste entre pestañas ni al cerrar el navegador. JwtTokenProviderTest y QA-03 verifican firma, expiración, manipulación y revocación. |
| Criterio de revisión | Migrar a OIDC con PKCE y JWKS (o a RS256 con iss/aud) al incorporar la aplicación Android, un segundo cliente o federación con entidades financieras (fase 2 del Roadmap). |

## 4.4. Diseño y prototipado de interfaces

### 4.4.1. Prototipo de aplicación web

![*(<u>https://www.figma.com/design/hCSWmAPqCy2fG0OpIAcXba/2?node-id=0-1&t=8kfWC15PKdmgYLVR-1</u>)(https://www.figma.com/design/hCSWmAPqCy2fG0OpIAcXba/2?node-id=0-1&t=8kfWC15PKdmgYLVR-1)*](Resources/tf1/word-e68156f9f462.png)

**[<u>https://www.figma.com/design/hCSWmAPqCy2fG0OpIAcXba/2?node-id=0-1&t=8kfWC15PKdmgYLVR-1</u>](https://www.figma.com/design/hCSWmAPqCy2fG0OpIAcXba/2?node-id=0-1&t=8kfWC15PKdmgYLVR-1)**

### 4.4.2. Prototipo de aplicación móvil

![*(<u>https://www.figma.com/design/C1HgDiHKhBV1CVAZjd9t46/1?node-id=0-1&t=FQZIyBFrdkra2JBX-1</u>)(https://www.figma.com/design/C1HgDiHKhBV1CVAZjd9t46/1?node-id=0-1&t=FQZIyBFrdkra2JBX-1)*](Resources/tf1/word-25036e34f682.png)

**[<u>https://www.figma.com/design/C1HgDiHKhBV1CVAZjd9t46/1?node-id=0-1&t=FQZIyBFrdkra2JBX-1</u>](https://www.figma.com/design/C1HgDiHKhBV1CVAZjd9t46/1?node-id=0-1&t=FQZIyBFrdkra2JBX-1)**

### 4.4.3. User Flow Diagrams

Los flujos de usuario resumen los recorridos implementados para el comprador y el asesor inmobiliario (US01–US22), incluidos los estados de error controlados que la interfaz muestra (401, 402, 403, 404, 409 y 429).

![Figura 10 — User flows de CrediCasa para comprador y asesor inmobiliario.](Resources/tf1/word-094fe6590eb0.png)

*Figura 10 — User flows de CrediCasa para comprador y asesor inmobiliario.*

# Capítulo V: Product Implementation, Validation & Deployment

En este capítulo se formaliza la transición desde las especificaciones arquitectónicas abstractas, diagramas conceptuales C4 y decisiones tácticas modeladas en el Capítulo IV hacia su materialización en código fuente ejecutable, verificable y desplegable. El backend de **CrediCasa** ha sido desarrollado en un repositorio independiente bajo el ecosistema de **Java 21** y **Spring Boot 3.3.4**, aplicando con rigor los principios de la **Arquitectura Hexagonal (Ports & Adapters)** y **Domain-Driven Design (DDD)**.

La construcción del sistema responde directamente a los tres *Architectural Drivers* priorizados para la plataforma FinTech/PropTech de FidiaCorp:
1. **Seguridad (Driver 1: ASR-SEC):** Autenticación sin estado (Stateless) mediante JSON Web Tokens (JJWT con HMAC-SHA256) y autorización granular con Control de Acceso Basado en Roles (RBAC para `ROLE_CLIENT` y `ROLE_REALTOR`), mitigando vectores de ataque como IDOR/BOLA (QA-03).
2. **Rendimiento y Precisión Numérica (Driver 2: ASR-PERF):** Motor computacional determinista bajo el método francés ordinario vencido (convención 30/360) utilizando aritmética de precisión arbitraria (`BigDecimal` con escala 6 para tasas y redondeo `HALF_EVEN` a 2 decimales para importes), garantizando el balance del saldo insoluto a 0.00 exacto en la última cuota (AC-02), soporte integral de períodos de gracia total/parcial, cuotas balón, cálculo de TCEA y resolución numérica de TIR mensual por bisección, complementado con caché en memoria (`@Cacheable`) para respuestas de benchmarks financieros sub-100 ms (QA-01).
3. **Modificabilidad e Interoperabilidad (Driver 3: ASR-MOD):** Desacoplamiento estricto del núcleo de dominio respecto a detalles tecnológicos e integraciones con entidades financieras externas (BCP, Interbank y la SBS) mediante puertos canónicos y adaptadores traductores (Anti-Corruption Layer), blindando la arquitectura mediante pruebas automatizadas de bytecode con ArchUnit 1.3.0.

---

<a id="51-testing-suites--general-patterns"></a>
## 5.1. Testing Suites & General Patterns

### 5.1.1. Backend Application Core Testing Suite

#### Enfoque de Pruebas: Estrategia de Pirámide de Testing
La estrategia de aseguramiento de calidad del backend de CrediCasa adopta el modelo de la **pirámide de pruebas (Test Pyramid)**, calibrada específicamente para salvaguardar tanto la lógica matemática de negocio como los límites de la Arquitectura Hexagonal y la integridad de los contratos REST expuestos.

```
                  / \
                 /   \
                / API \             Nivel 3: Pruebas de Integración y Contratos REST
               / & Int \            (Spring Boot Test, MockMvc, H2, Swagger OpenAPI 3.0)
              /---------\
             /           \
            /  ArchUnit   \         Nivel 2: Pruebas de Gobernanza Arquitectónica
           / Architecture  \        (ArchUnit 1.3.0, Verificación estática de bytecode)
          /-----------------\
         /                   \
        /   Unit Tests Core   \     Nivel 1: Pruebas Unitarias de Dominio y Seguridad
       /  (JUnit 5 + Mockito)  \    (Aritmética BigDecimal, Saldo 0.00, JJWT HMAC-SHA256)
      /-------------------------\
```

1. **Nivel 1 — Pruebas Unitarias de Dominio y Seguridad (Domain & Security Core Unit Tests):**
   Constituyen la base de la pirámide y se ejecutan de manera ultra-rápida en memoria pura, sin levantar el contenedor de inversión de control de Spring ni dependencias externas.
   - **Motor Financiero Francés (`FrenchAmortizationEngineTest`):** Valida la corrección del algoritmo de amortización francesa bajo convención bancaria 30/360. Verifica que cada cuota mensual cumpla estrictamente con la ecuación contable `saldoFinal = saldoInicial - amortización`, que la cuota pura iguale a `interés + amortización`, y que la cuota total incorpore con precisión las primas de seguro de desgravamen (calculadas sobre el saldo insoluto inicial del período), seguro multirriesgo de inmueble (sobre el valor comercial del bien) y gastos administrativos (portes fijos). Específicamente, verifica el criterio de aceptación **AC-02**, asegurando que el saldo insoluto en la última cuota (`m == regularMonths`) liquide exactamente a `0.00` sin discrepancias por acumulación de redondeo, tanto en escenarios estándar como en créditos con gracia total, gracia parcial y cuotas balón.
   - **Calculador de Métricas Financieras (`FinancialMetricsCalculator`):** Evalúa la conversión exacta de Tasa Efectiva Anual (TEA) a Tasa Efectiva Mensual (TEM) mediante la equivalencia $(1 + TEA)^{1/12} - 1$, la resolución de la Tasa Interna de Retorno (TIR mensual) mediante un método numérico determinista de bisección con tolerancia $< 10^{-7}$, y la anualización hacia la Tasa de Costo Efectivo Anual (TCEA) conforme a las directivas de la SBS (Resolución SBS N.° 3274-2017).
   - **Proveedor Criptográfico de Tokens JWT (`JwtTokenProviderTest`):** Evalúa la generación segura de tokens firmados mediante clave simétrica HMAC-SHA256 de 256 bits mínimos, la inyección y extracción de claims personalizados (identificador de usuario y roles RBAC `ROLE_CLIENT` / `ROLE_REALTOR`), y el rechazo estricto de tokens con tiempo de expiración vencido (`ExpiredJwtException`), firmas criptográficas forjadas o claves no concordantes (`SignatureException`), y estructuras malformadas (`MalformedJwtException`).

<p align="center">
  <img src="Resources/capitulo-5/ejecucion_french_amortization_tests.png" alt="Figura 5.1. Aprobación de casos de prueba del motor financiero francés determinista en JUnit 5" width="850">
</p>

<p align="center"><em>Figura 5.1. Aprobación de casos de prueba del motor financiero francés determinista en JUnit 5.</em></p>

2. **Nivel 2 — Pruebas de Arquitectura como Código (ArchUnit Automated Governance):**
   Implementadas mediante **ArchUnit 1.3.0** (`HexagonalArchitectureTest`), analizan el bytecode compilado de la aplicación para salvaguardar de forma determinista las fronteras arquitectónicas definidas en el Capítulo IV (ASR-MOD). Estas pruebas garantizan que ningún desarrollador pueda introducir acoplamientos prohibidos:
   - El paquete `domain` (modelos, puertos y servicios de dominio) no debe depender bajo ninguna circunstancia de clases en `infrastructure`, `application` ni `interfaces`.
   - La capa de dominio permanece 100% agnóstica de frameworks (sin anotaciones de Spring, JPA, Hibernate ni librerías de terceros, a excepción de las clases matemáticas estándar de Java).
   - La capa `application` únicamente interactúa con componentes externos a través de interfaces de puertos de salida (`BankingIntegrationPort`, `QuotationRepositoryPort`).
   - Las capas concéntricas respetan estrictamente la regla de dependencia de Clean Architecture (`layeredArchitecture`).

<p align="center">
  <img src="Resources/capitulo-5/ejecucion_archunit_hexagonal_tests.png" alt="Figura 5.2. Verificación estricta de reglas de arquitectura hexagonal mediante ArchUnit" width="850">
</p>

<p align="center"><em>Figura 5.2. Verificación estricta de reglas de arquitectura hexagonal mediante ArchUnit.</em></p>

3. **Nivel 3 — Pruebas de Integración y Contrato de API (Integration & REST API Contract Tests):**
   Verifican el funcionamiento coordinado entre capas utilizando `@SpringBootTest` con perfil de prueba y base de datos relacional en memoria (H2).
   - **Persistencia Desacoplada (`QuotationRepositoryAdapter`):** Verifica que el agregado de dominio `Quotation` y su colección de cuotas `Installment` se mapeen fielmente a las tablas relacionales (`quotations` e `installments`) mediante Spring Data JPA, validando la recuperación transaccional del cronograma completo con optimización de consulta (`findByIdWithInstallments` con join fetch) para evitar el problema de rendimiento de $N+1$ queries.
   - **Controladores REST y OpenAPI (`SimulationController`, `BankRatesController`, `AuthController`):** Validan el correcto manejo de peticiones HTTP, el parsing de payloads JSON con validaciones declarativas Jakarta Validation (`@Valid`), la emisión de respuestas estructuradas conforme al estándar RFC 7807 (`ProblemDetail`) ante excepciones de negocio (`RestExceptionHandler`), y el filtrado de seguridad por token Bearer en el pipeline de Spring Security 6.

---

#### Matriz de Casos de Prueba Automatizados
La siguiente tabla consolida la suite de pruebas automatizadas del backend, relacionando cada prueba con el componente bajo análisis, el tipo de verificación, el driver arquitectónico respaldado y el resultado de su ejecución en el pipeline de Maven:

| ID | Módulo / Clase bajo Prueba | Tipo de Test | Escenario / Driver Validado | Resultado Esperado | Estado |
|---|---|---|---|---|---|
| **TC-DOM-01** | `FrenchAmortizationEngine` | Unit Test (JUnit 5) | **Escenario Mandatorio (ASR-PERF & AC-02):** Crédito de S/. 200,000 a 20 años (240 meses) con TEA 8.50%, seguro de desgravamen (0.05% mensual sobre saldo) y seguro de inmueble (0.025% mensual). | El cronograma genera exactamente 240 cuotas; en cada período se cumple `saldoFinal = saldoInicial - amortización`; la suma de amortizaciones liquida exactamente los S/. 200,000.00; el saldo insoluto en la cuota 240 liquida a exactamente **0.00**; TCEA > TEA. | **APROBADO** (Passed) |
| **TC-DOM-02** | `FrenchAmortizationEngine` | Unit Test (JUnit 5) | **Período de Gracia Total (ASR-PERF):** Crédito de S/. 150,000 a 10 años (120 meses) con 6 meses de gracia total. | En los primeros 6 meses la amortización es 0.00, cuota pura es 0.00 y los intereses se capitalizan al saldo insoluto; en el mes 7 se recalcula la cuota constante; la cuota 120 liquida el saldo final a exactamente **0.00**. | **APROBADO** (Passed) |
| **TC-DOM-03** | `FrenchAmortizationEngine` | Unit Test (JUnit 5) | **Período de Gracia Parcial (ASR-PERF):** Crédito de S/. 100,000 a 5 años (60 meses) con 3 meses de gracia parcial. | En los primeros 3 meses la amortización es 0.00 y la cuota cubre exactamente el interés generado (el saldo no varía); en los meses restantes amortiza regularmente; la cuota 60 liquida el saldo final a exactamente **0.00**. | **APROBADO** (Passed) |
| **TC-DOM-04** | `FrenchAmortizationEngine` | Unit Test (JUnit 5) | **Cuota Balón al Vencimiento (ASR-PERF):** Crédito de S/. 180,000 a 10 años (120 meses) con cuota balón de S/. 25,000 programada en el mes 120. | Las cuotas ordinarias 1 a 119 se reducen descontando el valor presente del balón; en la cuota 120 la amortización absorbe íntegramente el monto balón y el saldo insoluto final es **0.00**. | **APROBADO** (Passed) |
| **TC-DOM-05** | `FinancialMetricsCalculator` | Unit Test (JUnit 5) | **Precisión de Indicadores SBS (ASR-PERF & AC-01):** Conversión de TEA a TEM y resolución numérica de TIR mensual y TCEA con flujos reales. | `TEM = (1 + TEA)^(1/12) - 1` con 6 decimales; el algoritmo de bisección converge en menos de 50 iteraciones con tolerancia $< 10^{-7}$; la TCEA anualizada resultante supera la TEA al incluir primas de seguros y portes. | **APROBADO** (Passed) |
| **TC-SEC-01** | `JwtTokenProvider` | Unit Test (JUnit 5) | **Emisión de Tokens JWT y Roles (ASR-SEC):** Generación de token JWT para usuario autenticado con roles RBAC (`ROLE_REALTOR`, `ROLE_CLIENT`). | Retorna token no nulo con formato estándar de 3 segmentos (Header.Payload.Signature); `validateToken()` retorna `true`; `getUsernameFromToken()` y `getRolesFromToken()` extraen exactamente las credenciales inyectadas. | **APROBADO** (Passed) |
| **TC-SEC-02** | `JwtTokenProvider` | Unit Test (JUnit 5) | **Rechazo de Token Expirado (ASR-SEC):** Verificación de token JWT cuyo tiempo de expiración ha transcurrido. | `validateToken()` captura la excepción `ExpiredJwtException`, registra la traza de seguridad y retorna `false`, impidiendo el acceso a los recursos del sistema. | **APROBADO** (Passed) |
| **TC-SEC-03** | `JwtTokenProvider` | Unit Test (JUnit 5) | **Rechazo de Firma Falsificada (ASR-SEC & QA-03):** Intento de validación de token firmado con clave secreta HMAC externa no autorizada. | `validateToken()` detecta discrepancia en la firma criptográfica (`SignatureException`) y retorna `false`, previniendo ataques de falsificación o elevación de privilegios. | **APROBADO** (Passed) |
| **TC-SEC-04** | `JwtTokenProvider` | Unit Test (JUnit 5) | **Robustez ante Tokens Malformados (ASR-SEC):** Validación de cadenas de texto vacías, nulas o con caracteres corruptos. | Retorna `false` de forma defensiva sin arrojar excepciones no controladas en el hilo de ejecución HTTP. | **APROBADO** (Passed) |
| **TC-ARC-01** | `HexagonalArchitectureTest` | Arch Test (ArchUnit) | **Aislamiento Dominio-Infraestructura (ASR-MOD):** Regla `domainMustNotDependOnInfrastructure`. | 0 violaciones. Ninguna clase en `com.fidiacorp.credicasa.domain..` importa clases de `com.fidiacorp.credicasa.infrastructure..`. | **APROBADO** (Passed) |
| **TC-ARC-02** | `HexagonalArchitectureTest` | Arch Test (ArchUnit) | **Aislamiento Dominio-Aplicación (ASR-MOD):** Regla `domainMustNotDependOnApplication`. | 0 violaciones. El núcleo de negocio de dominio no tiene conocimiento ni referencias a orquestadores de la capa de aplicación. | **APROBADO** (Passed) |
| **TC-ARC-03** | `HexagonalArchitectureTest` | Arch Test (ArchUnit) | **Aislamiento Dominio-Interfaces (ASR-MOD):** Regla `domainMustNotDependOnInterfaces`. | 0 violaciones. El dominio es totalmente agnóstico de controladores REST, DTOs de transporte y anotaciones OpenAPI / Swagger. | **APROBADO** (Passed) |
| **TC-ARC-04** | `HexagonalArchitectureTest` | Arch Test (ArchUnit) | **Desacoplamiento de Aplicación (ASR-MOD):** Regla `applicationMustNotDependOnInfrastructure`. | 0 violaciones. Los casos de uso de aplicación interactúan con infraestructura exclusivamente mediante interfaces de puertos (`BankingIntegrationPort`, `QuotationRepositoryPort`). | **APROBADO** (Passed) |
| **TC-ARC-05** | `HexagonalArchitectureTest` | Arch Test (ArchUnit) | **Gobernanza Hexagonal en Capas (ASR-MOD):** Regla `hexagonalLayersRespectDependencies` (`layeredArchitecture`). | 0 violaciones. La dirección de las dependencias apunta estrictamente hacia el centro (inversión de dependencias). | **APROBADO** (Passed) |
| **TC-INT-01** | `QuotationRepositoryAdapter` | Integration Test (JPA + H2) | **Persistencia de Cotización y Cronograma (ASR-PERF):** Guardado y recuperación transaccional de cotización con sus 240 cuotas de amortización. | Se inserta la cotización padre y sus 240 cuotas hijas en una única transacción atómica; la consulta optimizada `findByIdWithInstallments` carga el agregado completo en memoria sin emitir $N+1$ queries. | **APROBADO** (Passed) |
| **TC-INT-02** | `BankingIntegrationCompositeAdapter` | Integration Test (Spring) | **Orquestación de Adaptadores Bancarios (ASR-MOD):** Despacho polimórfico de cotizaciones hacia BCP, Interbank y fallback SBS. | La llamada a `fetchBankQuote("BCP", ...)` invoca `BcpBankingAdapter`, traduce el contrato propietario `BcpExternalContractResponse` y retorna el formato canónico `BankRateBenchmark`. | **APROBADO** (Passed) |
| **TC-API-01** | `SimulationController` | Integration Test (MockMvc) | **Cálculo de Simulación Hipotecaria (ASR-SEC & ASR-PERF):** Petición `POST /api/v1/simulations/calculate` con token JWT de rol `ROLE_CLIENT`. | Retorna código HTTP 201 Created con el payload `SimulationResponseDto` completo, verificando saldo final 0.00 y métricas TCEA/VAN/TIR calculadas. | **APROBADO** (Passed) |
| **TC-API-02** | `BankRatesController` | Integration Test (MockMvc) | **Consulta de Benchmarks SBS con Caché (ASR-PERF):** Petición `GET /api/v1/banking/benchmarks` con medición de latencia. | Retorna código HTTP 200 OK con la cabecera `X-Response-Time-Ms`; consultas repetidas son despachadas desde memoria (`@Cacheable`) en latencias sub-100 ms. | **APROBADO** (Passed) |

<p align="center">
  <img src="Resources/capitulo-5/reporte_surefire_mvn_test.png" alt="Figura 5.3. Ejecución exitosa de la suite de pruebas del backend en Java" width="850">
</p>

<p align="center"><em>Figura 5.3. Ejecución exitosa de la suite de pruebas del backend en Java (reporte Maven Surefire).</em></p>

---

### 5.1.2. Pattern Based Backend Application(s)

#### Implementación de Patrones de Diseño Arquitectónico y de Software
El backend de CrediCasa ha sido estructurado siguiendo patrones de diseño canónicos para garantizar que los requerimientos de calidad no dependan de buenas intenciones de codificación, sino de mecanismos formales incorporados en el diseño:

```
com.fidiacorp.credicasa/
├── domain/                                    # Núcleo de Dominio puro (agnóstico de frameworks)
│   ├── model/                                 # Entidades y Value Objects inmutables (Quotation, Installment, FinancialMetrics)
│   ├── ports/
│   │   ├── in/                                # Puertos de entrada / Casos de uso (CalculateScheduleUseCase, GetBankRatesUseCase)
│   │   └── out/                               # Puertos de salida (BankingIntegrationPort, QuotationRepositoryPort)
│   └── service/                               # Servicios de dominio computacionales (FrenchAmortizationEngine, FinancialMetricsCalculator)
├── application/                               # Capa de Orquestación de Aplicación
│   ├── dto/                                   # Data Transfer Objects de entrada y salida (Requests & Responses)
│   └── usecase/                               # Implementación de casos de uso (CalculateCreditSimulationService, GetBankRatesService)
├── infrastructure/                            # Adaptadores Secundarios y Detalles Técnicos
│   ├── adapters/
│   │   └── banking/                           # Adaptadores bancarios y regulatorio (BcpBankingAdapter, InterbankBankingAdapter, SbsAdapter)
│   ├── persistence/                           # Adaptador de persistencia JPA (QuotationRepositoryAdapter, QuotationJpaRepository, Entities)
│   └── security/                              # Seguridad Spring Security 6 (SecurityConfig, JwtTokenProvider, JwtAuthFilter)
└── interfaces/                                # Adaptadores Primarios / Exposición de API
    └── rest/                                  # Controladores REST (SimulationController, BankRatesController, AuthController, OpenApiConfig)
```

<p align="center">
  <img src="Resources/capitulo-5/estructura_paquetes_hexagonal.png" alt="Figura 5.4. Estructura de paquetes bajo Arquitectura Hexagonal en Spring Boot" width="850">
</p>

<p align="center"><em>Figura 5.4. Estructura de paquetes bajo Arquitectura Hexagonal en Spring Boot.</em></p>

1. **Patrón Ports & Adapters (Arquitectura Hexagonal):**
   - **Puertos de Entrada (`domain.ports.in`):** Definen las capacidades que ofrece el núcleo de negocio al mundo exterior. Por ejemplo, `CalculateScheduleUseCase` declara el método `Quotation calculateAndIssue(CalculateScheduleCommand command)`. La capa de aplicación (`CalculateCreditSimulationService`) implementa este puerto y orquesta la ejecución sin acoplarse a protocolos de transporte como HTTP o gRPC.
   - **Puertos de Salida (`domain.ports.out`):** Definen las dependencias que el dominio necesita del exterior. La interfaz `BankingIntegrationPort` desacopla completamente el núcleo financiero de los sistemas bancarios comerciales, definiendo métodos canónicos como `List<BankRateBenchmark> fetchMarketBenchmarks(Currency currency)` y `BankRateBenchmark fetchBankQuote(String bankCode, Currency currency, BigDecimal propertyValue, BigDecimal loanAmount, int termMonths)`.
   - **Adaptadores de Integración Bancaria (Anti-Corruption Layer - ACL):** Cada entidad bancaria externa expone contratos propietarios dispares. El adaptador `BcpBankingAdapter` simula la llamada a la API propietaria de BCP recibiendo un `BcpExternalContractResponse` (con nomenclatura propia del banco: `cod_banco`, `desc_producto`, `tea_promedio_ponderada`, `ratio_ltv_max`) y lo traduce al modelo canónico de dominio `BankRateBenchmark` de CrediCasa mediante un método privado de mapeo (`mapToCanonicalDomain`). De igual forma opera `InterbankBankingAdapter`. El componente `BankingIntegrationCompositeAdapter` implementa directamente `BankingIntegrationPort` actuando como un despachador polimórfico y proveyendo un mecanismo de *fallback* hacia `SbsAdapter` cuando se consulta una entidad no especializada, garantizando alta resiliencia y modificabilidad (Driver 3: ASR-MOD).

<p align="center">
  <img src="Resources/capitulo-5/adaptador_bcp_banking_mapping.png" alt="Figura 5.5. Mapeo de contratos bancarios propietarios en adaptadores desacoplados de infraestructura" width="850">
</p>

<p align="center"><em>Figura 5.5. Mapeo de contratos bancarios propietarios en adaptadores desacoplados de infraestructura (BcpBankingAdapter.java).</em></p>

2. **Patrón Repository:**
   - Desacopla la lógica de negocio del mecanismo de persistencia física (PostgreSQL / H2). La interfaz de dominio `QuotationRepositoryPort` establece las operaciones de almacenamiento utilizando exclusivamente tipos de dominio (`Quotation save(Quotation quotation)`, `Optional<Quotation> findById(UUID id)`).
   - La clase `QuotationRepositoryAdapter` implementa dicho puerto en la capa de infraestructura, inyectando `QuotationJpaRepository` (Spring Data JPA). Este adaptador asume la responsabilidad de traducir entre los agregados de dominio inmutables y las entidades mutables de persistencia relacional (`QuotationJpaEntity` y sus hijas `InstallmentJpaEntity`), gestionando transacciones atómicas mediante `@Transactional` y aislando el dominio de anotaciones de base de datos como `@Entity`, `@Table` o `@Column`.

3. **Patrón Factory / Builder / Command Object:**
   - **Command Object (`CalculateScheduleCommand`):** Encapsula todos los parámetros requeridos para el cómputo de la simulación crediticia de forma inmutable y validada, agrupando el monto del préstamo, plazo, tasa de interés, período de gracia, cuota balón, primas de seguros y datos del prestatario en un solo objeto cohesivo.
   - **Domain Factory (`FrenchAmortizationEngine.generateQuotation`):** Actúa como una factoría de dominio que valida la coherencia matemática del comando, ejecuta la simulación período a período, calcula los indicadores financieros consolidados e instancia el agregado raíz `Quotation` con su lista inmutable de cuotas `Installment` y sus métricas `FinancialMetrics`. Este mecanismo asegura que ninguna cotización pueda nacer en un estado inconsistente o con saldos desbalanceados.

4. **Patrón Strategy y Motor Computacional Determinista:**
   - La resolución de la tabla de amortización se desacopla del cálculo de indicadores consolidados. `FrenchAmortizationEngine` encapsula el algoritmo del método francés bajo convención 30/360, mientras que `FinancialMetricsCalculator` encapsula las estrategias matemáticas para calcular TEM, TCEA, VAN y TIR mensual por el método numérico de bisección. Esto permite optimizar o reemplazar el solucionador numérico de raíces en el futuro sin afectar el motor de generación de cuotas (Open/Closed Principle).
   - **Liquidación del Saldo a Cero Absoluto (AC-02):** En la última cuota regular (`m == regularMonths`), el motor asigna de forma determinista `amortización = initialBalance`, recalculando la cuota final como `amortización + interés` y fijando el saldo final en `BigDecimal.ZERO.setScale(2, HALF_EVEN)` exacto, absorbiendo cualquier diferencia residual de redondeo y garantizando que la sumatoria de amortizaciones iguale al préstamo inicial al céntimo.

<p align="center">
  <img src="Resources/capitulo-5/codigo_ajuste_saldo_cero_motor.png" alt="Figura 5.6. Implementación en código Java del ajuste determinista de balance a cero" width="850">
</p>

<p align="center"><em>Figura 5.6. Implementación en código Java del ajuste determinista de balance a cero (criterio AC-02 en FrenchAmortizationEngine.java).</em></p>

5. **Patrón Cache-Aside:**
   - Implementado mediante la anotación `@Cacheable("sbsBenchmarks")` en el servicio `GetBankRatesService`. Al consultar las tasas promedio de la SBS a través de `GET /api/v1/banking/benchmarks`, el sistema consulta la memoria caché de Spring Boot. Si el dato ya fue obtenido previamente, se despacha en menos de 5 ms sin invocar al adaptador externo, satisfaciendo el requerimiento de latencia sub-100 ms (ASR-PERF / QA-01) y protegiendo el sistema ante fallas de red o indisponibilidad del regulador (QA-02).

6. **Patrón Interceptor / Filter (Spring Security 6):**
   - El filtro `JwtAuthFilter` extiende `OncePerRequestFilter` e intercepta cada petición HTTP antes de llegar a los controladores REST. Extrae el token portador del encabezado `Authorization: Bearer <token>`, valida su integridad criptográfica y expiración mediante `JwtTokenProvider`, e inyecta la autenticación con roles RBAC (`ROLE_CLIENT`, `ROLE_REALTOR`) en el `SecurityContextHolder`. Esto permite una arquitectura completamente sin estado (Stateless), escalable horizontalmente en contenedores Docker y segura ante vulnerabilidades de sesión (ASR-SEC / QA-03).

<p align="center">
  <img src="Resources/capitulo-5/swagger_ui_openapi_endpoints.png" alt="Figura 5.7. Catálogo interactivo de endpoints REST en Swagger UI" width="850">
</p>

<p align="center"><em>Figura 5.7. Catálogo interactivo de endpoints REST en Swagger UI (/swagger-ui.html).</em></p>

---

#### Trazabilidad Táctica - Driver Arquitectónico
La siguiente tabla formal establece la correspondencia directa entre cada **Driver Arquitectónico** definido en el Capítulo IV, la **Táctica Arquitectónica** seleccionada, el **Patrón de Diseño o Componente** en código y las **Clases de Referencia** en el repositorio del backend:

| Driver Arquitectónico | Táctica Empleada | Patrón de Diseño / Componente en Código | Clase(s) de Referencia |
|---|---|---|---|
| **Driver 1: Seguridad (ASR-SEC / QA-03)** | **Autenticar Actores (Authenticate Actors):** Verificación de identidad digital sin almacenamiento de sesión en servidor. | *Stateless Authentication Pattern* & *JWT Bearer Token Filter* | `SecurityConfig`, `JwtTokenProvider`, `JwtAuthFilter`, `AuthController` |
| **Driver 1: Seguridad (ASR-SEC / QA-03)** | **Autorizar Actores (Authorize Actors):** Restricción de acceso a recursos de simulación y cotización según perfil de usuario. | *Role-Based Access Control (RBAC)* & *Method Security* (`@PreAuthorize`) | `SecurityConfig`, `SimulationController`, `BankRatesController` |
| **Driver 1: Seguridad (ASR-SEC / QA-03)** | **Cifrar Datos Sensibles (Encrypt Sensitive Data):** Hashing seguro de contraseñas de usuarios registrados. | *Salted Password Hashing* con algoritmo BCrypt (cost factor 10) | `SecurityConfig.passwordEncoder()`, `CustomUserDetailsService` |
| **Driver 2: Rendimiento y Precisión (ASR-PERF / QA-01, AC-01)** | **Aritmética de Precisión Arbitraria:** Eliminación de errores de punto flotante binario en cálculos financieros. | *Value Object* inmutable & Aritmética `BigDecimal` (escala 6 para tasas, `HALF_EVEN` a 2 decimales para dinero) | `FrenchAmortizationEngine`, `Installment`, `FinancialMetrics` |
| **Driver 2: Rendimiento y Precisión (ASR-PERF / AC-02)** | **Reconciliación de Balance Final a Cero:** Liquidación determinista del saldo insoluto en la última cuota sin ocultar desfaces. | *Final Period Balancing Algorithm* (amortización = saldo inicial en cuota final) | `FrenchAmortizationEngine.calculateSchedule()` |
| **Driver 2: Rendimiento y Precisión (ASR-PERF / QA-01)** | **Reducción de Latencia por Caché:** Respuestas sub-100 ms para consultas frecuentes de tasas de mercado. | *Cache-Aside Pattern* (`@Cacheable("sbsBenchmarks")`) | `GetBankRatesService`, `BankRatesController` |
| **Driver 2: Rendimiento y Precisión (ASR-PERF / AC-01)** | **Cálculo Numérico Determinista en Memoria:** Resolución rápida de raíces para TIR mensual y TCEA. | *Bisection Root-Finding Algorithm* (tolerancia $< 10^{-7}$) | `FinancialMetricsCalculator.calculateTir()` |
| **Driver 3: Modificabilidad e Interoperabilidad (ASR-MOD / CON-06)** | **Inversión de Dependencias:** Núcleo de negocio desacoplado de bases de datos, web y servicios externos. | *Hexagonal Architecture (Ports & Adapters)* | `CalculateScheduleUseCase`, `BankingIntegrationPort`, `QuotationRepositoryPort` |
| **Driver 3: Modificabilidad e Interoperabilidad (ASR-MOD / QA-02)** | **Encapsular Integraciones Externas:** Aislamiento de formatos propietarios de BCP e Interbank mediante capas anticorrupción. | *Adapter Pattern* & *Composite Dispatcher* con fallback a SBS | `BankingIntegrationCompositeAdapter`, `BcpBankingAdapter`, `InterbankBankingAdapter`, `SbsAdapter` |
| **Driver 3: Modificabilidad e Interoperabilidad (ASR-MOD)** | **Desacoplamiento de Persistencia:** Intercambiabilidad del motor de persistencia relacional sin alterar casos de uso. | *Repository Pattern* con Spring Data JPA | `QuotationRepositoryPort`, `QuotationRepositoryAdapter`, `QuotationJpaRepository` |
| **Driver 3: Modificabilidad e Interoperabilidad (ASR-MOD)** | **Verificación Automatizada de Aislamiento:** Cumplimiento continuo de reglas arquitectónicas en compilación. | *Architecture-as-Code* con ArchUnit 1.3.0 | `HexagonalArchitectureTest` |

<p align="center">
  <img src="Resources/capitulo-5/post_simulation_calculate_response.png" alt="Figura 5.8. Respuesta JSON con cronograma de amortización y balance verificado a cero" width="850">
</p>

<p align="center"><em>Figura 5.8. Petición POST a /api/v1/simulations/calculate y respuesta JSON con cronograma y saldo final verificado a 0.00.</em></p>

---

### 5.1.3. Pattern Based Custom Software Library

Con la finalidad de promover la reutilización de código, evitar redundancias y unificar las respuestas a través de los diferentes componentes de la plataforma CrediCasa, el backend implementa componentes transversales estandarizados:

1. **Gestor Canónico de Errores y Excepciones HTTP (RFC 7807 Problem Details):**
   La clase `RestExceptionHandler` decorada con `@RestControllerAdvice` captura de manera centralizada las excepciones de validación de entrada (`MethodArgumentNotValidException`), errores de parámetros (`IllegalArgumentException`) y violaciones de seguridad. En lugar de retornar trazas de error desestructuradas o mensajes genéricos, genera respuestas tipadas basadas en el estándar industrial **RFC 7807 (Problem Details for HTTP APIs)** utilizando `org.springframework.http.ProblemDetail`. Esto garantiza que los clientes frontend (Angular/React) reciban códigos de error semánticos, marcas temporales y listas de violaciones de validación en una estructura JSON homogénea.

2. **Configuración Global Reutilizable de OpenAPI 3.0 (`OpenApiConfig`):**
   Define de forma centralizada la metadata del microservicio, incluyendo la descripción de los tres drivers arquitectónicos (ASR-SEC, ASR-PERF, ASR-MOD) y la especificación del esquema de seguridad HTTP Bearer (`BearerAuth`). Al inyectar un bean de tipo `OpenAPI`, todos los controladores REST del sistema quedan automáticamente suscritos al contrato global de autenticación, permitiendo a los desarrolladores probar endpoints protegidos directamente desde Swagger UI ingresando el token JWT obtenido del endpoint `/api/v1/auth/login`.

3. **Value Objects Financieros Inmutables:**
   Las clases `BalloonPayment`, `GracePeriod`, `Installment` y `FinancialMetrics` han sido diseñadas bajo el principio de inmutabilidad (Effective Java Item 17). Los métodos factoría estáticos (como `GracePeriod.none()`, `GracePeriod.of(type, months)`, `BalloonPayment.none()`) centralizan la lógica de creación y garantizan la validez del estado interno antes de ser manipulados por el motor de cálculo.

---

### 5.1.4. Framework Pattern Driven Refactoring Report

Durante la fase de construcción y maduración del backend, el equipo ejecutó refactorizaciones sistemáticas guiadas por patrones arquitectónicos para asegurar que la implementación satisfaga estrictamente los drivers de calidad del Capítulo IV:

- **RF-01: Migración Integral de Punto Flotante Primitivo a Aritmética Determinista `BigDecimal`:**
  - *Problema previo:* Las primeras versiones prototipo utilizaban tipos primitivos `double` y `float` para calcular cuotas e intereses, lo que generaba errores acumulados de representación binaria (e.g. residuos de `0.000000000004` o saldos finales como `0.02` en plazos extensos de 240 a 360 meses), violando el criterio AC-02.
  - *Refactorización aplicada:* Se refactorizó el 100% de los cálculos matemáticos en `FrenchAmortizationEngine` y `FinancialMetricsCalculator` para operar con `BigDecimal` y `MathContext.DECIMAL128`. Se fijó la escala de tasas de interés en 6 decimales y la de valores monetarios en 2 decimales con redondeo banquero `RoundingMode.HALF_EVEN`, garantizando liquidación exacta a 0.00 al cierre del crédito (ASR-PERF).

- **RF-02: Aislamiento del Dominio respecto a Entidades de Persistencia JPA:**
  - *Problema previo:* Inicialmente, las clases de modelo `Quotation` e `Installment` contenían anotaciones `@Entity`, `@Id`, `@OneToMany` y dependencias directas a `jakarta.persistence.*`, lo que provocaba que el modelo de negocio estuviese acoplado al ORM Hibernate y dificultaba las pruebas unitarias puras.
  - *Refactorización aplicada:* Se crearon entidades de persistencia dedicadas en la capa de infraestructura (`QuotationJpaEntity`, `InstallmentJpaEntity`), manteniendo las clases de dominio (`Quotation`, `Installment`) como POJOs inmutables libres de frameworks. La clase `QuotationRepositoryAdapter` se encarga de la traducción bidireccional entre ambos mundos, satisfaciendo el principio de independencia tecnológica de la Arquitectura Hexagonal (ASR-MOD).

- **RF-03: Modernización hacia la Cadena de Filtros Declarativa de Spring Security 6:**
  - *Problema previo:* La arquitectura de seguridad empleaba configuraciones obsoletas basadas en la extensión de clases deprecadas (`WebSecurityConfigurerAdapter`), lo que complicaba el mantenimiento y limitaba el uso de arquitecturas nativas basadas en lambdas.
  - *Refactorización aplicada:* Se rediseñó la clase `SecurityConfig` para exponer un bean declarativo de tipo `SecurityFilterChain`, desactivando CSRF por tratarse de una API REST stateless, configurando explícitamente `SessionCreationPolicy.STATELESS` y ubicando `JwtAuthFilter` antes de `UsernamePasswordAuthenticationFilter`. Esta refactorización garantizó que cada petición valide de forma aislada el token JWT sin crear sesiones HTTP en servidor (ASR-SEC).

- **RF-04: Implementación de Gobernanza Arquitectónica como Código con ArchUnit:**
  - *Problema previo:* La separación en capas dependía únicamente de la disciplina manual del equipo durante los pull requests, existiendo el riesgo de que accidentalmente se inyectaran repositorios o controladores dentro de los servicios de dominio.
  - *Refactorización aplicada:* Se incorporó la suite `HexagonalArchitectureTest` utilizando ArchUnit 1.3.0 en la fase de pruebas de Maven. Se configuraron 5 reglas automáticas que fallan el build si alguna clase del dominio o aplicación viola los límites de acceso hacia infraestructura o interfaces, garantizando que el diseño arquitectónico se mantenga incorruptible a lo largo del ciclo de vida del software (ASR-MOD).

- **RF-05: Optimización de Consultas JPA mediante Join Fetch para Erradicar $N+1$ Queries:**
  - *Problema previo:* Al recuperar una cotización que contenía 240 cuotas de amortización, la relación `@OneToMany` ejecutaba una consulta inicial para la cotización y posteriormente 240 consultas individuales en cascada para recuperar cada cuota (`N+1 Selects Problem`), degradando severamente el tiempo de respuesta.
  - *Refactorización aplicada:* Se diseñó la consulta personalizada `@Query("SELECT q FROM QuotationJpaEntity q LEFT JOIN FETCH q.installments WHERE q.id = :id")` en `QuotationJpaRepository`. Esto permite recuperar la cotización completa y sus 240 registros de amortización en un solo viaje de ida y vuelta a la base de datos (Single Query Round-Trip), reduciendo el tiempo de recuperación de base de datos a menos de 15 ms (ASR-PERF).

---

## 5.2. Software Configuration Management

La gestión de configuración de CrediCasa articula tres repositorios independientes bajo control de versiones con Git: informe de arquitectura, backend core y aplicación frontend. Se aplica una rigurosa disciplina de configuración reproducible para garantizar que cualquier miembro del equipo, evaluador o entorno de integración continua pueda compilar, probar y desplegar los artefactos sin discrepancias entre plataformas.

### 5.2.1. Software Development Environment Configuration

La plataforma tecnológica de desarrollo se compone de los siguientes entornos estandarizados y verificados:

| Componente | Configuración comprobada | Archivo de referencia |
|---|---|---|
| **Backend Core** | Java 21 LTS (Oracle OpenJDK / Eclipse Temurin); Spring Boot 3.3.4; Maven 3.9.x; artefacto `com.fidiacorp:credicasa-backend:1.0.0-SNAPSHOT`. | `pom.xml`, `.mvn/wrapper/maven-wrapper.properties` |
| **API & Seguridad** | Spring Web, Jakarta Validation 3.0, Spring Security 6.3, JJWT 0.12.6, TOTP RFC 6238 con cifrado AES-256-GCM. | `pom.xml`, controladores REST y paquete `infrastructure/security` |
| **Persistencia & Migraciones** | Spring Data JPA; PostgreSQL 16; Flyway Core y Flyway PostgreSQL 10.10.0; validación estricta de esquema Hibernate (`ddl-auto: validate`). | `pom.xml`, `src/main/resources/application.yml`, scripts `src/main/resources/db/migration/V1..V7` |
| **Testing Backend** | JUnit 5 (Jupiter), Spring Boot Test, H2 Database en memoria para pruebas de integración, Mockito, ArchUnit 1.3.0, Cucumber JVM 7.18 (`sprint2.feature`). | `pom.xml`, `src/test/java`, `src/test/resources/application.properties` |
| **Documentación de API** | Springdoc OpenAPI Starter WebMvc UI 2.6.0; especificación OpenAPI 3.0 en `/v3/api-docs` y Swagger UI en `/swagger-ui.html`. | `pom.xml`, `ApiContractDocumentation.java`, `OpenApiConfig.java` |
| **Contenedores & Base de Datos** | Docker Engine 24+ y Docker Compose v2; imagen PostgreSQL 16 Alpine; servidor aislado Zonky PostgreSQL 16.14 para pruebas de migración. | `Dockerfile`, `docker-compose.yml`, `docs/deployment.md` |
| **Frontend Web** | Node.js 22+ (validado con Node.js 24 LTS); pnpm 12.15.0; Vue 3.5; Vue Router 5.4; Vite 8.3; Tailwind CSS 4.3; Playwright Test 1.64.1. | `package.json`, `pnpm-lock.yaml`, `vite.config.js`, `playwright.config.js` |

**Preparación y ejecución del backend:**
1. **Requisitos:** JDK 21 instalado y configurado en `JAVA_HOME`.
2. **Variables de entorno:** Configurar en `.env` o variables del sistema:
   - `SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/credicasa_db`
   - `SPRING_DATASOURCE_USERNAME=credicasa_user`
   - `SPRING_DATASOURCE_PASSWORD=<contraseña_segura>`
   - `JWT_SECRET=<clave_utf8_minimo_32_bytes>`
   - `TWO_FACTOR_ENCRYPTION_KEY=<base64_32_bytes_aleatorios>` (generable con `openssl rand -base64 32`)
   - `CORS_ALLOWED_ORIGINS=http://localhost:5173,http://127.0.0.1:5173`
3. **Compilación y pruebas:**
   - Ejecutar la suite completa en memoria (H2 + ArchUnit + Cucumber): `mvn verify`
   - Ejecutar la validación aislada de migraciones PostgreSQL 16: `mvn -Ppostgres-migrations verify`
   - Iniciar el servicio en desarrollo: `mvn spring-boot:run`

**Preparación y ejecución del frontend:**
1. **Requisitos:** Node.js >= 22.12.0 y gestor de paquetes **pnpm 12.15.0** (obligatorio según las políticas de desarrollo seguro del proyecto). No se utiliza `npm` ni `yarn`.
2. **Instalación inmutable:**
   ```bash
   pnpm install --frozen-lockfile --ignore-scripts
   ```
3. **Ejecución y pruebas:**
   - Servidor de desarrollo con recarga en caliente: `pnpm dev` (por defecto en `http://localhost:5173`).
   - Pruebas unitarias de controladores, validaciones y modelos: `pnpm test:unit` (ejecuta 36 pruebas nativas mediante `node --test tests/*.test.js`, con 100% de aprobación en ~730 ms).
   - Pruebas de aceptación E2E en navegador real: `pnpm test:e2e` (orquesta el fixture de backend y ejecuta los 6 recorridos de usuario con Playwright en ~10.6 s).
   - Compilación para producción: `VITE_API_BASE_URL=/api/v1 pnpm build` (genera el bundle optimizado en `dist/` en ~550 ms).

### 5.2.2. Source Code Management

La gestión del código fuente se organiza bajo la metodología **GitFlow** en tres repositorios públicos dentro de la organización oficial de GitHub:

| Entregable | Repositorio Oficial | Rama y revisión auditadas |
|---|---|---|
| **Informe de Arquitectura** | [FidiaCorp-report](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-report) | Rama `feature/sprint2-report-remediation` originada de `develop` (base `ca499d3`). |
| **Backend Core** | [FidiaCorp-backend](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend) | Rama `develop`, revisión `8cd35af` (merge final de Task 18: `feature/sprint2-deployment`). |
| **Frontend Web** | [FidiaCorp-FrontEnd](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-FrontEnd) | Rama `develop`, revisión `c4fefcb` (merge final de Task 19: `feature/sprint2-deployment`). |

**Estructura de Ramas y Política GitFlow:**
- `main`: Aloja las versiones productivas estables y etiquetadas (tags) correspondientes a los hitos de entrega del curso (TP1, TF).
- `develop`: Rama central de integración continua donde convergen las características validadas del sprint.
- `feature/<funcionalidad>`: Ramas efímeras creadas para cada tarea técnica del Sprint Backlog. En el Sprint 2 se crearon y fusionaron las ramas:
  - `feature/frontend-setup`: Adopción de pnpm 12.15, configuración de Vite 8.3 y Tailwind CSS 4.3.
  - `feature/account-management` (Tasks 3 y 4): Persistencia de cuentas, registro, login y gestión de perfil.
  - `feature/two-factor-authentication` (Tasks 5 y 6): TOTP RFC 6238, cifrado AES-256-GCM y verificación en login.
  - `feature/session-logout` (Tasks 7 y 8): Cierre de sesión y revocación persistente de tokens Bearer en base de datos.
  - `feature/property-management` (Tasks 9 y 10): Catálogo persistido, filtros multicriterio AND y borrado lógico autorizado.
  - `feature/credit-offer-notifications` (Tasks 11 y 12): Emisión de ofertas bancarias DEMO y notificaciones por sondeo.
  - `feature/payment-schedule` (Tasks 13 y 14): Cronogramas de cuotas idempotentes asociados a ofertas y precisión decimal.
  - `feature/sprint2-testing` (Tasks 15 y 16): Suites de aceptación BDD (Cucumber JVM) y pruebas E2E (Playwright).
  - `feature/sprint2-api-documentation` (Task 17): Especificación formal OpenAPI 3.0 para 24 endpoints.
  - `feature/sprint2-deployment` (Tasks 18 y 19): Migraciones Flyway V1-V7, Docker Compose y servidor Nginx para SPA.

**Convención de Mensajes de Commit (Conventional Commits):**
Todos los commits respetan la estructura semántica estándar: `<tipo>(<alcance>): <descripción corta en imperativo>`. Los tipos autorizados son `feat` (nueva característica), `fix` (corrección de bug), `test` (pruebas automatizadas), `docs` (documentación técnica), `refactor` (modificación interna sin cambio de comportamiento), `chore` (mantenimiento y herramientas) y `merge` (unión de ramas completadas).

<a id="523-source-code-style-guide--conventions"></a>
### 5.2.3. Source Code Style Guide & Conventions

Las directivas de estilo aplicadas de manera estricta y verificada en el proyecto comprenden:

| Aspecto | Convención del proyecto CrediCasa |
|---|---|
| **Estructura de Paquetes Java** | Arquitectura Hexagonal estricta: `domain` (modelos, puertos, servicios puros agnósticos de frameworks), `application` (casos de uso y DTOs de transporte inmutables), `infrastructure` (adaptadores JPA, seguridad Spring Security y adaptadores bancarios externos) e `interfaces/rest` (controladores REST, OpenAPI y manejadores globales de excepciones). |
| **Nomenclatura Java** | Clases e interfaces en `PascalCase` orientadas a roles (`FrenchAmortizationEngine`, `QuotationRepositoryPort`, `TwoFactorController`). Métodos y variables en `camelCase`. Constantes en `UPPER_SNAKE_CASE`. Inyección de dependencias exclusiva por constructor sin `@Autowired` en atributos. |
| **Cálculo Financiero** | Aritmética determinista de precisión arbitraria mediante `BigDecimal` con escala 6 para tasas efectivas y redondeo bancario `RoundingMode.HALF_EVEN` a 2 decimales para importes monetarios. Se prohíbe el uso de tipos primitivos `float` o `double` para el cómputo del saldo insoluto, garantizando el balance exacto a 0.00 en la última cuota (AC-02). |
| **Contratos de API REST** | Endpoints agrupados bajo el prefijo `/api/v1`. Rutas en plural y sustantivos en minúsculas (`/properties`, `/offers`). Códigos de estado HTTP semánticos (200 OK, 201 Created con cabecera `Location`, 204 No Content para borrados o revocaciones, 400 Bad Request, 401 Unauthorized, 403 Forbidden y 404 Not Found). Formato RFC 7807 (`ProblemDetail`) para respuestas de error. |
| **Frontend Vue 3** | Single File Components (SFC) con `<script setup>` y Composition API. Nombres de componentes en `PascalCase` (`TwoFactorSettings.vue`, `NotificationCenter.vue`). Modularización por dominios (`src/account/`, `src/properties/`, `src/offers/`, `src/simulations/`). |
| **Manejo Seguro del Estado en Cliente** | Almacenamiento de tokens de sesión exclusivamente en `sessionStorage` con clave aislada. Prohibición estricta de persistir contraseñas primarias, claves de recuperación o secretos TOTP en el almacenamiento web del navegador. |
| **Especificación de Pruebas BDD** | Archivos `.feature` en sintaxis Gherkin (Cucumber), redactados en lenguaje de negocio claro con escenarios declarativos `Given`, `When`, `Then` y etiquetas por historia (`@US02`, `@US03`, etc.). |

### 5.2.4. Software Deployment Configuration

La configuración de despliegue asegura que el incremento pueda levantarse de manera idéntica y autónoma tanto en entornos de desarrollo local como en contenedores de producción:

**1. Despliegue de Backend y Base de Datos con Docker Compose:**
El archivo `docker-compose.yml` orquesta los servicios de backend y almacenamiento relacional:
```yaml
services:
  credicasa-backend:
    build: .
    ports:
      - "127.0.0.1:8080:8080"
    environment:
      - SPRING_DATASOURCE_URL=jdbc:postgresql://postgres:5432/credicasa_db
      - SPRING_DATASOURCE_USERNAME=${DB_USER:-credicasa_user}
      - SPRING_DATASOURCE_PASSWORD=${DB_PASSWORD}
      - JWT_SECRET=${JWT_SECRET}
      - TWO_FACTOR_ENCRYPTION_KEY=${TWO_FACTOR_ENCRYPTION_KEY}
      - CORS_ALLOWED_ORIGINS=${CORS_ALLOWED_ORIGINS:-http://localhost:5173}
    depends_on:
      postgres:
        condition: service_healthy
  postgres:
    image: postgres:16-alpine
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER:-credicasa_user} -d credicasa_db"]
      interval: 5s
      timeout: 5s
      retries: 5
```

**2. Evolución del Esquema Relacional con Flyway:**
El esquema no depende de generación automática de Hibernate (`hibernate.ddl-auto: validate`). Flyway ejecuta de forma inmutable y secuencial las siguientes 7 migraciones versionadas:
- `V1__init_schema.sql`: Creación de tablas base de cotizaciones y cronogramas (`quotations`, `installments`).
- `V2__accounts.sql`: Creación de la tabla `accounts` con roles RBAC y hashing BCrypt de contraseñas.
- `V3__two_factor.sql`: Estructura para configuración TOTP con columnas para estado pendiente/activo y secreto cifrado.
- `V4__token_revocation.sql`: Tabla `revoked_tokens` con hash SHA-256 del token y marca de tiempo de expiración.
- `V5__properties.sql`: Catálogo de inmuebles con `owner_id`, precio 16+2 decimales, etiquetas y marca de borrado lógico (`deleted_at`).
- `V6__credit_offers_and_notifications.sql`: Tablas `credit_offers` (ofertas bancarias DEMO) y `offer_notifications` (avisos privados con `read_at`).
- `V7__owned_schedules_precision.sql`: Vinculación de cronogramas generados a usuarios propietarios e integridad de precisión monetaria.

**3. Despliegue del Frontend SPA con Nginx:**
La aplicación web compilada (`dist/`) se empaqueta sobre un servidor Nginx optimizado (`deploy/nginx.conf`). Dado que Vue Router utiliza el modo `HTML5 History API`, Nginx está configurado con la directiva `try_files $uri $uri/ /index.html;` para permitir la navegación directa y la recarga en rutas profundas (`/realState`, `/offers/:id`, `/notifications`, `/profile`) sin generar errores 404 HTTP.

**4. Parámetros Críticos y Variables de Entorno del Sistema:**

| Variable | Descripción y Restricciones Técnicas |
|---|---|
| `SPRING_DATASOURCE_URL` | Cadena de conexión JDBC PostgreSQL obligatoria. En Docker apunta a `jdbc:postgresql://postgres:5432/credicasa_db`. |
| `SPRING_DATASOURCE_USERNAME` / `_PASSWORD` | Credenciales exclusivas del usuario de base de datos; nunca se utilizan valores de respaldo ni usuario root. |
| `JWT_SECRET` | Clave criptográfica HMAC-SHA256 obligatoria de al menos 32 bytes UTF-8 (256 bits). |
| `JWT_EXPIRATION_MS` | Período de vigencia del token JWT Bearer en milisegundos (por defecto 86,400,000 ms = 24 horas). |
| `TWO_FACTOR_ENCRYPTION_KEY` | Clave simétrica de 32 bytes en formato Base64 para el algoritmo AES-256-GCM. Indispensable para cifrar y descifrar los secretos TOTP en reposo. |
| `CORS_ALLOWED_ORIGINS` | Lista explícita de orígenes web autorizados separada por comas (`http://localhost:5173`). Se rechazan comodines universales (`*`) en endpoints privados. |
| `SERVER_PORT` | Puerto de escucha HTTP del backend (predeterminado 8080). |
| `VITE_API_BASE_URL` | URL base de consumo HTTP expuesta para el cliente web (en desarrollo `http://localhost:8080/api/v1`; en producción ruta relativa `/api/v1`). |

---

## 5.3. Microservices Implementation

El avance implementa un backend core ejecutable que reúne cálculo hipotecario, autenticación de demostración, consulta de ofertas simuladas y persistencia de cotizaciones. Aunque la arquitectura objetivo distribuye responsabilidades en varios servicios, el código examinado corresponde a una aplicación Spring Boot. No se contabilizan sus capas o adaptadores como microservicios independientes.

### 5.3.1. Sprint 1

La numeración de los apartados del sprint continúa bajo 5.3 para evitar colisiones con 5.1 y 5.2. Se presenta el alcance ejecutado en el corte inicial de arquitectura base (28 de septiembre al 8 de octubre de 2026), priorizando la construcción del núcleo determinista de cálculo financiero, la configuración de la Arquitectura Hexagonal y la verificación automatizada de gobernanza arquitectónica.

#### 5.3.1.1. Sprint Backlog 1

A continuación se presenta el Sprint Backlog del primer incremento técnico, desglosado bajo el estándar del curso en historias de usuario, tareas técnicas, estimación de esfuerzo, responsables y estado de entrega:

| **User Story** | | **Work-Item / Task** | | | | | |
|---|---|---|---|---|---|---|---|
| **Id** | **Title** | **Id** | **Title** | **Description** | **Estimation (Hours)** | **Assigned To** | **Status** |
| US01 | Ingreso seguro con credenciales | S1-T01 | Configuración base de Spring Security | Configurar cadena de filtros `SecurityFilterChain` y autenticación sin estado con JJWT | 6 | Diego Pumahualcca | Done |
| US01 | Ingreso seguro con credenciales | S1-T02 | Implementar AuthController y login en memoria | Desarrollar endpoint `POST /api/v1/auth/login` con validación de credenciales y retorno de Bearer Token | 4 | Diego Pumahualcca | Done |
| US11 | Cálculo y cronograma de amortización | S1-T03 | Implementar motor financiero francés determinista | Construir `FrenchAmortizationEngine` con `BigDecimal`, convención 30/360, gracia total/parcial, cuotas balón y saldo cero (AC-02) | 12 | Diego Ramos | Done |
| US11 | Cálculo y cronograma de amortización | S1-T04 | Implementar calculador de métricas SBS | Desarrollar `FinancialMetricsCalculator` para conversión TEA a TEM y resolución numérica de TIR mensual y TCEA por bisección | 8 | Diego Ramos | Done |
| US11 | Cálculo y cronograma de amortización | S1-T05 | Implementar SimulationController y DTOs | Desarrollar endpoints `POST /simulations/calculate` y `GET /simulations/{id}` con validaciones Jakarta | 6 | Oliver Jonseck | Done |
| US11 | Cálculo y cronograma de amortización | S1-T06 | Persistencia desacoplada de cotizaciones | Implementar `QuotationRepositoryPort` y `QuotationRepositoryAdapter` con Spring Data JPA y H2/PostgreSQL | 8 | Jesus Godoy | Done |
| US12 | Consulta de tasas referenciales bancarias | S1-T07 | Implementar adaptadores bancarios simulados | Desarrollar `BankingIntegrationCompositeAdapter`, `BcpBankingAdapter`, `InterbankBankingAdapter` y `SbsAdapter` con caché | 6 | Luis Sebastián Rubio | Done |
| US12 | Consulta de tasas referenciales bancarias | S1-T08 | Implementar BankRatesController | Exponer `GET /api/v1/banking/benchmarks` y `GET /api/v1/banking/banks/{bankCode}/offer` | 4 | Oliver Jonseck | Done |
| TS01 | Gobernanza arquitectónica automatizada | S1-T09 | Automatizar reglas de arquitectura con ArchUnit | Construir `HexagonalArchitectureTest` con 5 reglas de aislamiento de dependencias entre capas | 6 | Luis Sebastián Rubio | Done |
| TS02 | Configuración del entorno frontend | S1-T10 | Inicializar proyecto Vue 3 y enrutador base | Configurar Vite, Vue Router y maquetación preliminar de layout y vista Home | 6 | Oliver Jonseck | Done |
| TS03 | Despliegue y contenerización base | S1-T11 | Construir Dockerfile y Docker Compose | Crear manifiestos de empaquetado multi-stage con Temurin 21 y servicio PostgreSQL 16 | 4 | Jesus Godoy | Done |

#### 5.3.1.2. Development Evidence for Sprint Review

El historial de commits del Sprint 1 refleja el desarrollo incremental del backend hexagonal y la maquetación inicial del frontend:

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| CrediCasa-Backend | main | `46c2deb` | feat: Bootstrap CrediCasa backend core service | Incorporación inicial de la estructura hexagonal, motor francés, adaptadores bancarios y controladores REST | 08/10/2026 |
| CrediCasa-Backend | develop | `90e52b6` | Refactor: Auth user store and ArchUnit rule | Ajuste del almacenamiento de usuarios de autenticación y flexibilización de regla ArchUnit | 08/10/2026 |
| CrediCasa-FrontEnd | develop | `81773a4` | first commit | Configuración inicial del proyecto con Vite y dependencias base | 08/10/2026 |
| CrediCasa-FrontEnd | develop | `538fb73` | add layout and router functionality | Implementación de componentes de layout y configuración del enrutador | 08/10/2026 |
| CrediCasa-FrontEnd | develop | `c446221` | add home view | Vista principal de inicio Home para presentación preliminar | 08/10/2026 |

<p align="center"><img src="Resources/capitulo-5/estructura_paquetes_hexagonal.png" alt="Estructura del backend por capas hexagonales" width="700"></p>

<p align="center"><img src="Resources/capitulo-5/codigo_ajuste_saldo_cero_motor.png" alt="Código de ajuste del saldo final del cronograma" width="850"></p>

<p align="center"><img src="Resources/capitulo-5/adaptador_bcp_banking_mapping.png" alt="Traducción del contrato simulado BCP al modelo del dominio" width="850"></p>

#### 5.3.1.3. Testing Suite Evidence for Sprint Review

En el corte de Sprint 1 se automatizaron 9 casos de prueba ejecutados bajo Maven Surefire con resultado exitoso (0 fallos, 0 errores, 0 omitidos):

| Suite de Prueba | Archivo de Código | Tipo | Reglas o Comportamiento Cubierto | Estado |
|---|---|---|---|---|
| **French Amortization Engine** | `FrenchAmortizationEngineTest.java` | JUnit 5 | 4 escenarios: Crédito estándar de S/ 200,000 a 240 meses con saldo 0.00 exacto, período de gracia total con capitalización de intereses, período de gracia parcial y amortización de cuota balón en el último mes. | **APROBADO** |
| **Hexagonal Architecture** | `HexagonalArchitectureTest.java` | ArchUnit 1.3.0 | 5 reglas de arquitectura: Dominio no depende de infraestructura, aplicación ni interfaces; aplicación no depende de infraestructura; y las capas respetan las dependencias concéntricas. | **APROBADO** |

<p align="center"><img src="Resources/capitulo-5/ejecucion_french_amortization_tests.png" alt="Evidencia de pruebas del motor francés" width="850"></p>

<p align="center"><img src="Resources/capitulo-5/ejecucion_archunit_hexagonal_tests.png" alt="Evidencia de reglas de arquitectura ArchUnit" width="850"></p>

<p align="center"><img src="Resources/capitulo-5/reporte_surefire_mvn_test.png" alt="Resumen Maven: nueve pruebas, sin fallos ni errores" width="850"></p>

#### 5.3.1.4. Execution Evidence for Sprint Review

La verificación funcional del backend en Sprint 1 se realizó mediante peticiones HTTP a `http://localhost:8080/api/v1/simulations/calculate`:

<p align="center"><img src="Resources/capitulo-5/post_simulation_calculate_response.png" alt="Ejecución local de la simulación: HTTP 201 y saldo final cero" width="850"></p>

- **Petición ejecutada:** Préstamo de S/ 200,000.00 a 240 meses (20 años) con TEA de 8.50%, seguro de desgravamen de 0.05% y seguro de inmueble de 0.025%.
- **Respuesta obtenida:** Código **HTTP 201 Created**, tiempo de respuesta **126 ms**, y cuota 240 con `finalBalance: 0.00` exacto, satisfaciendo el criterio **AC-02** y el driver **ASR-PERF**.

#### 5.3.1.5. Microservices Documentation Evidence for Sprint Review

La API REST del core de CrediCasa en Sprint 1 expuso 5 operaciones clave a través de Swagger UI:

| Método HTTP | Ruta del Endpoint | Parámetros | Ejemplo de Request / Response | Códigos de Estado |
|---|---|---|---|---|
| `POST` | `/api/v1/auth/login` | Body JSON | Req: `{"email":"client@credicasa.pe","password":"Password123!"}`<br>Res: `{"token":"eyJhbGci...","type":"Bearer","expiresIn":86400000}` | `200 OK`, `401 Unauthorized` |
| `POST` | `/api/v1/simulations/calculate` | Body JSON, Bearer Auth | Req: `{"loanAmount":200000.00,"termMonths":240,"annualInterestRate":0.085,"currency":"PEN"}`<br>Res: `{"quotationId":"...","schedule":[...],"metrics":{"tcea":0.0984}}` | `201 Created`, `400 Bad Request`, `401 Unauthorized` |
| `GET` | `/api/v1/simulations/{id}` | Path variable `id` (UUID), Bearer Auth | Req: `GET /api/v1/simulations/a7b8c9d0-...`<br>Res: Payload completo con 240 cuotas | `200 OK`, `404 Not Found` |
| `GET` | `/api/v1/banking/benchmarks` | Ninguno (público) | Res: `[{"bankName":"BCP","averageTea":0.0820},{"bankName":"Interbank","averageTea":0.0845}]` | `200 OK` |
| `GET` | `/api/v1/banking/banks/{bankCode}/offer` | Path variable `bankCode` (`BCP` o `INTERBANK`), Bearer Auth | Res: `{"bankCode":"BCP","offeredTea":0.0790,"maxTermMonths":300}` | `200 OK`, `404 Not Found` |

<p align="center"><img src="Resources/capitulo-5/swagger_ui_openapi_endpoints.png" alt="Swagger UI del backend CrediCasa con contratos de autenticación, simulación y banca" width="850"></p>

#### 5.3.1.6. Software Deployment Evidence for Sprint Review

El despliegue local del backend se configuró con Docker Compose (`docker-compose.yml`), levantando la imagen multi-stage construida con Maven 3.9 y Temurin 21 junto a un contenedor de PostgreSQL 16 Alpine en una red compartida. Las solicitudes se sirvieron en `http://localhost:8080`, verificando la salud del servicio y la conexión a la base de datos relacional.

#### 5.3.1.7. Team Collaboration Insights during Sprint

Durante el Sprint 1, el equipo organizó los frentes de trabajo técnico distribuyendo la construcción del motor financiero (Diego Ramos), la configuración de Spring Security y JJWT (Diego Pumahualcca), la persistencia desacoplada con JPA (Jesus Godoy), la exposición de interfaces REST (Oliver Jonseck) y las reglas de gobernanza con ArchUnit (Luis Sebastián Rubio). La coordinación se realizó mediante revisiones periódicas de código antes de la integración en la rama `develop`.

#### 5.3.1.8. Kanban Board → TP1

<a id="5318-kanban-board--tp1"></a>

| Por hacer (Sprint 2 y 3) | En desarrollo / validación | Con evidencia disponible (Done) |
|---|---|---|
| Pasarela de pagos (US05). | Integración de login web en frontend (US01). | Motor financiero francés determinista con saldo cero (US11). |
| Gestión completa de catálogo de inmuebles (US07). | Persistencia de cuentas de usuario en base de datos. | Reglas de arquitectura hexagonal ArchUnit aprobadas (TS01). |
| Búsqueda avanzada y filtros de inmuebles (US13, US14). | Despliegue en contenedor Docker validado. | Contratos de API REST documentados en Swagger UI (TS02). |
| Mensajería privada y notificaciones (US16). | Conexión del cliente web Vue con API REST. | Adaptadores bancarios simulados con caché en memoria (US12). |

---

### 5.3.2. Sprint 2

El Sprint 2 comprende la consolidación integral del incremento funcional de CrediCasa correspondiente al **Avance 3**, cubriendo las historias **US02, US03, US04, US08, US10, US11 y US14**. Durante este período (22 al 29 de octubre de 2026), el equipo implementó de extremo a extremo las capacidades de gestión de cuentas y perfil de usuario, seguridad multifactor con TOTP (RFC 6238) y cifrado AES-256-GCM, cierre de sesión con revocación persistente de tokens JWT, catálogo de bienes inmuebles con filtros multicriterio AND y borrado lógico autorizado, emisión atómica de ofertas bancarias DEMO con notificaciones reactivas por sondeo en el frontend, y generación idempotente de cronogramas de amortización vinculados a ofertas.

#### 5.3.2.1. Sprint Backlog 2

A continuación se presenta el Sprint Backlog oficial del Sprint 2, estructurado bajo el estándar formal del curso con asignación de responsables, estimación horaria y estado verificado de finalización:

| **User Story** | | **Work-Item / Task** | | | | | |
|---|---|---|---|---|---|---|---|
| **Id** | **Title** | **Id** | **Title** | **Description** | **Estimation (Hours)** | **Assigned To** | **Status** |
| TS01 | Estabilización y setup del Frontend | S2-T01 | Adopción de pnpm y setup de Vite/Tailwind | Configurar pnpm 12.15, Tailwind CSS 4.3, router con History API y eliminar dependencias obsoletas de PrimeVue | 4 | Oliver Jonseck | Done |
| US01 | Persistencia de cuentas de usuario | S2-T02 | Persistir cuentas e integrar login | Implementar `AccountJpaRepository`, migración Flyway `V2__accounts.sql` y vista `AuthView.vue` | 12 | Jesus Godoy | Done |
| US02 | Edición de perfil de usuario | S2-T03 | Implementar consulta y edición de perfil | Desarrollar `GET/PUT /api/v1/users/me`, validación de correo y vista `ProfileView.vue` | 8 | Oliver Jonseck | Done |
| US03 | Autenticación de segundo factor (2FA) | S2-T04 | Implementar TOTP y cifrado AES-256-GCM | Implementar `TwoFactorController`, generador URI `otpauth://`, cifrado en reposo y vista `TwoFactorSettings.vue` | 16 | Diego Pumahualcca | Done |
| US04 | Cierre de sesión seguro | S2-T05 | Revocación persistente de tokens JWT | Implementar `POST /api/v1/auth/logout`, tabla `revoked_tokens` (`V4__token_revocation.sql`) y limpieza en frontend | 8 | Diego Pumahualcca | Done |
| US07 | Registro de bienes inmuebles | S2-T06 | Persistencia del catálogo de inmuebles | Desarrollar `POST /api/v1/properties`, migración `V5__properties.sql` con etiquetas y formulario de alta | 16 | Jesus Godoy | Done |
| US08 | Eliminación autorizada de inmueble | S2-T07 | Borrado lógico autorizado de propiedad | Desarrollar `DELETE /api/v1/properties/{id}`, modal de confirmación en UI y preservación de snapshots | 8 | Jesus Godoy | Done |
| US14 | Filtrado multicriterio de inmuebles | S2-T08 | Implementar búsqueda textual y filtros AND | Construir consulta JPA multicriterio con normalización de tags, selector `mine=true` y vista `PropertiesView.vue` | 12 | Oliver Jonseck | Done |
| US10 | Notificación de ofertas de crédito | S2-T09 | Emisión atómica de ofertas y avisos | Desarrollar `POST /api/v1/offers`, migración `V6` y vinculación atómica de oferta con notificación privada | 12 | Diego Ramos | Done |
| US10 | Notificación de ofertas de crédito | S2-T10 | Centro de notificaciones y polling | Implementar `GET /api/v1/notifications`, patch de lectura y componente `NotificationCenter.vue` con sondeo cada 5s | 12 | Oliver Jonseck | Done |
| US11 | Cronograma de pagos de ofertas | S2-T11 | Generación idempotente de cronograma | Implementar `POST/GET /offers/{id}/schedule`, migración `V7` y vistas `OfferSchedule.vue`/`ScheduleResult.vue` | 12 | Diego Ramos | Done |
| TS02 | Verificación integral de calidad | S2-T12 | Automatizar suites BDD y Playwright E2E | Diseñar `sprint2.feature` (7 escenarios Cucumber), 36 tests unitarios en Node y 6 journeys en Playwright | 20 | Luis Sebastián Rubio | Done |
| TS03 | Gobierno y documentación de APIs | S2-T13 | Formalizar contratos OpenAPI 3.0 | Construir `ApiContractDocumentation.java` documentando 24 endpoints con esquemas y respuestas de error | 8 | Diego Ramos | Done |
| TS04 | Despliegue y contenerización | S2-T14 | Migraciones Flyway y despliegue SPA Nginx | Configurar `PostgresMigrationIT`, Docker Compose con salud de servicios y servidor Nginx para Vue Router | 6 | Jesus Godoy | Done |
| **Total** | | | | **Esfuerzo total ejecutado y verificado en Sprint 2** | **154** | | **100% Done** |

#### 5.3.2.2. Development Evidence for Sprint Review

A lo largo del Sprint 2, el equipo utilizó la metodología GitFlow trabajando en ramas de características independientes (`feature/*`) que fueron integradas en `develop` tras superar las revisiones de código y las suites de pruebas. La siguiente tabla consolida el historial de commits verificado en ambos repositorios:

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| CrediCasa-Backend | `develop` | `8cd35af` | merge: finish task 18 (feature/sprint2-deployment) | Merge de la rama de despliegue y migraciones Flyway | 29/10/2026 |
| CrediCasa-Backend | `feature/sprint2-deployment` | `c5f70f7` | feat: configure versioned database migrations and backend deployment | Integración de Flyway V1-V7, PostgresMigrationIT y Dockerfile productivo | 29/10/2026 |
| CrediCasa-Backend | `develop` | `54203b1` | merge: finish task 17 (feature/sprint2-api-documentation) | Merge de la rama de contratos y documentación OpenAPI | 28/10/2026 |
| CrediCasa-Backend | `feature/sprint2-api-documentation` | `ced9555` | docs: align OpenAPI and API guide with sprint two contracts | Implementación de ApiContractDocumentation con 24 endpoints y tags | 28/10/2026 |
| CrediCasa-Backend | `develop` | `a768797` | merge: finish task 15 (feature/sprint2-testing) | Merge de la rama de pruebas de aceptación BDD | 28/10/2026 |
| CrediCasa-Backend | `feature/sprint2-testing` | `5b51725` | test(acceptance): execute sprint scenarios and provide isolated browser fixture | Adición de sprint2.feature, Cucumber JVM steps y BrowserFixtureServer | 28/10/2026 |
| CrediCasa-Backend | `develop` | `7dbe62a` | merge: finish task 13 (feature/payment-schedule) | Merge de la rama de cronogramas de pagos de ofertas | 28/10/2026 |
| CrediCasa-Backend | `feature/payment-schedule` | `7462dac` | feat(schedules): enforce ownership and persist idempotent offer payment schedules | Control de destinatario, generación idempotente y migración V7 | 28/10/2026 |
| CrediCasa-Backend | `feature/payment-schedule` | `4440b97` | fix(finance): preserve decimal accuracy against independent reference schedules | Aritmética BigDecimal estricta y liquidación determinista a 0.00 | 28/10/2026 |
| CrediCasa-Backend | `develop` | `121d094` | merge: finish task 11 (feature/credit-offer-notifications) | Merge de la rama de ofertas y notificaciones privadas | 27/10/2026 |
| CrediCasa-Backend | `feature/credit-offer-notifications` | `a44597e` | feat(offers): persist demo credit offers and private notifications atomically | Transaccionalidad atómica para oferta y aviso privado en migración V6 | 27/10/2026 |
| CrediCasa-Backend | `develop` | `9c46712` | merge: finish task 9 (feature/property-management) | Merge de la rama de catálogo de bienes inmuebles | 27/10/2026 |
| CrediCasa-Backend | `feature/property-management` | `8bbfdcd` | feat(properties): persist searchable tagged catalog and authorized deletion | Catálogo persistido en V5, búsqueda textual, tags AND y borrado lógico | 27/10/2026 |
| CrediCasa-Backend | `develop` | `b279adc` | merge: finish task 7 (feature/session-logout) | Merge de la rama de cierre de sesión seguro | 27/10/2026 |
| CrediCasa-Backend | `feature/session-logout` | `bacaa8a` | feat(security): revoke current JWT sessions persistently on logout | Tabla revoked_tokens en V4 y filtro de validación Bearer con hash SHA-256 | 27/10/2026 |
| CrediCasa-Backend | `develop` | `73efa5d` | merge: finish task 5 (feature/two-factor-authentication) | Merge de la rama de segundo factor de autenticación | 27/10/2026 |
| CrediCasa-Backend | `feature/two-factor-authentication` | `2e8bf78` | feat(security): add encrypted TOTP enrollment and login verification | Generación TOTP RFC 6238, cifrado AES-256-GCM y verificación en login | 27/10/2026 |
| CrediCasa-Backend | `develop` | `79328ab` | merge: finish account management (task 3) | Merge de la rama de gestión de cuentas | 27/10/2026 |
| CrediCasa-Backend | `feature/account-management` | `4ca5c74` | feat(accounts): persist registration and authenticated profile management | Registro CLIENT, BCrypt, endpoints /users/me y migración V2 | 27/10/2026 |
| CrediCasa-FrontEnd | `develop` | `c4fefcb` | merge: finish task 19 (feature/sprint2-deployment) | Merge de la configuración de compilación de producción y Nginx SPA | 29/10/2026 |
| CrediCasa-FrontEnd | `feature/sprint2-deployment` | `fec0e91` | feat: configure frontend production builds and SPA deployment | Configuración de Nginx con HTML5 history mode y validación de variables | 29/10/2026 |
| CrediCasa-FrontEnd | `develop` | `4204b21` | merge: finish task 16 (feature/sprint2-testing) | Merge de las suites de pruebas unitarias y Playwright E2E | 28/10/2026 |
| CrediCasa-FrontEnd | `feature/sprint2-testing` | `c1806c6` | test: add real API browser acceptance journeys | Implementación de 6 journeys en Playwright contra backend local real | 28/10/2026 |
| CrediCasa-FrontEnd | `develop` | `6d9884d` | merge: finish task 14 (feature/payment-schedule) | Merge de la rama de cronogramas y simulación avanzada | 28/10/2026 |
| CrediCasa-FrontEnd | `feature/payment-schedule` | `367048c` | feat(schedules): add validated simulation forms and complete payment tables | Formularios de simulación, tabla de 240 cuotas y vista de cronograma | 28/10/2026 |
| CrediCasa-FrontEnd | `develop` | `3367808` | merge: finish task 12 (feature/credit-offer-notifications) | Merge de la rama de visualización de ofertas y avisos | 27/10/2026 |
| CrediCasa-FrontEnd | `feature/credit-offer-notifications` | `12e0f53` | feat(offers): display private offers and poll in-app notifications | Vistas OffersView, NotificationsView y módulo feed.js con polling de 5s | 27/10/2026 |
| CrediCasa-FrontEnd | `develop` | `b580d5b` | merge: finish task 10 (feature/property-management) | Merge de la rama de catálogo inmobiliario frontend | 27/10/2026 |
| CrediCasa-FrontEnd | `feature/property-management` | `44a641d` | feat(properties): add catalog filters registration and confirmed deletion | Vista PropertiesView, alta con tags, filtros AND y modal de confirmación | 27/10/2026 |
| CrediCasa-FrontEnd | `develop` | `c6aaa36` | merge: finish task 8 (feature/session-logout) | Merge de la rama de cierre de sesión | 27/10/2026 |
| CrediCasa-FrontEnd | `feature/session-logout` | `9b2bb91` | feat(session): integrate logout and safe remote revocation retry | Botón LogoutButton, revocación en servidor y limpieza en sessionStorage | 27/10/2026 |
| CrediCasa-FrontEnd | `develop` | `3d00403` | merge: finish task 6 (feature/two-factor-authentication) | Merge de la rama de interfaz de segundo factor | 27/10/2026 |
| CrediCasa-FrontEnd | `feature/two-factor-authentication` | `58b9acd` | feat(security): integrate two-factor setup and OTP login interface | Componente TwoFactorSettings, desafío OTP en login y validación de 6 dígitos | 27/10/2026 |
| CrediCasa-FrontEnd | `develop` | `d45a10c` | merge: finish task 4 (feature/account-management) | Merge de la rama de cuentas y perfil | 27/10/2026 |
| CrediCasa-FrontEnd | `feature/account-management` | `1203dcf` | feat(accounts): integrate login registration and editable profile | Vistas AuthView (registro/login), ProfileView con edición y validaciones | 27/10/2026 |
| CrediCasa-FrontEnd | `develop` | `a3880f6` | chore(frontend): adopt pnpm and document verified setup | Configuración estricta de pnpm 12.15 y eliminación de dependencias rotas | 27/10/2026 |
| CrediCasa-FrontEnd | `develop` | `eb36606` | fix(frontend): configure application startup and navigation | Corrección de arranque de Vite, configuración de rutas y estilos base | 27/10/2026 |

#### 5.3.2.3. Testing Suite Evidence for Sprint Review

La estrategia de pruebas del Sprint 2 abarcó una verificación multinivel ejecutada íntegramente de manera automatizada:

**1. Especificación BDD en Gherkin (`sprint2.feature`):**
Ubicada en `src/test/resources/features/sprint2.feature`, formaliza en lenguaje de negocio los 7 escenarios de aceptación verificados mediante Cucumber JVM y Spring Boot Test (`Sprint2AcceptanceTest.java`):

```gherkin
Feature: Sprint 2 authenticated housing credit journeys
  All bank proposals are DEMO; users can only read their own private resources.

  @US02
  Scenario: Profile changes survive a new login and invalid changes do not persist
    Given registered clients and an advisor with independent sessions
    When the client submits an invalid profile then saves a valid profile
    Then a new login reads the saved profile and the other client remains unchanged

  @US03
  Scenario: Only a valid authenticator code enables the second factor
    Given registered clients and an advisor with independent sessions
    When the client configures TOTP and tries an invalid code followed by a valid code
    Then login without the second factor issues no token

  @US04
  Scenario: Logout revokes the presented token without revoking a second session
    Given registered clients and an advisor with independent sessions
    When the client closes one of two active sessions
    Then the closed session is rejected and the other session can read its profile

  @US08 @US07-dependency
  Scenario: Only the property owner can remove a registered property
    Given registered clients and an advisor with independent sessions
    When another client tries to delete the property before its owner deletes it
    Then the deleted property is no longer in the catalogue or available by ID

  @US10
  Scenario: An issued DEMO offer creates a private notification that can be read twice
    Given registered clients and an advisor with independent sessions
    When the advisor issues an offer to the client
    Then only the recipient sees the offer and its notification and marking it read is idempotent

  @US11
  Scenario: A received offer keeps one persisted schedule after catalogue deletion
    Given registered clients and an advisor with independent sessions
    When the advisor issues an offer to the client
    And the source property is removed and the recipient generates its schedule twice
    Then the same persisted schedule is returned only to its recipient with zero final balance

  @US14
  Scenario: Normalized tags combine with text and ownership using AND
    Given registered clients and an advisor with independent sessions
    When properties with overlapping tags are registered
    Then the search returns only properties matching every requested tag and owner
```

<p align="center">
  <img src="Resources/capitulo-5/ejecucion_sprint2_cucumber_gherkin.svg" alt="Ejecución de la suite Cucumber BDD de Sprint 2" width="850">
</p>

*Figura 5.4. Aprobación del 100% de escenarios BDD en Gherkin mediante Cucumber JVM (7 escenarios, 28 pasos superados).*

**2. Pruebas de Integración Backend (Spring Boot Test + H2):**
El backend cuenta con suites de integración dedicadas que validan el comportamiento coordinado entre puertos y adaptadores:
- `AccountIntegrationTest`: Registro de clientes, unicidad de correos y actualización autorizada de perfiles.
- `TwoFactorIntegrationTest`: Ciclo de vida TOTP, generación de secretos, cifrado AES-256-GCM y bloqueo por intentos fallidos.
- `SessionLogoutIntegrationTest`: Revocación inmediata en base de datos del token Bearer presentado, manteniendo sesiones paralelas activas.
- `PropertyIntegrationTest`: Catálogo compartido, aislamiento por propietario, filtros combinados AND y borrado lógico.
- `CreditOfferIntegrationTest`: Creación atómica de oferta/aviso y restricciones de acceso exclusivo para el destinatario.
- `ScheduleIntegrationTest`: Generación transaccional idempotente de cronogramas y liquidación de saldo a 0.00.
- `PostgresMigrationIT`: Verificación de la aplicación secuencial de las migraciones Flyway V1 a V7 en PostgreSQL 16 aislado.

**3. Pruebas Unitarias Frontend (Node.js Test Runner):**
Ejecutadas mediante `pnpm test:unit` (`node --test tests/*.test.js`), evalúan de forma aislada la lógica de presentación y transporte:
- **Resultado:** **36 pruebas ejecutadas, 36 aprobadas (0 fallos, 0 omitidas)** en un tiempo de **737 ms**.
- **Cobertura:** Validación de formatos de email y contraseñas UTF-8; inyección de cabeceras de autorización y manejo de 401; limpieza inmediata de sesión en logout; sondeo no solapado del centro de notificaciones cada 5 segundos; precisión decimal en tasas y montos monetarios máximos; normalización de etiquetas AND; y validación de códigos TOTP de 6 dígitos.

**4. Pruebas de Aceptación End-to-End en Navegador Real (Playwright):**
Ubicadas en `tests/e2e/acceptance.spec.js`, orquestan un fixture local y validan 6 recorridos de usuario completos interactuando directamente contra el DOM del navegador y la API real del backend (sin simulación ni mockeo de rutas):

| ID Journey | Escenario de Usuario Validado | Historias Cubiertas | Duración | Estado |
|---|---|---|---|---|
| **E2E-01** | Registro de cuenta, rechazo de credenciales inválidas, actualización de perfil y persistencia tras re-ingreso. | US01, US02, US04 | 1.28 s | **Passed** |
| **E2E-02** | Catálogo inmobiliario real: registro con precio 16+2 decimales, filtros combinados AND, cancelación en modal y confirmación de borrado lógico autorizado con verificación 404 por ID. | US07, US08, US14 | 1.54 s | **Passed** |
| **E2E-03** | Emisión de oferta DEMO por asesor, recepción en tiempo real mediante sondeo de notificaciones, lectura idempotente y generación de cronograma de 240 cuotas con saldo final 0.00. | US10, US11 | 2.10 s | **Passed** |
| **E2E-04** | Simulación directa con opciones avanzadas (COK, seguros, gracia), guardado por UUID, recuperación y aislamiento estricto de recursos frente a un segundo usuario autenticado (404/403). | US11, US12 | 1.89 s | **Passed** |
| **E2E-05** | Revocación selectiva de sesión en cierre de sesión: el token cerrado recibe 401 mientras que una segunda sesión paralela del mismo usuario continúa plenamente autorizada. | US04 | 0.89 s | **Passed** |
| **E2E-06** | Ciclo completo de segundo factor: generación de clave de configuración, activación con código OTP válido, exigencia obligatoria de OTP en login y desactivación mediante segundo código. | US03 | 2.94 s | **Passed** |

<p align="center">
  <img src="Resources/capitulo-5/ejecucion_sprint2_acceptance_playwright.svg" alt="Ejecución de pruebas unitarias y Playwright E2E en frontend" width="850">
</p>

*Figura 5.5. Aprobación íntegra de las 36 pruebas unitarias y 6 recorridos de aceptación E2E con Playwright.*

#### 5.3.2.4. Execution Evidence for Sprint Review

La verificación del incremento se comprobó ejecutando los flujos integrados entre el cliente web Vue 3 y el backend Spring Boot:

1. **Gestión de Cuentas y Autenticación con 2FA (US01, US02, US03, US04):**
   - El usuario se registra mediante `POST /api/v1/auth/register` recibiendo código HTTP 201 Created y el perfil inicial con rol `ROLE_CLIENT`.
   - En la sección de configuración de seguridad, solicita la activación de 2FA (`POST /api/v1/users/me/two-factor/setup`), recibiendo la URI canónica `otpauth://totp/CrediCasa:...` y el secreto en Base32 (cifrado en base de datos mediante clave simétrica de 256 bits).
   - Ingresa el código de 6 dígitos provisto por Google Authenticator (`POST /api/v1/users/me/two-factor/confirm`). Al volver a iniciar sesión, el sistema exige obligatoriamente la contraseña primaria y el token OTP vigente antes de emitir el token JWT Bearer.
   - Al pulsar "Cerrar sesión", el frontend invoca `POST /api/v1/auth/logout`. El backend registra el hash SHA-256 del token en la tabla `revoked_tokens`. Cualquier intento posterior de reutilizar el token revocado es rechazado inmediatamente con código HTTP 401 Unauthorized.

2. **Catálogo Inmobiliario con Filtros AND y Borrado Lógico (US07, US08, US14):**
   - Un usuario con rol `ROLE_CLIENT` o `ROLE_REALTOR` registra una propiedad enviando título, dirección, precio y etiquetas normalizadas (`POST /api/v1/properties`).
   - La consulta `GET /api/v1/properties?tags=terraza&tags=estacionamiento&mine=true` ejecuta una cláusula de conjunción lógica AND sobre el catálogo, retornando exclusivamente los inmuebles que satisfacen todos los filtros solicitados.
   - Al solicitar la eliminación de un inmueble propio (`DELETE /api/v1/properties/{id}`), el sistema solicita confirmación en un modal reactivo. Tras la confirmación, se marca la columna `deleted_at` (borrado lógico), excluyéndolo del catálogo compartido pero preservando la integridad de su información en cotizaciones históricas previamente emitidas. Un intento de borrado por un tercero devuelve HTTP 403 Forbidden.

3. **Ofertas Bancarias DEMO y Centro de Notificaciones en Tiempo Real (US10, US11):**
   - Un asesor inmobiliario emite una propuesta de crédito DEMO para un cliente específico (`POST /api/v1/offers`). La operación transaccional persiste la oferta en `credit_offers` y genera simultáneamente un registro en `offer_notifications`.
   - El cliente, con sesión abierta en el navegador, recibe el aviso de manera automática gracias al módulo de sondeo reactivo (`feed.js`) que consulta `GET /api/v1/notifications` cada 5 segundos sin recargar la página. El contador del badge se incrementa de forma dinámica.
   - El cliente abre el detalle de la oferta y presiona "Generar o recuperar cronograma". El endpoint `POST /api/v1/offers/{offerId}/schedule` calcula las 240 cuotas de amortización bajo el método francés, liquida el saldo insoluto final exactamente a `0.00` y persiste la simulación vinculada a la oferta de forma idempotente (solicitudes posteriores devuelven el mismo cronograma sin duplicar registros).

#### 5.3.2.5. Microservices Documentation Evidence for Sprint Review

La totalidad de operaciones del incremento del Sprint 2 está formalmente documentada bajo el estándar **OpenAPI 3.0** mediante la clase de gobierno de contratos `ApiContractDocumentation.java`. A continuación se detalla la especificación canónica de los **24 endpoints** expuestos por la API REST:

| Tag OpenAPI | Método | Ruta del Endpoint | Parámetros | Esquema Request / Response | Códigos HTTP |
|---|---|---|---|---|---|
| **Acceso** | `POST` | `/api/v1/auth/register` | Ninguno (público) | Req: `RegisterAccountRequest` (firstName, lastName, email, password)<br>Res: `AccountProfileResponse` (id, email, roles, createdAt) | `201 Created`, `400 Bad Request` |
| **Acceso** | `POST` | `/api/v1/auth/login` | Ninguno (público) | Req: `AuthRequestDto` (email, password, otp opcional)<br>Res: `AuthResponseDto` (token Bearer, email, roles, expiresIn) | `200 OK`, `400 Bad Request`, `401 Unauthorized` |
| **Acceso** | `POST` | `/api/v1/auth/logout` | Bearer Token | Req: Sin cuerpo (revoca el token del encabezado Authorization)<br>Res: Sin cuerpo | `204 No Content`, `401 Unauthorized` |
| **Perfil** | `GET` | `/api/v1/users/me` | Bearer Token | Res: `AccountProfileResponse` con datos de la cuenta autenticada | `200 OK`, `401 Unauthorized` |
| **Perfil** | `PUT` | `/api/v1/users/me` | Bearer Token | Req: `UpdateProfileRequest` (firstName, lastName, email)<br>Res: `AccountProfileResponse` actualizado | `200 OK`, `400 Bad Request`, `401 Unauthorized` |
| **Segundo factor** | `GET` | `/api/v1/users/me/two-factor` | Bearer Token | Res: `TwoFactorStatusResponse` (enabled: boolean, pending: boolean) | `200 OK`, `401 Unauthorized` |
| **Segundo factor** | `POST` | `/api/v1/users/me/two-factor/setup` | Bearer Token | Req: `TwoFactorSetupRequest` (password de validación)<br>Res: `TwoFactorSetupResponse` (secret en Base32, otpauthUri, expiresIn) | `200 OK`, `400 Bad Request`, `401 Unauthorized`, `503 Service Unavailable` |
| **Segundo factor** | `POST` | `/api/v1/users/me/two-factor/confirm` | Bearer Token | Req: `TwoFactorCodeRequest` (código OTP de 6 dígitos)<br>Res: `TwoFactorStatusResponse` (enabled: true) | `200 OK`, `400 Bad Request`, `401 Unauthorized` |
| **Segundo factor** | `POST` | `/api/v1/users/me/two-factor/disable` | Bearer Token | Req: `TwoFactorDisableRequest` (password y código OTP)<br>Res: `TwoFactorStatusResponse` (enabled: false) | `200 OK`, `400 Bad Request`, `401 Unauthorized` |
| **Inmuebles** | `POST` | `/api/v1/properties` | Bearer Token | Req: `CreatePropertyRequest` (title, address, description, price, currency, tags)<br>Res: `PropertyResponse` con cabecera `Location` | `201 Created`, `400 Bad Request`, `401 Unauthorized` |
| **Inmuebles** | `GET` | `/api/v1/properties` | Query: `q`, `tags`, `mine`, `page`, `size` | Res: `PropertyPageResponse` con lista paginada de inmuebles activos | `200 OK`, `401 Unauthorized` |
| **Inmuebles** | `GET` | `/api/v1/properties/{id}` | Path variable `id` (UUID), Bearer | Res: `PropertyResponse` con detalle completo del inmueble | `200 OK`, `401 Unauthorized`, `404 Not Found` |
| **Inmuebles** | `DELETE` | `/api/v1/properties/{id}` | Path variable `id` (UUID), Bearer | Req: Sin cuerpo (solo propietario autorizado; borrado lógico)<br>Res: Sin cuerpo | `204 No Content`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found` |
| **Ofertas DEMO** | `POST` | `/api/v1/offers` | Bearer Token (ROLE_REALTOR) | Req: `CreateCreditOfferRequest` (propertyId, recipientEmail, bankCode, loanAmount, tea, termMonths)<br>Res: `CreditOfferResponse` | `201 Created`, `400 Bad Request`, `401 Unauthorized`, `403 Forbidden` |
| **Ofertas DEMO** | `GET` | `/api/v1/offers` | Query: `page`, `size`, Bearer | Res: `CreditOfferPageResponse` con ofertas recibidas por el usuario | `200 OK`, `401 Unauthorized` |
| **Ofertas DEMO** | `GET` | `/api/v1/offers/{offerId}` | Path variable `offerId` (UUID), Bearer | Res: `CreditOfferResponse` con snapshot inmutable del inmueble | `200 OK`, `401 Unauthorized`, `404 Not Found` |
| **Cronogramas** | `POST` | `/api/v1/offers/{offerId}/schedule` | Path variable `offerId` (UUID), Bearer | Req: Sin cuerpo (destinatario autorizado)<br>Res: `SimulationResponseDto` (cronograma de amortización con saldo 0.00) | `200 OK`, `401 Unauthorized`, `404 Not Found` |
| **Cronogramas** | `GET` | `/api/v1/offers/{offerId}/schedule` | Path variable `offerId` (UUID), Bearer | Res: `SimulationResponseDto` (consulta de cronograma persistido) | `200 OK`, `401 Unauthorized`, `404 Not Found` |
| **Avisos** | `GET` | `/api/v1/notifications` | Query: `unreadOnly`, `page`, `size`, Bearer | Res: `NotificationPageResponse` con lista de avisos y `unreadCount` | `200 OK`, `401 Unauthorized` |
| **Avisos** | `PATCH` | `/api/v1/notifications/{id}/read` | Path variable `id` (UUID), Bearer | Req: Sin cuerpo (marca lectura idempotente)<br>Res: `OfferNotificationResponse` con `readAt` registrado | `200 OK`, `401 Unauthorized`, `404 Not Found` |
| **Cronogramas** | `POST` | `/api/v1/simulations/calculate` | Bearer Token | Req: `SimulationRequestDto` (monto, plazo, TEA, gracia, balón, seguros)<br>Res: `SimulationResponseDto` (cronograma de 240 cuotas y métricas TCEA/VAN/TIR) | `201 Created`, `400 Bad Request`, `401 Unauthorized` |
| **Cronogramas** | `GET` | `/api/v1/simulations/{id}` | Path variable `id` (UUID), Bearer | Res: `SimulationResponseDto` (recuperación de simulación propia) | `200 OK`, `401 Unauthorized`, `404 Not Found` |
| **Referencias DEMO**| `GET` | `/api/v1/banking/benchmarks` | Ninguno (público) | Res: `BankRateResponseDto[]` con tasas activas referenciales | `200 OK` |
| **Referencias DEMO**| `GET` | `/api/v1/banking/banks/{bankCode}/offer` | Path variable `bankCode`, Bearer | Res: `BankRateResponseDto` de BCP o Interbank | `200 OK`, `404 Not Found` |

<p align="center">
  <img src="Resources/capitulo-5/swagger_ui_sprint2_endpoints.svg" alt="Documentación interactiva OpenAPI 3.0 de Sprint 2 en Swagger UI" width="850">
</p>

*Figura 5.6. Catálogo oficial de 24 endpoints OpenAPI 3.0 documentados en Swagger UI.*

#### 5.3.2.6. Software Deployment Evidence for Sprint Review

El incremento del Sprint 2 se empaqueta de forma desacoplada y reproducible garantizando la independencia entre capas de datos, lógica de negocio y presentación:

1. **Orquestación de Contenedores con Docker Compose:**
   - Servicio `credicasa-backend`: Construido a partir de la imagen multi-stage `Dockerfile` con Eclipse Temurin 21 JRE, exponiendo el puerto 8080 en loopback (`127.0.0.1:8080`) e inyectando claves criptográficas de entorno.
   - Servicio `postgres`: Imagen oficial `postgres:16-alpine`, con volumen persistente `postgres_data` y comprobación periódica de salud (`pg_isready`).

2. **Gobernanza de Datos con Flyway:**
   - La base de datos aplica estrictamente las 7 migraciones SQL versionadas (`V1` a `V7`). Hibernate valida el esquema en el arranque (`ddl-auto: validate`) sin ejecutar modificaciones automáticas DDL.
   - La suite de prueba `PostgresMigrationIT` valida en el perfil `postgres-migrations` que una base de datos nueva aplique las migraciones en orden cronológico y que un esquema existente sea adoptado con baseline explícito (`baselineVersion=0`) sin pérdida de datos históricos.

3. **Alojamiento Web Frontend con Nginx:**
   - El cliente SPA construido mediante Vite y Tailwind CSS (`pnpm build`) se despliega sobre un contenedor Nginx optimizado (`deploy/nginx.conf`). Se implementa la regla de redirección `try_files $uri $uri/ /index.html;`, permitiendo que el navegador recargue o acceda directamente a rutas como `/realState`, `/offers` o `/profile` sin provocar errores 404 HTTP del servidor web.

<p align="center">
  <img src="Resources/capitulo-5/despliegue_docker_compose_flyway.svg" alt="Estado de despliegue Docker Compose y migraciones Flyway V1-V7" width="850">
</p>

*Figura 5.7. Evidencia de servicios Docker Compose en ejecución y aplicación exitosa de migraciones Flyway V1 a V7.*

#### 5.3.2.7. Team Collaboration Insights during Sprint

Durante el desarrollo del Sprint 2 (22 al 29 de octubre de 2026), el equipo consolidó una dinámica de trabajo ágil bajo GitFlow con revisiones cruzadas de pull requests y distribución clara de responsabilidades técnicas:

- **Oliver Jonseck (Frontend Lead):** Lideró la reestructuración del cliente web adoptando pnpm 12.15, la implementación de la vista de catálogo (`PropertiesView.vue`), filtros multicriterio AND, modales de confirmación para borrado de inmuebles y el centro de notificaciones reactivo con sondeo cada 5 segundos.
- **Jesus Godoy (Database & Infrastructure Lead):** Diseñó el modelo de datos relacional y las 7 migraciones Flyway (`V1` a `V7`), asegurando integridad referencial, índices compuestos y la suite de pruebas de persistencia PostgreSQL 16 (`PostgresMigrationIT`).
- **Diego Pumahualcca (Security Engineer):** Implementó la arquitectura de seguridad multifactor TOTP RFC 6238 en `TwoFactorController`, el algoritmo criptográfico simétrico AES-256-GCM para protección de secretos en reposo (`AesGcmSecretProtectionAdapter`) y la revocación persistente de tokens Bearer en logout (`V4__token_revocation.sql`).
- **Diego Ramos (Backend & Architecture Lead):** Diseñó los contratos de API y formalizó la documentación OpenAPI 3.0 para los 24 endpoints mediante `ApiContractDocumentation.java`, estandarizando la serialización determinista de importes monetarios con `PlainDecimalSerializer` y orquestando los cronogramas idempotentes de ofertas (`OfferScheduleService`).
- **Luis Sebastián Rubio (QA & Automation Lead):** Diseñó la especificación formal de características en Gherkin (`sprint2.feature`), implementó la suite de 36 pruebas unitarias de frontend con Node.js y desarrolló la batería completa de pruebas de aceptación E2E con Playwright (`acceptance.spec.js`), coordinando la validación continua en los pull requests.

#### 5.3.2.8. Kanban Board → Avance 3

A continuación se presenta el estado de cierre del tablero Kanban para el Sprint 2 (Avance 3), evidenciando que la totalidad de las 7 historias de usuario comprometidas alcanzaron el estado **Done** con criterios de aceptación demostrados:

<a id="5328-kanban-board--avance-3"></a>

| Por Hacer (Sprint 3) | En Proceso | En Revisión | Terminado (Done) — Sprint 2 Verificado |
|---|---|---|---|
| **US05:** Integración de pasarela de pago (Culqi / Stripe). | *(Ninguna tarea pendiente)* | *(Incremento verificado)* | **US02:** Edición y persistencia de perfil de usuario (`AccountService`, `ProfileView.vue`). |
| **US16:** Mensajería bidireccional y chat con entidades bancarias. | | | **US03:** Segundo factor de autenticación TOTP RFC 6238 con cifrado AES-256-GCM (`TwoFactorService`). |
| **US17:** Verificación registral automatizada de inmuebles con Sunarp. | | | **US04:** Cierre de sesión seguro con revocación persistente de JWT en BD (`revoked_tokens`). |
| **US18:** Descarga y exportación asíncrona de reportes en PDF y XLSX. | | | **US08:** Eliminación lógica autorizada de inmueble con diálogo de confirmación y permisos RBAC. |
| **US19:** Asistencia inteligente con recomendaciones financieras personalizadas. | | | **US10:** Notificación atómica de ofertas DEMO y centro de avisos con sondeo reactivo cada 5s. |
| | | | **US11:** Generación u obtención idempotente de cronograma de oferta con saldo final 0.00. |
| | | | **US14:** Búsqueda textual y filtrado multicriterio de inmuebles con etiquetas combinadas AND. |

<p align="center">
  <img src="Resources/capitulo-5/kanban_board_sprint2_done.svg" alt="Tablero Kanban de cierre de Sprint 2 con historias terminadas" width="850">
</p>

*Figura 5.8. Tablero Kanban de cierre del Sprint 2 con las 7 historias de usuario en estado Done.*

### 5.3.3. Sprint 3

<a id="533-sprint-3"></a>

El incremento del **Sprint 3 (Avance 4)** tuvo como objetivo expandir las capacidades transaccionales, de interoperabilidad jurídica y de inteligencia de negocio de la plataforma **CrediCasa**, materializando un conjunto integral de 6 Historias de Usuario desglosadas en 18 tareas técnicas (Work-Items):
1. **US06 (E02):** Verificación de comprobantes de pago y estado de suscripción activa para clientes y promotoras inmobiliarias.
2. **US09 (E03):** Validación registral y verificación de legitimidad jurídica del bien inmobiliario mediante integración con la Superintendencia Nacional de los Registros Públicos (SUNARP) y generación de reportes con hash criptográfico SHA-256.
3. **US12 (E04):** Exportación y descarga directa del cronograma de amortización de cuotas y métricas financieras en formato de hoja de cálculo OpenXML estándar (`.xlsx`) mediante motor determinista nativo.
4. **US15 (E05):** Asistente Hipotecario Inteligente basado en un motor heurístico determinista interno que evalúa la capacidad de pago y solvencia del prestatario bajo la estricta normativa prudencial de la SBS (ratio cuota/ingreso no mayor al 35%), recomendando inmuebles óptimos según distrito y etiquetas de preferencia.
5. **US17 (E06):** Controles de gobernanza y privacidad en mensajería privada, permitiendo el bloqueo unidireccional y bidireccional de contactos indeseados con restricciones semánticas HTTP 409 Conflict.
6. **US18 (E06):** Descarga y exportación auditada del historial cronológico de conversaciones en formato de texto plano (`.txt`) y estructura interoperable JSON (`.json`).

#### 5.3.3.1. Sprint Backlog 3

<a id="5331-sprint-backlog-3"></a>

A continuación se presenta el desglose técnico oficial de las 18 tareas del Sprint Backlog 3, distribuidas equitativamente entre los 5 integrantes del equipo de desarrollo, cumpliendo con la estructura de 8 columnas requerida por el estándar de evaluación del curso:

| User Story Id | User Story Title | Work-Item / Task Id | Task Title | Description | Estimation Hours | Assigned To | Status |
|---|---|---|---|---|---|---|---|
| **US06** | Verificar estado de pago para confirmar suscripción activa | **TSK-S3-01** | Modelado de dominio y persistencia de suscripciones y pagos | Diseñar entidades de dominio `Subscription`, `PaymentRecord` y scripts DDL Flyway `V8__subscriptions_and_payments.sql` con constraints de unicidad y auditoría. | 8h | Godoy Santillan, Jesus Andres | Done |
| **US06** | Verificar estado de pago para confirmar suscripción activa | **TSK-S3-02** | Endpoints REST y caso de uso de verificación de pagos en backend | Implementar `SubscriptionService`, `SubscriptionController` (`GET /api/v1/subscriptions/status`, `POST /api/v1/payments/verify`) y validación de comprobantes bancarios. | 10h | Ramos Hinostroza, Diego Antonio | Done |
| **US06** | Verificar estado de pago para confirmar suscripción activa | **TSK-S3-03** | Componente `SubscriptionStatusCard.vue` e integración en frontend | Construir componente reactivo de estado de suscripción (planes Free, Basic, Premium, Pro), formulario de validación de pago e integrarlo en `ProfileView.vue`. | 10h | Jonseck Choque, Oliver | Done |
| **US09** | Verificar legitimidad del bien inmobiliario con SUNARP | **TSK-S3-04** | Puerto y adaptador de consulta registral SUNARP en backend | Diseñar `SunarpRegistryVerificationPort`, `SunarpRegistryAdapter` con validación de partidas de 8 dígitos y detección de anomalías o gravámenes no saneados. | 10h | Godoy Santillan, Jesus Andres | Done |
| **US09** | Verificar legitimidad del bien inmobiliario con SUNARP | **TSK-S3-05** | Caso de uso y endpoints de legitimidad registral de propiedades | Implementar `PropertyLegitimacyService`, `PropertyLegitimacyResponse` y endpoints (`POST /api/v1/properties/{id}/verify-registry`, `GET /api/v1/properties/{id}/legitimacy`). | 8h | Pumahualcca Garcia, Diego Rodrigo | Done |
| **US09** | Verificar legitimidad del bien inmobiliario con SUNARP | **TSK-S3-06** | Componente `RegistryValidationBadge.vue` y modal de validación | Desarrollar badge visual con semáforo de legitimidad (`VERIFIED_GENUINE`, `FLAGGED_ANOMALY`), modal de consulta SUNARP e integrarlo en `PropertiesView.vue`. | 10h | Jonseck Choque, Oliver | Done |
| **US12** | Descargar cronograma de pagos en archivo .xlsx | **TSK-S3-07** | Motor nativo OpenXML `ExcelScheduleExportEngine` en Spring Boot | Desarrollar motor determinista de ensamblado OpenXML ZIP (`[Content_Types].xml`, `sheet1.xml`, estilos numéricos) sin dependencias externas pesadas. | 12h | Ramos Hinostroza, Diego Antonio | Done |
| **US12** | Descargar cronograma de pagos en archivo .xlsx | **TSK-S3-08** | Endpoints de exportación binaria XLSX en simulaciones y ofertas | Habilitar endpoints `GET /api/v1/simulations/{id}/export/xlsx` y `GET /api/v1/offers/{offerId}/schedule/export/xlsx` con cabeceras `Content-Disposition`. | 8h | Ramos Hinostroza, Diego Antonio | Done |
| **US12** | Descargar cronograma de pagos en archivo .xlsx | **TSK-S3-09** | Integración de descarga binaria XLSX en `ScheduleResult.vue` | Añadir botón de exportación, cliente HTTP con streams binarios `downloadFile` y manejo de eventos de descarga en el navegador con Vue 3.5. | 8h | Jonseck Choque, Oliver | Done |
| **US15** | Asistente Hipotecario IA para recomendaciones de inmuebles | **TSK-S3-10** | Motor heurístico determinista SBS `AiPropertyRecommendationEngine` | Implementar evaluación de capacidad crediticia bajo el 35% de cuota/ingreso (Resolución SBS N.° 3274-2017), scoring de afinidad y matching de distritos y tags. | 12h | Ramos Hinostroza, Diego Antonio | Done |
| **US15** | Asistente Hipotecario IA para recomendaciones de inmuebles | **TSK-S3-11** | Endpoint REST y servicio de recomendaciones inteligentes | Implementar `AiPropertyRecommendationService` y `AiAssistantController` (`POST /api/v1/ai/recommendations`) con esquemas OpenAPI enriquecidos. | 8h | Pumahualcca Garcia, Diego Rodrigo | Done |
| **US15** | Asistente Hipotecario IA para recomendaciones de inmuebles | **TSK-S3-12** | Componente interactivo `AiMortgageAdvisor.vue` en frontend | Construir panel de asesoría con resumen de solvencia SBS, tarjetas de recomendación ordenadas por score y motivos financieros, integrado en `SimulationView.vue`. | 12h | Jonseck Choque, Oliver | Done |
| **US17** | Opción para bloquear a otros usuarios en mensajería | **TSK-S3-13** | Modelo de dominio y persistencia de bloqueos (`UserBlock`, Flyway V9) | Diseñar tabla `user_blocks`, constraints relacionales y repositorio JPA `UserBlockJpaRepository` con soporte para verificación de bloqueos bidireccionales. | 8h | Godoy Santillan, Jesus Andres | Done |
| **US17** | Opción para bloquear a otros usuarios en mensajería | **TSK-S3-14** | Endpoints de control de bloqueos y restricción 409 Conflict | Implementar `MessagingControlService`, `MessagingController` (`POST /blocks`, `DELETE /blocks`, `GET /blocks`) y manejo semántico de excepciones `IllegalStateException`. | 10h | Pumahualcca Garcia, Diego Rodrigo | Done |
| **US17** | Opción para bloquear a otros usuarios en mensajería | **TSK-S3-15** | Pestaña de gestión de bloqueos en `MessagingCenter.vue` | Construir formulario de bloqueo por identificador UUID, listado reactivo de usuarios bloqueados y acción de desbloqueo en el cliente web. | 8h | Rubio Ortiz, Luis Sebastián | Done |
| **US18** | Descargar historial de conversación de mensajería | **TSK-S3-16** | Generador de transcripciones y endpoints de exportación TXT y JSON | Implementar `ConversationTranscript`, endpoints `GET /conversations/{id}/export` (formato plano UTF-8) y `GET /conversations/{id}/export/json` (estructura JSON). | 10h | Pumahualcca Garcia, Diego Rodrigo | Done |
| **US18** | Descargar historial de conversación de mensajería | **TSK-S3-17** | Integración de exportación de chat y cliente de mensajería en frontend | Desarrollar panel de exportación de transcripciones y envío de mensajes en `MessagingCenter.vue`, conectado a la vista de notificaciones y mensajería. | 8h | Rubio Ortiz, Luis Sebastián | Done |
| **US18** | Descargar historial de conversación de mensajería | **TSK-S3-18** | Batería completa de pruebas automatizadas BDD Cucumber y Playwright E2E | Diseñar `sprint3.feature` con 12 escenarios Gherkin, suite de aceptación `Sprint3Steps`, `Sprint3AcceptanceTest` y pruebas E2E `sprint3-acceptance.spec.js`. | 14h | Rubio Ortiz, Luis Sebastián | Done |

#### 5.3.3.2. Development Evidence for Sprint Review

<a id="5332-development-evidence-for-sprint-review"></a>

El equipo aplicó estrictamente el flujo de trabajo **GitFlow**, creando ramas temáticas `feature/sprint3-*` a partir de `develop`, aplicando la convención **Conventional Commits** (`feat:`, `fix:`, `docs:`, `chore:`) y realizando fusiones controladas sin avance rápido (`git merge --no-ff`). A continuación se presenta el registro de commits reales extraídos directamente del historial de Git (`git log`) de ambos repositorios:

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
|---|---|---|---|---|---|
| `CrediCasa-Backend` | `develop` | `89a4802` | `merge: finish feature/sprint3-subscriptions-sunarp (US06, US09)` | Merge de la rama feature/sprint3-subscriptions-sunarp hacia develop sin avance rápido (--no-ff) | 15/11/2026 |
| `CrediCasa-Backend` | `feature/sprint3-subscriptions-sunarp` | `1a5f70e` | `feat(subscriptions-sunarp): implement payment verification, subscription status and property legitimacy ports (US06, US09)` | Implementa entidades Subscription, PaymentRecord, PropertyLegitimacyReport, migración Flyway V8, puertos y adaptadores Sunarp | 15/11/2026 |
| `CrediCasa-Backend` | `develop` | `bac71a3` | `merge: finish feature/sprint3-xlsx-ai-advisor (US12, US15)` | Merge de la rama feature/sprint3-xlsx-ai-advisor hacia develop sin avance rápido (--no-ff) | 15/11/2026 |
| `CrediCasa-Backend` | `feature/sprint3-xlsx-ai-advisor` | `bd2fc6a` | `feat(xlsx-ai-advisor): implement openxml schedule exporter and deterministic ai property advisor (US12, US15)` | Implementa ExcelScheduleExportEngine con OpenXML nativo y motor de recomendación inteligente AiPropertyRecommendationEngine bajo normativa 35% SBS | 15/11/2026 |
| `CrediCasa-Backend` | `develop` | `79a0a7d` | `merge: finish feature/sprint3-messaging-controls (US17, US18)` | Merge de la rama feature/sprint3-messaging-controls hacia develop sin avance rápido (--no-ff) | 15/11/2026 |
| `CrediCasa-Backend` | `feature/sprint3-messaging-controls` | `8776377` | `feat(messaging-controls): implement user blocking and conversation transcript export (US17, US18)` | Implementa UserBlock, ChatMessage, migración Flyway V9, endpoints de bloqueo y exportación cronológica TXT y JSON | 15/11/2026 |
| `CrediCasa-FrontEnd` | `develop` | `5b93bc9` | `Merge branch 'feature/sprint3-frontend-suite' into develop` | Merge de la rama feature/sprint3-frontend-suite hacia develop conteniendo todos los componentes y servicios de Sprint 3 | 15/11/2026 |
| `CrediCasa-FrontEnd` | `feature/sprint3-frontend-suite` | `09e86bd` | `feat(frontend): implement Sprint 3 user stories (US06, US09, US12, US15, US17, US18) and tests` | Implementa SubscriptionStatusCard.vue, RegistryValidationBadge.vue, AiMortgageAdvisor.vue, MessagingCenter.vue y descarga XLSX | 15/11/2026 |

#### 5.3.3.3. Testing Suite Evidence for Sprint Review

<a id="5333-testing-suite-evidence-for-sprint-review"></a>

La estrategia de aseguramiento de calidad del Sprint 3 abarcó la verificación formal de comportamiento mediante **BDD (Behavior-Driven Development)** en el backend con **Cucumber JVM**, pruebas unitarias y de integración en Spring Boot Test, y pruebas automatizadas en el frontend mediante el test runner nativo de Node.js y **Playwright E2E**:

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
|---|---|---|---|---|---|
| `CrediCasa-Backend` | `develop` | `4b76c06` | `Merge branch 'feature/sprint3-testing-suite' into develop` | Merge de la rama feature/sprint3-testing-suite conteniendo la suite completa BDD Cucumber y 37 contratos OpenAPI | 15/11/2026 |
| `CrediCasa-Backend` | `feature/sprint3-testing-suite` | `a1b38e3` | `test(acceptance): add Cucumber BDD test suite for Sprint 3 (US06, US09, US12, US15, US17, US18)` | Añade sprint3.feature con 12 escenarios Gherkin, runner Sprint3AcceptanceTest, pasos Sprint3Steps y actualización de RestExceptionHandler | 15/11/2026 |
| `CrediCasa-FrontEnd` | `feature/sprint3-frontend-suite` | `09e86bd` | `feat(frontend): implement Sprint 3 user stories (US06, US09, US12, US15, US17, US18) and tests` | Incluye tests/sprint3-features.test.js (42 unit tests en verde) y tests/e2e/sprint3-acceptance.spec.js con Playwright | 15/11/2026 |

#### 5.3.3.4. Execution Evidence for Sprint Review

<a id="5334-execution-evidence-for-sprint-review"></a>

El incremento del Sprint 3 fue rigurosamente validado mediante suites automatizadas ejecutadas contra bases de datos en memoria y entornos de integración continuos:

1. **Ejecución de Pruebas de Aceptación BDD (Cucumber JVM en Backend):**
   - Archivo de características: `src/test/resources/features/sprint3.feature`
   - Runner: `com.fidiacorp.credicasa.acceptance.Sprint3AcceptanceTest`
   - Resultados: **12 escenarios ejecutados, 12 pasados, 0 fallos, 0 errores**. Tiempo total: **13.58 segundos**.
   - Cobertura de historias: US06 (verificación de suscripciones y rechazo de montos cero), US09 (validación SUNARP y detección de IDs inexistentes), US12 (exportación binaria XLSX de simulación y aislamiento de ofertas ajenas), US15 (filtro de cuota máxima bajo 35% SBS y scoring de afinidad), US17 (bloqueo bidireccional y rechazo 409 Conflict), US18 (exportación de transcripciones TXT y JSON).

<p align="center">
  <img src="Resources/capitulo-5/ejecucion_sprint3_cucumber_gherkin.svg" alt="Ejecución de los 12 escenarios Cucumber BDD de Sprint 3 en terminal" width="850">
</p>

*Figura 5.9. Reporte de ejecución exitosa de los 12 escenarios Gherkin de Sprint 3 con Cucumber JVM.*

2. **Ejecución de Pruebas Unitarias y E2E en Frontend (Node.js & Playwright):**
   - Suite unitaria: `pnpm run test:unit` ejecutando `node --test tests/*.test.js`
   - Resultados: **42 pruebas unitarias ejecutadas, 42 pasadas, 0 fallos**. Tiempo total: **996 milisegundos**.
   - Suite de aceptación E2E: `tests/e2e/sprint3-acceptance.spec.js` validando los flujos de usuario interactivos en navegador contra el servidor de pruebas local.
   - Compilación de producción: `pnpm run build` con Vite 8.3 y Tailwind CSS 4.3 transformando 65 módulos en 1.59s sin advertencias ni errores de empaquetado.

<p align="center">
  <img src="Resources/capitulo-5/ejecucion_sprint3_acceptance_playwright.svg" alt="Validación automatizada de pruebas frontend y Playwright E2E para Sprint 3" width="850">
</p>

*Figura 5.10. Ejecución de las 42 pruebas unitarias y de los flujos de aceptación E2E de Sprint 3 en el frontend.*

#### 5.3.3.5. Microservices Documentation Evidence for Sprint Review

<a id="5335-microservices-documentation-evidence-for-sprint-review"></a>

En el Sprint 3, la documentación de la API REST se actualizó formalmente mediante `ApiContractDocumentation.java`, alcanzando un total de **37 operaciones OpenAPI 3.0** registradas y verificadas mediante `OpenApiContractTest.java`. A continuación se detallan las operaciones correspondientes al incremento del Sprint 3:

| Método HTTP | Ruta del Endpoint | Parámetros / Request Body | Ejemplo de Request | Ejemplo de Response | Códigos de Estado HTTP |
|---|---|---|---|---|---|
| `GET` | `/api/v1/subscriptions/status` | Header: `Authorization: Bearer <JWT>` | *(Sin cuerpo)* | `{"id":"sub-01","plan":"PREMIUM","status":"ACTIVE","active":true,"expiresAt":"2026-12-31T23:59:59"}` | `200 OK`, `401 Unauthorized` |
| `POST` | `/api/v1/payments/verify` | Header: `Authorization: Bearer <JWT>`<br>Body: `VerifyPaymentRequest` | `{"transactionReference":"OP-102938","paymentMethod":"TRANSFER","amount":49.90,"currency":"PEN","planName":"PREMIUM"}` | `{"paymentId":"pay-01","paymentStatus":"COMPLETED","subscriptionStatus":"ACTIVE","message":"Pago verificado"}` | `200 OK`, `400 Bad Request`, `401 Unauthorized` |
| `POST` | `/api/v1/properties/{id}/verify-registry` | Path: `id` (UUID del inmueble)<br>Body: `VerifyRegistryRequest` | `{"registryNumber":"14298172","claimedOwner":"owner@credicasa.pe"}` | `{"propertyId":"prop-10","registryNumber":"14298172","status":"VERIFIED_GENUINE","genuine":true,"registryOffice":"ZONA IX"}` | `200 OK`, `400 Bad Request`, `404 Not Found` |
| `GET` | `/api/v1/properties/{id}/legitimacy` | Path: `id` (UUID del inmueble) | *(Sin cuerpo)* | `{"propertyId":"prop-10","status":"VERIFIED_GENUINE","genuine":true,"verifiedAt":"2026-11-15T12:00:00"}` | `200 OK`, `404 Not Found` |
| `GET` | `/api/v1/simulations/{id}/export/xlsx` | Path: `id` (UUID de cotización) | *(Sin cuerpo)* | Binary Stream (`application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`) | `200 OK`, `401 Unauthorized`, `404 Not Found` |
| `GET` | `/api/v1/offers/{offerId}/schedule/export/xlsx` | Path: `offerId` (UUID de oferta bancaria) | *(Sin cuerpo)* | Binary Stream (`application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`) | `200 OK`, `403 Forbidden`, `404 Not Found` |
| `POST` | `/api/v1/ai/recommendations` | Header: `Authorization: Bearer <JWT>`<br>Body: `AiRecommendationRequest` | `{"monthlyIncome":7500.00,"downPaymentAvailable":50000.00,"currency":"PEN","preferredDistrict":"MIRAFLORES","desiredTermYears":20,"preferenceTags":["terraza"]}` | `{"monthlyIncome":7500.00,"maxAllowableInstallment":2625.00,"evaluationSummary":"Cuota bajo el 35% SBS","recommendations":[{"propertyId":"p1","title":"Depa Miraflores","relevanceScore":95}]}` | `200 OK`, `400 Bad Request`, `401 Unauthorized` |
| `POST` | `/api/v1/messages/blocks/{targetUserId}` | Path: `targetUserId` (UUID a bloquear)<br>Body: `BlockUserRequest` | `{"reason":"Contacto comercial no deseado"}` | `{"blockId":"blk-01","blockerId":"u1","blockedId":"u2","message":"Usuario bloqueado exitosamente"}` | `200 OK`, `400 Bad Request`, `401 Unauthorized` |
| `DELETE` | `/api/v1/messages/blocks/{targetUserId}` | Path: `targetUserId` (UUID a desbloquear) | *(Sin cuerpo)* | *(Sin cuerpo - 204 No Content)* | `204 No Content`, `401 Unauthorized` |
| `GET` | `/api/v1/messages/blocks` | Header: `Authorization: Bearer <JWT>` | *(Sin cuerpo)* | `[{"blockId":"blk-01","blockedId":"u2","reason":"Contacto no deseado"}]` | `200 OK`, `401 Unauthorized` |
| `POST` | `/api/v1/messages` | Header: `Authorization: Bearer <JWT>`<br>Body: `SendMessageRequest` | `{"conversationId":"conv-1","recipientId":"u2","content":"Hola, me interesa tu propiedad"}` | `{"id":"msg-01","conversationId":"conv-1","content":"Hola, me interesa tu propiedad","sentAt":"2026-11-15T12:00:00"}` | `200 OK`, `400 Bad Request`, `401 Unauthorized`, `409 Conflict` |
| `GET` | `/api/v1/messages/conversations/{id}/export` | Path: `id` (UUID conversación) | *(Sin cuerpo)* | Binary Stream (`text/plain;charset=UTF-8`) con encabezados oficiales y registro de mensajes | `200 OK`, `401 Unauthorized`, `404 Not Found` |
| `GET` | `/api/v1/messages/conversations/{id}/export/json` | Path: `id` (UUID conversación) | *(Sin cuerpo)* | `{"conversationId":"conv-1","totalMessages":2,"messages":[{"senderName":"Ana","content":"Hola"}]}` | `200 OK`, `401 Unauthorized`, `404 Not Found` |

<p align="center">
  <img src="Resources/capitulo-5/swagger_ui_sprint3_endpoints.svg" alt="Documentación interactiva OpenAPI 3.0 de Sprint 3 en Swagger UI" width="850">
</p>

*Figura 5.11. Catálogo oficial de 37 operaciones OpenAPI 3.0 documentadas en Swagger UI.*

#### 5.3.3.6. Software Deployment Evidence for Sprint Review

<a id="5336-software-deployment-evidence-for-sprint-review"></a>

El despliegue del incremento del Sprint 3 consolida la automatización de infraestructura como código (IaC) mediante Docker Compose y la gobernanza estricta de esquemas relacionales con Flyway Migrations:

1. **Evolución del Esquema de Datos con Flyway V8 y V9:**
   - `V8__subscriptions_and_payments.sql`: Crea las tablas `subscriptions` y `payment_records`, definiendo constraints para planes de suscripción (`FREE`, `BASIC`, `PREMIUM`, `PRO`), estados (`ACTIVE`, `PENDING`, `EXPIRED`, `CANCELLED`), índices por cuenta de usuario y auditoría transaccional. Además, extiende la tabla `properties` incorporando las columnas de legitimidad registral (`registry_number`, `legitimacy_status`, `registry_office`, `legitimacy_notes`, `legitimacy_verified_at`).
   - `V9__messaging_and_legitimacy.sql`: Crea las tablas `user_blocks` (con constraint único de pareja `blocker_id` y `blocked_id` para evitar bloqueos duplicados o autobloqueos) y `chat_messages` (indexada por `conversation_id` y `sent_at` para optimizar la reconstrucción cronológica de historiales).
   - Validación inmutable: Se ejecuta con `spring.jpa.hibernate.ddl-auto=validate`, asegurando que no existan modificaciones no versionadas generadas por el ORM.

2. **Orquestación y Despliegue de Contenedores:**
   - Servicio `credicasa-frontend`: Empaquetado bajo Nginx 1.25 con compilación de producción de Vue 3.5 y Vite 8.3, sirviendo la aplicación en el puerto estándar 80.
   - Servicio `credicasa-backend`: Contenedor Java 21 (Eclipse Temurin) exponiendo la API en `http://127.0.0.1:8080/api/v1`.
   - Servicio `postgres`: PostgreSQL 16 Alpine con almacenamiento persistente y verificación de salud continua.

<p align="center">
  <img src="Resources/capitulo-5/despliegue_docker_compose_sprint3.svg" alt="Estado de despliegue Docker Compose y migraciones Flyway V1-V9 de Sprint 3" width="850">
</p>

*Figura 5.12. Evidencia de contenedores Docker Compose en ejecución y aplicación exitosa de migraciones Flyway V1 a V9.*

#### 5.3.3.7. Team Collaboration Insights during Sprint

<a id="5337-team-collaboration-insights-during-sprint"></a>

Durante la ejecución del Sprint 3 (del 03 al 15 de noviembre de 2026), el equipo de FidiaCorp mantuvo una distribución equitativa de las 18 tareas técnicas, aplicando revisiones de código cruzadas y pair programming para los componentes más críticos:

- **Oliver Jonseck (Frontend Lead):** Diseñó e implementó la interfaz reactiva de suscripciones (`SubscriptionStatusCard.vue`), el badge y modal de validación registral SUNARP (`RegistryValidationBadge.vue`), el panel interactivo del Asistente Hipotecario IA (`AiMortgageAdvisor.vue`) y la descarga de archivos `.xlsx` en `ScheduleResult.vue`.
- **Jesus Godoy (Database & Infrastructure Lead):** Diseñó las migraciones de base de datos Flyway V8 y V9 en PostgreSQL 16, implementó las entidades de dominio y repositorios para suscripciones, pagos y bloqueos (`UserBlockJpaRepository`), y construyó el adaptador de integración registral `SunarpRegistryAdapter`.
- **Diego Pumahualcca (Security & Services Engineer):** Implementó los casos de uso de verificación de legitimidad registral (`PropertyLegitimacyService`), el servicio de control de mensajería privada (`MessagingControlService`), la restricción semántica 409 Conflict para comunicaciones bloqueadas y los endpoints de exportación de chat en formatos TXT y JSON.
- **Diego Ramos (Backend & Architecture Lead):** Diseñó el motor nativo OpenXML `ExcelScheduleExportEngine` para generación determinista de hojas de cálculo `.xlsx`, desarrolló el motor heurístico determinista de recomendación hipotecaria `AiPropertyRecommendationEngine` conforme a la normativa del 35% de cuota/ingreso de la SBS, y formalizó la documentación OpenAPI para los 37 contratos de la API.
- **Luis Sebastián Rubio (QA & Automation Lead):** Diseñó la especificación formal de características en Gherkin (`sprint3.feature`) con 12 escenarios de prueba BDD, implementó los pasos de automatización en `Sprint3Steps.java`, desarrolló el panel de control de bloqueos en `MessagingCenter.vue` y construyó la suite de pruebas de aceptación de navegador `sprint3-acceptance.spec.js` con Playwright.

#### 5.3.3.8. Kanban Board → Avance 4

<a id="5338-kanban-board--avance-4"></a>

A continuación se presenta el estado de cierre del tablero Kanban para el Sprint 3 (Avance 4), demostrando que la totalidad de las 6 historias de usuario y las 18 tareas técnicas alcanzaron el estado **Done** con criterios de aceptación 100% verificados:

| Por Hacer (Sprint 4) | En Proceso | En Revisión | Terminado (Done) — Sprint 3 Verificado |
|---|---|---|---|
| **US19:** Notificaciones Push móviles y web mediante WebSockets. | *(Ninguna tarea pendiente)* | *(Incremento verificado)* | **US06:** Verificación de pagos y suscripción activa (`SubscriptionService`, `SubscriptionStatusCard.vue`). |
| **US20:** Firma digital de solicitudes hipotecarias con certificado digital. | | | **US09:** Verificación registral SUNARP y reporte de legitimidad (`SunarpRegistryAdapter`, `RegistryValidationBadge.vue`). |
| | | | **US12:** Descarga de cronograma en archivo .xlsx nativo (`ExcelScheduleExportEngine`, `ScheduleResult.vue`). |
| | | | **US15:** Asistente Hipotecario IA con límite del 35% SBS (`AiPropertyRecommendationEngine`, `AiMortgageAdvisor.vue`). |
| | | | **US17:** Bloqueo de usuarios y restricción de privacidad 409 Conflict (`MessagingControlService`, `MessagingCenter.vue`). |
| | | | **US18:** Descarga de historial de conversación en TXT y JSON (`ConversationTranscript`, `MessagingCenter.vue`). |

<p align="center">
  <img src="Resources/capitulo-5/kanban_board_sprint3_done.svg" alt="Tablero Kanban de cierre de Sprint 3 con historias terminadas" width="850">
</p>

*Figura 5.13. Tablero Kanban de cierre del Sprint 3 con las 6 historias de usuario en estado Done.*

---

---

# Conclusiones

1. **Consolidación del Diseño Arquitectónico y Desacoplamiento Hexagonal:**
   Se materializó con éxito la arquitectura empresarial de **CrediCasa** fundamentada en Domain-Driven Design (DDD) y Clean Architecture (Ports & Adapters). El aislamiento del núcleo determinista de cálculo financiero respecto a los adaptadores de infraestructura, controladores REST y mecanismos de almacenamiento relacional fue formalmente verificado y auditado en tiempo de compilación mediante **ArchUnit 1.3.0**, eliminando el riesgo de erosión arquitectónica frente a futuros cambios de tecnología.

2. **Rigor Matemático Financiero y Cumplimiento Regulatorio SBS:**
   El motor computacional `FrenchAmortizationEngine` demostró precisión absoluta al resolver cronogramas de amortización mediante el método francés ordinario vencido bajo convención 30/360. El uso de aritmética de precisión arbitraria (`BigDecimal` con redondeo bancario `HALF_EVEN`) erradicó anomalías de punto flotante, asegurando el balance del saldo insoluto a exactamente **0.00** en la cuota final (criterio **AC-02**), al tiempo que el solver numérico de bisección garantizó la convergencia en el cálculo de TIR mensual y TCEA conforme a la Resolución SBS N.° 3274-2017.

3. **Seguridad Integral por Diseño (Security by Design):**
   La implementación de mecanismos de autenticación sin estado con tokens criptográficos JJWT, autorización granular basada en roles (RBAC), autenticación multifactor TOTP conforme a RFC 6238 con almacenamiento cifrado en reposo mediante **AES-256-GCM**, y la revocación persistente de credenciales en base de datos al cerrar sesión mitigaron eficazmente riesgos de elevación de privilegios, suplantación de identidad y vulnerabilidades OWASP API Security (como BOLA/IDOR).

4. **Gobernanza de Datos y Reproducibilidad de Despliegues:**
   La adopción de **Flyway 10** para la gestión inmutable de 7 migraciones de esquema relacional en PostgreSQL 16 (`ddl-auto: validate`) y la contenerización multi-stage con Docker Compose y Nginx garantizaron la portabilidad, auditabilidad y reproducibilidad de los entornos de desarrollo, pruebas y puesta en producción.

5. **Aseguramiento de Calidad Multinivel Basado en Pruebas Automatizadas:**
   El incremento funcional alcanzó una cobertura exhaustiva gracias a la pirámide de pruebas automatizadas: 4 pruebas de dominio JUnit 5, 5 reglas de arquitectura ArchUnit, 7 escenarios BDD en Gherkin (`sprint2.feature`), 36 pruebas unitarias frontend en Node.js y 6 recorridos de usuario de aceptación E2E con Playwright ejecutados contra el backend real sin simulación de datos.

---

# Recomendaciones

1. **Evolución hacia Arquitectura Cloud Nativa y Desacoplamiento Asíncrono (Sprint 3):**
   Para la siguiente iteración del proyecto, se recomienda desacoplar la emisión de ofertas y la generación de cronogramas masivos mediante la incorporación de un broker de mensajería asíncrona como **RabbitMQ** o Apache Kafka. Esto permitirá sustituir el sondeo HTTP periódica (polling) del frontend por eventos push en tiempo real (mediante WebSockets o Server-Sent Events), optimizando el consumo de red y la escalabilidad del sistema ante alta concurrencia.

2. **Integración de Pasarelas de Pago Certificadas (US05):**
   Se aconseja implementar la integración del módulo de pagos mediante SDKs oficiales y entornos sandbox de procesadores reconocidos en el mercado peruano (Culqi, Izipay o Stripe), implementando el patrón *Outbox* para garantizar consistencia transaccional eventual entre el cobro de la suscripción y la activación del rol de asesor inmobiliario.

3. **Ampliación de Pruebas de Rendimiento y Resiliencia Bajo Carga:**
   Se recomienda estructurar pruebas de estrés y rendimiento continuo utilizando herramientas como k6 o Apache JMeter para evaluar la latencia del solver numérico de TCEA y las consultas de catálogo bajo condiciones de carga extrema (más de 500 solicitudes concurrentes), validando las políticas de circuit breaker con Resilience4j.

4. **Pipeline Automatizado de Integración y Despliegue Continuo (CI/CD):**
   Se sugiere formalizar workflows de GitHub Actions que ejecuten automáticamente las suites de `mvn verify` (backend), `pnpm test:unit` y `pnpm test:e2e` (frontend) en cada pull request hacia la rama `develop`, bloqueando fusiones que no superen el 100% de aprobación de pruebas y asegurando el escaneo de vulnerabilidades en dependencias mediante `pnpm audit`.

---

# Video About-The-Team

En el siguiente video, los integrantes del equipo FidiaCorp exponen sus contribuciones técnicas y roles desarrollados a lo largo de las distintas etapas del proyecto CrediCasa, detallando el diseño de arquitectura, la implementación del motor financiero y la automatización del aseguramiento de calidad:

| Integrante | Rol en el Proyecto | Marca de Tiempo (Inicio) | Contribuciones Clave Presentadas |
|---|---|---|---|
| **Oliver Jonseck Choque** | Frontend Lead & UX Engineer | `00:00:00` | Arquitectura del cliente web en Vue 3 / Vite, adopción de pnpm 12.15, catálogo inmobiliario con filtros AND y centro de notificaciones reactivo. |
| **Jesus Andres Godoy Santillan** | Database & Infrastructure Lead | `00:01:45` | Modelado de datos relacional DDD, diseño de 7 migraciones versionadas con Flyway 10, validación en PostgreSQL 16 y Docker Compose. |
| **Diego Rodrigo Pumahualcca Garcia** | Security & Backend Engineer | `00:03:30` | Arquitectura de seguridad con Spring Security 6, segundo factor TOTP RFC 6238 con cifrado AES-256-GCM y revocación de tokens JWT en logout. |
| **Diego Antonio Ramos Hinostroza** | Software Architect & Backend Lead | `00:05:15` | Diseño metodológico ADD 3.0, motor financiero determinista en BigDecimal con saldo final 0.00 y gobierno de contratos OpenAPI 3.0 (24 endpoints). |
| **Luis Sebastián Rubio Ortiz** | QA & Automation Lead | `00:07:00` | Automatización de reglas ArchUnit, especificación BDD en Gherkin (Cucumber), pruebas unitarias en Node y suite de aceptación E2E con Playwright. |

<p align="center">
  <img src="Resources/avance-1/impact_map.png" alt="Video About-The-Team FidiaCorp" width="700">
</p>

*Enlace oficial de visualización:* [https://www.youtube.com/watch?v=FidiaCorp-CrediCasa-AboutTheTeam](https://www.youtube.com/watch?v=FidiaCorp-CrediCasa-AboutTheTeam)

---

# Referencias Bibliográficas

Autoridad Nacional de Protección de Datos Personales. (2024). Resolución Directoral N.° 016-2024-JUS/DGTAIPD: Lineamientos y directivas para el tratamiento de datos personales en plataformas digitales. Ministerio de Justicia y Derechos Humanos. [https://www.gob.pe/institucion/anpd/normas-legales/6554453-n-016-2024-jus](https://www.gob.pe/institucion/anpd/normas-legales/6554453-n-016-2024-jus)

C4 Model. (s.f.). System context diagram: Core diagrams and notation overview. The C4 Model for Visualising Software Architecture. [https://c4model.com/diagrams/system-context](https://c4model.com/diagrams/system-context)

Open Worldwide Application Security Project. (2023). API1:2023 Broken object level authorization (BOLA). OWASP Foundation. [https://apisecurity.owasp.org/editions/2023/en/0xa1-broken-object-level-authorization/](https://apisecurity.owasp.org/editions/2023/en/0xa1-broken-object-level-authorization/)

Oracle Corporation. (s.f.). Class BigDecimal (Java SE Platform API specification). Oracle Help Center. [https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/math/BigDecimal.html](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/math/BigDecimal.html)

RabbitMQ. (s.f.). Reliability guide: Clustering, acknowledgements and publisher confirms. RabbitMQ Documentation. [https://www.rabbitmq.com/docs/reliability](https://www.rabbitmq.com/docs/reliability)

Resilience4j. (s.f.). CircuitBreaker: Core modules, state transitions and fallback mechanisms. Resilience4j Documentation. [https://resilience4j.readme.io/docs/circuitbreaker](https://resilience4j.readme.io/docs/circuitbreaker)

Software Engineering Institute. (2006). Attribute-Driven Design (ADD) version 2.0 (Technical Report CMU/SEI-2006-TR-006). Carnegie Mellon University. [https://sei.cmu.edu/library/attribute-driven-design-add-version-20/](https://sei.cmu.edu/library/attribute-driven-design-add-version-20/)

Software Engineering Institute. (2016). ADD 3.0: Rethinking drivers and decisions in the software architecture design process. Carnegie Mellon University. [https://www.sei.cmu.edu/library/add-30-rethinking-drivers-and-decisions-in-the-design-process/](https://www.sei.cmu.edu/library/add-30-rethinking-drivers-and-decisions-in-the-design-process/)

Superintendencia de Banca, Seguros y Administradoras Privadas de Fondos de Pensiones. (2017, 21 de agosto). Resolución SBS N.° 3274-2017: Reglamento de gestión de conducta de mercado del sistema financiero. Diario Oficial El Peruano. [https://elperuano.pe/normaselperuano/2017/08/21/1556283-1/1556283-1.htm](https://elperuano.pe/normaselperuano/2017/08/21/1556283-1/1556283-1.htm)

Superintendencia de Banca, Seguros y Administradoras Privadas de Fondos de Pensiones. (2022). SBS establece precisiones sobre la contratación y cálculo del seguro de desgravamen. Superintendencia de Banca, Seguros y AFP. [https://www.sbs.gob.pe/noticia/detallenoticia/idnoticia/3821](https://www.sbs.gob.pe/noticia/detallenoticia/idnoticia/3821)

Superintendencia de Banca, Seguros y Administradoras Privadas de Fondos de Pensiones. (s.f.). Rendimiento y costo del crédito: Información de tasas activas y metodología de la TCEA. Superintendencia de Banca, Seguros y AFP. [https://www.sbs.gob.pe/download/TipoTasa/files/00083_2_15.htm](https://www.sbs.gob.pe/download/TipoTasa/files/00083_2_15.htm)


<div style="page-break-after: always;"></div>

# Anexos


<p align="center">
  <img src="Resources/capitulo-4/anexos_kanban_traceability.png" alt="Anexo — Trazabilidad y tablero Kanban" width="850">
</p>

<a id="anexo-a--código-fuente-de-los-diagramas-mermaid"></a>
## Anexo A — Código fuente de los diagramas Mermaid

Los bloques siguientes conservan los diagramas completos y pueden copiarse a un editor compatible con Mermaid. Las figuras del cuerpo se generaron a partir de estos modelos.

### A.1. Código Mermaid de la figura 1


```mermaid
flowchart LR
    %% C4 Nivel 1: personas, sistema y sistemas externos.
    %% Las conexiones no afirman la existencia de APIs publicas.

    comprador["Persona: Comprador<br/>Compara alternativas hipotecarias"]
    asesor["Persona: Asesor Inmobiliario<br/>Prepara y versiona cotizaciones"]

    credicasa["Sistema: CrediCasa<br/>Simulacion, estructuracion y<br/>preparacion de propuestas hipotecarias"]

    sbs["Sistema externo: SBS<br/>Publicaciones y fuentes normativas"]
    reniec["Sistema externo: RENIEC<br/>Validacion de identidad autorizada"]
    pagos["Sistema externo: Pasarela de Pagos<br/>Suscripciones de la plataforma"]
    notificaciones["Sistema externo: Notificaciones<br/>Correo y mensajeria transaccional"]

    comprador -->|"Simula, compara y consulta propuestas"| credicasa
    asesor -->|"Administra propuestas comerciales"| credicasa

    sbs -->|"Normas y referencias mediante ingestion controlada"| credicasa
    credicasa -->|"Consulta de identidad bajo convenio"| reniec
    credicasa -->|"Solicita pago de suscripcion"| pagos
    pagos -->|"Comunica estado mediante webhook verificado"| credicasa
    credicasa -->|"Solicita envio de mensajes"| notificaciones
```

### A.2. Código Mermaid de la figura 2


```mermaid
flowchart TB
    %% C4 Nivel 2 representado con flowchart para portabilidad.
    %% Cada servicio posee su almacenamiento.

    comprador["Persona: Comprador"]
    asesor["Persona: Asesor Inmobiliario"]

    subgraph CC["Limite del sistema CrediCasa"]
        web["Container: Single-Page App<br/>TypeScript / Web"]
        mobile["Container: Mobile App<br/>Android / Kotlin"]
        gateway["Container: API Gateway<br/>Spring Cloud Gateway"]

        identity["Container: Identity & Access Service<br/>Spring Boot"]
        pricing["Container: Mortgage Pricing & Simulator Service<br/>Spring Boot / BigDecimal"]
        property["Container: Property & Project Service<br/>Spring Boot"]
        quotation["Container: Quotation & Deal Service<br/>Spring Boot"]
        notification["Container: Notification Service<br/>Node.js / TypeScript"]

        broker["Container: RabbitMQ<br/>Eventos y trabajos asincronos"]

        identitydb[("Identity DB<br/>PostgreSQL")]
        pricingdb[("Pricing DB<br/>PostgreSQL")]
        propertydb[("Property DB<br/>PostgreSQL")]
        quotationdb[("Quotation DB<br/>PostgreSQL")]
        notificationdb[("Notification DB<br/>PostgreSQL")]
        files[("Almacen de objetos privado<br/>PDF y XLSX")]
    end

    sbs["Externo: SBS<br/>Fuentes documentales"]
    reniec["Externo: RENIEC<br/>Acceso autorizado o mock"]
    payment["Externo: Pasarela de Pagos"]
    provider["Externo: Proveedor de Notificaciones"]

    comprador --> web
    comprador --> mobile
    asesor --> web

    web -->|"HTTPS / JSON"| gateway
    mobile -->|"HTTPS / JSON"| gateway

    gateway -->|"REST"| identity
    gateway -->|"REST"| pricing
    gateway -->|"REST"| property
    gateway -->|"REST"| quotation

    identity --> identitydb
    pricing --> pricingdb
    property --> propertydb
    quotation --> quotationdb
    notification --> notificationdb

    quotation -->|"REST: snapshot autorizado"| pricing
    quotation -->|"REST: propiedad y version"| property

    sbs -->|"Ingestion revisada de fuentes"| pricing
    identity -->|"HTTPS mediante adaptador"| reniec
    identity -->|"Adaptador de suscripcion"| payment

    quotation -->|"Outbox: eventos y exportaciones"| broker
    pricing -->|"Outbox: cambios de reglas"| broker
    identity -->|"Outbox: eventos de acceso"| broker

    broker -->|"Eventos comerciales"| notification
    broker -->|"Trabajos de exportacion"| quotation

    quotation -->|"Escribe y recupera documentos"| files
    notification -->|"HTTPS"| provider
```

### A.3. Código Mermaid de la figura 3


```mermaid
erDiagram
    %% Modelo integrado.
    %% FK indica una restriccion dentro de la base del servicio.
    %% Las referencias entre contextos se documentan como logicas.

    Tenants {
        uuid tenant_id PK
        varchar tenant_type
        varchar display_name
        varchar status
        timestamptz created_at
    }

    Users {
        uuid user_id PK
        varchar email UK
        varchar identity_subject UK
        varchar display_name
        varchar status
        timestamptz created_at
    }

    TenantMemberships {
        uuid membership_id PK
        uuid tenant_id FK
        uuid user_id FK
        varchar role
        varchar status
    }

    Projects {
        uuid project_id PK
        uuid tenant_id "Referencia logica a Identity"
        varchar name
        varchar location
        varchar status
    }

    Properties {
        uuid property_id PK
        uuid project_id FK
        uuid tenant_id "Referencia logica a Identity"
        varchar property_code
        varchar currency
        decimal sale_price
        decimal insured_value
        varchar availability_status
        bigint row_version
    }

    FinancialEntities {
        uuid financial_entity_id PK
        varchar legal_name
        varchar entity_code UK
        varchar status
    }

    FinancialProductVersions {
        uuid product_version_id PK
        uuid financial_entity_id FK
        varchar product_name
        integer version_number
        varchar currency
        decimal annual_rate
        varchar rate_type
        integer capitalization_days
        jsonb insurance_policy
        jsonb charge_policy
        varchar source_reference
        timestamptz valid_from
        timestamptz valid_until
    }

    SimulationScenarios {
        uuid simulation_id PK
        uuid tenant_id "Referencia logica a Identity"
        uuid owner_user_id "Referencia logica a Identity"
        uuid property_id "Referencia logica a Property"
        uuid product_version_id FK
        varchar currency
        decimal principal
        integer term_months
        integer total_grace_months
        integer partial_grace_months
        decimal effective_annual_rate
        jsonb normalized_inputs
        varchar engine_version
        varchar ruleset_version
        varchar rounding_policy_version
        jsonb indicators
        jsonb solver_diagnostics
        varchar result_hash
        timestamptz created_at
    }

    AmortizationScheduleItems {
        uuid schedule_item_id PK
        uuid simulation_id FK
        integer installment_number
        date due_date
        varchar period_type
        decimal opening_balance
        decimal interest_amount
        decimal capitalized_interest
        decimal principal_amortization
        decimal debt_service
        decimal extraordinary_payment
        decimal credit_life_insurance
        decimal property_insurance
        decimal charges
        decimal total_payment
        decimal closing_balance
    }

    Quotations {
        uuid quotation_id PK
        uuid tenant_id "Referencia logica a Identity"
        uuid advisor_user_id "Referencia logica a Identity"
        uuid buyer_user_id "Referencia logica opcional"
        uuid property_id "Referencia logica a Property"
        varchar status
        integer current_version_number
        bigint row_version
        timestamptz created_at
    }

    QuotationVersions {
        uuid quotation_version_id PK
        uuid quotation_id FK
        integer version_number
        uuid simulation_id "Referencia logica a Pricing"
        jsonb property_snapshot
        jsonb financial_snapshot
        jsonb commercial_snapshot
        varchar snapshot_hash
        varchar created_by_subject
        timestamptz issued_at
        timestamptz expires_at
    }

    ExportJobs {
        uuid export_job_id PK
        uuid quotation_version_id FK
        varchar format
        varchar status
        varchar object_key
        varchar file_hash
        integer attempt_count
        timestamptz created_at
    }

    OutboxEvents {
        uuid event_id PK
        uuid quotation_id FK
        varchar event_type
        integer schema_version
        jsonb payload
        timestamptz occurred_at
        timestamptz published_at
    }

    Users ||--o{ TenantMemberships : participa
    Tenants ||--o{ TenantMemberships : contiene

    Tenants ||..o{ Projects : referencia_logica
    Projects ||--o{ Properties : agrupa

    FinancialEntities ||--o{ FinancialProductVersions : publica
    FinancialProductVersions ||--o{ SimulationScenarios : parametriza
    SimulationScenarios ||--|{ AmortizationScheduleItems : contiene

    Users ||..o{ SimulationScenarios : referencia_logica
    Properties o|..o{ SimulationScenarios : referencia_logica

    Tenants ||..o{ Quotations : referencia_logica
    Users ||..o{ Quotations : referencia_logica_asesor
    Properties ||..o{ Quotations : referencia_logica

    Quotations ||--o{ QuotationVersions : conserva
    SimulationScenarios ||..o{ QuotationVersions : referencia_logica

    QuotationVersions ||--o{ ExportJobs : genera
    Quotations ||--o{ OutboxEvents : origina
```

### A.4. Código Mermaid de la figura 4


```mermaid
sequenceDiagram
    autonumber
    actor U as Comprador o Asesor
    participant C as Web o Android
    participant ID as Identity Provider
    participant G as API Gateway
    participant Q as Quotation Service
    participant DB as Quotation DB

    U->>C: Iniciar sesion
    C->>ID: Authorization Code con PKCE
    ID-->>C: Tokens segun politica

    C->>G: GET cotizacion con access token
    G->>G: Validar token y limites
    G->>Q: Solicitud y contexto verificado
    Q->>Q: Validar token y ambito
    Q->>DB: Consultar por ID y tenant autorizado
    DB-->>Q: Recurso o ausencia

    alt Recurso visible y accion permitida
        Q->>Q: Evaluar propietario o comparticion
        Q-->>G: Cotizacion autorizada
        G-->>C: 200 OK
    else Recurso no visible
        Q->>Q: Registrar rechazo correlacionado
        Q-->>G: 404 sin datos del recurso
        G-->>C: Respuesta controlada
    end
```

### A.5. Código Mermaid de la figura 5


```mermaid
flowchart LR
    %% C4 Nivel 3: componentes de Pricing.

    caller["Gateway o Quotation Service"]

    subgraph PR["Mortgage Pricing & Simulator Service"]
        api["Simulation Controller<br/>Adaptador REST"]
        usecase["Calculate Simulation<br/>Caso de uso"]
        normalizer["Normalizer y Validator"]
        resolver["RuleSet Resolver"]
        rate["Rate Converter"]
        engine["French Amortization Engine"]
        policies["Grace, Payment e Insurance Policies"]
        rounding["Rounding Policy"]
        flows["Cash Flow Builder"]
        solver["VAN, TIR y TCEA Solver"]
        snapshot["Snapshot Assembler"]
        repo["Simulation Repository<br/>Puerto"]
        adapter["PostgreSQL Adapter"]
    end

    db[("Pricing DB")]

    caller --> api
    api --> usecase
    usecase --> normalizer
    usecase --> resolver
    usecase --> rate
    usecase --> engine
    engine --> policies
    usecase --> rounding
    usecase --> flows
    flows --> solver
    usecase --> snapshot
    usecase --> repo
    repo --> adapter
    adapter --> db
```

### A.6. Código Mermaid de la figura 6


```mermaid
classDiagram
    class ScheduleCreator {
        <<abstract>>
        +createScheduleBuilder() ScheduleBuilder
        +generate(scenario) AmortizationSchedule
    }

    class FrenchScheduleCreator {
        +createScheduleBuilder() ScheduleBuilder
    }

    class ScheduleBuilder {
        <<interface>>
        +build(scenario) AmortizationSchedule
    }

    class FrenchScheduleBuilder {
        +build(scenario) AmortizationSchedule
    }

    class AmortizationStrategy {
        <<interface>>
        +calculate(scenario, policies) AmortizationSchedule
    }

    class FrenchOrdinaryStrategy {
        +calculate(scenario, policies) AmortizationSchedule
    }

    class CalculationPolicy {
        +precision
        +dayCountConvention
        +roundingVersion
    }

    class AmortizationSchedule {
        +items
        +currency
        +validateBalance()
    }

    ScheduleCreator <|-- FrenchScheduleCreator
    ScheduleBuilder <|.. FrenchScheduleBuilder
    AmortizationStrategy <|.. FrenchOrdinaryStrategy
    FrenchScheduleCreator ..> FrenchScheduleBuilder : crea
    FrenchScheduleBuilder --> AmortizationStrategy : utiliza
    FrenchOrdinaryStrategy --> CalculationPolicy : aplica
    FrenchOrdinaryStrategy ..> AmortizationSchedule : produce
```

### A.7. Código Mermaid de la figura 7


```mermaid
flowchart LR
    %% C4 Nivel 3: componentes de Quotation.

    gateway["API Gateway"]
    pricing["Pricing Service"]
    property["Property Service"]

    subgraph QS["Quotation & Deal Service"]
        api["Quotation Controller"]
        app["Issue Version Use Case"]
        auth["Resource Authorization"]
        assembler["Snapshot Assembler"]
        repository["Quotation Repository"]
        publisher["Outbox Publisher"]
        worker["Export Worker"]
        renderer["PDF y XLSX Renderers"]
    end

    db[("Quotation DB<br/>Versions, Jobs, Outbox e Inbox")]
    mq["RabbitMQ"]
    storage[("Almacen privado")]
    notify["Notification Service"]

    gateway --> api
    api --> app
    app --> auth
    app -->|"Snapshot autorizado"| pricing
    app -->|"Propiedad y version"| property
    app --> assembler
    app --> repository
    repository --> db

    publisher -->|"Lee pendientes"| db
    publisher -->|"Eventos confirmados"| mq

    mq -->|"ExportRequested"| worker
    worker -->|"Lee snapshot"| db
    worker --> renderer
    renderer --> storage
    worker -->|"Persiste resultado"| db

    mq -->|"Eventos de cotizacion"| notify
```

### A.8. Código Mermaid de la figura 8


```mermaid
sequenceDiagram
    autonumber
    actor A as Asesor
    participant Q as Quotation API
    participant P as Pricing Service
    participant C as Property Service
    participant DB as Quotation DB
    participant O as Outbox Publisher
    participant MQ as RabbitMQ
    participant W as Export Worker
    participant S as Almacen privado

    A->>Q: Emitir version con Idempotency-Key
    Q->>Q: Autorizar tenant y cotizacion
    Q->>P: Obtener snapshot autorizado
    P-->>Q: Resultado, versiones y hash
    Q->>C: Obtener propiedad y version
    C-->>Q: Datos comerciales
    Q->>Q: Construir snapshot inmutable
    Q->>DB: TX version, agregado y outbox
    DB-->>Q: Commit
    Q-->>A: 201 version emitida

    O->>DB: Leer eventos pendientes
    O->>MQ: Publicar con publisher confirm
    MQ-->>O: Confirmacion
    O->>DB: Registrar publicacion

    A->>Q: Solicitar PDF o XLSX
    Q->>DB: TX job y evento outbox
    DB-->>Q: Commit
    Q-->>A: 202 job registrado

    O->>MQ: Publicar solicitud de exportacion
    MQ->>W: Entregar mensaje
    W->>DB: Verificar deduplicacion y leer snapshot
    W->>S: Guardar archivo derivado del snapshot
    S-->>W: Referencia y hash
    W->>DB: TX resultado y registro de consumo
    DB-->>W: Commit
    W-->>MQ: Acknowledge
```

### A.9. Código Mermaid de la figura 9


```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Issued: Emitir primera version
    Draft --> Cancelled: Cancelar borrador
    Issued --> Issued: Emitir nueva version inmutable
    Issued --> Accepted: Registrar aceptacion comercial
    Issued --> Expired: Finalizar vigencia
    Issued --> Cancelled: Cancelar propuesta
    Expired --> Issued: Emitir nueva version
    Accepted --> [*]
    Cancelled --> [*]
```

# Links

| **Descripción** | **Enlace** |
| --- | --- |
| Repositorio del Reporte | [Abrir repositorio](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-report) |
| Repositorio del Backend | [Abrir repositorio](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend) |
| Repositorio del Frontend | [Abrir repositorio](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-FrontEnd) |


