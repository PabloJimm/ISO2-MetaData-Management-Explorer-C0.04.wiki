Para la tercera iteración definimos la implementación del Grupo funcional "Gestión de Proyectos"
# Requisitos
Realizado por Pablo Jimenez Parada y George Felician Soldubanu el dia 20/11.  

Definimos un actor que definimos como Propietario que será el propietario de los datos.  
El Propietario deberá poder:
* Configurar los proyectos
* Seleccionar Implicados en los proyectos
* Identificar los datos del proyecto
* Asignar tareas a los implicados mediante sistema ticketing
* Dar por finalizados los proyectos

# Análisis
Realizado por Pablo Jimenez Parada y George Felician Soldubanu el día 20/11.  
Continuamos con el uso de Diagrama de Comunicación:  
* Interfaz: Una clase interfaz que permitirá al propietario realizar la gestión pertinente de los proyectos.
* Controlador: Dos clases controlador, una para el servidor y otro para el cliente. Ambas clases actuaran en base a la IU que les solicite.
* Entity: Esta entidad se encargará de actualizar las tablas BBDD que contiene los proyectos para su configuración y finalización
![Diagrama de Comuniacion (Gf3)](https://github.com/user-attachments/assets/ba2c8423-9bd0-47c5-870a-71c44ca38de6)
# Diseño 
Realizado por Jun Hao Lin y Alejandro Rodríguez Saludador el día 20/11.

![image](https://github.com/user-attachments/assets/6da78257-844b-4a16-93d7-f1c973904601)
![image](https://github.com/user-attachments/assets/d9e9d0a8-a7ac-43d5-9535-b8240b861c8f)
![image](https://github.com/user-attachments/assets/cd5a1f75-0141-440a-ab78-3f310f4cea05)

# Implementación
Realizado por Jun Hao Lin y Alejandro Rodríguez Saludador el día 20/11.

Se han creado e integrado en el proyecto, a partir del diagrama de diseño, las siguientes clases:

## Cliente
**Capa de Presentación**
* IU_ConfiguracionProyectos
* IU_SeleccionImplicados
* IU_IdentificacionDatos
* IU_AsignarTareas
* IU_FinalizarProyectos

## Servidor
**Capa de Dominio**
* ControlProyectosCliente
* ControlProyectosServidor
* Proyecto

**Capa de Persistencia**
* DAO_Proyectos


# Testing
Realizado por Daniel Sánchez Rodríguez y Alejandro Muñoz González a 20/11. 
   
Las pruebas de la tercera iteración se llevaron a cabo tras la formación en testing, lo que permitió al equipo generar un nuevo informe de pruebas. En este informe se detallan los parámetros analizados, los posibles valores de entrada, la cobertura elegida para esta iteración y los casos de prueba correspondientes. A continuación, se presentan extractos del archivo que reflejan este informe:



**Parámetros analizados**
| Variable| Tipo de Dato  |
|------------|------------|
| id   | int |
| nombre   | String |
| estado | String |
| implicados   | List |
| tareas   | List |

**Posibles valores de entrada**


| ATRIBUTO      | VALORES DE PRUEBA                           |
|---------------|--------------------------------------------|
| id            | {1, null, -1}                              |
| nombre        | {NombreEjemplo, null, <cadena de más de 255 caracteres>} |
| estado        | {En progreso, null, <cadena de más de 255 caracteres>} |
| implicados    | {ListaVálida, null, [] (lista vacía)}      |
| tareas        | {ListaVálida, null, [] (lista vacía)}      |


**Cobertura elegida**  
Para esta prueba hemos elegido una cobertura each-use añadiendo la conjetura de errores.  
  
**Casos de prueba**

| id        | nombre                        | estado                      | implicados     | tareas        |
|-----------|-------------------------------|-----------------------------|----------------|---------------|
| 1         | NombreEjemplo                 | En progreso                 | ListaVálida    | ListaVálida   |
| null      | NombreEjemplo                 | En progreso                 | ListaVálida    | ListaVálida   |
| -1        | NombreEjemplo                 | En progreso                 | ListaVálida    | ListaVálida   |
| 1         | null                          | En progreso                 | ListaVálida    | ListaVálida   |
| 1         | <cadena de más de 255 caracteres> | En progreso                 | ListaVálida    | ListaVálida   |
| 1         | NombreEjemplo                 | null                        | ListaVálida    | ListaVálida   |
| 1         | NombreEjemplo                 | <cadena de más de 255 caracteres> | ListaVálida    | ListaVálida   |
| 1         | NombreEjemplo                 | En progreso                 | null           | ListaVálida   |
| 1         | NombreEjemplo                 | En progreso                 | [] (lista vacía) | ListaVálida   |
| 1         | NombreEjemplo                 | En progreso                 | ListaVálida    | null          |
| 1         | NombreEjemplo                 | En progreso                 | ListaVálida    | [] (lista vacía) |



