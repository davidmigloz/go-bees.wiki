# Conceptos teóricos

{En aquellos proyectos que necesiten para su comprensión y desarrollo de unos conceptos teóricos de una determinada materia o de un determinado dominio de conocimiento, debe existir un apartado que sintetice dichos conceptos.}

## Visión artificial

### Background Subtraction

El primer paso que realiza el algoritmo es la extracción del fondo, conocido como _background subtraction_ o _ foreground detection_. Entendemos por esto la clasificación de todos los píxeles de un determinado frame bien como fondo, o como primer plano [ [1] ]. En primer plano se engloban a todos los objetos en movimiento, mientras que en el fondo se encuentran todos los objetos estáticos junto con posibles sombras, cambios de iluminación u otros objetos en movimiento que no son de interés, como puede ser la rama de un árbol balanceándose por el viento. Se trata de un primer paso crítico, ya que algoritmos posteriores (detección y tracking) dependen en gran medida de los resultados de este.

En nuestro proyecto, la toma de imágenes se realiza mediante una cámara estática. Esto facilita en parte la detección del fondo, ya que se corresponderá con todos los píxeles estáticos. Sin embargo, como el entorno de trabajo es al aire libre, tenemos que lidiar también con cambios de iluminación, sombras, u otros objetos móviles que no son de nuestro interés (falsos positivos).

OpenCV implementa tres algoritmos de background subtraction (BackgroundSubtractorMOG, BackgroundSubtractorMOG2 y BackgroundSubtractorGMG) [ [2] ].

#### Simple subtraction
Se trata del algoritmo más simple, simplemente resta los pixeles de un frame con el siguiente

#### BackgroundSubtractorMOG




<!--- References -->

[1]: https://en.wikipedia.org/wiki/Background_subtraction
[2]: http://docs.opencv.org/master/db/d5c/tutorial_py_bg_subtraction.html