# Bienvenido a Scrapercloud.com

Bienvenido a la documentación de Scrapercloud.com. Comience con algunas pruebas simples de cómo obtener la URL de un sitio y puede ir avanzando cuando lo necesite.

También hay un Tutorial más detallado que muestra paso a paso cómo crear un proyecto y agregar tareas programadas (Autoscraping).

Los patrones para obtener datos se describen en la sección Patrones para scapi.

```json
{
   "max_request":5,
   "patterns":[
   {
       "name":"root",
       "follow":["http://www.example.com"],
       "multiple":1
   },
   {
       "name":"enlaces",
       "follow":"//a/@href",
       "selectors":["root"],
       "multiple":1
   }]
}
```