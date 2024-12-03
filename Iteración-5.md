Para la cuarta iteración definimos la implementación del Grupo Funcional "Realizar Evaluacion"  
# Requisitos  
Realizado por Alejandro Muños González y Daniel Sánchez Rodríguez el día 27/11.  

Definimos un actor como Gestor Calidad que será el rol encargado de poder realizar mediciones y evaluaciones de calidad de datos sobre los mapas de activos de datos.

# Analisis
Realizado por Alejandro Muños González y Daniel Sánchez Rodríguez el día 27/11.


Aquí tienes la descripción del diagrama siguiendo la estructura solicitada:

* Interfaz: Dos clases interfaz (IU_MedirCalidad, IU_EvaluarCalidad) que permiten al Gestor Calidad realizar las mediciones y evaluaciones de calidad de datos sobre los mapas de activos de datos.

* Controlador: Dos clase controlador (ControlCalidad), una para cliente y otra para servidor, que actúa como intermediario entre las interfaces de usuario y la capa de acceso a datos. 
* Entity: Una clase entidad (DAO_Resultados) encargada de actualizar la base de datos con los resultados de las mediciones y evaluaciones de calidad de datos. 



![image](https://github.com/user-attachments/assets/983a3314-446a-4818-9d73-428678dddee0)


# Diseño
Realizado por Pablo Jiménez Parada y George Felician Soldubanu el día 1/12.
<img width="1157" alt="It6Diseño" src="https://github.com/user-attachments/assets/229074ac-0db4-4dc3-a4e7-ccc868e0c06f">

# Implementación 
Realizado por Pablo Jiménez Parada y George Felician Soldubanu el día 2/12.  

Se han creado e integrado en el proyecto, a partir del diagrama de diseño, las siguientes clases:
## Cliente
**Capa de Presentación**  
* IU_EvaluarCalidad
* IU_MedirCalidad  
## Servidor
**Capa de Dominio**  
* ControlCalidadCliente
* ControlPermisosServidor
* Parametros  

**Capa de Persistencia**  
* DAO_Permisos

# Testing
Realizado por Jun Hao Lin y Alejandro Rodríguez Saludador a 03/12. 
   
Las pruebas de la quinta iteración se llevaron a cabo tras la formación en testing, lo que permitió al equipo generar un nuevo informe de pruebas. En este informe se detallan los parámetros analizados, los posibles valores de entrada, la cobertura elegida para esta iteración y los casos de prueba correspondientes. A continuación, se presentan extractos del archivo que reflejan este informe:


**Parámetros analizados**
| Variable| Tipo de Dato  |
|------------|------------|
| tipoOperacion   | String |
| usuario   | String |
| recurso | String |
| accion   | String |


**Posibles valores de entrada**
| **Atributo**     | **Valores de Prueba**                                        |
|-------------------|-------------------------------------------------------------|
| tipoOperacion    | {“OperaciónEjemplo”, null, “<cadena de más de 255 caracteres>”} |
| usuario          | {“UsuarioEjemplo”, null, “<cadena de más de 255 caracteres>”}   |
| recurso          | {“RecursoEjemplo”, null, “<cadena de más de 255 caracteres>”}   |
| accion           | {“AccionEjemplo”, null, “<cadena de más de 255 caracteres>”}    |
| fecha            | {“2024-12-01”, null}                                         |

**Cobertura elegida**  
Para esta prueba hemos elegido una cobertura each-use añadiendo la conjetura de errores.


**Casos de prueba**
| **tipoOperacion**         | **usuario**            | **recurso**            | **accion**            | **fecha**     |
|---------------------------|------------------------|-------------------------|-----------------------|---------------|
| OperaciónEjemplo          | UsuarioEjemplo         | RecursoEjemplo          | AccionEjemplo         | 2024-12-01    |
| null                      | UsuarioEjemplo         | RecursoEjemplo          | AccionEjemplo         | 2024-12-01    |
| <cadena de más de 255 caracteres> | UsuarioEjemplo | RecursoEjemplo          | AccionEjemplo         | 2024-12-01    |
| OperaciónEjemplo          | null                  | RecursoEjemplo          | AccionEjemplo         | 2024-12-01    |
| OperaciónEjemplo          | <cadena de más de 255 caracteres> | RecursoEjemplo | AccionEjemplo         | 2024-12-01    |
| OperaciónEjemplo          | UsuarioEjemplo         | null                   | AccionEjemplo         | 2024-12-01    |
| OperaciónEjemplo          | UsuarioEjemplo         | <cadena de más de 255 caracteres> | AccionEjemplo | 2024-12-01    |
| OperaciónEjemplo          | UsuarioEjemplo         | RecursoEjemplo          | null                 | 2024-12-01    |
| OperaciónEjemplo          | UsuarioEjemplo         | RecursoEjemplo          | <cadena de más de 255 caracteres> | 2024-12-01 |
| OperaciónEjemplo          | UsuarioEjemplo         | RecursoEjemplo          | AccionEjemplo         | null          |
