**English** · [Deutsch](https://github.com/mryx007/FrankyRenderer/wiki/DE-HDR-and-Color-Mapping)

[Home](https://github.com/mryx007/FrankyRenderer/wiki/Home) · [Using the menu](https://github.com/mryx007/FrankyRenderer/wiki/Using-the-menu) · [Sources](https://github.com/mryx007/FrankyRenderer/wiki/Sources)

HDR output, tone mapping, peak detection and gamut mapping.

**Current menu location:** HDR.

**On this page**

- [HDR Output](#hdr-color-mapping-hdr-output)
- [HDR Peak Detection](#hdr-color-mapping-hdr-peak-detection)
- [Tone Mapping Knee](#hdr-color-mapping-tone-mapping-knee)
- [Tone Mapping Constants](#hdr-color-mapping-tone-mapping-constants)
- [Contrast Recovery](#hdr-color-mapping-contrast-recovery)
- [Gamut Mapping Constants](#hdr-color-mapping-gamut-mapping-constants)
- [Mapping LUT Quality](#hdr-color-mapping-mapping-lut-quality)
- [Mapping Visualization](#hdr-color-mapping-mapping-visualization)
- [Expansion & Metadata](#hdr-color-mapping-expansion-metadata)
- [Shadows](#hdr-color-mapping-shadows)
- [Midtones](#hdr-color-mapping-midtones)
- [Highlights](#hdr-color-mapping-highlights)
- [Tone Controls](#hdr-color-mapping-tone-controls)

---

There are two HDR output modes: pass HDR to the display or tone map HDR to SDR. Brightness compression, color-gamut conversion and Dolby Vision processing are distinct parts of the pipeline. Advanced curve controls act only when the relevant path/function uses them.

<a id="hdr-color-mapping-hdr-output"></a>

## HDR Output

<details>
<summary>Sources and implementation references</summary>

**Implementation sources:** [mapping settings](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Settings/ColorMappingSettings.h), [active output paths](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Renderer/Backend.cpp). **Further reading:** [libplacebo options](https://libplacebo.org/options/).

</details>

<a id="hdr-color-mapping-hdr-output-hdr-mode"></a>

### HDR Mode

Chooses the HDR output route. Passthrough HDR to Display preserves HDR for the display to map. Tone Map HDR to Display Peak keeps HDR output but rolls highlights into HDR Target Peak; this suits displays that need the renderer to perform the roll-off. Tone Map HDR to SDR fits the video into the SDR output range.

**Available options:** **Passthrough HDR to Display**, **Tone Map HDR to Display Peak**, **Tone Map HDR to SDR**.

**Example:** Use Tone Map HDR to SDR on an SDR monitor. For an HDR display that clips bright highlights, compare Tone Map HDR to Display Peak with the target set to its measured peak.

**Keep in mind:** Selecting an HDR output mode does not by itself enable Windows HDR. Use Switch Windows HDR if you want the renderer to manage that state. Dolby Vision decoding/reshaping is separate from native Dolby Vision signalling.

<a id="hdr-color-mapping-hdr-output-clipping-protection"></a>

<a id="hdr-color-mapping-hdr-output-sdr-target-brightness-nits"></a>

### SDR Target Brightness (nits)

Sets the nominal target/reference luminance used for SDR rendering and HDR-to-SDR mapping. A nit is one candela per square metre. This number tells the renderer what output brightness scale to aim for; it does not physically set the monitor backlight or measure your screen.

**Example:** If a display is calibrated around 120 nits for SDR viewing, compare a matching 120-nit target with the default 203 using HDR-to-SDR material. Judge highlight detail and overall balance in the actual viewing environment.

**Keep in mind:** Entering 1000 does not make an ordinary SDR panel emit 1000 nits. Display calibration, graphics output and room brightness remain separate.

<a id="hdr-color-mapping-hdr-output-tone-mapping-function"></a>

### Tone Mapping Function

Selects the curve that fits source luminance into the output range. Start with **Auto (Metadata)** in most cases.

<a id="choosing-a-tone-mapping-function"></a>

#### Which tone mapping function should I choose?

**Start with Auto (Metadata).** For HDR on an SDR display, compare it with **BT.2446A**. With HDR passthrough, the display handles tone mapping.

| Function | When to use it and what changes |
| --- | --- |
| **Auto (Metadata)** | First choice. Usually uses Spline and switches to ST 2094-40 when suitable HDR10+ metadata arrives. Check **Ctrl+J → Tone mapping** for the selected curve. |
| **Spline** | To use one curve across sources, including HDR10+. It smooths highlight transitions. **Spline Contrast** trades stronger midtones against highlight and shadow detail. |
| **BT.2390** | When clouds or reflections are too bright on an HDR screen and the rest already looks right. It rolls off bright peaks gently. |
| **BT.2446A** | For HDR→SDR. Compare with Auto if faces look too dark or bright surfaces lose detail. |
| **Reinhard** | For gradual compression. It softens peaks and can subdue midtones. |
| **Mobius** | If Reinhard changes too much of the image. It largely preserves darker values up to an adjustable knee. |
| **Hable** | For a filmic brightness curve. It can darken faces and shadows noticeably. |
| **ST 2094-40 (HDR10+)** | Uses the supplied HDR10+ curve and adapts it to the target peak. libplacebo uses a fallback when that curve is missing. |
| **ST 2094-10** | An alternative for scene comparisons. It uses scene-average brightness to shape the curve. |
| **Clip** | To see what detail is lost without a smooth roll-off. Everything above the target limit is capped at the same brightness. |
| **Gamma** | An older comparison curve. It has a more abrupt transition and can make the image look flatter. |
| **Linear** | Scales the whole range on the perceptual HDR scale (PQ). This can noticeably change midtones too. |
| **Linear Light** | For small target-peak changes. It scales luminance proportionally and can make HDR-to-SDR output very dark. |

**Quick test:** Pause on a face next to a bright window. Change only the curve. Do skin tones look natural, and can you still see detail in the window? [libplacebo tone mapping documentation](https://github.com/haasn/libplacebo/blob/29a56f9290bacc3f7c6bd899ac7a64ec4e68c8e2/docs/options.md#tone_mappingfunction)

<a id="hdr-color-mapping-hdr-output-gamut-mapping-function"></a>

### Gamut Mapping Function

Selects how colors outside the output display’s representable color range are fitted into it. This is distinct from fitting brightness. A mapping can preserve some colors exactly, compress saturation smoothly, or deliberately highlight out-of-range areas.

| Option | Meaning |
| --- | --- |
| Default (libplacebo) | Retains the library’s selected mapping behavior; it is not an instruction to disable color conversion. |
| Perceptual | Balances smooth handling of difficult colors with preservation of ordinary colors; a useful general starting point. |
| Relative Colorimetric | Preserves representable colors relative to the target white and maps colors outside the boundary. |
| Softclip | Compresses colors near the gamut boundary with a softer transition, controlled by its knee/desaturation constants. |
| Saturation | Emphasizes preservation of saturation; hue/lightness accuracy can be less suitable for natural images. |
| Desaturate | Reduces saturation to bring difficult colors into range. Strong colors may look less vivid. |
| Darken | Brings difficult colors into range by reducing brightness, potentially making vivid regions darker. |
| Clip | Clamps components at the boundary. Can produce abrupt transitions or hue changes; useful as a comparison. |
| Absolute Colorimetric | Uses absolute rather than relative white-point treatment. Primarily a controlled color-management comparison. |
| Highlight Out-of-Gamut | Diagnostic visualization of colors beyond the target gamut; intentionally changes their appearance. |
| Linear | Uses a simple linear gamut-reduction approach. It is not the Linear tone-mapping curve; gamut and brightness are different mappings. |

**Example:** Use a scene with neon lighting or saturated flowers. Compare Perceptual and Relative Colorimetric while watching for hue changes, flattened saturated regions and unnatural skin colors.

**Keep in mind:** A very saturated result is not automatically a more accurate result. A suitable target color space/profile is needed for meaningful mapping.

<a id="hdr-color-mapping-hdr-output-show-clipping"></a>

<a id="hdr-color-mapping-hdr-output-hdr-target-peak-0-auto"></a>

### HDR Target Peak (0 = Auto)

Sets the target luminance in nits for Tone Map HDR to Display Peak. Auto uses the peak reported by Windows for the display.

**Example:** Use 0 first. If the reported peak does not match a calibrated display, enter an appropriate measured value and compare a bright highlight pattern.

**Keep in mind:** This is a target for the HDR roll-off, not the brightness of the SDR desktop and not proof of the panel's measured peak.

<a id="hdr-color-mapping-hdr-output-switch-windows-hdr"></a>

### Switch Windows HDR

Optionally manages Windows HDR during playback and restores the previous state afterwards. Do Not Change leaves Windows as it is. Turn On enables HDR for relevant playback. Turn On/Off also turns HDR off for SDR playback. Fullscreen variants apply only while fullscreen. SDR using RTX Video HDR still needs Windows HDR on.

**Available options:** **Do Not Change**, **Turn On in Fullscreen**, **Turn On**, **Turn On/Off in Fullscreen**, **Turn On/Off**.

**Example:** Choose Turn On/Off in Fullscreen if films should switch the TV to HDR only during fullscreen HDR playback and return it afterwards.

**Keep in mind:** This is separate from display refresh-rate switching. The default is Do Not Change; unexpected desktop colour changes should first be checked against this setting.

<a id="hdr-color-mapping-hdr-output-rtx-video-hdr"></a>

### RTX Video HDR

Requests the NVIDIA driver's SDR-to-HDR conversion for SDR video. Windows HDR and RTX Video HDR in the NVIDIA app must be enabled. It is not needed to make an already-HDR source become HDR. It can work at native image size, independently of VSR upscaling.

**Example:** With Windows HDR enabled, play an SDR clip at native size and check Ctrl+J for driver requested (HDR). Then enlarge the window to test it together with VSR.

**Keep in mind:** VSR remains available if the HDR request or validation fails. A failure line names the operation and code; white-validation failures can also show attempts and the sampled white value. The renderer checks initialization with complete NV12/P010 pictures and distinct warm-up frame numbers.

<a id="hdr-color-mapping-hdr-output-use-dolby-vision"></a>

### Use Dolby Vision

Turn it off to play Dolby Vision Profile 7 or 8 using the compatible HDR10 or HLG base layer. Profile 5 continues to use Dolby Vision processing. The selected HDR output mode still determines the output route. Check the Dolby Vision line in Ctrl+J to see the playback path.

<a id="hdr-color-mapping-hdr-peak-detection"></a>

## HDR Peak Detection

<details>
<summary>Sources and implementation references</summary>

**Implementation sources:** [mapping settings](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Settings/ColorMappingSettings.h), [active output paths](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Renderer/Backend.cpp). **Further reading:** [libplacebo options](https://libplacebo.org/options/).

</details>

<a id="hdr-color-mapping-hdr-peak-detection-enable-peak-detection"></a>

### Enable Peak Detection

Measures brightness statistics from the video so tone mapping can respond to the actual scene rather than relying only on a single maximum for the whole title. It can help when static metadata is missing or unrepresentative.

**Example:** Compare a dark indoor scene followed by a bright outdoor scene. With peak-aware mapping, the renderer can use different brightness information for those scenes.

**Keep in mind:** Authored Dolby Vision/HDR10+ information can take priority in the renderer. Peak detection is bypassed during pure HDR passthrough.

<a id="hdr-color-mapping-hdr-peak-detection-allow-delayed-peak-detection"></a>

### Allow Delayed Peak Detection

Allows the brightness measurement to be used up to one frame later. This can reduce synchronization overhead, but the previous measurement may be wrong for the first frame after a strong scene cut.

**Example:** If profiling shows a synchronization bottleneck, compare this switch on/off using abrupt cuts between dark and bright shots. Watch for a brief flash after the cut.

**Keep in mind:** It does not deliberately delay audio or add a full frame to every playback operation. Keep the default when there is no measured performance reason to change it.

<a id="hdr-color-mapping-hdr-peak-detection-smoothing-period"></a>

### Smoothing Period

Smooths frame-to-frame changes in measured brightness so small variations do not continually change tone mapping. The library expresses its smoothing period in frames/filter terms, not seconds and not a fixed waiting delay. Zero disables this smoothing.

**Example:** Compare 20 with 40 on a shot containing flickering small highlights. The larger value reacts more gently, but can adapt more slowly unless scene-change detection intervenes.

**Keep in mind:** Do not interpret 20 as a 20-second delay. Scene Threshold Low/High separately control when a large brightness change should override smoothing.

<a id="hdr-color-mapping-hdr-peak-detection-scene-threshold-low"></a>

### Scene Threshold Low

Sets the lower boundary at which a difference between current and averaged brightness begins to disable peak-measurement smoothing. The units are percentage points in PQ encoding, not a percentage of ordinary RGB pixel values.

**Example:** Keep High at 3 and compare Low 1 with a slightly lower value during a clear dark-to-bright cut. A lower threshold can start the fast reaction sooner.

**Keep in mind:** High must not be below Low. Setting either scene threshold to zero disables this scene-change logic rather than making it infinitely sensitive.

<a id="hdr-color-mapping-hdr-peak-detection-scene-threshold-high"></a>

### Scene Threshold High

Sets the upper boundary of the smooth transition into fast scene-change response. Above this brightness difference, the normal smoothing is bypassed more fully. It works as a pair with Scene Threshold Low.

**Example:** With Low 1, compare High 3 with 4 on cuts and fades. A higher upper threshold generally requires a larger change before smoothing is fully bypassed.

**Keep in mind:** Use a gradual fade as well as a hard cut to judge the result. Invalid Low/High relationships are rejected.

<a id="hdr-color-mapping-hdr-peak-detection-percentile"></a>

### Percentile

Chooses which upper brightness percentile represents the scene peak. At 100 the brightest measured pixel is used; the library also treats 0 as maximum rather than “no peak”. Slightly below 100 can stop a tiny exceptional pixel from dominating the whole scene.

**Example:** Compare 100 with 99.995 on a shot with a small very bright reflection. Inspect that reflection as well as the face/background balance.

**Keep in mind:** Reducing it substantially can cause genuine small highlights to clip. The value is a histogram percentile, not a percentage reduction in screen brightness.

<a id="hdr-color-mapping-hdr-peak-detection-black-cutoff"></a>

### Black Cutoff

Smoothly excludes values below a very low PQ-encoded brightness threshold from the peak-analysis statistics. It helps prevent almost-black areas and encoded bars from distorting adaptation. Zero disables this cutoff.

**Example:** Use a mostly black shot with a dim object. Compare the default 1 with 0 and watch whether the mapping becomes unstable or excessively dark.

**Keep in mind:** The unit is PQ percent, not a direct nit value or the TV’s black-level setting. This affects measurement, not black-bar cropping.

<a id="hdr-color-mapping-hdr-peak-detection-show-clipping"></a>

### Show Clipping

Enables a diagnostic indication of values that fall outside the target mapping range. It helps investigate which parts of the processed image may need compression or clipping rather than trying to judge everything from a normal-looking picture.

**Example:** Turn it on briefly for a bright HDR-to-SDR scene and compare the marked areas while changing the tone curve. Turn it off before normal viewing.

**Keep in mind:** The overlay is based on renderer values and target assumptions. It is not a sensor reading of what the panel physically clips, and pure passthrough bypasses this mapping diagnostic.

<a id="hdr-color-mapping-tone-mapping-knee"></a>

## Tone Mapping Knee

The knee is the point around which the curve changes shape. Spline and the adaptive ST 2094 curves can move it from scene to scene. If you are mainly losing bright detail, start by [comparing the curves](#choosing-a-tone-mapping-function).

<details>
<summary>Sources and implementation references</summary>

**Implementation sources:** [mapping settings](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Settings/ColorMappingSettings.h), [active output paths](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Renderer/Backend.cpp). **Further reading:** [libplacebo options](https://libplacebo.org/options/).

</details>

<a id="hdr-color-mapping-tone-mapping-knee-knee-adaptation"></a>

### Knee Adaptation

Higher values adapt the brightness around the transition more strongly to the target range. Lower values keep it closer to the source. With Spline, compare a face in a dark scene and in a bright one.

<a id="hdr-color-mapping-tone-mapping-knee-knee-minimum"></a>

### Knee Minimum

Limits how far down the adaptive knee can move. Raise it if you want to keep the transition from moving deep into the shadows in dark scenes.

<a id="hdr-color-mapping-tone-mapping-knee-knee-maximum"></a>

### Knee Maximum

Limits how far up the adaptive knee can move. Lower it if you want to keep the transition from moving far into the highlights in bright scenes.

<a id="hdr-color-mapping-tone-mapping-knee-knee-default"></a>

### Knee Default

Places the knee when scene-average brightness is unavailable. A higher value moves this fallback point toward brighter tones. Keep the fallback between the minimum and maximum.

<a id="hdr-color-mapping-tone-mapping-knee-bt-2390-knee-offset"></a>

### BT.2390 Knee Offset

Works with BT.2390. Raise it to start compressing at lower brightness levels. Lower it to keep more midtones and bright tones closer to the source before the roll-off.

<a id="hdr-color-mapping-tone-mapping-constants"></a>

## Tone Mapping Constants

<details>
<summary>Sources and implementation references</summary>

**Implementation sources:** [mapping settings](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Settings/ColorMappingSettings.h), [active output paths](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Renderer/Backend.cpp). **Further reading:** [libplacebo options](https://libplacebo.org/options/).

</details>

<a id="hdr-color-mapping-tone-mapping-constants-spline-slope-tuning"></a>

### Spline Slope Tuning

Adjusts how strongly Spline changes its slope in response to scene characteristics. This changes the shape/balance of the Spline curve rather than applying a simple global brightness offset.

**Example:** With Spline active, compare 1.5 and 1.2 on two scenes with different average brightness. Inspect whether highlight compression and midtones remain natural.

**Keep in mind:** Only tune this while the actual mapping path uses Spline; Automatic selection and dynamic metadata can affect which curve is in use.

<a id="hdr-color-mapping-tone-mapping-constants-spline-slope-offset"></a>

### Spline Slope Offset

Adds a baseline contribution to the Spline slope adjustment. It works with Spline Slope Tuning and the scene statistics, so its visual effect is context-dependent.

**Example:** Keep Slope Tuning fixed and compare Offset 0.2 with 0.25, looking at the same face and bright object.

**Keep in mind:** Change one spline constant at a time. There is no meaningful universal interpretation such as “20% brighter”.

<a id="hdr-color-mapping-tone-mapping-constants-spline-contrast"></a>

### Spline Contrast

Controls Spline’s contrast around the knee. Higher values make the curve steeper and closer to clipping, preserving more midtone contrast at the expense of shadow/highlight detail; lower values make compression gentler.

**Example:** Compare 0.5 with 0.7. If clouds lose subtle structure while faces look punchier, you are seeing the trade-off.

**Keep in mind:** It affects Spline only. Values above 1 can increase contrast beyond the input relationship rather than merely preserving it.

<a id="hdr-color-mapping-tone-mapping-constants-reinhard-contrast"></a>

### Reinhard Contrast

Controls Reinhard’s local contrast coefficient around the display peak. It changes how this particular curve distributes brightness, rather than changing the general Contrast control.

**Example:** Select Reinhard, compare 0.5 with 0.6, and inspect bright textures and normal white objects together.

**Keep in mind:** The validator accepts values strictly between 0 and 1. The range endpoints are not necessarily valid final values.

<a id="hdr-color-mapping-tone-mapping-constants-mobius-gamma-knee"></a>

### Mobius / Gamma Knee

Sets the transition point for the Mobius/Gamma tone-mapping family. It determines where the curve changes behavior toward fitting the brighter range.

**Example:** Select Mobius first and compare 0.3 with 0.4 using a shot containing both ordinary white objects and specular reflections.

**Keep in mind:** Used only by compatible curves; the accepted value is strictly between 0 and 1. It is distinct from the adaptive PQ knee controls above.

<a id="hdr-color-mapping-tone-mapping-constants-linear-exposure"></a>

### Linear Exposure

Sets a gain multiplier for Linear and Linear Light tone mapping. One is unchanged for that multiplier; two doubles it. Unlike the HDR zone Exposure controls, this value is a multiplier, not a number of stops.

**Example:** Select Linear Light and compare 1 with 0.9 on a bright scene. Check whether reduced brightness also changes the useful highlight range.

**Keep in mind:** It does not apply in every tone-mapping function. Do not copy a stop value from the Shadows/Midtones/Highlights sections into this field.

<a id="hdr-color-mapping-contrast-recovery"></a>

## Contrast Recovery

<details>
<summary>Sources and implementation references</summary>

**Implementation sources:** [mapping settings](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Settings/ColorMappingSettings.h), [active output paths](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Renderer/Backend.cpp). **Further reading:** [libplacebo options](https://libplacebo.org/options/).

</details>

<a id="hdr-color-mapping-contrast-recovery-contrast-recovery"></a>

### Contrast Recovery

Reintroduces local contrast that can be reduced by tone mapping. Instead of simply steepening the entire image, it attempts to retain more local separation. Zero disables recovery; strong values can produce an exaggerated or halo-like appearance.

**Example:** Compare 0 with 0.2 on textured clouds or a bright textured wall after tone mapping. Look for useful texture without glowing outlines.

**Keep in mind:** This is not source-detail reconstruction and not the same as sharpening. Pure HDR passthrough disables this tone-mapping recovery stage.

<a id="hdr-color-mapping-contrast-recovery-contrast-smoothness"></a>

### Contrast Smoothness

Sets the spatial scale used by Contrast Recovery. It changes which size of local brightness structure participates in the recovery process. With Contrast Recovery at 0, this setting has no recovery effect.

**Example:** First set a small nonzero Recovery amount, then compare Smoothness 3.5 with 5 on the same textured highlight.

**Keep in mind:** Judge at normal output size. Treat it as a scale parameter rather than a direct strength percentage.

<a id="hdr-color-mapping-gamut-mapping-constants"></a>

## Gamut Mapping Constants

<details>
<summary>Sources and implementation references</summary>

**Implementation sources:** [mapping settings](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Settings/ColorMappingSettings.h), [active output paths](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Renderer/Backend.cpp). **Further reading:** [libplacebo options](https://libplacebo.org/options/).

</details>

<a id="hdr-color-mapping-gamut-mapping-constants-perceptual-deadzone"></a>

### Perceptual Deadzone

Defines a chromaticity protection region for perceptual gamut mapping. It helps keep colors that do not need strong remapping from being changed unnecessarily, while more extreme colors can still be compressed.

**Example:** With Perceptual selected, compare 0.3 and 0.4 on skin alongside highly saturated neon light. Check whether ordinary colors remain stable.

**Keep in mind:** This is a color-gamut parameter, not a dark-area threshold. It does not affect every gamut mapper.

<a id="hdr-color-mapping-gamut-mapping-constants-perceptual-strength"></a>

### Perceptual Strength

Controls the perceptual saturation-mapping component. It changes the balance of the perceptual gamut-compression behavior rather than directly scaling every color’s saturation.

**Example:** With Perceptual active, compare 0.8 and 0.6 on saturated red clothing and skin in the same frame.

**Keep in mind:** Do not use it interchangeably with the basic Saturation control. The visible result depends on how much of the source lies outside the target gamut.

<a id="hdr-color-mapping-gamut-mapping-constants-colorimetric-gamma"></a>

### Colorimetric Gamma

Adjusts the intensity/chroma relationship used for colorimetric clipping. It is an expert gamut-boundary-shape parameter, not the display’s EOTF or the Color Adjustment Gamma control.

**Example:** When investigating Relative Colorimetric mapping, compare the default with a small change while watching very saturated highlights.

**Keep in mind:** Keep the default unless you are evaluating gamut-boundary behavior with suitable material or a test pattern.

<a id="hdr-color-mapping-gamut-mapping-constants-softclip-knee"></a>

### Softclip Knee

Defines where compatible soft-clipping/perceptual gamut compression starts. It governs the transition near the gamut boundary, not the luminance tone-mapping knee.

**Example:** Select Softclip and compare 0.7 with 0.8 on bright saturated flowers. Look for a gentle transition rather than abrupt regions of identical color.

**Keep in mind:** The effect depends on how close colors are to the target gamut boundary. It is not measured in nits.

<a id="hdr-color-mapping-gamut-mapping-constants-softclip-desaturation"></a>

### Softclip Desaturation

Controls how much saturation is reduced near the gamut boundary by the Softclip mapper. It can trade a more muted extreme color for a smoother fit into the available output range.

**Example:** With Softclip selected, compare 0.35 and 0.5 on saturated red highlights. Check whether color separation improves without washing out ordinary colors.

**Keep in mind:** This is specific to Softclip and is not a general saturation adjustment for every mapper.

<a id="hdr-color-mapping-mapping-lut-quality"></a>

## Mapping LUT Quality

<details>
<summary>Sources and implementation references</summary>

**Implementation sources:** [mapping settings](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Settings/ColorMappingSettings.h), [active output paths](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Renderer/Backend.cpp). **Further reading:** [libplacebo options](https://libplacebo.org/options/).

</details>

<a id="hdr-color-mapping-mapping-lut-quality-gamut-lut-intensity-size"></a>

### Gamut LUT Intensity Size

Sets the resolution of the internal gamut-mapping lookup table along its brightness/intensity axis. More samples can approximate a complex mapping more finely, but increase table size, setup cost and memory. Zero delegates the size to the library.

**Example:** Leave the default while setting up normal playback. If you can reproduce a mapping-gradient artifact, compare a moderate increase in this one axis and check whether the artifact actually changes.

**Keep in mind:** These are internal computational tables, not the external .cube file in Color Management. Increasing all three dimensions can multiply memory requirements very quickly.

<a id="hdr-color-mapping-mapping-lut-quality-gamut-lut-chroma-size"></a>

### Gamut LUT Chroma Size

Sets the resolution of the internal gamut-mapping lookup table along its color intensity/chroma axis. More samples can approximate a complex mapping more finely, but increase table size, setup cost and memory. Zero delegates the size to the library.

**Example:** Leave the default while setting up normal playback. If you can reproduce a mapping-gradient artifact, compare a moderate increase in this one axis and check whether the artifact actually changes.

**Keep in mind:** These are internal computational tables, not the external .cube file in Color Management. Increasing all three dimensions can multiply memory requirements very quickly.

<a id="hdr-color-mapping-mapping-lut-quality-gamut-lut-hue-size"></a>

### Gamut LUT Hue Size

Sets the resolution of the internal gamut-mapping lookup table along its hue/color angle axis. More samples can approximate a complex mapping more finely, but increase table size, setup cost and memory. Zero delegates the size to the library.

**Example:** Leave the default while setting up normal playback. If you can reproduce a mapping-gradient artifact, compare a moderate increase in this one axis and check whether the artifact actually changes.

**Keep in mind:** These are internal computational tables, not the external .cube file in Color Management. Increasing all three dimensions can multiply memory requirements very quickly.

<a id="hdr-color-mapping-mapping-lut-quality-tricubic-gamut-interpolation"></a>

### Tricubic Gamut Interpolation

Uses a higher-order interpolation method between internal gamut-LUT samples. It can improve the smoothness of the table approximation but costs additional GPU work.

**Example:** Compare Off and On on a smooth saturated gradient only after the output profile and gamut mapping are correct. Check render time as well as the gradient.

**Keep in mind:** A higher-quality interpolation method does not correct an incorrect target color space or a bad external calibration LUT.

<a id="hdr-color-mapping-mapping-lut-quality-tone-mapping-lut-size"></a>

### Tone Mapping LUT Size

Sets the number of samples in the internal one-dimensional tone-curve lookup table. A larger table can represent a curve more finely, but can increase setup work. Zero lets the library choose.

**Example:** If a tone curve shows an apparent step in a controlled gradient, compare the default 256 with 512 while keeping dithering and output bit depth fixed.

**Keep in mind:** A larger LUT cannot restore detail clipped in the source or eliminate panel banding. Some curves can be evaluated directly rather than through a LUT.

<a id="hdr-color-mapping-mapping-visualization"></a>

## Mapping Visualization

<details>
<summary>Sources and implementation references</summary>

**Implementation sources:** [mapping settings](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Settings/ColorMappingSettings.h), [active output paths](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Renderer/Backend.cpp). **Further reading:** [libplacebo options](https://libplacebo.org/options/).

</details>

<a id="hdr-color-mapping-mapping-visualization-force-tone-mapping-lut"></a>

### Force Tone Mapping LUT

Forces use of an internal lookup table even for tone curves that could otherwise be evaluated directly. This is mainly useful when comparing implementations or investigating LUT precision.

**Example:** For a supported curve, compare the result with this switch off/on while keeping Tone Mapping LUT Size fixed. A normal movie should not need this switch for a correct picture.

**Keep in mind:** This does not load an external .cube file and does not enable the color-management LUT.

<a id="hdr-color-mapping-mapping-visualization-visualize-mapping-lut"></a>

### Visualize Mapping LUT

Draws libplacebo’s technical mapping visualization over the picture. It is intended to inspect mapping geometry, not to show a simple good/bad rating for the movie. It is separate from General → Image Analysis.

**Example:** Enable it briefly while comparing two gamut mappers and observe how the visualization changes; then turn it off for playback.

**Keep in mind:** The graphic is an aid for color-mapping development. Its presence, shape or color alone is not evidence that the renderer is broken.

<a id="hdr-color-mapping-mapping-visualization-visualization-left"></a>

### Visualization Left

Sets the left edge of the mapping-visualization rectangle in normalized output coordinates. Zero is the corresponding start of the screen dimension and one its far end. It moves/resizes the diagnostic overlay, not the movie framing.

**Example:** To put a smaller visualization in the upper-left area, use Left 0.05, Top 0.05, Right 0.45 and Bottom 0.45. This field supplies the left value (0.05) in that example.

**Keep in mind:** Left must be smaller than Right, and Top smaller than Bottom. All edges must remain within 0–1; these controls matter only when the mapping visualization is enabled.

<a id="hdr-color-mapping-mapping-visualization-visualization-top"></a>

### Visualization Top

Sets the top edge of the mapping-visualization rectangle in normalized output coordinates. Zero is the corresponding start of the screen dimension and one its far end. It moves/resizes the diagnostic overlay, not the movie framing.

**Example:** To put a smaller visualization in the upper-left area, use Left 0.05, Top 0.05, Right 0.45 and Bottom 0.45. This field supplies the top value (0.05) in that example.

**Keep in mind:** Left must be smaller than Right, and Top smaller than Bottom. All edges must remain within 0–1; these controls matter only when the mapping visualization is enabled.

<a id="hdr-color-mapping-mapping-visualization-visualization-right"></a>

### Visualization Right

Sets the right edge of the mapping-visualization rectangle in normalized output coordinates. Zero is the corresponding start of the screen dimension and one its far end. It moves/resizes the diagnostic overlay, not the movie framing.

**Example:** To put a smaller visualization in the upper-left area, use Left 0.05, Top 0.05, Right 0.45 and Bottom 0.45. This field supplies the right value (0.45) in that example.

**Keep in mind:** Left must be smaller than Right, and Top smaller than Bottom. All edges must remain within 0–1; these controls matter only when the mapping visualization is enabled.

<a id="hdr-color-mapping-mapping-visualization-visualization-bottom"></a>

### Visualization Bottom

Sets the bottom edge of the mapping-visualization rectangle in normalized output coordinates. Zero is the corresponding start of the screen dimension and one its far end. It moves/resizes the diagnostic overlay, not the movie framing.

**Example:** To put a smaller visualization in the upper-left area, use Left 0.05, Top 0.05, Right 0.45 and Bottom 0.45. This field supplies the bottom value (0.45) in that example.

**Keep in mind:** Left must be smaller than Right, and Top smaller than Bottom. All edges must remain within 0–1; these controls matter only when the mapping visualization is enabled.

<a id="hdr-color-mapping-mapping-visualization-visualization-hue-radians"></a>

### Visualization Hue (radians)

Chooses the hue slice shown by the gamut visualization. Radians measure angle; π radians corresponds to 180 degrees. This examines a different part of the color mapping rather than changing the film’s hue.

**Example:** With the visualization enabled, compare 0 and about 1.57 radians (90 degrees). The diagnostic color slice changes while the underlying picture settings remain the same.

**Keep in mind:** Allowed magnitude is at most π. This is not Color Adjustment → Hue (degrees).

<a id="hdr-color-mapping-mapping-visualization-visualization-rotation-radians"></a>

### Visualization Rotation (radians)

Rotates the diagnostic mapping view within its allowed angular range. It changes how you inspect the visualization, not the orientation of the video frame.

**Example:** Compare 0 with about 0.785 radians (45 degrees) while Visualize Mapping LUT is enabled.

**Keep in mind:** The supported range is 0 to approximately π/2. Keep the visualization off for normal movie viewing.

<a id="hdr-color-mapping-expansion-metadata"></a>

## Expansion & Metadata

<details>
<summary>Sources and implementation references</summary>

**Implementation sources:** [mapping settings](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Settings/ColorMappingSettings.h), [active output paths](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Renderer/Backend.cpp). **Further reading:** [libplacebo options](https://libplacebo.org/options/).

</details>

<a id="hdr-color-mapping-expansion-metadata-inverse-tone-mapping"></a>

### Inverse Tone Mapping

Exposes libplacebo’s permission for a supporting curve to expand a lower brightness range into a higher one. It is not a separate SDR-to-HDR output mode in this renderer. The normal Tone Map HDR to SDR path targets SDR, while the pure HDR passthrough path disables inverse tone mapping.

**Example:** Leave it off for normal viewing. If you switch it on and see no difference in the two ordinary HDR modes, that alone is not a fault: the active output path and curve decide whether the flag can be used.

**Keep in mind:** This does not enable Windows HDR, recover an HDR master, or promise RTX Video HDR functionality.

<a id="hdr-color-mapping-expansion-metadata-gamut-expansion"></a>

### Gamut Expansion

Allows supported mapping to expand colors into a wider output gamut. It can make a narrower-gamut source use more of the display’s color range, but the additional saturation is a rendering choice rather than newly recovered source color.

**Example:** On a wide-gamut target, compare a normal SDR scene with this off/on and inspect skin as well as vivid signs.

**Keep in mind:** Leave it off when preserving the source’s intended gamut is the objective. Not every gamut function supports meaningful expansion.

<a id="hdr-color-mapping-expansion-metadata-tone-mapping-metadata"></a>

### Tone Mapping Metadata

Controls which available metadata/statistics are used for tone mapping. Auto keeps renderer selection; None suppresses that metadata source; HDR10 selects static mastering/content-light information; HDR10+ selects available dynamic information; CIE Y uses applicable luminance statistics.

| Option | Meaning |
| --- | --- |
| Auto (Metadata) | Allows the renderer/library to choose among the information actually supplied. |
| None | Ignores these metadata sources for the tone-mapping selection; it does not remove the video’s HDR encoding. |
| HDR10 | Requests the static HDR metadata route when available. |
| HDR10+ | Requests the dynamic HDR10+ metadata route when available; the selector cannot manufacture missing metadata. |
| CIE Y | Uses luminance-based scene information in the supported metadata path. This is a processing metadata choice, not a display color space. |

**Example:** Keep Auto for ordinary mixed playback. If debugging a suspected metadata problem, compare an explicit source and check Ctrl+J, then return to Auto.

**Keep in mind:** Selecting HDR10+ does not invent missing dynamic metadata. Auto in this dropdown is metadata selection; it is not an additional HDR output mode. Explicit overrides can bypass the renderer’s normal Dolby Vision/HDR10+ preference.

<a id="hdr-color-mapping-shadows"></a>

## Shadows

<details>
<summary>Sources and implementation references</summary>

**Implementation sources:** [mapping settings](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Settings/ColorMappingSettings.h), [active output paths](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Renderer/Backend.cpp). **Further reading:** [libplacebo options](https://libplacebo.org/options/).

</details>

<a id="hdr-color-mapping-shadows-exposure"></a>

### Exposure

Changes exposure primarily in dark image regions, using smoothly overlapping HDR luminance masks. The number is in stops: +1 doubles that zone’s light contribution; −1 halves it. Zero is neutral. The masks are computed from source luminance, not hard rectangular areas.

**Example:** In an HDR shot, compare 0 with +0.25 for shadows and watch the targeted region. Use −0.25 for a small darkening experiment.

**Keep in mind:** These are HDR tonal adjustments and are bypassed for ordinary SDR sources. They are not the same as Linear Exposure’s multiplier or the basic Brightness offset.

<a id="hdr-color-mapping-shadows-contrast"></a>

### Contrast

Changes contrast mainly within dark image regions. Zero is neutral in this HDR-zone control. Positive and negative changes affect the relationship around the zone’s luminance pivot, with smooth overlap into adjacent zones.

**Example:** Compare 0 with +0.1 in shadows on an HDR scene, then inspect the transition into neighboring tones for an unnatural boundary or exaggerated texture.

**Keep in mind:** Here the neutral value is 0; the basic Color Adjustment Contrast uses 1. Strong tonal adjustments can change the artistic appearance even without obvious clipping.

<a id="hdr-color-mapping-shadows-saturation"></a>

### Saturation

Changes color intensity primarily in dark image regions. Zero is neutral; a positive value intensifies color and a negative value moves it toward gray. The luminance masks make it a zonal adjustment rather than a single global saturation multiplier.

**Example:** Compare 0 with −0.1 in shadows if that area looks too colorful, then reset and judge whether the original was actually preferable.

**Keep in mind:** For ordinary SDR sources these HDR-zone controls do not run. They also do not replace gamut mapping or display calibration.

<a id="hdr-color-mapping-midtones"></a>

## Midtones

<details>
<summary>Sources and implementation references</summary>

**Implementation sources:** [mapping settings](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Settings/ColorMappingSettings.h), [active output paths](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Renderer/Backend.cpp). **Further reading:** [libplacebo options](https://libplacebo.org/options/).

</details>

<a id="hdr-color-mapping-midtones-exposure"></a>

### Exposure

Changes exposure primarily in middle-brightness regions such as many faces, using smoothly overlapping HDR luminance masks. The number is in stops: +1 doubles that zone’s light contribution; −1 halves it. Zero is neutral. The masks are computed from source luminance, not hard rectangular areas.

**Example:** In an HDR shot, compare 0 with +0.25 for midtones and watch the targeted region. Use −0.25 for a small darkening experiment.

**Keep in mind:** These are HDR tonal adjustments and are bypassed for ordinary SDR sources. They are not the same as Linear Exposure’s multiplier or the basic Brightness offset.

<a id="hdr-color-mapping-midtones-contrast"></a>

### Contrast

Changes contrast mainly within middle-brightness regions such as many faces. Zero is neutral in this HDR-zone control. Positive and negative changes affect the relationship around the zone’s luminance pivot, with smooth overlap into adjacent zones.

**Example:** Compare 0 with +0.1 in midtones on an HDR scene, then inspect the transition into neighboring tones for an unnatural boundary or exaggerated texture.

**Keep in mind:** Here the neutral value is 0; the basic Color Adjustment Contrast uses 1. Strong tonal adjustments can change the artistic appearance even without obvious clipping.

<a id="hdr-color-mapping-midtones-saturation"></a>

### Saturation

Changes color intensity primarily in middle-brightness regions such as many faces. Zero is neutral; a positive value intensifies color and a negative value moves it toward gray. The luminance masks make it a zonal adjustment rather than a single global saturation multiplier.

**Example:** Compare 0 with −0.1 in midtones if that area looks too colorful, then reset and judge whether the original was actually preferable.

**Keep in mind:** For ordinary SDR sources these HDR-zone controls do not run. They also do not replace gamut mapping or display calibration.

<a id="hdr-color-mapping-highlights"></a>

## Highlights

<details>
<summary>Sources and implementation references</summary>

**Implementation sources:** [mapping settings](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Settings/ColorMappingSettings.h), [active output paths](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Renderer/Backend.cpp). **Further reading:** [libplacebo options](https://libplacebo.org/options/).

</details>

<a id="hdr-color-mapping-highlights-exposure"></a>

### Exposure

Changes exposure primarily in bright regions such as windows and reflections, using smoothly overlapping HDR luminance masks. The number is in stops: +1 doubles that zone’s light contribution; −1 halves it. Zero is neutral. The masks are computed from source luminance, not hard rectangular areas.

**Example:** In an HDR shot, compare 0 with +0.25 for highlights and watch the targeted region. Use −0.25 for a small darkening experiment.

**Keep in mind:** These are HDR tonal adjustments and are bypassed for ordinary SDR sources. They are not the same as Linear Exposure’s multiplier or the basic Brightness offset.

<a id="hdr-color-mapping-highlights-contrast"></a>

### Contrast

Changes contrast mainly within bright regions such as windows and reflections. Zero is neutral in this HDR-zone control. Positive and negative changes affect the relationship around the zone’s luminance pivot, with smooth overlap into adjacent zones.

**Example:** Compare 0 with +0.1 in highlights on an HDR scene, then inspect the transition into neighboring tones for an unnatural boundary or exaggerated texture.

**Keep in mind:** Here the neutral value is 0; the basic Color Adjustment Contrast uses 1. Strong tonal adjustments can change the artistic appearance even without obvious clipping.

<a id="hdr-color-mapping-highlights-saturation"></a>

### Saturation

Changes color intensity primarily in bright regions such as windows and reflections. Zero is neutral; a positive value intensifies color and a negative value moves it toward gray. The luminance masks make it a zonal adjustment rather than a single global saturation multiplier.

**Example:** Compare 0 with −0.1 in highlights if that area looks too colorful, then reset and judge whether the original was actually preferable.

**Keep in mind:** For ordinary SDR sources these HDR-zone controls do not run. They also do not replace gamut mapping or display calibration.

<a id="hdr-color-mapping-tone-controls"></a>

## Tone Controls

In the current menu, **HDR > Tone Controls** contains the Shadows, Midtones and Highlights groups documented below. Their Exposure, Contrast and Saturation settings adjust separate brightness zones. They are picture adjustments, not extra HDR output modes.

**Example:** To brighten dark detail slightly without raising bright highlights, compare a small Shadows Exposure change with the same scene at its neutral value.

---

[← Color Adjustment](https://github.com/mryx007/FrankyRenderer/wiki/Color-Adjustment) · [Color Management →](https://github.com/mryx007/FrankyRenderer/wiki/Color-Management)
