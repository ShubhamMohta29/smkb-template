---
type: Concept
title: Vanishing points and the horizon
description: Why parallel 3D lines converge to a point in the image, how the horizon is the vanishing line of the ground plane, and what it reveals about camera pose.
status: draft
generated: { by: claude/sonnet-5, at: 2026-11-05T05:00:00Z }
sources:
  - id: csc320-lec2
    resource: /CSC320/lectures/notes.md#lec-2
    title: "CSC320 lecture notes: Lec 2"
  - id: csc320-lab01
    resource: /CSC320/labs/lab01-exploration-notes.md
    title: "CSC320 Lab 01 exploration notes, Section 5"
---

# Vanishing points and the horizon

Parallel lines on a 3D plane converge to a point at infinity along their shared direction. The
**vanishing point** is the image of that point at infinity: far along the lines, their separation
in 3D stays constant while depth grows without bound, so their image separation
($f \cdot \text{gap}/Z$) shrinks to zero.[^csc320-lec2][^csc320-lab01] Importantly, 3D lines whose
projections *appear* to converge are not necessarily parallel — convergence in the image is
evidence, not proof, of 3D parallelism.[^csc320-lec2]

Every horizontal 3D direction has its vanishing point lying on one shared image line: the
**horizon**, the vanishing line of the ground plane. Two vanishing points from two different
horizontal directions determine the horizon's location.[^csc320-lec2][^csc320-lab01]

## Computing them

Using [homogeneous coordinates](homogeneous-coordinates.md): the line through two clicked points
is `line_from_points = p1 × p2`, and the intersection of two lines is
`intersect_lines = l1 × l2`. With more than two lines (to absorb click noise), the point that best
fits all of them simultaneously is found by stacking the lines and taking the SVD — a
least-squares vanishing point.[^csc320-lab01]

## Reading camera pose off the horizon

- **Horizon = camera eye height.** Any point at the same height as the camera projects onto the
  horizon, regardless of its distance.[^csc320-lab01]
- **Roll** (rotation around the viewing axis): a *tilted* horizon means the camera was rolled by
  that angle; a level horizon means zero roll. For a horizon line $ax + by + c = 0$, the roll
  angle is $\arctan2(-a, b)$, wrapped into $(-90°, 90°]$ since a line has no forward direction.[^csc320-lab01]
- **Pitch** (tilt up/down): a level horizon that sits above or below the image center means the
  camera was pitched — below center means tilted up, above center means tilted down.[^csc320-lab01]
- With zero roll *and* zero pitch, the horizon passes exactly through the principal point.[^csc320-lab01]

## Worked example: reading roll off a horizon line

Suppose the detected horizon line is $x + y - 5 = 0$, i.e. $(a,b,c) = (1,1,-5)$ — in image
coordinates this is a line of slope $-1$, tilted noticeably. Using the roll formula:
$$\text{roll} = \arctan2(-a, b) = \arctan2(-1, 1) = -45°$$
which falls inside $(-90°, 90°]$, so no wrapping is needed. A $-45°$ roll means the camera was
rotated $45°$ in the opposite sense from what a $+45°$ tilted horizon would indicate — the sign is
what lets you distinguish "camera rolled clockwise" from "rolled counter-clockwise" from the slope
alone, not just the steepness of the tilt.

Contrast this with a level horizon $y - c_y = 0$, i.e. $(a,b,c)=(0,1,-c_y)$: roll
$=\arctan2(0,1) = 0°$ — confirming the claim that a level horizon means zero roll, as a sanity
check on the formula itself before trusting it on a messier, real detected line.

## Practical pitfalls when picking lines

- Use long lines spread across the image; short, bunched lines give a noisy estimate.
- Only group lines that share one real 3D direction. Mixing two different directions under one
  "vanishing point" produces a confident-looking but meaningless compromise point — the SVD
  doesn't warn you that the input was inconsistent.[^csc320-lab01]
- A direction nearly parallel to the viewing direction has a vanishing point inside the image; a
  direction nearly perpendicular to it (shallow slope in the image) has a vanishing point far
  outside the frame, reaching infinity exactly when the lines are parallel to the image
  plane.[^csc320-lab01]
- Near-frontal surfaces (facing the camera) give an unstable, extremely distant vanishing point —
  avoid them.[^csc320-lab01]

## Check yourself

1. Using the roll formula, what horizon line $(a,b,c)$ would give exactly $+45°$ roll instead of $-45°$, and how does it differ from the worked example's line?
2. Why does mixing lines from two different real 3D directions into one vanishing-point computation fail silently (produce a confident-looking wrong answer) rather than throwing an obvious error?
3. A direction nearly perpendicular to the viewing direction has a vanishing point "far outside the frame, reaching infinity exactly when the lines are parallel to the image plane." Connect this to the definition of vanishing points at the top of this note — why does perfect parallel-to-image-plane alignment push the vanishing point to infinity rather than just far away?

<details>
<summary>Answers</summary>

1. $(a,b,c) = (-1,1,-5)$, i.e. the line $-x+y-5=0$ or $y=x+5$ (slope $+1$ instead of $-1$): $\arctan2(-(-1),1) = \arctan2(1,1) = 45°$. It's the mirror-image slope of the worked example's line.
2. The least-squares/SVD step only ever asks "what single point is closest to lying on all these lines simultaneously" — it has no way to know the lines were *supposed* to represent one real-world direction. If you feed it lines from two different directions, it still dutifully returns some best-fit compromise point; there's no internal check that the input was self-consistent, so the output looks like a normal answer with no warning sign.
3. A vanishing point is the image of the 3D direction's point *at infinity* — reached only in the limit as depth along that direction grows without bound. For a direction exactly parallel to the image plane, every point along it stays at the *same* depth $Z$ from the camera no matter how far you travel along it (depth never changes), so the perspective-division shrinkage ($f\cdot\text{gap}/Z$) that normally pushes far-away points toward a single image point never kicks in — the lines stay a constant image-distance apart forever, which is exactly what "the vanishing point is at infinity" (never actually reached in the image) means.

</details>

[^csc320-lec2]: CSC320 lecture notes: Lec 2
[^csc320-lab01]: CSC320 Lab 01 exploration notes, Section 5
