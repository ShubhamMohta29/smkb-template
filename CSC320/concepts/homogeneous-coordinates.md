---
type: Concept
title: Homogeneous coordinates
description: Representing 2D points and lines with an extra coordinate so translation, points at infinity, and line operations become linear algebra.
status: draft
generated: { by: claude/sonnet-5, at: 2026-11-05T05:00:00Z }
sources:
  - id: csc320-lec1
    resource: /CSC320/lectures/notes.md#lec-1
    title: "CSC320 lecture notes: Lec 1"
---

# Homogeneous coordinates

A Cartesian 2D point $(x, y)$ becomes the homogeneous point $(x, y, 1)$. More generally, any
$(\lambda x, \lambda y, \lambda)$ for $\lambda \neq 0$ represents the *same* point — homogeneous
coordinates are only defined up to scale.[^csc320-lec1]

## Converting back

To go from homogeneous $(x, y, w)$ to Cartesian, divide by the last entry and drop it:
$(x, y, w) \to (x/w, y/w)$.

## Points at infinity

Taking the limit $w \to 0$ sends a homogeneous point off to infinity in the direction $(x, y)$.
Points with last coordinate 0 are **ideal points** (points at infinity); they have no Cartesian
equivalent since the division is undefined.

## Lines in homogeneous form

A line $ax + by + c = 0$ is represented by the vector $(a, b, c)$. A point $p$ lies on line $l$
iff $l^T p = 0$.

- **Line through two points:** $l = p_1 \times p_2$ (cross product), since $l$ must be
  perpendicular to both points in the homogeneous sense.
- **Intersection of two lines:** $p = l_1 \times l_2$. If the resulting point's third coordinate
  is 0, the lines are parallel and meet only at infinity.

This is what makes [homography](homography.md) and [affine transformations](affine-transformations.md)
expressible as ordinary matrix multiplication: translation, which isn't linear in Cartesian
coordinates, becomes linear once points carry this extra coordinate.

### Why translation specifically needs this trick

In plain Cartesian coordinates, translating $(x,y)$ by $(d_x, d_y)$ is $(x+d_x, y+d_y)$ — *addition*,
not a matrix-vector product, so it can't be folded into the same linear-algebra machinery as
rotation or scaling. In homogeneous coordinates, the same shift becomes
$\begin{bmatrix}1&0&d_x\\0&1&d_y\\0&0&1\end{bmatrix}\begin{bmatrix}x\\y\\1\end{bmatrix} =
\begin{bmatrix}x+d_x\\y+d_y\\1\end{bmatrix}$ — an ordinary matrix multiply, because the fixed "1" in
the third slot gives translation something to multiply against. This is the concrete reason every
[affine transformation](affine-transformations.md) table entry, translation included, can be
written and composed as a single kind of object (a 3×3 matrix) instead of needing one offset rule
that works differently from everything else.

### Worked example: line through two points, and checking a third point against it

Points $p_1 = (1,2)$ and $p_2 = (3,2)$ in homogeneous form are $(1,2,1)$ and $(3,2,1)$. Their cross
product (using $(x,y,w) \times (x',y',w') = (yw'-y'w,\ wx'-w'x,\ xy'-x'y)$):
$$l = p_1 \times p_2 = (2\cdot1 - 2\cdot1,\ 1\cdot3 - 1\cdot1,\ 1\cdot2 - 3\cdot2) = (0, 2, -4)$$
Scaling by $\tfrac12$ (homogeneous vectors are scale-invariant): $l = (0, 1, -2)$, i.e. the line
$y - 2 = 0$ — correctly recovering the horizontal line through both points. Now check whether
$p_3 = (5, 2)$ lies on it: $l^T p_3 = 0(5) + 1(2) - 2(1) = 0$. It does, confirming the incidence
test $l^T p = 0$ without ever leaving homogeneous coordinates.

## Used by

- [Affine transformations](affine-transformations.md) — the 3×3 matrices that act on these coordinates.
- [Homography](homography.md) — the general invertible 3×3 map.
- [Vanishing points](vanishing-points.md) — points at infinity projected into an image.

## Check yourself

1. Why does scaling a homogeneous vector $(x,y,w)$ by any $\lambda \neq 0$ leave it representing the *same* point, but scaling a line vector $(a,b,c)$ by $\lambda$ also leave it representing the *same* line?
2. In the worked example, what would change about the computed line $l$ if $p_2$ were instead $(3, 2, 2)$ — i.e. the same Cartesian point $(1.5, 1)$ written with a different scale? Would $l$ still correctly describe a line through both points' Cartesian locations?
3. Two lines $l_1 = (1,0,-2)$ (the vertical line $x=2$) and $l_2 = (0,1,-2)$ (the horizontal line $y=2$) intersect at one point. Compute $p = l_1 \times l_2$ and convert it back to Cartesian to confirm it's where you'd expect.

<details>
<summary>Answers</summary>

1. Points and lines enter the incidence test $l^T p = 0$ multiplicatively — scaling either vector by $\lambda$ scales the whole dot product by $\lambda$, which doesn't change whether the result is zero. So "lies on" is unaffected by rescaling either representation, which is exactly why both points and lines are only defined up to scale.
2. The cross product of $(1,2,1)$ and $(3,2,2)$ is $(2\cdot2 - 2\cdot1,\ 1\cdot3 - 2\cdot1,\ 1\cdot2-3\cdot2) = (2,1,-4)$, which is a *different* vector than before — but it still represents the same geometric line, because $p_2=(3,2,2)$ is itself the same Cartesian point as $(1.5,1)$, not the same as the earlier $(3,2,1)\to(3,2)$. The line through the Cartesian points $(1,2)$ and $(1.5,1)$ is genuinely a different line than the one through $(1,2)$ and $(3,2)$ — so this is really testing that you track which Cartesian point each homogeneous triple represents, not a contradiction.
3. $p = l_1 \times l_2 = (0\cdot(-2) - (-2)\cdot1,\ (-2)\cdot0 - (-2)\cdot1,\ 1\cdot1 - 0\cdot0) = (2, 2, 1)$, converting to Cartesian $(2,2)$ — exactly where $x=2$ meets $y=2$, as expected.

</details>

[^csc320-lec1]: CSC320 lecture notes: Lec 1
