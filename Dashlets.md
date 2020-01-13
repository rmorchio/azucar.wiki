# Dashlets
Un dashlet es una vista de Sidecar, que tiene incorporado el comportamiento necesario para poder ser agregada a un tablero de mando.
## Funciones y aspectos básicos de un dashlet
### Plugin de Sidecar
Para convertir a una vista cualquiera en un dashlet, es necesario incluir el plugin **Dashlet** a la misma. Esto se hace agregando el nombre del plugin a la variable global **plugins** de nuestra vista.

`plugins: ['Dashlet']`
## Tipos de dashlet nativos