[Home](https://github.com/mryx007/FrankyRenderer/wiki/Home) · [Using the menu](https://github.com/mryx007/FrankyRenderer/wiki/Using-the-menu) · [Sources](https://github.com/mryx007/FrankyRenderer/wiki/Sources)

The exact visible-control inventory was exported from the current local menu model with default settings. Each documented control has its own explanation and practical example. This is a documentation/code review; it does not claim that all parameter combinations were visually tested on every player, GPU or display.

Renderer-specific facts primarily come from the linked snapshot, its bundled shader sources and its local libplacebo headers. The following independent project documentation was also consulted for terminology, algorithm context and intended use. A shader family’s upstream description does not override the bundled variant’s actual parameters.

- [libplacebo options](https://libplacebo.org/options/): names, filter roles, processing concepts and tuning families.
- [libplacebo v7.387.0 public headers](https://github.com/haasn/libplacebo/tree/v7.387.0/src/include/libplacebo): detailed parameter semantics, supported modes and units. This is the upstream reference; renderer integration can override settings.
- [mpv manual](https://mpv.io/manual/master/): additional context for temporal interpolation, scaling, dithering and color processing. mpv configuration syntax and its whole-player behavior are not FrankyRenderer menu features.
- [NVIDIA RTX Video FAQ](https://nvidia.custhelp.com/app/answers/detail/a_id/5448): driver/app requirements and RTX Video context.
- [Microsoft: ICC rendering intents](https://learn.microsoft.com/en-us/windows/win32/wcs/rendering-intents): intent terminology, distinct from libplacebo gamut-function selection.
- [AMD FidelityFX CAS](https://gpuopen.com/fidelityfx-cas/): contrast-adaptive sharpening background.
- [PlayKit shader guide](https://github.com/hooke007/mpv_PlayKit/wiki/4_GLSL) and [bundled source manifest](https://github.com/mryx007/FrankyRenderer-Nightly/blob/ef470c973675d04eda21f89fde078d3d2d8e4c89/src/Shaders/PlayKit/sources.json): provenance and shader families. The manifest pins the imported source revision.
- [hdeband upstream shader](https://github.com/AN3223/dotfiles/blob/master/.config/mpv/shaders/hdeband.glsl): algorithm implementation context; FrankyRenderer uses its bundled variant.
- [neo_f3kdb project](https://github.com/HomeOfAviSynthPlusEvolution/neo_f3kdb): debanding family background; the bundled GLSL port is the authority for the menu parameters here.
- [FSRCNNX](https://github.com/igv/FSRCNN-TensorFlow), [RAVU](https://github.com/bjin/mpv-prescalers), [Anime4K](https://github.com/bloc97/Anime4K), [ArtCNN](https://github.com/Artoriuz/ArtCNN), [CuNNy](https://github.com/funnyplanter/CuNNy): model/upscaler families and intended content.

Descriptions are explanatory prose, not copied upstream documentation. Examples are practical comparison exercises written for this guide, not measured recommendations for your display. Where a menu range is broader than a library function’s useful mathematical domain, the individual entry explains the relevant restriction.
