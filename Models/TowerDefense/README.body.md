## Screenshot

![screenshot](screenshot/screenshot_Large.jpg)<br/>
_Screenshot of the TowerDefense model._

## Description

An endless tower defense game that works entirely inside the glTF file, using [`KHR_interactivity`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_interactivity). No scripting or application code is needed: the game logic is a behavior graph stored in the asset (about 9,700 nodes), so any viewer that supports the extensions can run it. It is also a performance test for interactivity implementations.

* **Build:** pick a tower card (Arrow 50, Cannon 100, Flame 80 gold), then click a free stone tile to build it.
* **Upgrade or sell:** click a tower to upgrade it (3 levels: arrows shoot faster, cannons hit harder, flames reach further) or to sell it for half of what it cost.
* **Defend:** goblin runners, Klaus the cactus and armored brutes walk from the portal to the keep. Every one that gets through costs lives. Enemies caught in the fire of a flame tower keep burning for a moment.
* **Waves:** there are short breaks between waves. SKIP starts the next wave at once and pays out the seconds left as gold. Kills and cleared waves give points.
* **HUD:** gold, lives, wave and the tower cards are part of the scene and are attached to the camera, so they stay fixed on screen. This is done with the `activeCamera` pointer of the KHR_interactivity object model, which the behavior graph reads every frame to place the HUD relative to whichever camera the viewer is currently using. This makes the sample a small demonstration of how to build a HUD with glTF interactivity.

## Extensions

* [`KHR_interactivity`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_interactivity) contains the game logic, including the HUD placement via the `activeCamera` object model pointer.
* [`KHR_node_selectability`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_node_selectability) marks tiles, towers and buttons as selectable.
* [`KHR_node_hoverability`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_node_hoverability) is used for the hover feedback on the tiles.
* [`KHR_node_visibility`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_node_visibility) lets the behavior graph show and hide parts of the scene at runtime.
* [`KHR_animation_pointer`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_animation_pointer) is used by the animations.
* [`KHR_lights_punctual`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_lights_punctual) provides the lighting of the scene.
* [`KHR_materials_unlit`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_materials_unlit) (required), [`KHR_materials_emissive_strength`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_materials_emissive_strength) and [`KHR_texture_transform`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_texture_transform) are used by materials.

## Authoring

The model was created in Unity and exported with the Khronos [UnityGLTF](https://github.com/KhronosGroup/UnityGLTF) exporter. The interactive behavior was built with Unity Visual Scripting and exported as a `KHR_interactivity` graph by UnityGLTF.

## Credits

Donated by Needle Tools GmbH for glTF testing.

The Needle logo on the flags is a trademark of Needle Tools GmbH. See the [license for the logo](../../LICENSES/LicenseRef-LegalMark-NeedleTools.txt).
