# Histograma de una imagen.

Un **histograma** es una representación gráfica de la distribución de frecuencias de una, dos o tres variables. Se presenta en forma de barras, donde la superficie de cada una es proporcional a la frecuencia de los valores representados. Calcular el histograma de un conjunto de datos ayuda al análisis estadístico de los mismos.

### Histograma de una imagen RGB

El cálculo del histograma en una imagen de tres canales, como una imagen en color (RGB), implica analizar la distribución de intensidades de cada canal por separado: rojo, verde y azul. Para cada canal, se divide el rango de valores de intensidad (generalmente de 0 a 255) en **bins** (intervalos) y se cuenta la frecuencia de píxeles que caen en cada uno. Esto genera tres histogramas individuales, uno por canal, que permiten entender la distribución de colores y brillo en la imagen. Esta información es útil para tareas como ajustes de contraste, balance de color o análisis de características visuales.

<div align="center">

  <img src="https://github.com/Nobody-1321/Learn-Image-Processing/blob/master/src/img_data/wiki_img/histogram_fig_1.png" 
       alt="Representación de una imagen en escala de grises " 
       width="400px" height="400px">
</div>


### Histograma de una imagen en escala de grises.
En el caso de las imágenes en **escala de grises**, el histograma representa la distribución de niveles de intensidad de la imagen. Los niveles de gris en una imagen digital están definidos en un conjunto discreto de valores que van de **0 a 255**, donde:  

- **0** representa el negro absoluto.  
- **255** representa el blanco absoluto.  
- Los valores intermedios corresponden a distintos tonos de gris.  

El **histograma de niveles de gris** es un **arreglo unidimensional** de 256 posiciones, donde cada posición almacena la cantidad de píxeles que tienen un determinado nivel de gris. Formalmente, si $\ n_i\$ representa el número de píxeles con nivel de gris $\ i\$, el histograma $\ h(i)\$ se define como:  

<div align="center">

****$\ h(i) = n_i,\quad i \in [0, 255]\$****

</div>

Este histograma actúa como un **resumen de la imagen**, ya que captura **qué niveles de gris están presentes**.

#### Cálculo del Histograma.

El cálculo del histograma es un proceso directo:  
1. Se inicializa un arreglo de 256 posiciones en **cero**.  
2. Se recorren todos los píxeles de la imagen.  
3. Por cada nivel de gris encontrado, se incrementa el valor correspondiente en el arreglo.  

Al finalizar este proceso, cada posición en el arreglo contiene la cantidad de píxeles que presentan ese nivel de gris específico.  

<div align="center">

  <img src="https://github.com/Nobody-1321/Learn-Image-Processing/blob/master/src/img_data/wiki_img/histogram_fig_1.png" 
       alt="Representación del histograma en escala de grises " 
       width="400px" height="400px">
</div>


#### Histograma Normalizado  
Para obtener el **histograma normalizado**, cada valor del histograma se divide entre el número total de píxeles en la imagen:  



$$
\ h_n(i) = \frac{h(i)}{N}\
$$



donde $\ N = \text{ancho} \times \text{alto}\$ es el número total de píxeles.  

<div align="center">

  <img src="https://github.com/Nobody-1321/Learn-Image-Processing/blob/master/src/img_data/wiki_img/histogram_fig_2.png" 
       alt="Representación de una imagen en escala de grises " 
       width="400px" height="400px">
</div>


El histograma normalizado representa la **función de densidad de probabilidad (PDF)** de los niveles de gris en la imagen. Es decir, cada valor $\ h_n(i)\$ indica la probabilidad de que un píxel seleccionado al azar tenga el nivel de gris $\ i\$.  

<div align="center">


$$
\sum_{i=0}^{255} h_n(i) = 1
$$


</div>

A diferencia del histograma original, cuyos valores son enteros, el histograma normalizado contiene valores en punto flotante.

### Interpretación de Histogramas  

Los histogramas de niveles de gris permiten visualizar fácilmente las propiedades estadísticas de una imagen. Analizando la distribución de los valores en el histograma, es posible obtener información sobre la **luminosidad** y el **contraste** de la imagen.  

#### Luminosidad de la Imagen  
- **Imagen oscura:** Si la imagen es demasiado oscura, la mayoría de los valores del histograma estarán concentrados en los niveles de gris bajos (cercanos a 0). Esto significa que la imagen tiene muchos píxeles negros o de tonos muy oscuros.  
- **Imagen brillante:** Si la imagen es demasiado brillante, los valores del histograma estarán concentrados en los niveles de gris altos (cercanos a 255), lo que indica que predominan los píxeles blancos o de tonos claros.  
- **Imagen sobreexpuesta:** Cuando una imagen está sobreexpuesta, una gran cantidad de píxeles alcanzan el valor máximo de intensidad (255), lo que se refleja como un **pico pronunciado en el histograma en $\ h(255)\$**.  


<div align="center">

  <img src="https://github.com/Nobody-1321/Learn-Image-Processing/blob/master/src/img_data/wiki_img/hist_gray_imgs.jpg" 
       alt="Representación de una imagen en escala de grises " 
       width="1000px" height="600px">
</div>

<div align="center">
  Programa de referencia : `hist_graysacle.py`. 
</div>


#### Contraste de la Imagen  
- **Imagen de bajo contraste:** Si los valores del histograma están concentrados en un rango estrecho de niveles de gris, significa que la imagen tiene **poco contraste**. En este caso, la imagen puede parecer apagada o sin detalles bien diferenciados.  
- **Imagen de alto contraste:** Cuando los valores del histograma están bien distribuidos a lo largo de todo el rango (0-255), la imagen tiene **alto contraste**, lo que significa que hay una clara diferencia entre áreas oscuras y claras.  

El análisis del histograma es fundamental en muchas aplicaciones de procesamiento de imágenes, ya que permite diagnosticar problemas de iluminación y calidad de imagen, además de ser la base para técnicas de mejora como la **ecualización del histograma**.
