# UPM06e-Battery-Laser-GCode
Códigos G-Code del corte láser para la batería del monoplaza UPM06e
# Códigos G-Code - Batería UPM06e (Corte Láser)

Bienvenido a este repositorio complementario al Trabajo de Fin de Máster: **"Diseño de la estructura de la batería alta tensión del UPM06e y su corte láser"**.

Este espacio almacena los archivos íntegros de control numérico (G-Code) generados mediante el software Aspire y ejecutados en la mesa CNC del Centro Láser de la Universidad Politécnica de Madrid.

## Contenido del repositorio
Aquí se encuentran los archivos `.txt` funcionales correspondientes a las distintas piezas de aluminio (EN AW-5754 H111) que conforman la estructura del acumulador:

* `Base.txt`
* `Separacion_Stacks.txt`
* `Separacion_Reles_Stacks_1_10.txt`
* `Separacion_Reles_Stack_11.txt`
* `Separacion_Intermedia.txt`
* `Pared_Trasera.txt`
* `Pared_Lateral.txt`

## Parámetros generales configurados
Dentro de los códigos se pueden observar las variables de velocidad ajustadas según la parametrización del estudio:
* **F#1**: Velocidad de movimiento libre.
* **F#2**: Velocidad de aproximación.
* **F#3**: Velocidad de corte.
* **M03 / M05**: Apertura y cierre del haz láser.
