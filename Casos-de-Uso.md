<h1 align="center">👤 Casos de Uso <h1/>
<br>
<br>
Diferentes casos de uso para el rol de Usuario Estándar en la app Bienestar Plus.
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