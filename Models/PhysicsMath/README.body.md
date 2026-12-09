## Screenshot

![screenshot](screenshot/screenshot_Large.jpg)<br/>
_Screenshot of the PhysicsMath model._

## Description

Three spheres move among ten boxes, and all of the motion is calculated inside the glTF file, using [`KHR_interactivity`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_interactivity). No scripting or application code is needed: the behavior graph stores the state of the spheres in variables and updates them on every frame. It finds the closest point on each box to a sphere, and the spheres react to the boxes they touch.

Click or tap a sphere to reset its position.

The model uses the math nodes of the extension, such as vector, matrix (compose, decompose, multiply, inverse), `dot`, `length`, `normalize`, `min`/`max`, `mix` and `random`. It is meant as a test for how a viewer handles these nodes in a larger graph.

The scene also contains small debug objects (a closest-point marker and a normal line per sphere) that visualize the intermediate results of the calculation.

## Extensions

* [`KHR_interactivity`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_interactivity) contains the physics logic. It has `event/onTick` nodes that run the simulation each frame, an `event/onSelect` node for each sphere, math and flow nodes for the calculation, and `pointer/get` and `pointer/set` nodes that read and write node transforms.
* [`KHR_node_selectability`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_node_selectability) marks the three spheres as selectable, so a viewer knows which parts of the model react to clicks. The `onSelect` events of the behavior graph are triggered through these nodes.
* [`KHR_materials_unlit`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_materials_unlit) is used for the debug markers.
* [`KHR_lights_punctual`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_lights_punctual) provides the lighting of the scene.

## Authoring

The model was created in Unity and exported with the Khronos [UnityGLTF](https://github.com/KhronosGroup/UnityGLTF) exporter. The interactive behavior was built with Unity Visual Scripting and exported as a `KHR_interactivity` graph by UnityGLTF.

## Credits

Donated by Needle Tools GmbH for glTF testing.
