![portada](https://github.com/hanaiga/LTAW-Practicas/blob/main/P0/Wiki/portada%20wiki.jpg?raw=true)


# Índice 
* [Documentación técnica](https://github.com/hanaiga/LTAW-Practicas/wiki/Practica-1#documentaci%C3%B3n-t%C3%A9cnica)
* [Manual de usuario](https://github.com/hanaiga/LTAW-Practicas/wiki/Practica-1/_edit#manual-de-usuario)
* [Mejoras](https://github.com/hanaiga/LTAW-Practicas/wiki/Practica-1/_edit#mejoras)
* [Enlaces](https://github.com/hanaiga/LTAW-Practicas/wiki/PRACTICAS---LTAW#enlaces)
* [Licencia](https://github.com/hanaiga/LTAW-Practicas/wiki/PRACTICAS---LTAW#licencia)

# Documentación técnica 
Buenas! 
En el siguiente [enlace](https://github.com/hanaiga/LTAW-Practicas/tree/main/P3) puedes encontrar todos los ficheros que nos permitieron crear nuestra aplicación.  

Para crear nuestra tienda hemos tenido que desarrollar tanto el front-end (cliente) como el back-end (servidor).

## Front-end
Los ficheros que hemos creado se encuentran en la carpeta public y en este caso tenemos:
  
* **index.html** --> la página principal del chat
* **estilo.css** --> la hoja de estilo del chat 
* **fondo3.jpg** --> imagen del fondo del chat
* **letra.tff** -->  la fuente usada para el título principal
* **Notificacion.oga** --> el sonido usado para la notificación de mensaje
  
Vamos a profundizar un poco mas en la página principal -> index.html
* Head 
1. Establecemos el título que va a aparecer en la página principal
2. Aquí definimos la hoja de estilo estilo.css
3. Cargamos las bibliotecas de socket.io
4. Definimos el JavaScript del cliente, es decir, cliente.js
* Body  
1. Definimos un display donde van a ir apareciendo los mensajes
2. Definimos un cuadro donde vamos a poder introducir los mensajes


## Back-end
En este caso nos entramos en el desarrollo del servidor, para ello, hemos creado un fichero de JavaScript llamado server.js que nos va a permitir ejecutar el chat. 

En Resumen, en el servidor (server.js) hacemos lo siguiente:
1. Importamos los módulos http, express, colors y socket.io.
2. Establecemos el puerto del servidor
3. Creamos la aplicacion web con express y se la asociamos a un servidor http.
4. Creamos un servidor websocket asociado al servidor web. 
5. Definimos los recursos que se van a solicitar, en este caso solo el raíz. 
6. gestionamos los diferentes eventos de socket.io.
  
Aquí puedes ver el código entero con mas explicaciones. 

Aquí puedes visualizar el código desarrollado:  
![server1](https://github.com/hanaiga/LTAW-Practicas/blob/main/P1/p1-1.png)
![server2](https://github.com/hanaiga/LTAW-Practicas/blob/main/P1/p1-2.png)

# Manual de usuario 
Ya sabemos todo lo necesario para poner en marcha nuestra tienda, vamos a por ello!
1. Lo primero que tenemos que hacer es abrir un terminar y activar el servidor con el siguiente comando: **node tienda.js**
2. Abrimos un navegador y nos conectamos a nuestra ip local 127.0.0.1 o escribiendo localhost y el puerto donde escucha el servidor, en este caso 9090. 
 

Algo así **localhost:9090**  

Ya puedes visualizar la tienda!


![tienda](https://github.com/hanaiga/LTAW-Practicas/blob/main/P1/tienda.jpeg)

[Documentación técnica](https://github.com/hanaiga/LTAW-Practicas/blob/main/P1/tienda.jpeg)
3. Hacemos click sobre cualquier producto y podremos ver mas detalles del mismo. 
4. Si te equivocas y en el navegador solicitas algún recurso que no sea el principal o algún producto, te dará error. 

Listo!

# Mejoras
* 12 productos en total

## Enlaces  
  
* Mi perfil de [Github](https://github.com/hanaiga)
* La pagina principal de [LTAW](https://github.com/myTeachingURJC/2021-2022-LTAW/wiki)
  
## Licencia
![Licencia](https://github.com/hanaiga/LTAW-Practicas/blob/main/P0/Wiki/Licencia.png?raw=true)  
  
_Esta licencia permite que otros puedan descargar cosas de mi página web y compartirlas, siempre que se reconozca su autoría, pero no se pueden cambiar de ninguna manera ni se pueden utilizar comercialmente._
Para más información visita el siguiente [enlace](https://creativecommons.org/licenses/by-nc-nd/4.0/)