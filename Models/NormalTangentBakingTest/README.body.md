## Screenshot

![Screenshot from glTF Sample Viewer](screenshot/screenshot_Large.jpg)
<br/>_Screenshot from [glTF Sample Viewer](https://github.khronos.org/glTF-Sample-Viewer-Release/), using HDR: Colorful Studio and Orientation: -X to highlight the shading differences._

## Description

This asset tests how renderers handle a tangent-space normal map which is "baked" to a specific mesh, but the file does not include precalculated tangents.

The glTF specification indicates that if the asset does not include tangents, then renderers should recalculate the tangents using [MikkTSpace](https://github.com/mmikk/MikkTSpace).

Runtime-generated tangent space may be non-portable across implementations. This asset helps to expose how different renderers handle the challenge.

## Rendering Errors

This asset can be used to stress-test glTF renderers to uncover differences in the handling of tangent-space normal maps.

1. Set the viewing camera to Orthographic. When orthographic is not an option, use a low number for the field of view (FOV). An orthographic view shades each model the same, making it easier to spot differences.

1. Rotate the environment lighting. This can help expose shading differences which might not be obvious from the default angle.

1. Visually compare the three model variants with the high resolution source model. The three should shade nearly identically, and the lighting direction should match the source model.

![Screenshot from Rhodonite Editor](screenshot/screenshot_rhodonite-editor.jpg)
<br/>_Screenshot from [Rhodonite Editor](https://editor.librn.com/). Shading is nearly identical between the meshes._

![Screenshot from glTF Sample Viewer](screenshot/screenshot_gltf-sample-viewer.jpg)
<br/>_Screenshot from [glTF Sample Viewer](https://github.khronos.org/glTF-Sample-Viewer-Release/). Shading is mostly the same except the BoxSoft on the right has some differences._

![Screenshot from 3D AI glTF Viewer](screenshot/screenshot_3d-ai.jpg)
<br/>_Screenshot from [3D AI glTF Viewer](https://the3dai.com/gltf-viewer). The three boxes show fundamentally incorrect shading compared with the source model and each other._

## Baked Tangent Space

Tangent space normal maps are often used in two ways:
1. To represent surface curvature from high-resolution geometry on lower-resolution geometry for use in a real-time renderer.
2. To tile high-frequency details across arbitrary meshes.

This asset tests the former. A normal map texture is created ("baked") for a specific geometry and cannot be reused on meshes with different vertex normals.

The pixels in the normal map represent surface vectors which allow a shader to translate lighting from world space into the specific model's own local space (or vice versa, depending on the implementation).

Each model's local tangent space is uniquely calculated from the model's vertex normals and texture coordinates. The tangents can be precalculated by the baking software and exported into the glTF, or they can be omitted from export and the renderer must recalculate the tangents. Either way, tangents are required to reproduce the normal data in a renderer.

To faithfully reproduce the curvature captured from the high-resolution geometry, the baking software must use [MikkTSpace](https://github.com/mmikk/MikkTSpace) which is the same tangent basis used in glTF.

## Vertex Normals

The vertex normals of a model have a strong influence on the final quality of baked normal maps. Some methods are better than others.

Three modeling methods are used in this scene:
1. Hard edges
1. Bevels with face-weighted normals
1. Soft edges

![Screenshot of the vertex normals for the cubes](screenshot/vertex-normals.jpg)
<br/>_The vertex normals for the three cubes._

### Hard Edges

![Normal map for the BoxHard mesh](glTF/BoxHard_Normal.png)
<br/>_The normal map baked for the BoxHard mesh._

Hard edges occur when vertex normals are split along each edge. Each face of the cube has its own set of perpendicular vertex normals, which creates hard edges between the six sides of the cube.

When hard edges are used, the texture coordinates should be split along each hard edge, and there should be empty space between the edges. This allows the use of padding in the spaces between hard edges, which prevents lower MIPs of the normal map from inadvertently grabbing erroreous vectors from the other surfaces.

![Texture coordinates for the BoxHard mesh](glTF/BoxHard_Texcoord.png)
<br/>_Texture coordinates for the BoxHard mesh._

A model with hard edges can cause strong gradients in the baked normal map, because the surfaces of the source model differ significantly from the baked model. Strong gradients like these tend to cause more artifacts when using compressed textures.

### Bevels

![Normal map for the BoxBevel mesh](glTF/BoxBevel_Normal.png)
<br/>_The normal map baked for the BoxBevel mesh._

Bevels mean the low-resolution model has additional vertices along the hard edges to allow smooth shading to be constrained to a smaller surfaces area. The large flat surfaces can encode flat tangents, therefore he normal map does not need to use large gradients to store differences in curvature between the low-resolution mesh and high-resolution mesh.

Additionally, the bevels allow the use of face-weighted vertex normals, which means the normals are aligned perpendicular to the largest faces. This allows the normal map to store waeker color gradients, which in turn reduces compression artifacts.

![Texture coordinates for the BoxBevel mesh](glTF/BoxBevel_Texcoord.png)
<br/>_Texture coordinates for the BoxBevel mesh._

Bevels increase the complexity of the low-resolution model and its texture coordinates, but the GPU vertex count is very similar for the hard edge version, because the hard edges require vertices to be duplicated on the GPU to store multiple vertex normals.

### Soft Edges

![Normal map for the BoxSoft mesh](glTF/BoxSoft_Normal.png)
<br/>_The normal map baked for the BoxSoft mesh._

Soft edges mean the vertex normals are not split. Each vertex contains a single vertex normal, so neighboring cube faces are smoothly shaded with no hard edges between them.

When soft edges are used, the texture coordinates do not need to be split along the edges. Neighboring faces of the cube use the same vertex normals, so vector colors are consistent across the edges and MIPs won't introduce lighting discontinuities.

![Texture coordinates for the BoxSoft mesh](glTF/BoxSoft_Texcoord.png)
<br/>_Texture coordinates for the BoxSoft mesh._

This kind of normal map tends to cause the most errors in renderers. Tangent space calculations are very difficult in this case because there are no natural seams to help resolve directional differences. The normal map must encode complex gradients to represent the local space of the mesh.

Additionally, these extreme gradients cause increased errors in texture compression which tends to cause banding or noise when the surface is lit.

### Easy, Medium, Difficult

The colored labels below the meshes indicate roughly how difficult it is for different renderers to shade the normal maps properly.

![Easy, Medium, Difficult labels](screenshot/easy-medium-difficult.jpg)
<br/>_The easy/medium/difficult labels._

Hard edges are generally the easiest, because each face uses its own isolated chunk of texture coordinates. The tangent space is easiest to calculate when no edges are being shared.

Bevels help make shading easier because the gradients tend to be less extreme, however calculating the tangent space is a bit more difficult because of shared edges in the texture coordinates. Also the bevels use custom vertex normals which may not be supported in every glTF renderer.

Soft edges are the most challenging to shade properly, because it is more difficult to transform the extreme gradients in the baked normals into the warped tangent space of the mesh surface.

## Creation Details

The normal maps were baked in 3ds Max 2024.2 with the V-Ray 6.10.08 renderer. 3ds Max was set to use Mikktspace tangent basis for baking. 

All meshes were triangulated before baking, since triangulation can affect how tangents are created. It is essential to triangulate before baking, to prevent shading errors when an application decides to export with a different triangulation than what was used during baking.

V-Ray uses the DirectX convention with the green channel representing Y-down, while glTF uses the OpenGL convention of Y-up, therefore the green channel in each texture was inverted after baking.

Blender by contrast uses Mikktspace tangent basis for baking by default, and uses the OpenGL convention with the green channel representing Y-up, which already matches the glTF convention.
