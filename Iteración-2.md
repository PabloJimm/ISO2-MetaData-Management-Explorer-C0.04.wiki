Para la segunda iteración definimos la implementación del Grupo Funcional "Gestión de Metadatos"  
# Requisitos  
Realizado por Pablo Jimenez Parada y George Felician Soldubanu el día 18/11.

Definimos un actor denominado Propietario el cual, después de la autenticación, podrá realizar las siguientes acciones relacionadas con la gestión de metadatos: Modificar, Añadir o Borrar Metadatos.   

# Análisis
Realizado por Pablo Jimenez Parada y George Felician Soldubanu el día 18/11.
Continuamos con el uso de Diagrama de Comunicación:  
* Interfaz: Una clase interfaz que permitirá al propietario realizar la gestión pertinente de los datos.  
* Controlador: Dos clases controlador, una para el servidor y otro para el cliente. Ambas clases actuaran en base a la IU que les solicite.
* Entity: Esta entidad se encargar de actualizar la BBDD que contiene los Datos en base a la acción realizada.

![Diagrma Comunicacion (GF2)](https://github.com/user-attachments/assets/e490a1b2-e109-4650-8e2b-ec4ef0bb6747)
# Diseño
Realizado por Jun Hao Lin y Alejandro Rodríguez Saludador el día 19/11.

![image](https://github.com/user-attachments/assets/98f24f68-08fe-4909-bcaa-a58c5e1af2db)
![image](https://github.com/user-attachments/assets/560f299f-64f2-414e-a94f-f936cfa13921)
![image](https://github.com/user-attachments/assets/62099169-a3c7-4e6b-9524-41105389a41c)
# Implementación
Realizado por Jun Hao Lin y Alejandro Rodríguez Saludador el día 20/11.

Se han creado e integrado en el proyecto, a partir del diagrama de diseño, las siguientes clases:

## Cliente
**Capa de Presentación**
* IU_AñadirMetaDatos
* IU_GestionMetaDatos
* IU_EliminarMetaDatos

## Servidor
**Capa de Dominio**
* ControlMetaDatosCliente
* ControlMetaDatosServidor
* MetaDato

**Capa de Persistencia**
* DAO_MetaDatos


# Testing

**Parámetros analizados**
| Variable| Tipo de Dato  |
|------------|------------|
| id   | int |
| nombre   | String |
| descripcion   | String |
| valor   | String |




**Posibles valores de entrada**

| ATRIBUTO     | VALORES DE PRUEBA                           |
|--------------|--------------------------------------------|
| id           | {1, null, -1}                              |
| nombre       | {NombreEjemplo, null, <cadena de más de 255 caracteres>} |
| descripcion  | {Descripción válida, null, <cadena de más de 255 caracteres>} |
| valor        | {ValorEjemplo, null, <cadena de más de 255 caracteres>} |

**Cobertura elegida**  
Para esta prueba hemos elegido una cobertura paire-wise añadiendo la conjetura de errores.

**Casos de prueba**

| id        | nombre                        | descripcion                     | valor                           |
|-----------|-------------------------------|---------------------------------|---------------------------------|
| 1         | NombreEjemplo                 | Descripción válida              | ValorEjemplo                   |
| 1         | NombreEjemplo                 | Descripción válida              | null                           |
| 1         | NombreEjemplo                 | Descripción válida              | <cadena de más de 255 caracteres> |
| 1         | NombreEjemplo                 | null                            | ValorEjemplo                   |
| 1         | NombreEjemplo                 | null                            | null                           |
| 1         | NombreEjemplo                 | null                            | <cadena de más de 255 caracteres> |
| 1         | NombreEjemplo                 | <cadena de más de 255 caracteres> | ValorEjemplo                   |
| 1         | NombreEjemplo                 | <cadena de más de 255 caracteres> | null                           |
| 1         | NombreEjemplo                 | <cadena de más de 255 caracteres> | <cadena de más de 255 caracteres> |
| null      | NombreEjemplo                 | Descripción válida              | ValorEjemplo                   |
| null      | NombreEjemplo                 | Descripción válida              | null                           |
| null      | NombreEjemplo                 | Descripción válida              | <cadena de más de 255 caracteres> |
| null      | NombreEjemplo                 | null                            | ValorEjemplo                   |
| null      | NombreEjemplo                 | null                            | null                           |
| null      | NombreEjemplo                 | null                            | <cadena de más de 255 caracteres> |
| null      | NombreEjemplo                 | <cadena de más de 255 caracteres> | ValorEjemplo                   |
| null      | NombreEjemplo                 | <cadena de más de 255 caracteres> | null                           |
| null      | NombreEjemplo                 | <cadena de más de 255 caracteres> | <cadena de más de 255 caracteres> |
| -1        | NombreEjemplo                 | Descripción válida              | ValorEjemplo                   |
| -1        | NombreEjemplo                 | Descripción válida              | null                           |
| -1        | NombreEjemplo                 | Descripción válida              | <cadena de más de 255 caracteres> |
| -1        | NombreEjemplo                 | null                            | ValorEjemplo                   |
| -1        | NombreEjemplo                 | null                            | null                           |
| -1        | NombreEjemplo                 | null                            | <cadena de más de 255 caracteres> |
| -1        | NombreEjemplo                 | <cadena de más de 255 caracteres> | ValorEjemplo                   |
| -1        | NombreEjemplo                 | <cadena de más de 255 caracteres> | null                           |
| -1        | NombreEjemplo                 | <cadena de más de 255 caracteres> | <cadena de más de 255 caracteres> |

