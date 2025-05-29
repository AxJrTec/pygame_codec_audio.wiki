## Explicación de código 
En la primera sección del código se importan las librerias pygame y os, se comprueba el estado de disponibilidad de las fuentes y de la salida de audio de la Raspberry Pi, posteriormente se crean variables que contienen la ruta de los archivos que se usarán mas adelante
```python3
import os
import pygame as pg
if not pg.font:
    print("Warning, fonts disabled")
if not pg.mixer:
    print("Warning, sound disabled")

main_dir = os.path.split(os.path.abspath(__file__))[0]
data_dir = os.path.join(main_dir) 
```

Funciones 
```python3
def load_image(name, colorkey=None, scale=1):
    fullname = os.path.join(data_dir, name)
    image = pg.image.load(fullname)
    image = image.convert()

    size = image.get_size()
    size = (size[0] * scale, size[1] * scale)
    image = pg.transform.scale(image, size)

    if colorkey is not None:
        if colorkey == -1:
            colorkey = image.get_at((0, 0))
        image.set_colorkey(colorkey, pg.RLEACCEL)
    return image, image.get_rect()``

