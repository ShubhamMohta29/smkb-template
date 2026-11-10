# Concept

* [Affine transformations](affine-transformations.md) - 3x3 matrices with bottom row [0, 0, 1] that compose scaling, shearing, rotation, and translation while preserving parallelism.
* [Homogeneous coordinates](homogeneous-coordinates.md) - Representing 2D points and lines with an extra coordinate so translation, points at infinity, and line operations become linear algebra.
* [Homography](homography.md) - The general invertible 3x3 projective transform of homogeneous coordinates; preserves lines but not parallelism, lengths, or angles.
* [Pinhole camera model](pinhole-camera-model.md) - How a 3D point projects to a 2D image through an aperture and focal length, and how image size relates to depth.
* [Taxonomy of image transformations](image-transformation-taxonomy.md) - Classifying image transformations by what is being transformed (coordinates, intensities, or representation) and how (linear vs non-linear, point-wise vs local vs global).
* [Vanishing points and the horizon](vanishing-points.md) - Why parallel 3D lines converge to a point in the image, how the horizon is the vanishing line of the ground plane, and what it reveals about camera pose.
