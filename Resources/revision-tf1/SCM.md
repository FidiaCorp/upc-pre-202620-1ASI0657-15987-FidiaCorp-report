# Gestión de configuración y revisiones del TF1

Consulta de referencias remotas realizada el 29 de noviembre de 2026. Los identificadores fijan el corte examinado; las ramas pueden avanzar después de esta revisión.

## Estado de los repositorios de implementación

| Repositorio | origin/main | origin/develop | origin/feature/tf1-jgs |
| --- | --- | --- | --- |
| Backend | `90e52b6` | `4b76c06` | `706fbff` |
| Frontend | `81773a4` | `5b93bc9` | `e8fbd75` |

El contenido TF1 inspeccionado reside en feature/tf1-jgs. No se ha integrado esa rama de backend o frontend mediante la revisión documental. No se encontró una etiqueta v2.0.0 entre las referencias locales sincronizadas. Una versión mencionada en el informe no demuestra una release publicada.

## Integración del informe

La importación documental partió de origin/develop en `2ffdad4`. La feature `feature/report-tf1-update` incorporó dos commits: `b87ebaf` y `e674ea3`, integrados mediante `bacd2b8`. La feature se publicó y se eliminó después de comprobar su inclusión en origin/develop. main se mantuvo en `ca499d3`.

Las mejoras documentales posteriores siguen el mismo proceso: rama feature/report-* desde develop, commit por responsabilidad, publicación, merge explícito hacia develop y eliminación de la feature tras comprobar la integración remota. El historial Git acredita ese proceso; no se presenta como aprobación de un pull request ni como revisión humana entre pares.

## Convenciones

| Elemento | Convención |
| --- | --- |
| Integración de trabajo | develop |
| Funcionalidades y documentación | feature/<alcance> |
| Estabilización de versión | release/<versión> |
| Corrección urgente desde versión liberada | hotfix/<incidencia> |
| Mensajes | Conventional Commits: docs, feat, fix, refactor, test o chore según el cambio |
| Versiones liberadas | Semantic Versioning: MAJOR.MINOR.PATCH; la etiqueta requiere una publicación real |

La nomenclatura de una rama no demuestra por sí sola protección de ramas, ejecución de CI ni aceptación. Esas evidencias se registran por separado.

## Fechas de los commits

Las tablas del informe usan la fecha de autor de Git convertida a America/Lima (UTC−05:00). No se confunde con la fecha del experimento, del documento ni del merge. Los commits consolidados `15386d3` y `d7c69e3`, así como los ajustes TF1 posteriores, llevan fecha UTC 28/11/2026 y fecha local 27/11/2026 al convertirlos a America/Lima; las capturas de ejecución conservan su corte histórico del 25/11.

## Fuentes de verificación

- [Integración documental bacd2b8](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-report/commit/bacd2b8).
- [Backend examinado](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend/tree/706fbffcd78e7db5d5e6ea0a7114bb0707223ac9) y [frontend examinado](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-FrontEnd/tree/e8fbd7566711090ff63168c521125ed6baec68bf).
- Referencias consultadas con `git for-each-ref`; fechas obtenidas con `git log --format=%h\|%aI` y convertidas a la zona local.

La publicación final de backend y frontend, sus decisiones de revisión y la eventual release del producto corresponden a actividades independientes de la integración del informe.
