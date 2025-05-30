<h1 align="center"> 📈 Diagrama de Clases <h1/>

<h2> 📦 Módulos y Responsabilidades <h2/>

| Modulo | Descripcion |
|--------|-------------|
| Usuario | Entidad principal. Contiene datos personales y su rol dentro del sistema.|
| PerfilSalud | Almacena métricas de salud básicas del usuario. Permite calcular el IMC. |
| Habito | Representa un hábito saludable, como ejercicio o sueño. |
| SeguimientoHabito | Registro diario que indica si el hábito fue cumplido. |
| RecursoBienestar | Recursos recomendados como artículos, videos o podcasts. |
| Recomendacion | Generadas automáticamente o por profesionales para guiar al usuario. |
| Notificacion | Mensajes enviados a usuarios (recordatorios, recomendaciones, etc.). |
| Admin | Gestión de usuarios, recursos y control general del sistema. |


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

