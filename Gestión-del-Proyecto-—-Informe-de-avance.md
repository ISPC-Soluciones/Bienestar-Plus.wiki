# Gestión del proyecto — Bienestar Plus



### Planificación y alcance

El proyecto comenzó en 2025 con una planificación inicial de cuatro sprints, realizados durante ese año. En 2026 se escaló y amplió el alcance con cuatro sprints adicionales, para un total de ocho. La gestión sigue un enfoque iterativo con Scrum e incluye desarrollo full stack, integración, calidad, riesgos y documentación.


### Gantt 

<img width="900" alt="gantt-tareas-2025" src="https://github.com/user-attachments/assets/d9725527-595f-429c-af62-c09341feb3d5" />
<img width="998" alt="gantt-tareas-2026" src="https://github.com/user-attachments/assets/d68707c5-4faf-45f2-bcd9-2fa39bee2c1c" />

### Registro del Project Manager (PM) por Sprint (3.1)\

Con el objetivo de asegurar la rotación de roles y distribuir las responsabilidades de gestión entre los integrantes del equipo, se llevará un registro del Project Manager (PM) asignado a cada sprint.

| Sprint | Project Manager (PM) | Responsabilidades principales | Evidencia |
|---|---|---|---|
| Sprint 1 |Nahir Nicolás Ñañez | Planificación y seguimiento de tareas | GitHub Projects / Issues |
| Sprint 2 |Nahir Nicolás Ñañez | Control de avances y registro de impedimentos | GitHub Projects / Issues |
| Sprint 3 |Cristian Vellio | Seguimiento del cumplimiento de objetivos | GitHub Projects / Issues |
| Sprint 4 |Santiago Bustos | Revisión de tareas y documentación del sprint | GitHub Projects / Issues |
| Sprint 5 |Franco Miranda | Planificación y seguimiento de tareas | GitHub Projects / Issues |
| Sprint 6 |Eric Heredia | Control de avances y registro de impedimentos | GitHub Projects / Issues |
| Sprint 7 |Franco Miranda | Seguimiento del cumplimiento de objetivos | GitHub Projects / Issues |
| Sprint 8 |Cristian vellio | Revisión de tareas y documentación del sprint | GitHub Projects / Issues |

La asignación del PM deberá actualizarse en cada sprint para garantizar la rotación del rol. Los integrantes responsables y las fechas correspondientes se completarán según los registros reales del equipo.\
### Logros, pendientes y problemas

Se documentaron alcance, objetivos, roles, la matriz inicial de diez riesgos, planes de mantenimiento, calidad e impacto ambiental. El repositorio contiene el desarrollo Angular/Django y Docker Compose; hay un plan de pruebas y una demo enlazada en el README. Esto no confirma por sí solo el despliegue en producción.

Las pruebas de rutinas revelaron diferencias entre las validaciones de interfaz y API: ejercicios duplicados, metas inválidas y edición tras completar. Los Issues #181, #182, #237 y #238 fueron corregidos y cerrados el 18/10/2026.

Siguen pendientes el smoke test integral, WebSocket de producción, corrección de sesión E2E, conciliación del backlog, pruebas de carga, imágenes/exportaciones y documentación final. #232 registra pruebas de accesibilidad aprobadas, pero su documentación sigue abierta. El plan de pruebas señala límites de recursos y de los servicios gratuitos para las pruebas de carga; los Issues no especifican otras causas particulares.

### Estado del registro de riesgos (5.1)

| Riesgo | Estado y tratamiento |
|---|---|
| R1 — Integración Angular–Django | Materializado: defectos #181, #182, #237 y #238 corregidos y cerrados; mantener pruebas de integración/regresión. |
| R2 — Autenticación y permisos | Materializado en E2E: #231 reproduce login HTTP 200 y solicitudes protegidas HTTP 401; corrección y retest pendientes. |
| R9 — Requisitos/WebSockets | Parcialmente materializado: WebSocket en producción (#223) sigue abierto y debe validarse. |
| R4 — Retrasos por disponibilidad | En seguimiento: la ampliación sumó cuatro sprints y quedan tareas de cierre; no se documentó una causa por demora. |
| R3, R5, R6, R8 y R10 | Sin incidente confirmado en los registros revisados. Existe Docker Compose; despliegue, respaldos y controles de seguridad no quedan verificados por ello. |
| R7 — Calidad del registro | Corregir: repite el riesgo de conflictos de ramas, pero su mitigación describe rendimiento/consultas ORM. |
| Nuevo — Trazabilidad del avance | Abierto: #224 solicita conciliar backlog, Issues e implementación; afecta la precisión de los porcentajes. |
| Nuevo — Capacidad de prueba y cierre | En seguimiento: recursos gratuitos limitan carga y el alcance ampliado agrega validaciones y documentación al cierre. |


## Plan de Mantenimiento de Software

### Plan de Mantenimiento N.º 1

**Riesgo: Retrasos en el desarrollo de funcionalidades**

#### 1. Objetivo

Reducir retrasos en la implementación de funcionalidades y asegurar el cumplimiento de los plazos definidos para cada sprint.

#### 2. Alcance

Incluye todas las actividades relacionadas con el desarrollo, seguimiento y control de historias de usuario y tareas técnicas del proyecto Bienestar Plus.

#### 3. Tipo de mantenimiento

- Preventivo.
#### 4. Procedimiento

- Registrar tareas en GitHub Projects.
- Asignar responsables y fechas límite.
- Realizar reuniones semanales de seguimiento.
- Detectar desvíos respecto al cronograma.
- Reasignar tareas cuando sea necesario.
- Actualizar la documentación del proyecto.
#### 5. Roles y responsabilidades

| Rol | Responsabilidad |
| --- |--- |
| Líder de proyecto |Supervisar el avance general |
| Desarrolladores |Cumplir tareas asignadas |
| Equipo completo |Participar en reuniones de seguimiento |

#### 6. Herramientas

- GitHub Projects
- GitHub Issues
- Google Meet
#### 7. Métricas (KPIs)

- Velocidad del sprint.
- Porcentaje de tareas completadas.
- Variación del cronograma.
- Tasa de éxito de la meta del sprint.
#### 8. Cronograma y presupuesto

- Revisión semanal.
- Seguimiento durante cada sprint.
- Presupuesto estimado: 15% del esfuerzo total del proyecto destinado a gestión y seguimiento.
#### 9. Estrategia de comunicación

Los avances y posibles retrasos serán comunicados durante las reuniones semanales y mediante actualizaciones en GitHub Projects.

#### 10. Revisión del plan

Al finalizar cada sprint se evaluará la efectividad del plan y se ajustarán las acciones necesarias.

### Plan de Mantenimiento N.º 2

**Riesgo: Problemas de integración entre frontend y backend**

#### 1. Objetivo

Garantizar la correcta comunicación entre los componentes frontend y backend de Bienestar Plus.

#### 2. Alcance

Comprende APIs, endpoints, validaciones, autenticación y flujo de datos entre Angular y Django.

#### 3. Tipo de mantenimiento

- Preventivo.
- Correctivo.
#### 4. Procedimiento

- Ejecutar pruebas de integración.
- Verificar contratos de API.
- Detectar errores de comunicación.
- Corregir incidencias.
- Realizar pruebas de regresión.
- Documentar cambios realizados.
#### 5. Roles y responsabilidades

| Rol | Responsabilidad |
| --- |--- |
| Backend Developer |Mantener APIs |
| Frontend Developer |Validar consumo de servicios |
| QA |Ejecutar pruebas |

#### 6. Herramientas

- Postman
- GitHub
- Swagger/OpenAPI
- Entorno de pruebas
#### 7. Métricas (KPIs)

- Número de defectos detectados.
- Tiempo medio de reparación (MTTR).
- Cobertura de pruebas.
- Porcentaje de detección de defectos.
#### 8. Cronograma y presupuesto

- Pruebas antes de cada entrega.
- Revisión de integración al finalizar cada sprint.
- Presupuesto estimado: 20% del esfuerzo total destinado a pruebas y correcciones.
#### 9. Estrategia de comunicación

Las incidencias serán registradas en GitHub Issues y notificadas al equipo mediante reuniones de seguimiento.

#### 10. Revisión del plan

Se revisará en cada sprint y después de cada despliegue importante.

### Plan de Mantenimiento N.º 3

**Riesgo: Pérdida o corrupción de datos**

#### 1. Objetivo

Garantizar la disponibilidad e integridad de la información almacenada en el sistema.

#### 2. Alcance

Incluye base de datos PostgreSQL, repositorios GitHub y archivos de configuración del proyecto.

#### 3. Tipo de mantenimiento

- Preventivo.
- Correctivo (recuperación ante incidentes).
#### 4. Procedimiento

- Realizar copias de seguridad automáticas.
- Verificar la integridad de los respaldos.
- Mantener control de versiones.
- Restaurar información cuando sea necesario.
- Documentar incidentes y acciones realizadas.
#### 5. Roles y responsabilidades

| Rol | Responsabilidad |
| --- |--- |
| Administrador de BD |Gestionar respaldos |
| Desarrolladores |Mantener control de versiones |
| Lider de proyecto |Supervisar recuperación |

#### 6. Herramientas

- PostgreSQL
- GitHub
- GitHub Actions (opcional)
- Almacenamiento de respaldos
#### 7. Métricas (KPIs)

- Cantidad de incidentes de pérdida de datos.
- Tiempo medio de recuperación (MTTR).
- Tiempo medio entre fallos (MTBF).
- Disponibilidad del sistema.
#### 8. Cronograma y presupuesto

- Backup diario.
- Verificación semanal de respaldos.
- Simulación de recuperación mensual.
- Presupuesto estimado: 10% del esfuerzo total destinado a seguridad y respaldo.
#### 9. Estrategia de comunicación

Los incidentes serán comunicados inmediatamente al equipo y registrados en el historial de mantenimiento.

#### 10. Revisión del plan

Revisión mensual y después de cualquier incidente relacionado con datos.

## Plan de Gestión de Calidad - Proyecto Bienestar Plus

El presente plan establece las políticas, estándares y procedimientos para asegurar que la aplicación web Bienestar Plus cumpla con las especificaciones técnicas y garantice una experiencia de usuario óptima en la autogestión de hábitos saludables.

### 1. Alcance y Objetivos de Calidad

El alcance cubre el ciclo de desarrollo de la plataforma web híbrida (Angular 20+ y Django REST Framework), su persistencia (PostgreSQL y MongoDB) y su infraestructura basada en contenedores Docker.

- Objetivos de Calidad:
- Cobertura de código: Alcanzar un mínimo de 80% de cobertura mediante pruebas unitarias en el backend (Django) y frontend (Angular).
- Rendimiento del sistema: Tiempo de respuesta del servidor inferior a 200ms para endpoints transaccionales y despliegue optimizado en producción (Vercel/Heroku).
- Disponibilidad: Asegurar un entorno tolerante a fallos con un índice de operatividad del 99.5% soportado por la arquitectura cliente-servidor.
- Criterios de Aceptabilidad: Las funcionalidades (Checklists de hábitos, Autenticación JWT y Dashboards visuales) se darán por válidas al satisfacer al 100% las historias de usuario del Product Backlog, sus respectivos Criterios de Aceptación y las pautas de accesibilidad WCAG.
### 2. Roles y Responsabilidades

Las funciones de calidad se distribuyen entre los integrantes del equipo del proyecto de la siguiente manera:

- Equipo de Desarrollo (Santiago Bustos, Eric Heredia, Franco Miranda, Nahir Ñañez): Responsables de escribir código limpio, aplicar refactorización eficiente y realizar pruebas unitarias automatizadas en sus componentes asignados.
- Aseguramiento de la Calidad / Tester (Santiago Bustos, Cristian Vellio): Encargados de diseñar los planes de prueba preventivos, validar la integración de APIs mediante Postman/Swagger y auditar el repositorio.
- Gestión y Documentación (Matías Bordón): Responsable de controlar la trazabilidad de los artefactos de gestión, registrar desvíos y velar por el cumplimiento documental.
- Scrum Master (Cristian Vellio): Facilita las ceremonias Scrum (Dailies, Retrospectivas) y remueve impedimentos que afecten la calidad en los sprints.
- Product Owners / Stakeholders (Ramiro Ceballes, Florencia García, Laura Zavia): Validan formalmente los entregables de cada sprint y proveen retroalimentación sobre los requerimientos.
### 3. Normas y Estándares de Calidad

- Metodología de Desarrollo: Enfoque ágil adaptado bajo el marco de trabajo Scrum, gestionando el flujo del desarrollo de tareas mediante GitHub Projects.
- Estándares Internacionales:
- ISO/IEC 25010: Adopción de este estándar industrial enfocado en garantizar las características de calidad de software: adecuación funcional, seguridad, eficiencia de desempeño, usabilidad y mantenibilidad.
- IEEE 830-1998: Guía utilizada para la confección y el control de cambios de la Especificación de Requisitos de Software (ERS).
- Convenciones de Código: Estándares de desarrollo limpio (PEP 8 para Python/Django y guías oficiales de estilo de Angular).
### 4. Actividades de Verificación y Validación

- Revisiones de Código (Code Reviews): Inspección de código cruzada mediante Pull Requests obligatorios en GitHub antes de fusionar cualquier rama a producción (main / develop). Ningún código se integra sin la aprobación de al menos otro desarrollador.
- Tipos de Pruebas:
- Pruebas Unitarias: Validación aislada de servicios de Angular y vistas de Django.
- Pruebas de Integración: Verificación de los contratos de API y el flujo de datos correcto entre Angular, DRF y las bases de datos PostgreSQL/MongoDB.
- Pruebas de Aceptación (UAT): Validaciones finales ejecutadas en la Demo funcional (Vercel) directamente vinculadas al feedback del Product Owner.
- Herramientas de Soporte: Gestión de incidencias a través de GitHub Issues, control de APIs con Postman/Swagger y control de versiones centralizado en GitHub.
### 5. Gestión de Riesgos y Configuración

- Matriz de Riesgos: El control de fallos sigue el procedimiento de mitigación preventiva y correctiva del proyecto:
- Retrasos en funcionalidades: Monitoreo estricto del Sprint Velocity mediante GitHub Projects.
- Problemas de integración Frontend-Backend: Pruebas de regresión automatizadas antes de cada fase de entrega intermedia.
- Pérdida de datos: Copias de seguridad automáticas de la base de datos de producción.
- Control de Versiones y Configuración: Uso estricto de Git (Gitflow) y despliegue automatizado por entornos mediante contenedores Docker. Las versiones se controlan bajo versionado semántico formal (ej: v1.0.0).
### 6. Métricas y KPIs

Para evaluar cuantitativamente el proceso de calidad, se realiza un seguimiento de los siguientes indicadores clave:

- Velocidad del Sprint: Relación entre los puntos de historia comprometidos y completados al cerrar cada sprint.
- Tasa de Detección de Defectos: Cantidad de bugs reportados por el equipo en GitHub Issues antes de salir a producción, priorizando el Tiempo Medio de Reparación (MTTR).
- Porcentaje de Cobertura de Pruebas: Mapeo de la cantidad de código fuente cubierto por scripts de testing ejecutados en el flujo de integración continua (CI).
## Evaluación de Impacto Ambiental (EIA) - Proyecto Bienestar Plus

### 1. Identificación y Matriz de Impactos Ambientales

Se tabulan los impactos identificados en las fases del ciclo de vida de la aplicación web:

| Fase del Proyecto | Aspecto Ambiental | Tipo de Impacto | Descripción del Impacto |
| --- |--- |--- |--- |
| Desarrollo |Consumo eléctrico de equipos de trabajo. |Negativo (Leve) |Demanda energética por el uso de PCs de los desarrolladores durante los sprints. |
| Alojamiento |Procesamiento en servidores Cloud. |Negativo (Moderado) |Huella de carbono derivada del consumo $24/7$ de los Data Centers (Vercel, Heroku, Supabase). |
| Operación |Eficiencia del código fuente (Angular/Django). |Negativo (Leve) |Consultas ORM redundantes o código ineficiente que eleva el uso de CPU y energía. |
| Operación |Digitalización de registros de salud. |Positivo (Alto) |Eliminación del uso de papel y tinta al reemplazar agendas físicas por checklists digitales. |
| Operación |Concientización y hábitos saludables. |Positivo (Alto) |Impacto social positivo en la salud y el bienestar de la comunidad de usuarios. |

### 2. Medidas de Mitigación y Propuestas de Acción

Para contrarrestar los impactos negativos, el equipo asume los siguientes compromisos técnicos basados en TI Verde:

#### A. Infraestructura Cloud Eficiente

- Proveedores Sustentables: Seleccionar regiones de servidores en la nube que operen con energía 100% renovable o compensación de carbono.
- Apagado de Entornos: Automatizar el pausado de contenedores Docker e instancias de prueba fuera del horario de desarrollo.
#### B. Optimización y Green Software

- Código de Bajo Consumo: Optimizar las consultas del ORM de Django para minimizar la transferencia de datos y ciclos de procesamiento en el servidor.
- Carga Perezosa (Lazy Loading): Implementar componentes standalone y desacoplados en Angular 20+ para reducir el esfuerzo del CPU y el consumo de batería en los dispositivos de los usuarios.
- Logs Acotados: Restringir la persistencia en MongoDB estrictamente a auditorías críticas para evitar escrituras concurrentes innecesarias.
#### C. Gestión Operativa Sostenible

- Cero Papel: Mantener la totalidad de la documentación (IEEE 830, diagramas, minutas) de forma 100% digital en GitHub y la Wiki del proyecto.
- Sincronización Virtual: Realizar las ceremonias Scrum de forma remota a través de Discord, eliminando la huella de carbono por traslados físicos del equipo.
Vínculo con la Calidad: Estas acciones se integran de manera transversal a la Definition of Done (DoD), alineándose con las métricas de eficiencia de desempeño y mantenibilidad de la norma ISO/IEC 25010.

### Aplicación de las 4R en el Proyecto

#### Reducir

Se busca disminuir el consumo de recursos físicos mediante la utilización de documentación digital, reuniones virtuales y herramientas colaborativas en línea. Esto reduce el uso de papel, tinta y otros insumos asociados a la documentación tradicional.

#### Reutilizar

El equipo reutiliza componentes de software, librerías, plantillas, fragmentos de código y recursos previamente desarrollados. Esta práctica permite optimizar el tiempo de desarrollo, reducir costos y evitar la duplicación innecesaria de esfuerzos.

#### Reciclar

Se promueve el reciclaje responsable de equipos electrónicos y periféricos tecnológicos cuando alcanzan el final de su vida útil. Además, se fomenta la correcta gestión de residuos electrónicos mediante centros de reciclaje especializados.

#### Recuperar

Se implementan mecanismos de respaldo y recuperación de información mediante copias de seguridad periódicas, control de versiones con GitHub y procedimientos de restauración de datos. Esto permite recuperar información crítica ante fallos, errores humanos o incidentes técnicos.

### Beneficios obtenidos

La aplicación de las 4R contribuye a disminuir el impacto ambiental asociado al desarrollo del proyecto, optimizar el uso de recursos tecnológicos y favorecer prácticas de trabajo más sostenibles. Asimismo, mejora la eficiencia operativa del equipo y fortalece la continuidad del servicio ante posibles incidentes.

### Decisiones de eficiencia energética y tecnologías limpias adoptadas

- Se utilizaron servicios cloud como Supabase, MongoDB Atlas y Vercel, evitando la necesidad de infraestructura física propia y optimizando el uso de recursos computacionales compartidos.
- Se eligieron tecnologías de código abierto (Angular, Django, PostgreSQL y Docker), reduciendo la necesidad de recursos adicionales y promoviendo un desarrollo sostenible.
- Al tratarse de una aplicación web, se minimiza el uso de papel para registros y seguimiento de hábitos, favoreciendo la digitalización de procesos.
- Se adoptó una arquitectura escalable y eficiente que permite utilizar únicamente los recursos necesarios según la demanda de usuarios.
- El proyecto sigue principios de Green IT mediante el aprovechamiento de servicios cloud y herramientas que optimizan el consumo de recursos tecnológicos.
Conclusión: En el desarrollo de BienestarPlus nosotros como equipo asumimos el compromiso de incorporar criterios de sustentabilidad acordes a un proyecto de software. Priorizamos el uso de tecnologías de código abierto y servicios cloud que permiten optimizar recursos computacionales y reducir la necesidad de infraestructura física propia. Asimismo, la aplicación contribuye a la digitalización de procesos, disminuyendo el uso de papel mediante el registro y seguimiento electrónico de hábitos saludables.

Siguiendo los principios de Green IT, se buscó desarrollar una solución tecnológica eficiente, escalable y accesible, considerando no sólo los aspectos funcionales del sistema, sino también su impacto ambiental. Estas decisiones reflejan una visión responsable de la tecnología, entendiendo que incluso los proyectos digitales pueden contribuir al cuidado del ambiente mediante el uso racional de recursos y buenas prácticas de desarrollo.

De esta manera, Bienestar Plus no solo promueve el bienestar de sus usuarios, sino que también demuestra nuestro compromiso con la sostenibilidad y la innovación responsable, alineando el desarrollo tecnológico con valores de eficiencia, conciencia ambiental y mejora continua.


## Fuentes de consulta

- [Plan ABP de Gestión de Proyectos](https://docs.google.com/document/d/1JnZYaC5nRS_UOlN7GjmaRN3gGpddU5b1-6j1B8-B8h0/edit)
- [Evidencia 2 Fullstack: planificación y matriz de riesgos](https://docs.google.com/document/d/1_-_R-OvvZfhkUPdjb2gQug1fePMpX3zrxZ2OrDVhu7A/edit)
- [Evidencia 3 Gestión de Proyectos](https://docs.google.com/document/d/1KEzfydTP4S0ukPv26PGXbTHEGAIIPOhbZ-bEQhL6nWs/edit)
- [Plan de Pruebas](https://docs.google.com/document/d/1xj7_pO0-FnhwtFxi4KZ3EMzKpKxoU8QNk60OIZM3Hyo/edit)
- [Issues del repositorio](https://github.com/ISPC-Soluciones/Bienestar-Plus/issues)
