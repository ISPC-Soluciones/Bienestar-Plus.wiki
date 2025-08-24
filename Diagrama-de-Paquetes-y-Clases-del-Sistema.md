<h2> 📦 Modularizacion <h2/>

<h3> 1. Módulo de Autenticación y Usuarios <h3/>

Este módulo es responsable de la gestión de usuarios y su acceso al sistema. Contiene las clases que definen las identidades y la lógica relacionada con el inicio de sesión y la seguridad.

**Clases y Responsabilidades**:

**Usuario**:
* Atributos: id, nombre, email, passwordHash, rol, fechaRegistro, activo.
* Métodos: iniciarSesion(), cerrarSesion(), verNotificacion(), verProgreso( ), agregarHabito(), marcarRecomendacionComoLeida().
* Responsabilidad: Es la entidad central que representa a una persona en el sistema. Almacena los datos personales, de seguridad y la relación con los demás módulos.

**Admin**:
* Atributos: (Hereda de Usuario).
* Métodos: publicarRecurso(), moderarContenido(), gestionarUsuarios().
* Responsabilidad: Es una subclase de Usuario con permisos especiales para la gestión de contenidos y la moderación del sistema.

**AuthService**:
* Responsabilidad: Maneja la lógica de negocio para el registro (RF-06)*, el inicio de sesión (RF-07) y la validación de credenciales (RF-08).

<div align="center">
    <img src="https://github.com/user-attachments/assets/8d488593-29be-491f-984b-c45095d0a81b" alt="Modulo Usuario" width="300" height="400">
</div>

<h3> 2. Módulo de Gestión de Contenido y Bienestar <h3/>

Este módulo se centra en las funcionalidades principales de la aplicación: el seguimiento de hábitos, la visualización del progreso y la administración de los recursos de bienestar.

**Clases y Responsabilidades**:

**PerfilSalud**:
* Atributos: id, pesoKg, alturaM, edad, genero, IMC, createdAt, updatedAt.
* Métodos: calcularIMC().
* Responsabilidad: Almacena los datos de salud del usuario, como peso y altura, y permite calcular métricas como el IMC.

**Habito**:
* Atributos: id, nombre, tipo, metaDiaria, frecuenciaSemanal, activo, createdAt, updatedAt.
* Métodos: editar(), activar(), desactivar().
* Responsabilidad: Representa un hábito (ejercicio, hidratación) que un usuario puede seguir.

**SeguimientoHabito**:
* Atributos: id, fecha, cumplido, valor, notas, createdAt.
* Métodos: registrarCumplimiento(), calcularPorcentajeCumplimiento().
* Responsabilidad: Es el registro diario del cumplimiento de un hábito. Es una parte fundamental del hábito y se asocia a él con una relación de composición.

**RecursoBienestar**:
* Atributos: id, titulo, url, tipo, tags, publicado, createdAt, updatedAt.
* Responsabilidad: Define un recurso educativo (video, artículo, podcast) que se ofrece a los usuarios.

**Recomendacion**:
* Atributos: id, origen, titulo, mensaje, prioridad, createdAt, leido.
* Métodos: generar(), aceptar(), descartar().
* Responsabilidad: Proporciona sugerencias personalizadas al usuario, generadas por el sistema o por un administrador.

<div align="center">
    <img src="https://github.com/user-attachments/assets/d53d15c1-e0d8-4c01-a281-2b8c77c78d13" alt="Modulo Bienestar" width="300" height="400">
</div>


<h3> 3. Módulo de Notificaciones <h3/>

Este módulo se encarga del envío y la gestión de todos los mensajes al usuario, desde recordatorios hasta avisos importantes.

**Clases y Responsabilidades**:

**Notificacion**:
* Atributos: id, mensaje, estado, programadaPara, enviada, leida.
* Métodos: enviar(), marcarComoLeida().
* Responsabilidad: Representa un mensaje programado o enviado al usuario, como un recordatorio diario (RF-11).

**NotificacionService**:
Responsabilidad: Contiene la lógica para la programación y el envío de notificaciones. También gestiona la activación y desactivación de las mismas por parte del usuario (RF-12).

<div align="center">
    <img src="https://github.com/user-attachments/assets/a86ea9f3-3c95-45be-bd9b-dd3af78b7529" alt="Modulo Notificaciones" width="300" height="400">
</div>

<h3> 4. Módulo de Visualización (Frontend)<h3/>

Este módulo se ocupa de la capa de presentación, es decir, de cómo se muestra la información al usuario. Contiene los componentes de Angular que representan las diferentes secciones de la aplicación.

**Componentes y Responsabilidades**:

**HomePageComponent**:
* Responsabilidad: Muestra la página de inicio o landing page (RF-01).

**PerfilComponent**:
* Responsabilidad: Gestiona la sección de perfil de usuario, mostrando la información personal y las funcionalidades CRUD (crear, leer, actualizar, eliminar) (RF-02).

**DashboardComponent**:
* Responsabilidad: Muestra gráficos, estadísticas y el progreso del usuario (RF-03, RF-05).

**QuienesSomosComponent**:
* Responsabilidad: Muestra la información institucional sobre la empresa o el equipo (RF-04).

**HabitosComponent**:
* Responsabilidad: Proporciona la interfaz para el registro diario de hábitos (RF-09, RF-10) y la visualización de los mismos.

<div align="center">
    <img src="https://github.com/user-attachments/assets/39dc9cbc-0f7d-4ec7-a58b-11421e3d15ce" alt="Modulo Visualizacion" width="500" height="200">
</div>


<h2> 📈 Diagrama de Módulos <h2/>

La decisión de diseñar Bienestar Plus con una arquitectura modular no fue una elección al azar, sino una estrategia deliberada. En el mundo del desarrollo de software, la forma en que estructuramos el código es tan importante como el código mismo. En esencia, la modularización es nuestra póliza de seguro contra la complejidad, un plan que nos permite construir una aplicación robusta, flexible y sostenible a largo plazo.
Imaginemos que cada módulo —Autenticación, Gestión de Contenido, Notificaciones, y Visualización— es un pilar independiente en la construcción de un edificio. Si en el futuro decidimos añadir una nueva funcionalidad, como un módulo de "Comunidad" o un sistema de mensajería, no tendremos que desarmar ni alterar los cimientos existentes. El nuevo pilar simplemente se conectará con los demás a través de interfaces definidas, permitiéndonos desarrollar, probar y desplegar nuevas características de forma ágil y segura. Esto nos da la libertad de evolucionar sin miedo a que un cambio en una parte del sistema cause un efecto dominó de errores en el resto.
A medida que el equipo crece, la modularización se vuelve indispensable. Un equipo de desarrolladores puede trabajar en el módulo de autenticación mientras otro se enfoca en el seguimiento de hábitos, sin pisar el código. Esta clara separación de responsabilidades no solo previene conflictos, sino que también acelera el desarrollo y simplifica la depuración. Si un usuario reporta que no le llegan las notificaciones, sabemos que el problema reside en el "cajón" de notificaciones, y no tendremos que revisar la lógica de autenticación o el diseño del perfil.

<div align="center">
    <img src="https://github.com/user-attachments/assets/b71e4c62-8d21-445e-b08e-ef68d902437a" alt="Diagrama de Modulos" width="800" height="700">
</div>
