## Planificación y avance

Bienestar Plus se planificó como una aplicación web para el seguimiento de hábitos saludables, con registro de actividad física, alimentación, descanso e hidratación, visualización del progreso y recursos de bienestar. El desarrollo se organizó con un ciclo iterativo e incremental basado en Scrum: Sprint 0 de inicio, cinco sprints de desarrollo, calidad e integración, y cierre con demo y presentación entre octubre y noviembre. El plan incluyó definir alcance, requisitos, backlog y roles; estimar esfuerzo y costos; administrar riesgos; controlar cambios con Git/GitHub; y verificar el producto durante cada iteración.

El plan fuente define las ventanas de cada sprint, pero no publica porcentajes de avance por tarea. Los porcentajes siguientes son una **estimación de seguimiento al 19/10/2026**, basada en documentación, código del repositorio y estado de Issues; deben actualizarse si el tablero del equipo mantiene métricas oficiales.

| Fase / tarea | May | Jun | Jul | Ago | Sep | Oct | Nov | Avance estimado |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|---:|
| Sprint 0 — Kick-off, equipo, propuesta y repositorio | ■ |  |  |  |  |  |  | 100% |
| Sprint 1 — Fundamentos: datos, modelos, frontend inicial y entorno | ■ | ■ |  |  |  |  |  | 100% |
| Sprint 2 — Núcleo: API, vistas, autenticación e integración de datos |  | ■ | ■ |  |  |  |  | 90% |
| Sprint 3 — Funcionalidades avanzadas, CRUD, reglas de negocio y UX |  |  | ■ | ■ |  |  |  | 85% |
| Sprint 4 — Calidad: pruebas, validaciones, correcciones y documentación |  |  |  | ■ | ■ |  |  | 75% |
| Sprint 5 — Integración final, despliegue y preparación de demo |  |  |  |  | ■ | ■ |  | 70% |
| Cierre — Documentación final, demo y presentación |  |  |  |  |  | ■ | ■ | 30% |

■ Ventana planificada según el cronograma; el porcentaje indica avance estimado, no duración transcurrida.

## Logros, pendientes y problemas

Se documentaron el alcance, los objetivos, las acciones, el presupuesto, la estimación mediante Planning Poker y una matriz inicial de diez riesgos con mitigaciones. El repositorio contiene el desarrollo Angular/Django, la configuración Docker Compose y un enlace a la demo en su README. También se preparó un plan de pruebas (17/09/2026) y se usaron GitHub Issues para registrar defectos y tareas.

Durante la validación de rutinas de ejercicio se encontraron diferencias entre las reglas de la interfaz y las de la API: se podía volver a agregar un ejercicio, guardar metas inválidas o modificar ejercicios completados. Los defectos se registraron en los Issues #181, #182, #237 y #238 y figuran cerrados el 18/10/2026. Esto evidencia detección y corrección de problemas durante la integración.

Al corte siguen abiertos trabajos de cierre y verificación: smoke test integral del despliegue (#225), documentación final (#226), conciliación entre backlog, Issues e implementación (#224), corrección del WebSocket en producción (#223), persistencia de sesión en E2E (#231) y documentación de accesibilidad (#232). También quedan subtareas de prueba e integración para exportación e imágenes de ejercicios (#202, #203, #205 y #220–#222). Por ello, el avance de integración y QA es parcial aunque varias funcionalidades principales ya estén desarrolladas. Los Issues no atribuyen una causa individual a cada pendiente; el plan de pruebas sí registra que la disponibilidad de recursos y los entornos gratuitos limitan las pruebas de carga. El cronograma también deja las fechas sujetas al calendario académico.

## Estado del registro de riesgos 

La matriz disponible identifica R1–R10 y propone mitigaciones, pero no incluye una columna de estado actual, fecha de revisión ni evidencia de tratamiento. El siguiente corte se reconstruye con los Issues; conviene trasladarlo luego al registro formal.

| Riesgo | Estado al corte y tratamiento |
|---|---|
| R1 — Integración Angular–Django y consistencia de reglas | **Materializado parcialmente.** Los defectos de rutinas #181, #182, #237 y #238 expusieron validaciones inconsistentes entre frontend y API. Se registraron, corrigieron y cerraron el 18/10. |
| R4 — Desvíos de cronograma por disponibilidad del equipo | **En seguimiento; no confirmado como materializado.** Permanecen verificaciones de cierre previstas para la etapa final. El plan permite ajustar fechas por calendario académico; no se documenta una causa individual para cada pendiente. |
| Nuevo — Estabilidad de producción y autenticación E2E | **Abierto.** WebSocket en producción (#223) y persistencia de sesión en E2E (#231) requieren corrección y nueva validación antes de la demo. |
| Nuevo — Trazabilidad del avance | **Abierto.** El Issue #224 solicita reconciliar Product Backlog, Issues e implementación; esto reduce la confiabilidad de porcentajes no contrastados con el tablero. |

Como siguiente acción de gestión, cerrar y evidenciar el smoke test, la regresión de autenticación/notificaciones y la actualización de documentación; revisar semanalmente riesgos y avance; y sincronizar la matriz R1–R10 con el estado de Issues y responsables.

**Fuentes:** [Plan ABP de Gestión de Proyectos](https://docs.google.com/document/d/1JnZYaC5nRS_UOlN7GjmaRN3gGpddU5b1-6j1B8-B8h0/edit), [Evidencia 2 Fullstack — planificación y matriz de riesgos](https://docs.google.com/document/d/1_-_R-OvvZfhkUPdjb2gQug1fePMpX3zrxZ2OrDVhu7A/edit), [Plan de Pruebas](https://docs.google.com/document/d/1xj7_pO0-FnhwtFxi4KZ3EMzKpKxoU8QNk60OIZM3Hyo/edit), [Issues del repositorio](https://github.com/ISPC-Soluciones/Bienestar-Plus/issues).