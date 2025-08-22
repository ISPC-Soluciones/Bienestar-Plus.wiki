# ✅ Definition of Done (DoD) - Bienestar Plus

Esta Definition of Done representa los criterios mínimos que **toda tarea (issue)** debe cumplir para considerarse **"completada"** en el marco de trabajo de nuestro equipo de desarrollo Scrum. Aplica tanto a funcionalidades nuevas como a correcciones o mejoras.

## 🔧 Criterios Generales

- [ ] El código fue **desarrollado en una rama propia** partiendo de `develop`, siguiendo la convención `dev/nombre-tarea`.
- [ ] Se realizaron **commits claros y descriptivos**, y se creó un **Pull Request (PR)** hacia `develop`.
- [ ] El código fue **testeado localmente** y **no presenta errores** en consola.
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

### 🧠 Lógica (JavaScript/TypeScript/Angular 20)
- [ ] Linter sin advertencias: Todo el código pasa por el linter (TSLint o ESLint) sin emitir errores ni advertencias.
- [ ] Gestión del estado: Los datos fluyen de forma unidireccional (de padre a hijo) y se utilizan servicios para la lógica de negocio y la gestión de datos compartidos entre componentes.
- [ ] Componentes Standalone: Las dependencias de cada componente <code>standalone</code> (como <code>CommonModule</code>, <code>RouterLink</code>, etc.) están explícitamente importadas en su archivo <code>.ts</code>.
- [ ] Inyección de dependencias: Se utiliza correctamente la inyección de dependencias para los servicios, asegurando que sean singletons cuando corresponda.
- [ ] Gestión de suscripciones: Se manejan correctamente las suscripciones a Observables, garantizando que se desuscriban para evitar fugas de memoria.
- [ ] Las funciones están correctamente comentadas.
- [ ] No se dejaron `console.log` innecesarios.
- [ ] El código no presenta vulnerabilidades básicas (ej. validaciones mínimas, manejo de errores).

### 🔐 Backend/API (cuando esté implementado)
- [ ] La API responde correctamente con los datos esperados.
- [ ] Se validan entradas/salidas y se maneja el control de errores.
- [ ] Se garantiza seguridad básica (auth, CORS, sanitización de inputs).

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