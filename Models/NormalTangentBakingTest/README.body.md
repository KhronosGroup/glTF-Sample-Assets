## Screenshot

![Screenshot from glTF Sample Viewer](screenshot/screenshot_Large.webp)
<br/>_Screenshot from [glTF Sample Viewer](https://github.khronos.org/glTF-Sample-Viewer-Release/), using HDR: Colorful Studio and Orientation: -X to highlight the shading differences._

## Description

This asset tests how renderers handle a tangent-space normal map which is "baked" to a specific mesh, but the file does not include precalculated tangents.

The glTF specification indicates that if the asset does not include tangents, then renderers should recalculate the tangents using [MikkTSpace](http://www.mikktspace.com/).

Runtime-generated tangent space may be non-portable across implementations. This asset helps to expose how different renderers handle the challenge.

## Detecting Rendering Errors

This asset can be used to stress-test glTF renderers to uncover differences in the handling of tangent-space normal maps.

1. Set the viewing camera to Orthographic. When orthographic is not an option, use a low number for the field of view (FOV). An orthographic view causes all the models to reflect similarly, making it easier to spot differences.

1. Rotate the environment lighting. This can help expose shading differences which might not be obvious from the default angle.

1. Visually compare the three low-resolution variants with the high resolution source model. The three should shade nearly identically, and the lighting direction should match the source model.

![Screenshot from glTF Sample Viewer](screenshot/screenshot_gltf-sample-viewer.webp)
<br/>_Screenshot from [glTF Sample Viewer](https://github.khronos.org/glTF-Sample-Viewer-Release/). Shading is nearly identical between the meshes._

![Screenshot from Rhodonite Editor](screenshot/screenshot_rhodonite-editor.webp)
<br/>_Screenshot from [Rhodonite Editor](https://editor.librn.com/). Shading is mostly the same except the BoxSoft on the right has some differences._

![Screenshot from 3D AI glTF Viewer](screenshot/screenshot_3d-ai.webp)
<br/>_Screenshot from [3D AI glTF Viewer](https://the3dai.com/gltf-viewer). The three boxes show fundamentally incorrect shading compared with the source model and to each other._

## How to Fix Rendering Errors

MikkTSpace allows the bitangent to be computed either *per-vertex* or *per-pixel*. The baker and the renderer have to make the same choice to prevent shading errors.

![Screenshots of per-vertex and per-pixel interpolations](screenshot/pervertex-vs-perpixel.webp)
<br/>_Per-vertex interpolation (left) causes shading errors, while per-pixel matches Blender's baking method._

Blender computes the bitangent per-pixel, as `sign * cross(N, T)` from the interpolated, unnormalized normal and tangent.

If a renderer computes the bitangent per-vertex, then shading can diverge significantly if the vertex normals differ greatly across each triangle, as is the case with the "soft edges" model.

To resolve these rendering differences, it is best to use MikkTSpace and compute the bitangent per-pixel.

## Baked Tangent Space

Tangent space normal maps are often used in two ways:
1. To capture surface curvature from high-resolution geometry and represent it on lower-resolution geometry.
2. To tile high-frequency details across arbitrary meshes.

This asset tests the former. The latter does not require a stringent correlation of tangent spaces between baking and rendering.

When capturing surface curvature, the normal map texture is created ("baked") for a specific geometry and cannot be reused on meshes with different vertex normals. The pixels in the normal map represent surface vectors which allow a shader to translate lighting from world space into the specific model's own local space (or vice versa, depending on the implementation).

Each model's local tangent space is uniquely calculated from the model's vertex normals and texture coordinates. These tangents can be precalculated by the baking software and exported into the glTF, or the tangents can be omitted from export to decrease filesize and then the renderer must recalculate the tangents. Either way, tangents are required to reproduce the normal data in a renderer.

To faithfully reproduce the curvature captured from the high-resolution geometry, the baking software must use [MikkTSpace](https://github.com/mmikk/MikkTSpace) to generate the normal maps. This is the same tangent basis used by glTF.

It is advisable to include tangent data in the glTF file, to help renderers preserve the intended shading. When it is missing, the renderer must be relied upon to recreate it faithfully. This is why the glTF Validator will report missing tangents.

## Vertex Normals

The vertex normals of a model have a strong influence on the final quality of baked normal maps. Some methods are better than others.

Three modeling methods are used in this scene:
1. Hard edges
1. Bevels with face-weighted normals
1. Soft edges

![Screenshot of the vertex normals for the cubes](screenshot/vertex-normals.webp)
<br/>_The vertex normals for the three cubes._

### Hard Edges

![Normal map for the BoxHard mesh](glTF/BoxHard_Normal.png)
<br/>_The normal map baked for the BoxHard mesh._

Hard edges occur when vertex normals are split along each edge. Each face of the cube has its own set of perpendicular vertex normals, which creates hard edges between the six sides of the cube.

A model with hard edges can cause strong gradients in the baked normal map, because smoother surfaces on the source model may differ significantly from hard edges on the baked model. Strong gradients like these tend to cause more artifacts when using compressed textures.

When hard edges are used, the texture coordinates should be split along each hard edge, and there should be empty space between the edges. This allows the use of padding in the spaces between hard edges, which prevents lower MIPs of the normal map from inadvertently grabbing erroneous vectors from the other surfaces.

![Texture coordinates for the BoxHard mesh](glTF/BoxHard_Texcoord.png)
<br/>_Texture coordinates for the BoxHard mesh._

Beware when baking with hard edges. Blender for example by default will cast outwards along the split vertex normals. This can cause raycast misses where parts of the source high-poly surface are not captured. This will result in shading seams. To avoid raycast misses, a custom _cage_ mesh can be used, which is a contiguous ballooned-out copy of the low-poly mesh, pushing each corner out along the average normal of the faces that meet there.

![Baking cages](screenshot/baking-cages.webp)
<br/>_A baking cage split along vertex normals, versus a contiguous cage._

### Bevels

![Normal map for the BoxBevel mesh](glTF/BoxBevel_Normal.png)
<br/>_The normal map baked for the BoxBevel mesh._

When bevels are added, the low-resolution model has additional vertices which allow smooth shading to be constrained to a smaller surfaces area. The large flat surfaces can encode flat tangents, therefore the normal map does not need to use large gradients to store differences in curvature between the low-resolution mesh and high-resolution mesh.

Additionally, the bevels allow the use of face-weighted vertex normals, which means the normals are aligned perpendicular to the largest faces. This allows the normal map to store weaker color gradients, which in turn reduces compression artifacts.

Bevels increase the complexity of the low-resolution model and its texture coordinates, but the GPU vertex count is very similar for the hard edge version, because the hard edges require vertices to be duplicated on the GPU to store multiple vertex normals.

When bevels are used, the texture coordinates do not need to be split along the edges. Neighboring faces of the cube use the same vertex normals, so vector colors are consistent across the edges and MIPs won't introduce lighting discontinuities.

![Texture coordinates for the BoxBevel mesh](glTF/BoxBevel_Texcoord.png)
<br/>_Texture coordinates for the BoxBevel mesh._

### Soft Edges

![Normal map for the BoxSoft mesh](glTF/BoxSoft_Normal.png)
<br/>_The normal map baked for the BoxSoft mesh._

Soft edges mean the vertex normals are not split. Each vertex contains a single vertex normal, so neighboring cube faces are smoothly shaded with no hard edges between them.

This kind of normal map tends to cause the most errors in renderers. Tangent space calculations are very difficult in this case because there are no natural seams to help resolve directional differences. The normal map must encode complex gradients to represent the local space of the mesh.

Additionally, these extreme gradients cause increased errors in texture compression which tends to cause banding or noise when the surface is lit.

When soft edges are used, the texture coordinates do not need to be split along the edges. Neighboring faces of the cube use the same vertex normals, so vector colors are consistent across the edges and MIPs won't introduce lighting discontinuities.

![Texture coordinates for the BoxSoft mesh](glTF/BoxSoft_Texcoord.png)
<br/>_Texture coordinates for the BoxSoft mesh._

### Easy, Medium, Difficult

The colored labels below the meshes indicate roughly how difficult it is for different renderers to shade the normal maps properly.

![Easy, Medium, Difficult labels](screenshot/easy-medium-difficult.webp)
<br/>_The easy/medium/difficult labels._

Hard edges are generally the easiest, because each face uses its own isolated chunk of texture coordinates. The tangent space is easiest to calculate when no edges are being shared.

Bevels help make shading easier because the gradients tend to be less extreme, however calculating the tangent space is a bit more difficult because of shared edges in the texture coordinates. Also the bevels use custom vertex normals which may not be supported in every glTF renderer.

Soft edges are the most challenging to shade properly, because it is more difficult to transform the extreme gradients in the baked normals into the warped tangent space of the mesh surface.

## Creation Details

The normal maps were baked in Blender 5.0.1, which uses MikkTSpace tangent basis for baking. It also uses the OpenGL convention with the green channel representing Y-up, which matches the glTF convention.

All meshes were triangulated before baking, since triangulation can affect how tangents are created. It is essential to triangulate to prevent shading errors when an application decides to export with a different triangulation than what was used during baking.
