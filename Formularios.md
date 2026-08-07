# Etiquetas Avanzadas

## Indice

* Fomularios
* Botones
* Listas
* Tablas

## Formularios

```html
    <!--Para crear un formulario usarmos la etiqueta de form-->
    <form action="">
        <!--
            Para ligar la etiqueta con el input usamos las propiedass de for en el label y id en el 
            input para definir la relacion entre elementos.
        -->
        <label for="user">Usuarios</label>
        <!-- 
            Cuando se llena el formulario los datos de input se envair al servidor como un objeto
            donde el objeto usara la llave como con el valor que definimos en la propiedad comentario
            y el contenido sera aquello que hemos ingresado en nuesto formaulario
        -->
        <input id="user" type="text" name="comentarios" placeholder="Placeholder">
        <!-- 
            Para tener diferentes inputs en el formaulario usamos la propiedad de type y este
            puede tener valores como: 
                * submit
                * email
                * password
                * checkbox
                * radio
                * file 
         -->
        <input id="sendButton" type="submit" >
        <hr>
        <textarea id="comment" type="text" name="comentarios" placeholder="Comentario" cols="100" rows="10"></textarea>
    </form>
```