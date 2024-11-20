Para la primera iteración definimos la implementación del Grupo funcional "Login" tanto como para cliente como para servidor.
# Requisitos
Realizado por Pablo Jimenez Parada y George Felician Soldubanu el dia 16/11.  

Definimos un actor general que definimos como "User" que será el encargado de realizar el login.  
Una vez accedido al sistema se asignara uno de los roles: propietario, implicado, Gestor de Calidad y gestor de seguridad. Cada uno con acceso a apartados únicos de ese Rol. 

Al usuario se le solicitara el correo y contraseña para validar su autentificación.
En el caso del propietario, una vez completada la primera validación (Correo y contraseña) también se le pedirá una clave Única, esto con la intención de reforzar la seguridad.
# Análisis
Realizado por Pablo Jimenez Parada y George Felician Soldubanu el día 16/11.  
El diagrama realizado para el análisis es el Diagrama de Comunicación:
* Actor: Se le pedirá introducir sus datos para comenzar el proceso.
* Interfaz: Interfaz donde se le permitirá al actor introducir sus datos, una vez reciba por parte del controlador los resultados, los mostrara al usuario.
* Controlador: Recibirá la petición de inicio enviada por la interfaz y actuara.
* Entity: Esta entidad, una vez recibida la petición de validación, accederá a la base da datos del sistema, tras esto devolvera el resultado de la validación al controlador.  
![Diagrma Comunicacion Login (GF1) ](https://github.com/user-attachments/assets/ec4e9bbd-b9c8-42e9-b79c-388350ba8899)
# Diseño 
Realizado por Jun Hao Lin y Alejandro Rodríguez Saludador el día 17/11.

![image](https://github.com/user-attachments/assets/29dcd79a-ed93-469a-a1b2-a6b58cbf81d5)
![image](https://github.com/user-attachments/assets/875454f9-0fe2-4e14-8105-a827a763ab73)
![image](https://github.com/user-attachments/assets/cb86795a-1e6b-4e52-88f3-b89af82099f7)
# Implementación
Realizado por Jun Hao Lin y Alejandro Rodríguez Saludador el día 18/11.

Se han creado e integrado en el proyecto, a partir del diagrama de diseño, las siguientes clases:

## Cliente
**Capa de Presentación**
* IU_Login

## Servidor
**Capa de Dominio**
* Cliente
* DAO_User
* Controlador_Login

**Capa de Persistencia**
* Servidor

# Testing
Realizado por Daniel Sánchez Rodríguez y Alejandro Muñoz González a 20/11.

Las pruebas de la primera iteración fueron realizadas después de la formación en testing, que hizo que el equipo generase en primer momento un informe de pruebas, en el que se incluyen los parámetros analizados, los posibles valores de entrada, la cobertura elegida y los casos de prueba. A continuación, se muestran extractos del archivo que muestran este informe:  
   
**Parámetros analizados**
| Variable| Tipo de Dato  |
|------------|------------|
| Username   | String |
| Password   | String |


**Posibles valores de entrada**
       
| PARÁMETROS | VALORES DE PRUEBA                           |
|------------|--------------------------------------------|
| Username   | {Pablo, null, <cadena de más de 255 caracteres>} |
| Password   | {123$3245ABC, null, <cadena de más de 255 caracteres>} |


**Cobertura elegida**  
Para esta prueba hemos elegido una cobertura paire-wise añadiendo la conjetura de errores.


**Casos de prueba**
| Username                        | Password                        |
|---------------------------------|---------------------------------|
| Pablo                           | 123$3245ABC                    |
| Pablo                           | null                            |
| Pablo                           | <cadena de más de 255 caracteres> |
| Null                            | 123$3245ABC                    |
| Null                            | null                            |
| Null                            | <cadena de más de 255 caracteres> |
| <cadena de más de 255 caracteres> | 123$3245ABC                    |
| <cadena de más de 255 caracteres> | null                            |
| <cadena de más de 255 caracteres> | <cadena de más de 255 caracteres> |



