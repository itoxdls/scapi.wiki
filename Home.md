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
### Tareas programadas

Cree tareas programadas para obtener contenido en una fecha y hora especifica y puede configurarlo como lo haría en un cron

```
Example of job definition:
    .---------------- minute (0 - 59)
    |  .------------- hour (0 - 23)
    |  |  .---------- day of month (1 - 31)
    |  |  |  .------- month (1 - 12) OR jan,feb,mar,apr ...
    |  |  |  |  .---- day of week (0 - 6) (Sunday=0 or 7) OR sun,mon,tue,wed,thu,fri,sat
    |  |  |  |  |
    *  *  *  *  *
```

