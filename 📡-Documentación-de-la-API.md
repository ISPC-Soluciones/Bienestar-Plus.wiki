
# Documentación de la API — Bienestar-Plus

## 🚀 Documentación Interactiva (Swagger UI)

La documentación técnica completa, los esquemas de solicitudes/respuestas y los modelos de datos de la API se generan automáticamente mediante **drf-spectacular** (OpenAPI 3.0). 

Puedes consultar los contratos actualizados y probar los endpoints en tiempo real en:
👉 **[Documentación interactiva con Swagger UI](https://bienestar-plus-backend.vercel.app/api/docs/)**

---

## 🛠️ Tecnologías y Entorno

* **Backend:** Python, Django, Django REST Framework.
* **Documentación:** `drf-spectacular`
* **URL Base de Producción:** `https://bienestar-plus-backend.vercel.app/api/`
* **URL Base Local:** `http://localhost:8000/api/`

---

## 🔐 Autenticación y Sesiones

El sistema gestiona el acceso mediante sesiones de Django y autenticación externa:

1. **Inicio de sesión tradicional:** Petición `POST` al endpoint `/api/login/` enviando credenciales (`email` y `password`). El backend establece la cookie de sesión.
2. **Autenticación con Google:** Se inicia a través de los endpoints `/api/auth/google/` y su respectivo callback.
3. **Consulta de sesión activa:** Permite verificar los datos del usuario logueado consultando `/api/auth/me/`.

---

## 📋 Resumen de Módulos Principales

La API agrupa sus operaciones en los siguientes recursos (detallados en [Swagger UI](https://bienestar-plus-backend.vercel.app/api/docs/)):

* **Autenticación y Sesión:** `/api/auth/`, `/api/login/`, `/api/registro/`, `/api/password-reset/`
* **Usuarios:** `/api/usuarios/` (Gestión completa, fotos de perfil y acciones administrativas).
* **Perfil de Salud:** `/api/perfil-salud/{user_id}/`
* **Ejercicios y Rutinas:** `/api/ejercicios/`, `/api/rutinas-ejercicio/` (Incluye filtros por `usuario_id` y generación de reportes en PDF).
* **Progreso Diario:** `/api/progreso/` (Seguimiento de hábitos y horas de sueño).
* **Notificaciones:** `/api/notificaciones/`
* **Recursos y Noticias:** `/api/recursos/`, `/api/noticias/`
* **Estadísticas y Plan Nutricional:** `/api/estadisticas/`, `/api/plan-nutricional/`

---

## 💡 Consideraciones para el Frontend

* **Filtros por Parámetros:** Los listados que requieren filtrado (por ejemplo, rutinas o progreso) reciben el parámetro obligatorio en la URL, por ejemplo: `?usuario_id=54`.
* **Manejo de Errores:** La API responde con códigos estándar de DRF (`200 OK`, `201 Created`, `400 Bad Request`, `401 Unauthorized`, `404 Not Found`). Los detalles de validación de los *serializers* se consultan directamente en cada esquema de respuesta de la documentación interactiva.

