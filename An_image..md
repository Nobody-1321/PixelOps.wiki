### What is an Image?

An **image** is a visual representation of an object, scene, or phenomenon captured through an optical device, such as a camera, scanner, or sensor. In digital terms, an image is a set of data that represents the distribution of light intensities (or colors) in a two-dimensional (2D) or three-dimensional (3D) space. These intensities are organized into a structure of pixels (picture elements), where each pixel contains information about the color or light intensity at a specific point.

### Mathematical Representation of an Image

In the field of image processing, an image is mathematically modeled as a **two-dimensional function** \( f(x, y) \), where:

- \( x \) and \( y \) are the spatial coordinates representing the position of a pixel in the image.
- \( f(x, y) \) is the intensity or color value at the point \( (x, y) \).

#### 1. **Grayscale Image**:
   - In a grayscale image, \( f(x, y) \) represents the light intensity at the point \( (x, y) \).
   - Mathematically, it is expressed as:
     \[
     f(x, y) \in [0, L-1]
     \]
     Where:
     - \( L \) is the number of intensity levels (for example, 256 levels for an 8-bit image, where \( L = 256 \)).
     - \( f(x, y) = 0 \) represents black (absence of light).
     - \( f(x, y) = L-1 \) represents white (maximum light intensity).

#### 2. **Color Image**:
   - A color image is represented as a combination of three functions \( f_R(x, y) \), \( f_G(x, y) \), and \( f_B(x, y) \), corresponding to the **red**, **green**, and **blue** color channels (RGB model).
   - Mathematically, it is expressed as:
     \[
     f(x, y) = \begin{bmatrix} f_R(x, y) \\ f_G(x, y) \\ f_B(x, y) \end{bmatrix}
     \]
     Where each channel \( f_R(x, y) \), \( f_G(x, y) \), and \( f_B(x, y) \) has values in the range \( [0, L-1] \).

#### 3. **Digital Image**:
   - In a digital image, the function \( f(x, y) \) is discretized into a matrix of pixels.
   - If the image has a size of \( M \times N \) (where \( M \) is the number of rows and \( N \) the number of columns), it is represented as a matrix:
     \[
     I = \begin{bmatrix}
     f(0, 0) & f(0, 1) & \cdots & f(0, N-1) \\
     f(1, 0) & f(1, 1) & \cdots & f(1, N-1) \\
     \vdots & \vdots & \ddots & \vdots \\
     f(M-1, 0) & f(M-1, 1) & \cdots & f(M-1, N-1)
     \end{bmatrix}
     \]
   - Each element \( f(i, j) \) of the matrix corresponds to the intensity or color value at the position \( (i, j) \).

#### 4. **3D Image**:
   - For three-dimensional images (such as in tomography or MRI scans), a third coordinate \( z \) is added, and the image is represented as a function \( f(x, y, z) \).

### Practical Example
Consider a 3x3 pixel grayscale image with 8-bit depth (256 intensity levels). Its matrix representation could be:

\[
I = \begin{bmatrix}
50 & 100 & 150 \\
200 & 25 & 75 \\
0 & 255 & 100
\end{bmatrix}
\]

- Here, \( f(0, 0) = 50 \) represents a dark pixel in the top-left corner.
- \( f(2, 1) = 255 \) represents a white pixel in the third row and second column.

### Summary
An image is a mathematical function \( f(x, y) \) that maps spatial coordinates to intensity or color values. In the digital world, this function is discretized into a matrix of pixels, enabling its processing and analysis through computational algorithms. This representation is the foundation for all operations in image processing.