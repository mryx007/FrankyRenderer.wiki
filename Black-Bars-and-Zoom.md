**English** · [Deutsch](https://github.com/mryx007/FrankyRenderer/wiki/DE-Black-Bars-and-Zoom)

[Home](https://github.com/mryx007/FrankyRenderer/wiki/Home) · [Using the menu](https://github.com/mryx007/FrankyRenderer/wiki/Using-the-menu) · [Sources](https://github.com/mryx007/FrankyRenderer/wiki/Sources)

Bar detection, cropping and zoom.

**Current menu location:** Processing > Black Bars / Zoom.

**On this page**

- [Detection & Zoom](#black-bars-zoom-detection-zoom)
- [Detection and changing aspect ratios](#black-bars-zoom-detection-and-changing-aspect-ratios)

---

These controls detect bars encoded inside the video. They do not recover picture that was never present. Fit keeps content; Fill may crop it. Automatic detection needs stable evidence over time.

<a id="black-bars-zoom-detection-zoom"></a>

## Detection & Zoom

<details>
<summary>Sources and implementation references</summary>

**Implementation sources:** [menu model](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/UI/Direct2DSettingsModel.h), [renderer settings](https://github.com/mryx007/FrankyRenderer-Nightly/blob/main/src/Settings/Settings.cpp).

</details>

<a id="black-bars-zoom-detection-zoom-vertical-image-position"></a>

### Vertical Image Position

**Default** Center. **Options** Center, Bottom and Top.

Moves the active picture vertically within the video area while preserving scale. Center retains the player's normal positioning. Bottom and Top align the active picture to the corresponding edge when it fits vertically. Enable Detect Hardcoded Black Bars to identify the active picture in videos with encoded bars. When Protect Burned-in Subtitles is enabled, detected text in a cropped or off-screen bar can be shown at its original screen edge, above or below the picture.

<a id="black-bars-zoom-detection-zoom-detect-hardcoded-black-bars"></a>

### Detect Hardcoded Black Bars

**Default:** Off. **Type:** On/Off switch.

Analyzes decoded image pixels to find bars that are encoded inside the video. These are different from the empty borders a player adds when it fits a movie into a screen. Detection describes the active picture rectangle. It looks for top and bottom bars and limits the crop to the shallower side when judging the two edges so a dark area on one side does not enlarge the crop.

**Example:** Play a widescreen film whose decoded frame includes black stripes above and below the scene. Enable detection and check whether the active image is identified after the stability delay.

**Keep in mind:** Detection alone does not guarantee the picture is zoomed. Crop Black Bars and the selected Zoom Mode determine how that rectangle is used.

<a id="black-bars-zoom-detection-zoom-crop-black-bars"></a>

### Crop Black Bars

**Default:** On. **Type:** On/Off switch.

Uses the detected active rectangle instead of keeping encoded black margins as part of the image. The remaining picture is then fitted according to Zoom Mode.

**Example:** With detection enabled, turn Crop on for a letterboxed film. The actual scene can become larger because the encoded empty top/bottom rows are no longer part of the fitted rectangle.

**Keep in mind:** Only detected bars should be removed. Fit can still leave player-added borders if the active movie shape differs from the screen.

<a id="black-bars-zoom-detection-zoom-protect-burned-in-subtitles"></a>

### Protect Burned-in Subtitles

**Default:** On. **Type:** On/Off switch.

Preserves or restores bar content that looks like burned-in subtitles. When the new image position crops or moves a subtitle bar off-screen, the renderer can redraw the detected bar at the relevant top or bottom screen edge. This protects subtitles that are physically part of the decoded picture, rather than separate subtitle overlays.

**Example:** In a film with hardcoded captions in the lower black stripe, enable protection and check a captioned moment before committing to aggressive cropping.

**Keep in mind:** Detection is a practical safeguard, not a guarantee for every subtitle design. A player-rendered subtitle track is handled differently from burned-in text.

<a id="black-bars-zoom-detection-zoom-keep-a-stable-zoom"></a>

<a id="black-bars-zoom-detection-zoom-zoom-mode"></a>

### Zoom Mode

**Default:** Fit (Keep All Content). **Type:** selection.

Fit preserves the entire detected active image inside the output, allowing borders when aspect ratios differ. Fill covers the output area and can crop real picture content at the edges.

**Available options:** **Fit (Keep All Content)**, **Fill (May Crop Content)**.

**Example:** Put a 2.39:1 film on a 16:9 screen. Fit keeps the full width with top/bottom space; Fill can fill the screen height by cutting away the left and right sides.

**Keep in mind:** Fill is a framing choice, not higher resolution or extra detail. Inspect faces, captions and objects near all four edges.

<a id="black-bars-zoom-detection-zoom-black-threshold"></a>

### Black Threshold

**Default:** 2. **Editable range:** 0–10. **Type:** decimal value.

Sets how dark pixels must be to qualify as a detected bar, expressed as a percentage of the decoded SDR-white reference used by the detector. A higher threshold can accept slightly raised/compressed black, but also risks mistaking dark picture content for a bar.

**Example:** If encoded bars are dark gray rather than pure black, compare the default 2 with a modest increase such as 3. Test a dark scene with real objects near the edges.

**Keep in mind:** This does not set the display’s black level or correct RGB range mismatches.

<a id="black-bars-zoom-detection-zoom-detection-stability-seconds"></a>

### Detection Stability (seconds)

**Default:** 2. **Editable range:** 0–10. **Type:** decimal value.

Sets how long a new crop must persist before it is accepted as stable. The detector ignores small changes around half a percent of image height. Its separate checks for a larger picture or possible text also filter out brief changes. Longer values reduce zoom changes caused by fades or short dark shots; shorter values react faster to genuine aspect-ratio changes.

**Example:** Compare 2 seconds with 0.5 on a scene transition. The shorter setting reacts faster but may also follow temporary dark areas.

**Keep in mind:** A visible delay after starting a movie can be intentional detection stability rather than a playback fault.



<a id="black-bars-zoom-detection-and-changing-aspect-ratios"></a>

## Detection and changing aspect ratios

The current menu puts these controls under **Processing > Black Bars / Zoom**. Detection works on bars encoded inside the frame; player-added borders are separate.

The former **Keep a Stable Zoom** control has been removed. An opening logo without bars could otherwise prevent correct bar detection for the rest of a film. Use the remaining detection, crop, zoom and subtitle-protection controls for changing aspect ratios.

**Example:** Compare the opening logo and the main feature before changing thresholds. A bar detector should not crop a dark scene merely because part of it looks black.


---

[← Scaling](https://github.com/mryx007/FrankyRenderer/wiki/Scaling) · [Color Adjustment →](https://github.com/mryx007/FrankyRenderer/wiki/Color-Adjustment)
