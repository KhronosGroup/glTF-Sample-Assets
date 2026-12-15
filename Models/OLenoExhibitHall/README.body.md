## Screenshot

![The 200,000-splat glTF seen from the Hall interior camera, showing exposed roof trusses, a flag and display cases.](screenshot/screenshot_large.jpg)

## Description

Chip Weatherman recorded this timber exhibit hall at O’Leno State Park in Florida. The 200,000-splat sample tests how importers read [KHR_gaussian_splatting](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_gaussian_splatting) from a self-contained GLB and a JSON glTF with an external buffer. Both variants contain identical splat data. Select the embedded **Hall interior** camera to reproduce the screenshot.

One `POINTS` primitive carries each splat’s center, unit quaternion, linear scale, opacity and all sixteen RGB spherical-harmonic coefficients through degree three. The ellipse kernel uses display-referred sRGB.

## Full-resolution scan

The [full-resolution release](https://github.com/electrotoast/glTF-Sample-Assets/releases/tag/oleno-exhibit-hall-full-v1) provides the original Splatica PLY and a self-contained glTF binary with all 9,000,000 splats. Each download is approximately 2.12 GB. To compare the full-density GLB with the catalog sample, open the downloaded GLB in a viewer that supports the extension and select **Hall interior**.

![Three renders of the flag and exhibit cases, from left to right at 200,000, 1,000,000 and 9,000,000 splats.](screenshot/density-comparison.jpg)

The left panel shows the 200,000-splat file in this repository. The center uses a one-million-splat reduction, and the right uses the full release. All three frames were rendered at 1440 × 1440 with the same Khronos glTF Sample Renderer and recorded camera 3023. The full scan resolves the exhibit signs and the stars on the flag where the compact sample loses detail. [View the full-resolution PNG](https://github.com/electrotoast/glTF-Sample-Assets/releases/download/oleno-exhibit-hall-full-v1/Hall-interior-9M.png)

## Modifications

For this sample, one splat was retained from each consecutive group of 45 points in a 9,000,000-splat Splatica reconstruction. The selection favored projected area and opacity. Retained splats keep their original centers and spherical harmonics. The conversion normalizes quaternions and decodes scale and opacity for glTF. A node rotation preserves the original splat coordinate frame and places the room upright. The reduced point count softens small lettering and fine details.
