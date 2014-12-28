### Bots

1. Se han arreglado algunos problemas de navegación (ahora buscan una ruta válida hacia su destino)
2. Se ha mejorado la IA para los enemigos y el comportamiento.
3. Se han arreglado problemas al apuntar.
4. Ahora pueden buscar y recoger entidades de tipo "**item_ammo_**" y "**item_**"
5. Ahora huyen cuando les queda poca salud o su enemigo es más fuerte que ellos.
6. Ahora pueden cambiar su arma por una mejor. (Por ejemplo un weapon_m4 por un weapon_ak47)
7. Se han arreglado problemas al apuntar relacionados con el código de enemigos.
8. No perseguirán a los infectados (no son enemigos importantes)
9. Se ha agregado el comando "**bot_flashlight**"
10. Se ha agregado el comando "**bot_allow_teleport**"
11. Se ha agregado el comando "**bot_allow_respawn**"
12. Se ha agregado el comando "**bot_buddha**"
13. En el modo "_Supervivencia realista_" los Bots supervivientes irán a zonas aleatorias o a zonas marcadas con el atributo "**INSPECT_AREA**"
14. El comando "**bot_add_survivor**" agregara un Bot superviviente.


### Director

1. Se ha cambiado la música del Director cuando el modo de juego es "_Supervivencia Realista_"
2. El Director ahora solo controlara los "**logic_item_spawn**" que tengan el nombre "**@director_item_spawn**"
3. Los objetos creados por el Director ahora se llaman "**@director_item**"

### Jugadores

1. El ataque secundario (golpear) ahora tiene 1s de bloqueo (Comando: **sv_ap_weapon_straigth_interval**)
2. En el modo "_Supervivencia Realista_" los Jugadores no pueden caer incapacitados (Morirán al instante)

### Armas

1. Se ha agregado el comando "**sv_in_weapon_firerate**"
2. Se ha agregado el comando "**sv_in_weapon_bullet_spread**"
3. Se ha solucionado un bug que no permitía al sprite Muzzleflash aparecer.

### General

1. La entidad "director_spawn_item" se ha renombrado a "**logic_item_spawn**"
2. La entidad "item_tree" se ha renombrado a "**prop_tree**"
3. Se ha agregado el comando "**gm_survival_realistic**" para empezar una partida "_Supervivencia Realista_"
4. Se han creados los objetos: **item_ammo_all**, **item_ammo_556**, **item_ammo_68**, **item_ammo_9**, **item_ammo_10**
5. Se ha arreglado un bug que ocasionaba que el crosshair no se mostrará.
6. Se ha renombrado el comando "crosshair" a "**cl_crosshair**"
7. Se han creado los comandos: "cl_crosshair_r", "cl_crosshair_g", "cl_crosshair_b"

### Bugs conocidos

1. El sprite Muzzleflash aparece incorrectamente cuando esta en tercera persona.
2. En ocasiones los Bots pueden apartarse de la ruta establecida por querer predecir una ruta más cercana al siguiente nodo.
3. En ocasiones los Bots pueden quedarse congelados sin razón aparente.
4. En ocasiones los Bots pueden teletransportarse fuera del mapa.

### Notas

- Para probar una partida en modo "_Supervivencia realista_" escribe en la consola "exec start_realistic_survival"
- Si haces lo anterior escribe en la consola "exec configure_rs" para agregar Bots

![](http://i.imgur.com/09fBQwW.jpg)