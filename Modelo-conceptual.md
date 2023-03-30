## Modelo conceptual

![ConceptualModel](https://user-images.githubusercontent.com/111666925/228713798-38146578-dc60-46c3-9ecf-5e466f2ec888.png)

|CONCEPTO      |DESCRIPCIÓN|
---------------|------------|
|Album         |Disco musical|
|ALBUM_STATUS  |Enumeración del estado de un álbum (Active, Inactive)|
|Collector     |Coleccionista registrado en la aplicación que puede publicar y comentar álbumes|
|CollectorAlbum|Clase de asociación entre el coleccionista y el álbum. Contiene información sobre los álbumes de coleccionista para venta o intercambio, en particular el precio y el estado (disponible o no disponible)|
|Comment       |Clase de asociación entre el coleccionista y el álbum. Contiene información sobre el contenido del comentario y el rating del álbum|
|GENRE         |Enumeración de los géneros musicales (Classical, Salsa, Rock, Folk)|
|Performer     |Artista que puede ser bien o una banda (Band) o un músico (Musician)|
|PerformerPrize|Clase de asociación entre el artista y el premio. Guarda información sobre la fecha en la cual se le otorga el premio al artista|
|Prize         |Premio que es otorgado por una organización a un artista|
|RECORD_LABEL  |Enumeración de los sellos discográficos (Sony Music, EMI, Discos Fuentes, Elektra, Fania Record)|
|Track         |Pista musical del álbum|



## Infraestructura

Para el desarrollo del proyecto se cuenta con la siguiente infraestructura:



## API REST

Los servicios que usará el front son provistos por un API REST que está previamente desarrollado. Las herramientas en las cuales está construido son:
|ELEMENTO                |HERRAMIENTA|
|------------------------|-----------|
|Base de datos           |Postgres   |
|Framework               |Nest.js    |
|Lenguaje de programación|Typescript|
|Repositorio             |https://github.com/TheSoftwareDesignLab/BackVynils|



### Documentación del API
![DTO-Model-API](https://user-images.githubusercontent.com/111666925/228716970-7917d523-5305-4315-b152-d4a03afc6f06.png)

