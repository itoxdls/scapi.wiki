### XPATH

  - [Seleccionar nodos](#seleccionar-nodos)
  - [Predicates](#predicates)
  - [Seleccionar nodos desconocidos](#seleccionar-nodos-desconocidos)
  - [Seleccionar varias rutas](#seleccionar-varias-rutas)

**Utilizamos la potencia de XPath para la busqueda de nodos**

XPath es un lenguaje para identificar partes de un documento pagina HTML.

XPath es un lenguaje de búsqueda que nos permite hacer busquedas atraves 
del los elementos o nodos de una página, xpath utiliza una ruta para identificar
los elementos en forma de arbol. Con Xpath puede seleccionar contenido de forma
facil y precisa dentro de una gran cantidad de contenido HTML o estructuras similares
como XML

para [], Xpath es un selector, algo que se usa para "seleccionar" un elemento o un grupo de elementos 
en una página HTML o XML para raspar.

Por ejemplo, en el siguiente código, si queríamos saber el título de una página. 
El xpath para obtenerlo sería algo así como esto:

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset=utf-8 />
    <title>Título de la página</title>
  <head>
  <body>
    <ul>
        <li><a class="btn" href="/link-1">Link 1</a></li>
        <li><a href="/link-2">Link 2</a></li>
        <li><a href="/link-3">Link 3</a></li>
    <ul>
  </body>
</html>
```

```
//title/text() OR //head/title/text() 

En ambos casos, el texto es "Título de la página"

//title/text() Solo dice, vaya a la etiqueta "title" donde quiera que la encuentre, obtenga el texto dentro de ella.

//head/title/text() digamos, vaya a la etiqueta "head" donde quiera que la encuentre, vaya a la etiqueta "title" y obtenga el texto dentro de ella.
```

### Sintaxis XPath

### Seleccionar nodos

XPath usa expresiones de ruta para seleccionar nodos en un documento XML. El nodo se selecciona 
siguiendo una ruta o pasos. Las expresiones de ruta más útiles se enumeran a continuación:


Expression | Description
---- | --------
nodename | Selects all nodes with the name "nodename"
/ | Selects from the root node
// | Selects nodes in the document from the current node that match the selection no matter where they are
. | Selects the current node
.. | Selects the parent of the current node
@ | Selects attributes


En la siguiente tabla, hemos enumerado algunas expresiones de ruta y el resultado de las expresiones:


Expression | Description
---- | --------
a | Selecciona todos los nodos con el nombre "a"
/a | Selecciona el elemento raíz "a"
li/a | Selecciona todos los elementos de "a" que son hijos de "li"
//a | Selecciona todos los elementos "a" sin importar dónde se encuentren en el documento
ul//a | Selecciona todos los elementos del "a" que son descendientes del elemento de "ul", sin importar dónde se encuentren en el elemento "ul"
//a/@href | Selecciona los atributos que se nombran lang de los "a"


### Predicates

Encontrar un nodo específico o un nodo que contiene un valor específico.


Expression | Description
---- | --------
//li/a[1] | Selecciona el primer elemento "a" del "ul"
//li/a[@class] | Selecciona todos los elementos "a" que tienen un atributo llamado "class"
//li/a[@class='btn'] | Selecciona todos los elementos "a" que tienen un atributo "class" con un valor de "btn"


### Seleccionar nodos desconocidos

Los comodines XPath se pueden usar para seleccionar nodos HTML desconocidos.

Wildcard | Description
---- | --------
\* | Coincide con cualquier nodo de elemento
@* | Coincide con cualquier nodo de atributo
node() | Coincide con cualquier nodo de cualquier tipo

En la siguiente tabla, hemos enumerado algunas expresiones de ruta y el resultado de las expresiones:

Wildcard | Description
---- | --------
/ul/* | Selecciona todos los nodos de elementos secundarios del elemento librería
//* | Selecciona todos los elementos en el documento
//a[@*] | Selecciona todos los elementos de título que tienen al menos un atributo de cualquier tipo


### Seleccionar varias rutas

Al usar el | operador en una expresión XPath puede seleccionar varias rutas.

En la siguiente tabla, hemos enumerado algunas expresiones de ruta y el resultado de las expresiones:

Expression | Description
---- | --------
//book/title \| //book/price | Selecciona todos los elementos de título y precio de todos los elementos del libro
//title \| //price | Selecciona todos los elementos de título y precio en el documento
/bookstore/book/title \| //price | Selecciona todos los elementos de título del elemento de libro del elemento de librería Y todos los elementos de precio en el documento

### Enlaces externos
- [XPath Syntax](https://www.w3schools.com/xml/xpath_syntax.asp)
- [XML Path Language (XPath) 2.0 (Second Edition)](https://www.w3.org/TR/xpath20/)