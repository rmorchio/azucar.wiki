# Introducción
Un dashlet es una vista de Sidecar, que tiene incorporado el comportamiento necesario para poder ser agregada a un tablero de mando. Por lo tanto, para crear un dashlet hacen falta tres archivos: el metadata (_**php**_), el controlador (**_js_**) y el template (**_hbs_**).

Al igual que cualquier vista normal, estos archivos deben tener el mismo nombre y estar ubicados en una carpeta de igual nombre dentro de `custom/clients/base/views`.

# Archivos de un dashlet
## Metadata

El archivo de metadata es el encargado de declarar a la vista como dashlet y consta de un array con dos elementos:
* **dashlets:** Contiene la declaración de la vista como dashlet junto con su etiqueta, descripción y la posibilidad de presetear valores a las variables de las vistas de configuración y previsualización.
* **panels:** Contiene los paneles y campos de la vista de configuración.

```php
$viewdefs['base']['view']['rssfeed'] = array(
    'dashlets' => array(
        array(
            'label' => 'LBL_RSS_FEED_DASHLET',
            'description' => 'LBL_RSS_FEED_DASHLET_DESCRIPTION',
            'config' => array(
                'limit' => 5,
                'auto_refresh' => 0,
            ),
            'preview' => array(
                'limit' => 5,
                'auto_refresh' => 0,
                'feed_url' => 'http://blog.sugarcrm.com/feed/',
            ),
        ),
    ),
    'panels' => array(
        array(
            'name' => 'panel_body',
            'columns' => 2,
            'labelsOnTop' => true,
            'placeholders' => true,
            'fields' => array(
                array(
                    'name' => 'feed_url',
                    'label' => 'LBL_RSS_FEED_URL',
                    'type' => 'text',
                    'span' => 12,
                    'required' => true,
                ),
                array(
                    'name' => 'limit',
                    'label' => 'LBL_RSS_FEED_ENTRIES_COUNT',
                    'type' => 'enum',
                    'options' => 'tasks_limit_options',
                ),
                array(
                    'name' => 'auto_refresh',
                    'label' => 'LBL_DASHLET_REFRESH_LABEL',
                    'type' => 'enum',
                    'options' => 'sugar7_dashlet_reports_auto_refresh_options',
                ),
            ),
        ),
    ),
);
```
## Controlador
El dashlet se compone en realidad de tres vistas:
* **Preview (previsualización):** Es la vista que aparece al previsualizar el dashlet en la lista de dashlets disponibles.
* **Configuración:** Es la vista que aparece al agregar un dashlet por primera vez, o al hacer clic en Editar.
* **Visualización:** Es la vista del dashlet en sí, cuyo comportamiento y apariencia tendremos que programar.
### Plugin de Sidecar
Para hacer que una vista cualquiera funcione como dashlet, es necesario incluir el plugin **Dashlet** a la misma. Esto se hace agregando el nombre del plugin a la variable global **plugins** de nuestra vista.

```
plugins: ['Dashlet']
```

Este plugin se encuentra en `include/javascript/sugar7/plugins/Dashlet.js` y lo que hace es:
* Configurar la altura máxima del dashlet
* Preconfigurar la variable **settings**, extrayéndola del metadata
* Agregar las vistas de configuración y previsualización
* Agregar el tracker de analytics
* Ejecutar la función **initDashlet**

### Función initialize
Es la función que se ejecuta al comienzo en cualquier vista de Sugar. En el caso de un dashlet, es la función encargada de agregar el plugin **Dashlet**. No es recomendable incluir lógica propia del dashlet en esta función.

### Función initDashlet
Es la primer función que se ejecuta al cargar el dashlet, luego de la función _initialize_, ya que se ejecuta desde el plugin de Sidecar. Es donde debe ir la lógica propia de inicialización del dashlet para cualquiera de las tres vistas que lo conforman.

Para saber si estamos en la vista de configuración, debemos consultar si existe `this.meta.config`:
```php
if (this.meta.config) {}
```

Para saber si estamos en la vista de previsualización, debemos consultar si existe `this.meta.preview`:
```php
if (this.meta.preview) {}
```

Si no se cumplen las condiciones de arriba, entonces estamos en la vista de visualización.


### Función loadData
Es la función que se encargará de obtener la información que mostraremos en nuestra vista de visualización del dashlet.

### Buenas prácticas 

## Tipos de dashlet nativos
Sugar ofrece más de un tipo de dashlet nativo con funcionalidades ya programadas, que podemos extender y utilizar a nuestro gusto.

### Tabbed dashlet o dashlet tabulado
Es un dashlet base que combina vista de lista con pestañas y puede encontrarse bajo el nombre **tabbed-dashlet**. Tiene la particularidad de combinar vista de lista con pestañas, permitiendo para cada pestaña aplicar un filtro distinto e incluso mostrar registros de distintos módulos por pestaña. Con la suficiente intervención podrían incluso mostrarse colecciones mixtas, es decir, listas de registros de distintos módulos combinados.

Un dashlet que extiende al tabbed dashlet es el de tareas activas (**active-tasks**). Analizar el código del mismo puede ser útil para crear nuevos dashlets extendiendo al dashlet tabulado.