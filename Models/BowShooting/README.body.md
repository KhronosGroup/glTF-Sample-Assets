## Screenshot

![screenshot](screenshot/screenshot_Large.jpg)<br/>
_Screenshot of the BowShooting model._

## Description

An interactive archery range that works entirely inside the glTF file, using [`KHR_interactivity`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_interactivity). No scripting or application code is needed: the game logic is a behavior graph stored in the asset, so any viewer that supports the extensions can run it.

The scene has one push button whose label shows what it does:

* **LOCK AIM** stops the swinging bow at the current angle.
* **SHOOT!** releases the arrow at the current power.
* **WAIT...** is shown while the arrow flies.

Hit the target to get **HIT!**, or the gold center for **BULLSEYE!**. A miss is reported as well. The bow reloads by itself afterwards. A Needle flag waves in the wind.

## Extensions

* [`KHR_interactivity`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_interactivity) contains the game logic.
* [`KHR_node_selectability`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_node_selectability) marks the button as selectable, and the behavior graph enables or disables the selectability of the button caps at runtime, depending on the state of the game.
* [`KHR_node_visibility`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_node_visibility) lets the behavior graph show and hide parts of the scene at runtime, for example the result pop-ups and the button labels.
* [`KHR_animation_pointer`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_animation_pointer) is used by the waving flag animation, which animates morph target weights.
* [`KHR_lights_punctual`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_lights_punctual) provides the lighting of the scene.

## Authoring

The model was created in Unity and exported with the Khronos [UnityGLTF](https://github.com/KhronosGroup/UnityGLTF) exporter. The interactive behavior was built with Unity Visual Scripting and exported as a `KHR_interactivity` graph by UnityGLTF.

## Credits

Donated by Needle Tools GmbH for glTF testing.

The Needle logo on the flag is a trademark of Needle Tools GmbH. See the [license for the logo](../../LICENSES/LicenseRef-LegalMark-NeedleTools.txt).
