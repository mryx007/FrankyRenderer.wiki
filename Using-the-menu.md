[Home](https://github.com/mryx007/FrankyRenderer/wiki/Home) · [Using the menu](https://github.com/mryx007/FrankyRenderer/wiki/Using-the-menu) · [Sources](https://github.com/mryx007/FrankyRenderer/wiki/Sources)

## Menu controls

- **Filter settings...** searches the menu. Clear it to return to the unfiltered category view.
- **Display** selects the profile you edit. All renderer settings belong to display profiles; a newly recognized display starts with defaults. Selecting a profile does not move the video to that screen.
- **Rename** changes a display’s friendly name. It does not change which physical display the profile belongs to.
- **Import** and **Export** restore/save an INI backup of all stored display profiles, including disconnected displays. External ICC/LUT files are referenced by path, so keep those files separately. A legacy single-profile backup is imported into the selected profile.
- The circular reset button restores an individual default. **Reset Page** restores the current category. On the shader page, **Reset Shader** restores the selected shader while keeping the chain order. Resetting **Chain Position** has broader ordering consequences, explained below.
- Settings are previewed while you edit. **OK** accepts the changes; **Cancel** restores the dialog’s original settings. Finish typing a numeric value with Enter or by leaving the field.
- Gray controls need an enabling switch, a compatible filter, or an applicable processing path. A larger number is not necessarily better.

## Basic terms

**Luminance** is brightness; a **nit** is one unit of luminance. **Chroma** describes color information separate from image brightness; many videos store it at lower resolution. **Gamut** is a range of colors. **Tone mapping** fits brightness into an output range; **gamut mapping** fits colors into a target color range. **Ringing** means bright/dark outlines around edges. **Banding** means visible steps in a smooth gradient. **Dithering** masks rounding steps with fine noise; **debanding** modifies existing bands. These are different operations.

For comparisons, use the same short scene, change one setting, and compare both a paused frame and moving playback. Keep intentional film grain, source blur and artistic grading in mind. Ctrl+J helps confirm the active processing path and timing, but cannot prove that the picture matches a calibrated reference display.



---

[Start with General →](https://github.com/mryx007/FrankyRenderer/wiki/General)
