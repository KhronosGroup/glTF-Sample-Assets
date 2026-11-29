## Screenshot

![A screenshot of the marble run asset](screenshot/screenshot_Large.jpg)
<br/>_Screenshot from [glTF Sample Viewer](https://github.khronos.org/glTF-Sample-Viewer-Release/)._

## Description

This asset demonstrates the use of rigid body physics in glTF, to represent marbles tumbling down a track, and lifted upwards to continue endlessly.

This asset is primarily a demonstration of the glTF extensions [KHR_physics_rigid_bodies](https://github.com/KhronosGroup/glTF/pull/2424) and [KHR_implicit_shapes](https://github.com/KhronosGroup/glTF/pull/2370). In addition there are a variety of glTF material and animation extensions in use:

```
	"extensionsUsed":[
		"KHR_animation_pointer"
		"KHR_implicit_shapes",
		"KHR_lights_punctual",
		"KHR_materials_clearcoat",
		"KHR_materials_emissive_strength",
		"KHR_materials_transmission",
		"KHR_materials_volume",
		"KHR_physics_rigid_bodies",
		"KHR_texture_transform",
	],
	"extensionsRequired":[
		"KHR_implicit_shapes",
		"KHR_physics_rigid_bodies"
	],
```

## Modeling and Materials

Models and materials were generated in 3ds Max, then physics settings were added and exported from Blender.

![A animated screenshot of the track being edited](screenshot/procedural-modeling.gif)
<br/>_Editing the track shape with a spline, which controls the mesh shapes._

The glass track and metallic grid cover were modeled using Loft Compound objects, which allowed easy edits of the track incline, by adjusting the underlying spline. This made it easier to fix areas where the balls either got stuck or were moving too fast or too slow.

A metallic grid was added above the glass track to reduce the possibility of fast-moving balls bouncing themselves out of the track. However some balls still managed to exit the ramp.

## Physics Setup

Physics shapes and behavior were set up in Blender using the [Blender glTF Physics toolset](https://github.com/eoineoineoin/glTF_Physics_Blender_Exporter).

Although there is some [documentation for the exporter](https://github.com/eoineoineoin/glTF_Physics_Blender_Exporter/blob/main/README.md), overall there is minimal support available for content creators using the new physics extensions. Developing this kind of content requires a bit of trial and error.

It was extremely helpful to have access to the [WaterWheel sample asset](https://github.com/eoineoineoin/glTF_Physics/tree/master/samples/WaterWheel) as this has many similar physics behaviors.

To catch errant balls, a large invisible floor was added below the entire structure. This was modeled to funnel any fallen balls back towards an opening in the center shaft, where they would be picked up to be delivered back to the top.

![A screenshot of the floor funnel mesh](screenshot/floor-funnel.jpg)
<br/>_The floor funnel was modeled as a spiral to catch errant balls and direct them towards the bottom opening._

To recover the balls at the bottom, an invisible elevator shaft mesh was created with holes at the bottom and top. An Archimedes Screw mesh was added inside to pull the balls up this central shaft and deposit them at the top of the track. The screw is driven by the KHR_physics_rigid_bodies extension using an Angular Velocity to rotate it around the up axis.

![Screenshot of physics shapes with screw selected](screenshot/archimedes-screw.jpg)
<br/>_The Archimedes screw physics shape._

The renderable track could have been used for collisions, but it is better for performance to use simplified physics meshes.

![Screenshot of physics shapes with track selected](screenshot/track-physics.jpg)
<br/>_The physics shapes for the track._

Editing the physics parameters involved a lot of fine-tuning. Some physics parameters can be previewed in Blender just by pressing the Play Animation button. However, many functions like Angular Velocity and Damping can't be shown in Blender, so this required frequent exporting to glTF, and loading the result into web viewers which were modified to support these new physics extensions.

## Punctual Lights

Each of the three balls has a point light, using the [KHR_lights_punctual](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Khronos/KHR_lights_punctual/README.md) extension. The lights are linked to each ball as a child, so they should follow the balls wherever they go. Each light is also colored to match the ball material.

## Animation Pointer

A visual indicator of the elevator-rising effect was added using a transparent shaft with an animated emissive texture. This uses the extension [KHR_animation_pointer](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Khronos/KHR_animation_pointer/README.md) to animate scrolling UVs for the emissive texture. The baseColorTexture with an alpha channel was used to fade out the emissive effect, and it stays in place so only the emissive "rings" are animated.

Animated flashing red lights were added using the same technique, by scrolling the UVs of the emissive texture. This approach allows both effects to reuse the same scrolling texture, just with different emissive colors.

## Alpha Sorting Fix

Alpha blending was used to display the effect on the inside of the elevator as well as on the outside. Initially the glTF property `doubleSided:true` was used to create a double-sided mesh. However, with `alphaMode:Blend` this caused alpha sorting errors.

To prevent rendering problems, the inner surface of the elevator effect was modeled first, then the triangles were duplicated and flipped to create the outside surface, and the material was set to use `doubleSided:false`. This setting prevents backfaces from being automatically generated by the renderer. This kind of manual triangle ordering can be used to force renderers to render an inside alpha-blended surface *before* the outside alpha-blended surface.

![Two screenshots showing before and after sorting fixes](screenshot/elevator-effect-sorting.jpg)
<br/>_The elevator effect showing sorting errors (left), and after fixing (right)._
