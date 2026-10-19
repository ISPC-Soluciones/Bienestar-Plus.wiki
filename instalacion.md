### 🛠️ Instalación

Sigue estos pasos para clonar y configurar el entorno de desarrollo local del proyecto (tanto el backend como el frontend).

#### Prerrequisitos
Asegúrate de tener instalado en tu sistema:
* [Python](https://www.python.org/) (versión 3.11 o superior recomendada)[cite: 17]
* [Node.js](https://nodejs.org/) (versión 18 o superior)
* [Git](https://git-scm.com/)

---

#### 1. Clonar el Repositorio
Clona el repositorio en tu máquina local y accede al directorio del proyecto:
```bash
git clone [https://github.com/ISPC-Soluciones/Bienestar-Plus](https://github.com/ISPC-Soluciones/Bienestar-Plus)
cd Bienestar-Plus
```
---

#### 2. Configuración del Backend (Django)
1. Crea un entorno virtual de Python en la raíz del proyecto:
```bash
python -m venv venv
```

---

2. Activa el entorno virtual:

En Windows (CMD / PowerShell):
```bash
venv\Scripts\activate
```
En Linux / macOS:
```bash
source venv/bin/activate
```

---

3. Instala las dependencias del backend:

```bash
pip install -r requirements.txt
```

---

4. Configura las variables de entorno creando un archivo .env en la raíz (puedes guiarte con los ajustes de settings.py):
```bash
DEBUG=True
SECRET_KEY=tu_secret_key_local
DATABASE_URL=sqlite:///local_db.sqlite3
FRONTEND_URL=http://localhost:4200
```

---

5. Aplica las migraciones de la base de datos y arranca el servidor:

```bash
python manage.py migrate
python manage.py runserver
```
El backend quedará disponible en http://127.0.0.1:8000/

---


#### 3. Configuración del Frontend (Angular)

1. Abre una nueva terminal y navega a la carpeta del frontend:
```bash
cd frontend
```
---

2. Instala las dependencias de Node.js:
```bash
npm install
```

---

3. Inicia el servidor de desarrollo del cliente:
```bash
ng serve
```

El frontend quedará accesible en http://localhost:4200 y se conectará automáticamente al backend local.
