## Screenshot

![screenshot](screenshot/screenshot_Large.jpg)<br/>
_Screenshot of the WhackAMole model._

## Description

A Whack-a-Mole game that works entirely inside the glTF file, using [`KHR_interactivity`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_interactivity). No scripting or application code is needed: the game logic is a behavior graph stored in the asset, so any viewer that supports the extensions can run it.

Six moles live in a fenced garden. Each mole waits for a random time between 0.7 and 3.3 seconds, then pops up from its hill and keeps moving in an idle animation. Click or tap a mole to whack it: it plays a hit animation and hides, and after another random delay it comes back. Every time a mole appears, it is placed at a slightly different spot around its hill and its eyes are turned to a random angle, so the moles look a little different each time.

The six moles run independently of each other. The behavior graph uses these parts of the extension:

* `event/onStart` and `event/onSelect` nodes for each mole.
* `flow/setDelay` with a `math/random` duration for the waiting time.
* `animation/start` and `animation/stop` to switch between the four animations of each mole (hidden, appear, idle and whack). The idle animation is started with an infinite end time, so it loops until the mole is whacked. The end times of the other animations are read with the `/animations/[index]/extensions/KHR_interactivity/maxTime` pointer.
* `pointer/set` on `/nodes/{nodeRef}/translation` and `/nodes/{nodeRef}/rotation` to move the mole and turn its eyes.
* Variables that store the home position of each mole and whether it can be hit, and `event/send` / `event/receive` for the custom events that connect the steps.

## Extensions

* [`KHR_interactivity`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_interactivity) contains the game logic.
* [`KHR_node_selectability`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_node_selectability) marks the six moles as selectable, so a viewer knows which parts of the model react to clicks.
* [`KHR_animation_pointer`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_animation_pointer) is used by all mole animations.
* [`KHR_materials_sheen`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_materials_sheen) gives the fur of the moles a soft look.
* [`KHR_lights_punctual`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_lights_punctual) provides the lighting of the scene.

## Authoring

The model was created in Unity and exported with the Khronos [UnityGLTF](https://github.com/KhronosGroup/UnityGLTF) exporter. The interactive behavior was built with Unity Visual Scripting and exported as a `KHR_interactivity` graph by UnityGLTF.

## Credits

Donated by Needle Tools GmbH for glTF testing.

The Needle logo on the sign is a trademark of Needle Tools GmbH. See the [license for the logo](../../LICENSES/LicenseRef-LegalMark-NeedleTools.txt).
