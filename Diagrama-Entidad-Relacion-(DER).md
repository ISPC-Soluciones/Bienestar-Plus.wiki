<h2 align="center"> 📈 Diagrama de Entidad Relación <h2/>

- Para visualizar el Diagrama en **Draw.io** haga click [aquí](https://drive.google.com/file/d/1-WmyDBkABj5ZORbNEtiLclkc7XtZOTDN/view) 

<br>
<br>

<h2> 💭 Diagrama Conceptual </h2>
<br>
<div align="center">
<img src="https://github.com/user-attachments/assets/4c226d79-c149-407a-96b9-6d70cc4006bc" alt="Diagrama DER Bienestar Plus" width="800" height="500">
</div>
<br>


El Modelo Conceptual se enfoca en "qué" necesita almacenar la empresa o el sistema, en lugar de en "cómo" se almacenará.

Su objetivo principal es describir la realidad del negocio, identificando los conceptos clave (entidades) y cómo se relacionan entre sí, sin hacer referencia a ningún detalle técnico de implementación.

<h3> Características Clave </h3> 

1. **Visión de Alto Nivel**: Es la vista más simplificada y abstracta de los datos. Se utiliza para establecer el alcance, los conceptos principales y las reglas de negocio, siendo una herramienta de comunicación esencial entre analistas de negocio, usuarios y diseñadores de bases de datos.

2. **Independencia Total**: Es completamente independiente de la tecnología (no le importa si será SQL, NoSQL, etc.) y del SGBD que se utilizará.

3. **Componentes Fundamentales**: Sus elementos principales son los bloques de construcción básicos que capturan los requisitos del negocio:

* Entidades: Objetos o conceptos del mundo real (ej. <code>Cliente</code>, <code>Producto</code>, <code>Pedido</code>). Se representan con rectángulos.

* Relaciones: Asociaciones significativas entre las entidades (ej. un <code>Cliente</code> realiza un <code>Pedido</code>). Se representan con rombos (en la notación de Chen, la notación más común para el DER conceptual).

* Atributos: Las propiedades clave que describen una entidad o una relación (ej. <code>Nombre</code> del cliente, <code>Fecha</code> del pedido). No necesariamente se especifican todos los atributos, sino solo los más relevantes.

* Cardinalidad: Describe cuántas instancias de una entidad se relacionan con cuántas instancias de otra (ej. 1 a Muchos, Muchos a Muchos).

<h3> El Rol en el Modelado de Datos </h3>

El Diagrama Conceptual es el punto de partida y la fuente de verdad para los modelos posteriores:

1. De Conceptual a Lógico: El modelo conceptual se traduce en el modelo lógico, donde las entidades abstractas se refinan en tablas con claves primarias y foráneas bien definidas.

2. De Lógico a Físico: El modelo lógico se traduce finalmente en el modelo físico, incorporando los detalles del SGBD específico.
<br>
<br>
<h3 align="center"> Bienestar Plus </h3>
<br>

El modelo se basa en cinco entidades clave que representan los pilares de la aplicación y están todas ligadas directamente a la entidad central.

**1. Entidades Principales**

| Entidad | Descripción Conceptual |
|---------|------------------------|
| Usuario | La entidad central del sistema. Representa a la persona que usa la aplicación y a la que pertenecen todos los demás datos. |
| Perfil Salud | Almacena los datos biométricos y de estado físico del usuario (peso, altura, género, IMC). |
| Recurso | 	Contenido externo o interno (enlaces, artículos, videos) que se le proporciona al usuario para su bienestar. |
| Recomendación | Consejos personalizados o mensajes dirigidos a un usuario específico. |
| Notificación | Mensajes de alerta o información del sistema dirigidos al usuario. |

**2. Relaciones Conceptuales (Altas)**

Todas las relaciones en nuestro esquema son de dependencia directa con la entidad Usuario.

| Relación | Tipo | Justificación |
|----------|------|---------------|
| Usuario → Perfil Salud | Uno a Uno (1:1) | Un <code>Usuario</code> tiene un único <code>Perfil Salud</code>. |
| Usuario → Recurso | Uno a Muchos (1:N) | Un <code>Usuario</code> puede acceder a Muchos <code>Recursos</code>. |
| Usuario → Recomendación | Uno a Muchos (1:N) | Un <code>Usuario</code> puede recibir Muchas <code>Recomendaciones</code>.|
| Usuario → Notificación | Uno a Muchos (1:N) | Un <code>Usuario</code> puede tener Muchas <code>Notificaciones</code> pendientes o leídas.|

<h3> Diagrama Conceptual Simplificado </h3>

<br>
<div>
<img src="https://github.com/user-attachments/assets/5f7dfbc9-9253-4b42-8479-2506e89e75d4" alt="Diagrama Simplificado Bienestar Plus" width="300" height="300">
</div>
<br>


<h2>  🧠 Diagrama relacional (lógico) </h2>
<br>
<div align="center">
<img src="https://github.com/user-attachments/assets/e436e189-59fe-4d86-bcf1-a7c04ac2b1dd" alt="Diagrama DER Bienestar Plus" width="600" height="1200">
</div>
<br>

El diagrama lógico actúa como un puente entre la descripción de alto nivel de los datos (el Modelo Conceptual, que es el DER original) y la implementación técnica final (el Modelo Físico).

1. **Independencia Tecnológica**: Describe los datos con el mayor detalle posible, pero sin vincularse a un Sistema Gestor de Base de Datos (SGBD) específico (como MySQL, Oracle o PostgreSQL). No incluye detalles de implementación específicos de la tecnología.

2. **Estructura Detallada**: Define elementos clave necesarios para un diseño de base de datos relacional:

* Entidades (que en un modelo relacional se transforman en Tablas).

* Atributos (que se convierten en Columnas de las tablas), incluyendo la especificación de todos los atributos para cada entidad.

* Claves Primarias para cada entidad.

* Claves Foráneas para establecer las relaciones entre las entidades (tablas).

* Relaciones entre las entidades, incluyendo la cardinalidad (uno a uno, uno a muchos, muchos a muchos) y las restricciones de nulidad (si un atributo puede ser nulo o no).

3. Refinamiento del Modelo Conceptual: Toma las entidades y relaciones identificadas en el modelo conceptual y las refina, eliminando ambigüedades y preparando la estructura para ser traducida a un esquema de base de datos. En esta fase, a menudo se aplica la normalización para reducir la redundancia de datos.

4. Enfoque en las Reglas de Negocio: Se utiliza para visualizar los flujos de información y las interconexiones de los objetos de datos, asegurando que el diseño cumpla con todas las reglas de negocio establecidas.



### **USUARIO**:

_id (PK)_

_nombre_

_email_

_password_

_rol_

### **PERFIL_SALUD**: relacion 1 a 1 con USUARIO. Un usuario tiene un perfil de salud.

_id (PK)_

_usuario_id (FK)_

_peso_

_estatura_

_genero_

_fechaNacimiento_

_imc_

_composicionCorporal_

### **HABITO**:  1 a N con USUARIO. Un usuario puede tener varios hábitos.

_id (PK)_

_usuario_id (FK)_

_nombre_

_tipoHabito_

_minutosHorasRepeticiones_

_objetivoDeDiasPorSemana_

_activo_

### **SEGUIMIENTO_HABITO**:  relacion 1 a N con HABITO. Un hábito puede tener múltiples seguimientos.

_id (PK)_

_habito_id (FK)_

_fecha_

_cumplido_

_descripcion_

_minutos_

_veces_

_horas_

### **NOTIFICACION**:  relacion 1 a N con USUARIO. Un usuario puede recibir varias notificaciones.

_id (PK)_

_usuario_id (FK)_

_estado_

_programadaPara_

### **RECOMENDACION**:  relacion 1 a N con USUARIO. Un usuario puede tener varias recomendaciones.

_id (PK)_

_usuario_id (FK)_

_titulo_

_descripcion_

### **RECURSO_BIENESTAR**: relación 1 a N con USUARIO. Un usuario puede acceder a múltiples recursos.

_id (PK)_

_usuario_id (FK)_

_titulo_
`_descripcion_

_tipoRecurso_


***

<h2> 💻 Diagrama Físico </h2>

El Diagrama Físico transforma el modelo lógico (que es independiente de la tecnología) en un esquema de base de datos concreto y ejecutable. Este modelo incluye todas las especificaciones necesarias para crear la base de datos real en un entorno de software particular (como MySQL, SQL Server, Oracle, etc.).

Es el modelo utilizado directamente por los desarrolladores y administradores de bases de datos (DBAs) para la implementación final.

<h3> Elementos y Características Clave </h3>

A diferencia del modelo lógico, que se centra en las reglas de negocio y las estructuras relacionales, el modelo físico se centra en los detalles técnicos y el rendimiento.

| Característica | M. Lógico | M. Fisico |
|-------------|-----------|--------------|
| Dependencia | Independiente del SGBD (Sistema Gestor de Base de Datos). | Dependiente del SGBD. |
| Entidades/Tablas | 	Entidades y Relaciones (conceptuales). | Tablas con nombres que cumplen las restricciones del SGBD. |
| Atributos/Columnas | Atributos. | Columnas con nombres que respetan la sintaxis (ej. se usan guiones bajos <code>_</code> en lugar de espacios, como <code>fecha_nacimiento</code>). |
| Detalles Técnicos | Solo se definen las claves y restricciones de negocio. | Se definen los Tipos de Datos (ej. <code>VARCHAR(50)</code>, <code>INT</code>, <code>BOOLEAN</code>), Índices y Estrategias de Almacenamiento. |
| Optimización | Se enfoca en la Normalización (reducir redundancia). | Puede incluir Desnormalización para mejorar el rendimiento de las consultas. |

<h3> Componentes Específicos </h3>

En el Diagrama Físico, los elementos del modelo lógico se refinan con la información técnica:

1. **Tablas y Columnas**: Se definen los nombres exactos de las tablas y sus columnas según las convenciones de nombramiento del SGBD (por ejemplo, el uso de mayúsculas/minúsculas y la gestión de espacios).

2. **Tipos de Datos**: Se asigna un tipo de dato preciso a cada columna (ej. un atributo "Edad" en el lógico se convierte en un <code>INT</code> en el físico; un atributo "Nombre" se convierte en un <code>VARCHAR(100)</code>).

3. **Índices**: Se especifican los índices (además de las claves primarias) para acelerar la búsqueda y recuperación de datos.

4. **Vistas, Procedimientos y Triggers**: Se pueden incluir detalles sobre otros objetos de la base de datos necesarios para la implementación.

5. **Particiones**: En bases de datos muy grandes, se puede definir cómo se distribuirán físicamente las tablas en el disco.


### **Tabla usuario**

id: UUID (Llave Primaria)

nombre: VARCHAR(100) 

email: VARCHAR(150) 

password: VARCHAR(200)

rol: VARCHAR(50) 

### **Tabla perfil_salud**

id: UUID (Llave Primaria)

usuario_id: UUID (Llave Foránea )

peso: FLOAT

estatura: FLOAT

genero: VARCHAR(20)

fechaNacimiento: DATE

imC: FLOAT

composicionCorporal: VARCHAR(150)

### **Tabla habito**

id: UUID (Llave Primaria)

usuario_id: UUID (Llave Foránea a usuario.id, No Nulo)

nombre: VARCHAR(100) (No Nulo)

tipoHabito: VARCHAR(100)

minutosHorasRepeticiones: VARCHAR(100)

objetivoDeDiasPorSemana: INT

activo: BOOLEAN (Valor por defecto TRUE)

Tabla seguimiento_habito

id: UUID (Llave Primaria, autogenerada)

habito_id: UUID (Llave Foránea a habito.id, No Nulo)

fecha: DATE (No Nulo)

cumplido: BOOLEAN (Valor por defecto FALSE)

descripcion: TEXT

minutos: INT

veces: INT

horas: INT

### **Tabla notificacion**

id: UUID (Llave Primaria, autogenerada)

usuario_id: UUID (Llave Foránea a usuario.id, No Nulo

estado: VARCHAR(50)

programadaPara: TIMESTAMP

Tabla recomendacion

id: UUID (Llave Primaria, autogenerada)

usuario_id: UUID (Llave Foránea a usuario.id, No Nulo)

titulo: VARCHAR(150)

descripcion: TEXT

**Tabla recurso_bienestar**

id: UUID (Llave Primaria, autogenerada)

usuario_id: UUID (Llave Foránea )

titulo: VARCHAR(150)

descripcion: TEXT

tipoRecurso: VARCHAR(100)



***


**📜ARCHIVO SCRIPT**: [script ql](https://drive.google.com/file/d/1yB0J3W6rDO1lkGnvAPc4yOQWlUOwP79r/view?usp=sharing)

