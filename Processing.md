[Home](https://github.com/mryx007/FrankyRenderer/wiki/Home) · [Using the menu](https://github.com/mryx007/FrankyRenderer/wiki/Using-the-menu) · [Sources](https://github.com/mryx007/FrankyRenderer/wiki/Sources)

Debanding, sharpening, deinterlacing and dithering.

**On this page**

- [Debanding](#processing-debanding)
- [Adaptive Sharpen](#processing-adaptive-sharpen)
- [Deinterlacing](#processing-deinterlacing)
- [Dithering](#processing-dithering)

---

Begin with a neutral baseline. Enable a correction to solve a visible problem, then check that the correction does not remove useful source texture or create a new artifact.

<a id="processing-debanding"></a>

## Debanding

<details>
<summary>Sources and implementation references</summary>

**Implementation sources:** [menu model](https://github.com/mryx007/FrankyRenderer-Nightly/blob/ef470c973675d04eda21f89fde078d3d2d8e4c89/src/UI/Direct2DSettingsModel.h), [renderer backend](https://github.com/mryx007/FrankyRenderer-Nightly/blob/ef470c973675d04eda21f89fde078d3d2d8e4c89/src/Renderer/Backend.cpp). **Further reading:** [libplacebo options](https://libplacebo.org/options/).

</details>

<a id="processing-debanding-debanding"></a>

### Debanding

**Default:** Off. **Type:** On/Off switch.

Enables the built-in gradient-cleanup stage. Banding means visible contour-like steps in a smooth transition, such as a blue sky or a dark wall. Debanding blends suitable nearby values to soften those steps. It can also remove genuine fine texture if pushed too far.

**Example:** Pause on a sky with visible bands, enable Debanding and compare the same frame. Start with the existing numeric defaults before increasing any strength controls.

**Keep in mind:** It cannot recover the original detail discarded by compression. Do not enable several debanding shaders at the same time while evaluating it.

<a id="processing-debanding-iterations"></a>

### Iterations

**Default:** 1. **Editable range:** 0–16. **Type:** whole number.

Controls how many debanding passes are used. Additional passes can attack stronger or broader contouring, but increase processing work and can soften small details. It has no effect when Debanding is off.

**Example:** Begin with 1. If a very smooth wall still has obvious steps, compare 2, then look closely at hair and skin to make sure fine detail is not being smoothed away.

**Keep in mind:** Use the smallest number that visibly helps. More passes are not automatically better.

<a id="processing-debanding-threshold"></a>

### Threshold

**Default:** 3. **Editable range:** 0–1000. **Type:** decimal value.

Controls how readily neighboring values are treated as candidates for smoothing. Raising it makes the debander less selective, which can remove stronger bands but also affect real shading and texture. This is an algorithm parameter, not a percentage of visible quality.

**Example:** Compare the default 3 with a modest value such as 4 on the same gradient. If the background improves but pores or fabric become waxy, reduce it.

**Keep in mind:** Adjust in small steps; the very large allowed range is not a recommended operating range.

<a id="processing-debanding-radius"></a>

### Radius

**Default:** 16. **Editable range:** 0–1000. **Type:** decimal value.

Defines how far the debander searches around a pixel, measured in pixels. A larger search area can address wider banding patterns, while also increasing the risk of blending unrelated detail.

**Example:** With Iterations at 1, compare Radius 16 with 24 on a broad dark gradient. Keep whichever improves the gradient without visibly smearing nearby edges.

**Keep in mind:** This radius belongs to the debander; it is unrelated to the Custom scaling Radius or a shader’s Radius.

<a id="processing-debanding-grain"></a>

### Grain

**Default:** 4. **Editable range:** 0–1000. **Type:** decimal value.

Adds a small noise component after built-in debanding. The noise can hide remaining contour boundaries and stop an extremely smooth result from looking plasticky. It is synthetic grain, not recovered camera grain.

**Example:** Compare the default amount with 0 on a clean sky. At 0 the image may look cleaner but remaining bands can become easier to notice.

**Keep in mind:** For an untouched clean source, leave Debanding off rather than enabling it solely to add noise. This is separate from output dithering.

<a id="processing-adaptive-sharpen"></a>

## Adaptive Sharpen

<details>
<summary>Sources and implementation references</summary>

**Implementation sources:** [menu model](https://github.com/mryx007/FrankyRenderer-Nightly/blob/ef470c973675d04eda21f89fde078d3d2d8e4c89/src/UI/Direct2DSettingsModel.h), [renderer backend](https://github.com/mryx007/FrankyRenderer-Nightly/blob/ef470c973675d04eda21f89fde078d3d2d8e4c89/src/Renderer/Backend.cpp). **Further reading:** [libplacebo options](https://libplacebo.org/options/).

</details>

<a id="processing-adaptive-sharpen-enhance-edges-and-details"></a>

### Enhance Edges and Details

**Default:** Off. **Type:** On/Off switch.

Enables the renderer’s adaptive sharpening stage. It increases local separation around suitable detail instead of simply increasing global contrast. It can make a slightly soft picture look clearer, but it cannot reconstruct detail that was never present.

**Example:** Try it on fine lettering or hair in a soft 1080p source. Compare at normal viewing distance, then check whether edge outlines or compression noise have become more obvious.

**Keep in mind:** Avoid combining it with several other sharpening shaders until you know what each stage contributes. The backend can bypass unsupported output representations.

<a id="processing-adaptive-sharpen-strength"></a>

### Strength

**Default:** 0.5. **Editable range:** 0–2. **Type:** decimal value.

Sets the amount of built-in adaptive sharpening. Zero removes the sharpening effect. Increasing it emphasizes edges and fine structures more strongly and can also emphasize noise or produce an overprocessed appearance.

**Example:** Begin around the stored default, then compare a lower value such as 0.25. If faces look harsh or text develops outlines, reduce the strength.

**Keep in mind:** A sharper-looking still frame is not necessarily a better moving picture; inspect grain and motion as well.

<a id="processing-deinterlacing"></a>

## Deinterlacing

<details>
<summary>Sources and implementation references</summary>

**Implementation sources:** [menu model](https://github.com/mryx007/FrankyRenderer-Nightly/blob/ef470c973675d04eda21f89fde078d3d2d8e4c89/src/UI/Direct2DSettingsModel.h), [renderer backend](https://github.com/mryx007/FrankyRenderer-Nightly/blob/ef470c973675d04eda21f89fde078d3d2d8e4c89/src/Renderer/Backend.cpp). **Further reading:** [libplacebo options](https://libplacebo.org/options/).

</details>

<a id="processing-deinterlacing-algorithm"></a>

### Algorithm

**Default:** Bwdif. **Type:** selection.

Selects how interlaced fields are reconstructed into complete progressive images. Off disables this stage; Bwdif and Yadif are motion-adaptive methods. Interlaced content stores alternating line sets captured at different times, which can show comb-like teeth during motion if displayed without proper processing.

| Option | Meaning |
| --- | --- |
| Off | Leaves deinterlacing disabled. Appropriate for genuinely progressive material. |
| Bwdif | A motion-adaptive field reconstruction option. Compare moving diagonals and fine lines on interlaced footage. |
| Yadif | An alternative motion-adaptive field reconstruction. Judge moving edges rather than a static still alone. |

**Example:** For an interlaced television recording, compare Bwdif and Yadif on a sideways-moving person or scrolling text. For a progressive Blu-ray film, this stage normally has nothing to deinterlace.

**Keep in mind:** Choosing a deinterlacer does not mean progressive films are supposed to be deinterlaced. Source flags and field order matter.

<a id="processing-deinterlacing-field-order"></a>

### Field Order

**Default:** Auto (Source Flags). **Type:** selection.

Determines which field is considered earlier in time. Auto follows the source’s field flags. Top Field First and Bottom Field First override that information for sources whose flags are incorrect.

**Available options:** **Auto (Source Flags)**, **Top Field First**, **Bottom Field First**.

**Example:** If an interlaced recording appears to jump forward and backward in tiny steps, compare the two explicit field orders. Return to Auto if neither improves a correctly flagged source.

**Keep in mind:** This setting is not image flipping, rotation or a choice of which half of the frame to display.

<a id="processing-dithering"></a>

## Dithering

<details>
<summary>Sources and implementation references</summary>

**Implementation sources:** [menu model](https://github.com/mryx007/FrankyRenderer-Nightly/blob/ef470c973675d04eda21f89fde078d3d2d8e4c89/src/UI/Direct2DSettingsModel.h), [renderer backend](https://github.com/mryx007/FrankyRenderer-Nightly/blob/ef470c973675d04eda21f89fde078d3d2d8e4c89/src/Renderer/Backend.cpp). **Further reading:** [libplacebo options](https://libplacebo.org/options/).

</details>

<a id="processing-dithering-algorithm"></a>

### Algorithm

**Default:** Blue Noise (recommended). **Type:** selection.

Chooses the pattern used to distribute output quantization error. Blue Noise emphasizes less visually intrusive high-frequency noise; Ordered uses a structured repeating pattern; Random uses a less structured random distribution; Off removes this dither stage.

| Option | Meaning |
| --- | --- |
| Blue Noise (recommended) | Uses a fine, spatially distributed pattern designed to make quantization less conspicuous. |
| Ordered Dithering | Uses a regular ordered pattern, which can become visible at deliberately low target depths. |
| Random Dithering | Uses random noise for the rounding distribution; its noise character differs from blue noise. |
| Off | Disables this dither stage. It does not disable debanding or all noise/grain from shaders. |

**Example:** Use a dark gray gradient. Compare Blue Noise and Off at a normal output bit depth, watching for smooth transitions rather than trying to find individual noisy pixels.

**Keep in mind:** Dithering works with General → Dither Target Bit Depth. It does not smooth motion or reduce compression noise.

<a id="processing-dithering-change-dither-for-every-frame"></a>

### Change Dither for Every Frame

**Default:** Off. **Type:** On/Off switch.

Changes the dither pattern over time instead of keeping it fixed. This can make a static pattern less visible, but may make fine noise appear to shimmer, particularly with intentionally low dither bit depths.

**Example:** Pause on a gradient and compare the temporal option on/off during actual playback. With a 4-bit target, the difference will be much easier to see than at 10 bits.

**Keep in mind:** If you see distracting moving grain, turn this off before changing unrelated sharpening or HDR settings.


---

[← General](https://github.com/mryx007/FrankyRenderer/wiki/General) · [Scaling →](https://github.com/mryx007/FrankyRenderer/wiki/Scaling)
