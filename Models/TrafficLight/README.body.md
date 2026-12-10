## Screenshot

![screenshot](screenshot/screenshot_Large.jpg)<br/>
_Screenshot of the TrafficLight model._

## Description

Two road-works traffic lights that work entirely inside the glTF file, using [`KHR_interactivity`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_interactivity). No scripting or application code is needed. Each traffic light has a push button on its pole and a sign that explains what the button does:

- **Automatic cycle** (left): One click runs through all light phases by itself: red, yellow and green, each for one second, then all lights are off. Clicks during the cycle are ignored.
- **Step by step** (right): Every click switches to the next phase: red, yellow, green, then all lights off, and then it starts again with red.

The lights are switched on and off by changing the base color of their materials. The behavior graph is small (35 nodes) and shows two common patterns:

* **Timed sequence**: `event/onSelect` on the button starts a chain of `pointer/set` nodes on `/materials/{materialRef}/pbrMetallicRoughness/baseColorFactor`, with `flow/setDelay` nodes between the phases. A `flow/throttle` node with a duration of 3.05 seconds blocks new clicks until the cycle is finished.
* **State machine**: A counter variable is increased on every click (`variable/get`, `math/add`, `variable/set`) and kept in range with `math/clamp` and `type/intToFloat` / `type/floatToInt`. `math/eq`, `flow/branch` and `flow/sequence` nodes then decide which light is on. After the last phase the counter is set back to 0.

## Extensions

* [`KHR_interactivity`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_interactivity) contains the logic of both traffic lights.
* [`KHR_node_selectability`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_node_selectability) marks the two buttons as selectable, so a viewer knows which parts of the model react to clicks.
* [`KHR_texture_transform`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_texture_transform) is used for the textures.
* [`KHR_lights_punctual`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_lights_punctual) provides the lighting of the scene.

## Authoring

The model was created in Unity and exported with the Khronos [UnityGLTF](https://github.com/KhronosGroup/UnityGLTF) exporter. The interactive behavior was built with Unity Visual Scripting and exported as a `KHR_interactivity` graph by UnityGLTF.

## Credits

Donated by Needle Tools GmbH for glTF testing.

The Needle logo on the signs is a trademark of Needle Tools GmbH. See the [license for the logo](../../LICENSES/LicenseRef-LegalMark-NeedleTools.txt).
