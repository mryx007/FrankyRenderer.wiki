**English** · [Deutsch](https://github.com/mryx007/FrankyRenderer/wiki/DE-Black-Bars-and-Zoom)

[Home](https://github.com/mryx007/FrankyRenderer/wiki/Home) · [Using the menu](https://github.com/mryx007/FrankyRenderer/wiki/Using-the-menu) · [Sources](https://github.com/mryx007/FrankyRenderer/wiki/Sources)

**Menu path** Processing > Black Bars / Zoom.

Adjust the crop and keep burned-in subtitles visible.

**On this page**

- [Detection & Zoom](#black-bars-zoom-detection-zoom)
- [Detection and changing aspect ratios](#black-bars-zoom-detection-and-changing-aspect-ratios)

<a id="black-bars-zoom-detection-zoom"></a>

## Detection & Zoom

| Setting | What it does |
| --- | --- |
| <a id="black-bars-zoom-detection-zoom-vertical-image-position"></a>**Vertical Image Position** | Aligns the picture at the top or bottom. With **Protect Burned-in Subtitles** enabled, detected subtitles in the bars can stay visible. |
| <a id="black-bars-zoom-detection-zoom-detect-hardcoded-black-bars"></a>**Detect Hardcoded Black Bars** | **On** looks for black bars encoded in the video picture. **Off** leaves automatic bar detection disabled. |
| <a id="black-bars-zoom-detection-zoom-crop-black-bars"></a>**Crop Black Bars** | **On** crops detected bars. **Off** lets detection identify the picture without applying automatic cropping. Automatic cropping requires bar detection. |
| <a id="black-bars-zoom-detection-zoom-protect-burned-in-subtitles"></a>**Protect Burned-in Subtitles** | **On** can restore detected burned-in subtitles from hidden bars. **Off** leaves subtitles in hidden bars out of view. |
| <a id="black-bars-zoom-detection-zoom-keep-a-stable-zoom"></a><a id="black-bars-zoom-detection-zoom-zoom-mode"></a>**Zoom Mode** | **Fit** keeps the whole active picture. **Fill** covers the output area and can crop picture content. |
| <a id="black-bars-zoom-detection-zoom-black-threshold"></a>**Black Threshold** | Raise it to detect dark gray bars. Too high can mistake dark picture content for a bar. |
| <a id="black-bars-zoom-detection-zoom-detection-stability-seconds"></a>**Detection Stability (seconds)** | A longer wait reduces unwanted crop changes. A shorter wait reacts sooner to changing formats. |

<a id="black-bars-zoom-detection-and-changing-aspect-ratios"></a>

## Detection and changing aspect ratios

Detection looks for bars encoded in the video. When an opening logo gives way to the main feature, it waits briefly before changing the crop. The old **Keep a Stable Zoom** option has been removed.

With a widescreen film on a 16:9 screen, **Fit** keeps the whole picture. **Fill** can crop the sides. Subtitle protection can restore detected text at the edge of the screen. The player handles separate subtitle tracks.

---

[← Scaling](https://github.com/mryx007/FrankyRenderer/wiki/Scaling) · [Color Adjustment →](https://github.com/mryx007/FrankyRenderer/wiki/Color-Adjustment)
