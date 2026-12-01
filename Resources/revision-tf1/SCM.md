# Gestión de configuración y revisiones del TF1

Referencias remotas verificadas el 30/11/2026 (America/Lima). Los identificadores fijan el corte de publicación.

## Estado de los repositorios de implementación

| Repositorio | origin/main | origin/develop | Etiqueta anotada | Commit etiquetado |
| --- | --- | --- | --- | --- |
| Backend | [`da246fbb91752c919b6f727cb489e03adb1768b0`](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend/commit/da246fbb91752c919b6f727cb489e03adb1768b0) | [`ddd9f703acd0c658f5c0cf9b5424327fe0f57e53`](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend/commit/ddd9f703acd0c658f5c0cf9b5424327fe0f57e53) | [`v2.0.0`](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-backend/tree/v2.0.0) · `cf215c22e3c45c604073359ac213cbc34fca38a2` | `da246fbb91752c919b6f727cb489e03adb1768b0` |
| Frontend | [`60e5f2ebbf5917379827faa8cf390c0c759e5dc4`](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-FrontEnd/commit/60e5f2ebbf5917379827faa8cf390c0c759e5dc4) | [`ae4caa0bf3c58ba9590b133986c43b3360757c44`](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-FrontEnd/commit/ae4caa0bf3c58ba9590b133986c43b3360757c44) | [`v2.0.0`](https://github.com/FidiaCorp/upc-pre-202620-1ASI0657-15987-FidiaCorp-FrontEnd/tree/v2.0.0) · `3a048587a9e25d478837ac06f0ea5c4519fef047` | `60e5f2ebbf5917379827faa8cf390c0c759e5dc4` |

En ambos repositorios, `feature/tf1-jgs` se integró en `develop` y la rama local `release/2.0.0` se integró en `main`. La etiqueta anotada apunta al commit publicado en `main`. El contenido de la rama de release ya pertenecía a `develop`.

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

La publicación de código se verificó por ramas y etiquetas remotas. La aceptación del equipo y la integración del informe se registran por separado.
