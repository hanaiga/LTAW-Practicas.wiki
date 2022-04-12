![portada](https://github.com/hanaiga/LTAW-Practicas/blob/main/P0/Wiki/portada%20wiki.jpg?raw=true)


# Índice 
* [Documentación técnica](https://github.com/hanaiga/LTAW-Practicas/wiki/Practica-1#documentaci%C3%B3n-t%C3%A9cnica)
* [Manual de usuario](https://github.com/hanaiga/LTAW-Practicas/wiki/Practica-1/_edit#manual-de-usuario)
* [Mejoras](https://github.com/hanaiga/LTAW-Practicas/wiki/Practica-1/_edit#mejoras)
* [Enlaces](https://github.com/hanaiga/LTAW-Practicas/wiki/PRACTICAS---LTAW#enlaces)
* [Licencia](https://github.com/hanaiga/LTAW-Practicas/wiki/PRACTICAS---LTAW#licencia)

# Documentación técnica 
Buenas! 
En el siguiente [enlace](https://github.com/hanaiga/LTAW-Practicas/tree/main/P2) puedes encontrar todos los ficheros que nos permitieron crear nuestra tienda. 

Para crear nuestra tienda hemos tenido que desarrollar tanto el front-end (cliente) como el back-end (servidor).

## Front-end
En este caso hemos tenido que crear la página HTML principal tienda.html que va a contener los productos y también su hoja de estilo tienda.css. 
En la tienda tendremos 12 productos, los cuales, cada uno tienen su propio HTML pero usan la hoja de estilo de la página principal tienda.css. 
Tambien tendremos los html de respuesta a las distintas acciones.

En general tendremos los siguientes documentos hmtl:
* tienda.html -> la tienda principal
* m1.html al m6.html -> los perfumes de mujer
* h1.html al h6.html -> los perfumes de hombre
* compra.html -> la cesta de la compra
* cesta-mal.html -> respuesta procesar la cesta sin iniciar sesion
* datos-compra.html -> formulario de rellenar tarjeta y direccion
* error.html -> error general
* finalizar.html -> compra realizada
* login-res-error.html -> cliente no registrado
* login-res -> cliente registrado
* login.html -> formulario para iniciar sesion

Vamos a profundizar un poco mas en la página principal -> tienda.html
* Head 
1. Aquí definimos la hoja de estilo tienda.css
* Body  
1. establecemos la portada de la tienda
2. Creamos la sección de mujeres
3. Establecemos los primeros 3 productos de los perfumes de mujer
4. Definimos los nombres de los productos
5. Establecemos últimos 3 productos de los perfumes de mujer
6. Definimos los nombres de los productos
7. Creamos la sección de Hombres
8. Establecemos los primeros 3 productos de los perfumes de hombre
9. Definimos los nombres de los productos
10. Establecemos últimos 3 productos de los perfumes de hombre
11. Definimos los nombres de los productos
12. Creamos la sección de contacto

## Back-end
En este caso nos entramos en el desarrollo del servidor, para ello, hemos creado un fichero de JavaScript llamado tienda.js que nos va a permitir ejecutar y interactuar con nuestra tienda del Front-end.
Tambien vamos a crear una base de datos de la tienda en formato json y un script js para las busquedas. 

La base de datos se compone de 3 secciones:
* Productos --> Aqui se almacenan los datos de cada producto de la tienda.
* Usuarios --> Aqui se almacenan los datos de los clientes.
* Tramitar --> aqui se almcenan los datos de la compra.

Cada seccion contiene:
-** Productos: **
* Nombre
* Descripcion
* Precio
* Stock
- **Usuarios: **
* Usuario --> nombre de usuario
* Nombre --> nombre real del cliente
* Email --> correo del cliente
* Password --> contraseña para inciar sesion
-**Tramitar**
* Usuario -> el cliente que hizo la compra
* Productos -> los productos de la cesta
* tarjeta -> numero de tarjeta de credito
* Direccion -> direccion de envio

# Tienda

Vamos a profundizar un poco en el contenido del tienda.js:
1. Importamos los módulos http y fs
2. Establecemos el puerto del servidor
3. Creamos el servidor
4. Obtenemos el fichero solicitado de la función de retro llamada
5. Extraemos la extensión del fichero a devolver 
6. Respondemos a la petición con 200 Ok o 404 Not Found
7. Activamos servidor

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