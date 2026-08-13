# Listas
Listar elementos 
## Listas Ordenadas
```html
<!-- Ordered List -->
<ol>
   <li>List Item</li>
   <li>List Item</li>
   <li>List Item</li>
</ol>
```
Para indicar que queremos que comience desde un valor definido podemos usar la propiedad de `value`:
```html
<!-- Ordered List -->
<ol>
   <li value="50">List Item</li>
   <li>List Item</li>
   <li>List Item</li>
</ol>
```

Tambien podemos anidar una lista: 
```html
<!-- Ordered List -->
<ol>
   <li value="50">List Item</li>
   <li>List Item</li>
   <li>List Item</li>
   <li>
      <ol>
         <li style="list-style-type: lower-alpha;">Sub Element List</li>
         <li style="list-style-type: lower-alpha;">Sub Element List</li>
      </ol>
   </li>
</ol>
```

## Lista no Ordenada
```html
<!-- Un-Ordered List -->
<ul>
   <li>List Item 1</li>
   <li>List Item 2</li>
   <li>List Item 3</li>
</ul>
``` 