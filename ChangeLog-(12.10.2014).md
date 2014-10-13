### Simulación de día (env_daynight_cycle)

1. Ahora el sistema funciona bajo las horas del día (0:00 y 23:59)
2. Los comandos _sv_daynight_hour_ y _sv_daynight_minute_ permiten ver y editar la hora del día.
3. Se ha removido el control sobre la luz ambiental (light_enviroment)

### Luz global (env_global_light)

1. Se ha reorganizado el código.
2. Se ha agregado el comando _cl_globallight_orthosize_ que controla el radio de iluminación de la luz. **TODO:** Los valores más altos proporcionan luz más realista pero sombras de menor calidad.
3. m_flShadowAtten ahora toma el valor del comando _r_flashlightshadowatten_
4. m_flShadowMapResolution ahora toma el valor del comando _r_flashlightdepthreshigh_
5. m_flShadowFilterSize ahora toma el valor del comando _r_projectedtexture_filter_
6. m_bShadowHighRes ahora tiene como valor _true_ **TODO:** ¿Esto afecta en algo?
7. m_bDrawShadowFrustum ahora tiene como valor _false_ (Elimina las líneas blancas de depuración)

### Sistema de iluminación

1. Se agregado el comando _r_projectedtexture_filter_ para controlar la calidad de las sombras generadas por la linterna y la luz global
2. Ahora se generaran 15 sombras de alta calidad primero.
3. Se ha solucionado un problema que ocasionaba que _m_DepthTextureCache_ guardará todos sus valores con la resolución normal en vez detomar en cuenta el valor de _MAX_DEPTH_TEXTURE_HIGHRES_SHADOWS_
4. _r_flashlightdepthreshigh_ ahora tiene como valor: 4096
5. _r_flashlightdepthres_ ahora tiene como valor: 2048