**English** · [Deutsch](https://github.com/mryx007/FrankyRenderer/wiki/DE-General)

[Home](https://github.com/mryx007/FrankyRenderer/wiki/Home) · [Using the menu](https://github.com/mryx007/FrankyRenderer/wiki/Using-the-menu) · [Sources](https://github.com/mryx007/FrankyRenderer/wiki/Sources)

Output precision, analysis and backgrounds.

**Current menu location:** General.

**On this page**

- [Output](#general-output)
- [Image Analysis](#general-image-analysis)
- [Background & Transparency](#general-background-transparency)
- [Display Mode](#general-display-mode)
- [Diagnostics](#general-diagnostics)
- [Appearance](#general-themes)

---

These settings concern output precision, presentation buffering, analysis overlays and the background around/behind the video. Output format, dither depth and the physical HDMI/display signal are related but separate.

<a id="general-output"></a>

## Output

<details>
<summary>Sources and implementation references</summary>

**Implementation sources:** [menu model](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/UI/Direct2DSettingsModel.h), [renderer backend](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Renderer/Backend.cpp).

</details>

<a id="general-output-output-texture-format"></a>

### Output Texture Format

**Default:** Auto (libplacebo). **Type:** selection.

Chooses the numerical precision of the final GPU image that is handed to the presentation stage. This is separate from the file’s encoded bit depth. A 10-bit output does not turn an 8-bit movie into a genuine 10-bit source, but can preserve finer gradients created during processing. Auto follows the renderer’s output selection; the explicit choices request a format rather than guaranteeing the entire display connection uses it.

**Available options:** **Auto (libplacebo)**, **8-bit Integer (SDR)**, **Prefer 10-bit Integer**, **Prefer 16-bit Float**.

**Example:** For a normal SDR film, begin with Auto. If you compare Prefer 10-bit Integer with 8-bit Integer, use a slow sky gradient and check both the picture and Ctrl+J.

**Keep in mind:** Prefer 16-bit Float is a processing/presentation format choice, not a claim that the TV receives a 16-bit signal. HDR signaling, GPU output depth and display capabilities are separate.

<a id="general-output-rgb-output-levels"></a>

### RGB Output Levels

**Default:** Auto (Output). **Type:** selection.

Sets the relationship between black, white and the numerical RGB signal range. PC Levels uses the full RGB range; TV Levels reserves the end regions. The important point is that renderer, graphics driver and display agree. This control is not a way to increase contrast intentionally.

**Available options:** **Auto (Output)**, **PC Levels (0–255)**, **TV Levels (16–235)**.

**Example:** If the renderer outputs limited range but the display interprets it as full range, black may look gray. If full range is interpreted as limited range, near-black and near-white detail may disappear. Use a black/white clipping pattern to check agreement.

**Keep in mind:** 0–255 and 16–235 describe 8-bit conventions. Higher bit depths use corresponding scaled ranges. Auto is the starting point when you do not know the complete signal chain.

<a id="general-output-dither-target-bit-depth"></a>

### Dither Target Bit Depth

**Default:** Auto (Output Texture). **Type:** selection.

Tells dithering how many output levels to target. Dithering distributes rounding errors as fine noise so smooth gradients are less likely to show visible steps. Auto derives the target from the output texture. This setting changes the quantization/dither target; it does not change the panel’s physical bit depth or add film detail.

**Available options:** **Auto (Output Texture)**, **4 Bit**, **5 Bit**, **6 Bit**, **8 Bit**, **10 Bit**, **12 Bit**, **16 Bit**.

**Example:** For a normal 10-bit output, use Auto or a matching 10-bit target. Selecting 4 Bit or 5 Bit deliberately creates a much coarser, grainier appearance; compare a dark sky before and after.

**Keep in mind:** 4/5-bit modes are intentional creative effects. They are not equivalent to a scanned film-grain layer and are usually unsuitable when accurate gradients are the goal.

<a id="general-output-max-frames-in-flight"></a>

### Max Frames in Flight

**Default:** 0. **Editable range:** 0–16. **Type:** whole number.

Limits how much GPU/presentation work can be buffered ahead. A longer queue can help absorb short scheduling variations, but increases the time between processing an image and seeing it. Zero retains the device default. It is not the number of video frames per second and does not create intermediate frames.

**Example:** Keep 0 initially. If investigating presentation behavior, compare 2 and 3 while watching the actual picture and queue/timing statistics, rather than changing several buffering controls at once.

**Keep in mind:** A larger number cannot fix a decoder or shader chain that consistently takes longer than the available frame time. This is an advanced timing setting, not a universal quality control.

<a id="general-image-analysis"></a>

## Image Analysis

<details>
<summary>Sources and implementation references</summary>

**Implementation sources:** [menu model](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/UI/Direct2DSettingsModel.h), [renderer backend](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Renderer/Backend.cpp).

</details>

<a id="general-image-analysis-image-analysis"></a>

### Image Analysis

**Default:** Off. **Type:** On/Off switch.

Enables the renderer’s picture-analysis overlay: a luminance waveform, brightness histogram, RGB parade, false-color before/after previews and a gray ramp. Before and after refer to the renderer’s color-mapping stages. These are samples of processed image data, not measurements made by a sensor on the physical screen. Subtitles are excluded from the samples.

**Example:** While tone mapping HDR to SDR, look at a bright window. The before waveform may extend far above the after waveform because highlights are compressed into the SDR target. Use the gray ramp to look for gradient steps.

**Keep in mind:** The waveform preserves horizontal image position; the histogram counts brightness levels; the parade separates red, green and blue. False color uses a legend: blue can simply mean a dark/low-luminance area. Temporal mixing can make before and after refer to different mixtures. SDR nit values are nominal.


<a id="general-image-analysis-statistics-in-video-area"></a>

<a id="general-image-analysis-statistics-text-size"></a>

### Statistics Text Size (%)

**Default** 100%. **Range** 50–200%. The value scales the automatic Ctrl+J text size and is stored per display.

Statistics and image-analysis overlays now appear on the picture. The former Statistics in Video Area setting has been removed.

<a id="general-background-transparency"></a>

## Background & Transparency

<details>
<summary>Sources and implementation references</summary>

**Implementation sources:** [menu model](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/UI/Direct2DSettingsModel.h), [renderer backend](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Renderer/Backend.cpp).

</details>

<a id="general-background-transparency-background-red"></a>

### Background Red

**Default:** 0. **Editable range:** 0–1. **Type:** decimal value.

Sets the red component of the renderer background, on a normalized scale from 0 to 1. The background is used for uncovered output areas and transparent pixels. It does not tint the opaque movie itself. The three channel values work together to define one background color.

**Example:** For a black surround, keep Red, Green and Blue at 0. To demonstrate the red component, set Red to 0.2 and the other two channels to 0, then view an uncovered border.

**Keep in mind:** If the image fills the output with opaque pixels, changing this value may have no visible effect.

<a id="general-background-transparency-background-green"></a>

### Background Green

**Default:** 0. **Editable range:** 0–1. **Type:** decimal value.

Sets the green component of the renderer background, on a normalized scale from 0 to 1. The background is used for uncovered output areas and transparent pixels. It does not tint the opaque movie itself. The three channel values work together to define one background color.

**Example:** For a black surround, keep Red, Green and Blue at 0. To demonstrate the green component, set Green to 0.2 and the other two channels to 0, then view an uncovered border.

**Keep in mind:** If the image fills the output with opaque pixels, changing this value may have no visible effect.

<a id="general-background-transparency-background-blue"></a>

### Background Blue

**Default:** 0. **Editable range:** 0–1. **Type:** decimal value.

Sets the blue component of the renderer background, on a normalized scale from 0 to 1. The background is used for uncovered output areas and transparent pixels. It does not tint the opaque movie itself. The three channel values work together to define one background color.

**Example:** For a black surround, keep Red, Green and Blue at 0. To demonstrate the blue component, set Blue to 0.2 and the other two channels to 0, then view an uncovered border.

**Keep in mind:** If the image fills the output with opaque pixels, changing this value may have no visible effect.

<a id="general-background-transparency-background-transparency"></a>

### Background Transparency

**Default:** 0. **Editable range:** 0–1. **Type:** decimal value.

Sets the alpha/transparency of the rendered background. Zero is opaque and one is fully transparent. Whether transparency can actually be displayed depends on how the player and presentation path use that alpha channel.

**Example:** With an ordinary movie and black letterbox borders, start at 0. Changing to 1 does not automatically reveal your desktop behind the player.

**Keep in mind:** This control changes rendered alpha. It does not make the Windows player window transparent.

<a id="general-background-transparency-corner-rounding"></a>

### Corner Rounding

**Default:** 0. **Editable range:** 0–1. **Type:** decimal value.

Rounds the corners of the rendered image. Increasing the value removes a larger curved area at each corner and exposes the background or transparent region there. This is a presentation effect rather than a correction to video quality.

**Example:** Compare 0 with 0.1 on a bright test image. At 0 the image retains square corners; a small positive setting produces a visibly rounded outline.

**Keep in mind:** Leave 0 when you want the complete rectangular frame preserved.

<a id="general-background-transparency-skip-target-clearing"></a>

### Skip Target Clearing

**Default:** Default (Off). **Type:** selection.

Allows uncovered parts of the output texture to be left uncleared instead of being filled predictably. It can avoid some clearing work, but parts not overwritten by the current video may retain old or undefined pixels.

**Available options:** **Default (Off)**, **Off**, **On**.

**Example:** Leave Default (Off) for normal playback. If experimenting, use a video with borders and move/resize the player; check whether stale rectangles appear.

**Keep in mind:** This is a performance/debugging trade-off. It does not improve the picture and can be unsafe visually when the video does not cover the whole output.

<a id="general-background-transparency-blend-against-tiles"></a>

### Blend Against Tiles

**Default:** Default (Off). **Type:** selection.

Composites transparent image regions over a checkerboard. It is a visual aid for seeing transparency, similar to the checkerboard in an image editor. The light/dark tile controls below define that checkerboard.

**Available options:** **Default (Off)**, **Off**, **On**.

**Example:** Use transparent source material or rounded corners, enable this control, and compare the newly visible checker pattern with a plain background.

**Keep in mind:** It does not recolor opaque video or turn encoded black movie bars into transparency.

<a id="general-background-transparency-light-tile-red"></a>

### Light Tile Red

**Default:** 0.93. **Editable range:** 0–1. **Type:** decimal value.

Sets the red channel of the light squares used by Blend Against Tiles. Values are normalized from 0 to 1. Equal red, green and blue values produce a neutral gray; unequal values tint that set of squares.

**Example:** To make the light squares neutral gray, set all three Light Tile channels to the same value. For example, 0.8 / 0.8 / 0.8 is brighter than 0.4 / 0.4 / 0.4.

**Keep in mind:** Only the checkerboard changes. These controls do not adjust the movie’s RGB balance.

<a id="general-background-transparency-light-tile-green"></a>

### Light Tile Green

**Default:** 0.93. **Editable range:** 0–1. **Type:** decimal value.

Sets the green channel of the light squares used by Blend Against Tiles. Values are normalized from 0 to 1. Equal red, green and blue values produce a neutral gray; unequal values tint that set of squares.

**Example:** To make the light squares neutral gray, set all three Light Tile channels to the same value. For example, 0.8 / 0.8 / 0.8 is brighter than 0.4 / 0.4 / 0.4.

**Keep in mind:** Only the checkerboard changes. These controls do not adjust the movie’s RGB balance.

<a id="general-background-transparency-light-tile-blue"></a>

### Light Tile Blue

**Default:** 0.93. **Editable range:** 0–1. **Type:** decimal value.

Sets the blue channel of the light squares used by Blend Against Tiles. Values are normalized from 0 to 1. Equal red, green and blue values produce a neutral gray; unequal values tint that set of squares.

**Example:** To make the light squares neutral gray, set all three Light Tile channels to the same value. For example, 0.8 / 0.8 / 0.8 is brighter than 0.4 / 0.4 / 0.4.

**Keep in mind:** Only the checkerboard changes. These controls do not adjust the movie’s RGB balance.

<a id="general-background-transparency-dark-tile-red"></a>

### Dark Tile Red

**Default:** 0.87. **Editable range:** 0–1. **Type:** decimal value.

Sets the red channel of the dark squares used by Blend Against Tiles. Values are normalized from 0 to 1. Equal red, green and blue values produce a neutral gray; unequal values tint that set of squares.

**Example:** To make the dark squares neutral gray, set all three Dark Tile channels to the same value. For example, 0.8 / 0.8 / 0.8 is brighter than 0.4 / 0.4 / 0.4.

**Keep in mind:** Only the checkerboard changes. These controls do not adjust the movie’s RGB balance.

<a id="general-background-transparency-dark-tile-green"></a>

### Dark Tile Green

**Default:** 0.87. **Editable range:** 0–1. **Type:** decimal value.

Sets the green channel of the dark squares used by Blend Against Tiles. Values are normalized from 0 to 1. Equal red, green and blue values produce a neutral gray; unequal values tint that set of squares.

**Example:** To make the dark squares neutral gray, set all three Dark Tile channels to the same value. For example, 0.8 / 0.8 / 0.8 is brighter than 0.4 / 0.4 / 0.4.

**Keep in mind:** Only the checkerboard changes. These controls do not adjust the movie’s RGB balance.

<a id="general-background-transparency-dark-tile-blue"></a>

### Dark Tile Blue

**Default:** 0.87. **Editable range:** 0–1. **Type:** decimal value.

Sets the blue channel of the dark squares used by Blend Against Tiles. Values are normalized from 0 to 1. Equal red, green and blue values produce a neutral gray; unequal values tint that set of squares.

**Example:** To make the dark squares neutral gray, set all three Dark Tile channels to the same value. For example, 0.8 / 0.8 / 0.8 is brighter than 0.4 / 0.4 / 0.4.

**Keep in mind:** Only the checkerboard changes. These controls do not adjust the movie’s RGB balance.

<a id="general-background-transparency-tile-size-pixels"></a>

### Tile Size (pixels)

**Default:** 32. **Editable range:** 2–256. **Type:** decimal value.

Sets the size/repeat scale of the transparency checkerboard in output pixels. Smaller values create a fine pattern; larger values create larger squares. This affects the transparency background only.

**Example:** With Blend Against Tiles enabled, compare 16 with 64. The larger value makes the checkerboard easier to see at a distance.

**Keep in mind:** If no transparent region is visible, there is nothing for the checkerboard to show.



<a id="general-display-mode"></a>

## Display Mode

<a id="general-display-mode-switch-display-mode-in-fullscreen"></a>

### Switch Display Mode in Fullscreen

**Default:** Off. **Type:** On/Off switch.

Chooses a suitable display mode from Allowed Modes for fullscreen playback. The original mode is restored when playback stops or fullscreen ends. The list belongs to the selected display.

**Example:** On a TV, allow the supported 23.976/24 Hz and 50/60 Hz modes you actually want to use, then compare a film in fullscreen.

**Keep in mind:** Only enter modes supported by your display and connection. Refresh-rate switching and switching Windows HDR are separate settings.



<a id="general-display-mode-allowed-modes"></a>

### Allowed Modes

**Type:** text field.

Lists the display modes that automatic fullscreen switching may select. Examples are 2160p23, 2160p24, 2160p50 and 2160p60; use the resolution appropriate for your display.

**Example:** Use a short list such as 2160p23, 2160p24, 2160p50, 2160p60 on a compatible 4K TV.

**Keep in mind:** The field does not create display modes that the graphics driver or display cannot provide.



<a id="general-display-mode-pause-after-switching-seconds"></a>

### Pause After Switching (seconds)

**Default:** 2. **Editable range:** 0–10.

Allows the display time to resynchronise after a fullscreen mode change before playback continues.

**Example:** If the TV stays black briefly after switching, try the default 2 seconds before increasing the delay.



<a id="general-diagnostics"></a>

## Diagnostics

<a id="general-diagnostics-diagnostic-log"></a>

### Diagnostic Log

**Default:** Off. **Type:** On/Off switch.

Arms diagnostic logging for the next player start. Restart the player, reproduce the issue, then use Save Report. Logging covers that player session and is not left enabled for subsequent starts.

**Example:** For a seek-related black screen, enable the log, restart MPC-BE, open the affected file and reproduce the seek once.

**Keep in mind:** Ordinary playback does not continuously record this diagnostic log. Review the saved report before posting it publicly.



<a id="general-diagnostics-save-report"></a>

### Save Report

**Type:** action; no persistent numerical value.

Saves a diagnostic text report on the desktop. It combines renderer settings, system/player information and the available session log. If the desktop cannot be used, a save dialog offers another location.

**Example:** After reproducing a bug with Diagnostic Log armed, save the report and attach the text file to your issue.

**Keep in mind:** The report can contain file paths, display names and settings. Remove private information before sharing it.



<a id="general-themes"></a>

## Appearance

Open **General > Appearance** to change the settings window's presentation.

- **Theme:** Indigo, Graphite, Midnight, Ocean or Light.
- **Accent Color:** Violet, Blue, Teal, Green, Orange, Pink or Windows. The Windows choice follows the system accent.
- **Remember Last Page:** Off by default. Enable it to reopen the settings window at the last page, tab and scroll position.
- **Language:** Automatic follows Windows; English remains the fallback for untranslated text. Included languages depend on the build's completed catalogues.

**Example:** Select Light and Blue to change the menu's background and selection colour without changing the movie.

These are menu preferences. They are not display calibration settings or a way to change the image's white balance.


---

[← Home](https://github.com/mryx007/FrankyRenderer/wiki/Home) · [Processing →](https://github.com/mryx007/FrankyRenderer/wiki/Processing)
