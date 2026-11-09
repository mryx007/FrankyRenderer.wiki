[Home](https://github.com/mryx007/FrankyRenderer/wiki/Home) · [Using the menu](https://github.com/mryx007/FrankyRenderer/wiki/Using-the-menu) · [Sources](https://github.com/mryx007/FrankyRenderer/wiki/Sources)

Spatial filters, Smooth Motion, RTX VSR and custom filters.

**On this page**

- [Choosing a filter: a practical guide](#choosing-a-filter)
- [Filters](#scaling-filters)
- [RTX Video Super Resolution](#scaling-rtx-video-super-resolution)
- [Custom: Image Upscaler](#scaling-custom-image-upscaler)
- [Custom: Image Downscaler](#scaling-custom-image-downscaler)
- [Custom: Plane Upscaler (Chroma / Alpha)](#scaling-custom-plane-upscaler-chroma-alpha)
- [Custom: Plane Downscaler (Chroma / Alpha)](#scaling-custom-plane-downscaler-chroma-alpha)
- [Custom: Frame Mixer](#scaling-custom-frame-mixer)

---

<a id="choosing-a-filter"></a>

## Choosing a filter: a practical guide

**If you just want a sensible starting point:** keep **auto**. If you want to compare alternatives, use the situations below. These are practical starting suggestions for FrankyRenderer, not official quality rankings or results measured on your GPU.

### First, choose the correct field

| What is happening? | Which field matters? | Example |
| --- | --- | --- |
| The picture is enlarged | **Image Upscaler** | A 1920×1080 video filling a 3840×2160 video area. |
| The picture is reduced | **Image Downscaler** | A 3840×2160 video shown in a 1920×1080 video area. |
| Subsampled color is reconstructed | **Plane Upscaler (Chroma / Alpha)** | A 4:2:0 movie can need color reconstruction even at the picture's original size. |
| Frames are mixed across time | **Frame Mixer** | Smooth Motion adapting a 24 fps film to a 60 Hz display. This is separate from spatial sharpness. |

Use the **actual video area**, not just the screen resolution. A 1080p movie in a small window on a 4K TV might be reduced, not enlarged. At genuine 1:1 image size, the image upscaler normally has nothing to do; a chroma filter can still matter.

### Quick starting choices

| Situation | Start by comparing | What to inspect |
| --- | --- | --- |
| Ordinary live-action movie, 1080p → 4K | **auto**, then **lanczos** | Hair, clothing, faces and outlines around bright objects. |
| More GPU headroom; looking for a crisper enlargement | **ewa_lanczossharp** against **lanczos** | Whether useful fine structure improves, or noise and outlines merely become stronger. |
| Low-power GPU, or expensive processing already enabled | **bilinear** or **bicubic** | Whether playback stays smooth and the extra softness is acceptable. |
| Grainy, compressed or already over-sharpened material | **bicubic** against **lanczos** | Whether the sharper choice emphasizes grain, block edges or existing halos. A scaler is not a denoiser. |
| 4K → 1080p reduction | **mitchell** against **lanczos** | Roof tiles, railings and patterned clothing during motion. Keep downscale anti-aliasing enabled. |
| Deliberately pixelated artwork or old game recordings | **nearest** or **oversample** | Whether you want hard pixel blocks or slightly blended block boundaries. |
| Chroma quality comparison on an ordinary 4:2:0 movie | **auto**, then **ewa_lanczos** | Colored edges and fine red/blue detail. **bilinear** is a useful low-cost comparison. |

There is no special “HDR scaler” in this list. HDR brightness handling belongs to tone mapping; scale filters decide how samples are reconstructed. Do not choose a filter just because its name contains **sharpest**.

<a id="approximate-gpu-cost"></a>

### Approximate GPU cost

These are **relative estimates for the conventional spatial filters**, with their normal preset settings and comparable input/output sizes. They are not benchmarks, quality scores or minimum graphics-card specifications. The grouping follows the relative speed descriptions in the [libplacebo scaling reference](https://libplacebo.org/options/#scaling); the five cost labels are a practical editorial simplification.

| Method | Approximate GPU cost | How to read it |
| --- | --- | --- |
| **auto** | Depends on the selected default | Inherits a real filter's workload. |
| **none** | Very low or inherited | Basic upscaling sampling; other roles can inherit filtering. |
| **custom** | Variable | Depends on kernel, radius, window and other parameters. |
| **nearest** | Very low | A lightweight pixel-oriented choice. |
| **bilinear** | Very low | A useful low-cost baseline. |
| **oversample** | Very low | Spatial use; temporal use is discussed separately. |
| **box** | Very low | Simple reduction reference. |
| **hermite** | Low | Fast spatial filtering. |
| **bicubic** | Low | A relatively inexpensive reconstruction. |
| **gaussian** | Low | A relatively inexpensive smoothing choice. |
| **catmull_rom** | Medium | More work than the simplest sampling choices. |
| **mitchell** | Medium | A useful reduction comparison. |
| **lanczos** | Medium | A detailed-image baseline with moderate relative cost. |
| **ewa_lanczos** | High | More demanding two-dimensional reconstruction. |
| **ewa_lanczossharp** | High | The sharper EWA alternative. |
| **ewa_lanczos4sharpest** | Very high | The most demanding preset in this comparison. |

**Very low / Low:** useful candidates when GPU headroom is limited. **Medium:** alternatives to compare when the simpler choices look too soft. **High / Very high:** allow more headroom and check actual playback. Two methods in the same group are not guaranteed to take the same time; rankings can overlap or change between GPUs, scale factors and rendering paths.

**What changes the real workload?**

- **Output size:** filling a 4K screen generally costs more than a small 1080p window. A 4K image contains four times as many pixels as 1080p, but that does not imply exactly four times the total GPU time.
- **Input size and reduction ratio:** filtering a large source into a much smaller area has different sampling needs from a modest enlargement. The cost category is a rough comparison, not a constant for every ratio.
- **Frame rate and Smooth Motion:** 60 fps provides less time per source frame than 24 fps. Smooth Motion can add output-frame work, so also consider the display/output cadence rather than judging load only from the movie's fps.
- **Other processing:** chroma reconstruction, HDR tone mapping, denoisers, debanding and additional shaders share the same GPU budget. RTX VSR and neural shader upscalers are separate workloads; their cost is not included in this table.
- **Custom settings and hardware:** a wider custom radius can increase sampling. Drivers, GPU architecture and the active implementation also affect timing.

**Practical example:** for a 1080p film enlarged to 4K, compare **lanczos (Medium)** with **ewa_lanczossharp (High)**. Keep the EWA option only if its visible change is useful and playback has comfortable headroom. If you then add several expensive shaders or switch to 60 fps material, reassess the same filter. An algorithm name alone cannot establish that an RTX 4090, or any other specific card, is required.

To compare on your system, disable extra upscalers/sharpeners, use the same moving scene and window size, and inspect **Ctrl+J GPU render timing** before and after changing one filter. Allow initial shader compilation and seeking to settle. Look at sustained timing, peaks and the actual picture; changing counters alone does not identify the scaler as the cause. If playback becomes unreliable, first try **lanczos**, then **bicubic** or **bilinear**, depending on the role and available choices.

### What the individual spatial choices look like

Expand a method for its typical use and a practical comparison.

<details>
<summary>auto — let the renderer choose</summary>

A good baseline when you do not want to tune filters. It does not analyze each film and decide which artistic appearance you prefer. **For example:** keep auto for normal viewing, then compare one manual option on the same scene if you have a specific concern.

</details>

<details>
<summary>none — role-dependent bypass or inheritance</summary>

This is not a “maximum fidelity” preset. For Image Upscaler it leaves basic GPU sampling; for Image Downscaler it inherits the upscaler; for the plane roles it inherits the corresponding image filter. **For example:** use none on the downscaler only if you deliberately want the image upscaler's filtering there too. Do not interpret none as “the image is never resized.”

</details>

<details>
<summary>custom — build your own filter</summary>

Custom is an editing mode, not an automatically superior algorithm. Start from a known preset and change one supported parameter. **For example:** only after choosing lanczos for a reason, compare a small radius adjustment. Beginners can leave this mode alone.

</details>

<details>
<summary>nearest — preserve hard pixel blocks</summary>

Each output position takes a nearby source sample rather than smoothly reconstructing a photographic surface. **Use it for:** intentionally pixelated graphics. **For example:** enlarge an old game's low-resolution image by a whole-number factor. On a film, inspect sloping roofs: blocky stair steps are usually a reason to choose another filter.

</details>

<details>
<summary>bilinear — inexpensive and smooth, with softer detail</summary>

A simple choice when processing cost matters more than crisp reconstruction. **For example:** enlarge a 720p video in a laptop window and compare small lettering with lanczos. If bilinear looks softer but avoids overload, that can be a useful trade-off; it is not the detailed-picture recommendation for every system.

</details>

<details>
<summary>oversample — a pixel-oriented compromise</summary>

In spatial scaling it keeps much of nearest's pixel-grid character, with blending at boundaries when the grids do not line up. **For example:** enlarge pixel art to a window size that is not an exact whole-number multiple. Compare with nearest for uneven block boundaries. Its Frame Mixer use has a different purpose, explained below.

</details>

<details>
<summary>bicubic — a smooth, relatively inexpensive comparison</summary>

Useful when a more aggressive reconstruction looks too harsh. The exact cubic preset matters; “bicubic” does not mean every cubic algorithm has the same appearance. **For example:** on an older, visibly processed TV episode, compare bicubic with lanczos and look at faces and lettering. Expect to weigh softer fine structure against a less aggressive look.

</details>

<details>
<summary>gaussian — deliberately smooth</summary>

Choose it when you want to explore a softer reconstruction rather than maximize apparent edge crispness. **For example:** compare a poor compressed source with gaussian and lanczos. If it looks calmer but loses hair or fabric detail, decide whether that loss is acceptable. It does not repair compression or replace a proper denoiser.

</details>

<details>
<summary>catmull_rom — a crisp cubic alternative</summary>

Worth comparing when a smoother cubic choice looks dull, but check high-contrast outlines. **For example:** inspect black lettering against a white sign. A bright/dark fringe beside each stroke is ringing, not extra original detail. If that becomes distracting, try mitchell when reducing, or a smoother available choice when enlarging.

</details>

<details>
<summary>lanczos — a useful detailed-image baseline</summary>

A practical first manual comparison for photographic material. **For example:** enlarge a 1080p scene with hair, brickwork and a bright window to a 4K video area. Compare it with bilinear. Keep the added structure only if edges stay natural; watch for light/dark outlines around hard boundaries.

</details>

<details>
<summary>ewa_lanczos — a more demanding two-dimensional reconstruction</summary>

An alternative for enlargement or color-plane reconstruction when you have processing headroom. **For example:** compare it with lanczos on a slowly moving sloped roof and colored diagonal lines. Judge the picture in motion as well as paused. The extra work is worthwhile only if you can see an improvement without timing problems.

</details>

<details>
<summary>ewa_lanczossharp — the crisper EWA comparison</summary>

Try this when ordinary EWA looks softer than you prefer. **For example:** enlarge a clean 1080p live-action shot to 4K and inspect hair and fine clothing. If grain becomes distracting or a face gains artificial outlines, return to the less aggressive option. Initially compare with extra sharpening shaders disabled.

</details>

<details>
<summary>ewa_lanczos4sharpest — an aggressive option to evaluate carefully</summary>

This preset includes anti-ringing in libplacebo, but its name is not a promise of the most faithful picture. **For example:** compare it with ewa_lanczossharp on a clean, detailed source and on a grainy one. Keep it only if the result is visibly preferable at your normal viewing distance and playback has enough headroom. It is not the default recommendation simply because the GPU is powerful.

</details>

<details>
<summary>box — a simple reduction reference</summary>

Useful as a low-complexity comparison when making an image smaller. **For example:** reduce a 4K scene with fine railings to 1080p, then compare box with mitchell. Inspect both retained structure and moving false patterns. Use the result to decide whether the simplest averaging is sufficient for that content.

</details>

<details>
<summary>hermite — a fast downscaling baseline</summary>

A useful option when reducing the image and keeping cost low. **For example:** show a 4K video in a smaller window, then compare hermite with mitchell on fine diagonal detail. Check for a less refined or blockier appearance rather than assuming that every fast averaging filter produces the same result.

</details>

<details>
<summary>mitchell — a balanced reduction comparison</summary>

Often a useful starting experiment for 4K → 1080p when you want a compromise between crispness and visible scaling artifacts. **For example:** compare with lanczos on a checked jacket during a camera pan. Choose the result that keeps useful structure without distracting outlines or crawling patterns; a sharper paused frame can be less pleasant in motion.

</details>

### Frame Mixer: a separate decision

These choices blend images across **time**, not neighboring image pixels. They need Smooth Motion to be active. They do not estimate new object positions like motion-compensated frame generation.

**Relative temporal-filter cost:** **none** avoids blending; **oversample** is a low-cost starting point; **hermite** and **linear** are low-to-medium alternatives within this temporal comparison; **cubic** can cost more because its temporal support can involve more frames. **auto** depends on the resolved choice, and **custom** on its parameters. These labels compare frame mixers with one another, not with the spatial-filter table. Overall Smooth Motion cost also depends on how often output frames are generated and which processing results can be cached.

| Choice | When to compare it | Example / trade-off |
| --- | --- | --- |
| **auto** | You want the renderer's temporal choice. | Start here before experimenting. |
| **none** | You deliberately want the nearest source frame instead of a blend. | Compare a 24 fps pan on a 60 Hz screen: cadence judder may be more visible, while blended contours are avoided. |
| **custom** | You are intentionally designing a temporal filter. | Leave this for advanced comparisons; spatial presets and temporal support are not interchangeable. |
| **oversample** | A first manual Smooth Motion comparison. | On 24 fps → 60 Hz, check the transition moments of a slow pan for smoother cadence and any blended edge. |
| **hermite** | You want to compare another weighted transition. | Watch a moving face or a sign; reject it if blended contours distract you. |
| **linear** | You want a straightforward neighboring-frame blend to compare. | Follow a moving hand: a smoother transition can also make double contours easier to notice. |
| **cubic** | You want to evaluate a broader temporal blend. | Compare motion smoothness against softness and overlapping contours; more blending is not automatically better. |

### A five-minute comparison you can repeat

1. Choose one clean scene with hair, fine texture and a hard bright/dark edge. Also use a short camera pan.
2. Make sure the source is actually enlarged or reduced. Temporarily disable extra sharpeners, neural upscalers and RTX VSR for a conventional image-filter comparison.
3. Compare **auto**, one low-cost choice and one sharper choice. Leave the other filter roles unchanged.
4. Inspect once paused, then during playback at normal viewing distance. Look for detail, halos, stair steps, shimmer and exaggerated grain.
5. Check Ctrl+J for processing load and new playback problems. Keep the simplest choice whose picture you prefer and that plays reliably.

**Reading basis:** the available roles and presets come from FrankyRenderer's menu definitions. The [libplacebo scaling reference](https://libplacebo.org/options/#scaling) describes their roles and relative cost; the [mpv scaler reference](https://mpv.io/manual/master/#options-scale) adds context for reconstruction and temporal mixing. The viewing exercises and starting choices above are editorial suggestions, not upstream benchmarks. mpv-specific switches should not be copied into FrankyRenderer.

---

Image filters reconstruct the main picture. Plane filters reconstruct subsampled chroma/alpha. Frame mixers work across time. These roles are separate; the best spatial filter is not automatically a suitable temporal filter.

<a id="scaling-filters"></a>

## Filters

<details>
<summary>Sources and implementation references</summary>

**Implementation sources:** [filter/menu definitions](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/UI/Direct2DSettingsModel.h), [settings choices](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Settings/SettingsChoices.h). **Further reading:** [libplacebo options](https://libplacebo.org/options/).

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

Selects Smooth Motion's temporal filter. It blends existing source pictures across time; it does not generate motion-compensated or AI intermediate frames. Auto uses the renderer default. Oversample blends at refresh boundaries; linear, hermite and cubic use different temporal weights. Clamped Mitchell (mitchell_clamp) is an additional temporal choice.

**Available options:** **auto**, **none**, **custom**, **oversample**, **hermite**, **linear**, **cubic**, **mitchell_clamp**.

**Example:** For a 24 fps film on a 60 Hz display, compare oversample and mitchell_clamp during a slow pan. Choose by the trade-off between cadence and blended contours.

**Keep in mind:** Smooth Motion must be enabled. Increasing a custom temporal radius uses more neighbouring pictures and can increase ghosting and buffering.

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


<a id="scaling-filters-present-in-advance"></a>

### Present in Advance

**Default:** Automatic. **Type:** selection.

Controls how many display refreshes ahead Smooth Motion may hand pictures to the display. More advance can absorb rendering spikes but adds latency. Automatic starts with the lowest advance and increases it after late pictures, returning toward one after a quiet period.

**Available options:** **Automatic**, **1 Refresh**, **2 Refreshes**, **3 Refreshes**, **4 Refreshes**.

**Example:** Keep Automatic first. If a demanding shader causes occasional misses, compare it with 2 Refreshes while watching both latency and the Drops counters.

**Keep in mind:** This is distinct from Max Frames in Flight. It does not reduce the GPU work needed to render a picture.



<a id="scaling-filters-oversample-threshold"></a>

### Oversample Threshold

**Default:** 0. **Editable range:** 0–0.5.

Avoids blending a second source picture when it contributes only a small share of one display refresh. A value of 0 retains all contributions; larger values can reduce double contours at the cost of a less exact blend.

**Example:** With the oversample mixer active, compare 0 with a small threshold on moving text and inspect both contours and cadence.

**Keep in mind:** The control is unavailable for mixers to which it does not apply, including Clamped Mitchell. It is not a transition duration or an optical-flow setting.


<a id="scaling-rtx-video-super-resolution"></a>

## RTX Video Super Resolution

RTX Video Super Resolution requests NVIDIA driver processing for enlargement. It is separate from RTX Video HDR, which converts SDR to HDR. See [HDR output](HDR-and-Color-Mapping#hdr-color-mapping-hdr-output-rtx-video-hdr) for that setting.

- **VSR needs enlargement.** At 960×540 → 960×540 the statistics can say native size; enlarge the video area to test VSR. HDR can still work at native size.
- Enable the matching RTX Video switches in the NVIDIA app as well as the renderer. When the app has the feature off, the renderer uses its ordinary processing and reports that state.
- Progressive NV12/P010 pictures can go to the driver directly, including complete pictures uploaded from CPU memory. Ctrl+J then reports **decoder picture** and **Chroma: NVIDIA driver (RTX)**. Other inputs use the prepared-picture path as needed.
- Driver quality/model settings are managed by NVIDIA. A successful request is not a promise about a visible improvement on every frame. Driver indicators can help confirm activation.
- VSR stays available when RTX HDR initialization fails. Ctrl+J distinguishes the HDR refusal from the remaining VSR path.

The current path retains processed pictures for Smooth Motion and preserves each picture's HDR10+ metadata for subsequent tone mapping. It does not repeatedly discard the cache just because neighbouring pictures have different dynamic metadata.

**Example:** Enlarge a 1080p SDR or HDR clip on a 4K display, compare VSR with ordinary scaling and inspect the RTX line. If the image is already the target size, the normal upscaler has no enlargement to perform.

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

**Implementation sources:** [filter/menu definitions](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/UI/Direct2DSettingsModel.h), [settings choices](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Settings/SettingsChoices.h). **Further reading:** [libplacebo options](https://libplacebo.org/options/).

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

**Implementation sources:** [filter/menu definitions](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/UI/Direct2DSettingsModel.h), [settings choices](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Settings/SettingsChoices.h). **Further reading:** [libplacebo options](https://libplacebo.org/options/).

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

**Implementation sources:** [filter/menu definitions](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/UI/Direct2DSettingsModel.h), [settings choices](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Settings/SettingsChoices.h). **Further reading:** [libplacebo options](https://libplacebo.org/options/).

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

**Implementation sources:** [filter/menu definitions](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/UI/Direct2DSettingsModel.h), [settings choices](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Settings/SettingsChoices.h). **Further reading:** [libplacebo options](https://libplacebo.org/options/).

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

**Implementation sources:** [filter/menu definitions](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/UI/Direct2DSettingsModel.h), [settings choices](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Settings/SettingsChoices.h). **Further reading:** [libplacebo options](https://libplacebo.org/options/).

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

Selects the temporal preset from which the custom Frame Mixer settings start. Parameters below override compatible parts of that preset.

**Available options:** **auto**, **none**, **oversample**, **hermite**, **linear**, **cubic**, **mitchell_clamp**.

**Example:** Choose a known temporal preset first, enable Custom Settings and change one supported parameter.

**Keep in mind:** Clamped Mitchell is listed as mitchell_clamp. Temporal filters are one-dimensional; Polar/EWA is not available for this role.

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
