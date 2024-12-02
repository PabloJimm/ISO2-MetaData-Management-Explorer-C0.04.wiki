Para la cuarta iteración definimos la implementación del Grupo Funcional "Realizar Reportes"  
# Requisitos  
Realizado por Alejandro Muños González y Daniel Sánchez Rodríguez el día 27/11.  

Definimos un actor como Gestor Calidad que será el rol encargado de poder elaborar los informes de calidad de datos sobre los mapas de activos de datos a quien lo solicite.

# Análisis
Realizado por Alejandro Muños González y Daniel Sánchez Rodríguez el día 27/11.  

* Interfaz: Tres clases interfaz (IU_GenerarReporte, IU_ConsultarSolicitudes, IU_VerDetallesReporte) que permiten al Gestor Calidad realizar las acciones necesarias, como generar informes, consultar solicitudes y visualizar detalles.

* Controlador: Dos clases controlador (ControlInformes), una para cliente y otra para servidor, que actúan como intermediario entre las interfaces de usuario y la capa de acceso a datos, procesando las solicitudes recibidas.

* Entity: Una clase entidad (DAO_Informes) encargada de actualizar la base de datos con los cambios realizados según las acciones del sistema.

![image](https://github.com/user-attachments/assets/ea6c97f4-90c7-4d15-a45c-1dda3a80b518)

# Diseño 
Realizado por Pablo Jiménez Parada y George Felician Soldubanu el día 30/11.
![DiseñoIt4](https://github.com/user-attachments/assets/e9c77dce-a568-42e5-a913-fb2ef7969517)

# Implementación 
Realizado por Pablo Jiménez Parada y George Felician Soldubanu el día 2/12.  

Se han creado e integrado en el proyecto, a partir del diagrama de diseño, las siguientes clases:

## Cliente
**Capa de Presentación**  
* IU_GenerarReporte
* IU_ConsultarSolicitudes
* IU_VerDetallesReporte
## Servidor
**Capa de Dominio**  
* ControlInformesCliente
* ControlInformesServidor
* Reporte
* Solicitud  

**Capa de Persistencia**  
* DAO_Informes




  

