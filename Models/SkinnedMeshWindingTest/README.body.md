## Expected result

![Front view with all six orange triangles pointing away from the center](screenshot/screenshot.png)

View the model from +Z with +Y up and back-face culling enabled. All six windows should contain an orange triangle. Rotate the model 180 degrees around Y. From −Z, all six windows should be empty. The counts on the frame show the expected results.

## Test cases

The six numbered nodes share one single-sided triangle. The signs on the frame give the X scale of the mesh node (N) or the joint (J). All six cases use +1 for the Y and Z scales.

| Case | Mesh node X | Joint X | Front-face winding | Direction from +Z |
| --- | --- | --- | --- | --- |
| 1 | +1 | No skin | Counterclockwise | Left |
| 2 | −1 | No skin | Clockwise | Right |
| 3 | +1 | +1 | Counterclockwise | Left |
| 4 | +1 | −1 | Clockwise | Right |
| 5 | −1 | +1 | Counterclockwise | Left |
| 6 | −1 | −1 | Clockwise | Right |

For the unskinned controls (1 and 2), winding depends on the determinant of the mesh node's global transform. Each skin in cases 3–6 has one joint at the scene root and omits `skeleton`. That joint is its own lowest common ancestor, so its global transform determines winding. The inverse bind matrices only translate the two skinned rows along Y.

If cases 4 and 5 appear on the back, check whether the renderer uses the mesh node's determinant for skinned primitives. If cases 4 and 6 appear on the back, check whether it accounts for the joint's reflection. See [Skinned Mesh Primitives in the glTF specification](https://github.com/KhronosGroup/glTF/blob/main/specification/2.0/Specification.adoc#instantiation-skinned).

## Expected validator warnings

- Cases 1 and 2 trigger `NODE_SKINNED_MESH_WITHOUT_SKIN` because the unskinned controls share the triangle's `JOINTS_0` and `WEIGHTS_0` attributes.
- Cases 5 and 6 trigger `NODE_SKINNED_MESH_LOCAL_TRANSFORMS` because the mesh nodes deliberately have a negative X scale. Skinning should ignore this scale.
