**English** · [Deutsch](https://github.com/mryx007/FrankyRenderer/wiki/DE-Color-Adjustment)

[Home](https://github.com/mryx007/FrankyRenderer/wiki/Home) · [Using the menu](https://github.com/mryx007/FrankyRenderer/wiki/Using-the-menu) · [Sources](https://github.com/mryx007/FrankyRenderer/wiki/Sources)

Brightness, contrast, saturation, gamma and white balance.

**Current menu location:** Color > Picture Controls.

**On this page**

- [Picture Controls](#color-adjustment-picture-controls)

---

These are manual picture adjustments, not automatic calibration. Neutral defaults preserve the starting balance. Check the selected display profile before changing an image to compensate for another screen.

<a id="color-adjustment-picture-controls"></a>

## Picture Controls

<details>
<summary>Sources and implementation references</summary>

**Implementation sources:** [menu model](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/UI/Direct2DSettingsModel.h), [renderer backend](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Renderer/Backend.cpp). **Further reading:** [libplacebo options](https://libplacebo.org/options/).

</details>

<a id="color-adjustment-picture-controls-enable-color-adjustment"></a>

### Enable Color Adjustment

**Default:** On. **Type:** On/Off switch.

Enables the renderer’s basic picture adjustments in this group. Brightness 0, Contrast/Saturation/Gamma 1, Hue 0 and Temperature 6500 K are the neutral starting values. The switch can be on while all controls remain neutral.

**Example:** If you have experimented with several picture controls, temporarily turn this switch off to compare the untreated basic picture adjustments without resetting every value.

**Keep in mind:** These are renderer controls, separate from the TV’s picture menu and separate from the HDR Shadows/Midtones/Highlights controls.

<a id="color-adjustment-picture-controls-brightness"></a>

### Brightness

**Default:** 0. **Editable range:** -1–1. **Type:** decimal value.

Adds an offset to the picture’s signal values. This shifts dark and bright parts together; it is not a physical monitor-backlight control and not the same as HDR target brightness. Large changes can lift blacks or crush/clamp useful values.

**Example:** Compare 0 with a small positive value such as 0.02 on a dark scene. If black bars or shadows become gray, the offset is altering the black level.

**Keep in mind:** Fix an RGB range mismatch before using Brightness to compensate for it.

<a id="color-adjustment-picture-controls-contrast"></a>

### Contrast

**Default:** 1. **Editable range:** 0–100. **Type:** decimal value.

Changes the separation of picture values. One is neutral; values above one increase contrast, while values below one flatten it. Large increases can lose distinctions near dark or bright extremes.

**Example:** Compare 1 with 1.05 while watching both a dark jacket and a bright window. Keep the change only if useful detail is still visible at both ends.

**Keep in mind:** The maximum allowed value is not a sensible target. This is separate from HDR local Contrast Recovery.

<a id="color-adjustment-picture-controls-saturation"></a>

### Saturation

**Default:** 1. **Editable range:** 0–100. **Type:** decimal value.

Scales color intensity. One preserves the source’s saturation, zero removes color, and larger values make colors more intense. Excessive saturation can make skin, grass and bright clothing look unnatural.

**Example:** Compare 1 with 0 on a colorful scene to understand the effect; then return to 1. If experimenting, make much smaller changes such as 1.05.

**Keep in mind:** This does not calibrate the display gamut. A wrong ICC/LUT/profile should be corrected at its source.

<a id="color-adjustment-picture-controls-gamma"></a>

### Gamma

**Default:** 1. **Editable range:** 0–100. **Type:** decimal value.

Changes the tonal response between black and white, primarily altering how intermediate shades are distributed. One is neutral. It does not change the source transfer metadata or physically recalibrate the monitor.

**Example:** Compare a small adjustment around 1 while checking a dark face and a gray gradient. Return to 1 if the result merely hides a level/range problem.

**Keep in mind:** Do not confuse this user control with Colorimetric Gamma in the gamut-mapping constants or with the Gamma tone-mapping algorithm.

<a id="color-adjustment-picture-controls-hue-degrees"></a>

### Hue (degrees)

**Default:** 0. **Editable range:** -180–180. **Type:** decimal value.

Rotates the color hue relationship. Zero preserves the original colors. A small shift changes which tint a color takes on; it does not simply increase or decrease color intensity.

**Example:** On a test image with skin and primary colors, compare 0 with 5 degrees, then reset it. Notice that red can become a different tint even when its brightness is similar.

**Keep in mind:** The menu displays degrees; the renderer converts the value internally. This is rarely needed for correctly decoded digital video.

<a id="color-adjustment-picture-controls-temperature-k"></a>

### Temperature (K)

**Default:** 6500. **Editable range:** 2500–6500. **Type:** decimal value.

Moves the renderer’s white balance from warmer toward the unchanged reference. In this menu 6500 K preserves the original image; lower values apply a warmer appearance. The allowed range ends at 6500 K.

**Example:** Compare 6500 K with 5500 K on a neutral white shirt or gray card. The lower setting makes the image warmer.

**Keep in mind:** This is a video adjustment, not a measurement of your screen’s actual white point. A measured ICC profile is a different type of correction.


---

[← Black Bars / Zoom](https://github.com/mryx007/FrankyRenderer/wiki/Black-Bars-and-Zoom) · [HDR & Color Mapping →](https://github.com/mryx007/FrankyRenderer/wiki/HDR-and-Color-Mapping)
