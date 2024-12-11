Para la novena iteración definimos la implementación del Grupo funcional "Proponer Datos"

# Requisitos
Realizado por Alejandro Rodríguez Saludador y Jun Hao Lin el 9/12.

Definimos un actor como Implicado, que será el encargado de proponer nuevos datos que puedan ser incorporados en el sistema, siguiendo las políticas de calidad y seguridad establecidas.  

# Análisis
Realizado por Alejandro Rodríguez Saludador y Jun Hao Lin el 9/12.

Continuamos con el uso de Diagrama de Comunicación:
* Interfaz: Tres clases interfaz (IU_ProponerDatos, IU_VerPropuestas, IU_EditarPropuesta) que permiten al Implicado realizar las acciones necesarias, como proponer nuevos datos, ver un listado de las propuestas, y modificar las propuestas enviadas.
* Controlador: Dos clases controlador (ControlPropuesta), una para cliente y otra para servidor, que actúan como intermediario entre las interfaces de usuario y la capa de acceso a datos, validando y verificando la validez de las propuestas.
* Entidad: Una clase entidad (DAO_Propuestas) que registra las propuestas en la base de datos, almacenando la información enviada por el actor y manteniendo un historial de todas las propuestas realizadas.



![Diagrama de Comunicación (GF9)](https://github.com/user-attachments/assets/b5904326-47ff-44cf-aec1-a895db628518)

# Diseño
Realizado por Alejandro Muñoz González y Daniel Sánchez Rodriguez el día 11/12.
![image](https://github.com/user-attachments/assets/4e5cb556-c266-43e3-832d-9654e43505bf)
# Implementación 
Realizado por Alejandro Muñoz González y Daniel Sánchez Rodríguez el día 11/12.

Se han creado e integrado en el proyecto, a partir del diagrama de diseño, las siguientes clases:

## Cliente
**Capa de Presentación**  
* IU_ProponerDatos
* IU_VerPropuestas
* IU_EditarPropuesta

## Servidor
**Capa de Dominio**  
* ControlPropuestaCliente
* ControlPropuestaServidor
* Propuestas

**Capa de Persistencia**  
* DAO_Propuestas

