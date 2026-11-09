**[Search this wiki](https://github.com/search?q=repo%3Amryx007%2FFrankyRenderer&type=wikis)** — Search page titles and contents.

Welcome to the **FrankyRenderer settings guide**.

This guide was reviewed against the current development menu on **9 November 2026**. Recent additions are available in [Nightly builds](https://github.com/mryx007/FrankyRenderer-Nightly/releases/latest); an older stable release may have fewer settings. Source links target the development tree and can advance after this review.

Start with [Using the menu](Using-the-menu), then open the page for the topic you need. Detailed explanations include defaults, available choices or ranges and practical comparisons. Files, profiles and compatible processing routes can affect what your menu shows.

## Settings and usage

| Guide | Current menu / topic |
| --- | --- |
| [General](General) | General: output, display modes, analysis, diagnostics, Background and Themes |
| [Processing](Processing) | Processing: Image Cleanup and Deinterlacing & Dithering |
| [Black Bars and Zoom](Black-Bars-and-Zoom) | Processing: Black Bars / Zoom |
| [Scaling](Scaling) | Scaling: filters, Smooth Motion, RTX VSR and Custom Filter Role |
| [Color Adjustment](Color-Adjustment) | Color: Picture Controls |
| [Color Management](Color-Management) | Color: Calibration, ICC and 3D LUTs |
| [HDR and Color Mapping](HDR-and-Color-Mapping) | HDR: output/peak detection, tone/gamut mapping and Tone Controls |
| [Shaders](Shaders) | Shaders: alphabetical list, enabled-chain order and custom shader files |
| [Profiles](Profiles) | Profiles: display baselines, folder matching and overrides |
| [Shortcuts](Shortcuts) | Shortcuts: settings and renderer actions |
| [Troubleshooting](Troubleshooting) | Statistics, RTX failures and diagnostic reports |

## Start with a controlled comparison

- Keep a backup and change one setting at a time.
- Check the selected display and profile before editing.
- Compare the same scene both paused and moving.
- Use Ctrl+J to confirm the path and whether timing problems continue to accumulate.

Advanced options describe available controls; they are not an instruction to enable every effect. A higher value or more expensive filter is not automatically preferable. The guide is not a claim that every combination was visually tested on every player, GPU or display.

## Players and references

Use a compatible 64-bit player. MPC-BE and supported PotPlayer builds can select the native renderer. MPC-HC support is available from **2.8.5.14**, under Options > Playback > Output; older versions may not list it.

[Sources](Sources) explains the code/documentation basis. [Stable downloads](https://github.com/mryx007/FrankyRenderer/releases/latest) · [Nightly downloads](https://github.com/mryx007/FrankyRenderer-Nightly/releases/latest) · [Report a bug](https://github.com/mryx007/FrankyRenderer/issues)
