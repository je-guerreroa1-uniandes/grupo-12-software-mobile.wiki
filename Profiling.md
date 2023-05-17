## Análisis de recursos y memoria en la aplicación

### Inicio de la aplicación

![Screenshot 2023-05-16 at 6 24 19 AM](https://github.com/je-guerreroa1-uniandes/grupo-12-software-mobile/assets/98400664/a13bec84-58af-451b-bd91-65bd6033c558)

> La aplicación comienza en 90Mb

### Inicio de actividad principal
![Screenshot 2023-05-16 at 6 24 27 AM](https://github.com/je-guerreroa1-uniandes/grupo-12-software-mobile/assets/98400664/733847e7-3033-49ed-b1e6-8b6e54e6226e)

> La aplicación comienza en 90Mb, pero al llegar a la vista principal sube a 150Mb. Con 5 elementos en la vista, se produce un incremento en el procesamiento, luego de recibir el contenido solicitado al Backend

###
![Screenshot 2023-05-16 at 6 24 44 AM](https://github.com/je-guerreroa1-uniandes/grupo-12-software-mobile/assets/98400664/8788f4f1-7f49-48fc-b4af-8c2f86a4cb7d)

### Ingresar a detalle de album
![Screenshot 2023-05-16 at 6 25 28 AM](https://github.com/je-guerreroa1-uniandes/grupo-12-software-mobile/assets/98400664/8b08e055-5121-4f70-9346-f8fa35f12062)

> El ingreso al detalle de un álbum, no representa un incremento significativo en el uso de recursos, dado que el Home queda suspendido. Se evidencia el uso de recursos en la animación de carga de la imagen.

### 
![Screenshot 2023-05-16 at 6 25 44 AM](https://github.com/je-guerreroa1-uniandes/grupo-12-software-mobile/assets/98400664/cf898189-3167-4473-944a-7226b3cdd263)

### Retorno a home
![Screenshot 2023-05-16 at 6 26 23 AM](https://github.com/je-guerreroa1-uniandes/grupo-12-software-mobile/assets/98400664/9b9ce0ff-625c-4544-97df-0f5446214941)

> Se evidencia como el sistema operativo recupera los recursos que ya no se están utilizando por la actividad de detalle para álbum.
###
![Screenshot 2023-05-16 at 6 26 43 AM](https://github.com/je-guerreroa1-uniandes/grupo-12-software-mobile/assets/98400664/8cf1edb0-553a-4af9-8038-de93bbf4c0a3)

### Creación de album
![Screenshot 2023-05-16 at 6 27 56 AM](https://github.com/je-guerreroa1-uniandes/grupo-12-software-mobile/assets/98400664/8e936d4b-ac15-489f-8303-01c77f9771b8)

###
![Screenshot 2023-05-16 at 6 28 17 AM](https://github.com/je-guerreroa1-uniandes/grupo-12-software-mobile/assets/98400664/31ea3092-4b42-47e5-93bd-c1e4eac691b0)

###
![Screenshot 2023-05-16 at 6 28 40 AM](https://github.com/je-guerreroa1-uniandes/grupo-12-software-mobile/assets/98400664/d6401acc-30f8-4c24-ba50-0351fa6866d7)

### Ingreso a otras secciones del Tab bar
![Screenshot 2023-05-16 at 6 29 15 AM](https://github.com/je-guerreroa1-uniandes/grupo-12-software-mobile/assets/98400664/336d184a-d278-4a6b-8d18-7e16db07c198)

> Al comenzar a navegar entre las opciones del Tab bar, se puede apreciar el incremento en el uso de recursos, con respecto a la cantidad de elementos gráficos que presenta cada uno de los fragmentos en el homeActivity. Se podría pensar en reutilizar un recyclerView para estas vistas, dado que el funcionamiento es similar entre sí.

###
![Screenshot 2023-05-16 at 6 29 32 AM](https://github.com/je-guerreroa1-uniandes/grupo-12-software-mobile/assets/98400664/41dadef5-7be6-435a-8821-0491afe4f91f)

###
![Screenshot 2023-05-16 at 6 30 17 AM](https://github.com/je-guerreroa1-uniandes/grupo-12-software-mobile/assets/98400664/84da8a03-bc13-4b3f-b6ac-b7e19973949a)

###
![Screenshot 2023-05-16 at 6 30 35 AM](https://github.com/je-guerreroa1-uniandes/grupo-12-software-mobile/assets/98400664/73ffb1eb-4b15-4fb1-9e17-491f047fa3a7)
