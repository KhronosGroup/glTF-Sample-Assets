## Screenshot

![A screenshot of the marble run asset](screenshot/screenshot_Large.webp)
<br/>_Screenshot from [glTF Sample Viewer](https://github.khronos.org/glTF-Sample-Viewer-Release/)._

## Description

This asset demonstrates the use of rigid body physics in glTF, to represent marbles tumbling down a track, and lifted upwards to continue endlessly.

This asset is primarily a demonstration of the glTF extension [KHR_physics_rigid_bodies](https://github.com/KhronosGroup/glTF/pull/2424) and the new Shapes array in glTF 2.1. In addition there are a variety of glTF material and animation extensions in use:

```
  "extensionsRequired": [
    "KHR_physics_rigid_bodies",
    "KHR_texture_transform"
  ],
  "extensionsUsed": [
    "KHR_lights_punctual",
    "KHR_materials_emissive_strength",
    "KHR_materials_clearcoat",
    "KHR_texture_transform",
    "KHR_materials_transmission",
    "KHR_materials_volume",
    "KHR_physics_rigid_bodies",
    "KHR_animation_pointer"
  ],
```

## Modeling and Materials

Models and materials were generated in 3ds Max, then physics settings were added and exported from Blender. Physics settings can be exported from 3ds Max, however a Blender source file was shared for the [WaterWheel](https://github.com/eoineoineoin/glTF_Physics/tree/master/samples/WaterWheel) which was instrumental in setting up this asset.

![A animated screenshot of the track being edited](screenshot/procedural-modeling.gif)
<br/>_Editing the track shape with a spline, which controls the mesh shapes._

The glass track and metallic grid cover were modeled in 3ds Max using Loft Compound objects, which allowed easy edits of the track incline, by adjusting the underlying spline. This made it easier to fix areas where the marbles either got stuck or were moving too fast or too slow.

A metallic grid was added above the glass track to reduce the possibility of fast-moving marbles bouncing themselves out of the track. However some marbles still managed to exit the ramp.

## Physics Setup

Physics shapes and behavior were set up in Blender using the [Blender glTF Physics toolset](https://github.com/eoineoineoin/glTF_Physics_Blender_Exporter), and examining a source .blend file for the WaterWheel as this had many similar physics behaviors.

To catch errant marbles, a large invisible floor was added below the entire structure. This was modeled in a shallow spiral shape to funnel any fallen marbles back towards an opening in the center shaft, where they would be picked up to be delivered back to the top.

![A screenshot of the floor funnel mesh](screenshot/floor-funnel.webp)
<br/>_The floor funnel was modeled as a spiral to catch errant marbles and direct them towards the bottom opening._

To lift the marbles an invisible elevator shaft mesh was created with holes at the bottom and top. An Archimedes Screw mesh was added inside to pull the marbles up this central shaft and deposit them at the top of the track. The screw is driven by the KHR_physics_rigid_bodies extension using an Angular Velocity to rotate it around the up axis.

![Screenshot of physics shapes with screw selected](screenshot/archimedes-screw.webp)
<br/>_The Archimedes screw physics shape._

The renderable track could have been used directly for collisions, however it is usually better for performance to use simplified physics meshes. Therefore the renderable meshes were duplicated and simplified to use as mesh colliders.

![Screenshot of physics shapes with track selected](screenshot/track-physics.webp)
<br/>_The simplified physics shapes for the track._

## Punctual Lights

Each of the three marbles has a point light, using the [KHR_lights_punctual](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Khronos/KHR_lights_punctual/README.md) extension. The lights are linked to each marble as a child, so they should follow the marbles wherever they go. Each light is also colored to match the marble material.

One drawback of positioning the lights inside the marbles is that pathtracers are not able to render these lights, because meshes are always treated as double-sided and thus they prevent the light from escaping the interior. When rendered with a pathtracer only the emissive textures will emit light.

![Screenshots of marbles on wheel, rasterized versus pathtraced](screenshot/rasterizer-vs-pathtracer.webp)
<br/>_Rasterized versus pathtraced renderings of the puncutal lights in [glTF Editor](https://gltfeditor.com)._

## Animation Pointer

A visual indicator of the elevator-rising effect was added using a transparent shaft with an animated emissive texture. This uses the extension [KHR_animation_pointer](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Khronos/KHR_animation_pointer/README.md) to animate the texcoord position offset of the emissiveTexture. The baseColorTexture has an alpha channel to fade out the emissive effect and add entrance/exit holes, but it remains static so only the emissive "rings" are animated.

Animated flashing red lights were added using the same technique, by scrolling the texcoords of the emissive texture. This approach allows both effects to reuse the same scrolling texture, just with different emissive colors.

## Alpha Sorting Fix

Alpha blending was used to display the effect on the inside of the elevator as well as on the outside. Initially the glTF property `doubleSided:true` was used to create a double-sided mesh. However, with `alphaMode:Blend` this caused alpha sorting errors.

![Two screenshots showing before and after sorting fixes](screenshot/elevator-effect-sorting.webp)
<br/>_The elevator effect showing sorting errors (left), and after fixing (right)._

To prevent rendering problems, the inner surface of the elevator effect was modeled first, then the triangles were duplicated and flipped to create the outside surface, and the material was set to use `doubleSided:false`. This prevented backfaces from being automatically generated by the renderer. Manual ordering of the triangles can be used to force the rendering order of alpha-blended triangles so the inside surface is rendered *before* the outside.

## Physics Chellenges

Although there is some [documentation for the exporter](https://github.com/eoineoineoin/glTF_Physics_Blender_Exporter/blob/main/README.md), overall there is minimal support available for content creators using the new physics extension.

![screenshot of glTF Editor with physics properties](screenshot/gltf-editor-physics.webp)<br clear="all"/>
_Screenshot from [glTF Editor](https://gltfeditor.com) with some physics properties exposed._

Editing the physics parameters involved a lot of fine-tuning. Some physics parameters can be previewed in Blender just by pressing the Play Animation button. However, many functions like Angular Velocity and Damping can't be shown in Blender, so this required frequent exporting to glTF, and loading the result into a web viewer. Output is reduced significantly when editing is forced through slow export-to-see workflows.

The glTF Physics Blender Exporter [documentation](https://github.com/eoineoineoin/glTF_Physics_Blender_Exporter#usage) and the [Blender physics documentation](https://docs.blender.org/manual/en/latest/physics/rigid_body/properties/collisions.html#collisions) explain some settings however asset creators will need more in-depth information explaining what each setting actually does, showing specific examples with the reasoning behind each physics setting, for example see the [Khronos glTF KHR_interactivity - Graph Authoring Tool Demo](https://www.khronos.org/blog/gltf-interactivity-specification-released-for-public-comment#:~:text=three%20event%20flows%3A-,Start%20of%20the%20Graph%3A,-This%20initiates%20a).

Many controls are available via the custom physics tooling, and it can simulate most things directly in Blender. However, some features can only be seen by exporting & loading into a web viewer (export-to-see). It can be difficult to problem-solve, and requires deep domain knowledge. Access to the source .blend file for the WaterWheel sample asset was essential for learning.

Content creators need both complex real-world examples, and specific atomic examples. Real-world examples help to demonstrate what is possible, and promote inspiration. Atomic examples provide specific code for creatives to include in their own assets. Performance implications need to be explained, e.g. simple vs. complex physics shapes, hit-test tree traversals, etc. Creatives also need to know what isn't supported, and what limitations are present, since this helps reduce frustration.
