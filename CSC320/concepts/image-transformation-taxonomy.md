---
type: Concept
title: Taxonomy of image transformations
description: Classifying image transformations by what is being transformed (coordinates, intensities, or representation) and how (linear vs non-linear, point-wise vs local vs global).
status: draft
generated: { by: claude/sonnet-5, at: 2026-11-05T05:00:00Z }
sources:
  - id: csc320-lec3
    resource: /CSC320/lectures/notes.md#lec-3
    title: "CSC320 lecture notes: Lec 3"
---

# Taxonomy of image transformations

Any image transformation can be classified by two questions: *what* is being transformed, and
*how* it is being transformed.[^csc320-lec3]

A transformation $T$ is **linear** iff
$T[a_1 f_1(x) + a_2 f_2(x)] = a_1 T[f_1(x)] + a_2 T[f_2(x)]$ for any coefficients $a_1, a_2$ and
continuous functions $f_1, f_2$.

## What is being transformed

- **Geometric transformations** — coordinates only. Split into [affine
  transformations](affine-transformations.md)/[homography](homography.md) (linear, lines stay
  lines) and non-linear geometric warps (straight lines can become curved).
- **Intensity transformations** — intensities/colors only, coordinates untouched. Subdivided by
  scope:
  - **Point-wise:** the output intensity at pixel $p$ depends only on $p$'s own input intensity;
    can be linear or non-linear.
  - **Local (filters):** the output at $p$ depends on $p$'s local neighborhood. The neighborhood
    size is the filter's *scale*. Covers blurring, sharpening, and edge enhancement; can be
    linear or non-linear.
  - **Global:** the output at $p$ can depend on the entire image.
- **Domain transformations** — the image's representation itself changes, so it is no longer
  expressed as a function of pixel coordinates at all; can be linear or non-linear.

Every category independently splits into linear and non-linear cases, so "linear" and "what is
transformed" are orthogonal axes of this taxonomy.[^csc320-lec3]

## Worked example: classifying five common operations

The lecture gives the categories abstractly; sorting real operations into them is where the
taxonomy actually earns its keep:

| Operation | What's transformed | Scope | Linear? |
|---|---|---|---|
| Rotating the whole image | Geometric (coordinates) | — | Linear (a [homography](homography.md)/affine map) |
| Gaussian blur | Intensity | Local (a fixed-size neighborhood) | Linear (a weighted sum of neighbors) |
| Gamma correction ($I' = I^\gamma$) | Intensity | Point-wise | Non-linear ($T[a_1 I_1] \neq a_1 T[I_1]$ in general, since $(a_1 I_1)^\gamma \neq a_1 \cdot I_1^\gamma$ unless $\gamma=1$) |
| Histogram equalization | Intensity | Global (depends on every pixel's value to build the histogram) | Non-linear |
| Fourier transform | Domain (representation changes from pixels to frequencies) | — | Linear |

Gamma correction and Gaussian blur are the pair worth sitting with: both are intensity
transformations, but one is point-wise and one is local — the taxonomy's two axes (*what* vs.
*how*) are doing real classifying work here, not just relabeling the same idea twice, since knowing
"it's an intensity transform" alone doesn't tell you whether a given pixel's neighbors matter.

## Check yourself

1. Where does "convert a color image to grayscale" ($\text{gray} = 0.3R + 0.59G + 0.11B$, applied independently to each pixel) fit in the table above — which row's category and scope does it match, and is it linear?
2. Why is histogram equalization classified as *global* rather than *point-wise*, even though it ultimately produces one output intensity value per input intensity value (like a lookup table)?
3. The taxonomy says linear/non-linear is an independent axis from what's transformed. Give one example (not from the table) of a *geometric* transformation that is non-linear, to confirm geometric transforms aren't automatically linear just because affine maps and homographies are.

<details>
<summary>Answers</summary>

1. Grayscale conversion is an intensity transformation, point-wise scope (each output pixel depends only on that same pixel's own R,G,B input), and it is linear — it's a fixed weighted sum of the inputs, satisfying $T[a_1 \vec p_1 + a_2 \vec p_2] = a_1 T[\vec p_1] + a_2 T[\vec p_2]$ for the RGB-triple-to-scalar map.
2. Because the *rule itself* (the lookup table) is built by first scanning the entire image to compute a histogram — so which output value a given input intensity maps to depends on what every other pixel's intensity was, even though, once that table is fixed, applying it to any single pixel only needs that pixel's value. The classification is about what the transformation *depends on to be defined*, not just its final per-pixel mechanics.
3. A non-linear geometric warp, such as a "fisheye" / barrel-distortion lens correction, or a free-form mesh warp that bends straight lines into curves — these move coordinates (geometric), but curved output lines from straight input lines are exactly what distinguishes them from the linear affine/homography case where straight lines must map to straight lines.

</details>

[^csc320-lec3]: CSC320 lecture notes: Lec 3
