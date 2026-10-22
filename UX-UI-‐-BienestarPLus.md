Esta sección documenta el diseño de la interfaz de **Bienestar Plus**: quiénes la usan, cómo se organiza, qué lenguaje visual sigue y cuánto se parece la aplicación implementada al diseño en Figma.

## 📌 Contenido

- [👤 User Persona](#-user-persona)
- [🗺️ Arquitectura de información y wireframes](#️-arquitectura-de-información-y-wireframes)
- [🎨 Guía de estilos](#-guía-de-estilos)
- [🧠 Psicología del color](#-psicología-del-color)
- [🧩 Kit de componentes](#-kit-de-componentes)
- [♿ Accesibilidad](#-accesibilidad)

---

## 👤 User Persona

Bienestar Plus tiene dos tipos de usuario según su rol (`estandar` y `admin`). Por eso hay una persona primaria, que registra hábitos, y una secundaria, que administra el contenido. Son **proto-personas**: se construyeron a partir del alcance funcional y hay que validarlas con 3 a 5 entrevistas.

<div align="center">
  <img src="https://github.com/user-attachments/assets/d2a024b8-ebfb-4c00-9bd3-c276b8c0fad8" alt="User Persona primaria: Lucía Gómez" width="900">
</div>

<div align="center">
  <img src="https://github.com/user-attachments/assets/bfef48a5-011b-4656-99e5-9822c0b5a697" alt="User Persona secundaria: Martín Ruiz" width="900">
</div>


| Persona | Decisiones de diseño que justifica |
| --- | --- |
| Lucía (usuaria) | Botón "Agregar" que cambia a "Agregado"; imagen de cada ejercicio; barra de progreso del día en el Perfil; mensajes de error que dicen qué corregir; exportación de sus datos |
| Martín (administrador) | Tabla de ejercicios con miniatura; validación de formato y tamaño de imagen; panel con totales de usuarios y rutinas |

---

## 🗺️ Arquitectura de información y wireframes

La aplicación organiza el contenido por rol: lo público informa y capta, el área del usuario registra hábitos y el área admin mantiene el catálogo. El login deriva a una u otra área según el rol.

<div align="center">
  <img src="https://github.com/user-attachments/assets/1bb11a10-9eb5-4482-8ed7-54794b9152d3" alt="Mapa del sitio de Bienestar Plus" width="800">
</div>

### Flujos principales

1. **Registro:** Inicio → Registrate → formulario → modal de bienvenida con recomendación → Perfil.
2. **Armar la rutina:** Login → Perfil → Hábitos → Agregar ejercicio → editar meta → marcar completado.
3. **Ver progreso:** Perfil → resumen de rendimiento → rutina de hoy → Exportar mis datos.
4. **Administrar catálogo:** Login admin → Dashboard → Ejercicios → Nuevo ejercicio → subir imagen.

---

### 🖼️ Diseño en Figma

`BienestarPlus-Wireframes` tiene 15 frames en **alta fidelidad**: guía de estilos, logos, navbar, Inicio, Nosotros, Login, Registro con su modal, Perfil con su modal, dos pestañas de Hábitos, Notificaciones, Dashboard y Gestión de ejercicios. Estas son las vistas principales: [`BienestarPlus-Wireframes`](https://www.figma.com/design/GniH0MrmOe4miWUOqyw5gi/BienestarPlus-Wireframes?node-id=2059-70&p=f)

| Frame de Figma | Pantalla implementada | Estado |
| --- | --- | --- |
| Guía de estilos | `styles.css` | Implementada |
| Navbar | `shared/navbar` | Implementada, con un ítem más (Recursos) |
| Inicio | `/home` | Implementada con cambios |
| Nosotros | `/nosotros` | Implementada |
| Iniciar sesión | `/login` | Implementada con agregados |
| Registro y modal de bienvenida | `/registro` | Implementada |
| Perfil y modal de edición | `/perfil/:id` | Implementada con cambios |
| Hábitos (Ejercicio y otra pestaña) | `/habitos` | Implementada con cambios |
| Notificaciones | `modal-notificaciones` | Implementada |
| Admin: Dashboard | `/admin/dashboard` | Implementada |
| Admin: Gestión de ejercicios | `/admin/ejercicios` | Implementada con agregados |

---

## 🎨 Guía de estilos

Los colores están definidos como variables CSS en `frontend/src/styles.css`. Cada color de marca tiene una versión clara, para fondos y acentos, y una versión oscura (`-texto`), para texto legible.

<div align="center">
  <img src="https://github.com/user-attachments/assets/2a747c81-9416-4c1f-a39a-d9fc70324a50" alt="Paleta de colores de Bienestar Plus" width="900">
</div>

| Token CSS | Hex | Uso | Contraste |
| --- | --- | --- | --- |
| `--primario` | `#7FFFD4` | Botón primario, acentos, barra de progreso | Texto `#333B3E` sobre él: 9,35:1 |
| `--primario-texto` | `#176B57` | Títulos en verde | Sobre `#F5F7F8`: 5,96:1 |
| `--secundario` | `#DFF5E1` | Hover, pestañas, fondos suaves | Solo fondo |
| `--ternario` | `#6EC1E4` | Bordes, foco, títulos sobre tarjeta oscura | Sobre `#333B3E`: 5,67:1 (no usar como texto sobre fondo claro) |
| `--ternario-texto` | `#17617F` | Texto celeste sobre fondo claro | Sobre `#F5F7F8`: 6,40:1 |
| `--cuaternario` | `#FF8A65` | Llamado a la acción secundario, eliminar | Texto `#333B3E` sobre él: 4,94:1 |
| `--cuaternario-texto` | `#9B351C` | Texto de énfasis | Sobre `#F5F7F8`: 6,69:1 |
| `--bg-fondo` | `#F5F7F8` | Fondo general | — |
| `--bg-y-fuentes` | `#333B3E` | Texto base y tarjetas oscuras | Sobre `#F5F7F8`: 10,64:1 |
| `--fav-cristian` | `#C7BCF2` | Acento lila | Decorativo |


**Gradiente de navbar y footer:** `linear-gradient(to right, #333B3E, #6EC1E4, #7FFFD4)`.


### 🔤 Tipografía

| Rol | Familia | Pesos | Tamaños |
| --- | --- | --- | --- |
| Títulos | **Nunito Sans** (`--fuente-titulo`) | 600, 700, 800 | 4rem (h1), 2.5rem, 2rem, 1.5rem |
| Texto, formularios y botones | **Montserrat** (`--fuente-base`) | 400, 600, 700 | 1rem (base), 0.9rem, 0.85rem |

**Escala propuesta:** 12 / 14 / 16 / 20 / 24 / 32 / 40 / 64 px, con altura de línea 1.6.

### 📐 Espaciado e iconografía

- **Espaciado:** escala base de 8 px (4 / 8 / 12 / 16 / 24 / 32 / 48). Los valores más usados en el código son 1rem, 2rem y 0.5rem.
- **Radios:** 8 px en botones e inputs, 16 px en tarjetas, 50 % en avatares.
- **Iconos:** Font Awesome 6.5.2, estilo sólido (`fa-solid`).

---

## 🧠 Psicología del color

La paleta se apoya en verdes y azules porque la app tiene que transmitir **salud, calma y confianza** a alguien que quiere cambiar hábitos sin sentirse presionado. El coral aporta la energía justa para invitar a actuar. Según Heller (2008), cada color carga significados que el usuario decodifica de forma automática. Según Albers (2013), un color nunca se percibe aislado, sino en relación con los que lo rodean.

| Color | Qué transmite | Decisión de diseño |
| --- | --- | --- |
| Aguamarina `#7FFFD4` | Frescura, salud, calma | Color de marca y de la acción principal: invita sin alarmar |
| Verde profundo `#176B57` | Equilibrio, estabilidad | Versión del verde con contraste suficiente para títulos |
| Verde menta `#DFF5E1` | Respiro, suavidad | Fondo de descanso visual y estado hover |
| Celeste `#6EC1E4` | Confianza, serenidad, agua | Refuerza la confianza en la app y conecta con la hidratación |
| Azul petróleo `#17617F` | Seguridad, tecnología | Texto celeste legible, como el nombre del usuario en los títulos |
| Coral `#FF8A65` | Energía, vitalidad | Llamado a la acción y eliminar: activa sin la alarma del rojo |
| Terracota `#9B351C` | Calidez, énfasis | Destaca palabras clave, como "BienestarPlus" |
| Gris niebla `#F5F7F8` | Limpieza, aire | Fondo en lugar de blanco puro: encandila menos |
| Grafito `#333B3E` | Sobriedad, legibilidad | Texto en lugar de negro puro: contraste alto y menos duro |
| Lila `#C7BCF2` | Calma, introspección | Acento reservado para lo emocional |

**Decisiones de relación entre colores (Albers):**

- **El coral se reserva para pocas cosas.** Sobre una base fría, el único color cálido llama la atención de inmediato. Si se usara en todos lados, perdería ese efecto.
- **El gradiente** va de grafito a celeste y aguamarina. Enmarca cada pantalla con los colores de marca y sugiere un paso de lo oscuro a lo claro, como el progreso que busca la persona.
- **Pares base y texto.** Los colores claros se usan como fondo y sus versiones oscuras como texto. Así se conserva el significado del color y se cumple el contraste WCAG.
- **El error usa un rojo óxido** y no un rojo puro: comunica atención sin agresividad, con un contraste de 7,3:1.
- **El color nunca es la única señal.** Un ejercicio completado también se tacha y cambia de ícono, y los errores llevan texto.

---

## 🧩 Kit de componentes

| Componente | Clase | Variantes y estados |
| --- | --- | --- |
| Botón primario | `.btn-custom--primario` | normal · hover (fondo `#DFF5E1` + brillo) · deshabilitado |
| Botón CTA o eliminar | `.btn-custom--rojo` | normal · hover `#FFB499` |
| Botón "Agregado" | `.btn-custom--gris` | deshabilitado |
| Botón de icono | `.btn__icono` + `.editar` / `.eliminar` / `.aceptar` / `.cancelar` | color por acción; escala en hover |
| Campo de formulario | `.formulario--label` + `.formulario--input` | normal · foco · inválido |
| Alerta | `.mensaje-rutina` | fondo `#FDECEA`, borde `#C0392B`, `role="alert"` |
| Tarjeta de ejercicio | `.card__habito` | con imagen · sin imagen (ilustración por defecto) |
| Pestañas | `.tab-button` | normal · hover · activa |
| Navegación | `shared/navbar` | sin sesión · usuario · admin · menú móvil |
| Modal | editar perfil, bienvenida, notificaciones | con fondo oscuro detrás |
| Barra de progreso | `.barra__progreso` | ancho según el porcentaje |

---

## 🧪 Prototipo de alta fidelidad

Los frames ya están en alta fidelidad. Para que funcionen como prototipo navegable, hay que conectarlos en el modo **Prototype** de Figma con el proceso completo "armar y cumplir la rutina del día":

1. Inicio → Iniciar sesión
2. Login → Perfil
3. Perfil → Hábitos
4. Agregar ejercicio → el botón pasa a "Agregado"
5. Editar meta → error con meta 0 → meta corregida
6. Marcar como completado → el ejercicio queda tachado
7. Volver a Perfil → barra de progreso actualizada → Exportar mis datos


---

## ♿ Accesibilidad

Auditoría realizada el 20/10/2026 con **Lighthouse 12.8** (5 pantallas públicas) y **axe-core 4.14** (14 pantallas), con las reglas WCAG 2.2 A y AA.

| Pantalla | Lighthouse |
| --- | --- |
| Inicio | 100 |
| Login | 100 |
| Registro | 100 |
| Nosotros | 95 |
| Recuperar contraseña | 94 |

**Nivel A, a corregir para cumplir el mínimo:** 20 casos en 4 pantallas.

| Pantalla | Criterio | Problema | Corrección |
| --- | --- | --- | --- |
| Admin Ejercicios | 4.1.2 | Los botones de editar y eliminar son solo un ícono, sin nombre (12 casos) | `aria-label="Editar Sentadillas"` |
| Admin Ejercicios | 1.3.1 | Los `<label>` no están asociados a su campo (3 casos) | `for` + `id` |
| Admin Usuarios | 4.1.2 | Los filtros `<select>` no tienen etiqueta (3 casos) | `aria-label="Filtrar por mes"` |
| Recursos | 1.3.1 | `role="tablist"` sin pestañas | Quitar el `role` |
| Recuperar contraseña | 2.5.3 | El `aria-label` del logo no coincide con su texto | `aria-label="BienestarPlus, ir al inicio"` |

**Contraste (AA):** los ejercicios completados en Perfil (2,01:1) y en Hábitos (3,38:1), los títulos de Nosotros (1,75:1), el botón "Enviar enlace" (2,31:1) y el error de formularios (4,00:1) no llegan a 4,5:1. Para cada caso, usar la versión `-texto` del color.

## [📋 Reporte de Accesibilidad](https://github.com/ISPC-Soluciones/Bienestar-Plus/wiki/Verificacion-y-Validacion)

