## Background
El background es el encargado de recibir lo que se digita en el omnibox y mandar esta información a la base de datos. Al seleccionar alguna de las sugerencias o enviar los caracteres que se introdujeron, este toma esos datos, los compara con los que se encuentra en la base de datos y segun la respuesta que reciba hace un request a el API de YouTube y le envia una respueste

## Main
El main es el que controla la interfaz gráfica de usuario, tiene la lógica de todos los botones y las funcionalidades de estas. Este archivo está escuchando cualquier información que le envíe el background. La información que recibe es el ID del video de YouTube. Con esto el main hace una solicitud a un API y encuentra todos los datos de la canción que debe mostrar.

## localhost
Este está compuesto por el server que contiene el API local y el server de mysql. El API local es el que recibe los request del navegador y luego los redirije al server de mysql, que es el encargado de hacer las solicitudes a la base de datos.