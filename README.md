# ITCM - Instituto Tecnológico de Ciudad Madero
## Materia: Gráficación 2:00 - 3:00
## Alumno: **José Ramiro Márquez Aguayo**

## Repositorio

Este repositorio contiene las actividades de las Sesiones 4, 5 y 6, incluyendo **8 ejercicios** y **2 mini-proyectos**, todos implementados utilizando la librería **Pygame** de Python. Estos ejercicios exploran conceptos avanzados como la animación basada en física, las transformaciones de imágenes, la animación de sprites y la lógica de detección de colisiones para juegos simples.

## Requisitos y Configuración

Para ejecutar cualquiera de estos *scripts*, necesitas tener **Python** y la librería **Pygame** instalada.

1.  **Instalar Pygame:** Abre tu terminal o línea de comandos y ejecuta:
    ```bash
    pip install pygame
    ```
2.  **Organización:** Asegúrate de que las carpetas `Sesion_5` contengan las imágenes requeridas para los ejercicios (`queen.png`, `eevee.png`, `Fuego.png`) o ajusta las rutas de las imágenes en los archivos `.py` correspondientes.

---

## Contenido del Repositorio

### I. Animación y Física (Sesión 4) 

| Nombre del Archivo | Descripción de la Funcionalidad |
| :--- | :--- |
| `sesion4_ej1.py` | **Rebote con Velocidad.** Simulación de un círculo que rebota en los bordes de la ventana, aumentando su velocidad un **10%** en cada colisión. |
| `sesion4_ej2.py` | **Animación de Pulsación.** Un círculo en el centro de la pantalla cambia su radio de forma continua, creando un efecto de **pulsación o latido**. |
| `sesion4_ej3.py` | **Simulación de Gravedad.** Simulación de una pelota que cae por gravedad y rebota en el suelo, perdiendo un **20% de su energía** de rebote en cada colisión. |

---

### II. Imágenes y Transformaciones (Sesión 5) 

| Nombre del Archivo | Descripción de la Funcionalidad |
| :--- | :--- |
| `sesion5_ej1.py` | **Ajuste de Tamaño Dinámico.** Permite escalar una imagen cargada (`eevee.png`) presionando las teclas **`+`** y **`-`**, manteniendo su posición central. |
| `sesion5_ej2.py` | **Sprite Animado.** Carga una hoja de sprites (`Fuego.png`) y la anima, mostrando cada **frame** secuencialmente para crear el efecto de fuego. |
| `sesion5_mini.py` | **Personaje que Mira al Ratón.** Un personaje (`queen.png`) se mueve con el teclado (`W, A, S, D`) y su imagen **rota** constantemente para apuntar al **cursor del ratón**. |

---

### III. Detección de Colisiones y Juego (Sesión 6) 

| Nombre del Archivo | Descripción de la Funcionalidad |
| :--- | :--- |
| `sesion6_ej1.py` | **Colisión con Cambio de Color.** Un jugador se mueve con las flechas y **cambia de color** (Azul a Verde) al colisionar con un objetivo estático de color Rojo. |
| `sesion6_ej2.py` | **Recolección de Objetos.** Juego simple donde el jugador debe recolectar objetos (**círculos negros**) para **aumentar un contador** y generar un nuevo objeto aleatorio. |
| `sesion6_ej3.py` | **Evitar Obstáculos (Game Over).** El jugador se mueve para evitar círculos que caen desde la parte superior de la pantalla. Si colisiona, se activa la pantalla de **Game Over** (reinicia con `R`). |
| **`sesion6_mini.py`** | **Juego del Chango: Recolección y Obstáculos.** (Según descripción) Un personaje se mueve horizontalmente (chango) para recoger objetos (bananas/monedas) y evitar obstáculos (cocos), llevando el conteo de puntos y activando un estado de pérdida al colisionar con un obstáculo. |
