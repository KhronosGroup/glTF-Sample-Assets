## Screenshot

![screenshot](screenshot/screenshot.gif)

## Description

A two-second looping flipbook of 48 Gaussian-splat frames at 24 frames per second. Each frame is an ordinary static [`KHR_gaussian_splatting`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_gaussian_splatting) primitive on its own node. The frames are switched by [`KHR_node_visibility`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_node_visibility), animated through [`KHR_animation_pointer`](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_animation_pointer) with `STEP` interpolation. No other extension is involved.

This is the flipbook approach to moving splats, one complete splat set per frame, which has been discussed publicly. Bentley presented "Flipbook-style 4D Gaussian Splats in 3D Tiles 2.0" as future work at the Khronos BOF at SIGGRAPH 2026. This asset only demonstrates that the approach can be expressed with ratified glTF extensions, and gives viewers a way to test it.

Each frame shows its own index, `00` to `47`, as splat digits. A hand points at the matching tick of a 48-tick dial; tick 0, at 12 o'clock, is blue. This makes it easy to check that a viewer supports splat primitives together with animated node visibility, and that it shows the right frame at the right time.

## Structure

* The root node `GaussianSplatFlipbook` has 48 children, `frame_000` to `frame_047`.
* Each frame node instantiates its own mesh with one splat primitive: `mode` POINTS, `kernel` `"ellipse"`, `colorSpace` `"srgb_rec709_display"`. Its attributes are float32 `POSITION`, `KHR_gaussian_splatting:ROTATION`, `:SCALE`, `:OPACITY` and `:SH_DEGREE_0_COEF_0`, plus the `COLOR_0` fallback.
* The frames are independent. Each one is a complete splat set, no accessor is shared between frames, and the splat count differs from frame to frame (653 to 809).
* Initially `frame_000` has `visible: true` and every other frame node has `visible: false`.
* There is one animation, `GaussianSplatFlipbook`, with one shared sampler input of 49 key times: 0, 1/24, ..., 2 seconds.
* It has 48 `STEP` channels. Channel *i* targets `/nodes/{frame i}/extensions/KHR_node_visibility/visible`. Its unsigned-byte output is 1 at key *i* and 0 at every other key. The last frame's channel is also 1 at the final key (*t* = 2 s), so that frame stays visible when a player stops at the end. At any time *t* from 0 to 2 s exactly one frame is visible: frame min(⌊24·*t*⌋, 47).
* `KHR_node_visibility` is listed in `extensionsUsed` but not in `extensionsRequired`, so that a viewer without it shows the failure case below instead of refusing the file.
* The content is synthetic and generated procedurally.

## Test cases

When a viewer supports all three extensions, it plays the animation shown in the screenshot above: one number, the hand on the matching tick, moving clockwise. A looping player wraps from `47` to `00` every two seconds; a player that does not loop stops on `47`. A paused or seeked animation at time *t* shows frame min(⌊24·*t*⌋, 47).

When a viewer supports `KHR_gaussian_splatting` but not `KHR_node_visibility`, it draws every frame at once. The digits overlap and 48 hands form a full ring:

![NoNodeVisibility](screenshot/NoNodeVisibility.png)

When a viewer supports `KHR_node_visibility` but not `KHR_animation_pointer`, it shows only the initial state: frame `00`, without motion:

![NoAnimationPointer](screenshot/NoAnimationPointer.png)

When a viewer does not support `KHR_gaussian_splatting`, it may draw the `COLOR_0` fallback as points.

## SPZ variant

`glTF-SPZ` holds the same 48 frames, with each frame's splats stored as an SPZ file (format version 3) through the draft [`KHR_gaussian_splatting_compression_spz_2`](https://github.com/KhronosGroup/glTF/pull/2531) extension. Each primitive keeps placeholder accessors without data, and the frame's SPZ bytes sit in the extension's `bufferView`. The frames were encoded with Niantic's SPZ library (v3.0.0), declaring the glTF axes (`LUF`) in the pack options as the draft requires. The buffer is 458 KB, against 2.6 MB for the uncompressed variant. The extension is listed in `extensionsRequired`. As the extension is not ratified yet, this variant may change with it.
