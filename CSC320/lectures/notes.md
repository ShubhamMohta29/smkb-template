---
type: Notes
---

# Notes

## Lec 1

*See also: [Homogeneous coordinates](../concepts/homogeneous-coordinates.md), [Affine transformations](../concepts/affine-transformations.md), [Homography](../concepts/homography.md).*

Simple 2D geometric image manipulations:

- Scaling
- Linear Warping
![This is an example](LinearWarping.png)

$$\text{Cartesian Co-ords -> Homogenous Co-ords of point p}$$
$$
\begin{bmatrix}
x\\
y
\end{bmatrix}
->
\begin{bmatrix}
x\\
y\\
1
\end{bmatrix}
$$
, where:
$$
\begin{bmatrix}
x\\
y\\
1
\end{bmatrix}
\overset{\sim}{=}
\begin{bmatrix}
2x\\
2y\\
2
\end{bmatrix}
\overset{\sim}{=}
\begin{bmatrix}
-5x\\
-5y\\
-5
\end{bmatrix}
\overset{\sim}{=}
\begin{bmatrix}
\lambda x\\
\lambda y\\
\lambda
\end{bmatrix}
$$

For any $\lambda \neq 0, \lambda x, \lambda y \text{ and } \lambda$ are called the homogenous co-ords of point $p$.\
Two vectors of homogenous co-ords $v_1 = \begin{bmatrix}x \\ y \\ w\end{bmatrix}$ and $v_2 = \begin{bmatrix}x' \\ y' \\ w'\end{bmatrix}$ are called equal if they represent the same 2D point.

\
To convert from Homogenous co-ords to cartesian co-ords, make the last entry 1 by diving the all the vector entries with the last entry and then removing the last entry (which will be 1).
$$
\begin{bmatrix}x \\ y \\ w\end{bmatrix} \rightarrow
\begin{bmatrix}x/w \\ y/w \\ 1\end{bmatrix} \rightarrow
\begin{bmatrix} x/w \\ y/w\end{bmatrix}
$$

\
$\lim_{\epsilon \rightarrow 0}\begin{bmatrix}a \\ 0 \\ \epsilon\end{bmatrix}$ will point to $\infty$ on the x-axis.\
$\lim_{\epsilon \rightarrow 0}\begin{bmatrix}0 \\ a \\ \epsilon\end{bmatrix}$ will point to $\infty$ on the y-axis.\
$\lim_{\epsilon \rightarrow 0}\begin{bmatrix}a \\ b \\ \epsilon\end{bmatrix}$ will point to $\infty$ on the line that goes through that point and the origin.\
Point at $\infty$ have their last co-ordinate equal to 0. Points at $\infty$ are also referred to as ideal points.

\
Homogenous co-ords of a line with equation $ax +by +c =0$ are $\begin{bmatrix}a \\ b \\ c\end{bmatrix}$ and satisfy $l^T \cdot p = 0$ where $l$ is the equation of the line in homogenous co-ords.

If we have two points, then we can get the equation of the line because the line $l$ must satisfy $l^T \cdot p_1 = 0$ and $l^T \cdot p_2 = 0$ ($l$ is $\perp$ to both $p_1 \text{ and } p_2$). Hence, $l = p_1 \times p_2$. For calculations we will first convert to homogenous co-ords and then take the cross-product.

If we have two lines, then we can get the co-ords of the point of intersection, because the point $p$ must satisfy $l_1^T \cdot p = 0 \text{ \space and \space } l_2^T \cdot p = 0$. Hence, $p = l_1 \times l_2$. If the $3^{rd}$ co-ord is 0, then the point of intersection lies at $\infty$ and the lines are parallel.

### 3x3 transformations matrices

- Identity - doesnt change : $\begin{bmatrix}x' \\ y' \\ z'\end{bmatrix} \overset{\sim}{=} \begin{bmatrix}x \\ y \\ 1\end{bmatrix} = \begin{bmatrix}1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1\end{bmatrix}\begin{bmatrix}x \\ y \\ 1\end{bmatrix}$

- 2D Stretching along x-axis: $\begin{bmatrix}x' \\ y' \\ z'\end{bmatrix} \overset{\sim}{=} \begin{bmatrix}sx \\ y \\ 1\end{bmatrix} = \begin{bmatrix}s & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1\end{bmatrix}\begin{bmatrix}x \\ y \\ 1\end{bmatrix}$

- 2D stretching along y-axis: $\begin{bmatrix}x' \\ y' \\ z'\end{bmatrix} \overset{\sim}{=} \begin{bmatrix}x \\ sy \\ 1\end{bmatrix} = \begin{bmatrix}1 & 0 & 0 \\ 0 & s & 0 \\ 0 & 0 & 1\end{bmatrix}\begin{bmatrix}x \\ y \\ 1\end{bmatrix}$
  - to inverse the stretch, divide by $1/s$ where we are multiplying with $s$

- 2D shear along y-axis: $\begin{bmatrix}x' \\ y' \\ z'\end{bmatrix} \overset{\sim}{=} \begin{bmatrix}x \\ hx + y \\ 1\end{bmatrix} = \begin{bmatrix}1 & 0 & 0 \\ h & 1 & 0 \\ 0 & 0 & 1\end{bmatrix}\begin{bmatrix}x \\ y \\ 1\end{bmatrix}$

- 2D shear along x-axis: $\begin{bmatrix}x' \\ y' \\ z'\end{bmatrix} \overset{\sim}{=} \begin{bmatrix}x + hy \\ y \\ 1\end{bmatrix} = \begin{bmatrix}1 & h & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1\end{bmatrix}\begin{bmatrix}x \\ y \\ 1\end{bmatrix}$
  - to inverse a shear, make the $h$ negative

- 2D rotation by angle $\phi$: $\begin{bmatrix}x' \\ y' \\ z'\end{bmatrix} \overset{\sim}{=} \begin{bmatrix}x\cos{\phi} - y\sin{\phi} \\ x\sin{\phi} + y\cos{\phi} \\ 1\end{bmatrix} = \begin{bmatrix}\cos \phi & - \sin \phi & 0 \\ \sin \phi & \cos \phi & 0 \\ 0 & 0 & 1\end{bmatrix}\begin{bmatrix}x \\ y \\ 1\end{bmatrix}$
  - for inverse, replace $\phi$ with $-\phi$

- 2D translation along x: $\begin{bmatrix}x' \\ y' \\ z'\end{bmatrix} \overset{\sim}{=} \begin{bmatrix}x + d \\ y \\ 1\end{bmatrix} = \begin{bmatrix}1 & 0 & d \\ 0 & 1 & 0 \\ 0 & 0 & 1\end{bmatrix}\begin{bmatrix}x \\ y \\ 1\end{bmatrix}$

- 2D translation along y: $\begin{bmatrix}x' \\ y' \\ z'\end{bmatrix} \overset{\sim}{=} \begin{bmatrix}x \\ y + d \\ 1\end{bmatrix} = \begin{bmatrix}1 & 0 & 0 \\ 0 & 1 & d \\ 0 & 0 & 1\end{bmatrix}\begin{bmatrix}x \\ y \\ 1\end{bmatrix}$
  - to inverse a transition, make replace $d$ with $-d$

\
Affine 2D transformation is any combination of scaling, shearing, rotation and translation, and will hv the matrix $\begin{bmatrix}a & b & c \\ d & e & f \\ 0 & 0 & g\end{bmatrix}$.

Under affine transformations:

- lengths may change
- angles may change
- parallelism is **PRESERVED** (happens because of the two zeroes in the bottom row of the matrix. Changing any 1 or both of these two zeroes causes the parallelism to not be preserved)

Hence, another definition of Affine transformations is any invertible $3 \times 3$ matrix that preserves the points at $\infty$

\
Homogrophy is any 2D transform of homogenous co-ords that is represented by an invertible $3 \times 3$ matrix of the form $\begin{bmatrix}a & b & c \\ d & e & f \\ l & m & g\end{bmatrix}$.\
Lines remain lines even after a Homogrophy because the matrix changes both the point $p$ and the line $l$. So, $p' = Hp$ and $l' = Hl$ and $l^T \cdot p = 0 \text { and } (l')^T \cdot p' =0$\
Proof:

- Set $l' = (H ^{-1})^T l$
- $(l')^Tp' = l^TH^{-1}Hp = l^Tp = 0$

## Lec 2

*See also: [Pinhole camera model](../concepts/pinhole-camera-model.md), [Homography](../concepts/homography.md), [Vanishing points and the horizon](../concepts/vanishing-points.md).*

Stitching - transforming multiple images to one co-ordinate system/one big destination array

Smaller aperture (or pinhole), dimmer the image but its clearer. because aperture blocks out most of the incoming light. Bigger aperture, brighter and blurrier image\
Image plane is where the new flipped image is formed after the rays go through the aperture.\
Use the lenses to focus the light so that we dont need to use a tiny aperture and lose all the light.

\
Distance btwn image plane and aperture plane is the focal length $f$. Smaller $f$ means the image is smaller\
The aperture point is the **centre of projection**

\
In pinhole camera, lines map to lines\
In wide angle cameras, that isnt necessarily true

\
![Focal](Focal.png)
From similar triangles, $y_i = \frac{f}{z_0}y_0$\
This can be extended to the 3D. For $\begin{bmatrix}x_0 \\ y_0 \\ z_0 \end{bmatrix} \to \begin{bmatrix}x_i \\ y_i \\ z_i \end{bmatrix}$

- $z_i = \frac{f}{z_0}\cdot z_0 = f$
- $y_i = \frac{f}{z_0}\cdot y_0$
- $x_i = \frac{f}{z_0}\cdot x_0$

Which makes $\begin{bmatrix}x_i \\ y_i \\ z_i \end{bmatrix} = \frac{f}{z_0} \begin{bmatrix}x_0 \\ y_0 \\ z_0 \end{bmatrix}$\
This means that $\begin{bmatrix}x_i \\ y_i \\ z_i \end{bmatrix} \~=  \begin{bmatrix}x_0 \\ y_0 \\ z_0 \end{bmatrix}$

The Cartesian 3D co-ords $\begin{bmatrix}x_0 \\ y_0 \\ z_0 \end{bmatrix}$ become $\begin{bmatrix}x_0 \\ y_0 \\ z_0 \\ 1\end{bmatrix}$ in Homogenous 3D co-ords.

Homogenous 2D co-ord $\to$ Homogenous 3D co-ords
$$\begin{bmatrix}x_i \\ y_i \\ 1 \end{bmatrix} = \begin{bmatrix}\frac{f}{z_0}x_0 \\ \frac{f}{z_0}y_0 \\ 1 \end{bmatrix} \~= \begin{bmatrix}f & 0 & 0 & 0 \\ 0 & f & 0 & 0 \\ 0 & 0 & 1 & 0 \end{bmatrix}\begin{bmatrix}x_0 \\ y_0 \\ z_0 \\ 1 \end{bmatrix}$$

\
Homogrophy based unwarping of images are possible because

- line in one image are lines in the other image
- each line in one image is transformed to a *unique* line in the other

If the mapping from lines on the 3D plane to lines in the image is *linear* and *invertible*, then it is descirbed by a 3 $\times$ 3 homogrophy

When can be photos be homography-aligned

|Can be aligned|Can not be aligned|
|---|---|
|any perspective image of a plane|images on non planar surfaces taken from different centers of projection|
|perspective images of any scene taken from same centre of projection|images with non linear distortion|

Can compute the matrix H given sufficiently many correspondences (at least 4 for a unique solution).

What can 2D tell us about the 3D world:

- nothing really: not preserved under homogrophies (lenghts, angles, parallelism)
- if we have some side info, potentially a lot. Examples of side info are:
  - known dimensions/lengths/angles for some objects
  - surfaces known to be planar
  - lines known to be parallel

Parallel lines on a 3D plane converge to a point at infinity on the plane.\
The vanishing point is the projection of that point at infinity\
Vanishing points of a plane lie on a vanishing line
![Vanishing Line Illustration](VanishingLine.png)
The horizon is the vanishing line of the ground plane.
> Important note: 3D lines whose projections converge are not necessarily parallel
![Convergence NOT Parallel-ity?](ConvergeNotParallel.png)

## Lec 3

*See also: [Taxonomy of image transformations](../concepts/image-transformation-taxonomy.md).*

Taxonomy of image transformations depends on asking two key questions:
- *what* is being transformed
- _how_ is it being transformed

A transformation $T$ is linear iff $T[a_1f_1(x) + a_2f_2(x)] = a_1T[f_1(x)] + a_2T[f_2(x)]$ for any $a_1,a_2$ and continuous functions $f_1, f_2$

### Geometric Transformations

- co-ordinates only

Has two types

- linear (homography warping)
- non-linear - when straight lines are not preserved (if a line is stright in the OG image, it can now be curved)
![Non linear Geomtric Transformation](NonLinearGeomtricTransform.png)

### Intensity Transformations

- intensities/colors only

- Point-wise
  - linear
  - non-linear
  - $T$ (transformation matrix/function) transforms intensities independently at each pixel
  ![Point Wise Intensity/Color Transformation Example](PointWiseIntensityColorTransformationEx.png)

- Local: output intensity at pixel $p$ is a function of $p$'s local neighborhood.
  - linear
  - non-linear
  - aka filters. The size of a filter's neighborhood is often referred to as the filter scale
    - blurring
    - sharpening
    - edge enhancement

- Global: output intensity at pixel $p$ is a function of potentially the entire image

### Domain Transformations

- image representation is changed (image is no longer expressed as a function of pixel co-ordinates any more)
  - linear
  - non-linear

<!-- smkb:ingested-through -->
