**English** · [Deutsch](https://github.com/mryx007/FrankyRenderer/wiki/DE-Shaders)

[Home](https://github.com/mryx007/FrankyRenderer/wiki/Home) · [Using the menu](https://github.com/mryx007/FrankyRenderer/wiki/Using-the-menu) · [Sources](https://github.com/mryx007/FrankyRenderer/wiki/Sources)

The bundled shader chain and every exposed parameter.

**On this page**

- [Chain Controls](#shaders-chain-controls)
- [AMD CAS](#shaders-amd-cas)
- [FineDehalo](#shaders-finedehalo)
- [Anti-Ringing](#shaders-anti-ringing)
- [PixelClipper](#shaders-pixelclipper)
- [KrigBilateral](#shaders-krigbilateral)
- [CfL Prediction](#shaders-cfl-prediction)
- [NLMeans](#shaders-nlmeans)
- [Bilateral Denoise](#shaders-bilateral-denoise)
- [Chroma Denoise](#shaders-chroma-denoise)
- [hdeband](#shaders-hdeband)
- [neo-f3kdb](#shaders-neo-f3kdb)
- [Guided Detail Enhance](#shaders-guided-detail-enhance)
- [Clarity](#shaders-clarity)
- [FSRCNNX 2x](#shaders-fsrcnnx-2x)
- [AiUpscale Photo 2x](#shaders-aiupscale-photo-2x)
- [RAVU Zoom AR R2](#shaders-ravu-zoom-ar-r2)
- [Anime4K CNN 2x M](#shaders-anime4k-cnn-2x-m)
- [ArtCNN C4F16](#shaders-artcnn-c4f16)
- [CuNNy 2x12 DS](#shaders-cunny-2x12-ds)
- [SSimDownscaler](#shaders-ssimdownscaler)
- [SSimDownscaler_AR](#shaders-ssimdownscaler-ar)
- [DPID](#shaders-dpid)
- [RAVU Zoom R3](#shaders-ravu-zoom-r3)
- [RAVU Zoom AR R3](#shaders-ravu-zoom-ar-r3)
- [Shader list and custom files](#shaders-shader-list-and-custom-files)

---

Bundled shaders are optional processing stages. Start with All Off and enable one at a time. Some hooks run only for enlargement, reduction or subsampled color. Stage requirements still apply to the stored chain order. Multiple denoisers, debanders or sharpeners can compound their effects.

<a id="shaders-chain-controls"></a>

## Chain Controls

<details>
<summary>Sources and implementation references</summary>

**Implementation sources:** [shader catalog](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Settings/ShaderCatalog.h), [menu host](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/UI/Direct2DSettingsHost.cpp).

</details>

<a id="shaders-chain-controls-disable-all-shaders"></a>

### Disable All Shaders

**Default:** Action; no persistent numerical value. 

Turns off the whole bundled shader chain while retaining stored parameter overrides and the order. In the ordinary shader page this action is presented as All Off. It is a useful baseline comparison, not a reset of the renderer’s other processing groups.

**Example:** After trying several shaders, click All Off and compare the same shot. Built-in Debanding, Adaptive Sharpen and other renderer settings can still be active.

**Keep in mind:** To identify one shader’s effect, re-enable shaders individually rather than restoring a complicated chain all at once.

<a id="shaders-chain-controls-automatic-order"></a>

### Automatic Order

**Default** On. The renderer orders compatible shaders within each stage. Stages still determine when shaders run, such as cleanup, scaling or sharpening. Turn Automatic Order off to choose Chain Position manually where the control is available. Positions count only enabled shaders.

<a id="shaders-amd-cas"></a>

## AMD CAS

Adaptive contrast-based sharpening applied after image scaling. It can improve the impression of fine detail on a mildly soft image, but can also accentuate grain, ringing and compression. The bundled shader is a CAS-derived implementation; the name does not require an AMD GPU.

<details>
<summary>Sources and implementation references</summary>

**Implementation source:** [bundled shader](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Shaders/PlayKit/AMD_CAS_scl_RT.glsl). **Context:** [PlayKit shader documentation](https://github.com/hooke007/mpv_PlayKit/wiki/4_GLSL).

</details>

<a id="shaders-amd-cas-enabled"></a>

<a id="shaders-amd-cas-strength-str"></a>

### Strength (STR)

**Default:** 0.5. **Editable range:** 0–1. **Type:** decimal value.

Controls the amount of contrast-adaptive sharpening. CAS adapts its response to local image contrast, rather than applying the same fixed boost everywhere. More sharpening can reveal texture but also emphasize noise or produce an artificial outline.

**Example:** Compare 0.3 and 0.5 on a face and fabric. If pores, grain or lettering look harsh, reduce the value.

**Keep in mind:** Compare with the built-in Adaptive Sharpen disabled so the two effects do not conceal each other.

<a id="shaders-amd-cas-chain-position"></a>

### Chain Position

**Type:** position among the enabled shaders; the choices depend on the active chain.

Sets this shader's position among the shaders currently switched on. It is not the alphabetical row number in the list. Moving it shifts the enabled entries between the old and new positions. The shader's declared hook stage still determines where it can run.

**Example:** Enable two compatible effects, change one position and compare their interaction. Switching off an unrelated shader changes the visible position list.

**Keep in mind:** Reset Shader restores the selected shader's parameters; it does not reset the chain order.

<a id="shaders-finedehalo"></a>

## FineDehalo

Tries to reduce light/dark outlines around edges, using edge masks and a dehaloed image. It is for halos already visible in the input/processing chain, not general blur reduction. Excessive settings can remove thin real features.

<details>
<summary>Sources and implementation references</summary>

**Implementation source:** [bundled shader](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Shaders/PlayKit/FineDehalo_lite_RT.glsl). **Context:** [PlayKit shader documentation](https://github.com/hooke007/mpv_PlayKit/wiki/4_GLSL).

</details>

<a id="shaders-finedehalo-enabled"></a>

<a id="shaders-finedehalo-horizontal-radius-rx"></a>

### Horizontal Radius (RX)

**Default:** 2. **Editable range:** 1–4. **Type:** decimal value.

Sets the horizontal neighborhood used to identify and reduce halos around edges. Larger values address wider halos and can affect a wider area of genuine detail. This is a halo-removal radius, not an image enlargement factor.

**Example:** Start at 2. Increase the horizontal radius slightly only when an obvious halo remains outside a high-contrast line. Check thin lines afterwards.

**Keep in mind:** The two radii can differ, but keep them equal initially for a balanced comparison.

<a id="shaders-finedehalo-vertical-radius-ry"></a>

### Vertical Radius (RY)

**Default:** 2. **Editable range:** 1–4. **Type:** decimal value.

Sets the vertical neighborhood used to identify and reduce halos around edges. Larger values address wider halos and can affect a wider area of genuine detail. This is a halo-removal radius, not an image enlargement factor.

**Example:** Start at 2. Increase the vertical radius slightly only when an obvious halo remains outside a high-contrast line. Check thin lines afterwards.

**Keep in mind:** The two radii can differ, but keep them equal initially for a balanced comparison.

<a id="shaders-finedehalo-strong-edge-low-thmi"></a>

### Strong Edge Low (THMI)

**Default:** 80. **Editable range:** 0–255. **Type:** decimal value.

Lower threshold of the strong-edge mask. Values below this part of the transition are treated as weaker edges; the upper threshold completes the transition. The numbers use the shader’s 0–255 convention, not nits.

**Example:** Keep the upper threshold fixed and change the lower threshold slightly while inspecting the strong-mask debug view.

**Keep in mind:** Implementation-based explanation of the bundled FineDehalo variant. Start with its defaults rather than adjusting every mask parameter together.

<a id="shaders-finedehalo-strong-edge-high-thma"></a>

### Strong Edge High (THMA)

**Default:** 128. **Editable range:** 0–255. **Type:** decimal value.

Upper threshold of the strong-edge mask. Together with Strong Edge Low it controls which edges receive strong-edge treatment. It is not a clipping limit on the final picture.

**Example:** If fine texture is being classified as a major edge, inspect the mask before raising this threshold. Keep High above Low.

**Keep in mind:** Implementation-based explanation of the bundled FineDehalo variant. Start with its defaults rather than adjusting every mask parameter together.

<a id="shaders-finedehalo-light-edge-low-thlimi"></a>

### Light Edge Low (THLIMI)

**Default:** 50. **Editable range:** 0–255. **Type:** decimal value.

Lower threshold in the lighter-edge mask used to separate/protect edge structures during halo removal. It changes mask selection rather than globally increasing brightness.

**Example:** Use a bright line on a dark background. Make a small change and check whether genuine thin detail remains protected.

**Keep in mind:** Implementation-based explanation of the bundled FineDehalo variant. Start with its defaults rather than adjusting every mask parameter together.

<a id="shaders-finedehalo-light-edge-high-thlima"></a>

### Light Edge High (THLIMA)

**Default:** 100. **Editable range:** 0–255. **Type:** decimal value.

Upper threshold of the lighter-edge mask’s transition. Use it together with Light Edge Low; a reversed or collapsed interval is not a useful normal setup.

**Example:** Keep the default pair initially. If changing the pair, inspect both the picture and the available mask debug views.

**Keep in mind:** Implementation-based explanation of the bundled FineDehalo variant. Start with its defaults rather than adjusting every mask parameter together.

<a id="shaders-finedehalo-dark-halo-strength-str-d"></a>

### Dark Halo Strength (STR_D)

**Default:** 1. **Editable range:** 0–2. **Type:** decimal value.

Amount of correction for dark halos beside an edge. A dark halo is an unnaturally dark outline outside the original boundary. More correction can flatten legitimate edge contrast.

**Example:** Look beside a bright roof against the sky. Increase this only if a dark outline is actually present.

**Keep in mind:** Implementation-based explanation of the bundled FineDehalo variant. Start with its defaults rather than adjusting every mask parameter together.

<a id="shaders-finedehalo-bright-halo-strength-str-b"></a>

### Bright Halo Strength (STR_B)

**Default:** 1. **Editable range:** 0–2. **Type:** decimal value.

Amount of correction for bright halos. These can appear as light outlines after excessive sharpening or in already processed sources. It does not selectively reduce all HDR highlights.

**Example:** Look at a dark branch against a bright sky. Increase correction in small steps and stop if the branch becomes soft.

**Keep in mind:** Implementation-based explanation of the bundled FineDehalo variant. Start with its defaults rather than adjusting every mask parameter together.

<a id="shaders-finedehalo-low-sensitivity-sens-l"></a>

### Low Sensitivity (SENS_L)

**Default:** 50. **Editable range:** 0–100. **Type:** decimal value.

Adjusts the shader’s low-side sensitivity in the edge/mask processing. This is a mask-shaping control, not a general sharpening strength. Its practical effect depends on the other thresholds and the source.

**Example:** Leave 50 as a baseline. Compare a small change on the same paused halo edge and inspect the mask before keeping it.

**Keep in mind:** Implementation-based explanation of the bundled FineDehalo variant. Start with its defaults rather than adjusting every mask parameter together.

<a id="shaders-finedehalo-high-sensitivity-sens-h"></a>

### High Sensitivity (SENS_H)

**Default:** 50. **Editable range:** 0–100. **Type:** decimal value.

Adjusts the high-side sensitivity of the edge/mask processing. It interacts with the mask thresholds, so its effect cannot be described as a fixed percentage of halo removal.

**Example:** Change one sensitivity at a time around 50. Reject the change if the mask starts including normal texture.

**Keep in mind:** Implementation-based explanation of the bundled FineDehalo variant. Start with its defaults rather than adjusting every mask parameter together.

<a id="shaders-finedehalo-debug-view-debug"></a>

### Debug View (DEBUG)

**Default:** 0. **Editable range:** 0–4. **Type:** whole number.

Replaces normal output with intermediate information: 0 is the picture; 1 shows the outside mask; 2 the shrink/smooth intermediate; 3 edge detection; 4 the strong mask. These are diagnostic images, not viewing modes.

**Example:** Use 4 while adjusting Strong Edge Low/High, then return to 0 before judging the corrected film.

**Keep in mind:** Implementation-based explanation of the bundled FineDehalo variant. Start with its defaults rather than adjusting every mask parameter together.

<a id="shaders-finedehalo-chain-position"></a>

### Chain Position

**Type:** position among the enabled shaders; the choices depend on the active chain.

Sets this shader's position among the shaders currently switched on. It is not the alphabetical row number in the list. Moving it shifts the enabled entries between the old and new positions. The shader's declared hook stage still determines where it can run.

**Example:** Enable two compatible effects, change one position and compare their interaction. Switching off an unrelated shader changes the visible position list.

**Keep in mind:** Reset Shader restores the selected shader's parameters; it does not reset the chain order.

<a id="shaders-anti-ringing"></a>

## Anti-Ringing

Limits overshoot introduced by image enlargement. It operates at a scaling hook, so its usefulness depends on actual enlargement and the selected reconstruction filter. It does not replace every other anti-ringing control automatically.

<details>
<summary>Sources and implementation references</summary>

**Implementation source:** [bundled shader](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Shaders/PlayKit/kantiring_ms_RT.glsl). **Context:** [PlayKit shader documentation](https://github.com/hooke007/mpv_PlayKit/wiki/4_GLSL).

</details>

<a id="shaders-anti-ringing-enabled"></a>

<a id="shaders-anti-ringing-sample-taps-tap"></a>

### Sample Taps (TAP)

**Default:** 2. **Editable range:** 2–4. **Type:** whole number.

Changes the neighborhood sampled to estimate local image limits. A larger neighborhood changes what counts as an acceptable edge value and increases sampling work. It does not select a different main image scaler.

**Example:** Compare 2 and 3 on high-contrast text after scaling. Check whether bright/dark outlines improve without making the text dull.

**Keep in mind:** This shader is separate from the Global Anti-Ringing setting in Scaling.

<a id="shaders-anti-ringing-strength-str"></a>

### Strength (STR)

**Default:** 0.75. **Editable range:** 0–1. **Type:** decimal value.

Blends the anti-ringing correction into the image. Higher values constrain overshoot more strongly, potentially reducing the crispness produced by the scaler.

**Example:** Start with the bundled 0.75. Reduce it if fine detail loses contrast; increase only when visible edge halos remain.

**Keep in mind:** Do not assume that combining maximum shader correction with maximum scaler anti-ringing preserves more detail.

<a id="shaders-anti-ringing-chain-position"></a>

### Chain Position

**Type:** position among the enabled shaders; the choices depend on the active chain.

Sets this shader's position among the shaders currently switched on. It is not the alphabetical row number in the list. Moving it shifts the enabled entries between the old and new positions. The shader's declared hook stage still determines where it can run.

**Example:** Enable two compatible effects, change one position and compare their interaction. Switching off an unrelated shader changes the visible position list.

**Keep in mind:** Reset Shader restores the selected shader's parameters; it does not reset the chain order.

<a id="shaders-pixelclipper"></a>

## PixelClipper

Uses bounds derived from nearby source samples to constrain values after scaling. Separate controls address image enlargement, chroma reconstruction and reduction paths. It is intended to limit scaling overshoot, not to detect HDR scene peaks.

<details>
<summary>Sources and implementation references</summary>

**Implementation source:** [bundled shader](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Shaders/PlayKit/PixelClipper_RT.glsl). **Context:** [PlayKit shader documentation](https://github.com/hooke007/mpv_PlayKit/wiki/4_GLSL).

</details>

<a id="shaders-pixelclipper-enabled"></a>

<a id="shaders-pixelclipper-image-sampling-mode-taps-scale"></a>

### Image Sampling Mode (TAPS_scale)

**Default:** 0. **Editable range:** 0–1. **Type:** whole number.

Selects the sample neighborhood used to derive clipping limits: 0 uses the basic four-tap variant, while 1 selects the extended twelve-tap variant in this shader. This concerns the limit estimator, not the encoded chroma format.

**Example:** Compare 0 and 1 on a colored edge while the relevant scaling stage is active. Keep the variant that controls halos without weakening the edge.

**Keep in mind:** Implementation-based: applies to the image or chroma stage named in the label.

<a id="shaders-pixelclipper-chroma-sampling-mode-taps-cscale"></a>

### Chroma Sampling Mode (TAPS_cscale)

**Default:** 0. **Editable range:** 0–1. **Type:** whole number.

Selects the sample neighborhood used to derive clipping limits: 0 uses the basic four-tap variant, while 1 selects the extended twelve-tap variant in this shader. This concerns the limit estimator, not the encoded chroma format.

**Example:** Compare 0 and 1 on a colored edge while the relevant scaling stage is active. Keep the variant that controls halos without weakening the edge.

**Keep in mind:** Implementation-based: applies to the image or chroma stage named in the label.

<a id="shaders-pixelclipper-upscaling-limit-clip-scale"></a>

### Upscaling Limit (CLIP_scale)

**Default:** 0.8. **Editable range:** 0–1. **Type:** decimal value.

Controls the clipping correction for image enlargement. It constrains scaling overshoot relative to a sampled local neighborhood. Stronger limiting can remove ringing, but may also reduce an intentionally sharp reconstruction.

**Example:** Compare the default with a modestly lower value during image enlargement. Inspect thin high-contrast lines rather than using overall brightness as the test.

**Keep in mind:** A stage-specific parameter has little or no visible effect when that stage is not used. This is not HDR highlight clipping protection.

<a id="shaders-pixelclipper-chroma-limit-clip-cscale"></a>

### Chroma Limit (CLIP_cscale)

**Default:** 0.8. **Editable range:** 0–1. **Type:** decimal value.

Controls the clipping correction for chroma enlargement. It constrains scaling overshoot relative to a sampled local neighborhood. Stronger limiting can remove ringing, but may also reduce an intentionally sharp reconstruction.

**Example:** Compare the default with a modestly lower value during chroma enlargement. Inspect thin high-contrast lines rather than using overall brightness as the test.

**Keep in mind:** A stage-specific parameter has little or no visible effect when that stage is not used. This is not HDR highlight clipping protection.

<a id="shaders-pixelclipper-downscaling-limit-clip-dscale"></a>

### Downscaling Limit (CLIP_dscale)

**Default:** 1. **Editable range:** 0–1. **Type:** decimal value.

Controls the clipping correction for image reduction. It constrains scaling overshoot relative to a sampled local neighborhood. Stronger limiting can remove ringing, but may also reduce an intentionally sharp reconstruction.

**Example:** Compare the default with a modestly lower value during image reduction. Inspect thin high-contrast lines rather than using overall brightness as the test.

**Keep in mind:** A stage-specific parameter has little or no visible effect when that stage is not used. This is not HDR highlight clipping protection.

<a id="shaders-pixelclipper-chain-position"></a>

### Chain Position

**Type:** position among the enabled shaders; the choices depend on the active chain.

Sets this shader's position among the shaders currently switched on. It is not the alphabetical row number in the list. Moving it shifts the enabled entries between the old and new positions. The shader's declared hook stage still determines where it can run.

**Example:** Enable two compatible effects, change one position and compare their interaction. Switching off an unrelated shader changes the visible position list.

**Keep in mind:** Reset Shader restores the selected shader's parameters; it does not reset the chain order.

<a id="shaders-krigbilateral"></a>

## KrigBilateral

Reconstructs lower-resolution color information using the higher-resolution brightness image as a guide. This is useful for subsampled YUV sources whose colored edges are softer than their luminance edges. It does not reconstruct missing source luma detail.

<details>
<summary>Sources and implementation references</summary>

**Implementation source:** [bundled shader](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Shaders/PlayKit/KrigBilateral.glsl). **Context:** [PlayKit shader documentation](https://github.com/hooke007/mpv_PlayKit/wiki/4_GLSL).

</details>

<a id="shaders-krigbilateral-enabled"></a>

<a id="shaders-krigbilateral-chain-position"></a>

### Chain Position

**Type:** position among the enabled shaders; the choices depend on the active chain.

Sets this shader's position among the shaders currently switched on. It is not the alphabetical row number in the list. Moving it shifts the enabled entries between the old and new positions. The shader's declared hook stage still determines where it can run.

**Example:** Enable two compatible effects, change one position and compare their interaction. Switching off an unrelated shader changes the visible position list.

**Keep in mind:** Reset Shader restores the selected shader's parameters; it does not reset the chain order.

<a id="shaders-cfl-prediction"></a>

## CfL Prediction

Predicts/reconstructs chroma using relationships between luma and color in the source. It can improve color-edge structure in subsampled YUV, with a risk of transferring unsuitable luma structure into chroma. Its parameters are not general color-grading sliders.

<details>
<summary>Sources and implementation references</summary>

**Implementation source:** [bundled shader](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Shaders/PlayKit/CfL_Prediction_RT.glsl). **Context:** [PlayKit shader documentation](https://github.com/hooke007/mpv_PlayKit/wiki/4_GLSL).

</details>

<a id="shaders-cfl-prediction-enabled"></a>

<a id="shaders-cfl-prediction-chroma-offset-x-chroma-offset-x"></a>

### chroma offset x (chroma_offset_x)

**Default:** 0. **Editable range:** signed floating-point values, up to the technical float limit. This is not a practical tuning range. **Type:** decimal value.

Offsets the luma reference in the horizontal direction when predicting chroma. This can compensate for a real alignment mismatch, but also introduces a mismatch if the source was already correct. Values are offsets in the luma sampling coordinate calculation.

**Example:** Keep 0 initially. With a known alignment pattern, try a fractional change such as 0.25 and inspect red/blue edges. Undo it if edges separate.

**Keep in mind:** Implementation-based. The very large technical range exposed by the parameter is not a sensible adjustment recommendation; ordinary corrections are small fractions of a pixel.

<a id="shaders-cfl-prediction-chroma-offset-y-chroma-offset-y"></a>

### chroma offset y (chroma_offset_y)

**Default:** 0. **Editable range:** signed floating-point values, up to the technical float limit. This is not a practical tuning range. **Type:** decimal value.

Offsets the luma reference in the vertical direction when predicting chroma. This can compensate for a real alignment mismatch, but also introduces a mismatch if the source was already correct. Values are offsets in the luma sampling coordinate calculation.

**Example:** Keep 0 initially. With a known alignment pattern, try a fractional change such as 0.25 and inspect red/blue edges. Undo it if edges separate.

**Keep in mind:** Implementation-based. The very large technical range exposed by the parameter is not a sensible adjustment recommendation; ordinary corrections are small fractions of a pixel.

<a id="shaders-cfl-prediction-distance-coeff-distance-coeff"></a>

### distance coeff (distance_coeff)

**Default:** 2. **Editable range:** nonnegative floating-point values, up to the technical float limit. This is not a practical tuning range. **Type:** decimal value.

Controls how quickly reference weight falls with spatial distance. Higher values favor nearby samples more strongly; lower values let more distant samples contribute. It is part of a prediction weight, not a direct saturation control.

**Example:** Compare the default 2 with 3 on a colored line. Check small color detail and whether edge colors remain stable.

**Keep in mind:** Implementation-based: the weight includes an exponential of squared spatial distance.

<a id="shaders-cfl-prediction-intensity-coeff-intensity-coeff"></a>

### intensity coeff (intensity_coeff)

**Default:** 128. **Editable range:** nonnegative floating-point values, up to the technical float limit. This is not a practical tuning range. **Type:** decimal value.

Controls how strongly a brightness mismatch reduces reference weight. Higher values make the prediction more selective about luma similarity, which can help protect boundaries but changes how much evidence is averaged.

**Example:** Start at 128. Make a small proportional change on a colored edge with a brightness boundary and compare for color bleeding.

**Keep in mind:** Implementation-based: this coefficient acts on squared intensity differences, so it is not a linear percentage.

<a id="shaders-cfl-prediction-chain-position"></a>

### Chain Position

**Type:** position among the enabled shaders; the choices depend on the active chain.

Sets this shader's position among the shaders currently switched on. It is not the alphabetical row number in the list. Moving it shifts the enabled entries between the old and new positions. The shader's declared hook stage still determines where it can run.

**Example:** Enable two compatible effects, change one position and compare their interaction. Switching off an unrelated shader changes the visible position list.

**Keep in mind:** Reset Shader restores the selected shader's parameters; it does not reset the chain order.

<a id="shaders-nlmeans"></a>

## NLMeans

Reduces luminance noise by comparing similar image neighborhoods rather than merely blurring every pixel equally. It can preserve some repeated structure, but can be expensive and can remove film grain or make detail look synthetic.

<details>
<summary>Sources and implementation references</summary>

**Implementation source:** [bundled shader](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Shaders/PlayKit/nlmeans_luma_RT.glsl). **Context:** [PlayKit shader documentation](https://github.com/hooke007/mpv_PlayKit/wiki/4_GLSL).

</details>

<a id="shaders-nlmeans-enabled"></a>

<a id="shaders-nlmeans-reference-mode-ref"></a>

### Reference Mode (REF)

**Default:** 0. **Editable range:** 0–1. **Type:** whole number.

Selects the bundled shader’s internal reference/guide mode. 0 uses its baseline route; 1 enables an additional reference computation used by the denoiser. It does not load a clean comparison image or a second video.

**Example:** Compare 0 and 1 on low-light noise with NLMeans as the only denoiser. Watch both fine texture and processing time.

**Keep in mind:** Implementation-based. Treat this as an alternative guide mode, not a guarantee that 1 always means better quality.

<a id="shaders-nlmeans-chain-position"></a>

### Chain Position

**Type:** position among the enabled shaders; the choices depend on the active chain.

Sets this shader's position among the shaders currently switched on. It is not the alphabetical row number in the list. Moving it shifts the enabled entries between the old and new positions. The shader's declared hook stage still determines where it can run.

**Example:** Enable two compatible effects, change one position and compare their interaction. Switching off an unrelated shader changes the visible position list.

**Keep in mind:** Reset Shader restores the selected shader's parameters; it does not reset the chain order.

<a id="shaders-bilateral-denoise"></a>

## Bilateral Denoise

Separates and filters image structure using spatial proximity and brightness similarity. The bundled implementation processes luma/high-frequency detail, with separate distance and range controls. It aims to smooth noise without averaging freely across strong edges.

<details>
<summary>Sources and implementation references</summary>

**Implementation source:** [bundled shader](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Shaders/PlayKit/kBFDN_RT.glsl). **Context:** [PlayKit shader documentation](https://github.com/hooke007/mpv_PlayKit/wiki/4_GLSL).

</details>

<a id="shaders-bilateral-denoise-enabled"></a>

<a id="shaders-bilateral-denoise-sample-taps-tap"></a>

### Sample Taps (TAP)

**Default:** 5. **Editable range:** 1–9. **Type:** whole number.

Controls the reach of the sampled neighborhood. The shader loops around the center in both directions; a value of 5 does not mean only five total texture samples. Larger values can cost substantially more.

**Example:** Start at 5. Reduce it if GPU time becomes excessive, while checking whether the visible noise reduction actually changes.

**Keep in mind:** The two similarity controls also decide which samples contribute.

<a id="shaders-bilateral-denoise-ss-ss"></a>

### SS (SS)

**Default:** 0.8. **Editable range:** 0–10. **Type:** decimal value.

Spatial similarity width. Higher values allow farther samples to retain more weight; lower values concentrate the effect near the center. This controls the spatial weighting, not output sharpness directly.

**Example:** Compare 0.8 and 1.0 on a noisy flat wall. Check that small objects are still distinct.

**Keep in mind:** In this shader, zero SS or zero SR bypasses the denoising passes.

<a id="shaders-bilateral-denoise-sr-sr"></a>

### SR (SR)

**Default:** 0.1. **Editable range:** 0–1. **Type:** decimal value.

Range/intensity similarity width. Higher values let samples with larger brightness differences mix together. This can remove more noise but also blur boundaries or texture.

**Example:** Compare 0.1 with 0.05 on a face. A lower setting may preserve skin texture while leaving more noise.

**Keep in mind:** In this shader, zero SR or zero SS bypasses the denoising passes. This value is not in nits.

<a id="shaders-bilateral-denoise-chain-position"></a>

### Chain Position

**Type:** position among the enabled shaders; the choices depend on the active chain.

Sets this shader's position among the shaders currently switched on. It is not the alphabetical row number in the list. Moving it shifts the enabled entries between the old and new positions. The shader's declared hook stage still determines where it can run.

**Example:** Enable two compatible effects, change one position and compare their interaction. Switching off an unrelated shader changes the visible position list.

**Keep in mind:** Reset Shader restores the selected shader's parameters; it does not reset the chain order.

<a id="shaders-chroma-denoise"></a>

## Chroma Denoise

Reduces noise in the color channels. It targets colored speckles/blotches rather than all brightness grain. Strong filtering can smear fine color boundaries even when the luma still looks sharp.

<details>
<summary>Sources and implementation references</summary>

**Implementation source:** [bundled shader](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Shaders/PlayKit/kCCD_RT.glsl). **Context:** [PlayKit shader documentation](https://github.com/hooke007/mpv_PlayKit/wiki/4_GLSL).

</details>

<a id="shaders-chroma-denoise-enabled"></a>

<a id="shaders-chroma-denoise-threshold-thr"></a>

### Threshold (THR)

**Default:** 8. **Editable range:** 0–255. **Type:** decimal value.

Controls the chroma-noise threshold in the shader’s 0–255 convention. It is intended for unwanted color speckles or color variation, rather than primarily removing monochrome grain. Strong settings can smear small colored detail.

**Example:** Begin at 8. Compare a dark wall with color speckles and a small red object in the same shot. Reduce the threshold if the object loses color detail.

**Keep in mind:** Use the actual source: intentional color texture and chroma noise can resemble each other.

<a id="shaders-chroma-denoise-chain-position"></a>

### Chain Position

**Type:** position among the enabled shaders; the choices depend on the active chain.

Sets this shader's position among the shaders currently switched on. It is not the alphabetical row number in the list. Moving it shifts the enabled entries between the old and new positions. The shader's declared hook stage still determines where it can run.

**Example:** Enable two compatible effects, change one position and compare their interaction. Switching off an unrelated shader changes the visible position list.

**Keep in mind:** Reset Shader restores the selected shader's parameters; it does not reset the chain order.

<a id="shaders-hdeband"></a>

## hdeband

A separate shader-based debander that searches directional pixel runs and combines suitable samples with Gaussian weights. It is an alternative to built-in Debanding, not a mandatory second pass. Several abbreviated parameters are explained directly from the bundled shader because the UI does not expand them.

<details>
<summary>Sources and implementation references</summary>

**Implementation source:** [bundled shader](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Shaders/PlayKit/hdeband_rgb_RT.glsl). **Context:** [PlayKit shader documentation](https://github.com/hooke007/mpv_PlayKit/wiki/4_GLSL).

</details>

<a id="shaders-hdeband-enabled"></a>

<a id="shaders-hdeband-s-s"></a>

### S (S)

**Default:** 0. **Editable range:** 0–10. **Type:** decimal value.

Sets the spatial falloff of reference weights. Larger values reduce the contribution of distant samples more strongly. Zero removes this particular distance penalty; it does not disable the whole shader.

**Example:** Keep 0 for the initial comparison. Try a small positive value if the correction is spreading too far across a gradient.

**Keep in mind:** Implementation-based: this is a weighting coefficient, not a conventional strength slider.

<a id="shaders-hdeband-si-si"></a>

### SI (SI)

**Default:** 50. **Editable range:** 0–100. **Type:** decimal value.

Sets the intensity-difference falloff. Higher values are more selective about brightness similarity and reduce mixing between unlike samples. Lower values admit a wider brightness neighborhood.

**Example:** Compare 50 and 60 on a dark sky, checking whether bands remain and whether nearby detail is better protected.

**Keep in mind:** Implementation-based. Its interaction with run detection means a higher value need not simply mean more debanding.

<a id="shaders-hdeband-sr-sr"></a>

### SR (SR)

**Default:** 0. **Editable range:** 0–1. **Type:** decimal value.

Sets a floor for continuation of the directional search. Higher values allow the search to continue more readily beyond samples that fail the run test. This changes which references can contribute.

**Example:** Leave 0 initially. Try a small increase only after understanding the effect of Radius and Tolerance on the same gradient.

**Keep in mind:** Implementation-based; this is not the same SR parameter as Bilateral Denoise.

<a id="shaders-hdeband-sw-sw"></a>

### SW (SW)

**Default:** 5. **Editable range:** 0–10. **Type:** decimal value.

Sets the center/self sample’s weight. Higher values anchor the result more strongly to the original pixel, usually reducing how much surrounding samples can change it.

**Example:** Compare 5 and 6 if debanding is removing too much fine texture. Keep the smallest change that helps.

**Keep in mind:** Implementation-based. Zero removes this anchor and is not a general recommended quality setting.

<a id="shaders-hdeband-radius-radius"></a>

### Radius (RADIUS)

**Default:** 16. **Editable range:** 1–32. **Type:** whole number.

Controls how many outward search steps the shader can take. Sparsity changes the spacing of those steps, so this number is not by itself the maximum physical distance in pixels. More steps increase work.

**Example:** Start at 16. Compare 12 if performance is limited, then inspect broad gradients for remaining bands.

**Keep in mind:** Interpret Radius together with SPARSITY, rather than assuming Radius 16 always samples only 16 pixels away.

<a id="shaders-hdeband-sparsity-sparsity"></a>

### SPARSITY (SPARSITY)

**Default:** 2. **Editable range:** 0–10. **Type:** decimal value.

Controls gaps between successive reference positions. Larger values cover a wider area with the same number of search steps, rather than adding more densely spaced samples.

**Example:** At 2, the search positions are spaced farther apart than at 0. Compare these on broad bands and check for damage to narrow detail.

**Keep in mind:** Implementation-based: the sampled offset includes the step plus the integer part of step × sparsity.

<a id="shaders-hdeband-directions-directions"></a>

### DIRECTIONS (DIRECTIONS)

**Default:** 8. **Editable range:** 1–8. **Type:** whole number.

Selects how many search directions are used. The shader has up to eight cardinal/diagonal directions. Fewer directions reduce work but can make correction less uniform with image orientation.

**Example:** Keep 8 initially. If reducing it for performance, inspect both horizontal and diagonal gradients.

**Keep in mind:** The lower counts use a subset of the stored directions, not a continuously rotated symmetric pattern.

<a id="shaders-hdeband-run-start-run-start"></a>

### RUN START (RUN_START)

**Default:** 1. **Editable range:** 0–1. **Type:** whole number.

Chooses the initial state of the directional run detector. It affects how the first search samples are treated. It is not the switch that enables the shader.

**Example:** Keep the bundled 1. Compare 0 only on a fixed gradient while leaving Tolerance and the other controls unchanged.

**Keep in mind:** Implementation-based; an advanced algorithm-state parameter with no universal best alternative.

<a id="shaders-hdeband-tolerance-tolerance"></a>

### TOLERANCE (TOLERANCE)

**Default:** 0. **Editable range:** 0–0.1. **Type:** decimal value.

Sets how much adjacent sample variation can still count as a flat run. A larger tolerance accepts more small variation, potentially treating texture or noise as part of a band.

**Example:** Start at 0. Increase by a very small amount, such as 0.001, if the run detector is too strict, then check detail carefully.

**Keep in mind:** Implementation-based. This uses normalized shader values, not a percentage of screen brightness.

<a id="shaders-hdeband-chain-position"></a>

### Chain Position

**Type:** position among the enabled shaders; the choices depend on the active chain.

Sets this shader's position among the shaders currently switched on. It is not the alphabetical row number in the list. Moving it shifts the enabled entries between the old and new positions. The shader's declared hook stage still determines where it can run.

**Example:** Enable two compatible effects, change one position and compare their interaction. Switching off an unrelated shader changes the visible position list.

**Keep in mind:** Reset Shader restores the selected shader's parameters; it does not reset the chain order.

<a id="shaders-neo-f3kdb"></a>

## neo-f3kdb

A shader adaptation inspired by f3kdb/neo-f3kdb debanding. It compares several nearby references against average, maximum and opposite-pair tests before blending, with optional gradient-aware threshold adaptation and grain. Parameter scales belong to this port, not necessarily to an AviSynth plugin with a similar name.

<details>
<summary>Sources and implementation references</summary>

**Implementation source:** [bundled shader](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Shaders/PlayKit/neo_f3kdb_rgb_RT.glsl). **Context:** [PlayKit shader documentation](https://github.com/hooke007/mpv_PlayKit/wiki/4_GLSL).

</details>

<a id="shaders-neo-f3kdb-enabled"></a>

<a id="shaders-neo-f3kdb-range-range"></a>

### RANGE (RANGE)

**Default:** 15. **Editable range:** 1–64. **Type:** whole number.

Sets the spatial reach of randomly chosen reference samples. Larger ranges can address broader band structures but may cross real image boundaries.

**Example:** Start at 15. Compare a slightly smaller range on a gradient beside a face and check whether the boundary is protected.

**Keep in mind:** Range is different from the strength/threshold that decides whether a reference is accepted.

<a id="shaders-neo-f3kdb-grain-grain"></a>

### Grain (GRAIN)

**Default:** 0. **Editable range:** 0–1. **Type:** decimal value.

Adds synthetic grain as part of this shader. It can disguise remaining gradient steps, but it also changes a clean image and is not restored original film texture.

**Example:** Leave 0 for a clean baseline. If needed, try a small normalized value such as 0.001 and inspect at normal viewing size.

**Keep in mind:** The 0–1 scale is not the same scale as the built-in debander’s Grain setting. Large values can be extremely visible.

<a id="shaders-neo-f3kdb-grad-grad"></a>

### GRAD (GRAD)

**Default:** 0. **Editable range:** 0–1. **Type:** whole number.

Enables gradient-aware adjustment of the acceptance thresholds. It uses local gradient relationships to change how readily samples are accepted.

**Example:** Compare 0 and 1 on a smooth ramp that contains a genuine edge. Check whether band removal improves without softening the edge.

**Keep in mind:** Implementation-based; interacts with AB and AM.

<a id="shaders-neo-f3kdb-average-threshold-thr-avg"></a>

### Average Threshold (THR_AVG)

**Default:** 0.015. **Editable range:** 0–1. **Type:** decimal value.

Threshold for the difference between the center and the averaged references. Larger thresholds admit more differences, increasing correction and the risk of smoothing texture.

**Example:** Compare 0.015 and 0.01 on skin and a sky gradient. Use the lower value if pores or subtle texture disappear.

**Keep in mind:** If Combined Threshold is enabled, this value also supplies the other two thresholds.

<a id="shaders-neo-f3kdb-maximum-threshold-thr-max"></a>

### Maximum Threshold (THR_MAX)

**Default:** 0.015. **Editable range:** 0–1. **Type:** decimal value.

Threshold involving the most different reference sample. It helps prevent a very different neighbor from contributing to the correction.

**Example:** Keep the other thresholds fixed and lower this slightly if the filter starts crossing real edges.

**Keep in mind:** Combined Threshold overrides this with Average Threshold.

<a id="shaders-neo-f3kdb-middle-threshold-thr-mid"></a>

### Middle Threshold (THR_MID)

**Default:** 0.015. **Editable range:** 0–1. **Type:** decimal value.

Threshold for a paired-reference/second-difference test. It helps distinguish a smooth local relationship from a structure that should be preserved.

**Example:** Start at 0.015. Change slightly on a paused gradient with fine texture, then check playback as well.

**Keep in mind:** Implementation-based. Combined Threshold overrides this with Average Threshold.

<a id="shaders-neo-f3kdb-combined-threshold-thr-all"></a>

### Combined Threshold (THR_ALL)

**Default:** 0. **Editable range:** 0–1. **Type:** whole number.

Uses Average Threshold for the maximum and middle tests too. It links their numerical thresholds; it does not simply enable all tests or add their values together.

**Example:** Set 1 if you want to tune only Average Threshold. Set 0 to compare the three thresholds independently.

**Keep in mind:** The individually stored values remain useful when you return to separate thresholds.

<a id="shaders-neo-f3kdb-ab-ab"></a>

### AB (AB)

**Default:** 1.5. **Editable range:** 1–4. **Type:** decimal value.

Multiplier for the gradient-aware threshold boost. With gradient adaptation active, it changes how permissive the shader becomes where gradients meet its consistency test.

**Example:** Keep 1.5 initially. Change only after comparing GRAD off/on and deciding whether the adaptation helps.

**Keep in mind:** Implementation-based. This is not an output brightness multiplier.

<a id="shaders-neo-f3kdb-am-am"></a>

### AM (AM)

**Default:** 0.15. **Editable range:** 0–1. **Type:** decimal value.

Tolerance used when comparing gradient directions for the adaptive boost. It is an internal normalized comparison, not an angle entered in degrees.

**Example:** Keep 0.15 initially. Make small changes only while inspecting the same edge/gradient with GRAD active.

**Keep in mind:** Implementation-based; this parameter and AB have their intended role in gradient-aware operation.

<a id="shaders-neo-f3kdb-chain-position"></a>

### Chain Position

**Type:** position among the enabled shaders; the choices depend on the active chain.

Sets this shader's position among the shaders currently switched on. It is not the alphabetical row number in the list. Moving it shifts the enabled entries between the old and new positions. The shader's declared hook stage still determines where it can run.

**Example:** Enable two compatible effects, change one position and compare their interaction. Switching off an unrelated shader changes the visible position list.

**Keep in mind:** Reset Shader restores the selected shader's parameters; it does not reset the chain order.

<a id="shaders-guided-detail-enhance"></a>

## Guided Detail Enhance

Uses a guided-filter style separation of broad structure and local detail to enhance texture/contrast. The radius, regularization and subsampling affect that separation; Strength controls how much of the enhancement is blended back.

<details>
<summary>Sources and implementation references</summary>

**Implementation source:** [bundled shader](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Shaders/PlayKit/Fast_Guided_enh_rgb_RT.glsl). **Context:** [PlayKit shader documentation](https://github.com/hooke007/mpv_PlayKit/wiki/4_GLSL).

</details>

<a id="shaders-guided-detail-enhance-enabled"></a>

<a id="shaders-guided-detail-enhance-radius-rad"></a>

### Radius (RAD)

**Default:** 2. **Editable range:** 1–8. **Type:** whole number.

Sets the neighborhood of the guided-filter base. A wider base changes the scale of detail separated from it and increases the region considered.

**Example:** Compare 2 and 3 on fabric. Check whether larger structures become unnaturally outlined.

**Keep in mind:** This is detail enhancement, not a method for recovering information missing from the source.

<a id="shaders-guided-detail-enhance-regularization-eps"></a>

### Regularization (EPS)

**Default:** 0.004. **Editable range:** 0.001–0.1. **Type:** decimal value.

Controls how strongly the guided base follows local edges. A larger regularization makes the base smoother and less responsive to small variations, changing the extracted detail.

**Example:** Compare 0.004 and 0.006 while keeping Strength fixed. Inspect both texture and high-contrast boundaries.

**Keep in mind:** Implementation-based: EPS is a numerical regularizer, not a percentage of noise removal.

<a id="shaders-guided-detail-enhance-subsampling-subsam"></a>

### Subsampling (SUBSAM)

**Default:** 2. **Editable range:** 1–4. **Type:** whole number.

Changes the subsampling used in the guided-filter computation. Higher values trade spatial precision for less work in parts of the calculation.

**Example:** Start at 2. Compare 1 when checking fine structures, and watch GPU time as well as the image.

**Keep in mind:** More expensive is useful only if the visible result actually improves.

<a id="shaders-guided-detail-enhance-strength-str"></a>

### Strength (STR)

**Default:** 0.5. **Editable range:** 0–5. **Type:** decimal value.

Controls how much extracted detail is added back. Higher values can emphasize texture, noise and halos together.

**Example:** Compare 0.5 and 0.3 on faces. Stop increasing it before contours look artificially carved.

**Keep in mind:** Avoid combining multiple sharpeners while deciding what this one does.

<a id="shaders-guided-detail-enhance-chain-position"></a>

### Chain Position

**Type:** position among the enabled shaders; the choices depend on the active chain.

Sets this shader's position among the shaders currently switched on. It is not the alphabetical row number in the list. Moving it shifts the enabled entries between the old and new positions. The shader's declared hook stage still determines where it can run.

**Example:** Enable two compatible effects, change one position and compare their interaction. Switching off an unrelated shader changes the visible position list.

**Keep in mind:** Reset Shader restores the selected shader's parameters; it does not reset the chain order.

<a id="shaders-clarity"></a>

## Clarity

Adds a local-contrast look using blurred structure, tonal weighting and a selected blend mode. It can make an image look more three-dimensional or punchy, but is a creative processing effect rather than a neutral calibration tool.

<details>
<summary>Sources and implementation references</summary>

**Implementation source:** [bundled shader](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Shaders/PlayKit/eq_clarity_RT.glsl). **Context:** [PlayKit shader documentation](https://github.com/hooke007/mpv_PlayKit/wiki/4_GLSL).

</details>

<a id="shaders-clarity-enabled"></a>

<a id="shaders-clarity-radius-rad"></a>

### Radius (RAD)

**Default:** 4. **Editable range:** 1–5. **Type:** whole number.

Selects the blur-neighborhood preset used to isolate local contrast detail. The integer is a shader preset rather than a direct physical pixel radius.

**Example:** Compare 4 and 3 on a landscape. Check whether the effect stays local or starts making larger boundaries glow.

**Keep in mind:** Implementation-based; interacts with SHIFT.

<a id="shaders-clarity-shift-shift"></a>

### SHIFT (SHIFT)

**Default:** 2. **Editable range:** 1–5. **Type:** decimal value.

Multiplies sample offsets in the blur calculation, changing the spatial scale of the local-contrast effect. Larger offsets reach farther from each pixel.

**Example:** Compare 2 and 3 while keeping Radius fixed. Inspect edges around a face against the background.

**Keep in mind:** Implementation-based. It does not shift the displayed picture.

<a id="shaders-clarity-strength-str"></a>

### Strength (STR)

**Default:** 0.4. **Editable range:** 0–1. **Type:** decimal value.

Overall amount of local contrast enhancement. Clarity can make shapes and texture stand out, but strong settings can alter the intended soft appearance and emphasize compression.

**Example:** Compare 0.4 and 0.2 at normal viewing distance. Choose the lower setting if the image looks harsh.

**Keep in mind:** Shadow/highlight strength and tonal masks modify where the overall effect is applied.

<a id="shaders-clarity-shadow-strength-strd"></a>

### Shadow Strength (STRD)

**Default:** 0.4. **Editable range:** 0–1. **Type:** decimal value.

Controls the clarity contribution in darker regions. More correction can expose noise and disturb smooth dark gradients.

**Example:** Lower 0.4 if shadows become gritty while bright areas already look acceptable.

**Keep in mind:** This is local contrast in shadows, not the same as lifting the black level.

<a id="shaders-clarity-highlight-strength-strl"></a>

### Highlight Strength (STRL)

**Default:** 0. **Editable range:** 0–1. **Type:** decimal value.

Controls the contribution in bright regions. Highlights can show halos or excessive texture if local contrast is pushed too far.

**Example:** Keep the bundled 0 unless you have a specific reason to alter highlights; compare bright clouds carefully.

**Keep in mind:** It does not increase the display’s physical peak luminance.

<a id="shaders-clarity-bm-bm"></a>

### BM (BM)

**Default:** 3. **Editable range:** 1–7. **Type:** whole number.

Selects the blend formula: 1 Soft Light, 2 Overlay, 3 Hard Light, 4 Multiply, 5 Vivid Light, 6 Linear Light, 7 Addition. The numbers are modes, not levels of quality or strength.

**Example:** Start at 3, then compare 1 at the same strength. Recheck brightness and edges because blend modes can look substantially different.

**Keep in mind:** Implementation-based labels from the bundled shader.

<a id="shaders-clarity-cd-cd"></a>

### CD (CD)

**Default:** 50. **Editable range:** 0–255. **Type:** whole number.

Dark-side tonal-protection boundary in the shader’s 0–255 convention. The mask fades the effect in dark values relative to this boundary.

**Example:** Inspect the mask debug view while changing 50 slightly. Check that the deepest shadows remain protected.

**Keep in mind:** Implementation-based; not a code-value clipping limit on the final HDMI signal.

<a id="shaders-clarity-cl-cl"></a>

### CL (CL)

**Default:** 205. **Editable range:** 0–255. **Type:** whole number.

Light-side tonal-protection boundary. Values toward the bright end receive a faded effect relative to this boundary.

**Example:** Inspect the mask around bright clouds while changing 205 slightly. Return to the normal view before keeping the result.

**Keep in mind:** Implementation-based; this is not the HDR target peak.

<a id="shaders-clarity-debug-view-debug"></a>

### Debug View (DEBUG)

**Default:** 0. **Editable range:** 0–2. **Type:** whole number.

Selects 0 for the normal picture, 1 for the extracted clarity/detail intermediate, or 2 for the protection mask. A gray or unusual image in these modes is expected.

**Example:** Use 2 to understand CD/CL, then set 0 for normal playback.

**Keep in mind:** Diagnostic output should not be mistaken for a color-processing fault.

<a id="shaders-clarity-chain-position"></a>

### Chain Position

**Type:** position among the enabled shaders; the choices depend on the active chain.

Sets this shader's position among the shaders currently switched on. It is not the alphabetical row number in the list. Moving it shifts the enabled entries between the old and new positions. The shader's declared hook stage still determines where it can run.

**Example:** Enable two compatible effects, change one position and compare their interaction. Switching off an unrelated shader changes the visible position list.

**Keep in mind:** Reset Shader restores the selected shader's parameters; it does not reset the chain order.

<a id="shaders-fsrcnnx-2x"></a>

## FSRCNNX 2x

A neural luma-upscaling shader using a trained 2× reconstruction stage. It can provide a more detailed-looking enlargement than a simple interpolator. Its hook conditions decide when enlargement is sufficient to run, so the 2x name is not a promise that it activates for every window size.

<details>
<summary>Sources and implementation references</summary>

**Implementation source:** [bundled shader](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Shaders/PlayKit/FSRCNNX_x2_8_0_4_1.glsl). **Context:** [PlayKit shader documentation](https://github.com/hooke007/mpv_PlayKit/wiki/4_GLSL).

</details>

<a id="shaders-fsrcnnx-2x-enabled"></a>

<a id="shaders-fsrcnnx-2x-chain-position"></a>

### Chain Position

**Type:** position among the enabled shaders; the choices depend on the active chain.

Sets this shader's position among the shaders currently switched on. It is not the alphabetical row number in the list. Moving it shifts the enabled entries between the old and new positions. The shader's declared hook stage still determines where it can run.

**Example:** Enable two compatible effects, change one position and compare their interaction. Switching off an unrelated shader changes the visible position list.

**Keep in mind:** Reset Shader restores the selected shader's parameters; it does not reset the chain order.

<a id="shaders-aiupscale-photo-2x"></a>

## AiUpscale Photo 2x

A photo-oriented neural enlargement shader with an optional sharpen variant. It is intended for natural-image upscaling; it is separate from NVIDIA’s driver-based Super Resolution. Internal model reconstruction cannot guarantee recovery of the original high-resolution image.

<details>
<summary>Sources and implementation references</summary>

**Implementation source:** [bundled shader](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Shaders/PlayKit/AiUpscale_Fast_2x_Photo_RT.glsl). **Context:** [PlayKit shader documentation](https://github.com/hooke007/mpv_PlayKit/wiki/4_GLSL).

</details>

<a id="shaders-aiupscale-photo-2x-enabled"></a>

<a id="shaders-aiupscale-photo-2x-sharpen-sharp"></a>

### Sharpen (SHARP)

**Default:** 0. **Editable range:** 0–1. **Type:** whole number.

Selects the shader’s additional sharpening variant. It is a binary option, not the main 2× scale factor or a continuously variable sharpness setting.

**Example:** Compare 0 and 1 on a face and fine lettering at an enlarged size. Keep 0 if the sharper variant introduces outlines or rough texture.

**Keep in mind:** Avoid judging it while another strong sharpening shader is enabled.

<a id="shaders-aiupscale-photo-2x-chain-position"></a>

### Chain Position

**Type:** position among the enabled shaders; the choices depend on the active chain.

Sets this shader's position among the shaders currently switched on. It is not the alphabetical row number in the list. Moving it shifts the enabled entries between the old and new positions. The shader's declared hook stage still determines where it can run.

**Example:** Enable two compatible effects, change one position and compare their interaction. Switching off an unrelated shader changes the visible position list.

**Keep in mind:** Reset Shader restores the selected shader's parameters; it does not reset the chain order.

<a id="shaders-ravu-zoom"></a>

<a id="shaders-ravu-zoom-ar-r2"></a>

## RAVU Zoom AR R2

An adaptive image-enlargement shader from the RAVU family, with anti-ringing behavior in this bundled variant. Its purpose is reconstruction during scaling rather than denoising or changing HDR metadata.

<details>
<summary>Sources and implementation references</summary>

**Implementation source:** [bundled shader](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Shaders/PlayKit/ravu_zoom_ar_r2.glsl). **Context:** [PlayKit shader documentation](https://github.com/hooke007/mpv_PlayKit/wiki/4_GLSL).

</details>

<a id="shaders-ravu-zoom-enabled"></a>

<a id="shaders-ravu-zoom-chain-position"></a>


<a id="shaders-ravu-zoom-ar-r2-chain-position"></a>

### Chain Position

Selects this shader's position among the enabled effects. The available positions change with the active chain; hook-stage requirements still apply.

**Example:** Enable the shader in the list, then choose its position relative to the other enabled effects.


<a id="shaders-anime4k-cnn-2x-m"></a>

## Anime4K CNN 2x M

A medium CNN-based 2× upscaling stage intended for 2D animation. It is one specific bundled Anime4K shader, not the entire collection of Anime4K restoration/upscaling pipelines. It can strengthen drawn lines and change texture.

<details>
<summary>Sources and implementation references</summary>

**Implementation source:** [bundled shader](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Shaders/PlayKit/Anime4K_Upscale_CNN_x2_M.glsl). **Context:** [PlayKit shader documentation](https://github.com/hooke007/mpv_PlayKit/wiki/4_GLSL).

</details>

<a id="shaders-anime4k-cnn-2x-m-enabled"></a>

<a id="shaders-anime4k-cnn-2x-m-chain-position"></a>

### Chain Position

**Type:** position among the enabled shaders; the choices depend on the active chain.

Sets this shader's position among the shaders currently switched on. It is not the alphabetical row number in the list. Moving it shifts the enabled entries between the old and new positions. The shader's declared hook stage still determines where it can run.

**Example:** Enable two compatible effects, change one position and compare their interaction. Switching off an unrelated shader changes the visible position list.

**Keep in mind:** Reset Shader restores the selected shader's parameters; it does not reset the chain order.

<a id="shaders-artcnn-c4f16"></a>

## ArtCNN C4F16

An anime-oriented convolutional neural upscaler. The model variant trades GPU work and reconstruction behavior. Initial shader compilation can take noticeably longer than ordinary scaling; steady playback cost is a separate question.

<details>
<summary>Sources and implementation references</summary>

**Implementation source:** [bundled shader](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Shaders/PlayKit/ArtCNN_C4F16.glsl). **Context:** [PlayKit shader documentation](https://github.com/hooke007/mpv_PlayKit/wiki/4_GLSL).

</details>

<a id="shaders-artcnn-c4f16-enabled"></a>

<a id="shaders-artcnn-c4f16-chain-position"></a>

### Chain Position

**Type:** position among the enabled shaders; the choices depend on the active chain.

Sets this shader's position among the shaders currently switched on. It is not the alphabetical row number in the list. Moving it shifts the enabled entries between the old and new positions. The shader's declared hook stage still determines where it can run.

**Example:** Enable two compatible effects, change one position and compare their interaction. Switching off an unrelated shader changes the visible position list.

**Keep in mind:** Reset Shader restores the selected shader's parameters; it does not reset the chain order.

<a id="shaders-cunny-2x12-ds"></a>

## CuNNy 2x12 DS

A convolutional neural 2× upscaler with denoising in this bundled DS variant. It targets animation-like material and can alter both detail and grain/noise. It is not a universal replacement for every image scaler.

<details>
<summary>Sources and implementation references</summary>

**Implementation source:** [bundled shader](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Shaders/PlayKit/CuNNy_2x12_DS.glsl). **Context:** [PlayKit shader documentation](https://github.com/hooke007/mpv_PlayKit/wiki/4_GLSL).

</details>

<a id="shaders-cunny-2x12-ds-enabled"></a>

<a id="shaders-cunny-2x12-ds-chain-position"></a>

### Chain Position

**Type:** position among the enabled shaders; the choices depend on the active chain.

Sets this shader's position among the shaders currently switched on. It is not the alphabetical row number in the list. Moving it shifts the enabled entries between the old and new positions. The shader's declared hook stage still determines where it can run.

**Example:** Enable two compatible effects, change one position and compare their interaction. Switching off an unrelated shader changes the visible position list.

**Keep in mind:** Reset Shader restores the selected shader's parameters; it does not reset the chain order.

<a id="shaders-ssimdownscaler"></a>

## SSimDownscaler

Refines an image-reduction result using local structural statistics. It is relevant when the source is larger than the output. It works around the scaling stage rather than serving as a generic sharpen-everything toggle.

<details>
<summary>Sources and implementation references</summary>

**Implementation source:** [bundled shader](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Shaders/PlayKit/SSimDownscaler_RT.glsl). **Context:** [PlayKit shader documentation](https://github.com/hooke007/mpv_PlayKit/wiki/4_GLSL).

</details>

<a id="shaders-ssimdownscaler-enabled"></a>

<a id="shaders-ssimdownscaler-threshold-thr"></a>

<a id="shaders-ssimdownscaler-oversharp-thr"></a>

### Oversharp (THR)

**Default:** 0. **Editable range:** 0–1. **Type:** decimal value.

Adjusts the oversharpening-related term in the structural correction and the threshold used by its debug view. It is not a generic noise threshold. Increasing it changes local correction; it does not just make the warning more tolerant.

**Example:** Keep 0 initially. Compare a small value such as 0.05 while reducing a detailed image, checking thin lines and halos.

**Keep in mind:** Implementation-based: the correction contains a multiplier of 1 + THR; debug compares its factor with the same boundary.

<a id="shaders-ssimdownscaler-debug-view-debug"></a>

### Debug View (DEBUG)

**Default:** 0. **Editable range:** 0–1. **Type:** whole number.

0 shows the processed image. 1 highlights regions according to the shader’s correction factor: red and blue distinguish the two sides of its threshold. The colors are algorithm diagnostics, not measured image quality scores.

**Example:** Use 1 to locate strong correction, then return to 0 and decide whether those regions actually look better.

**Keep in mind:** Only relevant when the downscaling hooks run.

<a id="shaders-ssimdownscaler-chain-position"></a>

### Chain Position

**Type:** position among the enabled shaders; the choices depend on the active chain.

Sets this shader's position among the shaders currently switched on. It is not the alphabetical row number in the list. Moving it shifts the enabled entries between the old and new positions. The shader's declared hook stage still determines where it can run.

**Example:** Enable two compatible effects, change one position and compare their interaction. Switching off an unrelated shader changes the visible position list.

**Keep in mind:** Reset Shader restores the selected shader's parameters; it does not reset the chain order.

<a id="shaders-ssimdownscaler-ar"></a>

## SSimDownscaler_AR

The anti-ringing variant of SSimDownscaler is supplied in **shaders\Custom**. It limits overshoot near hard edges during reduction. Set its edge protection with [Global Anti-Ringing](Scaling#scaling-filters-global-anti-ringing). Compare both variants on high-contrast outlines at the same reduction ratio. The separate Oversharp (THR) setting controls added sharpening.

<a id="shaders-dpid"></a>

## DPID

Detail-preserving image downscaling. It weights samples according to their difference from a local reference, aiming to retain structures that simple averaging may lose. Strong weighting can alter the appearance rather than merely reproduce a smaller original.

<details>
<summary>Sources and implementation references</summary>

**Implementation source:** [bundled shader](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Shaders/PlayKit/DPID_RT.glsl). **Context:** [PlayKit shader documentation](https://github.com/hooke007/mpv_PlayKit/wiki/4_GLSL).

</details>

<a id="shaders-dpid-enabled"></a>

<a id="shaders-dpid-lbd-lbd"></a>

### LBD (LBD)

**Default:** 1. **Editable range:** 0–3. **Type:** decimal value.

Exponent controlling how strongly sample differences affect the detail-preserving weights. Zero gives uniform weights in this part of the calculation; larger values emphasize samples that differ more from the local reference.

**Example:** Compare 1 with 0 on a finely patterned object during downscaling. Try 1.5 only if it improves useful structure without excessive local contrast.

**Keep in mind:** Implementation-based. Higher is not automatically a more faithful reconstruction.

<a id="shaders-dpid-chain-position"></a>

### Chain Position

**Type:** position among the enabled shaders; the choices depend on the active chain.

Sets this shader's position among the shaders currently switched on. It is not the alphabetical row number in the list. Moving it shifts the enabled entries between the old and new positions. The shader's declared hook stage still determines where it can run.

**Example:** Enable two compatible effects, change one position and compare their interaction. Switching off an unrelated shader changes the visible position list.

**Keep in mind:** Reset Shader restores the selected shader's parameters; it does not reset the chain order.


<a id="shaders-ravu-zoom-r3"></a>

## RAVU Zoom R3

An R3 image-enlargement variant in the RAVU family.

Compare it with the AR R2 variant at the same output size. Judge diagonal edges, fine lines, ringing and GPU time. More model work does not guarantee a preferable picture on every source.



<a id="shaders-ravu-zoom-r3-chain-position"></a>

### Chain Position

Selects this shader's position among the enabled effects. The available positions change with the active chain; hook-stage requirements still apply.

**Example:** Enable the shader in the list, then choose its position relative to the other enabled effects.



<a id="shaders-ravu-zoom-ar-r3"></a>

## RAVU Zoom AR R3

The R3 image-enlargement variant with anti-ringing.

Compare it with the AR R2 variant at the same output size. Judge diagonal edges, fine lines, ringing and GPU time. More model work does not guarantee a preferable picture on every source.



<a id="shaders-ravu-zoom-ar-r3-chain-position"></a>

### Chain Position

Selects this shader's position among the enabled effects. The available positions change with the active chain; hook-stage requirements still apply.

**Example:** Enable the shader in the list, then choose its position relative to the other enabled effects.



<a id="shaders-shader-list-and-custom-files"></a>

## Shader list and custom files

The list is alphabetical. Switch shaders on and off in the list; the parameter panel no longer contains a second Enabled switch. All Off is a comparison baseline. Reset Shader resets the selected shader's parameters, while Chain Position controls enabled-chain order when manual ordering is available. If a shader takes time to compile, playback continues and Ctrl+J can show the shader as preparing.

## Adding your own shaders

Place mpv-format **.glsl** or **.hook** files in **shaders\Custom** beside FrankyRenderer.ax. They appear on the Shaders page with supported exposed parameters. Shader packs with an mpv **input.conf**, such as Anime4K packs, can provide one entry per mode: unpack the whole archive and retain its relative paths.

The package uses **shaders\PlayKit** for bundled shaders and **shaders\Custom** for your own. Bundled files you do not need can be removed from PlayKit and then leave the list. Keep a backup so you can restore them; a future package update may supply bundled files again.

Only files and parameters the renderer can parse are exposed. Adding a file does not guarantee that its hook conditions apply to the current video. Boolean shader parameters are shown as switches. Custom shader inventories depend on your files, so there is no fixed complete list in this guide.

**Example:** Add one shader or one complete pack, reopen the menu, enable one entry and compare it alone. If Ctrl+J shows the shader is preparing, wait for compilation to finish before comparing the image. Multiple upscalers, denoisers and sharpeners can compound both GPU cost and visual changes.


---

[← Color Management](https://github.com/mryx007/FrankyRenderer/wiki/Color-Management) · [Sources →](https://github.com/mryx007/FrankyRenderer/wiki/Sources)
