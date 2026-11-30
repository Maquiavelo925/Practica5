PRÁCTICA 5 - OPTIMIZACIÓN DE UNA ESCENA VR

Proyecto VR basado en la Práctica 3 al que se le ha añadido un entorno de museo descargado de FAB y se ha optimizado paso a paso.

- Entorno de FAB: Museum, Plantilla base y soporte VR: Plantilla Virtual Reality de Unreal Engine 5.8 y Meta XR Plugin.
- Nivel principal: Content/Practica5/L_Museo_VR (configurado como mapa de inicio).
- Rama escena-inicial: Guarda la escena tal como quedó al integrarla, sin optimizar.
- Rama main: Contiene un commit por cada técnica aplicada, en este orden: iluminación, texturas, draw calls y LODs.


CÓMO SE HAN TOMADO LAS MEDIDAS

Todas las pruebas de rendimiento se han hecho en las mismas condiciones:
- Desde el mismo PlayerStart, mirando a lo largo de la galería principal.
- Ejecutando con -game -emulatestereo a 1920x1080 (dos ojos de 960x1080 con Instanced Stereo), con VSync y el límite de FPS desactivados.
- Usando stat fps, stat unit y stat rhi en pantalla.
- Grabando 15 segundos con csvprofile y lanzando ProfileGPU al final.
- Usando ListTextures para medir la memoria de texturas (tamaño total de todas las mips cargadas en el nivel).

Equipo de pruebas: Ryzen 7 7735HS y RTX 4060 Laptop.


RESULTADOS OBTENIDOS (INICIAL VS FINAL)

- FPS: de 30 a 164 (x5,4 más rápido)
- Frame (ms): de 33,3 ms a 6,1 ms (-82 %)
- CPU Game thread: de 5,8 ms a 4,5 ms (-22 %)
- CPU Render thread: de 33,3 ms a 6,1 ms (-82 %)
- GPU: de 20,3 ms a 4,6 ms (-77 %)
- Draw calls: de 600 a 374 (-38 %)
- Triángulos dibujados: de 6,88 M a 2,04 M (-70 %)
- Draw calls de sombras: de 204 a 2 (-99 %)
- Memoria de texturas (todas las mips): de 1278 MB a 244 MB (-81 %)

Las capturas del antes, el después y los pasos intermedios están guardadas en la carpeta Capturas/.


TÉCNICAS APLICADAS

1. Iluminación bakeada
Es lo que más ha mejorado el rendimiento. La escena original usaba Lumen, sombras virtuales y 14 luces móviles con sombra (de hecho salía el aviso de demasiadas luces móviles solapadas).
- Desactivado Lumen (GI y reflejos) y las Virtual Shadow Maps en la configuración del proyecto.
- Luces de las salas pasadas a Static; el sol y el sky light pasados a Stationary.
- Añadido un Lightmass Importance Volume cubriendo únicamente el museo.
- Revisadas las UV de lightmap de las mallas que fallaban y subida la resolución en suelos y paredes.
- Bakeado en Production subiendo los rebotes indirectos a 4 y ajustando la intensidad indirecta de las luces rectangulares para que el suelo no quedara oscuro.
Con esto las draw calls de sombras bajan de 204 a 2 y la GPU cae de 20 a 5,7 ms.

2. Optimización de texturas
El pack traía casi todo en 4K, innecesario para cuadros que se ven a dos metros en VR.
- Limitado el Max Texture Size según el tamaño e importancia de cada elemento: 2048 en color y normales (1024 en ORM) para suelo, columnas, bancos y estatuas; 1024 para cuadros; 1024 en color y 512 en el resto para techos; y 1024 en color/normales (512 en ORM) para lo demás.
- Las texturas ORM (oclusión, rugosidad y metálico) estaban como color con sRGB. Se han cambiado a compresión Masks sin sRGB, ajustando el sampler del material maestro.
La memoria total de texturas baja de 1278 a 234 MB, mejorando mucho la fluidez al moverse por el museo y evitando llenar la memoria del visor.

3. Reducción de Draw Calls
Se ha usado Merge Actors dividiendo la galería en cuatro tramos a lo largo del eje X y fusionando dentro de cada tramo las piezas que comparten material (marcos, molduras, columnas, módulos de techo, escaleras, postes y barandillas).
- Separarlo en tramos permite seguir descartando lo que queda detrás de la cámara.
- Se han mantenido los LODs originales y ajustado el tamaño de lightmap de cada bloque fusionado (máximo 512).
- Paredes, suelo, estatuas y cristales se dejaron sin fusionar por ser piezas muy grandes o translúcidas.
En total se pasan 623 piezas a 48 mallas (bajando de 769 actores a 194 y de 435 a 367 draw calls). No se usaron instancias (ISM/HISM) porque daban problemas con el bakeo de luz estática. Al fusionar postes y barandillas que venían configurados con Nanite, se copió su malla densa completa, lo que subió temporalmente los triángulos hasta arreglarlo en el siguiente paso.

4. LODs
- Desactivado Nanite en las 7 mallas de postes y barandillas que lo tenían activo (ya que no funciona con el forward shading de la plantilla VR).
- Generados 3 niveles de LOD (50 %, 25 % y 10 % de triángulos con screen size 0,5, 0,25 y 0,1) en las mallas que no tenían, dejando fuera las piezas pequeñas de menos de 500 triángulos.
- Ajustadas a mano las distancias de cambio en las estatuas.
- Reducido también el LOD0 al 15 % en postes y barandillas (pasando una barandilla de 279 K a 42 K triángulos sin pérdida visual) y vuelto a bakear la iluminación.
Los triángulos dibujados bajan de 6,7 M a 2,04 M y se alcanzan los 164 FPS finales.


CONCLUSIÓN

La iluminación bakeada, con mucha diferencia ha sido la que más cambio ha tenido. Por sí sola sube la escena de 30 a 151 FPS y baja la GPU de 20 a 5,7 ms. Lumen, las sombras virtuales y las 14 luces móviles hundían el rendimiento al tener que renderizarse dos veces en VR.

En segundo lugar están los LODs, que recortan dos tercios de los triángulos. La optimización de texturas apenas cambia los FPS en un punto fijo, pero reduce la memoria ocupada a una quinta parte, algo clave en visores VR. Por último, la fusión de mallas para reducir draw calls es lo que menos impacto tuvo porque Unreal 5 ya agrupa bastante por su cuenta.
