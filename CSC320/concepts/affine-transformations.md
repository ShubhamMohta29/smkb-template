---
type: Concept
title: Affine transformations
description: 3x3 matrices with bottom row [0, 0, 1] that compose scaling, shearing, rotation, and translation while preserving parallelism.
status: draft
generated: { by: claude/sonnet-5, at: 2026-11-05T05:00:00Z }
sources:
  - id: csc320-lec1
    resource: /CSC320/lectures/notes.md#lec-1
    title: "CSC320 lecture notes: Lec 1"
  - id: csc320-lab01
    resource: /CSC320/labs/lab01-exploration-notes.md
    title: "CSC320 Lab 01 exploration notes, Section 1"
---

# Affine transformations

Built on [homogeneous coordinates](homogeneous-coordinates.md), the basic 3×3 transformation
matrices acting on a point $(x, y, 1)$ are:[^csc320-lec1]

| Transform | Matrix | Notes |
|---|---|---|
| Identity | $\begin{bmatrix}1&0&0\\0&1&0\\0&0&1\end{bmatrix}$ | no change |
| Stretch along x | $\begin{bmatrix}s&0&0\\0&1&0\\0&0&1\end{bmatrix}$ | inverse: divide by $s$ |
| Stretch along y | $\begin{bmatrix}1&0&0\\0&s&0\\0&0&1\end{bmatrix}$ | inverse: divide by $s$ |
| Shear along x | $\begin{bmatrix}1&h&0\\0&1&0\\0&0&1\end{bmatrix}$ | inverse: negate $h$ |
| Shear along y | $\begin{bmatrix}1&0&0\\h&1&0\\0&0&1\end{bmatrix}$ | inverse: negate $h$ |
| Rotation by $\phi$ | $\begin{bmatrix}\cos\phi&-\sin\phi&0\\\sin\phi&\cos\phi&0\\0&0&1\end{bmatrix}$ | inverse: negate $\phi$ |
| Translation | $\begin{bmatrix}1&0&d_x\\0&1&d_y\\0&0&1\end{bmatrix}$ | inverse: negate $d_x, d_y$ |

An **affine transformation** is any combination of these — equivalently, any invertible 3×3
matrix of the form $\begin{bmatrix}a&b&c\\d&e&f\\0&0&g\end{bmatrix}$ (bottom row fixed up to
scale). It has 6 degrees of freedom.[^csc320-lab01]

## What survives

Under an affine map: lengths and angles may change, but **parallelism is always preserved** —
exactly because the bottom row stays $[0, 0, 1]$, so every point's third (homogeneous) coordinate
stays 1 and there is no perspective division. Equivalently, an affine transform is any invertible
3×3 matrix that fixes the line at infinity (preserves points at infinity as points at
infinity).[^csc320-lec1] It also preserves ratios of lengths along a line (so midpoints stay
midpoints) and ratios of areas.[^csc320-lab01]

Composition order matters and is applied right-to-left: scale, then shear, then rotate, then
translate (`T @ R @ Sh @ S`) is one common convention.[^csc320-lab01] Rotation pivots around the
coordinate origin, not the image center, unless translation is used to recenter first.

## Worked example: why composition order matters

Take the point $(1,0)$ and apply a 90° rotation ($\phi=90°$: $\cos\phi=0,\sin\phi=1$) followed by a
translation of $(2,0)$, i.e. $T \cdot R$ applied right-to-left means "rotate first, then translate":
$$R\begin{bmatrix}1\\0\\1\end{bmatrix} = \begin{bmatrix}0&-1&0\\1&0&0\\0&0&1\end{bmatrix}\begin{bmatrix}1\\0\\1\end{bmatrix} = \begin{bmatrix}0\\1\\1\end{bmatrix}, \qquad
T\begin{bmatrix}0\\1\\1\end{bmatrix} = \begin{bmatrix}1&0&2\\0&1&0\\0&0&1\end{bmatrix}\begin{bmatrix}0\\1\\1\end{bmatrix} = \begin{bmatrix}2\\1\\1\end{bmatrix}$$
Result: $(2,1)$. Now swap the order — translate first, then rotate ($R \cdot T$, applying $T$ to the
point first):
$$T\begin{bmatrix}1\\0\\1\end{bmatrix} = \begin{bmatrix}3\\0\\1\end{bmatrix}, \qquad
R\begin{bmatrix}3\\0\\1\end{bmatrix} = \begin{bmatrix}0\\3\\1\end{bmatrix}$$
Result: $(0,3)$ — a completely different point. Rotating first and then shifting moves the already-rotated
point by a fixed amount; translating first and then rotating also spins that shift *around the
origin*, since rotation always pivots there. This is exactly why the lecture's convention fixes an
order (`T @ R @ Sh @ S`, right-to-left) rather than treating composition as commutative.

## Relation to homography

Affine transformations are the special case of [homography](homography.md) where the bottom row
is fixed at $[0, 0, 1]$ — no position-dependent division, hence no perspective effect. Three point
correspondences (6 equations) exactly determine an affine map; a 4th point over-determines it,
which is why fitting 4+ points to an affine model requires least squares.[^csc320-lab01]

## Check yourself

1. In the worked example, both orderings used the same rotation and the same translation, but got different results. What single property of rotation (stated in the opening list) is responsible for the difference?
2. If you translated by $(2,0)$ and then translated *again* by $(-2,0)$, would order matter? Why does this case behave differently from the rotate/translate example?
3. Three point correspondences exactly determine an affine map (6 equations, 6 unknowns). If you're given 5 point correspondences instead, what does that extra data let you check that 3 points couldn't?

<details>
<summary>Answers</summary>

1. "Rotation pivots around the coordinate origin, not the image center" — because translating first moves the point away from the origin before rotating, the second operation (rotation) spins it around a *different* effective center than if rotation happened first.
2. Order wouldn't matter — both translations are additions of fixed vectors, and vector addition commutes ($(2,0)+(-2,0) = (-2,0)+(2,0)$). The rotate/translate case differs because rotation isn't addition; it's a linear map whose effect genuinely depends on where the point already is relative to the origin, which translating first changes.
3. With only 3 correspondences, the 6 equations exactly match the 6 unknowns, so the fitted matrix always satisfies all 3 exactly — there's no way to tell if the model is a good fit or just forced to pass through too few constraints to disagree. With 5 (or more) correspondences, the system is over-determined, so a least-squares fit will leave some residual error on the extra points if the true mapping isn't actually affine (e.g. there's real perspective distortion) — letting you detect model mismatch that 3 points can't reveal.

</details>

[^csc320-lec1]: CSC320 lecture notes: Lec 1
[^csc320-lab01]: CSC320 Lab 01 exploration notes, Section 1
