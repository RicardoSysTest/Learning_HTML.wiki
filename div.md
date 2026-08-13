Esta es una etiqueta de uso frecuente y normalmente se usa para indicar la division de una seccion dentro de nuestro codigo de hTML
```html
<div>
 <h1>Este est el titulo de mi Articulos</h1>
</div>
<div>
  <p>Este es el cuerpo de mi texto</p>
</div>
<div>
   <p>Esta es la conclusion de mi texto</p>
</div>
```
## Estilos
Un estilo generico: 
```css
div{
	 border: 1px solid [#09f](https://github.com/RicardoSysTest/Learning_HTML/wiki/div/_edit#09f);
	 width: 150px;
	 height: 150px;
	 padding: 8px;
}
```

### Como Centrar un div
1. Opcion
```css
main{
  min-height: 100vh;
  display: flex;
}
/*En el contenedor todos los elemento tendran un margen en auto*/
main > *{
 margin: auto;
}
```

2. Opcion
```css
main{
  min-height: 100vh;
  display: grid;
  place-content: center;
}
```

3. Opcion
```css
main{
	min-height: 100vh;
	position: relative;	
}

div{
	position: absolute;
	top: 50%; 
	left: 50%;
	transform: translate(-50%, -50%);
}
```

5. Opcion the best
```css
main{
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}
```