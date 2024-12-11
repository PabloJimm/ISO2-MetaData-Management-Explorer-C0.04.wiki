Para la séptima iteración definimos la implementación del Grupo Funcional "Acceder a Metadatos"

# Requisitos
Realizado por Alejandro Rodríguez Saludador y Jun Hao Lin el 9/12.

Definimos un actor como Usuario, que será el rol encargado de administrar los permisos de acceso para los distintos tipos de usuarios que requieren consultar los metadatos gestionados por la herramienta.

# Análisis
Realizado por Alejandro Rodríguez Saludador y Jun Hao Lin el 9/12.

Continuamos con el uso de Diagrama de Comunicación:
* Interfaz: Tres clases interfaz (IU_AccesoMetadatos, IU_FiltrarMetadatos, IU_VisualizarMetadatos) que permiten al Usuario realizar las acciones necesarias, como acceder, filtrar y visualizar metadatos.
* Controlador: Dos clases controlador (ControlMetadatos), una para cliente y otra para servidor, que actúan como intermediario entre las interfaces de usuario y la capa de acceso a datos, validando y verificando las solicitudes de metadatos.
* Entidad: Una clase entidad (DAO_Metadatos) que administra la recuperación de los datos en la base de datos y se asegura de entregar la información correcta.



![Diagrama de Comuniacion (Gf7)](https://github.com/user-attachments/assets/339ae089-abd2-4f18-b8d2-82841e4a0e20)

# Diseño
Realizado por Alejandro Muñoz González y Daniel Sánchez Rodriguez el día 11/12.
![image](https://github.com/user-attachments/assets/cf877576-da65-413a-8fcd-6a725c3acab6)
# Implementación 
Realizado por Alejandro Muñoz González y Daniel Sánchez Rodríguez el día 11/12.

Se han creado e integrado en el proyecto, a partir del diagrama de diseño, las siguientes clases:

## Cliente
**Capa de Presentación**  
* IU_AccesoMetadatos
* IU_FiltrarMetadatos
* IU_VisualizarMetadatos

## Servidor
**Capa de Dominio**  
* ControlMetadatosCliente
* ControlMetadatosServidor  
* Metadato

**Capa de Persistencia**  
* DAO_Metadatos

# Testing
Realizado por Pablo Jimenez Parada y George Felician Soldubanu.  
   
En este informe se detallan los parámetros analizados, los posibles valores de entrada, la cobertura elegida para esta iteración y los casos de prueba correspondientes. A continuación, se presentan extractos del archivo que reflejan este informe:

| Variable      | Tipo de Dato |
|---------------|--------------|
| Usuario       | String       |
| Recurso       | String       |
| Acción        | String       |
| MetadatoId    | String       |
| NuevosDatos   | String       |

**Posibles valores de entrada**

| ATRIBUTO      | VALORES DE PRUEBA                           |
|---------------|--------------------------------------------|
| Usuario       | {UsuarioEjemplo, null, <cadena de más de 255 caracteres>} |
| Recurso       | {RecursoEjemplo, null, <cadena de más de 255 caracteres>} |
| Acción        | {AccionEjemplo, null, <cadena de más de 255 caracteres>}  |
| MetadatoId    | {12345, null, <cadena no numérica>}         |
| NuevosDatos   | {DatosEjemplo, null, <cadena de más de 255 caracteres>}   |

Cobertura elegida
Para esta prueba hemos elegido una cobertura pair-wise donde únicamente realizamos nueve iteraciones.  

**Casos de prueba**

| Usuario        | Recurso        | Acción         | MetadatoId       | NuevosDatos     |
|----------------|----------------|----------------|------------------|-----------------|
| UsuarioEjemplo | RecursoEjemplo | AccionEjemplo  | 12345            | DatosEjemplo    |
| UsuarioEjemplo | null           | CadenaLarga    | null             | CadenaLarga     |
| UsuarioEjemplo | CadenaLarga    | null           | CadenaNoNumerica | null            |
| null           | RecursoEjemplo | CadenaLarga    | 12345            | null            |
| null           | null           | AccionEjemplo  | CadenaNoNumerica | DatosEjemplo    |
| null           | CadenaLarga    | null           | 12345            | CadenaLarga     |
| CadenaLarga    | RecursoEjemplo | null           | null             | CadenaLarga     |
| CadenaLarga    | null           | AccionEjemplo  | 12345            | null            |
| CadenaLarga    | CadenaLarga    | CadenaLarga    | CadenaNoNumerica | DatosEjemplo    |


