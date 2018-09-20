# Funciones

  - [Definición de funciones](#definición-de-funciones)
  - [Llamando funciones](#llamando-funciones)
  - [Llamando funciones con un argumento XPath](#llamando-funciones-con-un-argumento-xpath)

### Definición de funciones

Puede utilizar functiones para excluir o modificar resultados de los xpath, o retornar algun
valor por defecto.

* El nombre de la función (opcional).
* Una lista de argumentos para la función, encerrados entre paréntesis y separados por comas (,).
* Las sentencias JavaScript que definen la función, encerradas por llaves, { }.

Por ejemplo, el siguiente código define una función simple:

```js
function(numero){ 
    return numero * numero;
}
```

La función toma un argumento, llamado numero. 
La función consiste de una sentencia que expresa el retorno del argumento de la función (el cual es, numero) multiplicado por sí mismo. 
La sentencia return especifica el valor retornado por la función.

### Llamando funciones

```js
function(numero){ 
    return numero * numero;
}(5)
```

La sentencia anterior llama a la función con el argumento 5. La función ejecuta sus sentencias y retorna el valor 25.

### Llamando funciones con un argumento XPath

```js
function(link){
    return link.indexOf('example.com') == -1 ? false : link
}(//ul/li/a/@href)
```

La sentencia anterior llama a la función con el argumento xpath, este sera remplazado por el valor que corresponda.
En este caso su valor sera reemplazado por el enlace obtenido por el xpath y en el caso que no sea del dominio retorna false

> Cuando se retorna false en una funcion este sera omitido y no sera ingresado

> El ámbito de la función es la función en la que es declarada o el programa entero si ésta es declarada en el nivel superior.

Enlaces externos:
    [Funciones - JavaScript | MDN](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide/Funciones)
