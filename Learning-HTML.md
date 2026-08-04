# Etiquetas Simples
This Wikipage are the personal notes about to how to write a HTML file. The idea of this Wiki Page, is in case that you have a doubt regarding how to write some basic HTML code. Visit this page an an revisit the notes to know to refresh the information.

## Indice

* [Titulos](#Etiquetas Heading)
* Parrafos
* Saltos de Linea
* Linea Horizontal
* Comentarios
* Negritas
* Citas 
* Codigo

## Guia para HTML
La Etiqueta DOCTYPE le indica al explorador que el archivo HTML que se esta renderizando 
es de tipo html 5. Si eliminamos esta etiqueta el explorador entra en modo "Quircks". Lo
que le indica que cor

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

Como ejercicio comencemos por editar el titulos de nuestro ejemplo. Tal vez le podemos colocar mi primera web. Para
eso cambiamos el nombre de nuestra etiqueta "title"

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

Recordemos identar nuestro codigo

## Etiquetas Heading
La etiqueta HXX se utiliza para indicar titulos dentro de la pagina web. Existen seis tipos de heading H[1-6]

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