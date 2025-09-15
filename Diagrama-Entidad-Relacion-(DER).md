DIAGRAMA ENTIDAD RELACION :[DER](https://drive.google.com/file/d/1JhCnh019Dz84SK29afZfn8fGsV-EbFYt/view)
[BienestarPlus-DER (3).drawio](https://github.com/user-attachments/files/22325904/BienestarPlus-DER.3.drawio)


# Diagrama Físico

Tabla usuario

id: UUID (Llave Primaria, autogenerada)

nombre: VARCHAR(100) (No Nulo)

email: VARCHAR(150) (Único, No Nulo)

password: VARCHAR(200) (No Nulo)

rol: VARCHAR(50) (No Nulo)

Tabla perfil_salud

id: UUID (Llave Primaria, autogenerada)

usuario_id: UUID (Llave Foránea a usuario.id, No Nulo, con ON DELETE CASCADE)

peso: FLOAT

estatura: FLOAT

genero: VARCHAR(20)

fechaNacimiento: DATE

imc: FLOAT

composicionCorporal: VARCHAR(150)

Tabla habito

id: UUID (Llave Primaria, autogenerada)

usuario_id: UUID (Llave Foránea a usuario.id, No Nulo, con ON DELETE CASCADE)

nombre: VARCHAR(100) (No Nulo)

tipoHabito: VARCHAR(100)

minutosHorasRepeticiones: VARCHAR(100)

objetivoDeDiasPorSemana: INT

activo: BOOLEAN (Valor por defecto TRUE)

Tabla seguimiento_habito

id: UUID (Llave Primaria, autogenerada)

habito_id: UUID (Llave Foránea a habito.id, No Nulo, con ON DELETE CASCADE)

fecha: DATE (No Nulo)

cumplido: BOOLEAN (Valor por defecto FALSE)

descripcion: TEXT

minutos: INT

veces: INT

horas: INT

Tabla notificacion

id: UUID (Llave Primaria, autogenerada)

usuario_id: UUID (Llave Foránea a usuario.id, No Nulo, con ON DELETE CASCADE)

estado: VARCHAR(50)

programadaPara: TIMESTAMP

Tabla recomendacion

id: UUID (Llave Primaria, autogenerada)

usuario_id: UUID (Llave Foránea a usuario.id, No Nulo, con ON DELETE CASCADE)

titulo: VARCHAR(150)

descripcion: TEXT

Tabla recurso_bienestar

id: UUID (Llave Primaria, autogenerada)

usuario_id: UUID (Llave Foránea a usuario.id, No Nulo, con ON DELETE CASCADE)

titulo: VARCHAR(150)

descripcion: TEXT

tipoRecurso: VARCHAR(100)



SCRIPT: [script tablasql](https://drive.google.com/file/d/1yB0J3W6rDO1lkGnvAPc4yOQWlUOwP79r/view?usp=sharing)

