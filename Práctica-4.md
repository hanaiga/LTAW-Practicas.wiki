![portada](https://github.com/hanaiga/LTAW-Practicas/blob/main/P0/Wiki/portada%20wiki.jpg?raw=true)


# Índice 
* [Documentación técnica](https://github.com/hanaiga/LTAW-Practicas/wiki/Pr%C3%A1ctica-3#documentaci%C3%B3n-t%C3%A9cnica)
* [Manual de usuario](https://github.com/hanaiga/LTAW-Practicas/wiki/Pr%C3%A1ctica-3#manual-de-usuario)
* [Mejoras](https://github.com/hanaiga/LTAW-Practicas/wiki/Pr%C3%A1ctica-3#mejoras)
* [Enlaces](https://github.com/hanaiga/LTAW-Practicas/wiki/Pr%C3%A1ctica-3#enlaces)
* [Licencia](https://github.com/hanaiga/LTAW-Practicas/wiki/Pr%C3%A1ctica-3#licencia)

# Documentación técnica 
Buenas! 
En el siguiente [enlace](https://github.com/hanaiga/LTAW-Practicas/tree/main/P4) puedes encontrar todos los ficheros que nos permitieron crear nuestra interfaz gráfica.  

para poder crear nuestra interfaz gráfica hemos tenido que crear el proceso principal (main.js) el proceso de renderizado (index.js) y el fichero html (index.html). Vamos a analizar cada uno de ellos de manera breve a continuación:
  
## Proceso principal (main.js)
  
Este documento es el que toma el control al arrancar nuestra aplicación y lanza los navegadores, además, gestiona el proceso de renderizado. 
  
En este caso como tiene que ver con la practica anterior, vamos a reutilizar el código del servidor y vamos a añadir lo necesario para ejecutar electrón.
* Cargamos los módulos de electrón, ip y process
* Creamos la variable de la ventana de la interfaz gráfica
* Creamos la app de electrón
* Ejecutamos el evento ready cuando se haya cargado todo
* Cargamos el fichero que contiene la interfaz
* Vamos al código de la P3 y añadimos el evento para mandar los mensajes
* Añadimos el método para recibir mensajes desde el renderizado.
  
Aquí tenemos el código completo:  
![](https://github.com/hanaiga/LTAW-Practicas/blob/main/P4/m1.jpeg)
![](https://github.com/hanaiga/LTAW-Practicas/blob/main/P4/m2.jpeg)
![](https://github.com/hanaiga/LTAW-Practicas/blob/main/P4/m3.jpeg)
![](https://github.com/hanaiga/LTAW-Practicas/blob/main/P4/m4.jpeg)
![](https://github.com/hanaiga/LTAW-Practicas/blob/main/P4/m5.jpeg)

## Proceso de renderizado (index.js)
Este proceso esta compuesto por el programa principal que es index.js (la que renderiza la información de cada ventana) y la pagina principal(index.html).  

### index.js 
  
* Primero creamos los módulos que vamos a usar
* Obtenemos los elementos de la interfaz
* Creamos los métodos para recibir la información desde el proceso principal
* Creamos el evento del botón de prueba.  

A continuación tenemos el código completo:  
    
![](https://github.com/hanaiga/LTAW-Practicas/blob/main/P4/j1.jpeg)
![](https://github.com/hanaiga/LTAW-Practicas/blob/main/P4/j2.jpeg)
### Index.html
  
Se trata de la página principal y esta compuesta por:    

* La cabecera -> donde tenemos:

> El código de seguridad  

> La hoja de estilo CSS  

> Fichero JavaScript  

> Titulo de la página principal  
  

* El body -> donde tenemos:  

> Titulo de la app  

> URL del chat  

> Información del sistema  

> botón de prueba  

> numero de usuarios conectados  

> mensajes recibidos  

A continuacion tenemos el código completo:

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <!-- Permitir sólo scripts y ficheros de la máquina local -->
    <!-- Con esto se elimina el aviso de seguridad: Insecure Content-Security-Policy -->
    <meta http-equiv="Content-Security-Policy" content="default-src 'self';" />

    <!-- Hoja de estilo de la interfaz -->
    <link rel="stylesheet" href="style.css">

    <!-- Cargar el proceso asociado a esta página -->
    <script src="index.js" defer></script>

    <title>Charlemos</title>
</head>
<body>

    <h1>CharLemos (Server)</h1>

    <div id="dcha">
        <br>
            <h2>URL del CHAT</h2>
            <p id="ip"></p>
        <br>

        <h2>Información útil:</h2>
        <ul>
            <li>Version de Node: <span id="info1" class="blue"></span> </li>
            <li>Version de Chrome: <span id="info2" class="blue"></span></li>
            <li>Version Electron: <span id="info3" class="blue"></span></li>
            <li>Arquitectura: <span id="info4" class="blue"></span> </li>
            <li>Plataforma: <span id="info5" class="blue"></span></li>
            <li>Diretorio: <span id="info6" class="blue"></span></li>
        </ul>

        <br>
        <h2>Botón de prueba</h2>
        <p>Pulsa el boton --> <input type="button" value="Test" id="btn_test"></p>

    </div>
    
    <div id="izda">
        <br>
        <h2>Número de usuarios conectados:</h2>
        <p id="users"></p>
        <br>

        <h2>Mensajes:</h2>
        <p id="display"></p>
    </div>

</body>
</html>  


Y listo ya podemos empezar a usar nuestra interfaz gráfica !!  
  
![](https://github.com/hanaiga/LTAW-Practicas/blob/main/P4/electron.jpeg)

# Manual del usuario

Para comenzar a usar la interfaz gráfica debes seguir estos pasos:  
1. Debes abrir una terminar y ejecutar el comando **npm start**  
  
2. Una vez abierta la ventana gráfica debes copiar la URL que aparece y meterla en el navegador
  
3. Ya van apareciendo los mensajes en la interfaz!!
  
4. Si quieres mandar un mensaje de prueba, pulsa el botón. 
  

Listo!

# Mejoras
* Añadidos numero de usuarios conectados
* Añadido directorio, plataforma y arquitectura. 

## Enlaces  
  
* Mi perfil de [Github](https://github.com/hanaiga)
* La pagina principal de [LTAW](https://github.com/myTeachingURJC/2021-2022-LTAW/wiki)
  
## Licencia
![Licencia](https://github.com/hanaiga/LTAW-Practicas/blob/main/P0/Wiki/Licencia.png?raw=true)  
  
_Esta licencia permite que otros puedan descargar cosas de mi página web y compartirlas, siempre que se reconozca su autoría, pero no se pueden cambiar de ninguna manera ni se pueden utilizar comercialmente._
Para más información visita el siguiente [enlace](https://creativecommons.org/licenses/by-nc-nd/4.0/)