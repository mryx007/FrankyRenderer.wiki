Welcome to the **FrankyRenderer settings guide**.

This guide was reviewed against the current development menu on **9 November 2026**. Recent additions are available in [Nightly builds](https://github.com/mryx007/FrankyRenderer-Nightly/releases/latest); an older stable release may have fewer settings. Source links target the development tree and can advance after this review.

Start with [Using the menu](Using-the-menu), then open the page for the topic you need. Detailed explanations include defaults, available choices or ranges and practical comparisons. Files, profiles and compatible processing routes can affect what your menu shows.

## Settings and usage

| Current menu / topic | Guide |
| --- | --- |
| General: output, display modes, analysis, diagnostics, Background and Themes | [General](General) |
| Processing: Image Cleanup and Deinterlacing & Dithering | [Processing](Processing) |
| Processing: Black Bars / Zoom | [Black Bars and Zoom](Black-Bars-and-Zoom) |
| Scaling: filters, Smooth Motion, RTX VSR and Custom Filter Role | [Scaling](Scaling) |
| Color: Picture Controls | [Color Adjustment](Color-Adjustment) |
| Color: Calibration, ICC and 3D LUTs | [Color Management](Color-Management) |
| HDR: output/peak detection, tone/gamut mapping and Tone Controls | [HDR and Color Mapping](HDR-and-Color-Mapping) |
| Shaders: alphabetical list, enabled-chain order and custom shader files | [Shaders](Shaders) |
| Profiles: display baselines, folder matching and overrides | [Profiles](Profiles) |
| Shortcuts: settings and renderer actions | [Shortcuts](Shortcuts) |
| Statistics, RTX failures and diagnostic reports | [Troubleshooting](Troubleshooting) |

## Start with a controlled comparison

- Keep a backup and change one setting at a time.
- Check the selected display and profile before editing.
- Compare the same scene both paused and moving.
- Use Ctrl+J to confirm the path and whether timing problems continue to accumulate.

Advanced options describe available controls; they are not an instruction to enable every effect. A higher value or more expensive filter is not automatically preferable. The guide is not a claim that every combination was visually tested on every player, GPU or display.

## Players and references

Use a compatible 64-bit player. MPC-BE and supported PotPlayer builds can select the native renderer. MPC-HC support is available from **2.8.5.14**, under Options > Playback > Output; older versions may not list it.

[Sources](Sources) explains the code/documentation basis. [Stable downloads](https://github.com/mryx007/FrankyRenderer/releases/latest) · [Nightly downloads](https://github.com/mryx007/FrankyRenderer-Nightly/releases/latest) · [Report a bug](https://github.com/mryx007/FrankyRenderer/issues)
