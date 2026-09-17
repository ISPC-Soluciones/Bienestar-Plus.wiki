# Testing — Bienestar Plus

## Introducción

Esta sección centraliza la documentación correspondiente al proceso de
Verificación y Validación de Bienestar Plus.

El objetivo de las actividades de testing es verificar el cumplimiento de los
requerimientos funcionales y no funcionales del sistema, validar los criterios
de aceptación definidos en las Historias de Usuario y registrar los resultados
obtenidos durante la ejecución de las pruebas.

---

## Documentación de Testing

### Plan de Pruebas

El Plan de Pruebas define el alcance, la estrategia, los tipos de pruebas,
el entorno de ejecución y los criterios utilizados para verificar y validar
el funcionamiento de Bienestar Plus.

**Documento:** [Plan de Pruebas](https://docs.google.com/document/d/1oNK28OXsnhinks1ZcADVtE1ZYuuMeaLc/edit?usp=sharing&ouid=113527397650609564073&rtpof=true&sd=true)

---

### Casos de Prueba

Los casos de prueba fueron diseñados tomando como referencia los
requerimientos del sistema y los criterios de aceptación definidos en
las Historias de Usuario.

La planilla contiene, entre otros datos:

- Identificador del caso de prueba.
- Módulo.
- Descripción.
- Precondiciones.
- Datos de prueba.
- Pasos de ejecución.
- Resultado esperado.
- Resultado obtenido.
- Estado.
- Prioridad.
- Evidencia de ejecución.

**Planilla:** [Casos de Prueba](https://docs.google.com/spreadsheets/d/12mF9O-vqIWV-2owjwIOOY1o8HYf1OIpQ/edit?usp=sharing&ouid=102335837298818203741&rtpof=true&sd=true)

---

## Evidencias de ejecución

Las evidencias obtenidas durante la ejecución de los casos de prueba se
encuentran vinculadas desde la planilla correspondiente.

Las evidencias pueden incluir capturas de pantalla, registros, imágenes
y otros recursos que permitan comprobar el resultado de cada prueba.

**Evidencias:** consultar los enlaces incluidos en la Planilla de Casos de Prueba.

---

## Reporte y seguimiento de Bugs

Los defectos encontrados durante la ejecución de las pruebas son registrados
como Issues del repositorio del proyecto.

Cada reporte contiene información necesaria para reproducir y analizar
el defecto, incluyendo:

- Descripción del problema.
- Ambiente de prueba.
- Precondiciones.
- Pasos para reproducirlo.
- Resultado esperado.
- Resultado obtenido.
- Evidencia.
- Estado del defecto.

**Bugs reportados:** [GitHub Issues](https://github.com/orgs/ISPC-Soluciones/projects/2)

---

## Trazabilidad

Las pruebas se diseñan tomando como referencia los requerimientos definidos
en el documento IEEE830 y los criterios de aceptación de las Historias de
Usuario del Product Backlog.

La trazabilidad utilizada durante el proceso de testing sigue el esquema:

Requerimiento → Historia de Usuario → Caso de Prueba → Evidencia → Resultado

### Documentos relacionados

- [Documento IEEE830](https://github.com/ISPC-Soluciones/Bienestar-Plus/wiki/documento-IEE830)
- [Product Backlog](https://docs.google.com/spreadsheets/d/1TpnUzdSN9ahVm-3kN5u4k39vle1eRuLk/edit?usp=sharing&ouid=102335837298818203741&rtpof=true&sd=true)
- [Casos de Prueba](https://docs.google.com/spreadsheets/d/12mF9O-vqIWV-2owjwIOOY1o8HYf1OIpQ/edit?usp=sharing&ouid=102335837298818203741&rtpof=true&sd=true)

---

## Gestión de Testing

Las actividades de Verificación y Validación se gestionan mediante el
tablero Kanban del proyecto.

El flujo utilizado contempla los siguientes estados:

Product Backlog → En Progreso → Review → Completado

**Tablero Kanban:** [Project Board](https://github.com/orgs/ISPC-Soluciones/projects/2/views/1)

---

## Estado de las pruebas

Los resultados de ejecución se registran en la Planilla de Casos de Prueba
mediante los estados:

- Pass
- Fail
- Blocked

El detalle actualizado de cada ejecución y sus evidencias se encuentra
disponible en la planilla de testing.

---
