### Director

1. Se ha agregado el comando "**director_spawn_addz**" que define cuanta altura se agrega a la creación de hijos, esto con el fin de experimentar si ese es el problema que ocasiona el bug de hijos apareciendo debajo del mapa.
2. Se ha agregado el comando "**director_angry_debug**" para mostrar información acerca de los aspectos a tomar para decidir el nivel de enojo del Director. (0 = Conforme, 20 = Inconforme)
3. El director ahora puede ejecutar un VScript al empezar un mapa. Estos deben estar ubicados en la carpeta **/scripts/vscripts/director/**

### Jugadores

1. Los jugadores ahora pueden ver su propio reflejo en espejos.

### Bots

1. Se ha agregado el comando "**bot_kick**" para expulsar a todos los Bots del juego.
2. Se ha solucionado un bug que ocasionaba que los Bots tomaran rutas cerca de un "trigger_hurt"
3. Se ha solucionado un bug que ocasionaba que los Bots no puedan hacer Respawn al morir.

### General

1. El ciclo de día y noche (env_daynight_cycle) ahora puede controlar las sombras estáticas y los _light_directional _del mapa.
2. En caso de que el sistema de iluminación global este desactivado, las sombras estáticas serán activadas.
