# Autoevaluación del estado del proyecto usando SEMAT

## Criterio de evaluación

| Alpha | Estado actual | Justificación |
| --- | --- | --- |
| Opportunity | `Value Established` | La oportunidad está claramente definida y funcionalmente demostrada en ambiente local. Sin embargo, no hay evidencia de validación operativa con usuarios reales ni métricas de beneficio en producción, por lo que se mantiene en Value Established. |
| Stakeholders | `Involved` | Se reconoce a usuarios solicitantes, equipo de desarrollo, tutor y equipo docente. Además, el README referencia la presentación del cliente y la wiki. Sin embargo, no hay en el repositorio evidencia suficiente de acuerdos formales, retroalimentación cerrada o validación continua con todos los interesados. |
| Requirements | `Acceptable` | Las HUs (`HU001`, `HU002`, `HU003`, `HU004`, `HU005` y `HU006`) están **implementadas y funcionan** en el sistema. Sin embargo, `Addressed` requeriría pruebas de aceptación formales y validación cerrada con stakeholders. La trazabilidad existe en el código pero no está completamente documentada en herramientas o criterios de aceptación explícitos. |
| Software System | `Usable` | El sistema ya ofrece pantallas, rutas, persistencia en PostgreSQL, Docker y flujos funcionales de simulación, monitoreo, firma y pagos. No obstante, persisten brechas de robustez: hay navegación incompleta, autenticación sin sesiones reales y ausencia de evidencia de pruebas automatizadas. |
| Work | `Under Control` | El trabajo previo dejó una estructura técnica clara, historial de commits y separación modular por rutas, vistas y utilidades. Sin embargo, no hay suficiente evidencia de planificación activa del nuevo semestre ni de cierre formal del trabajo heredado. |
| Team | `Collaborating` | El equipo cuenta con un repositorio común y una base técnica compartida. La colaboración es visible en la continuidad del proyecto y en la documentación acumulada, pero no hay evidencia local suficiente para afirmar un estado `Performing`. |
| Way of Working | `In Use` | El proyecto usa GitHub, Docker, estructura por capas y documentación histórica. La forma de trabajo existe y se utiliza, pero no aparece completamente institucionalizada dentro del repositorio con definiciones de hecho, checklist de revisión o pruebas. |

En términos SEMAT, el proyecto se encuentra en una condición de **prototipo usable y técnicamente demostrable**, pero todavía no en una condición de producto listo para operación real. Las mayores fortalezas están en `Software System` y `Opportunity`; las mayores deudas están en `Requirements`, `Stakeholders` y `Way of Working`.