## Screenshot

![screenshot](screenshot/screenshot_Large.jpg)<br/>
_Screenshot of the Sundial model._

## Description

An interactive sundial that works entirely inside the glTF file, using [`KHR_interactivity`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_interactivity). No scripting or application code is needed: the logic is a behavior graph stored in the asset, so any viewer that supports the extensions can run it.

Eleven green spheres mark the path of the sun across the sky, one for each hour from 7 AM to 5 PM. Click or tap a sphere to move the sun there. The sun travels smoothly along its path, and the shadow of the rod turns to the matching hour on the dial face.

A hint panel above the scene explains what to do. It always turns to face the viewer.

The behavior graph uses these parts of the extension:

* An `event/onSelect` node on the parent of the spheres. The `selectedNode` output tells the graph which sphere was clicked.
* `pointer/get` with the template pointers `/nodes/{nodeRef}/globalMatrix` and `/nodes/{nodeRef}/children/[childIndex]`. Each sphere has a child node whose transform stores the matching shadow angle.
* An `event/onTick` node that moves the sun and the shadow towards their targets with `math/quatSlerp` on every frame.
* Matrix math (`math/matMul`, `math/inverse`, `math/matCompose`, `math/matDecompose`) to convert between global and local transforms.
* The read-only pointer `/extensions/KHR_interactivity/activeCamera/rotation` to turn the hint panel towards the camera.

## Extensions

* [`KHR_interactivity`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_interactivity) contains the logic that moves the sun and the shadow, and turns the hint panel.
* [`KHR_node_selectability`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_node_selectability) marks the spheres as selectable, so a viewer knows which parts of the model react to clicks.
* [`KHR_materials_unlit`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_materials_unlit) is used for the hint panel.
* [`KHR_lights_punctual`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_lights_punctual) provides the lighting of the scene.

## Authoring

The model was created in Unity and exported with the Khronos [UnityGLTF](https://github.com/KhronosGroup/UnityGLTF) exporter. The interactive behavior was built with Unity Visual Scripting and exported as a `KHR_interactivity` graph by UnityGLTF.

## Credits

Donated by Needle Tools GmbH for glTF testing.

The Needle logo on the dial face is a trademark of Needle Tools GmbH. See the [license for the logo](../../LICENSES/LicenseRef-LegalMark-NeedleTools.txt).
