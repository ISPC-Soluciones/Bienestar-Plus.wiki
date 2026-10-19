### 📖 Manual de Uso

Bienestar Plus está diseñado con una interfaz intuitiva dividida en módulos principales. A continuación, se detalla el flujo de uso básico de la aplicación:

#### 1. Registro e Inicio de Sesión
* **Crear una cuenta:** Al ingresar por primera vez, puedes registrarte completando tus datos personales y tu **Perfil de Salud** (peso, altura, género y fecha de nacimiento). Esto le permite al sistema calcular tu IMC inicial y asignarte una recomendación de enfoque personalizada.
* **Autenticación:** Puedes iniciar sesión con tu correo y contraseña o utilizar el acceso rápido mediante Google OAuth.

#### 2. Panel Principal (Dashboard) y Hábitos Diarios
* **Checklist de Hábitos:** En el panel diario podrás visualizar y marcar tus hábitos cotidianos completados (como ejercicio, descanso, plan nutricional, etc.).
* **Control Cuantificable:** Algunos hábitos específicos, como las **Horas de sueño**, te pedirán ingresar un valor numérico (entre 0 y 24 horas) para evaluar automáticamente si alcanzaste la meta diaria recomendada.

#### 3. Gestión de Ejercicios y Rutinas
* **Registro de Actividad:** En la sección de ejercicios podrás registrar tus rutinas diarias seleccionando la actividad, la cantidad/meta y visualizando el estado de cumplimiento (Pendiente / Completado).
* **Descarga de Rutina en PDF:** Desde el módulo de rutinas, cuentas con un botón de exportación que genera y descarga automáticamente un reporte en formato PDF con el resumen de tus ejercicios diarios, aplicando la identidad visual y paleta de colores de la plataforma.

#### 4. Perfil y Ajustes de Salud
* **Actualización de Datos:** Puedes modificar en cualquier momento tu información personal, cambiar tu foto de perfil (la cual se almacena de forma segura mediante GridFS en MongoDB) o actualizar tus métricas de peso y altura para recalcular dinámicamente tu índice de masa corporal.