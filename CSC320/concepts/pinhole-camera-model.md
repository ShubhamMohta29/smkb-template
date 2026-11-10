---
type: Concept
title: Pinhole camera model
description: How a 3D point projects to a 2D image through an aperture and focal length, and how image size relates to depth.
status: draft
generated: { by: claude/sonnet-5, at: 2026-11-05T05:00:00Z }
sources:
  - id: csc320-lec2
    resource: /CSC320/lectures/notes.md#lec-2
    title: "CSC320 lecture notes: Lec 2"
  - id: csc320-lab01
    resource: /CSC320/labs/lab01-exploration-notes.md
    title: "CSC320 Lab 01 exploration notes, Section 2"
---

# Pinhole camera model

Light from a scene passes through a small aperture (pinhole) and forms a flipped image on the
image plane behind it. A smaller aperture gives a dimmer but sharper image; a bigger aperture is
brighter but blurrier, because it lets rays from more directions land on the same spot. Lenses
focus the light so a wide aperture can still be used without blur.[^csc320-lec2]

The **focal length** $f$ is the distance between the aperture (the **center of projection**) and
the image plane. A smaller $f$ shrinks the image. In a pinhole camera, straight lines in the
scene map to straight lines in the image — this stops being true for wide-angle lenses.[^csc320-lec2]

## Projection equations

By similar triangles, a 3D point $(x_0, y_0, z_0)$ projects to image coordinates:

$$x_i = \frac{f}{z_0}x_0, \qquad y_i = \frac{f}{z_0}y_0, \qquad z_i = f$$

With a principal point offset $(c_x, c_y)$ (where the optical axis meets the image plane), this
is usually written $x_{img} = f\frac{X}{Z} + c_x$, $y_{img} = f\frac{Y}{Z} + c_y$, where $Z$ is
depth in the *camera's own frame* — after the camera's position and rotation are applied, not the
world $z$-coordinate and not straight-line distance to the camera.[^csc320-lab01]

In homogeneous form this is a linear map from 3D homogeneous coordinates to 2D homogeneous
coordinates:

$$\begin{bmatrix}x_i\\y_i\\1\end{bmatrix} \sim \begin{bmatrix}f&0&0&0\\0&f&0&0\\0&0&1&0\end{bmatrix}\begin{bmatrix}x_0\\y_0\\z_0\\1\end{bmatrix}$$

## Worked example: projecting a point, and the scale-depth ambiguity concretely

With focal length $f = 4$ and a 3D point at $(x_0, y_0, z_0) = (2, 1, 8)$ (no principal-point
offset, $c_x=c_y=0$ for simplicity):
$$x_i = \frac{f}{z_0}x_0 = \frac{4}{8}(2) = 1, \qquad y_i = \frac{f}{z_0}y_0 = \frac{4}{8}(1) = 0.5$$
Now halve the depth to $z_0=4$ without moving the point sideways: $x_i = \frac{4}{4}(2) = 2$ — the
image coordinate *doubles* as the object moves twice as close, exactly the $1/Z$ scaling the
equations predict.

This same $1/Z$ scaling is what creates the scale–depth ambiguity: a real-world object of height
$1\text{m}$ at depth $Z=10\text{m}$ produces image height $f \cdot 1/10$; an object twice as tall
($2\text{m}$) at twice the depth ($Z=20\text{m}$) produces image height $f \cdot 2/20 = f \cdot
1/10$ — identical. Nothing in a single image distinguishes "normal-sized object, normal distance"
from "giant object, twice as far," because the projection equations only ever see the *ratio*
$x_0/z_0$, never $x_0$ and $z_0$ separately.

## What changes, and what doesn't

- **Focal length alone** rescales every point's offset from the principal point by the same
  factor — a pure zoom. Relative sizes and where lines converge are unchanged; only field of view
  changes.[^csc320-lab01]
- **Moving the camera (dolly)** changes depths additively, so the *ratio* of two objects' image
  sizes changes — walking closer exaggerates apparent depth differences, walking away flattens
  them, asymptotically but never reaching a ratio of exactly 1.[^csc320-lab01]
- **Pitching the camera** up or down moves the horizon oppositely in the image and gives vertical
  lines a finite vanishing point (see [vanishing points](vanishing-points.md)); at zero pitch
  verticals stay parallel, meeting only at infinity.[^csc320-lab01]
- **Equal image height does not mean equal depth.** Two objects of the same real height produce
  the same image height iff their camera-frame depths $Z$ are equal — which can happen even at
  different world positions, if the camera is rotated to look across them. A single image cannot
  distinguish "small and near" from "big and far" at a given image size: the **scale–depth
  ambiguity**.[^csc320-lab01]

## 2D-to-3D inference

A single image alone tells you nothing about the 3D world — none of lengths, angles, or
parallelism survive a general [homography](homography.md)/projection. Side information (known
object dimensions, known-planar surfaces, known-parallel lines) is what makes 3D inference from a
2D image possible at all.[^csc320-lec2]

## Check yourself

1. In the worked example, if $z_0$ were tripled instead of halved (holding $x_0,y_0$ fixed), what would happen to $x_i$ and $y_i$, and why does this confirm the projection is *not* linear in $z_0$ even though it's linear in $x_0$ and $y_0$ for fixed $z_0$?
2. Two real objects of different heights produce the *same* image height. Name two distinct pieces of side information (mentioned in "2D-to-3D inference") that would let you tell which one is actually closer.
3. Why does a dolly (moving the camera forward/back) change the *ratio* of two objects' image sizes, while a pure focal-length zoom does not — even though both operations make things in the image look bigger?

<details>
<summary>Answers</summary>

1. Both $x_i$ and $y_i$ would shrink to a third of their original value ($\frac{4}{24}(2) = \frac13$ instead of $1$). This confirms non-linearity in $z_0$ because the projection equation divides by $z_0$ rather than multiplying by it — scaling $z_0$ by a factor scales the output by the *reciprocal* of that factor, which is not how a linear map behaves (a linear map in $z_0$ alone would need the output proportional to $z_0$, not $1/z_0$).
2. Known object dimensions (if you know one object's true height, the depth ratio is pinned down) and known-parallel lines / known-planar surfaces (e.g. if both objects sit on a ground plane whose vanishing geometry is known, their relative depth can be read off the plane's perspective).
3. A dolly changes each object's actual depth $Z$ by a different additive amount relative to its starting depth (objects already closer to the camera have their depth changed proportionally more), so the ratio $Z_1/Z_2$ changes. A focal-length zoom multiplies *every* point's image coordinates by the same factor $f'/f$ regardless of that point's depth, so the ratio between any two objects' image sizes — which only depends on $f \cdot h/Z$ for each — stays exactly the same; only the overall field of view changes.

</details>

[^csc320-lec2]: CSC320 lecture notes: Lec 2
[^csc320-lab01]: CSC320 Lab 01 exploration notes, Section 2
