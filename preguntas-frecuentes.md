### ❓ Preguntas Frecuentes (FAQ)

* **¿Qué base de datos utiliza la aplicación en desarrollo local?**
  Por defecto, el backend está configurado para utilizar una base de datos local SQLite (`local_db.sqlite3`), lo que permite levantar el proyecto rápidamente sin necesidad de configurar servicios externos en tu máquina. Para producción o entornos avanzados, se conecta mediante `dj-database-url` a PostgreSQL/Supabase.

* **¿Cómo maneja la aplicación las fotos de perfil de los usuarios?**
  Las imágenes de perfil subidas por los usuarios se procesan a través de la API y se almacenan de manera segura utilizando GridFS en una base de datos MongoDB, evitando acumular archivos basura mediante la limpieza automática de registros anteriores.

* **¿Qué sucede si un hábito cuantificable como las "Horas de sueño" no recibe un valor numérico?**
  El sistema validará la entrada en la API de progreso diario. Si no se envía un valor numérico dentro del rango válido (entre 0 y 24 horas), la solicitud retornará un error indicando que se requiere especificar dicho parámetro para evaluar el cumplimiento de la meta.

* **¿Cómo se generan los reportes en PDF de las rutinas de ejercicios?**
  Los reportes se generan dinámicamente en el backend utilizando la librería ReportLab. El servicio recopila los ejercicios registrados por el usuario para una fecha específica, aplica la paleta de colores oficial de la interfaz y retorna un archivo descargable listo para el usuario.