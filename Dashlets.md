# Dashlets
Un dashlet es una vista de Sidecar, que tiene incorporado el comportamiento necesario para poder ser agregada a un tablero de mando.
## Funciones y aspectos básicos de un dashlet
El dashlet se compone en realidad de tres vistas:
* Preview: Es la vista que aparece al previsualizar el dashlet en la lista de dashlets disponibles.
* Configuración: Es la vista que aparece al agregar un dashlet por primera vez, o al hacer clic en Editar.
* Vista del dashlet: Es la vista del dashlet en sí, cuyo comportamiento y apariencia tendremos que programar.
### Plugin de Sidecar
Para convertir a una vista cualquiera en un dashlet, es necesario incluir el plugin **Dashlet** a la misma. Esto se hace agregando el nombre del plugin a la variable global **plugins** de nuestra vista.

`plugins: ['Dashlet']`

### Función initialize
### Función initDashlet
### Función loadData


## Tipos de dashlet nativos