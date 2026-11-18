**English** · [Deutsch](https://github.com/mryx007/FrankyRenderer/wiki/DE-Color-Management)

[Home](https://github.com/mryx007/FrankyRenderer/wiki/Home) · [Using the menu](https://github.com/mryx007/FrankyRenderer/wiki/Using-the-menu) · [Sources](https://github.com/mryx007/FrankyRenderer/wiki/Sources)

ICC profiles and 3D LUTs.

**Current menu location:** Color > Calibration.

**On this page**

- [ICC Profile](#color-management-icc-profile)
- [3D LUT](#color-management-3d-lut)
- [Display](#color-management-display)

---

Use files made for the actual display mode and signal chain. This backend applies the ICC/calibration-LUT path to SDR output, including HDR-to-SDR; HDR passthrough bypasses it. A profile or LUT from a different setup can make an otherwise correct picture wrong.

<a id="color-management-icc-profile"></a>

## ICC Profile

<details>
<summary>Sources and implementation references</summary>

**Implementation sources:** [profile/LUT implementation](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Renderer/ColorManagement.cpp). **Further reading:** [Microsoft: rendering intents](https://learn.microsoft.com/en-us/windows/win32/wcs/rendering-intents).

</details>

<a id="color-management-icc-profile-icc-profile-file"></a>

### ICC Profile File

**Default:** Action; no persistent numerical value. 

Selects an ICC/ICM profile describing the actual display/color space you want to render to. The profile is a description of color behavior, not an enhancement preset. This implementation accepts RGB display/color-space profiles rather than printer/CMYK profiles.

**Example:** Select the measured profile for your monitor in its current picture mode, then enable ICC correction. A profile for a different monitor or a different TV mode can make the result less accurate.

**Keep in mind:** The INI backup stores a path, not the profile’s binary contents. Keep the file available at that location or update the path after moving it.

<a id="color-management-icc-profile-enable-icc-profile"></a>

### Enable ICC Profile

**Default:** Off. **Type:** On/Off switch.

Enables correction from the selected ICC profile for the renderer’s SDR color-management path. The file must be valid before it can be applied. It does not recalibrate the monitor hardware or automatically choose a better physical picture mode.

**Example:** Use a correctly measured RGB display profile, compare this switch off/on on skin, grays and saturated patches, and keep the monitor settings matching the calibration.

**Keep in mind:** The backend bypasses this SDR color-management application for HDR output. A manual Conversion LUT can replace the normal color-conversion/ICC stage.

<a id="color-management-icc-profile-icc-rendering-intent"></a>

### ICC Rendering Intent

**Default:** Relative Colorimetric. **Type:** selection.

Chooses how the profile’s conversion handles colors near or outside the display gamut. Relative Colorimetric aims to retain in-gamut color relationships and fit out-of-gamut colors to a boundary; Perceptual uses the profile’s perceptual treatment of the overall image. The exact result depends on the profile.

**Available options:** **Relative Colorimetric**, **Perceptual**.

**Example:** Compare both intents on a scene with vivid colors and ordinary skin tones. A wide change in every color is not automatically evidence that one intent is more accurate.

**Keep in mind:** These intent names are used in ICC color management. Their implementation is separate from the similarly named libplacebo Gamut Mapping Function.

<a id="color-management-3d-lut"></a>

## 3D LUT

<details>
<summary>Sources and implementation references</summary>

**Implementation sources:** [profile/LUT implementation](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Renderer/ColorManagement.cpp). **Further reading:** [Microsoft: rendering intents](https://learn.microsoft.com/en-us/windows/win32/wcs/rendering-intents).

</details>

<a id="color-management-3d-lut-lut-file"></a>

### LUT File

**Default:** Action; no persistent numerical value. 

Selects an external three-dimensional .cube lookup table. A 3D LUT maps combinations of red, green and blue to new combinations, for calibration or an intentional look. Its expected input/output representation must match the selected LUT Type and intended output.

**Example:** For SDR calibration, select a LUT made for that exact source/target setup and monitor mode. Do not load a camera-log conversion LUT into an ordinary display-calibration slot simply because it uses the same .cube extension.

**Keep in mind:** The current loader accepts valid finite 3D tables with each dimension between 2 and 65 and rejects unsuitable data. The INI backup references the file by path; it does not embed it.

<a id="color-management-3d-lut-enable-3d-lut"></a>

### Enable 3D LUT

**Default:** Off. **Type:** On/Off switch.

Applies the selected external LUT. Its visible effect depends on LUT Type and the current output path. A neutral LUT should not dramatically change the image; a creative/look LUT may intentionally do so.

**Example:** With a known-correct SDR calibration LUT selected, compare off/on on gray steps and skin. If colors become wildly wrong, disable it and check the LUT’s expected input/output before changing general picture controls.

**Keep in mind:** The present backend applies this color-management LUT path to SDR output, including HDR-to-SDR. It is bypassed for HDR output. Avoid double-applying the same correction through both ICC and a LUT that already contains it.

<a id="color-management-3d-lut-lut-type"></a>

### LUT Type

**Default:** Default (SDR Calibration). **Type:** selection.

Determines where and in which RGB representation a manually typed LUT is applied. Default (SDR Calibration) keeps FrankyRenderer’s normal output-calibration slot. Manual types use libplacebo’s color-mapping LUT stage: Native uses nonlinear/gamma-light RGB; Normalized uses linear-light RGB with the library’s HDR normalization; Conversion replaces the image-to-target color conversion, including tone mapping and ICC. Unknown asks the library to infer a type where possible, falling back to Native.

**Available options:** **Default (SDR Calibration)**, **Unknown**, **Native**, **Normalized**, **Conversion**.

**Example:** For a standard SDR display calibration LUT, begin with Default. Only select Normalized if the LUT author explicitly says the table expects linear-light values; select Conversion only when the table was built to perform the complete relevant conversion.

**Keep in mind:** Choosing a different type cannot repair a LUT built for the wrong color spaces. The manual Conversion choice can bypass controls elsewhere because the LUT itself takes responsibility for that conversion.



<a id="color-management-3d-lut-lut-from-video-folder"></a>

### LUT from Video Folder

**Default** Off. With **Enable 3D LUT** on, FrankyRenderer first checks for a .cube file with the same base name as the video. If there is no match, it uses a .cube file only when exactly one exists in the video folder. Otherwise it uses the configured LUT File.

For Movie.mkv, Movie.cube takes precedence over other LUTs in the same folder. Set **LUT Type** for the intended role of the selected LUT.

<a id="color-management-display"></a>

## Display

<a id="color-management-display-display-gamut"></a>

### Display Gamut

**Default:** BT.709. **Type:** selection.

Describes the display's gamut for renderer colour conversion. Supported choices include standard video gamuts, BT.2020 and P3 variants. Mapping into the correct display gamut can prevent SDR colours from appearing oversaturated on a wide-gamut display.

**Available options:** **BT.709**, **SMPTE C**, **EBU / PAL**, **BT.2020**, **DCI-P3 (DCI white)**, **P3-D65 (Display P3)**.

**Example:** Use the gamut your display mode actually targets. A P3-capable panel in an sRGB/BT.709 emulation mode should not automatically be described as native P3.

**Keep in mind:** Avoid guessing from the panel specification. This is display calibration, not a saturation enhancer.



<a id="color-management-display-display-gamma"></a>

### Display Gamma

**Default:** Auto. **Type:** selection.

Describes how the display decodes the SDR signal. The menu includes Auto, gamma values from 1.80 to 2.80 and BT.1886. It is used for display calibration, including HDR-to-SDR tone mapping.

**Available options:** **Auto**, **1.80**, **1.85**, **1.90**, **1.95**, **2.00**, **2.05**, **2.10**, **2.15**, **2.20**, **2.25**, **2.30**, **2.35**, **2.40**, **2.45**, **2.50**, **2.55**, **2.60**, **2.65**, **2.70**, **2.75**, **2.80**, **BT.1886**.

**Example:** Start with Auto; for a measured SDR display mode, enter the matching gamma and compare a grayscale pattern.

**Keep in mind:** Display Gamma describes the output display. SDR Gamma Processing is the separate choice that changes SDR's intended appearance.



<a id="color-management-display-display-contrast"></a>

### Display Contrast

**Default:** 0. **Editable range:** 0–1e+06.

Supplies the display contrast ratio used by the BT.1886 calibration curve. The black level affects the shape of that curve.

**Example:** Use a measured contrast ratio when selecting BT.1886 rather than an advertising figure.

**Keep in mind:** It is not the picture Contrast adjustment and is relevant to the calibration path that uses this value.



<a id="color-management-display-sdr-gamma-processing"></a>

### SDR Gamma Processing

**Default:** Off. **Type:** selection.

Optionally gives SDR material a chosen gamma appearance on the calibrated display. Off retains the ordinary SDR processing route.

**Available options:** **Off**, **1.80**, **1.85**, **1.90**, **1.95**, **2.00**, **2.05**, **2.10**, **2.15**, **2.20**, **2.25**, **2.30**, **2.35**, **2.40**, **2.45**, **2.50**, **2.55**, **2.60**, **2.65**, **2.70**, **2.75**, **2.80**.

**Example:** Compare a familiar SDR scene with the control off and with an intentional gamma choice, while keeping Display Gamma accurate.

**Keep in mind:** Use a grayscale pattern as well as a film; changing gamma can hide near-black detail even when the picture appears more contrasty.


---

[← HDR & Color Mapping](https://github.com/mryx007/FrankyRenderer/wiki/HDR-and-Color-Mapping) · [Shaders →](https://github.com/mryx007/FrankyRenderer/wiki/Shaders)
