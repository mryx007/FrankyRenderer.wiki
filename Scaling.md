[Home](https://github.com/mryx007/FrankyRenderer/wiki/Home) · [Using the menu](https://github.com/mryx007/FrankyRenderer/wiki/Using-the-menu) · [Sources](https://github.com/mryx007/FrankyRenderer/wiki/Sources)

Spatial filters, Smooth Motion, RTX VSR and custom filters.

**On this page**

- [Filters](#scaling-filters)
- [RTX Video Super Resolution](#scaling-rtx-video-super-resolution)
- [Custom: Image Upscaler](#scaling-custom-image-upscaler)
- [Custom: Image Downscaler](#scaling-custom-image-downscaler)
- [Custom: Plane Upscaler (Chroma / Alpha)](#scaling-custom-plane-upscaler-chroma-alpha)
- [Custom: Plane Downscaler (Chroma / Alpha)](#scaling-custom-plane-downscaler-chroma-alpha)
- [Custom: Frame Mixer](#scaling-custom-frame-mixer)

---

Image filters reconstruct the main picture. Plane filters reconstruct subsampled chroma/alpha. Frame mixers work across time. These roles are separate; the best spatial filter is not automatically a suitable temporal filter.

<a id="scaling-filters"></a>

## Filters

<details>
<summary>Sources and implementation references</summary>

**Implementation sources:** [filter/menu definitions](https://github.com/mryx007/FrankyRenderer-Nightly/blob/ef470c973675d04eda21f89fde078d3d2d8e4c89/src/UI/Direct2DSettingsModel.h), [settings choices](https://github.com/mryx007/FrankyRenderer-Nightly/blob/ef470c973675d04eda21f89fde078d3d2d8e4c89/src/Settings/SettingsChoices.h). **Further reading:** [libplacebo options](https://libplacebo.org/options/).

</details>

<a id="scaling-filters-image-upscaler"></a>

### Image Upscaler

**Default:** auto. **Type:** selection.

Selects the filter used when the visible video image is enlarged. It estimates output pixels from the original pixel grid; it does not change the resolution stored in the file. Different filters trade sharpness, ringing, softness and GPU cost.

**Available options:** **auto**, **none**, **custom**, **nearest**, **bilinear**, **oversample**, **bicubic**, **gaussian**, **catmull_rom**, **lanczos**, **ewa_lanczos**, **ewa_lanczossharp**, **ewa_lanczos4sharpest**.

**Preset descriptions shown by the menu:**

| Preset | Description |
| --- | --- |
| auto | Use the renderer's default filter. |
| none | No filter, only use basic GPU texture sampling |
| custom | Configure a custom filter using the controls below. |
| nearest | Nearest-neighbour (box) sampling (very fast) |
| bilinear | Bilinear sampling (very fast) |
| oversample | Aspect-ratio preserving nearest neighbour sampling (very fast) |
| bicubic | Bicubic interpolation (fast) |
| gaussian | Gaussian smoothing (fast) |
| catmull_rom | Catmull-Rom cubic spline |
| lanczos | Lanczos reconstruction |
| ewa_lanczos | EWA Lanczos (Jinc) reconstruction (slow) |
| ewa_lanczossharp | Sharpened version of ewa_lanczos (slow) |
| ewa_lanczos4sharpest | Very sharp version of ewa_lanczos, with anti-ringing (very slow) |

**Example:** Play a 1280×720 source in a 1920×1080 or larger video area. Compare bilinear, lanczos and ewa_lanczossharp on hair and thin lines while keeping sharpening shaders off.

**Keep in mind:** At 1:1 size or when shrinking the image, this role may be bypassed. Enabling RTX Video Super Resolution locks this conventional upscaler selector.

<a id="scaling-filters-image-downscaler"></a>

### Image Downscaler

**Default:** auto. **Type:** selection.

Selects the filter for reducing the visible image size. Good downscaling removes detail that cannot be represented by the smaller output grid, instead of letting it turn into shimmering patterns. None can inherit the upscaler rather than providing an independent downscaler.

**Available options:** **auto**, **none**, **custom**, **box**, **hermite**, **bilinear**, **bicubic**, **gaussian**, **catmull_rom**, **mitchell**, **lanczos**.

**Preset descriptions shown by the menu:**

| Preset | Description |
| --- | --- |
| auto | Use the renderer's default filter. |
| none | Use the same filter as specified for upscaler |
| custom | Configure a custom filter using the controls below. |
| box | Box averaging (very fast) |
| hermite | Hermite-weighted averaging (fast) |
| bilinear | Bilinear (triangle) averaging (fast) |
| bicubic | Bicubic interpolation (fast) |
| gaussian | Gaussian smoothing (fast) |
| catmull_rom | Catmull-Rom cubic spline |
| mitchell | Mitchell-Netravalia cubic spline |
| lanczos | Lanczos reconstruction |

**Example:** Show a 3840×2160 video in a 1920×1080 video area. Compare mitchell and lanczos on roof tiles or a patterned jacket, checking both fine detail and crawling/moiré during motion.

**Keep in mind:** This role has no visible effect when the video is being enlarged. Skip Downscale Anti-Aliasing can undermine the quality you are comparing here.

<a id="scaling-filters-plane-upscaler-chroma-alpha"></a>

### Plane Upscaler (Chroma / Alpha)

**Default:** auto. **Type:** selection.

Selects how lower-resolution chroma or alpha planes are reconstructed relative to the image. Many videos have full-resolution brightness but reduced-resolution color, such as 4:2:0. A chroma upscaler can therefore matter even when image size itself is unchanged.

**Available options:** **auto**, **none**, **custom**, **nearest**, **bilinear**, **oversample**, **bicubic**, **gaussian**, **catmull_rom**, **lanczos**, **ewa_lanczos**, **ewa_lanczossharp**, **ewa_lanczos4sharpest**.

**Preset descriptions shown by the menu:**

| Preset | Description |
| --- | --- |
| auto | Use the renderer's default filter. |
| none | Use the corresponding image scaling filter. |
| custom | Configure a custom filter using the controls below. |
| nearest | Nearest-neighbour (box) sampling (very fast) |
| bilinear | Bilinear sampling (very fast) |
| oversample | Aspect-ratio preserving nearest neighbour sampling (very fast) |
| bicubic | Bicubic interpolation (fast) |
| gaussian | Gaussian smoothing (fast) |
| catmull_rom | Catmull-Rom cubic spline |
| lanczos | Lanczos reconstruction |
| ewa_lanczos | EWA Lanczos (Jinc) reconstruction (slow) |
| ewa_lanczossharp | Sharpened version of ewa_lanczos (slow) |
| ewa_lanczos4sharpest | Very sharp version of ewa_lanczos, with anti-ringing (very slow) |

**Example:** Use a subsampled YUV test pattern with red or blue lettering on a gray background. Compare bilinear and ewa_lanczos while looking for colored fringes and jagged color edges.

**Keep in mind:** A CHROMA reconstruction shader such as KrigBilateral may perform relevant work earlier. An RGB source does not have the same subsampled-chroma problem.

<a id="scaling-filters-plane-downscaler-chroma-alpha"></a>

### Plane Downscaler (Chroma / Alpha)

**Default:** auto. **Type:** selection.

Selects filtering for chroma or alpha planes when those planes must be reduced in resolution. It is distinct from shrinking the complete picture, and its visibility depends on the source/output plane layout and processing path.

**Available options:** **auto**, **none**, **custom**, **box**, **hermite**, **bilinear**, **bicubic**, **gaussian**, **catmull_rom**, **mitchell**, **lanczos**.

**Preset descriptions shown by the menu:**

| Preset | Description |
| --- | --- |
| auto | Use the renderer's default filter. |
| none | Use the corresponding image scaling filter. |
| custom | Configure a custom filter using the controls below. |
| box | Box averaging (very fast) |
| hermite | Hermite-weighted averaging (fast) |
| bilinear | Bilinear (triangle) averaging (fast) |
| bicubic | Bicubic interpolation (fast) |
| gaussian | Gaussian smoothing (fast) |
| catmull_rom | Catmull-Rom cubic spline |
| mitchell | Mitchell-Netravalia cubic spline |
| lanczos | Lanczos reconstruction |

**Example:** When comparing a reduction path with colored fine detail, change only this role and inspect color boundaries. If the path never downsamples a separate plane, a visible difference is not expected.

**Keep in mind:** None/Auto can use the corresponding image-scaling behavior. Do not use this as a general saturation control.

<a id="scaling-filters-frame-mixer"></a>

### Frame Mixer

**Default:** auto. **Type:** selection.

Chooses the temporal filter used by Smooth Motion to combine source frames for display timestamps. This works across time, rather than across neighboring image pixels. It blends existing frames and is not optical-flow interpolation or AI frame generation.

**Available options:** **auto**, **none**, **custom**, **oversample**, **hermite**, **linear**, **cubic**.

**Preset descriptions shown by the menu:**

| Preset | Description |
| --- | --- |
| auto | Use the renderer's default filter. |
| none | Disable frame mixing, show nearest frame to target PTS |
| custom | Configure a custom filter using the controls below. |
| oversample | Oversampling, only mix edge frames while preserving FPS |
| hermite | Hermite-weighted frame mixing |
| linear | Linear frame mixing |
| cubic | Cubic B-spline frame mixing |

**Example:** For a 24 fps film on a 60 Hz display, enable Smooth Motion and compare oversample with linear during a slow pan. Check whether the judder improvement is worth any blended/double contours.

**Keep in mind:** With Smooth Motion disabled, changing Frame Mixer normally has no temporal effect. None selects the nearest source frame instead of mixing; custom temporal kernels can use more neighboring frames.

<a id="scaling-filters-global-anti-ringing"></a>

### Global Anti-Ringing

**Default:** 0. **Editable range:** 0–1. **Type:** decimal value.

Reduces overshoot caused by reconstruction filters. Overshoot can look like a bright outline beside a dark edge, or a dark outline beside a bright one. More anti-ringing can clean those outlines but may soften the apparent sharpness.

**Example:** Enlarge small black lettering on a light background with a sharp filter. Compare 0 with 0.5 and inspect the halo around the strokes.

**Keep in mind:** This is the global scaler control. A Custom filter’s Anti-Ringing setting or a separate Anti-Ringing shader can overlap with it.

<a id="scaling-filters-enable-smooth-motion"></a>

### Enable Smooth Motion

**Default:** Off. **Type:** On/Off switch.

Enables temporal frame mixing to make source timestamps fit the display refresh cadence more smoothly. It can reduce uneven presentation caused by a mismatch between movie fps and display Hz, at the cost of possible blended contours. It does not estimate new object positions with motion vectors.

**Example:** Compare a slow 24 fps camera pan on a 60 Hz display with this switch off and on. On a genuine 120 Hz output, 24 fps already fits evenly as five refreshes per frame, so the benefit can be much smaller.

**Keep in mind:** 23.976 and 24.000 fps are different cadences. The renderer calculates timing from source/display information; this switch does not change the movie’s encoded rate. This is the existing frame mixer, not the removed experimental NVIDIA interpolation feature.

<a id="scaling-filters-skip-downscale-anti-aliasing"></a>

### Skip Downscale Anti-Aliasing

**Default:** Default (Off). **Type:** selection.

Skips anti-aliasing work when reducing image size. This can save GPU work but allows high-frequency image detail to fold into false patterns, jagged lines or shimmer. Default/Off preserves the normal anti-aliasing path.

**Available options:** **Default (Off)**, **Off**, **On**.

**Example:** Shrink a detailed roof or a fine striped shirt. Compare Off with On, paying attention to crawling lines while the shot moves.

**Keep in mind:** Leave Off when picture accuracy is the goal. It is useful mainly as an explicit performance/debug comparison.

<a id="scaling-filters-preserve-frame-mixer-cache"></a>

### Preserve Frame Mixer Cache

**Default:** Default (Off). **Type:** selection.

Controls a libplacebo caching trade-off for temporally mixed frames. Keeping cached mixer-related results can avoid repeated processing, while also retaining GPU resources. Its usefulness depends on Smooth Motion and the rendering workload.

**Available options:** **Default (Off)**, **Off**, **On**.

**Example:** Leave the inherited default first. If investigating GPU work with Smooth Motion and several expensive shaders, compare the options while checking render times and memory rather than expecting a different movie color.

**Keep in mind:** This does not preserve a playlist or remember player positions. It is not a direct quality-strength control.

<a id="scaling-rtx-video-super-resolution"></a>

## RTX Video Super Resolution

<details>
<summary>Sources and implementation references</summary>

**Implementation sources:** [filter/menu definitions](https://github.com/mryx007/FrankyRenderer-Nightly/blob/ef470c973675d04eda21f89fde078d3d2d8e4c89/src/UI/Direct2DSettingsModel.h), [settings choices](https://github.com/mryx007/FrankyRenderer-Nightly/blob/ef470c973675d04eda21f89fde078d3d2d8e4c89/src/Settings/SettingsChoices.h). **Further reading:** [libplacebo options](https://libplacebo.org/options/).

</details>

<a id="scaling-rtx-video-super-resolution-rtx-video-super-resolution"></a>

### RTX Video Super Resolution

**Default:** Off. **Type:** On/Off switch.

Requests NVIDIA’s driver-based AI video upscaling for supported input on compatible NVIDIA hardware. Super Resolution must also be enabled in the NVIDIA app/control panel; its driver quality is selected there. FrankyRenderer’s switch does not silently change the global NVIDIA-app setting.

**Example:** Enable Super Resolution in NVIDIA’s video settings, then play a 1080p source in a video area larger than 1080p and enable this switch. Compare small lettering and textured objects; check Ctrl+J for request/bypass status.

**Keep in mind:** It is bypassed when there is no enlargement and can be unavailable for unsupported input paths. Fullscreen is not a requirement: the actual source-to-output size matters. A driver-request status is not a universal proof that the driver applies the same enhancement to every possible input.

<a id="scaling-custom-image-upscaler"></a>

## Custom: Image Upscaler

<details>
<summary>Sources and implementation references</summary>

**Implementation sources:** [filter/menu definitions](https://github.com/mryx007/FrankyRenderer-Nightly/blob/ef470c973675d04eda21f89fde078d3d2d8e4c89/src/UI/Direct2DSettingsModel.h), [settings choices](https://github.com/mryx007/FrankyRenderer-Nightly/blob/ef470c973675d04eda21f89fde078d3d2d8e4c89/src/Settings/SettingsChoices.h). **Further reading:** [libplacebo options](https://libplacebo.org/options/).

</details>

<a id="scaling-custom-image-upscaler-enable-custom-settings"></a>

### Enable Custom Settings

**Default:** Off. **Type:** On/Off switch.

Unlocks manual construction of this role’s filter. Enabling it copies/inherits a starting preset so you do not have to define a complete filter from nothing. The normal selector for this role is then disabled to avoid two competing definitions.

**Example:** Select a useful preset first, enable this header switch, then change one field. Turn it off to return to the stored starting preset.

**Keep in mind:** Only this filter role switches to Custom. Other image/plane/frame roles remain independent.

<a id="scaling-custom-image-upscaler-starting-filter"></a>

### Starting Filter

**Default:** auto. **Type:** selection.

Selects the preset whose properties are inherited by the custom filter until you override them. It is a base configuration, not an extra filter pass added in front of the custom one.

**Available options:** **auto**, **none**, **nearest**, **bilinear**, **oversample**, **bicubic**, **gaussian**, **catmull_rom**, **lanczos**, **ewa_lanczos**, **ewa_lanczossharp**, **ewa_lanczos4sharpest**.

**Example:** Choose lanczos as the starting point, then change Radius if supported. Unchanged fields continue to use the preset’s values.

**Keep in mind:** Changing the starting preset can change inherited defaults. Use the reset control on a field to return that field to inherited behavior.

<a id="scaling-custom-image-upscaler-kernel"></a>

### Kernel

**Default:** auto. **Type:** selection.

Chooses the mathematical reconstruction function that assigns weights to samples. Auto inherits the starting preset. None removes an explicit kernel choice where the library permits it. The long list contains building blocks, not a list of equally sensible presets.

**Available options:** **auto**, **none**, **box**, **dirichlet**, **triangle**, **cosine**, **hann**, **hanning**, **hamming**, **welch**, **kaiser**, **blackman**, **bohman**, **gaussian**, **quadratic**, **quadric**, **sinc**, **jinc**, **sphinx**, **cubic**, **hermite**, **bicubic**, **bcspline**, **catmull_rom**, **mitchell**, **robidoux**, **robidouxsharp**, **spline16**, **spline36**, **spline64**, **oversample**.

**Reading the function list:** These are mathematical building blocks. A complete preset supplies compatible choices and parameters; selecting an unfamiliar name does not reproduce a known high-quality preset by itself.

| Family / names | Practical meaning |
| --- | --- |
| auto / none | Inherit the starting definition or omit an explicit component, according to the field. |
| box / dirichlet | Flat support/window-related building blocks. Do not confuse a custom function with the complete downscaling preset. |
| triangle / cosine | Simple tapering shapes; triangle is related to linear interpolation. |
| hann / hanning / hamming / welch / kaiser / blackman / bohman | Window/envelope functions with different edge tapers and frequency responses. Hann and Hanning name the same family. Some expose tunable parameters. |
| gaussian | Smooth Gaussian-shaped weighting, generally favoring softness over hard transitions. |
| quadratic / quadric | Quadratic spline-related naming; the definitions, rather than the label’s apparent sophistication, determine the shape. |
| sinc | A one-dimensional reconstruction building block, commonly combined with a finite support/window. |
| jinc / sphinx | Higher-dimensional reconstruction-related functions. Suitable geometry/support matters; these are not interchangeable replacements for every temporal kernel. |
| cubic / hermite / bicubic / bcspline / catmull_rom / mitchell / robidoux / robidouxsharp | Cubic/spline families or parameterized variants with different sharpness and ringing behavior. B/C parameters are meaningful only for a definition that exposes them. |
| spline16 / spline36 / spline64 | Fixed spline reconstruction variants; the number is part of the function name, not a percentage setting. |
| oversample | A specialized interpolation definition. Image and temporal uses have different roles; begin with a complete suitable preset. |

For a first custom experiment, keep Kernel and Window on auto, then change one supported field such as Radius. This is easier to interpret than combining two arbitrary functions.

**Example:** Keep Auto while learning Custom controls. For a controlled experiment, select a cubic family and compare it with a sinc-based starting preset on a line pattern.

**Keep in mind:** A function may not support radius changes or tunable parameters. The UI disables unsupported controls; mixing arbitrary kernel/window choices can produce poor results.

<a id="scaling-custom-image-upscaler-window"></a>

### Window

**Default:** auto. **Type:** selection.

Selects a weighting envelope applied to a reconstruction kernel. A window can taper the outer samples of a kernel, changing sharpness and ringing. Auto inherits the preset’s window; none removes that extra windowing.

**Available options:** **auto**, **none**, **box**, **dirichlet**, **triangle**, **cosine**, **hann**, **hanning**, **hamming**, **welch**, **kaiser**, **blackman**, **bohman**, **gaussian**, **quadratic**, **quadric**, **sinc**, **jinc**, **sphinx**, **cubic**, **hermite**, **bicubic**, **bcspline**, **catmull_rom**, **mitchell**, **robidoux**, **robidouxsharp**, **spline16**, **spline36**, **spline64**, **oversample**.

**Example:** Compare an inherited window with none on a high-contrast edge. Inspect halos as well as apparent sharpness.

**Keep in mind:** This does not refer to the Windows desktop or player window. Some kernels are already self-contained; a random window is not necessarily an improvement.

<a id="scaling-custom-image-upscaler-radius"></a>

### Radius

**Default:** 3. **Editable range:** 0–16. **Type:** decimal value.

Sets the support of a resizable reconstruction kernel: how far from the target position samples contribute. Larger support can retain or reconstruct different detail but costs more sampling and can increase ringing. The field is unavailable for fixed-support kernels.

**Example:** With a compatible lanczos-style base, compare Radius 2 and 3 on thin diagonal lines. Also watch for halos and check GPU render time.

**Keep in mind:** For an image/plane role this describes spatial support. For the Frame Mixer it describes temporal kernel support, not a literal pixel radius.

<a id="scaling-custom-image-upscaler-clamp"></a>

### Clamp

**Default:** 0. **Editable range:** 0–1. **Type:** decimal value.

Reduces the contribution of negative filter weights. Negative weights help some sharp filters reconstruct edges, but can also create overshoot. More clamping tends to reduce ringing and soften the result.

**Example:** Compare Clamp 0 and 0.5 on white lettering against black. If outlines shrink but fine strokes also soften, you are seeing the intended trade-off.

**Keep in mind:** This is not RGB range clipping and is unrelated to HDR Clipping Protection.

<a id="scaling-custom-image-upscaler-blur"></a>

### Blur

**Default:** 0. **Editable range:** 0–100. **Type:** decimal value.

Multiplies the filter width. Below 1 usually makes the reconstruction narrower/crisper; above 1 makes it broader/softer. Zero means the inherited/default filter behavior in this custom configuration.

**Example:** Compare 0.9 and 1.1 around the inherited value of 1, using both a detailed picture and a gradient. Keep changes small.

**Keep in mind:** A smaller number can cause aliasing or ringing. It does not undo motion blur that was recorded into the source.

<a id="scaling-custom-image-upscaler-taper"></a>

### Taper

**Default:** 0. **Editable range:** 0–1. **Type:** decimal value.

Adjusts the flattened central region of a reconstruction kernel. It changes how the innermost samples are weighted relative to the outer part of the filter. This is an expert shape parameter.

**Example:** Compare the inherited value with a small increase such as 0.1 on a test pattern; inspect whether pixel centers/edges change rather than judging only overall sharpness.

**Keep in mind:** The result depends on the selected kernel. There is no universal Taper value that improves all films.

<a id="scaling-custom-image-upscaler-anti-ringing"></a>

### Anti-Ringing

**Default:** 0. **Editable range:** 0–1. **Type:** decimal value.

Overrides anti-ringing for this custom filter. A nonzero value applies that filter-specific strength; zero inherits the global anti-ringing behavior in this implementation. It suppresses reconstruction overshoot rather than adding detail.

**Example:** If the global setting is 0.5, leaving this field at 0 inherits it. Enter a different nonzero value to test a special setting for this role.

**Keep in mind:** Zero here is not necessarily the same as disabling every anti-ringing stage. Check the global control and any anti-ringing shaders too.

<a id="scaling-custom-image-upscaler-kernel-parameter-1"></a>

### Kernel Parameter 1

**Default:** 0. **Editable range:** -100–100. **Type:** decimal value.

Exposes the first parameter declared tunable by the selected kernel. The meaning is kernel-specific, so it is not a generic sharpness percentage. An unavailable field means that kernel does not expose this parameter.

**Example:** For a bicubic B/C family, parameter slots control its spline shape. Read the selected function’s definition before changing the first slot; reset it to compare with the inherited preset.

**Keep in mind:** Do not reuse values from a different kernel merely because the same field name appears.

<a id="scaling-custom-image-upscaler-kernel-parameter-2"></a>

### Kernel Parameter 2

**Default:** 0. **Editable range:** -100–100. **Type:** decimal value.

Exposes the second tunable parameter of the selected kernel, if it has one. It works together with parameter 1 to define that function’s shape. A wide input range does not imply all values produce a stable or useful picture.

**Example:** With a two-parameter cubic function, change only the second slot and inspect both edge halos and soft detail. Use its individual reset before trying a different function.

**Keep in mind:** For functions without a second parameter this field is disabled.

<a id="scaling-custom-image-upscaler-window-parameter-1"></a>

### Window Parameter 1

**Default:** 0. **Editable range:** -100–100. **Type:** decimal value.

Exposes the first tunable parameter of the selected window function. Its interpretation comes from that function; it may alter how quickly the outer kernel weights taper.

**Example:** If you select a tunable window such as Kaiser, begin with its inherited value and make a small change while viewing a high-contrast line pattern.

**Keep in mind:** Leave inherited values when there is no specific reason to redesign the filter envelope.

<a id="scaling-custom-image-upscaler-window-parameter-2"></a>

### Window Parameter 2

**Default:** 0. **Editable range:** -100–100. **Type:** decimal value.

Exposes a second tunable window parameter only when the selected function actually provides one. It is separate from the two kernel parameters.

**Example:** If the field remains gray for your chosen window, that is expected. For a supported two-parameter window, compare one changed value with its reset value.

**Keep in mind:** The UI range is an input limit, not a recommendation or a universal unit.

<a id="scaling-custom-image-upscaler-polar-ewa"></a>

### Polar (EWA)

**Default:** Inherit Starting Filter. **Type:** selection.

Chooses a two-dimensional polar/EWA-style reconstruction or a separable one-dimensional arrangement, or inherits the starting preset. This changes the filter geometry, not the displayed image’s rotation.

**Available options:** **Inherit Starting Filter**, **Off**, **On**.

**Example:** For an image upscaler based on EWA Lanczos, keep Inherit Starting Filter to retain its intended geometry. Compare explicit Off only as a deliberate filter-design experiment.

**Keep in mind:** Frame mixers are temporal one-dimensional filters, so Polar is disabled for Custom: Frame Mixer.

<a id="scaling-custom-image-downscaler"></a>

## Custom: Image Downscaler

<details>
<summary>Sources and implementation references</summary>

**Implementation sources:** [filter/menu definitions](https://github.com/mryx007/FrankyRenderer-Nightly/blob/ef470c973675d04eda21f89fde078d3d2d8e4c89/src/UI/Direct2DSettingsModel.h), [settings choices](https://github.com/mryx007/FrankyRenderer-Nightly/blob/ef470c973675d04eda21f89fde078d3d2d8e4c89/src/Settings/SettingsChoices.h). **Further reading:** [libplacebo options](https://libplacebo.org/options/).

</details>

<a id="scaling-custom-image-downscaler-enable-custom-settings"></a>

### Enable Custom Settings

**Default:** Off. **Type:** On/Off switch.

Unlocks manual construction of this role’s filter. Enabling it copies/inherits a starting preset so you do not have to define a complete filter from nothing. The normal selector for this role is then disabled to avoid two competing definitions.

**Example:** Select a useful preset first, enable this header switch, then change one field. Turn it off to return to the stored starting preset.

**Keep in mind:** Only this filter role switches to Custom. Other image/plane/frame roles remain independent.

<a id="scaling-custom-image-downscaler-starting-filter"></a>

### Starting Filter

**Default:** auto. **Type:** selection.

Selects the preset whose properties are inherited by the custom filter until you override them. It is a base configuration, not an extra filter pass added in front of the custom one.

**Available options:** **auto**, **none**, **box**, **hermite**, **bilinear**, **bicubic**, **gaussian**, **catmull_rom**, **mitchell**, **lanczos**.

**Example:** Choose lanczos as the starting point, then change Radius if supported. Unchanged fields continue to use the preset’s values.

**Keep in mind:** Changing the starting preset can change inherited defaults. Use the reset control on a field to return that field to inherited behavior.

<a id="scaling-custom-image-downscaler-kernel"></a>

### Kernel

**Default:** auto. **Type:** selection.

Chooses the mathematical reconstruction function that assigns weights to samples. Auto inherits the starting preset. None removes an explicit kernel choice where the library permits it. The long list contains building blocks, not a list of equally sensible presets.

**Available options:** **auto**, **none**, **box**, **dirichlet**, **triangle**, **cosine**, **hann**, **hanning**, **hamming**, **welch**, **kaiser**, **blackman**, **bohman**, **gaussian**, **quadratic**, **quadric**, **sinc**, **jinc**, **sphinx**, **cubic**, **hermite**, **bicubic**, **bcspline**, **catmull_rom**, **mitchell**, **robidoux**, **robidouxsharp**, **spline16**, **spline36**, **spline64**, **oversample**.

**Example:** Keep Auto while learning Custom controls. For a controlled experiment, select a cubic family and compare it with a sinc-based starting preset on a line pattern.

**Keep in mind:** A function may not support radius changes or tunable parameters. The UI disables unsupported controls; mixing arbitrary kernel/window choices can produce poor results.

<a id="scaling-custom-image-downscaler-window"></a>

### Window

**Default:** auto. **Type:** selection.

Selects a weighting envelope applied to a reconstruction kernel. A window can taper the outer samples of a kernel, changing sharpness and ringing. Auto inherits the preset’s window; none removes that extra windowing.

**Available options:** **auto**, **none**, **box**, **dirichlet**, **triangle**, **cosine**, **hann**, **hanning**, **hamming**, **welch**, **kaiser**, **blackman**, **bohman**, **gaussian**, **quadratic**, **quadric**, **sinc**, **jinc**, **sphinx**, **cubic**, **hermite**, **bicubic**, **bcspline**, **catmull_rom**, **mitchell**, **robidoux**, **robidouxsharp**, **spline16**, **spline36**, **spline64**, **oversample**.

**Example:** Compare an inherited window with none on a high-contrast edge. Inspect halos as well as apparent sharpness.

**Keep in mind:** This does not refer to the Windows desktop or player window. Some kernels are already self-contained; a random window is not necessarily an improvement.

<a id="scaling-custom-image-downscaler-radius"></a>

### Radius

**Default:** 1. **Editable range:** 0–16. **Type:** decimal value.

Sets the support of a resizable reconstruction kernel: how far from the target position samples contribute. Larger support can retain or reconstruct different detail but costs more sampling and can increase ringing. The field is unavailable for fixed-support kernels.

**Example:** With a compatible lanczos-style base, compare Radius 2 and 3 on thin diagonal lines. Also watch for halos and check GPU render time.

**Keep in mind:** For an image/plane role this describes spatial support. For the Frame Mixer it describes temporal kernel support, not a literal pixel radius.

<a id="scaling-custom-image-downscaler-clamp"></a>

### Clamp

**Default:** 0. **Editable range:** 0–1. **Type:** decimal value.

Reduces the contribution of negative filter weights. Negative weights help some sharp filters reconstruct edges, but can also create overshoot. More clamping tends to reduce ringing and soften the result.

**Example:** Compare Clamp 0 and 0.5 on white lettering against black. If outlines shrink but fine strokes also soften, you are seeing the intended trade-off.

**Keep in mind:** This is not RGB range clipping and is unrelated to HDR Clipping Protection.

<a id="scaling-custom-image-downscaler-blur"></a>

### Blur

**Default:** 0. **Editable range:** 0–100. **Type:** decimal value.

Multiplies the filter width. Below 1 usually makes the reconstruction narrower/crisper; above 1 makes it broader/softer. Zero means the inherited/default filter behavior in this custom configuration.

**Example:** Compare 0.9 and 1.1 around the inherited value of 1, using both a detailed picture and a gradient. Keep changes small.

**Keep in mind:** A smaller number can cause aliasing or ringing. It does not undo motion blur that was recorded into the source.

<a id="scaling-custom-image-downscaler-taper"></a>

### Taper

**Default:** 0. **Editable range:** 0–1. **Type:** decimal value.

Adjusts the flattened central region of a reconstruction kernel. It changes how the innermost samples are weighted relative to the outer part of the filter. This is an expert shape parameter.

**Example:** Compare the inherited value with a small increase such as 0.1 on a test pattern; inspect whether pixel centers/edges change rather than judging only overall sharpness.

**Keep in mind:** The result depends on the selected kernel. There is no universal Taper value that improves all films.

<a id="scaling-custom-image-downscaler-anti-ringing"></a>

### Anti-Ringing

**Default:** 0. **Editable range:** 0–1. **Type:** decimal value.

Overrides anti-ringing for this custom filter. A nonzero value applies that filter-specific strength; zero inherits the global anti-ringing behavior in this implementation. It suppresses reconstruction overshoot rather than adding detail.

**Example:** If the global setting is 0.5, leaving this field at 0 inherits it. Enter a different nonzero value to test a special setting for this role.

**Keep in mind:** Zero here is not necessarily the same as disabling every anti-ringing stage. Check the global control and any anti-ringing shaders too.

<a id="scaling-custom-image-downscaler-kernel-parameter-1"></a>

### Kernel Parameter 1

**Default:** 0. **Editable range:** -100–100. **Type:** decimal value.

Exposes the first parameter declared tunable by the selected kernel. The meaning is kernel-specific, so it is not a generic sharpness percentage. An unavailable field means that kernel does not expose this parameter.

**Example:** For a bicubic B/C family, parameter slots control its spline shape. Read the selected function’s definition before changing the first slot; reset it to compare with the inherited preset.

**Keep in mind:** Do not reuse values from a different kernel merely because the same field name appears.

<a id="scaling-custom-image-downscaler-kernel-parameter-2"></a>

### Kernel Parameter 2

**Default:** 0. **Editable range:** -100–100. **Type:** decimal value.

Exposes the second tunable parameter of the selected kernel, if it has one. It works together with parameter 1 to define that function’s shape. A wide input range does not imply all values produce a stable or useful picture.

**Example:** With a two-parameter cubic function, change only the second slot and inspect both edge halos and soft detail. Use its individual reset before trying a different function.

**Keep in mind:** For functions without a second parameter this field is disabled.

<a id="scaling-custom-image-downscaler-window-parameter-1"></a>

### Window Parameter 1

**Default:** 0. **Editable range:** -100–100. **Type:** decimal value.

Exposes the first tunable parameter of the selected window function. Its interpretation comes from that function; it may alter how quickly the outer kernel weights taper.

**Example:** If you select a tunable window such as Kaiser, begin with its inherited value and make a small change while viewing a high-contrast line pattern.

**Keep in mind:** Leave inherited values when there is no specific reason to redesign the filter envelope.

<a id="scaling-custom-image-downscaler-window-parameter-2"></a>

### Window Parameter 2

**Default:** 0. **Editable range:** -100–100. **Type:** decimal value.

Exposes a second tunable window parameter only when the selected function actually provides one. It is separate from the two kernel parameters.

**Example:** If the field remains gray for your chosen window, that is expected. For a supported two-parameter window, compare one changed value with its reset value.

**Keep in mind:** The UI range is an input limit, not a recommendation or a universal unit.

<a id="scaling-custom-image-downscaler-polar-ewa"></a>

### Polar (EWA)

**Default:** Inherit Starting Filter. **Type:** selection.

Chooses a two-dimensional polar/EWA-style reconstruction or a separable one-dimensional arrangement, or inherits the starting preset. This changes the filter geometry, not the displayed image’s rotation.

**Available options:** **Inherit Starting Filter**, **Off**, **On**.

**Example:** For an image upscaler based on EWA Lanczos, keep Inherit Starting Filter to retain its intended geometry. Compare explicit Off only as a deliberate filter-design experiment.

**Keep in mind:** Frame mixers are temporal one-dimensional filters, so Polar is disabled for Custom: Frame Mixer.

<a id="scaling-custom-plane-upscaler-chroma-alpha"></a>

## Custom: Plane Upscaler (Chroma / Alpha)

<details>
<summary>Sources and implementation references</summary>

**Implementation sources:** [filter/menu definitions](https://github.com/mryx007/FrankyRenderer-Nightly/blob/ef470c973675d04eda21f89fde078d3d2d8e4c89/src/UI/Direct2DSettingsModel.h), [settings choices](https://github.com/mryx007/FrankyRenderer-Nightly/blob/ef470c973675d04eda21f89fde078d3d2d8e4c89/src/Settings/SettingsChoices.h). **Further reading:** [libplacebo options](https://libplacebo.org/options/).

</details>

<a id="scaling-custom-plane-upscaler-chroma-alpha-enable-custom-settings"></a>

### Enable Custom Settings

**Default:** Off. **Type:** On/Off switch.

Unlocks manual construction of this role’s filter. Enabling it copies/inherits a starting preset so you do not have to define a complete filter from nothing. The normal selector for this role is then disabled to avoid two competing definitions.

**Example:** Select a useful preset first, enable this header switch, then change one field. Turn it off to return to the stored starting preset.

**Keep in mind:** Only this filter role switches to Custom. Other image/plane/frame roles remain independent.

<a id="scaling-custom-plane-upscaler-chroma-alpha-starting-filter"></a>

### Starting Filter

**Default:** auto. **Type:** selection.

Selects the preset whose properties are inherited by the custom filter until you override them. It is a base configuration, not an extra filter pass added in front of the custom one.

**Available options:** **auto**, **none**, **nearest**, **bilinear**, **oversample**, **bicubic**, **gaussian**, **catmull_rom**, **lanczos**, **ewa_lanczos**, **ewa_lanczossharp**, **ewa_lanczos4sharpest**.

**Example:** Choose lanczos as the starting point, then change Radius if supported. Unchanged fields continue to use the preset’s values.

**Keep in mind:** Changing the starting preset can change inherited defaults. Use the reset control on a field to return that field to inherited behavior.

<a id="scaling-custom-plane-upscaler-chroma-alpha-kernel"></a>

### Kernel

**Default:** auto. **Type:** selection.

Chooses the mathematical reconstruction function that assigns weights to samples. Auto inherits the starting preset. None removes an explicit kernel choice where the library permits it. The long list contains building blocks, not a list of equally sensible presets.

**Available options:** **auto**, **none**, **box**, **dirichlet**, **triangle**, **cosine**, **hann**, **hanning**, **hamming**, **welch**, **kaiser**, **blackman**, **bohman**, **gaussian**, **quadratic**, **quadric**, **sinc**, **jinc**, **sphinx**, **cubic**, **hermite**, **bicubic**, **bcspline**, **catmull_rom**, **mitchell**, **robidoux**, **robidouxsharp**, **spline16**, **spline36**, **spline64**, **oversample**.

**Example:** Keep Auto while learning Custom controls. For a controlled experiment, select a cubic family and compare it with a sinc-based starting preset on a line pattern.

**Keep in mind:** A function may not support radius changes or tunable parameters. The UI disables unsupported controls; mixing arbitrary kernel/window choices can produce poor results.

<a id="scaling-custom-plane-upscaler-chroma-alpha-window"></a>

### Window

**Default:** auto. **Type:** selection.

Selects a weighting envelope applied to a reconstruction kernel. A window can taper the outer samples of a kernel, changing sharpness and ringing. Auto inherits the preset’s window; none removes that extra windowing.

**Available options:** **auto**, **none**, **box**, **dirichlet**, **triangle**, **cosine**, **hann**, **hanning**, **hamming**, **welch**, **kaiser**, **blackman**, **bohman**, **gaussian**, **quadratic**, **quadric**, **sinc**, **jinc**, **sphinx**, **cubic**, **hermite**, **bicubic**, **bcspline**, **catmull_rom**, **mitchell**, **robidoux**, **robidouxsharp**, **spline16**, **spline36**, **spline64**, **oversample**.

**Example:** Compare an inherited window with none on a high-contrast edge. Inspect halos as well as apparent sharpness.

**Keep in mind:** This does not refer to the Windows desktop or player window. Some kernels are already self-contained; a random window is not necessarily an improvement.

<a id="scaling-custom-plane-upscaler-chroma-alpha-radius"></a>

### Radius

**Default:** 0. **Editable range:** 0–16. **Type:** decimal value.

Sets the support of a resizable reconstruction kernel: how far from the target position samples contribute. Larger support can retain or reconstruct different detail but costs more sampling and can increase ringing. The field is unavailable for fixed-support kernels.

**Example:** With a compatible lanczos-style base, compare Radius 2 and 3 on thin diagonal lines. Also watch for halos and check GPU render time.

**Keep in mind:** For an image/plane role this describes spatial support. For the Frame Mixer it describes temporal kernel support, not a literal pixel radius.

<a id="scaling-custom-plane-upscaler-chroma-alpha-clamp"></a>

### Clamp

**Default:** 0. **Editable range:** 0–1. **Type:** decimal value.

Reduces the contribution of negative filter weights. Negative weights help some sharp filters reconstruct edges, but can also create overshoot. More clamping tends to reduce ringing and soften the result.

**Example:** Compare Clamp 0 and 0.5 on white lettering against black. If outlines shrink but fine strokes also soften, you are seeing the intended trade-off.

**Keep in mind:** This is not RGB range clipping and is unrelated to HDR Clipping Protection.

<a id="scaling-custom-plane-upscaler-chroma-alpha-blur"></a>

### Blur

**Default:** 0. **Editable range:** 0–100. **Type:** decimal value.

Multiplies the filter width. Below 1 usually makes the reconstruction narrower/crisper; above 1 makes it broader/softer. Zero means the inherited/default filter behavior in this custom configuration.

**Example:** Compare 0.9 and 1.1 around the inherited value of 1, using both a detailed picture and a gradient. Keep changes small.

**Keep in mind:** A smaller number can cause aliasing or ringing. It does not undo motion blur that was recorded into the source.

<a id="scaling-custom-plane-upscaler-chroma-alpha-taper"></a>

### Taper

**Default:** 0. **Editable range:** 0–1. **Type:** decimal value.

Adjusts the flattened central region of a reconstruction kernel. It changes how the innermost samples are weighted relative to the outer part of the filter. This is an expert shape parameter.

**Example:** Compare the inherited value with a small increase such as 0.1 on a test pattern; inspect whether pixel centers/edges change rather than judging only overall sharpness.

**Keep in mind:** The result depends on the selected kernel. There is no universal Taper value that improves all films.

<a id="scaling-custom-plane-upscaler-chroma-alpha-anti-ringing"></a>

### Anti-Ringing

**Default:** 0. **Editable range:** 0–1. **Type:** decimal value.

Overrides anti-ringing for this custom filter. A nonzero value applies that filter-specific strength; zero inherits the global anti-ringing behavior in this implementation. It suppresses reconstruction overshoot rather than adding detail.

**Example:** If the global setting is 0.5, leaving this field at 0 inherits it. Enter a different nonzero value to test a special setting for this role.

**Keep in mind:** Zero here is not necessarily the same as disabling every anti-ringing stage. Check the global control and any anti-ringing shaders too.

<a id="scaling-custom-plane-upscaler-chroma-alpha-kernel-parameter-1"></a>

### Kernel Parameter 1

**Default:** 0. **Editable range:** -100–100. **Type:** decimal value.

Exposes the first parameter declared tunable by the selected kernel. The meaning is kernel-specific, so it is not a generic sharpness percentage. An unavailable field means that kernel does not expose this parameter.

**Example:** For a bicubic B/C family, parameter slots control its spline shape. Read the selected function’s definition before changing the first slot; reset it to compare with the inherited preset.

**Keep in mind:** Do not reuse values from a different kernel merely because the same field name appears.

<a id="scaling-custom-plane-upscaler-chroma-alpha-kernel-parameter-2"></a>

### Kernel Parameter 2

**Default:** 0. **Editable range:** -100–100. **Type:** decimal value.

Exposes the second tunable parameter of the selected kernel, if it has one. It works together with parameter 1 to define that function’s shape. A wide input range does not imply all values produce a stable or useful picture.

**Example:** With a two-parameter cubic function, change only the second slot and inspect both edge halos and soft detail. Use its individual reset before trying a different function.

**Keep in mind:** For functions without a second parameter this field is disabled.

<a id="scaling-custom-plane-upscaler-chroma-alpha-window-parameter-1"></a>

### Window Parameter 1

**Default:** 0. **Editable range:** -100–100. **Type:** decimal value.

Exposes the first tunable parameter of the selected window function. Its interpretation comes from that function; it may alter how quickly the outer kernel weights taper.

**Example:** If you select a tunable window such as Kaiser, begin with its inherited value and make a small change while viewing a high-contrast line pattern.

**Keep in mind:** Leave inherited values when there is no specific reason to redesign the filter envelope.

<a id="scaling-custom-plane-upscaler-chroma-alpha-window-parameter-2"></a>

### Window Parameter 2

**Default:** 0. **Editable range:** -100–100. **Type:** decimal value.

Exposes a second tunable window parameter only when the selected function actually provides one. It is separate from the two kernel parameters.

**Example:** If the field remains gray for your chosen window, that is expected. For a supported two-parameter window, compare one changed value with its reset value.

**Keep in mind:** The UI range is an input limit, not a recommendation or a universal unit.

<a id="scaling-custom-plane-upscaler-chroma-alpha-polar-ewa"></a>

### Polar (EWA)

**Default:** Inherit Starting Filter. **Type:** selection.

Chooses a two-dimensional polar/EWA-style reconstruction or a separable one-dimensional arrangement, or inherits the starting preset. This changes the filter geometry, not the displayed image’s rotation.

**Available options:** **Inherit Starting Filter**, **Off**, **On**.

**Example:** For an image upscaler based on EWA Lanczos, keep Inherit Starting Filter to retain its intended geometry. Compare explicit Off only as a deliberate filter-design experiment.

**Keep in mind:** Frame mixers are temporal one-dimensional filters, so Polar is disabled for Custom: Frame Mixer.

<a id="scaling-custom-plane-downscaler-chroma-alpha"></a>

## Custom: Plane Downscaler (Chroma / Alpha)

<details>
<summary>Sources and implementation references</summary>

**Implementation sources:** [filter/menu definitions](https://github.com/mryx007/FrankyRenderer-Nightly/blob/ef470c973675d04eda21f89fde078d3d2d8e4c89/src/UI/Direct2DSettingsModel.h), [settings choices](https://github.com/mryx007/FrankyRenderer-Nightly/blob/ef470c973675d04eda21f89fde078d3d2d8e4c89/src/Settings/SettingsChoices.h). **Further reading:** [libplacebo options](https://libplacebo.org/options/).

</details>

<a id="scaling-custom-plane-downscaler-chroma-alpha-enable-custom-settings"></a>

### Enable Custom Settings

**Default:** Off. **Type:** On/Off switch.

Unlocks manual construction of this role’s filter. Enabling it copies/inherits a starting preset so you do not have to define a complete filter from nothing. The normal selector for this role is then disabled to avoid two competing definitions.

**Example:** Select a useful preset first, enable this header switch, then change one field. Turn it off to return to the stored starting preset.

**Keep in mind:** Only this filter role switches to Custom. Other image/plane/frame roles remain independent.

<a id="scaling-custom-plane-downscaler-chroma-alpha-starting-filter"></a>

### Starting Filter

**Default:** auto. **Type:** selection.

Selects the preset whose properties are inherited by the custom filter until you override them. It is a base configuration, not an extra filter pass added in front of the custom one.

**Available options:** **auto**, **none**, **box**, **hermite**, **bilinear**, **bicubic**, **gaussian**, **catmull_rom**, **mitchell**, **lanczos**.

**Example:** Choose lanczos as the starting point, then change Radius if supported. Unchanged fields continue to use the preset’s values.

**Keep in mind:** Changing the starting preset can change inherited defaults. Use the reset control on a field to return that field to inherited behavior.

<a id="scaling-custom-plane-downscaler-chroma-alpha-kernel"></a>

### Kernel

**Default:** auto. **Type:** selection.

Chooses the mathematical reconstruction function that assigns weights to samples. Auto inherits the starting preset. None removes an explicit kernel choice where the library permits it. The long list contains building blocks, not a list of equally sensible presets.

**Available options:** **auto**, **none**, **box**, **dirichlet**, **triangle**, **cosine**, **hann**, **hanning**, **hamming**, **welch**, **kaiser**, **blackman**, **bohman**, **gaussian**, **quadratic**, **quadric**, **sinc**, **jinc**, **sphinx**, **cubic**, **hermite**, **bicubic**, **bcspline**, **catmull_rom**, **mitchell**, **robidoux**, **robidouxsharp**, **spline16**, **spline36**, **spline64**, **oversample**.

**Example:** Keep Auto while learning Custom controls. For a controlled experiment, select a cubic family and compare it with a sinc-based starting preset on a line pattern.

**Keep in mind:** A function may not support radius changes or tunable parameters. The UI disables unsupported controls; mixing arbitrary kernel/window choices can produce poor results.

<a id="scaling-custom-plane-downscaler-chroma-alpha-window"></a>

### Window

**Default:** auto. **Type:** selection.

Selects a weighting envelope applied to a reconstruction kernel. A window can taper the outer samples of a kernel, changing sharpness and ringing. Auto inherits the preset’s window; none removes that extra windowing.

**Available options:** **auto**, **none**, **box**, **dirichlet**, **triangle**, **cosine**, **hann**, **hanning**, **hamming**, **welch**, **kaiser**, **blackman**, **bohman**, **gaussian**, **quadratic**, **quadric**, **sinc**, **jinc**, **sphinx**, **cubic**, **hermite**, **bicubic**, **bcspline**, **catmull_rom**, **mitchell**, **robidoux**, **robidouxsharp**, **spline16**, **spline36**, **spline64**, **oversample**.

**Example:** Compare an inherited window with none on a high-contrast edge. Inspect halos as well as apparent sharpness.

**Keep in mind:** This does not refer to the Windows desktop or player window. Some kernels are already self-contained; a random window is not necessarily an improvement.

<a id="scaling-custom-plane-downscaler-chroma-alpha-radius"></a>

### Radius

**Default:** 0. **Editable range:** 0–16. **Type:** decimal value.

Sets the support of a resizable reconstruction kernel: how far from the target position samples contribute. Larger support can retain or reconstruct different detail but costs more sampling and can increase ringing. The field is unavailable for fixed-support kernels.

**Example:** With a compatible lanczos-style base, compare Radius 2 and 3 on thin diagonal lines. Also watch for halos and check GPU render time.

**Keep in mind:** For an image/plane role this describes spatial support. For the Frame Mixer it describes temporal kernel support, not a literal pixel radius.

<a id="scaling-custom-plane-downscaler-chroma-alpha-clamp"></a>

### Clamp

**Default:** 0. **Editable range:** 0–1. **Type:** decimal value.

Reduces the contribution of negative filter weights. Negative weights help some sharp filters reconstruct edges, but can also create overshoot. More clamping tends to reduce ringing and soften the result.

**Example:** Compare Clamp 0 and 0.5 on white lettering against black. If outlines shrink but fine strokes also soften, you are seeing the intended trade-off.

**Keep in mind:** This is not RGB range clipping and is unrelated to HDR Clipping Protection.

<a id="scaling-custom-plane-downscaler-chroma-alpha-blur"></a>

### Blur

**Default:** 0. **Editable range:** 0–100. **Type:** decimal value.

Multiplies the filter width. Below 1 usually makes the reconstruction narrower/crisper; above 1 makes it broader/softer. Zero means the inherited/default filter behavior in this custom configuration.

**Example:** Compare 0.9 and 1.1 around the inherited value of 1, using both a detailed picture and a gradient. Keep changes small.

**Keep in mind:** A smaller number can cause aliasing or ringing. It does not undo motion blur that was recorded into the source.

<a id="scaling-custom-plane-downscaler-chroma-alpha-taper"></a>

### Taper

**Default:** 0. **Editable range:** 0–1. **Type:** decimal value.

Adjusts the flattened central region of a reconstruction kernel. It changes how the innermost samples are weighted relative to the outer part of the filter. This is an expert shape parameter.

**Example:** Compare the inherited value with a small increase such as 0.1 on a test pattern; inspect whether pixel centers/edges change rather than judging only overall sharpness.

**Keep in mind:** The result depends on the selected kernel. There is no universal Taper value that improves all films.

<a id="scaling-custom-plane-downscaler-chroma-alpha-anti-ringing"></a>

### Anti-Ringing

**Default:** 0. **Editable range:** 0–1. **Type:** decimal value.

Overrides anti-ringing for this custom filter. A nonzero value applies that filter-specific strength; zero inherits the global anti-ringing behavior in this implementation. It suppresses reconstruction overshoot rather than adding detail.

**Example:** If the global setting is 0.5, leaving this field at 0 inherits it. Enter a different nonzero value to test a special setting for this role.

**Keep in mind:** Zero here is not necessarily the same as disabling every anti-ringing stage. Check the global control and any anti-ringing shaders too.

<a id="scaling-custom-plane-downscaler-chroma-alpha-kernel-parameter-1"></a>

### Kernel Parameter 1

**Default:** 0. **Editable range:** -100–100. **Type:** decimal value.

Exposes the first parameter declared tunable by the selected kernel. The meaning is kernel-specific, so it is not a generic sharpness percentage. An unavailable field means that kernel does not expose this parameter.

**Example:** For a bicubic B/C family, parameter slots control its spline shape. Read the selected function’s definition before changing the first slot; reset it to compare with the inherited preset.

**Keep in mind:** Do not reuse values from a different kernel merely because the same field name appears.

<a id="scaling-custom-plane-downscaler-chroma-alpha-kernel-parameter-2"></a>

### Kernel Parameter 2

**Default:** 0. **Editable range:** -100–100. **Type:** decimal value.

Exposes the second tunable parameter of the selected kernel, if it has one. It works together with parameter 1 to define that function’s shape. A wide input range does not imply all values produce a stable or useful picture.

**Example:** With a two-parameter cubic function, change only the second slot and inspect both edge halos and soft detail. Use its individual reset before trying a different function.

**Keep in mind:** For functions without a second parameter this field is disabled.

<a id="scaling-custom-plane-downscaler-chroma-alpha-window-parameter-1"></a>

### Window Parameter 1

**Default:** 0. **Editable range:** -100–100. **Type:** decimal value.

Exposes the first tunable parameter of the selected window function. Its interpretation comes from that function; it may alter how quickly the outer kernel weights taper.

**Example:** If you select a tunable window such as Kaiser, begin with its inherited value and make a small change while viewing a high-contrast line pattern.

**Keep in mind:** Leave inherited values when there is no specific reason to redesign the filter envelope.

<a id="scaling-custom-plane-downscaler-chroma-alpha-window-parameter-2"></a>

### Window Parameter 2

**Default:** 0. **Editable range:** -100–100. **Type:** decimal value.

Exposes a second tunable window parameter only when the selected function actually provides one. It is separate from the two kernel parameters.

**Example:** If the field remains gray for your chosen window, that is expected. For a supported two-parameter window, compare one changed value with its reset value.

**Keep in mind:** The UI range is an input limit, not a recommendation or a universal unit.

<a id="scaling-custom-plane-downscaler-chroma-alpha-polar-ewa"></a>

### Polar (EWA)

**Default:** Inherit Starting Filter. **Type:** selection.

Chooses a two-dimensional polar/EWA-style reconstruction or a separable one-dimensional arrangement, or inherits the starting preset. This changes the filter geometry, not the displayed image’s rotation.

**Available options:** **Inherit Starting Filter**, **Off**, **On**.

**Example:** For an image upscaler based on EWA Lanczos, keep Inherit Starting Filter to retain its intended geometry. Compare explicit Off only as a deliberate filter-design experiment.

**Keep in mind:** Frame mixers are temporal one-dimensional filters, so Polar is disabled for Custom: Frame Mixer.

<a id="scaling-custom-frame-mixer"></a>

## Custom: Frame Mixer

<details>
<summary>Sources and implementation references</summary>

**Implementation sources:** [filter/menu definitions](https://github.com/mryx007/FrankyRenderer-Nightly/blob/ef470c973675d04eda21f89fde078d3d2d8e4c89/src/UI/Direct2DSettingsModel.h), [settings choices](https://github.com/mryx007/FrankyRenderer-Nightly/blob/ef470c973675d04eda21f89fde078d3d2d8e4c89/src/Settings/SettingsChoices.h). **Further reading:** [libplacebo options](https://libplacebo.org/options/).

</details>

<a id="scaling-custom-frame-mixer-enable-custom-settings"></a>

### Enable Custom Settings

**Default:** Off. **Type:** On/Off switch.

Unlocks manual construction of this role’s filter. Enabling it copies/inherits a starting preset so you do not have to define a complete filter from nothing. The normal selector for this role is then disabled to avoid two competing definitions.

**Example:** Select a useful preset first, enable this header switch, then change one field. Turn it off to return to the stored starting preset.

**Keep in mind:** Only this filter role switches to Custom. Other image/plane/frame roles remain independent.

<a id="scaling-custom-frame-mixer-starting-filter"></a>

### Starting Filter

**Default:** auto. **Type:** selection.

Selects the preset whose properties are inherited by the custom filter until you override them. It is a base configuration, not an extra filter pass added in front of the custom one.

**Available options:** **auto**, **none**, **oversample**, **hermite**, **linear**, **cubic**.

**Example:** Choose lanczos as the starting point, then change Radius if supported. Unchanged fields continue to use the preset’s values.

**Keep in mind:** Changing the starting preset can change inherited defaults. Use the reset control on a field to return that field to inherited behavior.

<a id="scaling-custom-frame-mixer-kernel"></a>

### Kernel

**Default:** auto. **Type:** selection.

Chooses the mathematical reconstruction function that assigns weights to samples. Auto inherits the starting preset. None removes an explicit kernel choice where the library permits it. The long list contains building blocks, not a list of equally sensible presets.

**Available options:** **auto**, **none**, **box**, **dirichlet**, **triangle**, **cosine**, **hann**, **hanning**, **hamming**, **welch**, **kaiser**, **blackman**, **bohman**, **gaussian**, **quadratic**, **quadric**, **sinc**, **jinc**, **sphinx**, **cubic**, **hermite**, **bicubic**, **bcspline**, **catmull_rom**, **mitchell**, **robidoux**, **robidouxsharp**, **spline16**, **spline36**, **spline64**, **oversample**.

**Example:** Keep Auto while learning Custom controls. For a controlled experiment, select a cubic family and compare it with a sinc-based starting preset on a line pattern.

**Keep in mind:** A function may not support radius changes or tunable parameters. The UI disables unsupported controls; mixing arbitrary kernel/window choices can produce poor results.

<a id="scaling-custom-frame-mixer-window"></a>

### Window

**Default:** auto. **Type:** selection.

Selects a weighting envelope applied to a reconstruction kernel. A window can taper the outer samples of a kernel, changing sharpness and ringing. Auto inherits the preset’s window; none removes that extra windowing.

**Available options:** **auto**, **none**, **box**, **dirichlet**, **triangle**, **cosine**, **hann**, **hanning**, **hamming**, **welch**, **kaiser**, **blackman**, **bohman**, **gaussian**, **quadratic**, **quadric**, **sinc**, **jinc**, **sphinx**, **cubic**, **hermite**, **bicubic**, **bcspline**, **catmull_rom**, **mitchell**, **robidoux**, **robidouxsharp**, **spline16**, **spline36**, **spline64**, **oversample**.

**Example:** Compare an inherited window with none on a high-contrast edge. Inspect halos as well as apparent sharpness.

**Keep in mind:** This does not refer to the Windows desktop or player window. Some kernels are already self-contained; a random window is not necessarily an improvement.

<a id="scaling-custom-frame-mixer-radius"></a>

### Radius

**Default:** 0. **Editable range:** 0–16. **Type:** decimal value.

Sets the support of a resizable reconstruction kernel: how far from the target position samples contribute. Larger support can retain or reconstruct different detail but costs more sampling and can increase ringing. The field is unavailable for fixed-support kernels.

**Example:** With a compatible lanczos-style base, compare Radius 2 and 3 on thin diagonal lines. Also watch for halos and check GPU render time.

**Keep in mind:** For an image/plane role this describes spatial support. For the Frame Mixer it describes temporal kernel support, not a literal pixel radius.

<a id="scaling-custom-frame-mixer-clamp"></a>

### Clamp

**Default:** 0. **Editable range:** 0–1. **Type:** decimal value.

Reduces the contribution of negative filter weights. Negative weights help some sharp filters reconstruct edges, but can also create overshoot. More clamping tends to reduce ringing and soften the result.

**Example:** Compare Clamp 0 and 0.5 on white lettering against black. If outlines shrink but fine strokes also soften, you are seeing the intended trade-off.

**Keep in mind:** This is not RGB range clipping and is unrelated to HDR Clipping Protection.

<a id="scaling-custom-frame-mixer-blur"></a>

### Blur

**Default:** 0. **Editable range:** 0–100. **Type:** decimal value.

Multiplies the filter width. Below 1 usually makes the reconstruction narrower/crisper; above 1 makes it broader/softer. Zero means the inherited/default filter behavior in this custom configuration.

**Example:** Compare 0.9 and 1.1 around the inherited value of 1, using both a detailed picture and a gradient. Keep changes small.

**Keep in mind:** A smaller number can cause aliasing or ringing. It does not undo motion blur that was recorded into the source.

<a id="scaling-custom-frame-mixer-taper"></a>

### Taper

**Default:** 0. **Editable range:** 0–1. **Type:** decimal value.

Adjusts the flattened central region of a reconstruction kernel. It changes how the innermost samples are weighted relative to the outer part of the filter. This is an expert shape parameter.

**Example:** Compare the inherited value with a small increase such as 0.1 on a test pattern; inspect whether pixel centers/edges change rather than judging only overall sharpness.

**Keep in mind:** The result depends on the selected kernel. There is no universal Taper value that improves all films.

<a id="scaling-custom-frame-mixer-anti-ringing"></a>

### Anti-Ringing

**Default:** 0. **Editable range:** 0–1. **Type:** decimal value.

Overrides anti-ringing for this custom filter. A nonzero value applies that filter-specific strength; zero inherits the global anti-ringing behavior in this implementation. It suppresses reconstruction overshoot rather than adding detail.

**Example:** If the global setting is 0.5, leaving this field at 0 inherits it. Enter a different nonzero value to test a special setting for this role.

**Keep in mind:** Zero here is not necessarily the same as disabling every anti-ringing stage. Check the global control and any anti-ringing shaders too.

<a id="scaling-custom-frame-mixer-kernel-parameter-1"></a>

### Kernel Parameter 1

**Default:** 0. **Editable range:** -100–100. **Type:** decimal value.

Exposes the first parameter declared tunable by the selected kernel. The meaning is kernel-specific, so it is not a generic sharpness percentage. An unavailable field means that kernel does not expose this parameter.

**Example:** For a bicubic B/C family, parameter slots control its spline shape. Read the selected function’s definition before changing the first slot; reset it to compare with the inherited preset.

**Keep in mind:** Do not reuse values from a different kernel merely because the same field name appears.

<a id="scaling-custom-frame-mixer-kernel-parameter-2"></a>

### Kernel Parameter 2

**Default:** 0. **Editable range:** -100–100. **Type:** decimal value.

Exposes the second tunable parameter of the selected kernel, if it has one. It works together with parameter 1 to define that function’s shape. A wide input range does not imply all values produce a stable or useful picture.

**Example:** With a two-parameter cubic function, change only the second slot and inspect both edge halos and soft detail. Use its individual reset before trying a different function.

**Keep in mind:** For functions without a second parameter this field is disabled.

<a id="scaling-custom-frame-mixer-window-parameter-1"></a>

### Window Parameter 1

**Default:** 0. **Editable range:** -100–100. **Type:** decimal value.

Exposes the first tunable parameter of the selected window function. Its interpretation comes from that function; it may alter how quickly the outer kernel weights taper.

**Example:** If you select a tunable window such as Kaiser, begin with its inherited value and make a small change while viewing a high-contrast line pattern.

**Keep in mind:** Leave inherited values when there is no specific reason to redesign the filter envelope.

<a id="scaling-custom-frame-mixer-window-parameter-2"></a>

### Window Parameter 2

**Default:** 0. **Editable range:** -100–100. **Type:** decimal value.

Exposes a second tunable window parameter only when the selected function actually provides one. It is separate from the two kernel parameters.

**Example:** If the field remains gray for your chosen window, that is expected. For a supported two-parameter window, compare one changed value with its reset value.

**Keep in mind:** The UI range is an input limit, not a recommendation or a universal unit.

<a id="scaling-custom-frame-mixer-polar-ewa"></a>

### Polar (EWA)

**Default:** Inherit Starting Filter. **Type:** selection.

Chooses a two-dimensional polar/EWA-style reconstruction or a separable one-dimensional arrangement, or inherits the starting preset. This changes the filter geometry, not the displayed image’s rotation.

**Available options:** **Inherit Starting Filter**, **Off**, **On**.

**Example:** For an image upscaler based on EWA Lanczos, keep Inherit Starting Filter to retain its intended geometry. Compare explicit Off only as a deliberate filter-design experiment.

**Keep in mind:** Frame mixers are temporal one-dimensional filters, so Polar is disabled for Custom: Frame Mixer.


---

[← Processing](https://github.com/mryx007/FrankyRenderer/wiki/Processing) · [Black Bars / Zoom →](https://github.com/mryx007/FrankyRenderer/wiki/Black-Bars-and-Zoom)
