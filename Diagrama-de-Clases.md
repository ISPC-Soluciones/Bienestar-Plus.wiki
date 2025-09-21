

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

- Para visualizar el Diagrama en **Draw.io** haga click [aquí](https://drive.google.com/file/d/1QTMMkY7yzSxuk_2lNikI5JGKtqSYv_B2/view?usp=sharing) 
<br>
<div align="center">
<img src="https://github.com/user-attachments/assets/97402522-4a7a-43b0-8798-db95e1b35f2d" alt="Diagrama de Clases Bienestar Plus" width="800" height="500">
</div>
<br>

<br>
<br>

<h2 align="center"> 🤝 Acoplamiento y Cohesión <h2/>

<h3> 1. Análisis de Clases y Módulos </h3>

* Clase <code>Usuario</code>
  Representa a un usuario de la aplicación con atributos como <code>id, <code>nombre</code>, <code>email</code>, <code>passwordHash</code>, etc., y métodos relacionados con su autenticación y gestión de perfil.

* Clase <code>Habito</code>
  Representa un hábito saludable asociado al usuario. Contiene atributos como <code>nombre</code>, <code>tipo</code>, <code>frecuenciaSemanal</code>, <code>metaDiaria</code>, y métodos como <code>registrarProgreso()</code>.

* Clase <code>PerfilService</code>
  Servicio Angular encargado de comunicarse con la API para obtener y actualizar datos de perfil (<code>getPerfilById(), <code>updatePerfil()).



<h3> 2. Identificación de Cohesión </h3>

Recordemos que la cohesión es qué tan enfocada está una clase en una sola responsabilidad.

<code>Usuario</code> → Cohesión Funcional
 Todos sus atributos (<code>nombre</code>, <code>email</code>, <code>passwordHash</code>) y métodos (<code>autenticar()</code>, <code>actualizarPerfil()</code>) están relacionados con representar y gestionar al usuario.
 **Ejemplo**:<code>Usuario</code> no gestiona directamente hábitos ni progreso, solo su identidad → Alta cohesión funcional.


<code>Habito</code> → Cohesión Secuencial
 La clase gestiona información de un hábito (<code>nombre</code>, <code>tipo</code>, <code>metaDiaria</code>) y está muy relacionada con acciones como registrar o calcular progreso. Las operaciones dependen de los atributos definidos.
 **Ejemplo**: <code>registrarProgreso()</code> necesita <code>metaDiaria</code> y <code>frecuenciaSemanal</code>. Cohesión secuencial clara.


<code>PerfilService</code> → Cohesión Comunicacional
 Todos sus métodos (<code>getPerfilById()</code>, <code>updatePerfil()</code>) trabajan sobre la misma estructura de datos (el perfil del usuario) y dependen de comunicarse con la API.
 **Ejemplo**: tanto leer como actualizar perfil involucra la misma entidad → Cohesión comunicacional.



<h3> 3. Identificación de Acoplamiento </h3>

Recordemos que el acoplamiento mide la dependencia entre clases.

<code>Usuario</code> ↔ <code>PerfilService</code> → Acoplamiento de Datos
 <code>PerfilService</code> recibe un objeto <code>Usuario</code> para consultar o actualizar datos. Depende de la estructura del modelo <code>Usuario</code>.
 **Ejemplo**: <code>PerfilService.updatePerfil(usuario: Usuario)</code> está acoplado al modelo <code>Usuario</code>.


<code>Habito</code> ↔ <code>Usuario</code> → Acoplamiento de Control
 Los hábitos pertenecen a un usuario. El usuario gestiona la lista de hábitos, pero un hábito no tiene lógica sin un usuario asociado.
 **Ejemplo**: <code>Usuario.agregarHabito(habito: Habito)</code> → existe un acoplamiento “de contenido”.



<h3> 4. Propuesta de Mejora </h3>

**Problema Detectado**:

* <code>Usuario</code> podría terminar con responsabilidades extra (gestionar hábitos, progreso, perfil, etc.), lo que reduciría su cohesión.
Además, <code>PerfilService</code> depende directamente del modelo <code>Usuario</code>, aumentando el acoplamiento.


**Propuesta de Mejora**:

* Separar la lógica de hábitos en un HabitoService, evitando que <code>Usuario</code> tenga métodos de control directo.
* Usar interfaces (DTOs) entre <code>PerfilService</code> y <code>Usuario</code> para desacoplar la lógica interna del modelo de la API. Ejemplo: <code>PerfilDTO</code> en lugar de pasar la clase entera <code>Usuario</code>.


**Beneficio**:

* <code>Usuario</code> se mantiene con cohesión funcional (solo identidad y credenciales).
* Se reduce el acoplamiento entre <code>PerfilService</code> y <code>Usuario</code>, ya que <code>PerfilService</code> trabajaría sobre una interfaz de datos, no sobre toda la clase.

