# ✅ Definition of Done (DoD) - Bienestar Plus

Esta Definition of Done representa los criterios mínimos que **toda tarea (issue)** debe cumplir para considerarse **"completada"** en el marco de trabajo de nuestro equipo de desarrollo Scrum. Aplica tanto a funcionalidades nuevas como a correcciones o mejoras.

## 🔧 Criterios Generales

- [ ] El código fue **desarrollado en una rama propia** partiendo de `develop`, siguiendo la convención `dev/nombre-tarea`.
- [ ] Se realizaron **commits claros y descriptivos**, y se creó un **Pull Request (PR)** hacia `develop`.
- [ ] El código fue testeado localmente (incluyendo pruebas manuales con **Postman/navegador**) y no presenta errores en consola.
- [ ] Se realizó una **revisión cruzada** (peer review) por otro integrante del equipo.
- [ ] Se integró a la rama `develop` sin conflictos.
- [ ] El cambio fue **documentado si aplica** (README, comentarios, changelog).
- [ ] La funcionalidad cumple con los **Criterios de Aceptación** definidos en el issue.
- [ ] El diseño es **responsivo** y se adapta correctamente a diferentes tamaños de pantalla (en tareas frontend).
- [ ] Se respetan las **normas de accesibilidad básicas** (etiquetas alt, contraste, navegación con teclado).
- [ ] Se cumplieron los **estándares de estilo del proyecto** (indentación, nombres semánticos, convenciones CSS/TS).
- [ ] Las imágenes y recursos usados están **optimizados y correctamente ubicados** en `/assets`.

## 📦 Consideraciones específicas por tipo de tarea

### 🖼️ Maquetado (HTML/CSS)
- [ ] Se logró fidelidad visual con la maqueta en Figma o diseño base.
- [ ] Se utilizaron clases reutilizables y estructura semántica clara.
- [ ] El CSS se mantuvo modular y limpio.
- [ ] Vistas: Mínimo 8 pantallas diferenciadas.

### 🧠 Lógica (TypeScript/Angular 20)
- [ ] Linter sin advertencias: Todo el código pasa por el linter (TSLint o ESLint) sin emitir errores ni advertencias.
- [ ] Gestión del estado: Los datos fluyen de forma unidireccional (de padre a hijo) y se utilizan servicios para la lógica de negocio y la gestión de datos compartidos entre componentes.
- [ ] Componentes Standalone: Las dependencias de cada componente <code>standalone</code> (como <code>CommonModule</code>, <code>RouterLink</code>, etc.) están explícitamente importadas en su archivo <code>.ts</code>.
- [ ] Inyección de dependencias: Se utiliza correctamente la inyección de dependencias para los servicios, asegurando que sean singletons cuando corresponda.
- [ ] Gestión de suscripciones: Se manejan correctamente las suscripciones a Observables, garantizando que se desuscriban para evitar fugas de memoria.
- [ ] Las funciones están correctamente comentadas.
- [ ] No se dejaron `console.log` innecesarios.
- [ ] El código no presenta vulnerabilidades básicas (ej. validaciones mínimas, manejo de errores).
- [ ] Funcionalidades de Lista: Si el listado supera los 10 registros, implementa paginación obligatoria y filtros activos.
- [ ] Búsqueda: Implementa búsqueda avanzada (combinación de criterios: texto + fecha + estado).

### 🔐 Backend/API/BBDD (Django/Django DRF/PostgreSQL/MongoDB)
- [ ] Modelos y Migraciones: Los modelos están correctamente definidos en <code>models.py</code> y las migraciones (<code>makemigrations</code>) han sido creadas y aplicadas (<code>migrate</code>) sin errores.
- [ ] Serialización de Datos: Los serializadores (<code>serializers.py</code>) están correctamente definidos para mapear modelos a representaciones JSON.
- [ ] API Responde Correctamente: La API responde con los códigos de estado HTTP correctos (<code>200 OK</code>, <code>201 Created</code>, <code>400 Bad Request</code>, <code>404 Not Found</code>, etc.).
- [ ] Autenticación: Integración funcional con OAuth/JWT. Las rutas protegidas validan correctamente el rol del usuario.
- [ ] Validación de Entradas: Se implementó validación en los serializadores para asegurar que los datos recibidos son correctos.
- [ ] Seguridad: Se han implementado **validaciones básicas** de entrada y se han definido los niveles de permiso (si aplica el endpoint, ej. IsAuthenticated).
- [ ] Control de Errores: Se manejan los errores de forma adecuada, devolviendo mensajes claros en las respuestas de la API.
- [ ] Documentación: Si se ha añadido un nuevo endpoint, se ha documentado su uso en el Pull Request.
- [ ] Estructura: Mínimo 10 endpoints funcionales documentados.
- [ ] Persistencia: Mínimo 6 modelos relacionales. Uso justificado de MongoDB para logs o contenido dinámico.
- [ ] Emails: Implementación de al menos 2 flujos transaccionales (ej. bienvenida/recupero de pass) vía SMTP.
- [ ] Tiempo Real: Implementación de WebSockets (Django Channels) para notificaciones.
- [ ] API Externa: Integración funcional con al menos un servicio de terceros (Maps, pagos, etc.).
- [ ] Exportación: Módulo operativo para exportar datos (CSV/PDF/Excel) respetando filtros de usuario.

### 🛡️ Seguridad y Protección de Datos (Criterios Transversales)
- [ ]  Protección contra inyecciones: Todas las consultas a bases de datos (SQL y NoSQL) utilizan parámetros parametrizados; queda estrictamente prohibida la concatenación de strings para construir queries.
- [ ] Gestión de Credenciales: Ninguna credencial, API Key, secreto de entorno o token de conexión está "hardcodeado" en el código fuente; todo se gestiona a través de variables de entorno (.env).
- [ ] Protección de Rutas (Frontend): Implementación efectiva de AuthGuards en Angular para restringir el acceso a rutas según el rol y el estado de autenticación del usuario.
- [ ] Validación de Permisos (Backend): Todos los endpoints protegidos cuentan con decoradores de permisos (ej. IsAuthenticated, IsAdminUser) verificando la propiedad del recurso (el usuario solo puede editar su propia información o la de sus subordinados, si aplica).
- [ ] CORS y Cabeceras de Seguridad: Configuración estricta de las políticas de CORS en el backend, limitando el acceso solo al origen permitido del frontend.
- [ ] Sanitización de Archivos: Toda carga de archivos (imágenes/documentos) incluye validación de tipo MIME, límite de tamaño y renombrado automático para evitar ataques de ejecución de código remoto.
- [ ] Protección ante XSS y CSRF: Implementación de las protecciones nativas que proveen Django (middleware CSRF) y Angular (sanitización automática de templates).
- [ ] Auditoría y Logs: Se registran eventos críticos de seguridad (login fallido, cambios de rol, acceso a recursos restringidos) en la base de datos NoSQL (MongoDB).

### 🐳 Infraestructura (DevOps)
- [ ] Contenerización: Todo el entorno (Frontend + Backend + BDs) es desplegable mediante docker compose up.

### ☁️ Despliegue y Entornos (Cloud)
- [ ] Despliegue Automático (CI/CD): Las ramas o PRs hacia develop/main generan correctamente su preview/build en Vercel sin errores en consola ni fallas de compilación.
- [ ] Variables de Entorno: Las credenciales y URLs de la API de producción están configuradas de forma segura en el panel de Vercel (sin secretos hardcodeados en el código cliente).

---
## 🧪 Calidad, Testing y Verificación y Validación — Revisión Sprint 4

A partir de los Sprint 3 y 4, la Definition of Done se amplía para incorporar formalmente las actividades de Verificación y Validación (V&V) del proyecto.

Además de los criterios generales y técnicos definidos anteriormente, una funcionalidad debe contar con evidencia de validación acorde con su alcance antes de considerarse completamente verificada.

### Criterios de Testing y V&V

- [ ] La funcionalidad está asociada a uno o más **Casos de Prueba (Test Cases)** documentados.
- [ ] Los casos de prueba se encuentran vinculados con sus **criterios de aceptación** e Historia de Usuario correspondiente.
- [ ] Se mantiene la trazabilidad:
      **Requisito → Caso de Uso → Historia de Usuario → Funcionalidad → Caso de Prueba**.
- [ ] Cuando existe automatización, se registra además:
      **Caso de Prueba → Test automatizado → Resultado → Evidencia → Bug/Hallazgo**.
- [ ] Los casos automatizables fueron clasificados según su **tipo de testing** y **capa de la pirámide de pruebas**.
- [ ] Las pruebas de backend aplicables se ejecutan mediante **Django/DRF** sobre una base PostgreSQL de testing.
- [ ] Los endpoints involucrados cuentan con pruebas positivas y negativas cuando corresponda.
- [ ] Los flujos críticos de interfaz que correspondan se validan mediante pruebas **E2E con Playwright**.
- [ ] Las pruebas E2E utilizan selectores resilientes, priorizando `data-testid`, roles ARIA y nombres accesibles.
- [ ] Las pruebas automatizadas integradas deben encontrarse en estado satisfactorio antes de considerar el test como `Done`.
- [ ] Todo resultado `FAIL` o `BLOCKED` debe quedar documentado con su evidencia y asociado a un Bug/Hallazgo cuando corresponda.
- [ ] Los defectos encontrados se registran mediante **Issues** y permanecen trazables hasta su corrección o tratamiento.
- [ ] Las pruebas generan o conservan evidencias reproducibles: reportes, logs, screenshots, videos o traces según corresponda.

### ♿ Accesibilidad

Para las funcionalidades frontend se incorporan criterios de accesibilidad basados en **WCAG 2.2 nivel AA**:

- [ ] Se realizan comprobaciones automáticas mediante **axe-core** en las vistas principales alcanzadas por las pruebas.
- [ ] Se utiliza **Lighthouse** como auditoría complementaria, con objetivo de accesibilidad igual o superior a 90.
- [ ] No deben existir violaciones `critical` o `serious` sin registrar.
- [ ] Las violaciones que no puedan resolverse durante el Sprint se documentan como Bugs/Hallazgos de accesibilidad.
- [ ] Se realizan comprobaciones manuales de navegación por teclado, foco visible, zoom/reflow, formularios, estructura semántica y lector de pantalla cuando correspondan.

### 📊 Evidencia y cobertura

- [ ] Las ejecuciones automatizadas conservan resultados verificables.
- [ ] El backend dispone de reporte de cobertura mediante `coverage.py`.
- [ ] Las pruebas de API automatizadas conservan los reportes generados por Newman.
- [ ] Las pruebas E2E conservan el reporte de Playwright y las evidencias necesarias ante fallos.
- [ ] Los resultados de accesibilidad quedan documentados en la Wiki de Testing/Verificación y Validación.

> **Nota:** un test que detecta correctamente un defecto cumple su función como mecanismo de V&V, pero la funcionalidad afectada no se considera validada por ese caso hasta que el defecto sea tratado y el resultado correspondiente permita su aceptación.
---

## 📌 ¿Dónde se aplica la DoD?

- Todas las tareas en el **Sprint Backlog**.
- Todos los **issues del Kanban**, independientemente de su tipo o prioridad.
- Cualquier **Pull Request** que pretenda integrarse a `develop` o `main`.

> ⚠️ Si una tarea no cumple todos los puntos de la DoD, **no puede marcarse como completada** y debe continuar en desarrollo.

---

## 🔄 Revisión y evolución de la DoD

La Definition of Done es un artefacto vivo del proyecto y puede revisarse durante las reuniones de Retrospectiva o al inicio de un nuevo Sprint.

### Evolución registrada

- **Definición inicial:** se establecieron criterios generales de desarrollo, revisión mediante Pull Request, criterios de aceptación, documentación, frontend, backend, seguridad e infraestructura.
- **Sprint 7:** se incorporó formalmente el proceso de Verificación y Validación mediante Plan de Pruebas, Casos de Prueba, ejecución, evidencias y gestión de Bugs.
- **Sprint 8:** se amplió la DoD incorporando automatización de pruebas, clasificación según la pirámide de testing, backend sobre PostgreSQL, API con Postman/Newman, E2E con Playwright, accesibilidad WCAG 2.2 AA y trazabilidad entre casos de prueba, tests automatizados, resultados y defectos.

Las futuras modificaciones deberán reflejar cambios reales acordados por el equipo y mantenerse consistentes con la documentación de Testing y la Matriz de Trazabilidad.

---