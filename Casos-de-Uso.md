<h1 align="center">👤 Casos de Uso <h1/>
<br>
<br>
Diferentes casos de uso para los roles de Usuario Estándar y Administrador, en la app Bienestar Plus.
<br>
<br>
<h2 align:"center">🎯 #UC01: Iniciar Sesion<h2/>
<br>
<div align="center">
<img src="https://github.com/user-attachments/assets/9a594bd0-a81c-4191-884d-7bb466a76d24" alt="caso 1" width="600" height="300">
</div>
<br>
<br>

**Actores**:

- Usuario Estándar: Representa al usuario humano que interactúa con la aplicación para iniciar sesión.
- Aplicación Web - B+: En este contexto, la "Aplicación Web - B+" está actuando como el sistema con el que el usuario interactúa. Si bien a veces el sistema se representa solo con el límite, en esta oportunidad se lo incluye como un actor para ayudar a visualizar mejor sus interacciones.

**Proceso**:

El Usuario Estándar inicia el proceso de Iniciar Sesión en la Aplicación Web - B+. Como parte de este proceso (`<<include>>`), el sistema debe Validar credenciales.

Si las credenciales son válidas (`<<extend>>`), el sistema Da acceso al Perfil personal del usuario.

Si las credenciales son incorrectas (`<<extend>>`), el sistema activa el caso de uso Error de Inicio de sesión, informando al usuario del problema.
<br>
<br>
<h2 align:"center">🎯 #UC02: Visualización del Dashboard<h2/>
<br>
<div align="center">
<img src="https://github.com/user-attachments/assets/956611af-f485-4146-861a-db7f46ea0de8" alt="caso 2" width="600" height="300">
</div>
<br>
<br>
Actor principal:
<br>
El Usuario Estándar, que ya ha iniciado sesión y se encuentra en la aplicación, decide Acceder al Perfil. Una vez en su perfil, el usuario navega a la sección del Visualizar Dashboard de Progreso.
<br>
Para Visualizar Dashboard de Progreso, el sistema incluye (<< include >>), las funcionalidades de Mostrar Barras de Progreso y Mostrar Checklist Diaria, presentando así la información de seguimiento de hábitos al usuario.
<br>
<br>
<h2 align:"center">🎯 #UC03: Visualizar Estadística -Admin-<h2/>
<br>
<div align="center">
<img src="https://github.com/user-attachments/assets/187bf4db-400e-40dd-ac88-ed21bf95257e" alt="caso 3" width="700" height="400">
</div>
<br>
<br>
El proceso comienza cuando el Administrador intenta iniciar sesión. Como parte de este proceso (`<< include >>`), el sistema debe Validar sus Credenciales. Si las credenciales son correctas, el Administrador accede a la Sección de Administración.

Una vez en la sección de administración, el Administrador puede Visualizar Estadísticas. Esta acción, a su vez, incluye (`<<include>>`) la visualización de estadísticas específicas como el Mostrar Total de Usuarios y el Mostrar Usuarios Activos (y potencialmente otras estadísticas).

<br>
<br>