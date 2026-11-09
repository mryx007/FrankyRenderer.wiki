[Home](https://github.com/mryx007/FrankyRenderer/wiki/Home) · [Using the menu](https://github.com/mryx007/FrankyRenderer/wiki/Using-the-menu) · [Troubleshooting](https://github.com/mryx007/FrankyRenderer/wiki/Troubleshooting)

## Check the active path with Ctrl+J

Statistics are grouped into Display, Video, Processing and Performance. Check the actual source pixel format, dimensions, HDR metadata, active profile and transfer path before comparing settings.

- **CPU memory → GPU upload** means the renderer receives CPU pixels and uploads them. **D3D11 texture (GPU direct)** means it receives a GPU texture. The decoder and upstream filters determine this route.
- **RTX Video** distinguishes HDR/VSR requests, prepared or decoder pictures, NVIDIA-app-off states and failures. **Image: native size** means no enlargement is needed. HDR conversion can still run at native size.
- **Source HDR/Dolby Vision metadata** describes the input. It does not alone prove an HDR or native Dolby Vision signal reaches the television. Check Windows HDR, the output route and the display's own indicator.

## Rendering time and drops

Render is the current CPU/GPU time; Render peak 5s records recent worst timings. CPU and GPU peaks need not come from the same picture and should not be added as if they did. A short spike can be absorbed by the display queue. The current budget follows the active presentation cadence: Smooth Motion can require a picture for every display refresh.

**Example:** At 120 Hz, one refresh is about 8.33 ms. A 20 ms GPU spike can miss a refresh even when the usual render time is only 1–2 ms. The cause is not established by a percentage alone: inspect CPU peak work and whether the drop/repeat counts actually rise.

Present includes the CPU call into presentation and can block while work is queued; it is not another GPU-render measurement. Queue reports pending work against the configured limit. Repeated counts mean extra refreshes, rather than counting every expected repetition when a low-frame-rate film is shown on a faster display. Counters accumulate until reset; a nonzero total does not prove an issue is still happening now. Yellow and red mark problems; normal values are white. A peak can be reported as absorbed by queue.

## RTX VSR works but RTX Video HDR does not

1. Use an SDR clip for an SDR-to-HDR test. Confirm Windows HDR and RTX Video HDR in the NVIDIA app are enabled.
2. Check the exact RTX Video line. **HDR extension** identifies a failed driver request; **HDR white validation** identifies the renderer's initialization check. The latter can include the attempt count and sampled white value. The hexadecimal code alone does not distinguish them.
3. Enlarge the video area for a VSR test; native-size output need not upscale. HDR can work without enlargement.
4. Recent builds upload the complete white test picture, use distinct warm-up frame numbers and allow more activation time. If HDR still fails, VSR remains available. Include the full line and build ID in the report.

A driver request being accepted is not a universal promise about every GPU, source or model. Do not disable validation just to remove an error line: unconverted SDR values labelled as HDR can produce an incorrectly bright picture.

## Black screen, seeking or upstream filters

Include the player/version, video format, decoder and complete filter chain. VapourSynth/SVP, subtitle filters and software decoding can change the pixels, frame rate or reconnection behaviour seen by the renderer. Use a recent build: reconnection fixes and the RTX input fixes are distinct changes. Compare the same clip and time after changing one relevant option.

For excessive cost, first compare with All Off in Shaders, then inspect the active upscaler, debanding and black bar analysis. First shader compilation can pause the picture; a compilation stall should not be confused with steady-state playback performance.

## Save a diagnostic report

Under General's Diagnostics group, enable **Diagnostic Log**, restart the player and reproduce the problem. Then choose **Save Report**. The text file is saved on the desktop, or a save dialog offers another location. Logging is for that player start and turns itself off for later starts.

Attach the report, a Ctrl+J screenshot, exact build ID and a reliable time in the video to the [bug report](https://github.com/mryx007/FrankyRenderer/issues). Review it for private paths/names before posting. If sharing a sample, use one you are allowed to distribute. The statistics identify where to investigate; they do not by themselves establish the cause of a black screen or a driver failure.
