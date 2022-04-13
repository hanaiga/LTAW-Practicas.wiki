![portada](https://github.com/hanaiga/LTAW-Practicas/blob/main/P0/Wiki/portada%20wiki.jpg?raw=true)


# Índice 
* [Documentación técnica](https://github.com/hanaiga/LTAW-Practicas/wiki/Pr%C3%A1ctica-2#documentaci%C3%B3n-t%C3%A9cnica)
* [Manual de usuario](https://github.com/hanaiga/LTAW-Practicas/wiki/Pr%C3%A1ctica-2#manual-de-usuario)
* [Mejoras](https://github.com/hanaiga/LTAW-Practicas/wiki/Pr%C3%A1ctica-2#mejoras)
* [Enlaces](https://github.com/hanaiga/LTAW-Practicas/wiki/Pr%C3%A1ctica-2#enlaces)
* [Licencia](https://github.com/hanaiga/LTAW-Practicas/wiki/Pr%C3%A1ctica-2#licencia)

# Documentación técnica 
Buenas! 
En el siguiente [enlace](https://github.com/hanaiga/LTAW-Practicas/tree/main/P2) puedes encontrar todos los ficheros que nos permitieron crear nuestra tienda. 

Para crear nuestra tienda hemos tenido que desarrollar tanto el front-end (cliente) como el back-end (servidor).

## Front-end
En este caso hemos tenido que crear la página HTML principal tienda.html que va a contener los productos y también su hoja de estilo tienda.css. 
En la tienda tendremos 12 productos, los cuales, cada uno tienen su propio HTML pero usan la hoja de estilo de la página principal tienda.css. 
Tambien tendremos los html de respuesta a las distintas acciones.

En general tendremos los siguientes documentos hmtl:
* **tienda.html** --> la tienda principal
* **m1.html - m6.html** --> los perfumes de mujer
* **h1.html - h6.html** --> los perfumes de hombre
* **compra.html** --> la cesta de la compra
* **cesta-mal.html** --> respuesta procesar la cesta sin iniciar sesion
* **datos-compra.html** -> formulario de rellenar tarjeta y direccion
* **error.html** --> error general
* **finalizar.html** --> compra realizada
* **login-res-error.html** --> cliente no registrado
* **login-res** --> cliente registrado
* **login.html** --> formulario para iniciar sesion  

### tienda.html
Vamos a profundizar un poco ms en la página principal 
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

### Base de datos tienda.json

La base de datos se compone de 3 secciones:
* Productos --> Aqui se almacenan los datos de cada producto de la tienda.
* Usuarios --> Aqui se almacenan los datos de los clientes.
* Tramitar --> aqui se almcenan los datos de la compra.

Cada seccion contiene:  
- **Productos:**
* Nombre --> nombre del producto
* Descripcion --> Detalles del producto
* Precio --> precio del producto
* Stock --> unidades disponibles
- **Usuarios:**
* Usuario --> nombre de usuario
* Nombre --> nombre real del cliente
* Email --> correo del cliente
* Password --> contraseña para inciar sesion
- **Tramitar:**
* Usuario --> el cliente que hizo la compra
* Productos --> los productos de la cesta
* tarjeta --> numero de tarjeta de credito
* Direccion --> direccion de envio

### Tienda.js

Vamos a profundizar un poco en el contenido del tienda.js:
1. Importamos los módulos http y fs
2. Establecemos el puerto del servidor
3. Creamos el servidor
4. Extraemos los datos que necesitemos de la base de datos
5. Obtenemos el recurso y los parametros 
6. Solicitamos el recurso pedido
7. Extraemos la extensión del fichero a devolver 
8. Respondemos a la petición con 200 Ok o 404 Not Found
9. Activamos servidor

Dentro de las siguientes imágenes encontrarar explicaciones mas detalladas de cada cosa:  
![server1](https://github.com/hanaiga/LTAW-Practicas/blob/main/P2/server-1.png)
![server2](https://github.com/hanaiga/LTAW-Practicas/blob/main/P2/server-2.png)
![server3](https://github.com/hanaiga/LTAW-Practicas/blob/main/P2/server-3.png)
![server4](https://github.com/hanaiga/LTAW-Practicas/blob/main/P2/server-4.png)
![server5](https://github.com/hanaiga/LTAW-Practicas/blob/main/P2/server-5.png)
![server6](https://github.com/hanaiga/LTAW-Practicas/blob/main/P2/server-6.png)
![server7](https://github.com/hanaiga/LTAW-Practicas/blob/main/P2/server-7.png)
![server8](https://github.com/hanaiga/LTAW-Practicas/blob/main/P2/server-8.png)
![server9](https://github.com/hanaiga/LTAW-Practicas/blob/main/P2/server-9.png)
![server10](https://github.com/hanaiga/LTAW-Practicas/blob/main/P2/server-10.png)
![server11](https://github.com/hanaiga/LTAW-Practicas/blob/main/P2/server-11.png)
![server12](https://github.com/hanaiga/LTAW-Practicas/blob/main/P2/server-12.png)
![server13](https://github.com/hanaiga/LTAW-Practicas/blob/main/P2/server-13.png)

# Manual de usuario 
Ya sabemos todo lo necesario para poner en marcha nuestra tienda, vamos a por ello!
1. Lo primero que tenemos que hacer es abrir un terminar y activar el servidor con el siguiente comando: **node tienda.js**
2. Abrimos un navegador y nos conectamos a nuestra ip local 127.0.0.1 o escribiendo localhost y el puerto donde escucha el servidor, en este caso 9090. 
 

Algo así **localhost:9090**  

Ya puedes visualizar la tienda!

![tienda](https://github.com/hanaiga/LTAW-Practicas/blob/main/P2/tienda.png)

3. Hacemos click sobre cualquier producto y podremos ver mas detalles del mismo y agregarlo al carrito
4. Si damos al icono de cesta podemos ver los productos que hemos añadido
* Si le damos al botnon de finalizar compra de la cesta nos redirigirá a otro formulario.
* Hay que rellenar los campos de direccion y tarjeta de credito.
* Si no has iniciado sesion no podrás procesar la compra
5. Si le damos al icono de login tendremos que rellenar el formulario del inicio de sesion.
* Si estamos registrados nos dará la bienvenida
* Si no estamos registrados nos dará error
6. Si queremos buscar un elemento introducimos el nombre en la cajita de buscar
* Si el producto está en la tienda y damos al boton buscar nos llevará a ese producto
* Si el producto no está en la tienda y damos al boton buscar nos llevará a la pagina principal
4. Si te equivocas y en el navegador solicitas algún recurso que no sea el principal o algún producto, te dará error. 

Listo!  

  
Aquí podrás ver toda la documentacion desarrollada para crear la tienda ->  [Documentación técnica](https://github.com/hanaiga/LTAW-Practicas/blob/main/P1/tienda.jpeg)

# Mejoras
* 12 productos en total
* Login con contraseña
* En la cesta recuento de productos

## Enlaces  
  
* Mi perfil de [Github](https://github.com/hanaiga)
* La pagina principal de [LTAW](https://github.com/myTeachingURJC/2021-2022-LTAW/wiki)
  
## Licencia
![Licencia](https://github.com/hanaiga/LTAW-Practicas/blob/main/P0/Wiki/Licencia.png?raw=true)  
  
_Esta licencia permite que otros puedan descargar cosas de mi página web y compartirlas, siempre que se reconozca su autoría, pero no se pueden cambiar de ninguna manera ni se pueden utilizar comercialmente._
Para más información visita el siguiente [enlace](https://creativecommons.org/licenses/by-nc-nd/4.0/)