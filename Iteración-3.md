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

