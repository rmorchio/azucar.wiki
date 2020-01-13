# Dashlets
Un dashlet es una vista de Sidecar, que tiene incorporado el comportamiento necesario para poder ser agregada a un tablero de mando. Por lo tanto, para crear un dashlet hacen falta tres archivos: el metadata (_**php**_), el controlador (**_js_**) y el template (**_hbs_**).
## Funciones y aspectos básicos de un dashlet
El dashlet se compone en realidad de tres vistas:
* **Preview:** Es la vista que aparece al previsualizar el dashlet en la lista de dashlets disponibles.
* **Configuración:** Es la vista que aparece al agregar un dashlet por primera vez, o al hacer clic en Editar.
* **Vista del dashlet:** Es la vista del dashlet en sí, cuyo comportamiento y apariencia tendremos que programar.
### Plugin de Sidecar
Para convertir a una vista cualquiera en un dashlet, es necesario incluir el plugin **Dashlet** a la misma. Esto se hace agregando el nombre del plugin a la variable global **plugins** de nuestra vista.

`plugins: ['Dashlet']`

Este plugin se encuentra en `include/javascript/sugar7/plugins/Dashlet.js` y lo que hace es:
* Configurar la altura máxima del dashlet
* Preconfigurar la variable **settings**, extrayéndola del metadata
* Agregar las vistas de configuración y previsualización
* Agregar el tracker de analytics
* Ejecutar la función **initDashlet**

### Función initialize
Es la función que se ejecuta al comienzo en cualquier vista de Sugar.

### Función initDashlet


### Función loadData
Es la función que se encargará de obtener la información que mostraremos en el dashlet.


## Tipos de dashlet nativos