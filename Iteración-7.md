Para la séptima iteración definimos la implementación del Grupo Funcional "Acceder a Metadatos"

# Requisitos
Realizado por Alejandro Rodríguez Saludador y Jun Hao Lin el 9/12.

Definimos un actor como Seguridad, que será el rol encargado de administrar los permisos de acceso para los distintos tipos de usuarios que requieren consultar los metadatos gestionados por la herramienta.

# Análisis
Realizado por Alejandro Rodríguez Saludador y Jun Hao Lin el 9/12.

* Interfaz: Tres clases interfaz (IU_AccesoMetadatos, IU_FiltrarMetadatos, IU_VisualizarMetadatos) que permiten al Usuario realizar las acciones necesarias, como acceder, filtrar y visualizar metadatos.
* Controlador: Dos clases controlador (ControlMetadatos), una para cliente y otra para servidor, que actúan como intermediario entre las interfaces de usuario y la capa de acceso a datos, validando y verificando las solicitudes de metadatos.
* Entidad: Una clase entidad (DAO_Metadatos) que administra la recuperación de los datos en la base de datos y se asegura de entregar la información correcta.

