**English** · [Deutsch](https://github.com/mryx007/FrankyRenderer/wiki/DE-General)

[Home](https://github.com/mryx007/FrankyRenderer/wiki/Home) · [Using the menu](https://github.com/mryx007/FrankyRenderer/wiki/Using-the-menu) · [Sources](https://github.com/mryx007/FrankyRenderer/wiki/Sources)

Output, image analysis, background, display modes and menu appearance.

**On this page**

- [Output](#general-output)
- [Image Analysis](#general-image-analysis)
- [Background & Transparency](#general-background-transparency)
- [Display Mode](#general-display-mode)
- [Diagnostics](#general-diagnostics)
- [Appearance](#general-themes)

<a id="general-output"></a>

## Output

Match the RGB output levels to the display input. A mismatch can wash out blacks or clip shadow and highlight detail.

| Setting | What it does |
| --- | --- |
| <a id="general-output-output-texture-format"></a>**Output Texture Format** | Chooses the numerical precision of the final GPU image that is handed to the presentation stage. This is separate from the file’s encoded bit depth. |
| <a id="general-output-rgb-output-levels"></a>**RGB Output Levels** | Sets the relationship between black, white and the numerical RGB signal range. PC Levels uses the full RGB range; TV Levels reserves the end regions. |
| <a id="general-output-dither-target-bit-depth"></a>**Dither Target Bit Depth** | Tells dithering how many output levels to target. Dithering distributes rounding errors as fine noise so smooth gradients are less likely to show visible steps. |
| <a id="general-output-max-frames-in-flight"></a>**Max Frames in Flight** | Limits how much GPU/presentation work can be buffered ahead. A longer queue can help absorb short scheduling variations, but increases the time between processing an image and seeing it. |

<a id="general-image-analysis"></a>

## Image Analysis

The Ctrl+J statistics and image analysis appear directly over the video.

| Setting | What it does |
| --- | --- |
| <a id="general-image-analysis-image-analysis"></a>**Image Analysis** | Enables the renderer’s picture-analysis overlay: a luminance waveform, brightness histogram, RGB parade, false-color before/after previews and a gray ramp. Before and after refer to the renderer’s color-mapping stages. |
| <a id="general-image-analysis-statistics-text-size"></a><a id="general-image-analysis-statistics-in-video-area"></a>**Statistics Text Size (%)** | Scales the Ctrl+J statistics text for this display. 100% uses the automatic size. |

<a id="general-background-transparency"></a>

## Background & Transparency

| Setting | What it does |
| --- | --- |
| <a id="general-background-transparency-background-red"></a>**Background Red** | Sets the red component of the renderer background, on a normalized scale from 0 to 1. The background is used for uncovered output areas and transparent pixels. |
| <a id="general-background-transparency-background-green"></a>**Background Green** | Sets the green component of the renderer background, on a normalized scale from 0 to 1. The background is used for uncovered output areas and transparent pixels. |
| <a id="general-background-transparency-background-blue"></a>**Background Blue** | Sets the blue component of the renderer background, on a normalized scale from 0 to 1. The background is used for uncovered output areas and transparent pixels. |
| <a id="general-background-transparency-background-transparency"></a>**Background Transparency** | Sets the alpha/transparency of the rendered background. Zero is opaque and one is fully transparent. |
| <a id="general-background-transparency-corner-rounding"></a>**Corner Rounding** | Rounds the corners of the rendered image. Increasing the value removes a larger curved area at each corner and exposes the background or transparent region there. |
| <a id="general-background-transparency-skip-target-clearing"></a>**Skip Target Clearing** | Allows uncovered parts of the output texture to be left uncleared instead of being filled predictably. It can avoid some clearing work, but parts not overwritten by the current video may retain old or undefined pixels. |
| <a id="general-background-transparency-blend-against-tiles"></a>**Blend Against Tiles** | Composites transparent image regions over a checkerboard. It is a visual aid for seeing transparency, similar to the checkerboard in an image editor. |
| <a id="general-background-transparency-light-tile-red"></a>**Light Tile Red** | Sets the red channel of the light squares used by Blend Against Tiles. Values are normalized from 0 to 1. |
| <a id="general-background-transparency-light-tile-green"></a>**Light Tile Green** | Sets the green channel of the light squares used by Blend Against Tiles. Values are normalized from 0 to 1. |
| <a id="general-background-transparency-light-tile-blue"></a>**Light Tile Blue** | Sets the blue channel of the light squares used by Blend Against Tiles. Values are normalized from 0 to 1. |
| <a id="general-background-transparency-dark-tile-red"></a>**Dark Tile Red** | Sets the red channel of the dark squares used by Blend Against Tiles. Values are normalized from 0 to 1. |
| <a id="general-background-transparency-dark-tile-green"></a>**Dark Tile Green** | Sets the green channel of the dark squares used by Blend Against Tiles. Values are normalized from 0 to 1. |
| <a id="general-background-transparency-dark-tile-blue"></a>**Dark Tile Blue** | Sets the blue channel of the dark squares used by Blend Against Tiles. Values are normalized from 0 to 1. |
| <a id="general-background-transparency-tile-size-pixels"></a>**Tile Size (pixels)** | Sets the size/repeat scale of the transparency checkerboard in output pixels. Smaller values create a fine pattern; larger values create larger squares. |

<a id="general-display-mode"></a>

## Display Mode

Use only modes your display supports over its current connection. Leaving fullscreen or stopping playback restores the previous mode.

| Setting | What it does |
| --- | --- |
| <a id="general-display-mode-switch-display-mode-in-fullscreen"></a>**Switch Display Mode in Fullscreen** | Chooses a suitable display mode from Allowed Modes for fullscreen playback. The original mode is restored when playback stops or fullscreen ends. |
| <a id="general-display-mode-allowed-modes"></a>**Allowed Modes** | Lists the display modes that automatic fullscreen switching may select. Examples are 2160p23, 2160p24, 2160p50 and 2160p60; use the resolution appropriate for your display. |
| <a id="general-display-mode-pause-after-switching-seconds"></a>**Pause After Switching (seconds)** | Allows the display time to resynchronise after a fullscreen mode change before playback continues. |

<a id="general-diagnostics"></a>

## Diagnostics

| Setting | What it does |
| --- | --- |
| <a id="general-diagnostics-diagnostic-log"></a>**Diagnostic Log** | Arms diagnostic logging for the next player start. Restart the player, reproduce the issue, then use Save Report. |
| <a id="general-diagnostics-save-report"></a>**Save Report** | Saves a diagnostic text report on the desktop. It combines renderer settings, system/player information and the available session log. |

<a id="general-themes"></a>

## Appearance

- **Theme** Choose Indigo, Graphite, Midnight, Ocean or Light.
- **Accent Color** Choose a color or use the Windows system accent.
- **Language** Auto follows Windows. Available languages depend on the build.
- **Remember Last Page** Reopens the last page, tab and scroll position.

---

[← Home](https://github.com/mryx007/FrankyRenderer/wiki/Home) · [Processing →](https://github.com/mryx007/FrankyRenderer/wiki/Processing)
