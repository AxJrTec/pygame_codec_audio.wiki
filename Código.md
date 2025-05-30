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

Define dos funciones: `load_image()` para cargar y reescalar imágenes e identificar si la imagen tiene transparencia, y `load_sound()` para cargar sonidos o devolver un nulo si el mezclador de salida no está disponible.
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
    return image, image.get_rect()

def load_sound(name):
    class NoneSound:
        def play(self):
            pass

    if not pg.mixer or not pg.mixer.get_init():
        return NoneSound()

    fullname = os.path.join(data_dir, name)
    sound = pg.mixer.Sound(fullname)

    return sound
```
La clase Fist representa un puño que sigue al mouse y puede golpear objetos en pantalla. Su constructor __init__ carga la imagen del puño (fist.bmp) y establece su posición relativa al cursor usando un desplazamiento (fist_offset). También inicializa una bandera (punching) para saber si está en medio de un golpe.
```python3

# classes for our game objects
class Fist(pg.sprite.Sprite):
    """moves a clenched fist on the screen, following the mouse"""

    def __init__(self):
        pg.sprite.Sprite.__init__(self)  # call Sprite initializer
        self.image, self.rect = load_image("fist.bmp", -1)
        self.fist_offset = (-235, -80)
        self.punching = 
```
La función update se encarga de mover el puño a la posición actual del mouse, aplicando el desplazamiento para que no se dibuje exactamente encima del cursor. Si el puño está golpeando (punching es True), se mueve un poco más para simular el efecto del golpe.
```python3
  def update(self):
        """move the fist based on the mouse position"""
        pos = pg.mouse.get_pos()
        self.rect.topleft = pos
        self.rect.move_ip(self.fist_offset)
        if self.punching:
            self.rect.move_ip(15, 25)
```
La función punch intenta realizar un golpe sobre un objetivo (target). Si el puño no estaba golpeando antes, activa la bandera punching y crea una caja de colisión ligeramente más pequeña (hitbox) con inflate. Luego verifica si esta hitbox colisiona con el rectángulo del objetivo y devuelve True si hay colisión.
```python3
    def punch(self, target):
        """returns true if the fist collides with the target"""
        if not self.punching:
            self.punching = True
            hitbox = self.rect.inflate(-5, -5)
            return hitbox.colliderect(target.rect)
```
Finalmente, la función unpunch simplemente desactiva el estado de golpeo, permitiendo que el puño vuelva a su posición original y esté listo para golpear de nuevo.
```python3
    def unpunch(self):
        """called to pull the fist back"""
        self.punching = False
```
Define la clase de la jirafa, que se mueve horizontalmente por la pantalla. Si es golpeada, entra en un estado de giro con animación. Usa `_walk()` y `_spin()` según el estado de golpe o de fallo.

```python3
class Chimp(pg.sprite.Sprite):
    """moves a monkey critter across the screen. it can spin the
    monkey when it is punched."""

    def __init__(self):
        pg.sprite.Sprite.__init__(self)  # call Sprite initializer
        self.image, self.rect = load_image("jirafa.bmp", -1, 4)
        screen = pg.display.get_surface()
        self.area = screen.get_rect()
        self.rect.topleft = 10, 90
        self.move = 18
        self.dizzy = False

    def update(self):
        """walk or spin, depending on the monkeys state"""
        if self.dizzy:
            self._spin()
        else:
            self._walk()

    def _walk(self):
        """move the monkey across the screen, and turn at the ends"""
        newpos = self.rect.move((self.move, 0))
        if not self.area.contains(newpos):
            if self.rect.left < self.area.left or self.rect.right > self.area.right:
                self.move = -self.move
                newpos = self.rect.move((self.move, 0))
                self.image = pg.transform.flip(self.image, True, False)
        self.rect = newpos

    def _spin(self):
        """spin the monkey image"""
        center = self.rect.center
        self.dizzy = self.dizzy + 12
        if self.dizzy >= 360:
            self.dizzy = False
            self.image = self.original
        else:
            rotate = pg.transform.rotate
            self.image = rotate(self.original, self.dizzy)
        self.rect = self.image.get_rect(center=center)

    def punched(self):
        """this will cause the monkey to start spinning"""
        if not self.dizzy:
            self.dizzy = True
            self.original = self.image
```
Es el núcleo del juego: inicializa Pygame, crea la ventana, dibuja el fondo, muestra un texto, carga los recursos, gestiona eventos de entrada, actualiza las clases y dibuja la pantalla en un bucle de 60 cuadros por segundo.
```python3

def main():
    """this function is called when the program starts.
    it initializes everything it needs, then runs in
    a loop until the function returns."""
    # Initialize Everything
    pg.init()
    screen = pg.display.set_mode((800, 600), pg.SCALED)
    pg.display.set_caption("Jirafa Fever")
    pg.mouse.set_visible(False)

    # Create The Background
    background = pg.Surface(screen.get_size())
    background = background.convert()
    background.fill((170, 238, 187))

    # Put Text On The Background, Centered
    if pg.font:
        font = pg.font.Font(None, 64)
        text = font.render("Golpea a la Jirafa loca", True, (10, 10, 10))
        textpos = text.get_rect(centerx=background.get_width() / 2, y=10)
        background.blit(text, textpos)

    # Display The Background
    screen.blit(background, (0, 0))
    pg.display.flip()

    # Prepare Game Objects
    whiff_sound = load_sound("grito_ayuda.wav")
    punch_sound = load_sound("punch_chavo.wav")
    chimp = Chimp()
    fist = Fist()
    allsprites = pg.sprite.RenderPlain((chimp, fist))
    clock = pg.time.Clock()

    # Main Loop
    going = True
    while going:
        clock.tick(60)

        # Handle Input Events
        for event in pg.event.get():
            if event.type == pg.QUIT:
                going = False
            elif event.type == pg.KEYDOWN and event.key == pg.K_ESCAPE:
                going = False
            elif event.type == pg.MOUSEBUTTONDOWN:
                if fist.punch(chimp):
                    punch_sound.play()  # punch
                    chimp.punched()
                else:
                    whiff_sound.play()  # miss
            elif event.type == pg.MOUSEBUTTONUP:
                fist.unpunch()

        allsprites.update()

        # Draw Everything
        screen.blit(background, (0, 0))
        allsprites.draw(screen)
        pg.display.flip()

    pg.quit()
```
El bloque `if __name__ == "__main__"` garantiza que el juego solo se ejecute automáticamente si el archivo es ejecutado directamente, permitiendo también su uso como módulo.
```python3
# this calls the 'main' function when this script is executed
if __name__ == "__main__":
    main()
```

