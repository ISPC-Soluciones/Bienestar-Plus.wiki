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

<br>
<br>
<h2> 🔁 Relaciones y Cardinalidad<h2/>

**Herencia**

- <code>Usuario</code> es la superclase de <code>Admin</code>. Esto modela la jerarquía donde <code>Admin</code> es un tipo especial de <code>Usuario</code>.

**Asociación**

- <code>Usuario</code> (1) ↔ <code>PerfilSalud</code> (1): Una relación uno a uno.

- <code>Usuario</code> (1) ↔ <code>Habito</code> (0..*): Un usuario puede tener cero o muchos hábitos.

- <code>Usuario</code> (1) ↔ <code>Notificacion</code> (0..*): Un usuario puede recibir múltiples notificaciones.

- <code>Usuario</code> (1) ↔ <code>Recomendacion</code> (0..*): Un usuario puede recibir múltiples recomendaciones.

- <code>Usuario</code> (1) ↔ <code>RecursoBienestar</code> (0..*): Un usuario puede acceder a múltiples recursos.

- <code>Admin</code> (1) ↔ <code>RecursoBienestar</code> (0..*): Un administrador puede gestionar varios recursos.

**Composicion**

- <code>Habito</code> (1) ↔ <code>SeguimientoHabito</code> (0..*): Si un <code>Habito</code> es eliminado, todos sus <code>Seguimientos</code> asociados también se eliminan.
<br>
<br>

<h2> 📐 Justificación Técnica <h2/>

- Las relaciones están diseñadas para permitir **fácil integración con bases de datos relacionales** (por ejemplo, usando claves foráneas).

- La clase `SeguimientoHabito` permite futuras visualizaciones estadísticas.

- La arquitectura admite crecimiento modular: se pueden integrar fácilmente módulos como comunidad, mensajería, o planes personalizados.
<br>
<br>

<h2 align="center"> 📈 Diagrama de Clases <h2/>

- Para visualizar el Diagrama en Draw.io, StarUML o Lucidchart haga click [aquí](https://docs.google.com/spreadsheets/d/1TpnUzdSN9ahVm-3kN5u4k39vle1eRuLk/edit?gid=1014978083#gid=1014978083) 
<br>
<div align="center">
<img src="https://github.com/user-attachments/assets/b1918139-e8d5-4359-ad66-a157f291980d" alt="Diagrama de Clases Bienestar Plus" width="800" height="500">
</div>
<br>

