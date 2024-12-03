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

# Testing
Realizado por Jun Hao Lin y Alejandro Rodríguez Saludador a 03/12. 
   
Las pruebas de la cuarta iteración se llevaron a cabo tras la formación en testing, lo que permitió al equipo generar un nuevo informe de pruebas. En este informe se detallan los parámetros analizados, los posibles valores de entrada, la cobertura elegida para esta iteración y los casos de prueba correspondientes. A continuación, se presentan extractos del archivo que reflejan este informe:



**Parámetros analizados**
#### Clase "Reporte"
| Variable| Tipo de Dato  |
|------------|------------|
| id   | int |
| titulo   | String |
| contenido | String |
| fechaCreacion   | Date |
| estado   | String |
| attribute   | |

#### Clase "Solicitud"
| Variable| Tipo de Dato  |
|------------|------------|
| id   | int |
| descripcion   | String |
| estado | String |
| attribute   |  |


**Posibles valores de entrada**
#### Clase "Reporte"
| **Atributo**     | **Valores de Prueba**                                        |
|-------------------|-------------------------------------------------------------|
| id               | {1, null, -1}                                               |
| titulo           | {“TítuloEjemplo”, null, “<cadena de más de 255 caracteres>”} |
| contenido        | {“ContenidoEjemplo”, null, “<cadena de más de 255 caracteres>”} |
| fechaCreacion    | {“2024-12-01”, null}                                        |
| estado           | {“En progreso”, null, “<cadena de más de 255 caracteres>”}   |
| attribute        | {“AtributoVálido”, null}                                    |

#### Clase "Solicitud"
| **Atributo**     | **Valores de Prueba**                                        |
|-------------------|-------------------------------------------------------------|
| id               | {1, null, -1}                                               |
| descripcion      | {“DescripciónEjemplo”, null, “<cadena de más de 255 caracteres>”} |
| estado           | {“En progreso”, null, “<cadena de más de 255 caracteres>”}   |
| attribute        | {“AtributoVálido”, null}                                    |


**Cobertura elegida**  
Para esta prueba hemos elegido una cobertura each-use añadiendo la conjetura de errores.


**Casos de prueba**
#### Clase "Reporte"
| **id** | **titulo**               | **contenido**            | **fechaCreacion** | **estado**    | **attribute**       |
|--------|--------------------------|--------------------------|-------------------|---------------|---------------------|
| 1      | TítuloEjemplo            | ContenidoEjemplo         | 2024-12-01        | En progreso   | AtributoVálido      |
| null   | TítuloEjemplo            | ContenidoEjemplo         | 2024-12-01        | En progreso   | AtributoVálido      |
| -1     | TítuloEjemplo            | ContenidoEjemplo         | 2024-12-01        | En progreso   | AtributoVálido      |
| 1      | null                     | ContenidoEjemplo         | 2024-12-01        | En progreso   | AtributoVálido      |
| 1      | <cadena de más de 255 caracteres> | ContenidoEjemplo | 2024-12-01        | En progreso   | AtributoVálido      |
| 1      | TítuloEjemplo            | null                     | 2024-12-01        | En progreso   | AtributoVálido      |
| 1      | TítuloEjemplo            | <cadena de más de 255 caracteres> | 2024-12-01 | En progreso   | AtributoVálido      |
| 1      | TítuloEjemplo            | ContenidoEjemplo         | null              | En progreso   | AtributoVálido      |
| 1      | TítuloEjemplo            | ContenidoEjemplo         | 2024-12-01        | null          | AtributoVálido      |
| 1      | TítuloEjemplo            | ContenidoEjemplo         | 2024-12-01        | En progreso   | null                |

#### Clase "Solicitud"
| **id** | **descripcion**          | **estado**              | **attribute**       |
|--------|--------------------------|-------------------------|---------------------|
| 1      | DescripciónEjemplo       | En progreso            | AtributoVálido      |
| null   | DescripciónEjemplo       | En progreso            | AtributoVálido      |
| -1     | DescripciónEjemplo       | En progreso            | AtributoVálido      |
| 1      | null                     | En progreso            | AtributoVálido      |
| 1      | <cadena de más de 255 caracteres> | En progreso    | AtributoVálido      |
| 1      | DescripciónEjemplo       | null                   | AtributoVálido      |
| 1      | DescripciónEjemplo       | <cadena de más de 255 caracteres> | AtributoVálido |
| 1      | DescripciónEjemplo       | En progreso            | null                |


  

