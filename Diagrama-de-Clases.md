<h1 align="center"> 📈 Diagrama de Clases <h1/>

<h2> 📦 Módulos y Responsabilidades <h2/>

| ModuloClase | Atributos | Métodos | Descripcion |
|-------------|-----------|---------|-------------|
| Usuario | id: UUID, nombre: string, email: string, passwordHash: string, rol: Rol, fechRegistro: DateTime, activo: Boolean | iniciarSesion(), cerrarSesion(), verNotificaciones(), verProgreso(), agregarHabito(), marcarRecomendacionComoLeida() |Entidad principal. Representa a una persona que usa la aplicación.|
| Admin | - | publicarRecurso(), moderarContenido(), gestionarUsuarios() | Subclase de <code>Usuario</code>. Posee permisos adicionales para gestionar el sistema. |
| PerfilSalud | id: UUID, pesoKg: Float, alturaM: Float, edad: Integer, genero?: String, createdAt: DateTime, updatedAt: DateTime, IMC: Float | calcularIMC() | Almacena métricas de salud básicas del usuario. Permite calcular el IMC. |
| Habito | id: UUID, nombre: string, tipo: TipoHabito, metaDiaria?: Float, frecuenciaSemanal: Integer, activo: Boolean, createdAt: DateTime, updatedAt: DateTime | editar(), activar(), desactivar() | Representa un hábito saludable que se puede seguir, su tipo y metas. |
| SeguimientoHabito | id: UUID, fecha: Date, cumplido: Boolean, valor: Float, notas: String, createdAt: DateTime | registrarCumplimiento(), calcularPorcentajeCumplimiento() | Un registro diario/fechado de un hábito y su cumplimiento. Se asocia a un solo hábito y a un usuario. |
| RecursoBienestar | id: UUID, titulo: string, url: string, tipo: TipoRecurso, tags: List<String>, publicado: Boolean, createdAt: DateTime, updatedAt: DateTime | - | Recursos recomendados como artículos, videos o podcasts. |
| Recomendacion | id: UUID, origen: String, titulo: String, mensaje: String, prioridad: Integer, createdAt: DateTime, leido: Boolean | generar(), aceptar(), descartar() | Sugerencias personalizadas para el usuario; automáticas o generadas por profesionales/admin. |
| Notificacion | id: UUID, mensaje: String, estado: Boolean, programadaPara: DateTime, enviada: DateTime, leida: DateTime | enviar(), marcarComoLeida() | Recordatorios y mensajes del sistema hacia el usuario. (recordatorios, recomendaciones, etc.). |


<h2> 🔁 Relaciones Clave <h2/>

- Usuario – PerfilSalud: relación 1:1. Cada usuario tiene su propio perfil de salud.

- Usuario – Habito – SeguimientoHabito: relación 1:N. Un usuario puede tener múltiples hábitos, cada uno con múltiples seguimientos.

- Usuario – Recomendacion / Notificacion / RecursoBienestar: un usuario puede recibir muchas recomendaciones, notificaciones y acceder a múltiples recursos.

- Admin – RecursoBienestar: los administradores pueden cargar o moderar los contenidos.

<h2> 📐 Justificación Técnica <h2/>

- El uso de **enum** para `Rol`, `TipoHabito` y `TipoRecurso` mejora la semántica y control del dominio.

- Las relaciones están diseñadas para permitir **fácil integración con bases de datos relacionales** (por ejemplo, usando claves foráneas).

- La clase `SeguimientoHabito` permite futuras visualizaciones estadísticas.

- La arquitectura admite crecimiento modular: se pueden integrar fácilmente módulos como comunidad, mensajería, o planes personalizados.

<h2 align="center"> 📈 Diagrama de Clases <h2/>

<br>
<div align="center">
<img src="https://github.com/user-attachments/assets/b11e8e29-14c0-418e-a860-ff58b9f45c46" alt="caso 3" width="800" height="500">
</div>
<br>

