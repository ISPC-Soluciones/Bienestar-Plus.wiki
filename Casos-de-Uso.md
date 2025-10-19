<h1 align="center">👤 Casos de Uso <h1/>
<br>
<br>
El Flujo de Trabajo Funcional (o Circuito de Flujo de Negocio) es la secuencia específica y ordenada de tareas o actividades que se ejecutan dentro de un sistema para lograr un objetivo de negocio concreto y de alto valor. Es decir, que no describe una acción simple (como solo "iniciar sesión"), sino una cadena de interacciones, involucrando diferente tipo de actores/usuarios, que demuestran cómo se integran múltiples módulos de la aplicación; típicamente cruza fronteras entre diferentes componentes del sistema (Frontend, Backend, Base de Datos, Módulo de Autenticación, Módulo de Negocio, etc.).
En el contexto de desarrollo de software, define el "viaje" completo de un dato o una transacción, desde el inicio por un usuario hasta la finalización por el sistema o por otro actor.
<br>
<br>

<h2 align:"center">🎯 Gestión Completa del Ejercicio Diario<h2/>

Por ejemplo en nuestra app Bienestar Plus podemos demostrar parte del flujo de negocio en cuanto a la "Gestión Completa del Ejercicio Diario". Este flujo integra las acciones del Administrador (Creación de Contenido) con las acciones del Usuario Estándar (Consumo y Seguimiento del Progreso).
<br>
<br>

### Actores Involucrados

| ACTOR | ROL DEL SISTEMA         |
|---------------|-----------------|
| Administrador | Gestiona el catálogo de ejercicios. |
| Usuario Estándar | Consume contenido, registra hábitos y visualiza progreso. |
| Sistema (Backend/API) | Realiza cálculos de progreso, almacena datos y auténtica. |
<br>
<br>

<img width="700" height="350" alt="Flujo de negocio BienestarPlus" src="https://github.com/user-attachments/assets/d44dc1b3-fce5-4299-b334-86f2dbf8d30f" />
<br>
<br>

Este diagrama se enfoca en los casos de uso principales asociados a la gestión del ejercicio. La "Gestión Completa del Ejercicio Diario" es el circuito de negocio fundamental de Bienestar Plus. Explica cómo se crea el contenido (por el Administrador) y cómo ese contenido se consume y se utiliza para medir el progreso del usuario.
<br>
<br>

| ACTORES / MODULO | PASO | CASO DE USO (CU) | DESCRIPCIÓN |
|------------------|------|------------------|-------------|
| Administrador | 1. Creación del Contenido | CU01: Gestionar Catálogo de Ejercicios | El Administrador inicia sesión (CU02: Autenticarse) y utiliza el Dashboard Admin (Frontend) para acceder al módulo CRUD de ejercicios. Crea un nuevo ejercicio (ej., "Flexiones") definiendo sus atributos (nombre, tipo, descripción) y lo publica en el catálogo. Este dato se guarda en la base de datos (entidad Ejercicio). |
| Administrador, Usuario Estándar | 2. Acceso al Sistema| CU02: Autenticarse | El Usuario Estándar inicia sesión con sus credenciales y el Backend verifica la autenticación. Accede a su Dashboard personal. |
| Usuario Estándar | 3. Configuración del Hábito | CU03: Seleccionar Rutina/Hábito | El usuario navega a la sección de hábitos y selecciona ejercicios del catálogo provisto por el Admin (paso 1). Configura metas diarias o semanales (ej., "Hacer 10 Flexiones diarias"). Esta acción crea una entrada en la base de datos (entidad Habito) vinculando al usuario con el ejercicio y definiendo su meta. |
| Usuario Estándar | 4. Registro de la Acción Diaria | CU04: Registrar Cumplimiento Diario | Durante el día, el usuario realiza el ejercicio. Desde la interfaz, marca el ejercicio "Flexiones" como Completado. El Frontend envía la solicitud al Backend, el cual crea o actualiza un registro en la base de datos (entidad SeguimientoHabito) con la fecha actual y la marca cumplido=True. |
| Usuario Estándar | 5. Cálculo y Respuesta | CU04 / CU05 | Tras el registro (paso 4), el Backend recalcula automáticamente el progreso total del día (ej., si la meta era 10 y ahora completó 1, el progreso es 1/10). Envía este nuevo valor de progreso como parte de la respuesta a la solicitud del Frontend. |
| Usuario Estándar | 6. Feedback Visual | CU05: Visualizar Progreso Diario | El Frontend recibe el nuevo valor de progreso e actualiza en tiempo real la Barra de Progreso Diario (US:09) en el Dashboard. Esto motiva al usuario al mostrar el avance de su meta inmediatamente después de la acción. |
<br>
<br>

<h2 align:"center">🎯 CU01: Gestionar Catálogo de Ejercicios<h2/>
Este Caso de Uso define las funcionalidades que el Administrador utiliza para crear, mantener y publicar la lista de ejercicios disponibles que los usuarios estándar pueden seleccionar para sus rutinas.
<br>
<br>

| ATRIBUTO             | DETALLE              |
|----------------------|----------------------|
| ID                   | CU01                 |
| Nombre               | Gestionar Catálogo de Ejercicios |
| Actor Principal | Administrador |
| Actor Secundario | Sistema (Backend/BD) |
| Propósito | Permitir al Administrador mantener la base de datos de ejercicios actualizada y disponible para la selección de rutinas por parte de los usuarios. |
| Módulos Involucrados | Módulo de Autenticación, Módulo de Gestión de Contenido.|
<br>
<img width="529" height="300" alt="CU01" src="https://github.com/user-attachments/assets/bc633598-f9df-4575-be7c-3f7377176007" />
<br>
<br>

| Paso | Actor | Acción |
|------|-------|--------|
| 1    | Administrador | inicia sesión en el sistema (CU02). |
| 2    | Administrador | Navega a la sección del Dashboard de Administración (Gestión de Contenido). |
| 3    | Sistema | Presenta la interfaz de Gestión de Ejercicios (CRUD). |
| 4    | Administrador | Selecciona la acción a realizar: Crear, Editar, Eliminar o Ver un ejercicio. |
| 5    | Administrador | [Si es Crear] Ingresa el nombre, tipo (Cardio, Fuerza, etc.), descripción y la URL de la imagen. |
| 6    | Sistema  | Valida los datos ingresados y realiza la operación CRUD en la Base de Datos. |
| 7    | Sistema | [Si es Crear/Editar] Persiste la información en la tabla <code>Ejercicio</code>.| 
| 8    | Sistema | Notifica al Administrador si la operación fue exitosa o si hubo errores de validación. |
| 9    | Sistema | El ejercicio queda disponible para ser consultado por los usuarios estándar (a través del endpoint del catálogo). |

<br>
<br>
 
**Precondiciones**
* El Administrador debe estar autenticado en el sistema con el rol correcto.
* El modelo de datos (Ejercicio) debe estar correctamente migrado en la base de datos.

**Postcondiciones**
* El catálogo de ejercicios en la base de datos se encuentra actualizado con la nueva información.
* Si se creó un nuevo ejercicio, este está disponible para ser listado en la sección de Hábitos del usuario.

<br>
<br>

<h2 align:"center">🎯 CU02: Autenticarse<h2/>
Este Caso de Uso define el proceso de inicio de sesión (login), permitiendo que tanto el Usuario Estándar como el Administrador accedan al sistema con los permisos correspondientes.
<br>
<br>

| ATRIBUTO             | DETALLE              |
|----------------------|----------------------|
| ID                   | CU02                 |
| Nombre               | Autenticarse (Iniciar Sesión) |
| Actor Principal | Usuario Estándar, Administrador |
| Actor Secundario | Sistema (Backend/BD) |
| Propósito | Verificar la identidad de un actor para otorgarle acceso seguro a las funcionalidades del sistema según su rol. |
| Módulos Involucrados | Módulo de Autenticación y Usuarios. |
<br>
<img width="675" height="396" alt="CU02" src="https://github.com/user-attachments/assets/eb43470a-0992-4a8c-aacb-bb2fbd6b11d3" />

<br>
<br>

| Paso | Actor | Acción |
|------|-------|--------|
| 1    | Actor | Accede a la pantalla de inicio de sesión. |
| 2    | Actor | Ingresa sus credenciales (correo electrónico y contraseña). |
| 3    | Actor | Presiona el botón "Iniciar Sesión" (o similar). |
| 4    | Sistema | Envía una petición <code>POST</code> al endpoint de login del Backend con las credenciales. |
| 5    | Sistema | Valida las credenciales con la información de la Base de Datos (entidad <code>Usuario</code>). |
| 6    | Sistema | [Éxito] Genera un Token de Autenticación (JWT) -A IMPLEMENTARSE- y lo devuelve al Frontend junto con el rol del usuario. |
| 7    | Sistema | [Fallo] Devuelve un error <code>401 Unauthorized</code> o <code>400 Bad Request</code> con un mensaje de credenciales inválidas. | 
| 8    | Actor | [Éxito] El Frontend almacena el Token y redirecciona al usuario a su Dashboard o a la ruta protegida correspondiente a su rol (<code>/usuario/dashboard</code> o <code>/admin/dashboard</code>). |
| 9    | Actor | [Fallo] El Frontend muestra el mensaje de error de autenticación. |

<br>
<br>

**Precondiciones**

* El Actor debe tener una cuenta registrada previamente en el sistema.
* El endpoint de autenticación en el Backend debe estar activo.

**Postcondiciones**

* El Actor es autenticado y se le otorga un Token de Sesión.
* El Actor es redirigido a la interfaz de usuario adecuada para su rol.

<br>
<br>
<h2 align:"center">🎯 CU03: Seleccionar Rutina/Hábito<h2/>
Este Caso de Uso define el proceso mediante el cual el Usuario Estándar interactúa con el catálogo de ejercicios (creado por el Administrador) para construir y guardar su rutina de hábitos personalizados.
<br>
<br>

| ATRIBUTO             | DETALLE              |
|----------------------|----------------------|
| ID                   | CU03                 |
| Nombre               | Seleccionar Rutina/Hábito |
| Actor Principal | Usuario Estándar |
| Actor Secundario | Sistema (Backend/BD), CU01 (Gestionar Catálogo) |
| Propósito | Permitir al usuario crear y guardar su plan de seguimiento diario de hábitos, seleccionando ejercicios del catálogo y estableciendo metas personales. |
| Módulos Involucrados | Módulo de Gestión de Contenido y Bienestar. |

<br>
<img width="691" height="400" alt="CU03" src="https://github.com/user-attachments/assets/66465642-bf43-46fc-ae7d-bc0181ae08fb" />

<br>
<br>

| Paso | Actor | Acción |
|------|-------|--------|
| 1    | Usuario Estándar | Navega a la sección de Gestión de Hábitos o Selección de Rutina desde su Dashboard. |
| 2    | Sistema | El Frontend realiza una petición <code>GET</code> al Backend para obtener el Catálogo de Ejercicios disponibles (contenido provisto por el CU01) |
| 3    | Usuario Estándar | Visualiza la lista de ejercicios disponibles (con nombre, tipo e imagen de referencia). |
| 4    | Usuario Estándar | Selecciona uno o más ejercicios que desea incluir en su rutina diaria/semanal. |
| 5    | Usuario Estándar | Para cada ejercicio seleccionado, configura una Meta Personal (ej. 10 repeticiones, 5 litros de agua, etc..) |
| 6    | Usuario Estándar | Confirma y guarda su selección (botón "Guardar Rutina"). |
| 7    | Sistema | El Frontend envía una petición <code>POST</code> o <code>PUT</code> al endpoint de <code>Rutinas/Hábitos</code> del Backend con los IDs de los ejercicios seleccionados y sus respectivas metas. | 
| 8    | Sistema | El Backend crea o actualiza entradas en la Base de Datos (entidad <code>Habito</code>), vinculando al <code>Usuario</code> con los <code>Ejercicio</code> seleccionados y persistiendo la <code>Meta Diaria</code>. |
| 9    | Sistema | Envía confirmación de éxito al Frontend. |
| 10    | Usuario Estándar | El Frontend muestra un mensaje de confirmación, y el usuario es redirigido a su Dashboard o Perfil. |

<br>
<br>

**Precondiciones**

* El Usuario Estándar debe estar autenticado (CU02).
* Debe existir al menos un ejercicio disponible en el Catálogo (resultado del CU01).

**Postcondiciones**

* Se crea o actualiza la entidad <code>Habito</code> en la base de datos con los ejercicios y metas seleccionadas por el usuario.
* El usuario tiene una Rutina Activa lista para iniciar el seguimiento diario (CU04).

<br>
<br>
<h2 align:"center">🎯 CU04: Registrar Cumplimiento Diario<h2/>
Este Caso de Uso define la acción esencial de la aplicación: el registro diario del progreso en un hábito. Al completarse, impacta directamente la base de datos y desencadena la actualización del progreso del usuario.
<br>
<br>

| ATRIBUTO             | DETALLE              |
|----------------------|----------------------|
| ID                   | CU04                 |
| Nombre               | Registrar Cumplimiento Diario |
| Actor Principal | Usuario Estándar |
| Actor Secundario | Sistema (Backend/BD), CU05 (Visualizar Progreso) |
| Propósito | Registrar de forma persistente la finalización de un hábito o ejercicio en la rutina del usuario para un día específico. |
| Módulos Involucrados | Módulo de Gestión de Contenido y Bienestar (Seguimiento). |

<br>
<img width="777" height="330" alt="CU04" src="https://github.com/user-attachments/assets/0d20e1ec-0846-4f5d-bfaf-62e0a0b289d7" />

<br>
<br>

| Paso | Actor | Acción |
|------|-------|--------|
| 1    | Usuario Estándar | Accede a su Rutina Activa o Checklist Diario (desde Perfil o Dashboard). |
| 2    | Usuario Estándar | Realiza el hábito o ejercicio (ej., 30 minutos de cardio). |
| 3    | Usuario Estándar | Marca el elemento correspondiente en la interfaz como "Completado". |
| 4    | Sistema | El Frontend envía una petición <code>PATCH</code> (actualización) o <code>POST</code> al endpoint de <code>Seguimiento</code> del Backend, incluyendo el ID del hábito y la fecha actual. |
| 5    | Sistema | El Backend verifica la autenticación del usuario y la existencia del registro <code>SeguimientoHabito</code> para ese hábito y ese día. |
| 6    | Sistema | [Registro/Actualización] Crea o actualiza la entidad <code>SeguimientoHabito</code> en la Base de Datos, estableciendo el campo <code>cumplido = True.</code> |
| 7    | Sistema | [Inclusión] El Backend activa automáticamente el CU05: Visualizar Progreso Diario para recalcular el progreso total del día (ej., 2/5 a 3/5). | 
| 8    | Sistema | Devuelve una respuesta exitosa (<code>200 OK</code> o <code>201 Created</code>) con los datos del nuevo progreso calculado. |
| 9    | Usuario Estándar | El Frontend actualiza la lista y la Barra de Progreso Diario reflejando el cambio de forma inmediata. |

<br>
<br>

**Precondiciones**

* El Usuario Estándar debe estar autenticado (CU02).
* El usuario debe tener una Rutina Activa definida (CU03).
* Debe existir un registro de <code>SeguimientoHabito</code> para el día en curso o el sistema debe crearlo (TK70).

**Postcondiciones**

* El estado <code>cumplido</code> del hábito en la base de datos se establece como <code>True</code> para el día en curso.
* El progreso total del usuario para el día se actualiza y está listo para ser visualizado.

<br>
<br>
<h2 align:"center">🎯 CU05: Calcular y Enviar Progreso Diario<h2/>
Este Caso de Uso define la lógica interna del sistema responsable de calcular el avance del usuario hacia sus metas diarias de hábitos y empaquetar esa información para ser consumida por el frontend.
<br>
<br>

| ATRIBUTO             | DETALLE              |
|----------------------|----------------------|
| ID                   | CU05                 |
| Nombre               | Calcular y Enviar Progreso Diario |
| Actor Principal | Sistema (Backend) |
| Actor Secundario | Usuario Estándar (como solicitante), CU04 (Registro de Cumplimiento) |
| Propósito | Determinar el estado actual del cumplimiento de la rutina diaria del usuario y devolver métricas (<code>completados/total</code>) de forma eficiente. |
| Módulos Involucrados | Módulo de Gestión de Contenido y Bienestar (Progreso y Lógica Diaria). |

<br>
<img width="893" height="283" alt="CU05" src="https://github.com/user-attachments/assets/9699bea6-79c4-4fa6-b0be-1f51c96e53e4" />

<br>
<br>

| Paso | Actor | Acción |
|------|-------|--------|
| 1    | Sistema | Recibe la solicitud para calcular el progreso (activada por el CU04 o por una petición <code>GET</code> directa). |
| 2    | Sistema | [Meta Total] Consulta la Base de Datos para determinar el número total de hábitos en la rutina activa del <code>Usuario</code> para el día de hoy. |
| 3    | Sistema | [Completados] Consulta la Base de Datos para contar cuántos registros de <code>SeguimientoHabito</code> están marcados como <code>cumplido = True</code> para la misma fecha y el mismo <code>Usuario</code>. |
| 4    | Sistema | [Cálculo] Realiza el cálculo del progreso: $\text{Progreso} = \frac{\text{Completados}}{\text{Total}}$. |
| 5    | Sistema | Empaqueta los resultados en un objeto JSON con el formato: <code>{ "completados": N, "total": M }</code>. |
| 6    | Sistema | Envía el objeto JSON como respuesta al frontend (junto con el código <code>200 OK</code>). |
| 7    | Sistema | Finaliza el procesamiento de la lógica. | 

<br>
<br>

**Precondiciones**

* El usuario debe estar autenticado.
* El sistema debe poder consultar la rutina activa del usuario para establecer el Total de Hábitos (M).
* Los registros de <code>SeguimientoHabito</code> deben existir (o ser inicializados por la lógica de la TK70) para contar los Completados (N).

**Postcondiciones**

* El frontend recibe los datos necesarios para visualizar la barra de progreso (la métrica N/M).
* El estado de cumplimiento del día ha sido verificado y cuantificado.

<br>
<br>
<h2 align:"center">🎯 CU06: Visualizar Feedback de Progreso Diario<h2/>
Este Caso de Uso define la acción del Frontend de consumir los datos calculados por el Backend (CU05) y presentarlos de forma interactiva e inmediata al usuario. Es la capa de presentación que cierra el ciclo de seguimiento del día.
<br>
<br>

| ATRIBUTO             | DETALLE              |
|----------------------|----------------------|
| ID                   | CU06                 |
| Nombre               | Visualizar Feedback de Progreso Diario |
| Actor Principal | Usuario Estándar |
| Actor Secundario | Frontend (Módulo de Visualización) |
| Propósito | Mostrar el estado actual de cumplimiento de la rutina diaria (ej. Barra de Progreso N/M) y proveer motivación visual al usuario en tiempo real. |
| Módulos Involucrados | Módulo de Visualización (Frontend). |

<br>
<img width="843" height="282" alt="CU06" src="https://github.com/user-attachments/assets/3885f113-3242-4550-838f-027744c67e27" />

<br>
<br>

| Paso | Actor | Acción |
|------|-------|--------|
| 1    | Frontend | Recibe la respuesta exitosa del CU04: Registrar Cumplimiento Diario, la cual contiene los nuevos datos de progreso (generados por CU05). |
| 2    | Frontend | Extrae los valores <code>completados</code> (N) y <code>total</code> (M) del objeto JSON. |
| 3    | Frontend | Actualiza el estado local (<code>Signal<c/ode>/<code>Service</code>) de los datos del Dashboard. |
| 4    | Frontend | [Barra de Progreso] Renderiza la Barra de Progreso Diario (componente US:09) para mostrar el nuevo ratio (N/M). |
| 5    | Frontend | [Control de Estado] Si $N = M$ (progreso completado), aplica la clase CSS que cambia el color de la barra a verde brillante y, opcionalmente, muestra una animación de felicitación. |
| 6    | Frontend | Observa el cambio inmediato y el feedback visual en la interfaz. |
| 7    | Usuario Estándar | El componente espera la siguiente interacción del usuario. | 

<br>
<br>


**Precondiciones**

* El Usuario Estándar debe estar en la vista del Dashboard o Perfil.
* El Frontend debe haber recibido los datos de progreso actualizados del Backend (resultado del CU05).
* El componente de la barra de progreso (US:09) debe estar implementado.

**Postcondiciones**

* El Dashboard del usuario refleja las métricas de progreso actualizadas.
* El usuario recibe confirmación visual inmediata de la acción de registro.

<br>
<br>
<h2 align:"center">🎯 Flujo de Negocio Completo <h2/>
<br>
<br>
<img width="800" height="350" alt="Flujo de negocio _COMPLETO_  BienestarPlus" src="https://github.com/user-attachments/assets/cdb82b79-8864-4f6c-aae9-529f69c49cbd" />
