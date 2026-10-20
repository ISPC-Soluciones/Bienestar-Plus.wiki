# 📈 Métricas y Optimización del Proyecto.

Esta sección tiene como propósito centralizar la documentación, el monitoreo y el análisis del rendimiento de Bienestar Plus. Entendemos la optimización como un pilar fundamental para garantizar una experiencia de usuario fluida, una infraestructura eficiente y un mantenimiento sostenible a largo plazo.

El objetivo de este repositorio de métricas es doble:

1. Visibilidad: Establecer una "línea base" del estado actual del sistema, permitiendo identificar cuellos de botella en el frontend, latencias en la API o ineficiencias en las consultas a la base de datos.

2. Toma de Decisiones basada en Datos: Sustentar las decisiones técnicas (refactorizaciones, cambios de arquitectura, migraciones de servicios) con pruebas empíricas. Aquí no se realizan optimizaciones por intuición, sino basadas en el análisis de KPIs técnicos.

## Contexto de Evolución y Antecedentes del Proyecto

El desarrollo de Bienestar Plus comenzó originalmente en el año 2025 en el marco del espacio curricular Full Stack I, el cual abarcaba las materias de Arquitectura y Modelado de Software y Programación II, bajo la supervisión de los docentes Ivana Corso y Alejandro Mainero. <br> </br>

Durante el ciclo lectivo actual, y ante la propuesta de incorporar los nuevos requerimientos y el alcance ampliado correspondientes a Full Stack II, el equipo decidió enriquecer y escalar el proyecto preexistente. Esta decisión permitió implementar nuevas funcionalidades complejas (tales como estrategias de escalabilidad de aplicaciones, arquitecturas híbridas y despliegue contenerizado) que excedían el alcance inicial. <br> </br>

Al comienzo del corriente año, esta propuesta fue presentada a los docentes a cargo de Programación III e Interfaz de Usuario, quienes otorgaron su visto bueno para continuar y expandir el desarrollo sobre esta base consolidada. <br> </br>

Los Sprints correspondientes a Full Stack I van del 1 al 5, los correspondientes a Full Stack II van del 6 al 8.


## Area de Enfoque
Para mantener un orden sistemático, las métricas se agrupan en las siguientes categorías:

* Rendimiento Frontend: Tiempos de carga de componentes, peso de los bundles, y eficiencia del rendering bajo Angular 20+.
* Eficiencia de API: Tiempos de respuesta de los endpoints de Django, carga de los serializadores y optimización de las consultas (queries) a la base de datos (PostgreSQL/MongoDB).
* Estabilidad del Sistema: Monitoreo de errores, tiempos de actividad (uptime) y gestión eficiente de recursos en el entorno de contenedores (Docker).
* Calidad del Código: Métricas de complejidad ciclomática, cobertura de pruebas y deuda técnica acumulada.

Nota: Se espera que cualquier PR que incluya una "optimización significativa" venga acompañada de una actualización en esta sección, contrastando el estado "Antes" y "Después" de la mejora.