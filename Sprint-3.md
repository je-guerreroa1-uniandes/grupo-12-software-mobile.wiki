# Diseño arquitectónico
 **Diagrama de contexto**

![Diagrama sin título (1)](https://user-images.githubusercontent.com/98714523/235327833-13939798-835f-44fb-8a94-76568fe88db1.jpg)

 **Diagrama de clases**

![ConceptualModel](https://user-images.githubusercontent.com/111666925/228713798-38146578-dc60-46c3-9ecf-5e466f2ec888.png)

 **Diagrama de paquetes**

![Diagrama de paquetes](https://github.com/je-guerreroa1-uniandes/grupo-12-software-mobile/assets/98714523/09c2a6a1-d8e2-486d-ab33-a7edd25d7225)

[Diagrama de paquetes](https://github.com/je-guerreroa1-uniandes/grupo-12-software-mobile/assets/98714523/0f8a6cf3-48d3-4c47-8beb-003c7afa370f)

 

# Estrategía de Pruebas

## 1.Aplicación Bajo Pruebas 
###  1.1. Nombre Aplicación: Vinyl 
### 1.2. Versión: 1.0 
### 1.3. Descripción:  

Vinyl es una plataforma móvil para la compra e intercambio de música en formato tradicional como los discos en vinilo nuevo o usados. Con el uso de la plataforma los coleccionistas aficionados y visitantes pueden conocer los vinilos disponibles usando para la búsqueda los filtros de nombre del álbum, del artista, de la casa discográfica o del género. Por cada uno de los vinilos la aplicación muestra, la información de los músicos, las canciones y, para los artistas, los premios que el artista ha recibido. Adicionalmente la aplicación permite al usuario con rol coleccionista comprar, vender o intercambiar álbumes.  

### 1.4.Funcionalidades Core: 

|id |Funcionalidad |Descripción|
|------------|---------|------------|
|1 |Consultar catálogo de álbumes |Esta funcionalidad  permite navegar el catálogo de los álbumes y elegir los albumes que interesen al usuario. |
|2 |Consultar la información detallada de un álbum |Esta funcionalidad permite al usuario visitante ver el detalle de un álbum para ampliar la información sobre él.| 
|3 |Consultar el listado de artistas |Esta funcionalidad permite al usuario usuario visitante ver el listado de artistas para escoger lo que más interesan. |
|4 |Consultar listado de coleccionistas |Esta funcionalidad permite al usuario visitante consultar el listado de coleccionistas para seleccionar el que más le interese.| 
|5 |Agregar álbum a coleccionista |Esta funcionalidad permite al usuario coleccionista agregar un álbum para poder venderlo o intercambiarlo.|
|6 |Agregar músicos a una banda |Esta funcionalidad permite al usuario coleccionista agregar músicos a una banda para actualizar su información |
|7 |Crear premios |Esta funcionalidad permite al usuario coleccionista crear nuevos premios para asociarlos a los artistas |
|8 |Agregar un premio a un artista |Esta funcionalidad permite al usuario coleccionista agregar un premio a un artista para actualizar su información.|

## 2.Contexto de la estrategia de pruebas 
## 2.1. Objetivos:
Con el objetivo de ejecutar la estrategia de pruebas para cada uno de los Sprint se realizará pruebas de extremo a extremo para validar el funcionamiento de la implementación de las historias de usuario comprometidas por medio de integración continua. 

1. Realizar pruebas de extremo a extremo de la aplicación de manera manual y documentar resultados. 

2. Ejecutar pruebas automáticas sobre la aplicación de acuerdo al listado de funcionalidades core comprometidas para el sprint. 

## 2.2. Duración de la iteración de pruebas :  
|Iteración	|Fecha inicio	|Fecha fin |
|-----------|---------------|----------|
|Iteración 1|	17/04/2023	|30/04/2023|
|Iteración 2|	02/05/2023	|14/05/2023|
|Iteración 3|	15/05/2023	|27/05/2023|

## 2.3. Presupuesto de pruebas: 
### 2.3.1. Recursos Humanos
|Recurso					|Experiencia																						|Disponibilidad|
|---------------------------|---------------------------------------------------------------------------------------------------|--------------|
|Daniela Báez Rincón		|Desarrollador Junior Kotlin con conocimiento en pruebas de extremo a extemo en aplicaciones web.	|8h|
|Paola Forero				|Desarrollador Junior Kotlin con conocimiento en pruebas de extremo a extemo en aplicaciones web.	|8h|
|John Guerrero				|Desarrollador de moviles con conocimiento en pruebas de extremo a extemo en aplicaciones moviles.	|8h|
|David F. Guerrero Vanegas	|Desarrollador Junior Kotlin con conocimiento en pruebas de extremo a extemo en aplicaciones web.	|8h|..

### 2.3.2. Recursos Computacionales 

|Tipo	    |Caracteristicas|
|-----------|---------------|
|Portatil   |RIZEN 7 5000 SERIES- RAM 24GB - Disco SSD 1TB SO. WINDOWS 10 HOME	|
|Desktop    |AMD A6-3650 APU with Radeon(tm) HD Graphics   2.60 GHz - RAM 8 Gb - SSD 512 Mb - S.O. Windows 10 Pro |           
|Laptop     |Intel(R) Core(TM) i7-10510U CPU @ 1.80GHz   2.30 GHz - RAM 8GB - SO. Windows 11	| 
|MacBook Pro|Apple M1 Pro 10 Cores 3.22GHz - RAM 16GB - Disco SSD 1.5TB - MacOS Ventura 13.3.1|

### 2.3.3. Recursos Económicos para la contratación de servicios/personal: 

No se realiza contratación de terceros dado que los integrantes del equipo ejecutaran cada uno de los roles para llevar a cabo el proyecto.

## 2.4. TNT (Técnicas, Niveles y Tipos) de pruebas: 

|NIVEL|TIPO|TÉCNICA|OBJETIVO|
|-----|----|-------|--------|
|Sistema|Funcional|Pruebas de estremo a extremo manuales|1|
|Sistema|Funcional|Pruebas de estremo a extremo automaticas|2|

## 2.5. Distribución de Esfuerzo 

De acuerdo a cada actividad descrita en la siguiente tabla el integrante del equipo las  ejecutara en el orden propuesto tomando 32 horas del personal en total durante la iteración con duración de dos semanas para cumplir el proeycto. 

|Semana | Duración | Total horas semanal|Actividad|
|-- | -- | --|--|
|1 | 2h |16| Definir estrategia de pruebas|
|1 | 2h |16| Definir pruebas E2E para las historias de usuario del sprint|
|2 | 2h |16| Realizar pruebas E2E para las historias de usuario del sprint|
|2 | 2h |16| Analizar los resultados de las pruebas E2E para las historias de usuario del sprint|

# Inventario de Pruebas

### Ambiente de Pruebas

|id |Caracteristicas|
|------------|---------|
|AP01|Emulador Pixel 6 API 33 / Intel Core i7 - RAM 16GB - Disco SSD 1TB / Windows 10 Home Single Language 22 H2

### Escenario de Pruebas

|id |Funcionalidad|Técnica|Tipo|Ambiente de pruebas|
|------------|---------|---------|---------|---------|
|[ESC008](ESC008)|HU12 Agregar  músicos a una  banda                 |Pruebas E2E manuales|Funcional|AP01|
|[ESC009](ESC009)|HU13  Crear premios                                 |Pruebas E2E manuales|Funcional|AP01|

### Micro-optimizaciones

|Herramienta     | 
|----------------|
|Sonar Cloud     |

Se ejecuto la herramienta de análisis estático del código para revisar las mejorar a realizar. 

|6 |Code Smell |
|----|--------------|

Antes _**Albums **_
![Before_Sonar](https://github.com/je-guerreroa1-uniandes/grupo-12-software-mobile/assets/98714523/08114e63-ede5-4786-bea3-7801e777e965)


## Optimización: Eliminación de recursos no utilizados.

Se realiza eliminación imports no utilizados para el servicio de _**Albums **_al revisar la herramienta Sonor Cloud ya no se observan los Code smell correspondientes a _**Albums **_, se observan nuevos de banda debido al cargue de una nueva HU.

Ejemplo eliminación de recurso no utilizado en _**Albums **_:
![1 Ajuste](https://github.com/je-guerreroa1-uniandes/grupo-12-software-mobile/assets/98714523/c07aa7b8-434b-495c-a01b-cb6add30a9fc)

Resultado despues de la micro-optimización sobre _**Albums **_

![After_MicroOptimizacion](https://github.com/je-guerreroa1-uniandes/grupo-12-software-mobile/assets/98714523/c2d592be-cf27-4528-a07c-4d8552ca4b4a)
