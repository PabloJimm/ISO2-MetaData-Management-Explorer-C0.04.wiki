Para la octavaiteración definimos la implementación del Grupo Funcional "Solicitar Informe de Calidad de los Datos"

# Requisitos
Realizado por Alejandro Rodríguez Saludador y Jun Hao Lin el 9/12.

Definimos un actor como Implicado, que será el encargado de solicitar informes detallados sobre la calidad de los datos gestionados por la herramienta.  

# Análisis
Realizado por Alejandro Rodríguez Saludador y Jun Hao Lin el 9/12.

Continuamos con el uso de Diagrama de Comunicación:
* Interfaz: Tres clases interfaz (IU_SolicitarInforme, IU_VerEstadoSolicitud, IU_VisualizarInforme) que permiten al Implicado realizar las acciones necesarias, como solicitar un informe de calidad de datos, ver el estado de la solicitud y visualizarla.
* Controlador: Dos clases controlador (ControlCalidad), una para cliente y otra para servidor, que actúan como intermediario entre las interfaces de usuario y la capa de acceso a datos, recogiendo las solicitudes de los Implicados y generando el informe de calidad de datos.
* Entidad: Una clase entidad (DAO_InformeCalidad) que interactúa con la base de datos para recopilar la información necesaria sobre la calidad de los datos y preparar un informe detallado que sea enviado al controlador.



![Diagrama de comunicación (GF8)](https://github.com/user-attachments/assets/6f5894ea-e270-4cc5-a50e-4e2a54b3c1db)

# Diseño
Realizado por Alejandro Muñoz González y Daniel Sánchez Rodriguez el día 11/12.
![image](https://github.com/user-attachments/assets/d1162e9b-9122-4f9a-81e1-64ab9dbac8df)
# Implementación 
Realizado por Alejandro Muñoz González y Daniel Sánchez Rodríguez el día 11/12.

Se han creado e integrado en el proyecto, a partir del diagrama de diseño, las siguientes clases:

## Cliente
**Capa de Presentación**  
* IU_SolicitarInforme
* IU_VerEstadoSolicitud
* IU_VisualizarInforme

## Servidor
**Capa de Dominio**  
* ControlCalidadServidor
* ControlCalidadCliente
* Calidad

**Capa de Persistencia**  
* DAO_InformeCalidad

