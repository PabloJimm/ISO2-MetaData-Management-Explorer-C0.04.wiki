Para la cuarta iteración definimos la implementación del Grupo Funcional "Administrar permisos de acceso"  
# Requisitos  
Realizado por Alejandro Muñoz González y Daniel Sánchez Rodríguez el día 27/11.  

Definimos un actor como Seguridad que será el rol encargado de Administrar los permisos de acceso a los distintos tipos de usuario para que puedan acceder a los recursos gestionados por la herramienta en función de las políticas de seguridad establecidas.  

# Analisis  

* Interfaz: Tres clases interfaz (IU_GestionarPermisos, IU_AsignarRoles, IU_VerificarAccesos) que permiten al Administrador de Permisos realizar las acciones necesarias, como gestionar los permisos de acceso, asignar roles a los usuarios y verificar los accesos a los recursos gestionados por la herramienta.

* Controlador: Dos clase controlador (ControlPermisos), una para cliente y otra para servidor, una  que actúa como intermediario entre las interfaces de usuario y la capa de acceso a datos, procesando las solicitudes recibidas para gestionar los permisos y roles de los usuarios, y asegurándose de que los accesos sean configurados correctamente según las acciones solicitadas.

* Entity: Una clase entidad (DAO_Permisos) encargada de actualizar la base de datos con los cambios realizados según las acciones del sistema, gestionando la información de los roles, permisos de los usuarios y los recursos a los que tienen acceso.





![image](https://github.com/user-attachments/assets/63e4304d-5b71-429e-aab3-2498e55e4326)

# Diseño
Realizado por Pablo Jiménez Parada y George Felician Soldubanu el día 1/12.
<img width="1138" alt="It5Diseño" src="https://github.com/user-attachments/assets/423111fb-3ba2-4c41-8b40-3a2ee42dbfd8">

# Implementación 
Realizado por Pablo Jiménez Parada y George Felician Soldubanu el día 2/12.  

Se han creado e integrado en el proyecto, a partir del diagrama de diseño, las siguientes clases:

## Cliente
**Capa de Presentación**  
* IU_GestionarPermisos
* IU_AsignarRoles
* IU_VerificarAccesos
## Servidor
**Capa de Dominio**  
* ControlPermisosCliente  
* ControlPermisosServidor  
* ParametrosPermisos   

**Capa de Persistencia**  
* DAO_Permisos

# Testing
Realizado por Jun Hao Lin y Alejandro Rodríguez Saludador a 03/12. 
   
Las pruebas de la sexta iteración se llevaron a cabo tras la formación en testing, lo que permitió al equipo generar un nuevo informe de pruebas. En este informe se detallan los parámetros analizados, los posibles valores de entrada, la cobertura elegida para esta iteración y los casos de prueba correspondientes. A continuación, se presentan extractos del archivo que reflejan este informe:


**Parámetros analizados**
| Variable| Tipo de Dato  |
|------------|------------|
| tipoOperacion   | String |
| valorAnalizado   | String |
| recurso | String |
| accion   | String |

**Posibles valores de entrada**
| **Atributo**      | **Valores de Prueba**                                        |
|--------------------|-------------------------------------------------------------|
| tipoOperacion      | {“OperaciónEjemplo”, null, “<cadena de más de 255 caracteres>”} |
| valorAnalizado     | {“ValorEjemplo”, null, “<cadena de más de 255 caracteres>”}    |
| recurso            | {“RecursoEjemplo”, null, “<cadena de más de 255 caracteres>”}   |
| accion             | {“AccionEjemplo”, null, “<cadena de más de 255 caracteres>”}    |

**Cobertura elegida**  
Para esta prueba hemos elegido una cobertura each-use añadiendo la conjetura de errores.


**Casos de prueba**
| **tipoOperacion**         | **valorAnalizado**       | **recurso**            | **accion**            |
|---------------------------|--------------------------|-------------------------|-----------------------|
| OperaciónEjemplo          | ValorEjemplo            | RecursoEjemplo          | AccionEjemplo         |
| null                      | ValorEjemplo            | RecursoEjemplo          | AccionEjemplo         |
| <cadena de más de 255 caracteres> | ValorEjemplo | RecursoEjemplo          | AccionEjemplo         |
| OperaciónEjemplo          | null                    | RecursoEjemplo          | AccionEjemplo         |
| OperaciónEjemplo          | <cadena de más de 255 caracteres> | RecursoEjemplo | AccionEjemplo         |
| OperaciónEjemplo          | ValorEjemplo            | null                   | AccionEjemplo         |
| OperaciónEjemplo          | ValorEjemplo            | <cadena de más de 255 caracteres> | AccionEjemplo |
| OperaciónEjemplo          | ValorEjemplo            | RecursoEjemplo          | null                 |
| OperaciónEjemplo          | ValorEjemplo            | RecursoEjemplo          | <cadena de más de 255 caracteres> |
