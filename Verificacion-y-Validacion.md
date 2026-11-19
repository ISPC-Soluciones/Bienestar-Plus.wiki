# 🧪 Verificación y Validación — Bienestar Plus — IEEE 829

Esta página centraliza la estrategia, documentación, ejecución y resultados del proceso de **Verificación y Validación (V&V)** aplicado al proyecto **Bienestar Plus**.

A partir del Sprint 3 se incorporó formalmente el rol de Testing/QA al ciclo de desarrollo. Durante el Sprint 4 el proceso evolucionó mediante la incorporación de pruebas automatizadas, evaluación de accesibilidad, reportes reproducibles y una ampliación de la trazabilidad entre requisitos, casos de prueba, resultados y defectos.

---
# 📚 Documentación de Testing

Los documentos iniciados durante el Sprint 3 se mantienen como artefactos vivos del proceso de Verificación y Validación y fueron utilizados y actualizados durante el Sprint 4.

## 📄 Plan de Pruebas

El Plan de Pruebas define el alcance, estrategia, tipos de pruebas, entorno de ejecución y criterios utilizados para verificar y validar Bienestar Plus.

**Documento:** [Plan de Pruebas](https://docs.google.com/document/d/1Hmdz2H-MS4j0QO9XEg4o_snRZdeFlL82/edit)

## 📊 Planilla de Casos de Prueba

La Planilla de Test Cases centraliza los casos de prueba diseñados a partir de los requerimientos y criterios de aceptación de las Historias de Usuario.

Durante Sprint 4 se amplió incorporando la clasificación por tipo de testing, capa de la pirámide, decisión de automatización, herramienta/ID del test automatizado, resultado, evidencia y Bug/Hallazgo asociado.

**Planilla:** [Casos de Prueba](https://docs.google.com/spreadsheets/d/12mF9O-vqIWV-2owjwIOOY1o8HYf1OIpQ/edit?usp=sharing&ouid=102335837298818203741&rtpof=true&sd=true)

## 📸 Evidencias de ejecución

Las evidencias obtenidas durante las ejecuciones se encuentran vinculadas desde la Planilla de Casos de Prueba y se complementan con los reportes automatizados almacenados en el repositorio.

Pueden incluir:

- capturas de pantalla;
- logs;
- reportes HTML/JUnit;
- videos;
- traces de Playwright;
- reportes de cobertura;
- reportes de accesibilidad.

**Evidencias:** consultar los enlaces incluidos en la Planilla de Casos de Prueba y los reportes del repositorio.

## 🐞 Bugs y Hallazgos

Los defectos encontrados durante V&V se registran mediante GitHub Issues y se relacionan, cuando corresponde, con sus casos de prueba y evidencias.

**Bugs reportados:** [GitHub Issues](https://github.com/ISPC-Soluciones/Bienestar-Plus/issues)

## 🔗 Documentación relacionada

- [Documento IEEE830](https://github.com/ISPC-Soluciones/Bienestar-Plus/wiki/documento-IEE830)
- [Product Backlog](https://docs.google.com/spreadsheets/d/1TpnUzdSN9ahVm-3kN5u4k39vle1eRuLk/edit?usp=sharing&ouid=102335837298818203741&rtpof=true&sd=true)
- [Casos de Prueba](https://docs.google.com/spreadsheets/d/12mF9O-vqIWV-2owjwIOOY1o8HYf1OIpQ/edit?usp=sharing&ouid=102335837298818203741&rtpof=true&sd=true)
- [Definition of Done](https://github.com/ISPC-Soluciones/Bienestar-Plus/wiki/Definition-of-Done-(Definici%C3%B3n-de-Completado))
- [Project Board / Kanban](https://github.com/orgs/ISPC-Soluciones/projects/2/views/1)


### Reportes de pruebas API — Newman

Como evidencia de las pruebas automatizadas de API realizadas con Postman/Newman, se encuentran disponibles los reportes de ejecución en el repositorio.

- 📁 **[Carpeta de reportes Newman](https://github.com/ISPC-Soluciones/Bienestar-Plus/tree/main/tests/api/reports)**
- 📊 **[Reporte HTML de Newman](https://github.com/ISPC-Soluciones/Bienestar-Plus/blob/main/tests/api/reports/newman-report.html)**

**Resultado de la ejecución:** 12 requests, 21 assertions y 0 fallos.

Los reportes permiten consultar los resultados de las solicitudes y las verificaciones realizadas durante las pruebas de API.

---
# 📋 Sprint 3 — Gestión Ágil del Testing

Durante el Sprint 3 se estableció la base del proceso de calidad del proyecto mediante:

- Elaboración del Plan de Pruebas.
- Diseño de Casos de Prueba (Test Cases).
- Ejecución manual de pruebas.
- Registro de evidencias.
- Reporte y seguimiento de Bugs mediante GitHub Issues.
- Incorporación de Testing/QA al flujo de trabajo del equipo.
- Vinculación de los casos de prueba con las Historias de Usuario y sus criterios de aceptación.

## Documentación

La documentación generada incluye:

- **Plan de Pruebas de Bienestar Plus**
- **Planilla de Test Cases**
- **Evidencias de ejecución**
- **Bugs registrados mediante GitHub Issues**
- **Matriz de Trazabilidad**

Estos documentos son considerados artefactos vivos y se actualizan a medida que evoluciona el producto.

---

# 🤖 Sprint 4 — Automatización, Accesibilidad y V&V

Durante el Sprint 4 se amplió el proceso iniciado en Sprint 3.

Los mismos Test Cases fueron clasificados según:

- Tipo de testing.
- Capa de la pirámide.
- Posibilidad de automatización.
- Justificación de la decisión.
- Herramienta utilizada.
- Identificador del test automatizado.
- Resultado de ejecución.
- Evidencia generada.
- Bug o hallazgo relacionado.

La automatización **no reemplaza las pruebas manuales ni exploratorias**, sino que complementa el proceso de V&V y facilita la ejecución repetitiva de regresiones.

---

# 🔺 Estrategia y pirámide de pruebas

La estrategia busca mantener una mayor cantidad de pruebas rápidas en las capas inferiores y reservar las pruebas E2E para los flujos críticos.

| Capa | Alcance en Bienestar Plus | Herramientas |
|---|---|---|
| Unidad / Integración | Modelos, serializers, vistas, permisos, autenticación y reglas de negocio | Django TestCase / DRF |
| API | Contrato HTTP, CRUD, seguridad y casos negativos | Postman + Newman |
| UI / E2E | Flujos críticos ejecutados desde el navegador | Playwright |
| Accesibilidad | WCAG, contraste, semántica, teclado y lector | axe-core + Lighthouse + revisión manual |

La automatización se priorizó cuando la prueba:

- es repetitiva;
- tiene un resultado determinista;
- representa una funcionalidad crítica;
- puede utilizarse como regresión;
- y el costo de automatizarla se justifica frente a su ejecución manual reiterada.

Las pruebas exploratorias, visuales o de usabilidad continúan realizándose manualmente cuando corresponde.

---

# 🐍 Backend — Django REST Framework + PostgreSQL

Las pruebas automatizadas de backend verifican el comportamiento de la aplicación desde el interior del sistema.

Se cubrieron, entre otros aspectos:

- autenticación y autorización;
- acceso a recursos protegidos;
- propiedad de recursos;
- creación, modificación y eliminación;
- validaciones de serializers;
- payloads inválidos;
- reglas de negocio;
- rutinas y hábitos;
- casos negativos.

## Resultado

**29 / 29 pruebas requeridas: PASS**

Las pruebas se ejecutaron utilizando una base **PostgreSQL de testing**, manteniendo el mismo motor utilizado por el proyecto.

También se generó un reporte mediante `coverage.py`.

**Cobertura aproximada del backend: 61 %.**

### Evidencias

Código de pruebas:

`backend/bienestar/tests/`

Reportes:

`tests/reports/`

---

# 🔌 API — Postman + Newman

La API REST también fue validada como **caja negra**, realizando solicitudes HTTP contra el backend.

Se implementó una colección Postman v2.1 con automatización mediante Newman.

Los escenarios incluyen:

- autenticación;
- endpoints protegidos;
- CRUD de ejercicios;
- CRUD de rutinas;
- propagación de IDs entre requests;
- validaciones negativas;
- rechazo de rutinas duplicadas;
- rechazo de metas no positivas;
- solicitudes sin sesión.

## Resultado final

| Métrica | Resultado |
|---|---:|
| Requests | 12 |
| Test scripts | 12 |
| Assertions | 21 |
| Failures | 0 |

**Resultado: PASS**

Se generaron reportes en formatos:

- HTML
- JUnit XML
- log de ejecución

### Evidencias

`tests/api/`

La colección y sus reportes permiten reproducir y verificar posteriormente la ejecución realizada.

---

# 🎭 E2E — Playwright

Las pruebas End-to-End ejercitan la aplicación desde la perspectiva del usuario, utilizando el frontend Angular, el backend y sus servicios asociados.

Se utilizó:

- **Playwright**
- **TypeScript**
- **Page Object Model (POM)**

Los flujos críticos considerados incluyen:

1. Login exitoso.
2. Login inválido y validaciones.
3. Gestión de hábitos/rutinas.
4. Descarga de rutina en PDF.

Se utilizaron Page Objects para encapsular la interacción con las diferentes pantallas y separar los selectores de la lógica de los tests.

### Evidencias

`e2e/`

Las ejecuciones conservan, según corresponda:

- reporte de Playwright;
- screenshots;
- videos;
- traces;
- información de error.

## Hallazgo durante el flujo de hábitos

Durante la ejecución E2E se detectó inicialmente una inconsistencia en la identificación de los ejercicios pertenecientes a una rutina.

El análisis permitió relacionar el comportamiento con la representación del campo `ejercicio` devuelto por el backend.

La corrección correspondiente fue implementada, pero durante el retest integral se identificó además un problema de persistencia de sesión: el login respondía correctamente, mientras solicitudes posteriores a endpoints protegidos devolvían HTTP `401`.

Por esta razón, el flujo integral quedó documentado como **FAIL/BLOCKED** y se conservaron sus evidencias.

Un test que detecta correctamente un defecto cumple su función dentro del proceso de V&V, aunque la funcionalidad afectada no puede considerarse validada por ese caso hasta que el defecto sea tratado.

---

# ♿ Accesibilidad — WCAG 2.2 AA

La evaluación de accesibilidad combinó pruebas automáticas y manuales.

## axe-core + Playwright

Se realizaron auditorías automáticas sobre vistas principales.

### Resultados

- Login: sin violaciones `critical` o `serious`.
- Registro: sin violaciones `critical` o `serious`.
- Hábitos: sin violaciones `critical` o `serious`.
- Home: se detectó un hallazgo de contraste de impacto `serious`.

## A11Y-01 — Contraste insuficiente

axe-core detectó un problema de contraste en el texto:

**BienestarPlus**

Valores observados:

- Foreground: `#FF8A65`
- Background: `#E9FEF5`
- Contraste obtenido: **2.19:1**
- Contraste requerido: **3:1**
- Impacto: `serious`
- Criterio relacionado: **WCAG 1.4.3 — Contrast (Minimum)**

El hallazgo se documentó para permitir su posterior corrección y retest.

---

# 🗼 Lighthouse

Se realizaron auditorías complementarias mediante Lighthouse.

Los resultados registrados durante las verificaciones alcanzaron:

**100 / 100 / 98**

Los reportes generados se conservaron como evidencia dentro del repositorio.

---

# ⌨️ Evaluación manual de accesibilidad

Las herramientas automáticas no detectan todos los problemas de accesibilidad, por lo que se complementaron con verificaciones manuales.

Se evaluaron:

- navegación mediante `Tab`;
- navegación inversa mediante `Shift + Tab`;
- foco visible;
- orden lógico del foco;
- interacción mediante teclado;
- zoom al 200 %;
- reflow del contenido;
- estructura y controles;
- lector de pantalla.

Se realizó además un recorrido mediante **Narrador de Windows** para comprobar que los controles pudieran ser identificados mediante tecnología asistiva.

---

# 🔗 Matriz de Trazabilidad

La trazabilidad permite relacionar cada funcionalidad desarrollada con su origen y con la evidencia utilizada para validarla.

## Trazabilidad del producto

Desde Sprint 3 la matriz contempla obligatoriamente:

**Requisito → Caso de Uso → Historia de Usuario → Funcionalidad → Caso de Prueba**

De esta forma cada Test Case puede rastrearse hasta el requisito que pretende verificar.

## Extensión de V&V — Sprint 4

Durante Sprint 4 se amplió la trazabilidad incorporando la ejecución de pruebas:

**Caso de Prueba → Test automatizado/manual → Resultado → Evidencia → Bug/Hallazgo**

Por lo tanto, la trazabilidad completa utilizada por el proyecto puede representarse como:

> **Requisito → Caso de Uso → Historia de Usuario → Funcionalidad → Caso de Prueba → Test → Resultado → Evidencia → Bug/Hallazgo**

## Ejemplos

| Caso de Prueba | Automatización | Resultado | Bug / Hallazgo |
|---|---|---|---|
| TC-AUTH-01 | AUT-E2E-02 / Playwright | PASS | — |
| TC-AUTH-02 | AUT-E2E-03 / Playwright | PASS | — |
| TC-AUTH-03 | AUT-E2E-03 / Playwright | PASS | — |
| TC-HAB-02 | Django / Newman | PASS | — |
| TC-HAB-03 | Django / Newman | PASS | — |
| TC-HAB-01 | AUT-E2E-04 / Playwright | FAIL / BLOCKED | BUG-HAB-01 + hallazgo de sesión |
| AXE-HOME | axe-core / Playwright | FAIL | A11Y-01 |

La matriz completa se mantiene en la **Planilla de Test Cases**, donde se registra la relación con los requisitos, casos de uso, historias y funcionalidades correspondientes.

---

# 🐞 Gestión de Bugs y Hallazgos

Los defectos identificados durante V&V se registran y gestionan mediante **GitHub Issues**.

Cada hallazgo debe contener, cuando corresponda:

- comportamiento esperado;
- comportamiento obtenido;
- pasos para reproducirlo;
- severidad;
- Test Case relacionado;
- evidencia;
- criterio WCAG en defectos de accesibilidad;
- estado de corrección/retest.

Esto permite mantener la relación:

> **Historia de Usuario → Caso de Prueba → Ejecución → Resultado → Bug**

---

# ✅ Definition of Done

La calidad del producto también se encuentra integrada a la **Definition of Done (DoD)** del equipo.

Durante el proyecto la DoD evolucionó desde criterios generales de desarrollo, revisión, aceptación y documentación hacia la incorporación formal de:

- casos de prueba;
- evidencias;
- automatización;
- regresión;
- accesibilidad;
- resultados;
- cobertura;
- gestión de defectos;
- trazabilidad.

La versión actual puede consultarse en:

[Definition of Done — Bienestar Plus](https://github.com/ISPC-Soluciones/Bienestar-Plus/wiki/Definition-of-Done-(Definici%C3%B3n-de-Completado))

La DoD es considerada un artefacto vivo y puede revisarse durante retrospectivas o al comienzo de nuevos Sprints.

---

# ▶️ Cómo reproducir las pruebas

## Backend

Desde la carpeta `backend`:

```bash
python manage.py test bienestar --settings=bienestar_plus_api.settings_test
```

Para ejecutar cobertura:

```bash
coverage run manage.py test bienestar --settings=bienestar_plus_api.settings_test
coverage report
coverage html
```

> La configuración de testing utiliza PostgreSQL. Las variables de entorno requeridas deben configurarse localmente y las credenciales no deben incorporarse al repositorio.

## API / Newman

Con el backend levantado, desde:

```text
tests/api/
```

instalar dependencias si corresponde:

```bash
npm install
```

y ejecutar:

```bash
npm test
```

Esto ejecuta la colección Postman y genera los reportes configurados de Newman.

## Playwright

Desde:

```text
e2e/
```

instalar dependencias:

```bash
npm install
npx playwright install
```

Ejecutar:

```bash
npx playwright test
```

Para consultar el último reporte:

```bash
npx playwright show-report
```

---

# 📂 Organización de las evidencias

La estructura principal utilizada es:

```text
backend/
└── bienestar/
    └── tests/
        └── pruebas automatizadas backend

tests/
├── api/
│   ├── colección Postman
│   └── reports/
│       ├── Newman HTML
│       └── Newman JUnit
│
└── reports/
    ├── backend
    ├── coverage
    └── Lighthouse

e2e/
├── accessibility/
├── flows/
├── pages/
├── playwright-report/
└── test-results/
```

Los archivos generados permiten conservar evidencia de las ejecuciones y facilitar posteriores regresiones.

---

# 👥 Participación del equipo

El proceso de V&V fue realizado de manera colaborativa por:

- Santiago Bustos
- Eric Heredia
- Franco Miranda
- Nahir Ñañez
- Cristian Vellio

La participación se evidencia mediante:

- historial de edición de documentos compartidos;
- commits;
- Pull Requests;
- ejecución y autoría de tests;
- Issues;
- hallazgos de accesibilidad;
- actualización de la matriz de trazabilidad.

Cada integrante participó en actividades relacionadas con testing, automatización, documentación o accesibilidad.

---

# 📊 Estado final de V&V — Sprint 4

| Área | Estado | Resultado |
|---|---|---|
| Backend DRF | ✅ Cumplido | 29/29 pruebas requeridas PASS |
| PostgreSQL testing | ✅ Cumplido | Ejecución sobre PostgreSQL |
| Coverage | ✅ Cumplido | ~61 % |
| Postman / Newman | ✅ Cumplido | 12 requests / 21 assertions / 0 failures |
| Playwright / POM | ⚠️ Cumplido con hallazgo | Flujos automatizados y evidencia conservada |
| axe-core | ⚠️ Cumplido con hallazgo | A11Y-01 detectado en Home |
| Lighthouse | ✅ Cumplido | 100 / 100 / 98 |
| Accesibilidad manual | ✅ Cumplido | Teclado, foco, zoom y lector verificados |
| Trazabilidad | ✅ Documentada | TC → Test → Resultado → Evidencia → Hallazgo |
| DoD | ✅ Actualizada | Incorporación de criterios de V&V |

---

# 📌 Conclusión

La incorporación progresiva de Verificación y Validación permitió que Bienestar Plus evolucionara desde un proceso basado principalmente en criterios de aceptación y pruebas manuales hacia una estrategia de calidad que combina:

- testing manual;
- pruebas automatizadas de backend;
- validación externa de API;
- pruebas E2E;
- accesibilidad automática y manual;
- cobertura;
- gestión de defectos;
- evidencias;
- y trazabilidad.

Los resultados `FAIL` y `BLOCKED` no se ocultan ni se consideran equivalentes a un `PASS`: se conservan como evidencia del proceso de V&V y permanecen asociados a sus correspondientes defectos o hallazgos.

La documentación, los Test Cases y las suites automatizadas se consideran **artefactos vivos**, por lo que deberán continuar evolucionando junto con el producto.

---

## 🔀 Integración Sprint 4

La infraestructura y evidencias de Verificación y Validación del Sprint 4 fueron integradas mediante:

[PR #236 — test: integrar verificación y validación del Sprint 4](https://github.com/ISPC-Soluciones/Bienestar-Plus/pull/236)
[ABP](https://docs.google.com/document/d/1Hmdz2H-MS4j0QO9XEg4o_snRZdeFlL82/edit)

---
## 📚 Documentos ABP

Haz clic en cada documento para acceder:

* [📕 Proyecto](https://docs.google.com/document/d/1Z70n5xHvCVGA6Q9KDERNf9KR_GF9m05E/edit?usp=sharing)
* [🖼️ Poster](https://drive.google.com/file/d/1MOChYKxOkFDNAvFJEdiNm0E1zcAv9HZS/view?usp=sharing)
* [📊 Presentación](https://drive.google.com/file/d/1tbqjSrcZwtga7njoyT5cZjXxL6PALWXo/view?usp=sharing)





