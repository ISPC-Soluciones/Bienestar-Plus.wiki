# 🧱 Arquitectura de Bienestar Plus

> Documentación técnica del proyecto

Bienestar Plus es una aplicación web para el seguimiento de hábitos saludables: ejercicio, hidratación, alimentación y sueño. Se compone de un frontend en Angular y una API REST en Django, que almacena los datos en PostgreSQL y los archivos en MongoDB.

Esta página describe sus módulos, los endpoints de la API, el frontend, las bases de datos, los contenedores y el despliegue en producción.

Puedes ver el diagrama interactivo [aquí](https://gitdiagram.com/ispc-soluciones/bienestar-plus).

**Tecnologías:** Angular 20 · Django REST Framework · PostgreSQL · MongoDB · Docker · Vercel

## Contenido

1. [Vista general](#vista-general)
2. [Módulos](#1-módulos)
3. [Front](#3-front)
4. [Bases de datos](#4-bases-de-datos)
5. [API](#5-api)
6. [Contenedores](#6-contenedores)
7. [Deploy](#7-deploy)

---

## Vista general

<img width="1080" height="600" alt="arquitectura-general" src="https://github.com/user-attachments/assets/b4a25999-b8ce-427b-841a-684a33e72895" />

&nbsp;

El navegador descarga la app de Angular desde el contenedor del frontend. Después, la app se comunica directamente con la API de Django, que guarda los datos en PostgreSQL y las imágenes en MongoDB. La API también usa Google OAuth para el inicio de sesión y Brevo para el envío de emails.

---

## 1. Módulos

Cada módulo tiene su pantalla en Angular, sus endpoints en la API y sus tablas en la base de datos.

| Módulo | Pantallas | Endpoints principales | Datos |
|---|---|---|---|
| **Público** | Home, Nosotros, Recursos, 404 | `/api/noticias/` `/api/recursos/` | PostgreSQL: Recurso |
| **Registro y acceso** | Registro, Login (con Google), Recuperar y restablecer contraseña | `/api/registro/` `/api/login/` `/api/auth/google/` `/api/auth/me/` `/api/auth/logout/` `/api/password-reset/…` | PostgreSQL: Usuario, TokenRecuperacionPassword |
| **Perfil** | Datos de salud, editar perfil y foto, rendimiento, exportar, Mi rutina de hoy | `/api/usuarios/{id}/` `/api/perfil-salud/{id}/` `/api/usuarios/{id}/foto-perfil/` `/api/usuarios/{id}/resumen-rendimiento/` `/api/exportar-datos/` | PostgreSQL: PerfilSalud, Recomendacion · MongoDB: foto de perfil |
| **Hábitos · Ejercicio** | Rutina diaria, completar, PDF | `/api/ejercicios/` `/api/rutinas-ejercicio/` `/api/rutinas-ejercicio/descargar-pdf/` | PostgreSQL: Ejercicio, RutinaEjercicio · MongoDB: imagen del ejercicio |
| **Hábitos · Hidratación** | Registro de vasos y botellas, meta diaria | `/api/hidratacion/` `/api/hidratacion/{id}/` | PostgreSQL: RegistroHidratacion |
| **Hábitos · Alimentación** | Plan nutricional y comidas | `/api/plan-nutricional/` | PostgreSQL: PlanNutricional, ComidaPlan |
| **Hábitos · Sueño** | Horas de sueño y objetivo diario | `/api/progreso/` | PostgreSQL: Habito, ProgresoDiario |
| **Notificaciones** | Campana en la barra y modal | `/api/notificaciones/` `ws/notificaciones/{id}/` | PostgreSQL: Notificacion |
| **Administración** | Panel, Ejercicios, Usuarios, Perfil admin | `/api/estadisticas/` `/api/usuarios/` `/api/usuarios/{id}/admin-editar/` `/api/ejercicios/{id}/imagen/` | PostgreSQL: Usuario, Ejercicio · MongoDB: imágenes |

---

## 2. Front

### Tecnología
- **Angular 20** con componentes standalone, signals y control de flujo `@if` / `@for`.
- **Tailwind CSS** y una hoja de estilos global con la paleta de la marca.
- **Chart.js** (ng2-charts) para el gráfico de rendimiento y **ngx-image-cropper** para recortar la foto de perfil.
- Íconos de **Font Awesome**.

### Organización
- `pages/`: una carpeta por pantalla (home, perfil, hábitos, admin…).
- `services/`: un servicio por recurso de la API.
- `models/`: interfaces TypeScript de cada dato.
- `AdminGuard`: protege las rutas `/admin/…`.
- Pantallas con carga diferida: Recursos, recuperar contraseña y admin.

### Comunicación con la API
- `HttpClient` con `withCredentials` para enviar la cookie de sesión.
- Envía el token CSRF en el encabezado `X-CSRFToken` en las operaciones de escritura.
- Un servicio WebSocket recibe las notificaciones en vivo.
- La URL del backend cambia según el entorno: local, Docker y producción (`environment.ts`, `environment.docker.ts`, `environment.prod.ts`).

---

## 3. Bases de datos

Se usan dos bases porque guardan información distinta: datos con relaciones en una y archivos binarios en la otra.

### Relacional · PostgreSQL (Supabase)

Se accede con el ORM de Django y se versiona con migraciones (actualmente hasta la `0023`).

- **Usuario**: centro del modelo; todo lo demás se relaciona con él.
- **PerfilSalud** y **PlanNutricional**: relación uno a uno con el usuario.
- **RutinaEjercicio**: une Usuario con **Ejercicio**.
- **ProgresoDiario**: une Usuario con **Habito** (incluye las horas de sueño).
- Otras tablas: **RegistroHidratacion**, **ComidaPlan**, **Notificacion**, **Recomendacion**, **Recurso**, **TokenRecuperacionPassword**.

### No relacional · MongoDB

Se accede con `pymongo` y guarda los archivos con **GridFS**, que los divide en partes.

- Base `bienestar_archivos`, colecciones `fs.files` y `fs.chunks`.
- Foto de perfil de cada usuario.
- Imagen de cada ejercicio del catálogo.
- PostgreSQL solo guarda el id del archivo: `foto_perfil_id` e `imagen_id`.
- Al reemplazar una imagen se borra la anterior para no acumular archivos.

---

## 4. API

### Base
- **Django 5.2** + **Django REST Framework**.
- Vistas por recurso: ViewSets con router y APIViews.
- Serializers que validan cada dato antes de guardarlo.
- Zona horaria de Argentina (`America/Argentina/Buenos_Aires`) para los registros del día.

### Seguridad
- Sesión de Django con cookie y protección **CSRF**.
- Roles **usuario** y **admin**.
- CORS limitado a los dominios del frontend.
- Contraseñas guardadas con hash.

### Funciones extra
- **Channels**: WebSocket de notificaciones.
- **ReportLab**: PDF de la rutina de ejercicios.
- **openpyxl**: exportación de datos a Excel.
- **Brevo**: emails de bienvenida y de recuperación de contraseña.
- **drf-spectacular**: documentación Swagger en `/api/docs/`.

---

## 5. Contenedores

Cada parte tiene su propio `Dockerfile` y se levantan juntas con Docker Compose. Así todo el equipo trabaja con el mismo entorno.

| Contenedor | Imagen | Qué hace | Puerto |
|---|---|---|---|
| **frontend** | `node:20-alpine` → `nginx:alpine` | Etapa 1: instala dependencias y compila con `ng build`. Etapa 2: nginx sirve los archivos compilados. | `4200` → `80` |
| **backend** | `python:3.12-slim` | Instala `requirements.txt`, ejecuta `collectstatic` y corre con **Daphne** (ASGI). Se conecta a las bases con `DATABASE_URL` y `MONGO_URI`. | `8000` |

### Comandos

```bash
# Levantar y reconstruir los contenedores
docker compose up -d --build

# Aplicar las migraciones
docker compose exec backend python manage.py migrate
```

---

## 6. Deploy

En producción no se usa Docker. El frontend y la API se publican en Vercel, y las dos bases de datos están en servicios en la nube.


<img width="1080" height="600" alt="arquitectura-deploy" src="https://github.com/user-attachments/assets/4c15aa05-ece2-43c7-911e-ad37c750120d" />


&nbsp;


| Parte | Dónde está | Cómo funciona |
|---|---|---|
| **Frontend** | Vercel · `bienestar-plus.vercel.app` | Sitio estático. Vercel ejecuta `npm install && npm run build` y usa `environment.prod.ts`. |
| **API** | Vercel · `bienestar-plus-backend.vercel.app` | Función serverless de Python (`@vercel/python`) que corre Django con WSGI. Se activa con cada pedido. |
| **PostgreSQL** | Supabase | Conexión con `DATABASE_URL`. |
| **MongoDB** | MongoDB Atlas | Conexión con `MONGO_URI`. |

### Cómo se publica
- Cada proyecto de Vercel está conectado a una rama del repositorio.
- Con cada `git push`, Vercel compila y publica la versión nueva.
- Frontend: `npm install && npm run build`.
- Backend: `collectstatic` y la función de Python.

### Configuración
- Las claves no están en el código: son variables de entorno en Vercel.
- `DATABASE_URL` y `MONGO_URI` para las bases de datos.
- Credenciales de Google OAuth y de Brevo.
- `DJANGO_DEBUG=False`: cookies seguras con `SameSite=None` entre los dos dominios.

### Diferencias con el entorno local
- **Migraciones:** Vercel no ejecuta `migrate`; hay que aplicarlas a mano sobre la base de Supabase.
- **WebSocket:** la función serverless no mantiene conexiones abiertas, por lo que las notificaciones no llegan en tiempo real; se ven al abrir el modal.
- **Docker, nginx y Daphne** solo se usan en el entorno local.
