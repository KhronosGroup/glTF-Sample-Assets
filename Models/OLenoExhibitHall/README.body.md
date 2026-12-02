## Screenshot

![Interior view of the timber exhibit hall, with exposed roof trusses, a flag and display cases.](screenshot/screenshot_large.jpg)

## Description

This test model for [KHR_gaussian_splatting](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_gaussian_splatting) is an interior scan of a timber exhibit hall at O’Leno State Park in Florida. Chip Weatherman recorded the scene. Select the embedded **Hall interior** perspective camera to look across the room from the capture position.

The file contains one POINTS primitive with 200,000 Gaussian splats. Its attributes store the center, unit quaternion, linear scale, opacity and all sixteen RGB spherical-harmonic coefficients through degree three. The ellipse kernel uses display-referred sRGB. Both the self-contained binary glTF and the JSON glTF with its relative binary buffer contain identical splat data.

## Modifications

For this sample, one splat was retained from each consecutive group of 45 points in a 9,000,000-splat Splatica reconstruction. The selection favored projected area and opacity. Retained splats keep their original centers and spherical harmonics. The conversion normalizes quaternions and decodes scale and opacity for glTF. A node rotation preserves the original splat coordinate frame and places the room upright. The reduced point count softens small lettering and fine details.
