---
type: Concept
title: Homography
description: The general invertible 3x3 projective transform of homogeneous coordinates; preserves lines but not parallelism, lengths, or angles.
status: draft
generated: { by: claude/sonnet-5, at: 2026-11-05T05:00:00Z }
sources:
  - id: csc320-lec1
    resource: /CSC320/lectures/notes.md#lec-1
    title: "CSC320 lecture notes: Lec 1"
  - id: csc320-lec2
    resource: /CSC320/lectures/notes.md#lec-2
    title: "CSC320 lecture notes: Lec 2"
  - id: csc320-lab01
    resource: /CSC320/labs/lab01-exploration-notes.md
    title: "CSC320 Lab 01 exploration notes, Sections 1 and 3"
---

# Homography

A **homography** is any 2D transform of [homogeneous coordinates](homogeneous-coordinates.md)
represented by an invertible 3×3 matrix $H = \begin{bmatrix}a&b&c\\d&e&f\\l&m&g\end{bmatrix}$,
with no constraint on the bottom row. Scaling $H$ by a constant changes nothing (it cancels in
the division back to Cartesian), so a homography has $9 - 1 = 8$ degrees of freedom — one more
constraint than [affine transformations](affine-transformations.md).[^csc320-lec1][^csc320-lab01]

## Lines map to lines

If $p' = Hp$ for points, then lines transform as $l' = (H^{-1})^T l$, and this is consistent:
$l^T p = 0 \implies (l')^T p' = 0$. So a homography always sends straight lines to straight
lines, and preserves *incidence* (which lines meet at which points) and the **cross-ratio** of
four collinear points — but nothing else survives: not lengths, not angles, not parallelism, not
area ratios.[^csc320-lec1][^csc320-lab01]

## Why parallel lines appear to converge

The bottom row $[l, m, g]$ makes $w = lx + my + g$ vary across the image. Dividing each point by
its own position-dependent $w$ scales different parts of the image by different amounts — the
geometric cause of [vanishing points](vanishing-points.md): parallel lines in the world meet at a
point in the image once perspective division is applied.[^csc320-lab01]

## When photos can be homography-aligned

| Can be aligned | Can not be aligned |
|---|---|
| Any perspective image of a plane | Images of non-planar surfaces taken from different centers of projection |
| Perspective images of any scene taken from the same center of projection | Images with non-linear (e.g. lens) distortion |

Given at least 4 point correspondences, $H$ is determined uniquely (4 points × 2 equations = 8,
exactly enough for 8 unknowns).[^csc320-lec2]

## Detecting a degenerate (bow-tie) homography

Compute $w_i = H_{3,:}\cdot[x_i, y_i, 1]$ for each corresponding point. If the $w_i$ values don't
all share one sign, the line $w = 0$ (the preimage of the line at infinity) passes through the
selected region, and the mapping is invalid — part of the plane is routed through infinity,
producing a torn, wildly stretched result. The determinant's *sign* separately flags a mirrored
(reflected) mapping, but is not itself a bow-tie test.[^csc320-lab01]

## Worked example: catching a bow-tie before it happens

Suppose a homography's bottom row is $[l, m, g] = [0.1, 0, 1]$, and the region being mapped
includes the points $(0,0)$, $(20,0)$, and $(-20,0)$. Computing $w_i = H_{3,:}\cdot[x_i,y_i,1]$ for
each:
$$w_{(0,0)} = 0.1(0) + 0 + 1 = 1, \qquad w_{(20,0)} = 0.1(20) + 0 + 1 = 3, \qquad w_{(-20,0)} = 0.1(-20) + 0 + 1 = -1$$
The first two points share a sign (both positive), but the third flips negative — so any selected
region spanning from $x=-20$ to $x=20$ crosses the line $w=0$ (here, $x=-10$) and will produce a
torn, bow-tied result. Restricting the region to, say, $x \in [0, 20]$ keeps every $w_i$ positive
and avoids the problem entirely — which is the practical takeaway: the fix isn't a different
homography, it's choosing a selection region that doesn't straddle $w=0$.

## Affine vs. full homography, in practice

A nearly front-on, small, or distant planar region is well approximated by an affine map (the
bottom row is close to $[0, 0]$ after normalizing coordinates to $[0,1]$). A large, near, or
steeply angled plane needs the full homography — the normalized bottom-row entries directly read
off as "how much $w$ varies across the image," a cleaner comparison than in pixel units, where a
tiny-looking $h_{31}$ can still matter once multiplied by large pixel coordinates.[^csc320-lab01]
A homography is only correct for points on **one** plane; objects off that plane, multiple
building faces, or curved surfaces will not rectify correctly under a single $H$.[^csc320-lab01]

## Check yourself

1. In the worked bow-tie example, is $x=-10$ special because it's the midpoint of the region, or for a different reason? What would happen to the critical $x$-value if the bottom row were $[0.2, 0, 1]$ instead?
2. Why does an [affine transformation](affine-transformations.md)'s fixed bottom row $[0,0,1]$ make it *impossible* to ever produce a bow-tie result, no matter what region you select?
3. A homography maps a photo of a tiled floor (clearly one plane) onto a top-down view. If the same homography is applied to a person standing on that floor, why does the lecture's "can / can not be aligned" distinction predict the person will look distorted even though the floor around them rectifies correctly?

<details>
<summary>Answers</summary>

1. $x=-10$ is where $w = 0.1x + 1 = 0$, i.e. where the bottom row's linear function of position crosses zero — not the midpoint of any particular region, just a property of the matrix itself. With bottom row $[0.2,0,1]$, solving $0.2x+1=0$ gives $x=-5$ instead — the critical value moves because it depends entirely on the bottom-row coefficients, not on whatever points happen to be selected.
2. $w$ is computed as $H_{3,:}\cdot[x,y,1]$; with bottom row $[0,0,1]$, this is $0\cdot x + 0\cdot y + 1 = 1$ for *every* point, regardless of position. A constant, always-positive $w$ can never change sign, so the bow-tie condition (mixed signs among the selected points) can never trigger.
3. A homography is only guaranteed correct for points lying on the *one* plane it was computed for (the floor). The person's body is off that plane — at different heights above it — so the same matrix, which correctly undoes the floor's perspective distortion, does something geometrically meaningless to points that were never on that plane to begin with, stretching or skewing them instead of rectifying them.

</details>

[^csc320-lec1]: CSC320 lecture notes: Lec 1
[^csc320-lec2]: CSC320 lecture notes: Lec 2
[^csc320-lab01]: CSC320 Lab 01 exploration notes, Sections 1 and 3
