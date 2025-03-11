### ¿Qué es una imagen?

Una **imagen** es una representación visual de un objeto, escena o fenómeno capturado a través de un dispositivo óptico, como una cámara, un escáner o un sensor. En términos digitales, una imagen es un conjunto de datos que representa la distribución de intensidades de luz (o colores) en un espacio bidimensional (2D) o tridimensional (3D). Estas intensidades se organizan en una estructura de píxeles (elementos de imagen), donde cada píxel contiene información sobre el color o la intensidad de luz en un punto específico.

### Representación matemática de una imagen

En el ámbito del procesamiento de imágenes, una imagen se modela matemáticamente como una **función bidimensional** $\ f(x, y)\$, donde:

- $\ x\$ e $\ y\$ son las coordenadas espaciales que representan la posición de un píxel en la imagen.
- $\ f(x, y)\$ es el valor de intensidad o color en el punto $\ (x, y)\$.

#### 1. **Imagen en escala de grises**:
   - En una imagen en escala de grises, $\ f(x, y)\$ representa la intensidad de luz en el punto $\ (x, y) \$.
   - Matemáticamente, se expresa como:
     $\[
     f(x, y) \in [0, L-1]
     \]$
     Donde:
     - $\ L\$ es el número de niveles de intensidad (por ejemplo, 256 niveles para una imagen de 8 bits, donde $\( L = 256 \))$.
     - $\ f(x, y) = 0\$ representa el negro (ausencia de luz).
     - $\ f(x, y) = L-1\$ representa el blanco (máxima intensidad de luz).

<div align="center">
  <img src="https://github.com/Nobody-1321/image-processing-examples/blob/master/src/img_data/lena_gray.jpg" 
       alt="Representación de una imagen en escala de grises " 
       width="300px" height="300px">
</div>

<div align="center">
  <img src="https://github.com/Nobody-1321/image-processing-examples/blob/master/src/img_data/wiki_img/math_img_4.jpg" alt="Tipos">
</div>

<div align="center">

  Tipos comunes en una imagen. 

</div>

#### 2. **Imagen en color**:
   - Una imagen en color se representa como una combinación de tres funciones $\ f_R(x, y)\$, $\ f_G(x, y)\$, y $\ f_B(x, y)\$, que corresponden a los canales de color **rojo**, **verde** y **azul** (modelo RGB).
   - Matemáticamente, se expresa como:  

<div align="center">
  <img src="https://github.com/Nobody-1321/image-processing-examples/blob/master/src/img_data/wiki_img/math_img_1.jpg" alt="Representación matemática de una imagen en color">
</div>
     
<div align="center">

  Donde cada canal $\ f_R(x, y)\$, $\ f_G(x, y)\$, y $\ f_B(x, y)\$ tiene valores en el rango $\ [0, L-1] \$.

</div>

<div align="center">
  <img src="https://github.com/Nobody-1321/image-processing-examples/blob/master/src/img_data/lena.jpg" 
       alt="Representación matemática de una imagen en color" 
       width="300px" height="300px">
</div>

#### 3. **Imagen digital**:
   - En una imagen digital, la función $\ f(x, y)\$ se discretiza en una matriz de píxeles.
   - Si la imagen tiene un tamaño $\ M\$ $\ times\$ $\ N\$ (donde $\ M\$ es el número de filas y $\ N\$ el número de columnas), se representa como una matriz:

     <div align="center">
  <img src="https://github.com/Nobody-1321/image-processing-examples/blob/master/src/img_data/wiki_img/math_img_2.jpg" alt="Representación matemática de una imagen en color">
</div>

<div align="center">

   Cada elemento $\ f(i, j)\$ de la matriz corresponde al valor de intensidad o color en la posición $\ (i, j)\$.

</div>

<div align="center">
  <img src="https://github.com/Nobody-1321/image-processing-examples/blob/master/src/img_data/lena.jpg" 
       alt="Representación matemática de una imagen en color" 
       width="300px" height="300px">
</div>

#### 4. **Imagen en 3D**:
   - Para imágenes tridimensionales (como en tomografías o resonancias magnéticas), se añade una tercera coordenada \( z \), y la imagen se representa como una función $\ f(x, y, z)\$.
<div align="center">
  <img src="https://github.com/Nobody-1321/Learn-Image-Processing/blob/master/src/img_data/wiki_img/math_img_6.jpg" 
       alt="Representación matemática de una imagen en color" 
       width="300px" height="300px">
</div>

### Ejemplo práctico
Supongamos una imagen en escala de grises de 3x3 píxeles con 8 bits de profundidad (256 niveles de intensidad). Su representación matricial podría ser:

<div align="center">
  <img src="https://github.com/Nobody-1321/image-processing-examples/blob/master/src/img_data/wiki_img/math_img_3.jpg" alt="Representación matemática de una imagen en color">
</div>

- Aquí, $\ f(0, 0) = 50\$ representa un píxel oscuro en la esquina superior izquierda.
- $\ f(2, 1) = 255\$ representa un píxel blanco en la tercera fila y segunda columna.

### Resumen
Una imagen es una función matemática $\ f(x, y)\$ que mapea coordenadas espaciales a valores de intensidad o color. En el mundo digital, esta función se discretiza en una matriz de píxeles, lo que permite su procesamiento y análisis mediante algoritmos computacionales. Esta representación es la base para todas las operaciones en el procesamiento de imágenes.