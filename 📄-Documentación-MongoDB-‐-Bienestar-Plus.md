En **Bienestar Plus**, MongoDB se utiliza exclusivamente para almacenar archivos binarios: las fotos de perfil de los usuarios y las imágenes de los ejercicios. Todo lo demás (usuarios, hábitos, rutinas, planes nutricionales, notificaciones) reside en PostgreSQL (Supabase) y es gestionado por el ORM de Django.

Los archivos se gestionan mediante **GridFS**, la especificación de MongoDB para almacenar archivos divididos en fragmentos. La base de datos relacional almacena únicamente el identificador del archivo (`ObjectId` de 24 caracteres) en una columna de texto, manteniendo la base de datos principal ligera y evitando dependencias con el sistema de archivos local del servidor (ideal para entornos serverless como Vercel, donde el disco no es persistente).

---

## ⚙️ Configuración y Conexión

La lógica de conexión se encuentra en `backend/bienestar/mongo.py` y utiliza `pymongo==4.9.2` (el paquete `gridfs` viene incluido de forma nativa).

| Elemento | Valor |
| :--- | :--- |
| **Variable de entorno** | `MONGO_URI` |
| **Valor por defecto** | `mongodb://localhost:27017/bienestar_archivos` |
| **Base de datos** | La indicada en la URI (`get_default_database()`); por defecto `bienestar_archivos` |
| **Bucket GridFS** | `fs` (por defecto) → genera las colecciones `fs.files` y `fs.chunks` |
| **Cliente** | Un único `MongoClient` reutilizado mediante el patrón singleton en `_client` |

### Fragmento de Código de Conexión

```python
def obtener_cliente():
    global _client
    if _client is None:
        mongo_uri = os.environ.get('MONGO_URI', 'mongodb://localhost:27017/bienestar_archivos')
        _client = MongoClient(mongo_uri)
    return _client

def obtener_gridfs():
    db = obtener_cliente().get_default_database()
    return gridfs.GridFS(db)
```

> **Nota importante:** La URI debe incluir obligatoriamente el nombre de la base de datos (por ejemplo: `mongodb+srv://usuario:clave@cluster.mongodb.net/bienestar_archivos`), ya que `get_default_database()` fallará en caso contrario. Actualmente, `MONGO_URI` no está definido en el archivo `.env` ni en `settings.py`, por lo que en entornos locales se utiliza el valor por defecto.

---

## 🧱 Estructura de Colecciones

GridFS crea automáticamente dos colecciones:
* `fs.files`: Almacena un documento de metadatos por cada archivo.
* `fs.chunks`: Almacena el contenido binario dividido en fragmentos de hasta $255\text{ KB}$.

Las fotos de perfil y las imágenes de ejercicios conviven dentro del mismo bucket y se diferencian mediante un campo adicional inyectado por el backend (`usuario_id` o `ejercicio_id`).

### `fs.files`

| Campo | Tipo | Origen | Descripción |
| :--- | :--- | :--- | :--- |
| `_id` | ObjectId | GridFS | Identificador único del archivo; se replica en `foto_perfil_id` o `imagen_id` en PostgreSQL. |
| `filename` | String | Backend | Nombre original del archivo subido. |
| `contentType` | String | Backend | Tipo MIME (`image/jpeg`, `image/png`, `image/webp`, etc.). |
| `length` | Int64 | GridFS | Tamaño total del archivo en bytes. |
| `chunkSize` | Int32 | GridFS | Tamaño de cada fragmento ($261120\text{ bytes} = 255\text{ KB}$). |
| `uploadDate` | Date | GridFS | Fecha y hora de subida. |
| `usuario_id` | Int | Backend | Presente únicamente en fotos de perfil: ID del usuario propietario. |
| `ejercicio_id` | Int | Backend | Presente únicamente en imágenes de ejercicios: ID del ejercicio asociado. |

#### Ejemplo de documento en `fs.files`:
```json
{
  "_id": { "$oid": "6718f2c4a1b2c3d4e5f60789" },
  "filename": "sentadilla.webp",
  "contentType": "image/webp",
  "length": 84213,
  "chunkSize": 261120,
  "uploadDate": { "$date": "2026-10-18T21:14:03Z" },
  "ejercicio_id": 12
}
```

### `fs.chunks`

| Campo | Tipo | Descripción |
| :--- | :--- | :--- |
| `_id` | ObjectId | Identificador único del fragmento. |
| `files_id` | ObjectId | Referencia al `_id` del documento correspondiente en `fs.files`. |
| `n` | Int32 | Número de orden del fragmento (indexado desde $0$). |
| `data` | BinData | Bloque de bytes correspondientes al fragmento. |

*Con los límites actuales establecidos ($2\text{ MB}$ para ejercicios), una imagen ocupa como máximo $9$ fragmentos.*

---

## Modelo Entidad-Relación (MER)

> **Las imágenes viven en MongoDB; PostgreSQL solo almacena su `_id`.**

```
+-----------------------------------+               +-----------------------------------+
| PostgreSQL (Supabase)             |               | MongoDB - GridFS (bienestar)      |
+-----------------------------------+               +-----------------------------------+
| Usuario                           |               | fs.files                          |
|  - id (PK)                        |               |  - _id (PK)         ObjectId      |
|  - nombre                         |      foto     |  - filename         String        |
|  - email                          |---- 0..1 ---->|  - contentType      String        |
|  - rol                            |               |  - length           Int64         |
|  - foto_perfil_id (Ref)           |               |  - chunkSize        Int32         |
+-----------------------------------+               |  - uploadDate       Date          |
                                                    |  - usuario_id       Int (opt)     |
+-----------------------------------+               |  - ejercicio_id     Int (opt)     |
| Ejercicio                         |               +-----------------------------------+
|  - id (PK)                        |                                 | 1               |
|  - nombre                         |     imagen                      |                 |
|  - tipo                           |---- 0..1                        | 1..N            |
|  - imagen_id (Ref)                |                                 v                 |
+-----------------------------------+               +-----------------------------------+
                                                    | fs.chunks                         |
                                                    |  - _id (PK)         ObjectId      |
                                                    |  - files_id (FK)    ObjectId      |
                                                    |  - n                Int32         |
                                                    |  - data             BinData       |
                                                    +-----------------------------------+
```

*Nota sobre referencias:* La relación entre bases de datos es lógica; se almacena el `ObjectId` en formato de texto dentro de PostgreSQL sin una clave foránea real a nivel de motor. Si se elimina un archivo manualmente en MongoDB, el `_id` queda huérfano en PostgreSQL y las peticiones `GET` devolverán un error `404`.

---

## 🛜 Operaciones y Endpoints

Las operaciones sobre GridFS se ejecutan desde `bienestar/views.py` mediante `obtener_gridfs()`. El frontend realiza las peticiones correspondientes a través de `services/perfil.ts` y `services/ejercicio.ts`.

| Método | Endpoint | Vista | Operación GridFS | Permisos |
| :--- | :--- | :--- | :--- | :--- |
| **GET** | `/api/usuarios/<id>/foto-perfil/` | `UsuarioViewSet.foto_perfil` | `fs.get(id)` y retorna los bytes | Sin restricción |
| **POST** | `/api/usuarios/<id>/foto-perfil/` | `UsuarioViewSet.foto_perfil` | `fs.delete(anterior)` + `fs.put(...)` | Sin restricción |
| **GET** | `/api/ejercicios/<id>/imagen/` | `EjercicioViewSet.imagen` | `fs.get(id)` con `Cache-Control` de 24h | Público |
| **POST** | `/api/ejercicios/<id>/imagen/` | `EjercicioViewSet.imagen` | `fs.put(...)` + borrado de la anterior | Solo Administradores |
| **DELETE** | `/api/ejercicios/<id>/imagen/` | `EjercicioViewSet.imagen` | `fs.delete(id)` | Solo Administradores |
| **DELETE** | `/api/ejercicios/<id>/` | `perform_destroy` | `fs.delete(id)` tras eliminar el ejercicio | Sin restricción en backend |

### 🛍️ Reglas de Negocio por Flujo

* **Foto de perfil:** Acepta cualquier formato `image/*` sin límite estricto de tamaño. Elimina primero la foto anterior y luego almacena la nueva. El serializador expone el campo `foto_perfil_url`.
* **Imagen de ejercicio:** Acepta formatos JPG, PNG o WEBP con un tamaño máximo de $2\text{ MB}$. Al contrario del flujo anterior, **almacena primero la nueva imagen** y posteriormente elimina la anterior para evitar dejar el ejercicio sin imagen ante un fallo de red o almacenamiento. El serializador expone `imagen_url` con el parámetro de versión `?v=<imagen_id>` para prevenir problemas de caché en el navegador.
* **Manejo de Errores:** La función auxiliar `borrar_de_gridfs()` registra un mensaje de advertencia (`warning`) y permite continuar la ejecución si el archivo físico ya no existe. Un identificador inexistente en una petición `GET` genera una respuesta HTTP `404`.
* **Pruebas Automatizadas:** El archivo `tests/test_exercise_image_api.py` reemplaza la implementación de GridFS mediante un entorno en memoria (`GridFSEnMemoria`), permitiendo correr los tests sin necesidad de contar con una instancia de MongoDB activa.


---
<p align="center">
  <b>Bienestar Plus Wiki</b> • Desarrollado por <b>ISPC Soluciones</b> © 2026<br>
  <a href="#top">⬆ Volver arriba</a> • <a href="https://github.com/ISPC-Soluciones/Bienestar-Plus/wiki">🏠 Inicio Wiki</a> • <a href="https://github.com/ISPC-Soluciones/Bienestar-Plus">💻 Repositorio</a>
</p>