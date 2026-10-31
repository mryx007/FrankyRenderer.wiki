Welcome to the **FrankyRenderer settings guide**.

Choose the same category you see on the left side of the renderer’s menu. Each setting has a plain-English explanation, its default, available options or range, and a practical example.

**New to the settings?** Start with [Using the menu](https://github.com/mryx007/FrankyRenderer/wiki/Using-the-menu) for display profiles, backups, reset buttons and basic terms.

## Settings categories

| Menu category | What you will find |
| --- | --- |
| [General](https://github.com/mryx007/FrankyRenderer/wiki/General) | Output precision, analysis and backgrounds |
| [Processing](https://github.com/mryx007/FrankyRenderer/wiki/Processing) | Debanding, sharpening, deinterlacing and dithering |
| [Scaling](https://github.com/mryx007/FrankyRenderer/wiki/Scaling) | Spatial filters, Smooth Motion, RTX VSR and custom filters |
| [Black Bars / Zoom](https://github.com/mryx007/FrankyRenderer/wiki/Black-Bars-and-Zoom) | Bar detection, cropping and zoom |
| [Color Adjustment](https://github.com/mryx007/FrankyRenderer/wiki/Color-Adjustment) | Brightness, contrast, saturation, gamma and white balance |
| [HDR & Color Mapping](https://github.com/mryx007/FrankyRenderer/wiki/HDR-and-Color-Mapping) | HDR output, tone mapping, peak detection and gamut mapping |
| [Color Management](https://github.com/mryx007/FrankyRenderer/wiki/Color-Management) | ICC profiles and 3D LUTs |
| [Shaders](https://github.com/mryx007/FrankyRenderer/wiki/Shaders) | The bundled shader chain and every exposed parameter |

## How to use this guide

- Start from the defaults and change one setting at a time.
- Compare the same short scene before and after, both paused and moving.
- Check the active display profile. Settings for another screen do not necessarily apply to the video’s current output.
- Use **Ctrl+J** to check the processing path and timing. The statistics do not replace a calibrated picture measurement.

Advanced settings explain available controls; they are not a recommendation to enable everything. A control may have no effect when its processing path is bypassed.

## Coverage and references

This edition documents **8 categories, 52 groups and 292 controls** from the menu snapshot reviewed on **31 October 2026**. It includes conditional Custom controls and all exposed bundled shader parameters. Later builds can differ; stored display profiles can differ from the listed defaults.

[Sources and implementation references](https://github.com/mryx007/FrankyRenderer/wiki/Sources) explain the documentation’s basis. Controls without an upstream user description are marked *Implementation-based* where appropriate.

[Main project](https://github.com/mryx007/FrankyRenderer) · [Downloads](https://github.com/mryx007/FrankyRenderer/releases) · [Report a bug](https://github.com/mryx007/FrankyRenderer/issues)
