# Etiquetas Avanzadas

## Indice

* Fomularios
* [Botones](#botones)
* Listas
* Tablas

## Formularios
Para crear un formulario usamos la etiqueta de `<form></form>`. El formulario es una etiqueta completaja porque dentro tendremos la opcion de agregar mas elementos que nos permita recivir entradas del Usuario. Dentro de los formularios tendemos la etiqueta de label que nos permite describir una entrada o dato que esperamos recibir del usaurio. La segunda que podemos agregar sera input.  Estas dos etiquetas pueden correlacionarese a traves de las propiedas de for  en el label y id en el onput:
```html
    <form action="">
        <label for="user">Usuarios</label>
        <input id="user" type="text" name="user" placeholder="Escribe tu nombre de usuario">
    </form>
```
Si nosotros agregamos otro input que se llame subbit este tomara todos los daos del dormulario y los llevara a la direecion que definamos en la propiedad accion. Otra propiedad que tendremos sera `method`  
```html
    <form action="/formulario" method="GET">
        <label for="user">Usuarios</label>
        <input id="user" type="text" name="user" placeholder="Escribe tu nombre de usuario">
    </form>
```
Todos sus atributos son opcionales, pero es una práctica estándar establecer siempre al menos los atributos [`[action](https://developer.mozilla.org/es/docs/Web/HTML/Attributes/action)`](https://developer.mozilla.org/es/docs/Web/HTML/Attributes/action "This is a link to an unwritten page") y [`[method](https://developer.mozilla.org/es/docs/Web/HTML/Attributes/method)`](https://developer.mozilla.org/es/docs/Web/HTML/Attributes/method "This is a link to an unwritten page"):

- El atributo `action` define la ubicación (URL) donde se envían los datos que el formulario ha recopilado cuando se validan.

- El atributo `method` define con qué método HTTP se envían los datos (generalmente `get` o `post`).

## input
Cuando llenamos el formulario con los datos de entrada del usuario estos se envian un objeto, el cual tendra una llave y un valor. El valor se define en la propiedad y la llave de define en la propiedad de "name".

Ahora hablemos sobre los tipos de entradas que les podemos que puede generar el usuario. Este tipo de input se define en la propiedad type y puede tomar los siguientes valores:

* email
* submit
* password
* checkbox
* radio
* file

Para el input de tipo submit le podemos cambiar el nombre del texto con la propiedad de value
```html
<form>
   <input type="number" />
   <br />
   <input type="email" />
   <br />
   <input type="submit" value="enviar"/>
   <br />
   <input type="password" />
   <br />
   <input type="checkbox" />
   <br />
   <input type="radio" />
    <br />
   <input type="file" />
</form>
```
Otra propiedad que le podemos agregar a los inputs es la propiedad de placeholder que nos dara un texto dentro del input que se usar como una guia o accion que se quiere realizar
```html
<form>
   <input type="number" />
   <br />
   <input type="email" placeholder="Escribe tu correo e-mail de uso personal"/>
   <br />
   <input type="submit" value="enviar"/>
   <br />
   <input type="password" />
   <br />
   <input type="checkbox" />
   <br />
   <input type="radio" />
    <br />
   <input type="file" />
</form>
```

## textarea
El textarea es un elemento dentro del formulario que nos permite agregar una gran cantidad de texto para ingresar diferentes valores. Podemos definir su tamaña usando las propiedad `cols` & `rows`:
```html
    <form action="">
        <label for="user">Usuarios</label>
        <input id="user" type="text" name="comentarios" placeholder="Placeholder">
        <input id="sendButton" type="submit" >
        <hr>
        <textarea id="comment" type="text" name="comentarios" placeholder="Comentario" cols="100" rows="10"></textarea>
    </form>
```

## Botones
A este elemento que se abre y cierra le podemos pasar varios elementos como etiquetar o iconos. 
```html
<form>
   <button>Aceptar</button>
</form>
```

## Select
Select nos muestra opciones que vamos a poder seleccionar usando la etiqueta de option. Dentro debemos de definir que valor va a contener la seleccion. para eso a option la asignamos un valor a la propiedad value
```html
<form>
   <select>
      <option value="goku">Goku</option>
      <option value="gohan">Gohan/option>
      <option value="vegeta">Vegeta</option>
   </select>
</form>
```

## Label
La etiqueta de label nos ayuda a asignar una etiqueta a cada input. El **Elemento HTML `<label>`** representa una etiqueta para un elemento en una interfaz de usuario. Este puede estar asociado con un control ya sea mediante la utilizacion del atributo `for` o ubicando el control dentro del elemento label. Tal control es llamado "el control etiquetado" del elemento label.
```html
<form>
   <label>Correo</label>
   <input type="number" />
</form>
```

### Atributos globales: 
* **accesskye:** Una tecla de atajo para acceder a este elemento desde el teclado
*  **for** : El ID del elemento de formulario etiquetable relacionado en el mismo documento que el elemento label. El primer elemento en el documento con tal ID que coincida con el dispuesto en el atributo for será el control etiquetado para este elemento.
```html
	<!-- Un simple ejemplo de un label con atriburtos for -->
	<label for="Name">Click Me </label>	
	<!-- Observe que no hay eqiquesta de cierre-->
	<input type="text" id="Name" name="Name"/>
``` 

## Fieldset
Se utilizar para agrupar campos dentro del formulario
```html
<form>
   <fieldset>
     <label>Correo</label>
     <input type="number" />
     <label>Password</label>
     <input type="password" />
   <fieldset>
</form>
```

## Legend
Esta etiqueta nos permite asignarle el texto caracteristico a fielset
```html
<form>
   <legend>Login</legend>
   <fieldset>
     <label>Correo</label>
     <input type="number" />
     <label>Password</label>
     <input type="password" />
   <fieldset>
</form>
```