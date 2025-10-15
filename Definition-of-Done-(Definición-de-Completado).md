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

### 🧠 Lógica (TypeScript/Angular 20)
- [ ] Linter sin advertencias: Todo el código pasa por el linter (TSLint o ESLint) sin emitir errores ni advertencias.
- [ ] Gestión del estado: Los datos fluyen de forma unidireccional (de padre a hijo) y se utilizan servicios para la lógica de negocio y la gestión de datos compartidos entre componentes.
- [ ] Componentes Standalone: Las dependencias de cada componente <code>standalone</code> (como <code>CommonModule</code>, <code>RouterLink</code>, etc.) están explícitamente importadas en su archivo <code>.ts</code>.
- [ ] Inyección de dependencias: Se utiliza correctamente la inyección de dependencias para los servicios, asegurando que sean singletons cuando corresponda.
- [ ] Gestión de suscripciones: Se manejan correctamente las suscripciones a Observables, garantizando que se desuscriban para evitar fugas de memoria.
- [ ] Las funciones están correctamente comentadas.
- [ ] No se dejaron `console.log` innecesarios.
- [ ] El código no presenta vulnerabilidades básicas (ej. validaciones mínimas, manejo de errores).

### 🔐 Backend/API (Django/Django DRF)
- [ ] Modelos y Migraciones: Los modelos están correctamente definidos en <code>models.py</code> y las migraciones (<code>makemigrations</code>) han sido creadas y aplicadas (<code>migrate</code>) sin errores.
- [ ] Serialización de Datos: Los serializadores (<code>serializers.py</code>) están correctamente definidos para mapear modelos a representaciones JSON.
- [ ] API Responde Correctamente: La API responde con los códigos de estado HTTP correctos (<code>200 OK</code>, <code>201 Created</code>, <code>400 Bad Request</code>, <code>404 Not Found</code>, etc.).
- [ ] Validación de Entradas: Se implementó validación en los serializadores para asegurar que los datos recibidos son correctos.
- [ ] Seguridad: Se han implementado **validaciones básicas** de entrada y se han definido los niveles de permiso (si aplica el endpoint, ej. IsAuthenticated).
- [ ] Control de Errores: Se manejan los errores de forma adecuada, devolviendo mensajes claros en las respuestas de la API.
- [ ] Documentación: Si se ha añadido un nuevo endpoint, se ha documentado su uso en el Pull Request.

---

## 📌 ¿Dónde se aplica la DoD?

- Todas las tareas en el **Sprint Backlog**.
- Todos los **issues del Kanban**, independientemente de su tipo o prioridad.
- Cualquier **Pull Request** que pretenda integrarse a `develop` o `main`.

> ⚠️ Si una tarea no cumple todos los puntos de la DoD, **no puede marcarse como completada** y debe continuar en desarrollo.

---

## 🧪 Revisión de la DoD

Esta definición podrá revisarse y actualizarse en reuniones de **Retrospectiva** o al inicio de un nuevo Sprint.

---