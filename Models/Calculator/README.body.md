## Screenshot

![screenshot](screenshot/screenshot_Large.jpg)<br/>
_Screenshot of the Calculator model._

## Description

An interactive calculator that works entirely inside the glTF file, using [`KHR_interactivity`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_interactivity). No scripting or application code is needed: the calculator logic is a behavior graph stored in the asset, so any viewer that supports the extension can run it.

The calculator has 16 buttons: the digits `0` to `9`, the operators `+`, `-`, `x` and `÷`, `C` (clear) and `=`. Click or tap a button to enter a number or operation, and the result appears on the display. The behavior graph keeps its state (such as the accumulated value, the entered number and the pending operation) in interactivity variables.

## Extensions

* [`KHR_interactivity`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_interactivity) contains the calculator logic. It has `event/onSelect` nodes for the buttons, math and flow nodes for the calculation, and `pointer/set` nodes that update the scene through animation pointers: node translations (the buttons) and texture offsets (the display digits).
* [`KHR_node_selectability`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_node_selectability) marks the button nodes as selectable, so a viewer knows which parts of the model react to clicks. The `onSelect` events of the behavior graph are triggered through these nodes.
* [`KHR_texture_transform`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_texture_transform) provides the texture offsets that the behavior graph drives to show the digits on the display.
* [`KHR_lights_punctual`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_lights_punctual) provides the lighting of the scene.

## Authoring

The model was created in Unity and exported with the Khronos [UnityGLTF](https://github.com/KhronosGroup/UnityGLTF) exporter. The interactive behavior was built with Unity Visual Scripting and exported as a `KHR_interactivity` graph by UnityGLTF.

## Credits

Donated by Needle Tools GmbH for glTF testing.
