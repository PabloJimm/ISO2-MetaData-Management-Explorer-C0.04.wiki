Cuando hablamos de la calidad del software, tenemos que ver con la norma ISO 25000. De
una manera más concreta estaremos utilizando de las divisiones, ISO 250Xn que habla sobre
el modelo de calidad de los productos de software.  
# Adecuación funcional
En esta característica se incluyen:
###  Integridad funcional  
 Podemos alcanzar esta calidad asegurando que las acciones que puede realizar el programa se corresponden con los requisitos funcionales.
### Corrección funcional  
 Para asegurar esto tenemos que demostrar que cada
característica que ofrece el sistema se realiza correctamente
# Fiabilidad 
La Capacidad de un sistema o componente para desempeñar las funciones especificadas, cuando se usa bajo unas condiciones y periodo de tiempo determinados sin interrupciones o fallos.  
Nosotros controlamos la fiabilidad de esta manera: 
### Capacidad de recuperación   
capacidad para recuperar los datos directamente afectados y reestablecer el estado deseado del sistema en caso de interrupción o fallo. Para ello nosotros tenemos una base de datos secundaria que es una copia de la original, esta hace la función de backup que remplazaria a la original en caso de ocurriese un problema.
### Tolerancia a fallos
Capacidad del sistema o componente para operar según lo previsto en presencia de fallos hardware o software. Nuestra aplicación implementa sentencias try-catch que capturan las posibles excepciones o situaciones de error y lanzan un mensaje de error discreto que, una vez cerrado, permite continuar con la operación normal de la aplicación.
# Seguridad
Capacidad de protección de la información y los datos de manera que las personas u otros productos tengan el grado de acceso a los datos adecuado a sus tipos y niveles de autorización, y para defenderse de los patrones de ataque de agentes malintencionados.  
### Confidencialidad  
Capacidad de asegurar que los datos solo son accesibles a aquellos con autorización para ello. Para poder cumplir esta característica el programa será distribuido únicamente a personas que tengan permiso para ello y además se implementara un login con autentificación y verificación e implementando una función de control de acceso según el rol.

### No repudio  
Capacidad de demostrar las acciones o eventos que han tenido lugar, de manera que dichas acciones o eventos no puedan ser repudiados posteriormente. Para ello usaremos una de las formas mas comunes para capturar esto, el uso de firmas digitales. Con esto creamos un vinculo único entre el autor y el documento o mensaje. La firma digital está vinculada tanto al documento como a la clave privada del firmante. Si el documento se modifica en cualquier forma después de haber sido firmado, el hash del documento cambiará y la firma ya no será válida.
Esto asegura que el firmante no solo no puede negar haber firmado, sino que también garantiza que el contenido no ha sido alterado después de la firma.
# Compatibilidad  
a compatibilidad es la capacidad de compartir información entre varios sistemas y realizar sus funciones. Gracias a utilizar una base de datos basada en mysql en la nube, otras aplicaciones que necesiten acceder a los datos generados por la aplicación podrán acceder sin problema bajo previa autorización por nuestra parte, incluso podrían añadir datos nuevos.
# Mantenibilidad 
Esta característica representa la capacidad del producto software para ser modificado efectiva y eficientemente, debido a necesidades evolutivas, correctivas o perfectivas.  
### Modularidad
Capacidad de un producto para evitar que los cambios en un componente afecten a otros componentes.  Para lograr esta característica utilizamos orientación a objetos y modelado multicapa, además repartimos el programa en módulos y submódulos que se realizaran entre si, de forma que podremos realizar variaciones en el código sin preocupación a un cambio no esperado.
# Eficacia de desempeño  
Esta característica representa el desempeño de un producto en la realización de sus funciones dentro de unos parámetros de tiempo y rendimiento especificados y con un uso eficiente de recursos (CPU, memoria, almacenamiento, energía...) utilizados bajo determinadas condiciones.  
### Comportamiento temporal  
Grado en que un producto realiza sus funciones de forma que el tiempo de respuesta y el ratio de rendimiento cumple los requisitos especificados. Para cumplir esta característica se realizo una gestión de optimización de código mediante pruebas y actualizaciones pertinentes en caso de código mal optimizado.
### Utilización de recursos  
Grado en que la cantidad y tipos de recursos utilizados por el producto al llevar a cabo su función bajo condiciones determinadas no exceden lo especificado. La utilización de recursos es el número de medios usados cuando se ejecuta el software en unas condiciones específicas. No se ha detectado anomalías de rendimiento en ninguna de las pruebas, todos los equipos hasta los que menos memoria tenían han ejecutado la aplicación sin agotar los recursos.
# Capacidad de uso
La usabilidad es la capacidad en la que un usuario interactúa de forma eficiente con el software. Para ello hemos citado a dos usuarios que no han codificado la aplicación para que la prueben y nos den feedback.  
### Reconocibilidad
La reconocibilidad es la capacidad por la que un usuario decide si el software cubre sus necesidades. En esta característica nos encontramos trabajando ya que aún no hay suficiente feedback por parte de los usuarios para saber si realmente las necesidades están cubiertas de forma amena y amigable para el usuario.

