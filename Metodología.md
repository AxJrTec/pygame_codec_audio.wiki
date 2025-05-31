## Metodología

El desarrollo del proyecto se llevó a cabo siguiendo una serie de pasos que permitieron modificar adecuadamente el código base del juego Chimp, adaptándolo a las especificaciones. 

### 1. Análisis del código original

- Se revisó el archivo original `chimp.py` para identificar las secciones de:
- Cargar imágenes y sonidos (`load_image` y `load_sound`)
- Definir objetos del juego (`Fist` y `Chimp`)
- Administrar el ciclo principal de juego (`main`)

### 2. Preparación de los recursos 

- Se seleccionó una imagen de una jirafa y se redimensionó a las dimensiones de 54x79 píxeles para sustituir al chimpancé original.
- Se prepararon dos archivos de audio en formato `.wav`:
  - `punch_chavo.wav` como sonido de golpe.
  - `grito_ayuda.wav` como sonido de fallo.
- Todos los archivos se colocaron en el mismo directorio que el script principal para su correcta detección.

### 3. Modificaciones al código fuente

- Se ajustó la resolución de la ventana del juego a 800x600 píxeles utilizando `pg.display.set_mode((800, 600), pg.SCALED)`.
- Se cambió el archivo de imagen en la clase `Chimp` por `jirafa.bmp` 
- Se reemplazaron los sonidos originales en la función `main` con los nuevos sonidos.
- Se actualizó el texto del encabezado del juego por “Golpea a la Jirafa loca”.

### 4. Condiciones de operación

- Se ejecutó el programa en una Raspberry Pi 4b .
- Se verificó la instalación de las siguientes dependencias:
  - Python 3.11.2
  - Pygame 2.1.3
  - SDL2 y SDL_mixer compatibles (`libsdl2-ttf-2.0-0`, `libsdl2-mixer-2.0-0`)
- El juego se ejecutó desde terminal con el siguiente comando:
  python3 chimp.py
