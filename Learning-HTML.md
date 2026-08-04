# Etiquetas Simples
This Wikipage are the personal notes about to how to write a HTML file. The idea of this Wiki Page, is in case that you have a doubt regarding how to write some basic HTML code. Visit this page an an revisit the notes to know to refresh the information.

## Indice

* [Titulos](#etiquetas-heading)
* [Parrafos](#parrafos)
* Saltos de Linea
* Linea Horizontal
* Comentarios
* Negritas
* Citas 
* Codigo

## Guia para HTML
La Etiqueta DOCTYPE le indica al explorador que el archivo HTML que se esta renderizando es de tipo html 5. Si eliminamos esta etiqueta el explorador entra en modo "Quircks". Lo que le indica al explorador que el renderizado de la pagain sera con una version vieja, inclyuendo los errores de ese momento. 

```html
<!DOCTYPE html>
```
Un documento de HTML, ademas de la etiqueta de `DOCTYPE` tendra la etiqueta de `<html></html>` la cual no indica donde inicia y termina el documento. La propiedad de `lang` es la propiedad de lenguaje y sirve para indicarle al navegador en que lenguaje se escribio la pagina web. 
```html
<!DOCTYPE html>
<html lang="en">
</html>
``` 
Dentro de las etiqueta de `html` vamos tener dos etiquetas. La primera es la de `head` en esta etiqueta se agregan caracteristicas a la pagina web que no necesariamente son visibles. En el ejemplo podemos ver que hemos agregado la etiqueta `title` y dos etiquetas `meta`

```html
<!DOCTYPE html>
<!--
 html es la etiqueta raiz de todo documento html
-->
<html lang="en">
    <!--
    Dento de la etiqueta "head" se agregan caracteristicas a la pagina web
    que no necesariamente son visibles.
    -->
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Document</title>
    </head>
</html>
```

La segunda etiqueta que vamos a encontrar es la etiqueta de `body` en ella agramos el contenido de nuestra web

```html
<!DOCTYPE html>
<!--
 html es la etiqueta raiz de todo documento html
-->
<html lang="en">
    <!--
    Dento de la etiqueta "head" se agregan caracteristicas a la pagina web
    que no necesariamente son visibles.
    -->
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Document</title>
    </head>
    <!--
    Es donde se agrega el contenido de nuestra web
    -->
    <body>
    </body>
</html>
```
Como ejercicio comencemos por editar el titulos de nuestro ejemplo. Tal vez le podemos colocar _Mi Primera Web_. Para eso cambiamos el nombre de nuestra etiqueta `<title>Mi Primera Web</title>`. Con esto cuando renderizamos en el navegador nuestra pagina vermos que en la pestaña aparece el texto que hemos escrito entre las etiquetas de title.

```html
<!DOCTYPE html>
<!--
 html es la etiqueta raiz de todo documento html
-->
<html lang="en">
    <!--
    Dento de la etiqueta "head" se agregan caracteristicas a la pagina web
    que no necesariamente son visibles.
    -->
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Mi Primera Web</title>
    </head>
    <!--
    Es donde se agrega el contenido de nuestra web
    -->
    <body>
    </body>
</html>
```

Una practica que es importa es la identacion de nuestro codigo. Todo el condigo que este dentro de la etiqueda `body` es el que debemos procurar identar

## Etiquetas Heading
La etiqueta HX se utiliza para indicar titulos dentro de la pagina web. Existen seis tipos de heading H[1-6]

```html
<!DOCTYPE html>
<!--
 html es la etiqueta raiz de todo documento html
-->
<html lang="en">
    <!--
    Dento de la etiqueta "head" se agregan caracteristicas a la pagina web
    que no necesariamente son visibles.
    -->
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Mi Primera Web</title>
    </head>
    <!--
    Es donde se agrega el contenido de nuestra web
    -->
    <body>
        <h1>Mi Primer Blog/h1>
        <hr>
        <p>
            Como creo que se debe de pensar. Creo que el primer paso para 
            pensar correctamente es escuhar la informacion que se recive. Si 
            la informacion la estoy leyendo primero debo de retener en mi cabeza
            y posteriormente deberia de estar escribiendo a reposando (retro-rastreo)
            para ver si estoy comprendiendo la informacion. Para procesar la informacion
            primero debo de busacar resumirla. 
        </p>
    </body>
</html>
```