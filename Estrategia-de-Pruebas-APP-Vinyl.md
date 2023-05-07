# Estrategia de Pruebas 

## 1.Aplicación Bajo Pruebas 
### 1.1. Nombre Aplicación: Vinyl 
### 1.2. Versión: 1.0 
### 1.3. Descripción:  

Vinyl es una plataforma móvil para la compra e intercambio de música en formato tradicional como los discos en vinilo nuevo o usados. Con el uso de la plataforma los coleccionistas aficionados y visitantes pueden conocer los vinilos disponibles usando para la búsqueda los filtros de nombre del álbum, del artista, de la casa discográfica o del género. Por cada uno de los vinilos la aplicación muestra, la información de los músicos, las canciones y, para los artistas, los premios que el artista ha recibido. Adicionalmente la aplicación permite al usuario con rol coleccionista comprar, vender o intercambiar álbumes.

### 1.4. Funcionalidades Core: 


|ID                            | FUNCIONALIDAD                |DESCRIPCION                   |
|----------------------------- |----------------------------- |----------------------------- |
|1 |Consultar catálogo de álbumes  |Consultar catálogo de álbumes  |Esta funcionalidad  permite navegar el catálogo de los álbumes y elegir los albumes que interesen al usuario. |
|2|Consultar la información detallada de un álbum |Esta funcionalidad permite al usuario visitante ver el detalle de un álbum para ampliar la información sobre él. |
|3|Consultar el listado de artistas |Esta funcionalidad permite al usuario usuario visitante ver el listado de artistas para escoger lo que más interesan. |
|4|Consultar listado de coleccionistas |Esta funcionalidad permite al usuario visitante consultar el listado de coleccionistas para seleccionar el que más le interese. |
|5|Agregar álbum a coleccionista |Esta funcionalidad permite al usuario coleccionista agregar un álbum para poder venderlo o intercambiarlo |
|6|Agregar músicos a una banda |Esta funcionalidad permite al usuario coleccionista agregar músicos a una banda para actualizar su información |
|7|Crear premios |Esta funcionalidad permite al usuario coleccionista crear nuevos premios para asociarlos a los artistas |
|8|Agregar un premio a un artista |Esta funcionalidad permite al usuario coleccionista agregar un premio a un artista para actualizar su información |


### 1.5. Diagrama de Arquitectura:  
https://github.com/je-guerreroa1-uniandes/grupo-12-software-mobile/wiki/Sprint-1

## 2.Contexto de la estrategia de pruebas

### 2.2 Objetivos

Con el objetivo de ejecutar la estrategia se realizaran pruebas de extremo a extremo para validar el funcionamiento correcto de la implementación de las historias de usuarios para el primer sprint en la aplicación Vynils por medio de integración continua y el uso de pruebas de unidad.

1. Realizar pruebas de unidad en la aplicación Vynils para validar el despliegue de las historias de usuario correspondientes para el sprint.
2. Ejecutar y documentar pruebas de extremo a extremo manuales de acuerdo al listado de funcionalidades presentados.

## 2.2. Duración de la iteración de pruebas





## PRUEBAS EXPLORATORIAS								
| | |
| ----------------------------- | ------------------------------------------------------------------------------------------------------ |
| Aplicación bajo pruebas (APB) | Vinyls|
|      Versión/Hash commit      |Versión 1.0 |
|      Ambiente de pruebas      |Pixel 6 Pro API 22|


## Escenarios de pruebas ejecutados

| Identificador de la prueba | Fecha <br>(dd/mm/aaaa) | Autor/Tester | Funcionalidad | Requerimiento<br>(Func., No func.) | Tipo de escenario<br>(Positivo, Negativo, Mix) | Nombre del escenario | Enlace a video de la prueba | Errores encontrados<br> (Id de las incidencias) |
| -------------------------- | ---------------------- | ------------ | ------------- | ---------------------------------- | ---------------------------------------------- | -------------------- | --------------------------- | ----------------------------------------------- |
|HU01|29/04/2023|John Guerrero|Consultar catálogo de álbumes|Funcional|Positivo|Visualizar albumes como listado.|[Video](https://user-images.githubusercontent.com/111321588/235278833-12b78ffd-20bc-4da9-bd99-7f645392686a.mp4)|Ninguno|
|HU01|29/04/2023|John Guerrero|Consultar catálogo de álbumes|Funcional|Positivo|Visualizar imagen de cover de album.|[Video](https://user-images.githubusercontent.com/111321588/235279046-6e088d0b-6c8f-4d00-8342-dfdbad86bb99.mp4)|Ninguno|
|HU01|29/04/2023|John Guerrero|Consultar catálogo de álbumes|Funcional|Positivo|Visualizar el nombre del álbum.|[Video](https://user-images.githubusercontent.com/111321588/235279142-ffc1c203-861b-4d73-9eb3-1965b55c3dec.mp4)|Ninguno|
|HU02|29/04/2023|Paola Forero|Consultar la información detallada de un álbum|Funcional|Positivo|Visualizar el nombre del álbum.|[Video](https://user-images.githubusercontent.com/111321588/235279340-76b3f5af-58b3-4c2e-ba90-baee8579dba4.mp4)|Ninguno|
|HU02|29/04/2023|Paola Forero|Consultar la información detallada de un álbum|Funcional|Positivo|Visualizar la descripción del álbum.|[Video](https://user-images.githubusercontent.com/111321588/235279464-954af1e8-84c9-4517-9ded-c4ee7a4689ab.mp4)|Ninguno|
|HU03|27/04/2023|Daniela Báez Rincón|Consultar el listado de artistas|Funcional|Positivo|Visualizar los artistas como listado.|[Video](https://user-images.githubusercontent.com/111321588/234756568-6be5dd10-2eec-4f04-bc36-b3d7d8d2f159.mp4)|Ninguno|
|HU03|27/04/2023|Daniela Báez Rincón|Consultar el listado de artistas|Funcional|Positivo|Visualizar el nombre del artista.|[Video](https://user-images.githubusercontent.com/111321588/234756439-849e5923-98cc-4a54-ad6b-95f6940f71f1.mp4)|Ninguno|
|HU07|29/04/2023|David Fernando Guerrero Vanegas|Crear un álbum|Funcional|Positivo|Visualizar el formulario para la creación del álbum|[Video](https://user-images.githubusercontent.com/111321588/235279726-3982b8b0-cc63-417d-b7dd-0e56a01f742d.mp4)|Ninguno|
|HU11|29/04/2023|Paola Forero|Agregar álbum a coleccionista|Funcional|Positivo|Agregar un albúm a coleccionista.|[Video](https://user-images.githubusercontent.com/111321588/235280731-41366274-4754-468a-8a96-093bd51b1e63.mp4)|Ninguno|
|HU12|29/04/2023|David Fernando Guerrero Vanegas|Agregar músicos a una banda|Funcional|Positivo|Agregar músicos a una banda.|[Video](https://user-images.githubusercontent.com/111321588/235280023-5b118361-dc72-4ea4-8a9e-6ef7854738b8.mp4)|Ninguno|
|HU13|27/04/2023|Daniela Báez Rincón|Crear premios|Funcional|Positivo|Visualizar el formulario para la creación del premio.|[Video](https://user-images.githubusercontent.com/111321588/234757320-570fc170-8f5d-4dc1-9145-c35f974cf8aa.mp4)|Ninguno|
|HU14|28/04/2023|John Guerrero|Agregar un premio a un artista|Funcional|Positivo|Agregar un premio a un artista.|[Video](https://user-images.githubusercontent.com/111321588/235280824-7b9a9f42-3134-43a7-be75-c17736a36b7f.mp4)|Ninguno| 