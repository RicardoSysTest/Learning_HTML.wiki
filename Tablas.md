Dentro de HTML podemos generar tablas.

```html
<table>
</table>
```

Dentro del tag `table` podemos agregar el "table-row" or `tr`y dentro definiremos que vamos a agregar una cabecera (table header) or `th`
```html
<table>
  <tr>
    <th>Start Time</th>
    <th>Task Name</th>
    <th>Task Description</th>
    <th>End Name</th>
  </tr>
</table>
```
Ahora que hemos definido las cabeceras de nuestra tabla, deberemos definir el contenido. Para ellos agreamos otro table row pero ahora con le indicaremos que agregaremos un table data.
```html
<table>
  <tr>
    <th>Start Time</th>
    <th>Task Name</th>
    <th>Task Description</th>
    <th>End Name</th>
  </tr>
  <tr>
    <td> 10:03 am</td>
    <td>GYM</td>
    <td>Ir al GYM para no tener problemas del Salud</td>
    <td> 11:00 am</td>
  </tr>
</table>
```

Si queremos visualizar de mejor manera la tabla podemos agregar algo de estilo. Por ejemplo vamos a agregar el borde.
```html
<table style="border: 1px solid black;">
  <tr>
    <th>Start Time</th>
    <th>Task Name</th>
    <th>Task Description</th>
    <th>End Name</th>
  </tr>
  <tr>
    <td> 10:03 am</td>
    <td>GYM</td>
    <td>Ir al GYM para no tener problemas del Salud</td>
    <td> 11:00 am</td>
  </tr>
</table>
```

Podemos estilizar mas nuestra tabla agregando mas estilo en el documento de html:
```
<!DOCTYPE>
<html>
 <header>
  <style>
    table, th, td{
      border: 1px solid black;
      
    }
  </style>
 <header>
 <body>
   <table style="width: 500px">
     <tr>
       <th>Start Time</th>
       <th>Task Name</th>
       <th>Task Description</th>
       <th>End Name</th>
     </tr>
     <tr>
       <td> 10:03 am</td>
       <td>GYM</td>
       <td>Ir al GYM para no tener problemas de Salud</td>
       <td> 11:00 am</td>
     </tr>
   </table>
 </body>
<html>
```
Agrupemos a los elementos de nuestras tablas con el tag de `thead`: 
```
<!DOCTYPE>
<html>
 <header>
  <style>
    table, th, td{
      border: 1px solid black;
      
    }
  </style>
 <header>
 <body>
   <table style="width: 500px">
     <thead>
         <tr>
           <th>Start Time</th>
           <th>Task Name</th>
           <th>Task Description</th>
           <th>End Name</th>
         </tr>
     </thead>
     <tbody>
         <tr>
           <td> 10:03 am</td>
           <td>GYM</td>
           <td>Ir al GYM para no tener problemas de Salud</td>
           <td> 11:00 am</td>
         </tr>
     <tbody>
        <td>Total</td>
        <td>1 hora</td>
     <tfoot>
     </tfoot>
   </table>
 </body>
<html>
```
