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

