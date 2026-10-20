
# Documentación de la API — Bienestar-Plus

## 1. Introducción

La API de Bienestar-Plus permite la comunicación entre el frontend y el backend de la aplicación. Proporciona endpoints para gestionar usuarios, autenticación, perfiles de salud, ejercicios, rutinas, progreso diario, notificaciones, recursos, noticias, estadísticas y planes nutricionales.

**Tecnologías:** Django y Django REST Framework.

**URL base local:** `http://localhost:8000/api/`

Los endpoints se expresan en relación con la URL base, salvo que se indique lo contrario.

## 2. Autenticación

El sistema contempla autenticación mediante sesión y autenticación con Google OAuth.

| Método HTTP | Endpoint | Descripción |
|---|---|---|
| GET | `/auth/me/` | Consulta los datos del usuario con sesión activa. |
| POST | `/auth/logout/` | Cierra la sesión del usuario. |
| GET | `/auth/google/` | Inicia el proceso de autenticación con Google. |
| GET | `/auth/google/callback/` | Procesa la respuesta de Google OAuth. |

### Consulta de sesión

**Endpoint:** `GET /api/auth/me/`

Permite consultar los datos del usuario asociado a la sesión actual. Responde `401 Unauthorized` si no existe una sesión activa o el usuario no se encuentra.

### Cierre de sesión

**Endpoint:** `POST /api/auth/logout/`

Finaliza la sesión actual y devuelve un mensaje de confirmación.

### Autenticación con Google

El proceso comienza en `GET /api/auth/google/` y continúa en `GET /api/auth/google/callback/`. El backend procesa la respuesta de Google, verifica la información del usuario y su correo electrónico, y gestiona el registro o acceso correspondiente. Finalmente, redirige al frontend según el resultado.

## 3. Registro e inicio de sesión

| Método HTTP | Endpoint | Descripción |
|---|---|---|
| POST | `/registro/` | Registra un usuario nuevo. |
| POST | `/login/` | Inicia sesión con correo electrónico y contraseña. |

### Registro de usuario

**Endpoint:** `POST /api/registro/`

Permite crear una cuenta y registrar los datos asociados al perfil de salud.

Ejemplo de solicitud:

```json
{
  "nombre": "Usuario de prueba",
  "email": "usuario@ejemplo.com",
  "password": "ClaveDeEjemplo123",
  "telefono": "123456789"
}
```

Los datos del perfil de salud pueden enviarse según la estructura admitida por el backend.

**Respuestas principales:**
- `201 Created`: usuario registrado correctamente.
- `400 Bad Request`: faltan datos obligatorios o el correo ya está registrado.

### Inicio de sesión

**Endpoint:** `POST /api/login/`

Ejemplo de solicitud:

```json
{
  "email": "usuario@ejemplo.com",
  "password": "ClaveDeEjemplo123"
}
```

**Respuestas principales:**
- `200 OK`: inicio de sesión correcto.
- `400 Bad Request`: faltan datos obligatorios.
- `401 Unauthorized`: las credenciales son incorrectas.

## 4. Gestión de usuarios

Los endpoints de usuarios se registran mediante un router de Django REST Framework.

| Método HTTP | Endpoint | Descripción |
|---|---|---|
| GET | `/usuarios/` | Obtiene la lista de usuarios. |
| POST | `/usuarios/` | Crea un usuario. |
| GET | `/usuarios/{id}/` | Consulta un usuario específico. |
| PUT | `/usuarios/{id}/` | Actualiza un usuario. |
| PATCH | `/usuarios/{id}/` | Actualiza parcialmente un usuario. |
| DELETE | `/usuarios/{id}/` | Elimina un usuario. |
| PATCH | `/usuarios/{id}/admin-editar/` | Ejecuta la acción personalizada de edición administrativa. |
| GET | `/usuarios/{id}/foto-perfil/` | Obtiene la foto de perfil. |
| POST | `/usuarios/{id}/foto-perfil/` | Carga o actualiza la foto de perfil. |

El parámetro `{id}` representa el identificador del usuario. La foto de perfil se gestiona mediante la funcionalidad de almacenamiento de imágenes implementada en el backend.

## 5. Perfil de salud

| Método HTTP | Endpoint | Descripción |
|---|---|---|
| GET | `/perfil-salud/{user_id}/` | Consulta el perfil de salud de un usuario. |
| PUT | `/perfil-salud/{user_id}/` | Actualiza el perfil de salud. |
| PATCH | `/perfil-salud/{user_id}/` | Actualiza parcialmente el perfil de salud. |

El parámetro `{user_id}` corresponde al identificador del usuario. Esta funcionalidad permite consultar y actualizar la información de salud asociada a una cuenta.

## 6. Ejercicios

| Método HTTP | Endpoint | Descripción |
|---|---|---|
| GET | `/ejercicios/` | Lista los ejercicios disponibles. |
| POST | `/ejercicios/` | Crea un ejercicio. |
| GET | `/ejercicios/{id}/` | Consulta un ejercicio específico. |
| PUT | `/ejercicios/{id}/` | Actualiza un ejercicio. |
| PATCH | `/ejercicios/{id}/` | Actualiza parcialmente un ejercicio. |
| DELETE | `/ejercicios/{id}/` | Elimina un ejercicio. |

Las operaciones de creación y actualización pueden generar notificaciones según la lógica definida en el backend.

## 7. Rutinas de ejercicio

| Método HTTP | Endpoint | Descripción |
|---|---|---|
| GET | `/rutinas-ejercicio/` | Lista las rutinas registradas. |
| POST | `/rutinas-ejercicio/` | Registra una rutina de ejercicio. |
| GET | `/rutinas-ejercicio/{id}/` | Consulta una rutina específica. |
| PUT | `/rutinas-ejercicio/{id}/` | Actualiza una rutina. |
| PATCH | `/rutinas-ejercicio/{id}/` | Actualiza parcialmente una rutina. |
| DELETE | `/rutinas-ejercicio/{id}/` | Elimina una rutina. |
| GET | `/rutinas-ejercicio/descargar-pdf/` | Descarga un PDF de las rutinas de un usuario para una fecha determinada. |

### Filtros y descarga de PDF

El listado permite filtrar por `usuario_id`.

Ejemplo:

`GET /api/rutinas-ejercicio/?usuario_id=54`

Para descargar un PDF:

`GET /api/rutinas-ejercicio/descargar-pdf/?usuario_id=54&fecha=2026-09-21`

Parámetros:
- `usuario_id`: identificador del usuario.
- `fecha`: fecha de consulta en formato `AAAA-MM-DD`.

**Respuestas de error de la descarga:**
- `400 Bad Request`: falta el identificador del usuario.
- `404 Not Found`: no existen registros para la fecha solicitada.

Al registrar una rutina, el backend puede incrementar la cantidad de una rutina existente cuando coinciden el ejercicio, el usuario y la fecha.

## 8. Progreso diario

| Método HTTP | Endpoint | Descripción |
|---|---|---|
| GET | `/progreso/` | Consulta el progreso diario de un usuario. |
| PATCH | `/progreso/{id}/` | Actualiza un registro de progreso. |

### Consulta del progreso

**Endpoint:** `GET /api/progreso/?usuario_id=54`

El parámetro `usuario_id` es obligatorio.

**Respuestas de error:**
- `400 Bad Request`: falta el identificador del usuario.
- `404 Not Found`: no se encontró el usuario solicitado.

### Actualización del progreso

**Endpoint:** `PATCH /api/progreso/{id}/`

Permite actualizar datos de un registro de progreso diario, incluidos los hábitos y las horas de sueño, de acuerdo con las validaciones implementadas.

Las horas de sueño deben estar comprendidas entre `0` y `24`. Los registros históricos no pueden modificarse.

**Respuestas de error:**
- `400 Bad Request`: los datos son inválidos o no cumplen las validaciones.
- `404 Not Found`: no se encontró el registro solicitado.

## 9. Notificaciones

| Método HTTP | Endpoint | Descripción |
|---|---|---|
| GET | `/notificaciones/` | Lista las notificaciones. |
| POST | `/notificaciones/` | Crea una notificación. |
| GET | `/notificaciones/{id}/` | Consulta una notificación específica. |
| PUT | `/notificaciones/{id}/` | Actualiza una notificación. |
| PATCH | `/notificaciones/{id}/` | Actualiza parcialmente una notificación. |
| DELETE | `/notificaciones/{id}/` | Elimina una notificación. |

El listado permite filtrar las notificaciones mediante el parámetro `usuario_id`.

Ejemplo:

`GET /api/notificaciones/?usuario_id=54`

## 10. Recursos

| Método HTTP | Endpoint | Descripción |
|---|---|---|
| GET | `/recursos/` | Lista los recursos disponibles. |
| POST | `/recursos/` | Crea un recurso. |
| GET | `/recursos/{id}/` | Consulta un recurso específico. |
| PUT | `/recursos/{id}/` | Actualiza un recurso. |
| PATCH | `/recursos/{id}/` | Actualiza parcialmente un recurso. |
| DELETE | `/recursos/{id}/` | Elimina un recurso. |

El listado permite aplicar filtros por `tipo` y `usuario_id`.

Ejemplo:

`GET /api/recursos/?tipo=ejemplo&usuario_id=54`

El valor `ejemplo` es ilustrativo y debe reemplazarse por un tipo válido en la aplicación.

## 11. Noticias

| Método HTTP | Endpoint | Descripción |
|---|---|---|
| GET | `/noticias/` | Obtiene el contenido de noticias generado por el backend. |

Este endpoint permite al frontend consultar la información de noticias proporcionada por la aplicación.

## 12. Estadísticas

| Método HTTP | Endpoint | Descripción |
|---|---|---|
| GET | `/estadisticas/` | Obtiene estadísticas generales o asociadas a un usuario. |

La respuesta contempla indicadores como:
- Total de usuarios.
- Total de rutinas registradas.
- Progresos diarios completados.
- Ejercicios más populares.

La consulta admite el parámetro opcional `usuario_id`.

Ejemplo:

`GET /api/estadisticas/?usuario_id=54`

## 13. Recuperación de contraseña

| Método HTTP | Endpoint | Descripción |
|---|---|---|
| POST | `/password-reset/request/` | Solicita la recuperación de contraseña. |
| POST | `/password-reset/confirm/` | Confirma el proceso de recuperación de contraseña. |

Estas operaciones permiten iniciar y confirmar el proceso de recuperación de acceso a una cuenta. Los campos requeridos y las respuestas específicas dependen de la implementación de las vistas correspondientes.

## 14. Plan nutricional

| Endpoint | Descripción |
|---|---|
| `/plan-nutricional/` | Endpoint asociado a la gestión del plan nutricional. |

La ruta está registrada en Django. Los métodos HTTP admitidos y la estructura de los datos de entrada y salida deben verificarse en la implementación de `PlanNutricionalView`.

## 15. Códigos de estado HTTP

| Código | Significado |
|---|---|
| `200 OK` | La solicitud se procesó correctamente. |
| `201 Created` | El recurso se creó correctamente. |
| `400 Bad Request` | La solicitud contiene datos inválidos o faltan parámetros obligatorios. |
| `401 Unauthorized` | No existe una sesión válida o las credenciales son incorrectas. |
| `404 Not Found` | No se encontró el recurso solicitado. |

Los códigos de respuesta pueden variar según el endpoint y las condiciones de cada operación.

## 16. Consideraciones generales

- Los identificadores indicados como `{id}` y `{user_id}` deben reemplazarse por valores reales.
- Los filtros se envían como parámetros de consulta en la URL.
- Las operaciones de escritura utilizan los métodos HTTP correspondientes y requieren enviar los datos esperados por cada vista.
- La autenticación y el mantenimiento de la sesión dependen de la configuración del backend.
- La URL base local puede cambiar según el entorno de ejecución o despliegue.
- Los campos exactos de los modelos, serializers y respuestas JSON deben consultarse en la implementación correspondiente del backend.

## 17. Conclusión

La API de Bienestar-Plus centraliza las operaciones necesarias para la comunicación entre el frontend y el backend. Su estructura permite administrar usuarios, autenticación, perfiles de salud, ejercicios, rutinas, progreso diario, notificaciones, recursos y otras funcionalidades de la plataforma.
