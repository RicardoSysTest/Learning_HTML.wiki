
## Loggin Page
amos a dar estilo  nuestro formulario

```html
	<!DOCTYPE html>
	<html lang="en">
		<head>
			<meta charset="UTF-8">
			<meta name="viewport" content="width=device-width, initial-scale=1.0">
		    <title>Formulario</title>
		    <link rel="stylesheet" href="style.css">

		</head>
		<body>
			<form action="">
		        <label>Nobre</label>
				<input type="text" id="nombre" name="nombre" placeholder="Nombre">
				<label>Apeido</label>
				<input type="text" id="apeido" name="apiedo" placeholder="Apeido">
				<input type="submit" value="Aceptar">
		    </form>
		</body>
	</html>
```

En CSS vamos a usar la syntaxis `[]` para selecionar campos con una propiedad especifica, en este caso vamos a selecionar texto
```CSS
	 input[type=text]{
		 width: 100%;
		 /*12px de padding vertical y 20px padding horizontal*/
		 padding: 12px 20px;
		 margin: 8px 0;
		 display: inline-block;
		 border: 1px solid #CCC;
		 border-radius: 4px;
		 /*Indicar al input que cuando llegue 100% se quede dentro de la ventana*/
		 box-sizing: border-box;
	 }

	 input[type=submit]{
		 width: 100;
		 background-color: 4CAF50;
		 color: white;
		 padding: 14px 20px;
		 margin: 8px 0;
		 border: none;
		 border-radius: 4px;
		 cursor: pointer;
	 }
```

Para tener un mejor control de nuestro formulario lo vamos a colocar dentro de un div: 

```html
	<!DOCTYPE html>
	<html lang="en">
		<head>
			<meta charset="UTF-8">
			<meta name="viewport" content="width=device-width, initial-scale=1.0">
		    <title>Formulario</title>
		    <link rel="stylesheet" href="style.css">

		</head>
		<body>
			<div class="box">
				<form action="">
			        <label>Nobre</label>
					<input type="text" id="nombre" name="nombre" placeholder="Nombre">
					<label>Apeido</label>
					<input type="text" id="apeido" name="apiedo" placeholder="Apeido">
					<input type="submit" value="Aceptar">
			    </form>
			</div>
		</body>
	</html>
```


Y Editamos el contenedor

```CSS
	.box{
		background-color: white;
		padding: 12px 20px;
		border-radius: 4px;
		box-shadow: 0px 2px 2px rgba(0,0,0,0.1);
	}
	 
	 input[type=text]{
		 width: 100%;
		 /*12px de padding vertical y 20px padding horizontal*/
		 padding: 12px 20px;
		 margin: 8px 0;
		 display: inline-block;
		 border: 1px solid #CCC;
		 border-radius: 4px;
		 /*Indicar al input que cuando llegue 100% se quede dentro de la ventana*/
		 box-sizing: border-box;
	 }

	 input[type=submit]{
		 width: 100;
		 background-color: 4CAF50;
		 color: white;
		 padding: 14px 20px;
		 margin: 8px 0;
		 border: none;
		 border-radius: 4px;
		 cursor: pointer;
	 }
```

Para convertilo en formulario de contacto vamos a cambiar el input por un textarea:

```html
	<!DOCTYPE html>
	<html lang="en">
		<head>
			<meta charset="UTF-8">
			<meta name="viewport" content="width=device-width, initial-scale=1.0">
		    <title>Formulario</title>
		    <link rel="stylesheet" href="style.css">

		</head>
		<body>
			<div class="box">
				<form action="">
			        <label>Nobre</label>
					<input type="text" id="nombre" name="nombre" placeholder="Nombre">
					<label>Mensaje</label>
					<textarea></textarea>
					<input type="submit" value="Aceptar">
			    </form>
			</div>
		</body>
	</html>
```

```CSS
	.box{
		background-color: white;
		padding: 12px 20px;
		border-radius: 4px;
		box-shadow: 0px 2px 2px rgba(0,0,0,0.1);
	}
	 
	 input[type=text]{
		 width: 100%;
		 /*12px de padding vertical y 20px padding horizontal*/
		 padding: 12px 20px;
		 margin: 8px 0;
		 display: inline-block;
		 border: 1px solid #CCC;
		 border-radius: 4px;
		 /*Indicar al input que cuando llegue 100% se quede dentro de la ventana*/
		 box-sizing: border-box;
	 }

	 input[type=submit]{
		 width: 100;
		 background-color: 4CAF50;
		 color: white;
		 padding: 14px 20px;
		 margin: 8px 0;
		 border: none;
		 border-radius: 4px;
		 cursor: pointer;
	 }
	 textarea{
		 width: 100%;
		 /*12px de padding vertical y 20px padding horizontal*/
		 padding: 12px 20px;
		 margin: 8px 0;
		 display: inline-block;
		 border: 1px solid #CCC;
		 border-radius: 4px;
		 /*Indicar al input que cuando llegue 100% se quede dentro de la ventana*/
		 box-sizing: border-box;
	 }
```