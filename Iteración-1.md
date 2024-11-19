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

![Diagrma Comunicacion Login (GF1) ](https://github.com/user-attachments/assets/cae64d01-c748-45be-9106-38ce7778c549)

