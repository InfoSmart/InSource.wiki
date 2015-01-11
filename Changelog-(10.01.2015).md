### Director

1. Se ha agregado el comando "**director_spawn_addz**" para definir cuanta altura se debe agregar al crear un hijo.
2. El Director ahora ejecutará el archivo VScript con nombre del mapa cargado en la carpeta **/scripts/vscripts/director/**
3. Ahora si el comando "**director_banareas**" se encuentra en **0** el Director ignorara los baneos ya definidos.
3. Se han corregido fallos menores.


### Bots

1. Se ha agregado el comando "**bot_aim_bodypart**" que define si los Bots apuntaran a una parte del cuerpo del enemigo dependiendo de su "Dificultad"
2. Se ha agregado el comando "**bot_force_skill**" que fuerza la creación de Bots con la dificultad indicada. (-1 = Al azar, 0 = Fácil, 1 = Normal, 2 = Difícil, 3 = Experto)
3. Se ha agregado el comando "**bot_aim_error_margin**" que define si los Bots tendrán un pequeño margen de error al apuntar.
4. Se ha agregado más margen de distancia entre el Bot y el enemigo para apuntar o agacharse.

### Armas

1. Se ha aumentado el daño de todas las armas.
2. Se ha disminuido la propagación de balas de todas las armas.
3. Se ha eliminado temporalmente que las armas muevan su ubicación al apuntar (solo habrá zoom)
6. Se ha aumentado la cadencia de disparo de **weapon_ak47** y **weapon_mrc**
7. Se ha disminuido la cadencia de disparo de **weapon_pistol**

### Jugadores

1. Se ha creado el archivo **scripts/playermodels_hands.txt** que define los modelos de manos a usar dependiendo del modelo del Jugador.
2. Los Jugadores ahora pueden ver su propio reflejo en los espejos y el agua (este último sin confirmar).
3. Se ha solucionado un bug que ocasionaba que la linterna de otro jugador crasheara el Juego.
4. Se ha solucionado un bug que no permitía dibujar el Viewmodel del jugador que se estaba viendo en modo espectador.
5. Se ha solucionado un bug que ocasionaba que la linterna no se acoplara correctamente al arma o al Jugador.
6. Se ha disminuido los efectos de "Post-procesado" al incapacitarse.
7. Se ha aumentado la velocidad de los Jugadores.

### General

1. Se ha arreglado un bug que no permitía al Viewmodel de las manos aparecer.
2. El comando "**vm_draw_always**" ahora mostrará los Viewmodel sin importar si la cámara esta en primera o tercera persona.
3. Se ha reactivado el código que permite al pasto de ciertas texturas poder moverse "con el aire" y estirarse conforme pasa el Jugador.
4. Se ha agregado el keyvalue "**timeofday**" (Hora del día) en la configuración del mapa en Hammer Editor; permitirá a los Bots y otros sistemas saber que hora del día es en un mapa sin "**env_daynight_cycle**"
5. Se han solucionado fallos menores.

![](http://i.imgur.com/Ge1PRIA.jpg)