---
type: Notes
title: Lab 01 exploration notes (Sections 1-5)
description: Worked answers to the ungraded exploration part of Lab 01 (affine/homography sliders, pinhole projection, plane rectification, forward/backward warping, vanishing points); graded homework tasks are not answered here.
status: draft
generated: { by: human:shubham, at: 2026-11-02T20:00:00Z }
---

# Lab 01 Exploration Notes (Sections 1–5)

These notes cover the **ungraded exploration part** of the lab only (everything before Homework Task 1).
Concepts are explained, and the exploration questions are answered. Where it's worth trying something yourself first,
the answer is folded inside a **▶ Answer** block. Click it to expand (works in VS Code's Markdown preview: `Ctrl+Shift+V`).

Numbers marked *(verified)* were computed by running the actual `geometry.py` code. Numbers that depend on
where *you* click will differ slightly from mine.

> Graded homework parts (Task 1.1–1.4, Task 2.x) are **not** answered here, only the concepts that feed into them.

**Due date:** not yet known — no syllabus has been ingested for CSC320 yet (see [course.md](../course.md)).

**Concepts this lab practices:** [Affine transformations](../concepts/affine-transformations.md) and
[Homography](../concepts/homography.md) (§1, §3), [Pinhole camera model](../concepts/pinhole-camera-model.md) (§2),
[Vanishing points and the horizon](../concepts/vanishing-points.md) (§5).

---

## 0. Setup and workflow

- `ipympl` is now installed, so `%matplotlib widget` should work. If a canvas doesn't show, restart the kernel.
- **The restart rule:** a `%matplotlib widget` canvas only behaves if it's the first plotting thing in a fresh kernel.
  For sections 3, 4 and 5: **Restart kernel → run the import cell → run only that section's cells.**
- Sections 1 and 2 use `ipywidgets` sliders and don't need `%matplotlib widget`. Do them first in a fresh kernel.
- Restarting the kernel does **not** erase cell outputs you've already produced.

---

## Core concepts you need throughout

### Homogeneous coordinates
A 2D point $(x, y)$ is written as $(x, y, 1)$. A 3×3 matrix $H$ acts on it:

$$
\begin{bmatrix} x' \\ y' \\ w \end{bmatrix} = H \begin{bmatrix} x \\ y \\ 1 \end{bmatrix},
\qquad \text{final point} = \left(\frac{x'}{w}, \frac{y'}{w}\right)
$$

- The **bottom row** of $H$ decides $w$. If the bottom row is `[0, 0, 1]`, then $w = 1$ everywhere: no division, and the map is **affine**.
- If the bottom row is anything else, $w = h_{31}x + h_{32}y + h_{33}$ **changes across the image**. Dividing by a
  position-dependent $w$ means different parts of the image get scaled by different amounts, which is **perspective**.
- Scaling all of $H$ by a constant changes nothing (it cancels in the division). So a 3×3 homography has 9 − 1 = **8 degrees of freedom**.
  That's why the code divides by `H[-1, -1]` to make the bottom-right entry 1.

### The hierarchy of 2D transforms

| Transform | DOF | Matrix shape | What it preserves |
|---|---|---|---|
| Translation | 2 | identity + last column | everything except position |
| Euclidean (rigid) | 3 | rotation + translation | lengths, angles, areas |
| Similarity | 4 | uniform scale × rotation + translation | angles, length *ratios*, shapes |
| **Affine** | 6 | any 2×2 block + translation, bottom row `[0,0,1]` | straight lines, **parallelism**, ratios of lengths along a line (midpoints), ratios of areas |
| **Homography** (projective) | 8 | anything (up to scale) | straight lines, incidence (which lines meet where), **cross-ratio** only |

Each level down keeps *fewer* properties. Four point correspondences give 4 × 2 = 8 equations, exactly enough for a homography's
8 unknowns. Three give 6 equations, exactly enough for an affine map. With four points, an affine map is **over-determined**, so
it has to compromise, which is why the homework calls it a "least-squares fit".

### Image coordinates
- The origin (0, 0) is the **top-left** pixel. x goes right, **y goes down**.
- So anything described as "counter-clockwise" in maths coordinates appears **clockwise on screen**.

---

## Section 1: Affine vs Homography (sliders)

### How `make_affine_transform` builds the matrix
```python
return T @ R @ Sh @ S
```
Matrices apply **right to left**, so a point is first **scaled** (S), then **sheared** (Sh), then **rotated** (R), then **translated** (T).

- `S  = [[sx, 0], [0, sy]]`: stretches along the board's own axes (scale comes first, before any rotation).
- `Sh = [[1, shear_x], [shear_y, 1]]`: one matrix with both shears in it. It is *not* two separate shears multiplied together.
- `R  = [[cos θ, −sin θ], [sin θ, cos θ]]`
- `T` puts `tx, ty` in the last column, measured in output pixels.

### Gotcha 1: rotation pivots around the top-left corner
There's no "move the center to the origin, rotate, move back" step. So rotating swings the whole board around pixel (0, 0),
and part of it leaves the frame. You need `tx`/`ty` to bring it back.

### Gotcha 2: which way does positive rotation turn?
**Positive `rotation` = clockwise on screen** *(verified: a +30° rotation sends (100, 0) → (86.6, 50), and +50 in y is downward)*.

### Gotcha 3: the matrix cell doesn't update live
`affine_slider_params(controls)` reads the slider values **at the moment you run the cell**. Re-run it after every slider change.

### Q: The bottom row: what is it, and does it ever change while you move the sliders?
It's always exactly `[0, 0, 1]`. None of the sliders can change it, because every building block (S, Sh, R, T) has bottom row `[0, 0, 1]`,
and multiplying such matrices keeps it that way. That's what *makes* them affine: $w = 1$ everywhere, so there is no perspective
division, so parallel lines stay parallel. The widget **cannot** produce a homography.

### Q: Match the target with rotation first. Why can't you get it perfect?
Rotation gets the slant roughly right. But a pure rotation's 2×2 block always has **equal diagonal entries** (cos θ, cos θ) and
**opposite off-diagonals** (−sin θ, +sin θ). Compare that with the target matrix *(verified)*:

```
H_target = [[ 0.764  -0.306   52 ]
            [ 0.302   1.159   18 ]
            [ 0       0        1 ]]
```

The diagonal entries are unequal (0.764 vs 1.159), so the target also has **non-uniform scale and shear**. Rotation alone can't produce that.
The last column gives the translation directly: **tx = 52, ty = 18**.

<details><summary>▶ Answer: the exact hidden target parameters (try matching first!)</summary>

From `HIDDEN_AFFINE_TARGET_PARAMS` in `geometry.py`:
scale_x = 0.82, scale_y = 1.18, rotation = 25, shear_x = 0.18, shear_y = −0.06, tx = 52, ty = 18.
Set those sliders and `H_current` will match `H_target` exactly.
</details>

### Q: Imitate rotation with shears (rotation slider = 0)
Set `shear_x = −t` and `shear_y = +t`. The matrix becomes

$$
\begin{bmatrix} 1 & -t \\ t & 1 \end{bmatrix}
\quad\text{vs. rotation}\quad
\begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix}
$$

- **Diagonal:** the shear version has **1** where rotation has **cos θ**. That's the "extra distortion" the notebook mentions.
- If you set $t = \tan\theta$, the shear matrix equals $\frac{1}{\cos\theta} \cdot R(\theta)$: a real rotation by θ, **plus a uniform enlargement** by $1/\cos\theta$.
- **Determinant:** rotation has det = 1 (area preserved). The shear version has det = $1 + t^2 = 1/\cos^2\theta$, so **area grows**.
  *(Verified for θ = 20°: t = 0.364, det = 1.132 = sec² 20°.)*
- **Fix it with scale:** because scale is applied first, `Sh @ S = [[sx, t·sy], [t·sx, sy]]`. Setting `scale_x = scale_y = cos θ`
  gives **exactly** R(θ). *(Verified: shear = ±0.364 with scale = 0.940 reproduces the rotation-20° matrix to 4 decimals.)*

**Takeaway:** "Two simple shears ≠ rotation" is true. They give rotation plus uniform scaling. But shear **plus scale** can equal a rotation exactly.
Also, for the shear version to turn **clockwise on screen**, `shear_x` must be the **negative** one.

### Q: Can you make a grid look slanted while parallel lines stay parallel?
Yes. Use a single shear, or any combination of sliders. The squares become parallelograms, but opposite edges stay parallel and
every square stays the same size as every other square. That's affine behaviour.

### Q: Which properties survive affine? Which survive homographies?

| Property | Affine | Homography |
|---|---|---|
| Straight lines stay straight | ✅ | ✅ |
| Parallel lines stay parallel | ✅ | ❌ (they converge to a vanishing point) |
| Right angles stay right angles | ❌ (only similarities keep angles) | ❌ |
| Lengths | ❌ | ❌ |
| Ratio of lengths along one line (midpoints stay midpoints) | ✅ *(verified)* | ❌ (only the cross-ratio of 4 points survives) |
| All squares stay equal-sized as each other (area ratios) | ✅ (every area is multiplied by the same det) | ❌ (near tiles big, far tiles small) |

**Why homographies break these:** the division by a position-dependent $w$. Near side: small $w$, so things are enlarged. Far side:
large $w$, so things shrink. Equal spacings become unequal, and parallel lines tilt toward a meeting point.

---

## Section 2: Perspective projection

### The pinhole model
In the camera's own coordinate frame (camera at origin, looking along $+Z$):

$$
x_{img} = f \frac{X}{Z} + c_x, \qquad y_{img} = f \frac{Y}{Z} + c_y
$$

- $f$ = focal length in pixels. $(c_x, c_y)$ = principal point, which is (320, 260) in this widget.
- An object of height $H$ at camera-frame depth $Z$ appears $\approx f H / Z$ pixels tall.
- **$Z$ here is camera-frame depth:** distance along the direction the camera points, after the camera's rotation and position are applied.
  It is **not** the world z coordinate, and **not** straight-line distance.

What `camera_project` does: subtract the camera position, rotate into the camera frame (`R @ (p − C)`), then divide by camera-frame Z.

### The scene
Four poles, each **1.8 tall**. The world y-axis points **down**, so "up" is negative y. Blue at z = 5.5, red at z = 9,
grey at **z = 7** and **z = 10.5**.

### Slider meanings *(all verified)*

| Slider | Direction |
|---|---|
| `pitch` negative | camera tilts **up** (the horizon/ground line moves **down** in the image) |
| `pitch` positive | camera tilts **down** |
| `yaw` positive | camera turns **left** (the scene slides right in the image) |
| `cam y` negative | camera moves **up** (world y is down) |
| `cam z` positive | camera moves **forward**, toward the poles |

### ⚠️ Gotcha: at the default settings the camera is at ground level
With `cam y = 0` the camera sits exactly **on the ground plane** (y = 0). A plane that passes through the camera centre is seen
edge-on, so the whole ground grid **collapses into a single horizontal line** (at y ≈ 358 with pitch −8) *(verified)*. All pole bases sit on that line.
Set **`cam y ≈ −1.5`** (eye height) and the grid opens up into a proper perspective floor.

### Q: What changes when focal length changes but 3D geometry stays fixed?
*(Verified: focal 700 → 1400 doubles both grey poles, 177 → 354 px and 120 → 239 px, and the ratio stays exactly **1.482**.)*

- Every point's offset from the principal point is multiplied by the same factor. It's a **pure zoom** about (320, 260).
- Relative sizes, the shape of the grid, and where lines converge **do not change**. There is no change in perspective,
  only magnification (and cropping when things go off-frame).
- Focal length changes how *much* you see (field of view), not *how* the scene looks.

### Q: Zoom vs walk (move `cam z`)
Moving the camera changes the depths by an **additive** amount, so the **ratio** changes:

| Camera | Grey pole heights ratio (near/far) *(verified)* |
|---|---|
| cam z = −2 (back) | 1.378 |
| default, cam z = 0 | 1.482 |
| cam z = +4 (forward) | 2.075 |

Roughly $(10.5 - z)/(7 - z)$: walking closer exaggerates perspective, walking away flattens it.
This is the "zoom vs dolly" difference photographers talk about. Moving along z can bring the ratio closer to 1 but **never exactly to 1**.

(At pitch 0 the ratio is exactly 10.5 / 7 = **1.5** = 180 px / 120 px *(verified)*. Pitch −8 slightly changes the depths, giving 1.482.)

### Q: What changes when the camera is pitched up or down?
*(Verified with the camera raised to cam y = −0.9)*
- **pitch = 0:** every pole is perfectly vertical in the image (the top's x equals the base's x).
- **Pitch up (negative):** poles **lean together toward the top**, and vertical lines converge upward.
  This is the "tall building looks like it's falling backward" effect.
- **Pitch down (positive):** poles converge **downward** instead.
- The horizon moves **opposite** to the tilt: tilt up and it slides down the image (y = 358 at pitch −8, 664 at −30, 82 at +20).
- **Why:** when the image plane is no longer parallel to the vertical 3D direction, vertical lines get a vanishing point at finite
  distance. At pitch 0 that vanishing point is at infinity, so verticals stay parallel.

### Q: Make the two grey poles the same image height. Does that mean they're at the same depth?
They're the same height in the image **iff their camera-frame depths $Z$ are equal** (same real height 1.8, same $f$).
Only **rotation (yaw)** combined with **sideways movement** can give two poles at different world z the same camera-frame Z.
You need the camera to look **perpendicular to the line joining the two poles**.

*(Verified: this works at extreme settings, focal ≈ 250, yaw ≈ 68°, cam x ≈ 3.5, cam z ≈ 2–4. The camera moves to the right and turns to look
sideways across the poles. Their camera-frame depths come out ≈ 4.5 and ≈ 4.6, height ratio ≈ 1.02. With normal settings
there is no in-frame solution. Low focal length is needed to fit both poles in view.)*

**Does equal image height mean same depth in 3D?**
- Same **camera-frame depth** Z: **yes**, that's exactly what equal image height tells you.
- Same **world z**: **no**, they're still at 7 and 10.5.
- Same **straight-line distance** from the camera: generally **no** (their sideways offsets differ).

So image size tells you depth *relative to how the camera is pointing*, not the world layout. A single image can't tell
"small and near" apart from "big and far". This is the **scale–depth ambiguity**.

---

## Section 3: Plane rectification

### What the tool does
`rectify_plane` ([geometry.py:299](geometry.py#L299)):
```python
dst = [[0, 0], [width-1, 0], [width-1, height-1], [0, height-1]]   # TL, TR, BR, BL
H = estimate_homography(corners, dst)
```
- Your clicks are paired with `dst` **in order**: click 1 → (0, 0), click 2 → top-right, and so on.
- With y pointing down, TL → TR → BR → BL is **clockwise on screen, starting top-left**. That's the assumed order.
- `width` = the longer of edge 1→2 and edge 4→3. `height` = the longer of edge 1→4 and edge 2→3.
- Four correspondences mean 8 equations for 8 unknowns, so the homography fits the four corners **exactly**.

### Q: Clockwise vs counter-clockwise, do both work?
Counter-clockwise produces an image, but it's **mirrored across the diagonal** (transposed). Text reads backwards and sideways,
and width/height swap *(verified: 99×107 → 107×99)*.

**Why:** CCW order (TL, BL, BR, TR) sends BL → (w, 0). That makes the billboard's left edge the output's top edge, a reflection.
**Matrix clue:** **det(H) flips sign** *(verified: +0.830 clockwise vs −0.830 counter-clockwise)*. A negative determinant means orientation is reversed, i.e. a mirror.

### Q: Does the starting corner matter (still clockwise)?
It produces a correct, un-mirrored billboard, but **rotated by a multiple of 90°** (det stays positive):

| First click | Result |
|---|---|
| top-left | upright ✓ |
| top-right | rotated 90° counter-clockwise, width/height swapped *(verified)* |
| bottom-right | upside-down (180°) |
| bottom-left | rotated 90° clockwise, width/height swapped |

Whatever you click first becomes the output's top-left corner.

### Q: Crossing (bow-tie) order: TL, BR, TR, BL?
The output is garbage: a **torn, wildly stretched picture** with a dark seam through it. It shows chunks of the *surrounding* scene
rather than the billboard *(verified visually)*.

**Why:** you're asking a homography to send two edges that **cross** in the image to two edges that **don't cross** in a rectangle.
A homography preserves straight lines and which lines meet which. The only way to "uncross" them is to route part of the plane
**through infinity**. The line where $w = 0$ (the preimage of the line at infinity) ends up running **through the middle of your quad**.
Pixels near it get divided by nearly zero, so they fly off to huge coordinates. That's the seam and the tearing.

### Q: Can you tell from the matrix whether the quad is valid or a bow-tie? (designing the test)
Compute **$w_i = H_{3,:} \cdot [x_i, y_i, 1]$** for each of the 4 clicked points. Only the third row of H matters.

| Case | w at the 4 corners *(verified)* | w at the quad's centroid | det(H) |
|---|---|---|---|
| valid, clockwise | 0.952, 0.943, 0.934, 0.943 (all same sign) | 0.943 | +0.830 |
| valid, counter-clockwise (mirror) | all same sign | 0.943 | **−0.830** |
| **bow-tie** | **0.116, −0.114, −0.115, 0.115** (2 positive, 2 negative) | **≈ 0.0006** | **−0.002 (≈ 0)** |

**The test:** if the $w$ values of the four points **don't all share one sign**, the line $w = 0$ passes between them. The region
wraps through infinity, so it's a bow-tie (or otherwise invalid).

- From **the matrix alone** (no points), the third row still gives you that line: $h_{31}x + h_{32}y + h_{33} = 0$. You can plot it and
  see whether it cuts through the region you selected. A determinant close to 0 is a warning sign but not a proof, since its size depends on coordinate scaling.
- det **sign** alone detects mirroring (CW vs CCW), **not** bow-ties.

### Q: Pixel `H_rect` vs normalized `H_rect^{[0,1]}`: what does each show?
My rough clicks on the Panasonic billboard *(verified)*:
```
H_rect (pixels)                        H_rect^[0,1] (normalized)
[[ 0.934   0.009  -382.4 ]            [[ 5.885   0.040  -3.608 ]
 [-0.044   0.933  -125.0 ]             [-0.297   4.238  -1.276 ]
 [-0.00008 -0.00009   1   ]]           [-0.055  -0.041   1     ]]
```
- **Pixel coordinates are easier for:** translation. −382 / −125 is literally "shift the billboard's top-left corner to (0, 0)",
  so you can read *where* in the image the object is. The 2×2 block near 1 tells you the output is roughly at the original pixel size.
- **Normalized coordinates are easier for:** the **projective part** (bottom row).
  - In pixels, $h_{31} \approx -0.00008$ gets **displayed as −0.00** because `matrix_latex` rounds to 2 decimals. It looks affine but isn't!
  - It only matters because it gets multiplied by x values up to ~669: 0.00008 × 669 ≈ 0.05.
  - In [0, 1] coordinates, x only goes up to 1, so the entry directly **equals how much $w$ changes from one side of the image to the other**
    (here ≈ 5%). All entries end up on comparable scales, so you can compare them fairly.
- Both matrices represent the **same warp**. They're related by the change of units: `H_unit = D_dst · H · D_src⁻¹`.

### Q: Which billboards need only affine, which need a full homography?
My rough clicks, normalized bottom rows *(verified)*:

| Billboard | normalized bottom row | $w$ varies across it by… | Verdict |
|---|---|---|---|
| Panasonic "I could do…" (fairly front-on) | [−0.05, −0.04] | ~5% | ≈ affine is fine |
| Brad Pitt / Moneyball (angled) | [−0.71, −0.05] | ~70% in x | needs homography |
| Tall blue sign on the far right (strongly angled) | [−0.66, −0.11] | ~66% in x | needs homography |

- **Matrix evidence:** bottom row near `[0, 0]` → nearly affine. Large entries → strongly projective. **Which** entry is large tells you
  the direction of foreshortening: a big $h_{31}$ means the object recedes **left–right** (these signs are facing sideways),
  a big $h_{32}$ means it recedes **up–down**.
- **Visual evidence:** in the photo, are the billboard's opposite edges parallel (affine suffices) or visibly converging (homography needed)?
  Also, an affine rectification of a converging billboard leaves text on the far side squashed, and it can't make all four corners
  right angles at once.
- **Rule of thumb:** small or distant objects seen nearly front-on are close to affine ("weak perspective"). Big, near,
  oblique ones need the full homography.

### Q: Find examples that violate the flat-plane assumption
A homography is correct only for points on **one plane**. Things to try in this photo:
- **Signs that wrap around a building corner** (two planes meeting). One half rectifies, the other gets sheared.
- **Curved or bent surfaces**, e.g. the large curved canopy/awning over the plaza entrance.
- **Things sticking out of the plane:** lamps, speakers, ledges, window frames in front of a sign. They shift relative to the sign
  (parallax) and smear after rectification.

### Q: Rectify the entire image. What assumptions break?
The photo contains **many planes at many depths** (several building faces, the ground, the canopy) plus fully 3D objects
(people, cars, poles, trees) and the sky, which has no plane at all. A single homography can make **at most one plane** correct.
Every other surface gets sheared or stretched, straight 3D verticals on non-matching planes lean, and people and cars turn into distorted shapes.
The four corners of the photo aren't even the corners of a real rectangle in the world, so the "rectified" result has no true shape to recover.

*(This is the intuition you'll need for Task 1.4. Write your own analysis of your own photo there.)*

---

## Section 4: Forward vs backward mapping

### The two approaches
- **Forward mapping** (`forward_warp_points`): for every **source** pixel, compute `H · p`, round, and write it into the output.
- **Backward mapping** (`warp_image`): for every **destination** pixel, compute `H⁻¹ · q`, round, and read the source pixel there.

The transform: scale (1.8, 1.45), rotate −18°, shear 0.12, translate (−300, 600). The Mona Lisa is 2048×1536 *(verified)*.

### Q: Visual differences
- **Forward:** covered in a fine pattern of **black dots and lines** (holes). The whole image looks **much darker**, with moiré-like patterns.
- **Backward:** **complete**, with no holes, but slightly **blocky/jaggy** because each source pixel is repeated ~1.6×.
- Both have black areas **outside** the painting's footprint. That's legitimate: no source exists there.

### Q: Numerical differences *(all verified)*

| Measurement | Forward | Backward |
|---|---|---|
| Mean pixel value (whole output) | **24.8** | **64.8** |
| Fraction of pure-black pixels (whole output) | 71% | 25% |
| Fraction of black **holes inside the painting's footprint** | **62%** | 0% |
| Mean **inside** the footprint | 33.2 | 86.6 |

A crop from the middle, channel 0:
```
forward:   0 215   0   0   0 209   0   0      backward: 219 215 215 213 213 209 209 211
           0   0 213   0 213   0 213   0                217 213 213 213 213 213 213 215
```
- Wherever forward **did** write a pixel, its value is **identical** to backward's (100% match). The only difference is the holes.

### Q: Where in the code do the differences come from?
1. **Area expansion:** the linear part has det = **2.61**, so every source pixel should cover ~2.61 destination pixels.
   Forward mapping writes each source pixel to **exactly one** destination pixel (`np.rint`). At best 1/2.61 ≈ 38% of the
   footprint gets filled, leaving **≈ 62% holes**, which matches the measured 62%.
2. **The holes are black because** `out = np.zeros(...)`. Unvisited pixels keep their initial value of 0. That drags the mean down.
3. **Backward can't have holes** because it loops over *every* destination pixel and always finds a source (or deliberately uses `fill_value` outside).
4. **Bonus bug:** `warp_image`'s docstring promises `interpolation="bilinear"`, but the parameter is **never used**. It always calls
   `_sample_nearest` *(verified)*. That's why backward looks blocky rather than smooth. Real bilinear interpolation would
   blend the 4 nearest source pixels.
5. (If the transform **shrank** the image instead, forward mapping would have the opposite problem: several source pixels
   landing on the same destination, overwriting each other. The last one wins, which causes aliasing.)

### Q: Make the forward result brighter. What change, and why does it work?
Change the initial value of `out` from zeros to **white**, e.g. `np.full(..., 255, dtype=image.dtype)` instead of `np.zeros(...)`.
*(Verified: mean jumps from 24.8 to **206.7**.)*

**Why it works:** ~62% of the painting's area (and everything outside it) is pixels that were **never written**. Whatever value you
initialise them with dominates the average. Make it 255 and the image gets brighter.

**But it's only cosmetic:** the holes are still there, just white instead of black. Real fixes:
- use **backward mapping** (what `warp_image` does), or
- "splat" each source pixel over the area it should cover, or fill holes by interpolating from neighbours.

---

## Section 5: Vanishing points and horizon

### Concepts
- **Vanishing point (VP):** 3D lines that are **parallel** (same direction) project to image lines that all meet at one point,
  the image of "infinitely far along that direction". Each 3D direction has its own VP.
- **Why they meet:** far along the lines, the lines' separation stays constant in 3D but the depth grows without limit, so the image
  separation ($f \cdot \text{gap} / Z$) shrinks to zero.
- **Line through two points / meeting of two lines:** in homogeneous coordinates both are **cross products**.
  `line_from_points` = `p1 × p2`, and `intersect_lines` = `l1 × l2`.
- **With more than 2 lines** they won't meet at exactly one point (click noise), so `estimate_vanishing_point` stacks all the lines and
  uses the **SVD** to find the point closest to lying on all of them (least squares).
- **Horizon:** every **horizontal** 3D direction has its VP on one image line, the **horizon** (vanishing line of the ground
  plane). Two VPs from two different horizontal directions determine it.
- **Horizon = camera eye height:** any point **at the same height as the camera** projects onto the horizon, whatever its distance.

### How to use the tool
- **"Vanishing point: A/B"** button: toggles which group you're adding lines to.
- 2 clicks = 1 line. **"New line"** cancels a half-finished click. **"Clear"** resets everything.
- Once both groups have ≥ 2 lines, the **red line** (horizon) appears. `vp_state["horizon"]` holds `[a, b, c]`.

### Q: Which edges belong to the same 3D parallel direction? (Taormina)
- **Best choice: the plaza floor tiles.** The diamond pattern gives two families of long straight lines on the **ground**:
  one running toward the lower-left, one toward the lower-right. Each family is a set of parallel, horizontal 3D lines.
  → Group A = one diagonal family, Group B = the other.
- Other options: horizontal edges on a single building face (balcony rails, window rows, cornices on the Ristorante building).
  Only mix lines from the **same face**, going the **same way**.
- The church facade and clock tower are almost **facing the camera**, so their horizontal edges are nearly parallel in the image
  and their VP is extremely far away. That makes it unstable: a tiny click error moves it a lot. Avoid it for this exercise.
- Tips: use **long** lines, **spread out** across the image. Short, bunched lines give a noisy VP.

### Q: What happens if you mix lines from different directions under the same VP?
The least-squares estimate always returns *some* point, but now it's a **compromise between two real VPs** that corresponds to
**no real 3D direction**. Signs: the lines no longer all pass close to the "X", the point jumps around when you add or undo one line, and
the red horizon comes out tilted or at an implausible height. **Garbage in, confident garbage out.** The math doesn't warn you.

### Q: Does the VP land inside or outside the image?
Usually **outside** for these. A VP is inside the image only if its 3D direction points roughly **toward where the camera is looking**.
The tile diagonals run at a steep angle to the viewing direction, so in the image they have shallow slopes and meet **far off to the
left and right** of the frame. The tool draws an arrow at the image edge pointing toward an off-image VP. The further a direction is from the
viewing direction (closer to parallel with the image plane), the further away its VP, reaching infinity when the lines are exactly parallel to the image.

### Q: Does the horizon line make visual sense?
Check it against these facts:
- It must lie **above the farthest visible ground** (the base of the far buildings). The ground only reaches the horizon at infinite distance.
- It should pass through **things at the photographer's eye height**. For a standing photographer (~1.5 m), that's roughly **head/shoulder
  height of the standing woman**, and of any other standing person at *any* distance.
- It should look roughly horizontal (see rotation below).

If your red line is far from that, re-check your lines (probably mixed directions or short lines).

### Q: Was the camera parallel to the ground, or slightly rotated?
Two separate things to read off the horizon:
- **Roll (rotation around the viewing axis):** if the horizon is **tilted** in the image, the camera was rolled by that angle.
  A level horizon means zero roll.
- **Pitch (tilting up or down):** if the horizon is **level but not through the image centre**, the camera was tilted.
  Horizon **below** the centre → camera tilted **up** (like section 2, where pitch −8 put the horizon at y = 358, below the centre at 260).
  Horizon **above** the centre → tilted **down**.
- The Taormina image is 1400 px wide × 900 px tall, so the centre row is y ≈ 450. Compare your horizon's height with that.

Your exact numbers depend on your clicks. Use the function below to get the roll angle.

### Q: Estimate the image rotation from the horizon. Write a function.
For $ax + by + c = 0$:
- $(a, b)$ is the line's **normal** (perpendicular to it). A vector **along** the line is $(b, -a)$.
- A level line has constant y, so $a = 0$ (and $b \neq 0$).
- `np.arctan2(dy, dx)` gives the angle of direction $(dx, dy)$. Here that's `arctan2(-a, b)`.
- A line has no "forward" direction ($d$ and $-d$ are the same line), so wrap the result into $(-90°, 90°]$.

<details><summary>▶ Answer: a working function (tested)</summary>

```python
def horizon_rotation_degrees(h):
    """Roll angle of the horizon line h = [a, b, c] (ax + by + c = 0).

    Returns degrees in (-90, 90]. 0 means level. Positive means the line
    goes down to the right, i.e. rotated clockwise on screen (y points down).
    """
    a, b, _ = np.asarray(h, dtype=float)
    angle = np.degrees(np.arctan2(-a, b))   # direction along the line is (b, -a)
    if angle <= -90:
        angle += 180
    elif angle > 90:
        angle -= 180
    return angle

horizon_rotation_degrees(vp_state["horizon"])
```

Tested *(verified)* with `line_from_points`:

| Line through | Result |
|---|---|
| (0,100) → (500,100) | 0.0° (level) |
| same points, reversed order | 0.0° (order doesn't matter ✓) |
| (0,100) → (500,110) | +1.146° (drops to the right = clockwise) |
| (0,110) → (500,100) | −1.146° (rises to the right) |
| (0,0) → (100,100) | +45.0° |

To **undo** the camera roll, you'd rotate the image by the *negative* of this angle.
</details>

### Q: Which line would be horizontal if the camera were level?
**The horizon.** With zero roll, the horizon is perfectly horizontal in the image. With zero roll **and** zero pitch, it also
passes exactly through the **principal point** (image centre), because the camera's optical axis would then be horizontal, at eye height.

---

## Links to the homework (so you know why this matters)

| Exploration | Feeds into |
|---|---|
| §1 what-survives table, bottom row = perspective | Task 1.2: explaining affine vs homography results |
| §3 click order, sensitivity of far/small edges, bottom-row reading | Task 1.3: corner sensitivity |
| §3 flat-plane violations, whole-image rectification | Task 1.4: your own failure case |
| §5 picking long, well-spread, same-direction lines; VPs off-image | Task 2.1: Taito line selection |
| §2 pinhole model $x = fX/Z + c_x$, principal point, focal length | Task 2.2–2.9 derivation (do that one yourself!) |
