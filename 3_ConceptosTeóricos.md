# Conceptos teóricos

{En aquellos proyectos que necesiten para su comprensión y desarrollo de unos conceptos teóricos de una determinada materia o de un determinado dominio de conocimiento, debe existir un apartado que sintetice dichos conceptos.}

## Visión artificial

### Background Subtraction

En un sistema de vigilancia resulta de gran interés el poder extraer los objetos en movimiento. Esto se conoce como extracción del fondo, en inglés _background subtraction_ o _foreground detection_. Entendemos por esto la clasificación de todos los píxeles de un determinado frame bien como fondo, o como primer plano [ [1] ]. En primer plano se engloban a todos los objetos en movimiento, mientras que en el fondo se encuentran todos los objetos estáticos junto con posibles sombras, cambios de iluminación u otros objetos en movimiento que no son de interés, como puede ser la rama de un árbol balanceándose por el viento. Se trata de un paso crítico, ya que algoritmos posteriores (detección y tracking) dependen en gran medida de los resultados de este.

En nuestro proyecto, la toma de imágenes se realiza mediante una cámara estática. Esto facilita en parte la detección del fondo, ya que este se corresponderá con todos los píxeles estáticos. Sin embargo, trabajamos en un entorno al aire libre, tenemos que lidiar también con cambios de iluminación, sombras, u otros objetos móviles que no son de nuestro interés (falsos positivos).

Con OpenCV para Android podemos implementar varios algoritmos de extracción del fondo [ [2] ].

> Para aumentar el rendimiento, la toma de imágenes se realiza en escala de grises, en vez de a color.

#### Frame differencing
Se trata del algoritmo más sencillo. Simplemente resta los píxeles de un frame con otro tomado como modelo del fondo. Este modelo se puede extraer de una imagen estática del fondo tomada en algún instante de tiempo en el que no haya objetos en movimiento, o simplemente, puede ser el frame anterior al que se está procesando.

El algoritmo, al tomar un modelo del fondo tan sencillo, es poco robusto y puede ocasionar falsos positivos con cambios de iluminación, sombras u objetos del fondo con ligeros movimientos.

Para implementar este algoritmo con OpenCV, se hace uso de la función `Core.absdiff()`.

#### Averaging a background
Una mejora interesante del algoritmo anterior supone tomar como modelo del fondo un acumulado de los frames anteriores de acuerdo a un ratio de aprendizaje. De esta forma, se puede lidiar con cambios en el fondo de la imagen dinámicamente. El modelo se calcula de acuerdo a la siguiente fórmula:

![](https://latex.codecogs.com/gif.latex?%5CLARGE%20u_t%20%3D%20%281-%5Calpha%20%29u_%7Bt-1%7D&plus;%5Calpha%5C%20p_t)

`u_t = (1-\alpha )u_{t-1}+\alpha\ p_t`

Donde  p_t es el nuevo valor del píxel, u_{t-1} es la media del fondo en el instante t-1, u_t es la nueva media del fondo y \alpha es el ratio de aprendizaje (cómo de rápido olvida los frames anteriores) [ [2] ].

OpenCV provee la función `Imgproc.accumulateWeighted()` que implementa por nosotros la fórmula anterior. Haciendo uso de esta función y de la utilizada en la sección anterior podemos implementar este algoritmo.
 
#### BackgroundSubtractorMOG








<!--- References -->

[1]: https://en.wikipedia.org/wiki/Background_subtraction
[2]: http://docs.opencv.org/master/db/d5c/tutorial_py_bg_subtraction.html
[3]: https://www.packtpub.com/application-development/opencv-30-computer-vision-java