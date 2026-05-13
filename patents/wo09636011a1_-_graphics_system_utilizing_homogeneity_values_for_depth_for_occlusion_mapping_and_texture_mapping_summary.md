# Graphics System Using Homogeneity Values for Depth, Occlusion, and Texture Mapping

**Publication:** WO 96/36011 A1

## Summary

This application describes a triangle-rendering system that reuses projective homogeneity values for both visibility and perspective-correct texture mapping. Vertex-based deferred instructions feed a triangle engine, which interpolates reciprocal depth \(1/w\) across a primitive. The same projective basis also interpolates \(u/w\) and \(v/w\); dividing the latter values by \(1/w\) reconstructs perspective-correct texture coordinates.

For occlusion, \(1/w\) serves the role ordinarily played by a z-buffer depth value. The system represents \(1/w\), \(u/w\), and \(v/w\) in block-floating or block-fixed form, sharing an exponent over a region while retaining detailed mantissas. This concentrates numeric resolution where it is needed and supports large depth and texture-coordinate ranges with narrower arithmetic and storage.

## Key ideas

- Use reciprocal homogeneous depth for both occlusion comparison and perspective interpolation.
- Interpolate projectively correct texture numerators alongside reciprocal depth.
- Store related values in block-fixed form to improve effective precision economically.

## Scope and significance

The claims address the triangle engine, deferred vertex instructions, homogeneous depth buffer, texture mapping, and shared-scale numeric representation. The architecture unifies two expensive perspective operations around the same interpolated quantity.
