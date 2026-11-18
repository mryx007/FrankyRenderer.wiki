[English](https://github.com/mryx007/FrankyRenderer/wiki/Shaders) · **Deutsch**

[Startseite](DE-Home) · [Menü bedienen](DE-Using-the-menu) · [Fehlerbehebung](DE-Troubleshooting)

Aktiviere Shader in der alphabetischen Liste. Die Verarbeitungsstufe bestimmt, wann ein Shader zum Einsatz kommt. **Automatische Reihenfolge** sortiert geeignete Shader innerhalb der Stufen. Schalte sie aus, um bei verfügbaren Einträgen die **Position in der Kette** selbst festzulegen. Die Position zählt aktive Shader. **Alle aus** eignet sich für den Vergleich. **Shader zurücksetzen** stellt die Parameter des ausgewählten Shaders wieder her.

Solange ein Shader im Hintergrund kompiliert, läuft das Video weiter. Den Zustand siehst du unter Strg+J. Manche Shader greifen nur beim Hoch- oder Herunterskalieren oder bei unterabgetasteten Farben. Vergleiche einzelne Effekte, etwa Rauschfilter und Schärfung, zuerst getrennt.

**Auf dieser Seite**

- [Shaderkette](#shaders-chain-controls)
- [AMD CAS](#shaders-amd-cas)
- [FineDehalo](#shaders-finedehalo)
- [Unterdrückung von Ringing](#shaders-anti-ringing)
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
- [RAVU Zoom R3](#shaders-ravu-zoom-r3)
- [RAVU Zoom AR R3](#shaders-ravu-zoom-ar-r3)
- [Anime4K CNN 2x M](#shaders-anime4k-cnn-2x-m)
- [ArtCNN C4F16](#shaders-artcnn-c4f16)
- [CuNNy 2x12 DS](#shaders-cunny-2x12-ds)
- [SSimDownscaler](#shaders-ssimdownscaler)
- [DPID](#shaders-dpid)
- [SSimDownscaler_AR](#shaders-ssimdownscaler-ar)
- [Eigene Shader](#shaders-shader-list-and-custom-files)

<a id="shaders-chain-controls"></a>

## Shaderkette

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="shaders-chain-controls-disable-all-shaders"></a>**Alle Shader deaktivieren** | – | Aktion | Schaltet die Shaderkette aus. Parameterwerte und Reihenfolge bleiben gespeichert. |

<a id="shaders-chain-controls-automatic-order"></a>

### Automatische Reihenfolge

**Standard** Ein. Ordnet geeignete Shader innerhalb ihrer Verarbeitungsstufe. Schalte die Option aus, um die Position aktiver Shader manuell zu ändern.

<a id="shaders-amd-cas"></a>

## AMD CAS

Kontrastadaptive Schärfung. Vergleiche feine Texturen und harte Konturen.

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="shaders-amd-cas-strength-str"></a>**Stärke (STR)** | 0,5 | 0 bis 1 | Stärke für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |

<a id="shaders-amd-cas-chain-position"></a>

Die [Reihenfolge](#shaders-chain-controls-automatic-order) legt fest, wann der aktive Shader innerhalb seiner Stufe angewendet wird.

<a id="shaders-finedehalo"></a>

## FineDehalo

Reduziert Säume an Kanten. Prüfe helle Ränder an dunklen Objekten.

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="shaders-finedehalo-horizontal-radius-rx"></a>**Horizontaler Radius (RX)** | 2 | 1 bis 4 | Horizontalen Radius für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-finedehalo-vertical-radius-ry"></a>**Vertikaler Radius (RY)** | 2 | 1 bis 4 | Vertikalen Radius für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-finedehalo-strong-edge-low-thmi"></a>**Starke Kanten: Untere Schwelle (THMI)** | 80 | 0 bis 255 | Untere Schwelle für starke Kanten für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-finedehalo-strong-edge-high-thma"></a>**Starke Kanten: Obere Schwelle (THMA)** | 128 | 0 bis 255 | Obere Schwelle für starke Kanten für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-finedehalo-light-edge-low-thlimi"></a>**Helle Kanten: Untere Schwelle (THLIMI)** | 50 | 0 bis 255 | Untere Schwelle für helle Kanten für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-finedehalo-light-edge-high-thlima"></a>**Helle Kanten: Obere Schwelle (THLIMA)** | 100 | 0 bis 255 | Obere Schwelle für helle Kanten für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-finedehalo-dark-halo-strength-str-d"></a>**Stärke dunkler Säume (STR_D)** | 1 | 0 bis 2 | Stärke dunkler Säume für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-finedehalo-bright-halo-strength-str-b"></a>**Stärke heller Säume (STR_B)** | 1 | 0 bis 2 | Stärke heller Säume für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-finedehalo-low-sensitivity-sens-l"></a>**Untere Empfindlichkeit (SENS_L)** | 50 | 0 bis 100 | Untere Empfindlichkeit für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-finedehalo-high-sensitivity-sens-h"></a>**Obere Empfindlichkeit (SENS_H)** | 50 | 0 bis 100 | Obere Empfindlichkeit für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-finedehalo-debug-view-debug"></a>**Diagnoseansicht (DEBUG)** | 0 | 0 bis 4 | Diagnoseansicht für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |

<a id="shaders-finedehalo-chain-position"></a>

Die [Reihenfolge](#shaders-chain-controls-automatic-order) legt fest, wann der aktive Shader innerhalb seiner Stufe angewendet wird.

<a id="shaders-anti-ringing"></a>

## Unterdrückung von Ringing

Dämpft Überschwingen an Kanten nach der Skalierung.

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="shaders-anti-ringing-sample-taps-tap"></a>**Abtastpunkte (TAP)** | 2 | 2 bis 4 | Abtastpunkte für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-anti-ringing-strength-str"></a>**Stärke (STR)** | 0,75 | 0 bis 1 | Stärke für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |

<a id="shaders-anti-ringing-chain-position"></a>

Die [Reihenfolge](#shaders-chain-controls-automatic-order) legt fest, wann der aktive Shader innerhalb seiner Stufe angewendet wird.

<a id="shaders-pixelclipper"></a>

## PixelClipper

Begrenzt lokal auffällige Pixelabweichungen. Prüfe feine Kanten und Spitzlichter.

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="shaders-pixelclipper-image-sampling-mode-taps-scale"></a>**Abtastmodus für das Bild (TAPS_scale)** | Aus | Aus / Ein | Abtastmodus für das Bild für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-pixelclipper-chroma-sampling-mode-taps-cscale"></a>**Abtastmodus für Chroma (TAPS_cscale)** | Aus | Aus / Ein | Abtastmodus für Chroma für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-pixelclipper-upscaling-limit-clip-scale"></a>**Begrenzung beim Hochskalieren (CLIP_scale)** | 0,8 | 0 bis 1 | Begrenzung beim Hochskalieren für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-pixelclipper-chroma-limit-clip-cscale"></a>**Chromabegrenzung (CLIP_cscale)** | 0,8 | 0 bis 1 | Chromabegrenzung für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-pixelclipper-downscaling-limit-clip-dscale"></a>**Begrenzung beim Herunterskalieren (CLIP_dscale)** | 1 | 0 bis 1 | Begrenzung beim Herunterskalieren für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |

<a id="shaders-pixelclipper-chain-position"></a>

Die [Reihenfolge](#shaders-chain-controls-automatic-order) legt fest, wann der aktive Shader innerhalb seiner Stufe angewendet wird.

<a id="shaders-krigbilateral"></a>

## KrigBilateral

Kantenorientierte Rekonstruktion der Farbauflösung.

<a id="shaders-krigbilateral-chain-position"></a>

Die [Reihenfolge](#shaders-chain-controls-automatic-order) legt fest, wann der aktive Shader innerhalb seiner Stufe angewendet wird.

<a id="shaders-cfl-prediction"></a>

## CfL Prediction

Nutzt Helligkeitsinformationen, um Farbauflösung an Kanten zu rekonstruieren.

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="shaders-cfl-prediction-chroma-offset-x-chroma-offset-x"></a>**Chromaversatz X (chroma_offset_x)** | 0 | -3,40282e+38 bis 3,40282e+38 | Chromaversatz X für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-cfl-prediction-chroma-offset-y-chroma-offset-y"></a>**Chromaversatz Y (chroma_offset_y)** | 0 | -3,40282e+38 bis 3,40282e+38 | Chromaversatz Y für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-cfl-prediction-distance-coeff-distance-coeff"></a>**Abstandskoeffizient (distance_coeff)** | 2 | 0 bis 3,40282e+38 | Abstandskoeffizienten für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-cfl-prediction-intensity-coeff-intensity-coeff"></a>**Intensitätskoeffizient (intensity_coeff)** | 128 | 0 bis 3,40282e+38 | Intensitätskoeffizienten für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |

<a id="shaders-cfl-prediction-chain-position"></a>

Die [Reihenfolge](#shaders-chain-controls-automatic-order) legt fest, wann der aktive Shader innerhalb seiner Stufe angewendet wird.

<a id="shaders-nlmeans"></a>

## NLMeans

Rauschminderung anhand ähnlicher Bildbereiche. Prüfe, ob Filmkorn und feine Texturen erhalten bleiben.

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="shaders-nlmeans-reference-mode-ref"></a>**Referenzmodus (REF)** | Aus | Aus / Ein | Referenzmodus für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |

<a id="shaders-nlmeans-chain-position"></a>

Die [Reihenfolge](#shaders-chain-controls-automatic-order) legt fest, wann der aktive Shader innerhalb seiner Stufe angewendet wird.

<a id="shaders-bilateral-denoise"></a>

## Bilateral Denoise

Glättet Rauschen mit Rücksicht auf Helligkeits- oder Farbunterschiede an Kanten.

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="shaders-bilateral-denoise-sample-taps-tap"></a>**Abtastpunkte (TAP)** | 5 | 1 bis 9 | Abtastpunkte für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-bilateral-denoise-ss-ss"></a>**SS (SS)** | 0,8 | 0 bis 10 | SS für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-bilateral-denoise-sr-sr"></a>**SR (SR)** | 0,1 | 0 bis 1 | SR für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |

<a id="shaders-bilateral-denoise-chain-position"></a>

Die [Reihenfolge](#shaders-chain-controls-automatic-order) legt fest, wann der aktive Shader innerhalb seiner Stufe angewendet wird.

<a id="shaders-chroma-denoise"></a>

## Chroma Denoise

Dämpft Farbrauschen. Prüfe besonders feine Farbübergänge.

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="shaders-chroma-denoise-threshold-thr"></a>**Schwellenwert (THR)** | 8 | 0 bis 255 | Schwellenwert für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |

<a id="shaders-chroma-denoise-chain-position"></a>

Die [Reihenfolge](#shaders-chain-controls-automatic-order) legt fest, wann der aktive Shader innerhalb seiner Stufe angewendet wird.

<a id="shaders-hdeband"></a>

## hdeband

Glättet Stufen in Farbverläufen. Prüfe dunkle Übergänge und Filmkorn.

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="shaders-hdeband-s-s"></a>**S (S)** | 0 | 0 bis 10 | S für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-hdeband-si-si"></a>**SI (SI)** | 50 | 0 bis 100 | SI für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-hdeband-sr-sr"></a>**SR (SR)** | 0 | 0 bis 1 | SR für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-hdeband-sw-sw"></a>**SW (SW)** | 5 | 0 bis 10 | SW für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-hdeband-radius-radius"></a>**Radius (RADIUS)** | 16 | 1 bis 32 | Radius für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-hdeband-sparsity-sparsity"></a>**Abtastlücken (SPARSITY)** | 2 | 0 bis 10 | Abtastlücken für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-hdeband-directions-directions"></a>**Richtungen (DIRECTIONS)** | 8 | 1 bis 8 | Richtungen für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-hdeband-run-start-run-start"></a>**Startwert der Folge (RUN_START)** | Ein | Aus / Ein | Startwert der Folge für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-hdeband-tolerance-tolerance"></a>**Toleranz (TOLERANCE)** | 0 | 0 bis 0,1 | Toleranz für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |

<a id="shaders-hdeband-chain-position"></a>

Die [Reihenfolge](#shaders-chain-controls-automatic-order) legt fest, wann der aktive Shader innerhalb seiner Stufe angewendet wird.

<a id="shaders-neo-f3kdb"></a>

## neo-f3kdb

Alternative zur Reduktion von Banding mit optionalem Korn.

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="shaders-neo-f3kdb-range-range"></a>**Bereich (RANGE)** | 15 | 1 bis 64 | Bereich für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-neo-f3kdb-grain-grain"></a>**Körnung (GRAIN)** | 0 | 0 bis 1 | Körnung für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-neo-f3kdb-grad-grad"></a>**GRAD (GRAD)** | Aus | Aus / Ein | GRAD für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-neo-f3kdb-average-threshold-thr-avg"></a>**Mittlerer Schwellenwert (THR_AVG)** | 0,015 | 0 bis 1 | Mittleren Schwellenwert für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-neo-f3kdb-maximum-threshold-thr-max"></a>**Maximaler Schwellenwert (THR_MAX)** | 0,015 | 0 bis 1 | Maximalen Schwellenwert für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-neo-f3kdb-middle-threshold-thr-mid"></a>**Zentraler Schwellenwert (THR_MID)** | 0,015 | 0 bis 1 | Zentralen Schwellenwert für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-neo-f3kdb-combined-threshold-thr-all"></a>**Kombinierter Schwellenwert (THR_ALL)** | Aus | Aus / Ein | Kombinierten Schwellenwert für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-neo-f3kdb-ab-ab"></a>**AB (AB)** | 1,5 | 1 bis 4 | AB für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-neo-f3kdb-am-am"></a>**AM (AM)** | 0,15 | 0 bis 1 | AM für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |

<a id="shaders-neo-f3kdb-chain-position"></a>

Die [Reihenfolge](#shaders-chain-controls-automatic-order) legt fest, wann der aktive Shader innerhalb seiner Stufe angewendet wird.

<a id="shaders-guided-detail-enhance"></a>

## Guided Detail Enhance

Verstärkt lokale Details. Prüfe Textur und zusätzliche Säume.

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="shaders-guided-detail-enhance-radius-rad"></a>**Radius (RAD)** | 2 | 1 bis 8 | Radius für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-guided-detail-enhance-regularization-eps"></a>**Regularisierung (EPS)** | 0,004 | 0,001 bis 0,1 | Regularisierung für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-guided-detail-enhance-subsampling-subsam"></a>**Unterabtastung (SUBSAM)** | 2 | 1 bis 4 | Unterabtastung für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-guided-detail-enhance-strength-str"></a>**Stärke (STR)** | 0,5 | 0 bis 5 | Stärke für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |

<a id="shaders-guided-detail-enhance-chain-position"></a>

Die [Reihenfolge](#shaders-chain-controls-automatic-order) legt fest, wann der aktive Shader innerhalb seiner Stufe angewendet wird.

<a id="shaders-clarity"></a>

## Clarity

Verstärkt lokalen Kontrast. Schatten und Lichter haben eigene Stärkeregler.

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="shaders-clarity-radius-rad"></a>**Radius (RAD)** | 4 | 1 bis 5 | Radius für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-clarity-shift-shift"></a>**Verschiebung (SHIFT)** | 2 | 1 bis 5 | Verschiebung für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-clarity-strength-str"></a>**Stärke (STR)** | 0,4 | 0 bis 1 | Stärke für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-clarity-shadow-strength-strd"></a>**Stärke in den Tiefen (STRD)** | 0,4 | 0 bis 1 | Stärke in den Tiefen für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-clarity-highlight-strength-strl"></a>**Stärke in den Lichtern (STRL)** | 0 | 0 bis 1 | Stärke in den Lichtern für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-clarity-bm-bm"></a>**BM (BM)** | 3 | 1 bis 7 | BM für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-clarity-cd-cd"></a>**CD (CD)** | 50 | 0 bis 255 | CD für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-clarity-cl-cl"></a>**CL (CL)** | 205 | 0 bis 255 | CL für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |
| <a id="shaders-clarity-debug-view-debug"></a>**Diagnoseansicht (DEBUG)** | 0 | 0 bis 2 | Diagnoseansicht für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |

<a id="shaders-clarity-chain-position"></a>

Die [Reihenfolge](#shaders-chain-controls-automatic-order) legt fest, wann der aktive Shader innerhalb seiner Stufe angewendet wird.

<a id="shaders-fsrcnnx-2x"></a>

## FSRCNNX 2x

Neuronaler Hochskalierer für eine zweifache Vergrößerung.

<a id="shaders-fsrcnnx-2x-chain-position"></a>

Die [Reihenfolge](#shaders-chain-controls-automatic-order) legt fest, wann der aktive Shader innerhalb seiner Stufe angewendet wird.

<a id="shaders-aiupscale-photo-2x"></a>

## AiUpscale Photo 2x

Zweifache Hochskalierung für fotografisches Material mit optionaler Schärfung.

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="shaders-aiupscale-photo-2x-sharpen-sharp"></a>**Nachschärfen (SHARP)** | Aus | Aus / Ein | Nachschärfen für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |

<a id="shaders-aiupscale-photo-2x-chain-position"></a>

Die [Reihenfolge](#shaders-chain-controls-automatic-order) legt fest, wann der aktive Shader innerhalb seiner Stufe angewendet wird.

<a id="shaders-ravu-zoom-ar-r2"></a>

## RAVU Zoom AR R2

Hochskalierung mit Kantenbegrenzung. Prüfe feine Konturen und Halos.

<a id="shaders-ravu-zoom-ar-r2-chain-position"></a>

Die [Reihenfolge](#shaders-chain-controls-automatic-order) legt fest, wann der aktive Shader innerhalb seiner Stufe angewendet wird.

<a id="shaders-ravu-zoom-r3"></a>

## RAVU Zoom R3

RAVU-Hochskalierung mit Radius 3.

<a id="shaders-ravu-zoom-r3-chain-position"></a>

Die [Reihenfolge](#shaders-chain-controls-automatic-order) legt fest, wann der aktive Shader innerhalb seiner Stufe angewendet wird.

<a id="shaders-ravu-zoom-ar-r3"></a>

## RAVU Zoom AR R3

RAVU-Hochskalierung mit Radius 3 und Anti-Ringing.

<a id="shaders-ravu-zoom-ar-r3-chain-position"></a>

Die [Reihenfolge](#shaders-chain-controls-automatic-order) legt fest, wann der aktive Shader innerhalb seiner Stufe angewendet wird.

<a id="shaders-anime4k-cnn-2x-m"></a>

## Anime4K CNN 2x M

Neuronale Hochskalierung für gezeichnete Inhalte.

<a id="shaders-anime4k-cnn-2x-m-chain-position"></a>

Die [Reihenfolge](#shaders-chain-controls-automatic-order) legt fest, wann der aktive Shader innerhalb seiner Stufe angewendet wird.

<a id="shaders-artcnn-c4f16"></a>

## ArtCNN C4F16

Neuronale Hochskalierung. Prüfe Linien, Farbkanten und GPU-Zeit.

<a id="shaders-artcnn-c4f16-chain-position"></a>

Die [Reihenfolge](#shaders-chain-controls-automatic-order) legt fest, wann der aktive Shader innerhalb seiner Stufe angewendet wird.

<a id="shaders-cunny-2x12-ds"></a>

## CuNNy 2x12 DS

Neuronaler Hochskalierer. Prüfe feine Linien und GPU-Zeit.

<a id="shaders-cunny-2x12-ds-chain-position"></a>

Die [Reihenfolge](#shaders-chain-controls-automatic-order) legt fest, wann der aktive Shader innerhalb seiner Stufe angewendet wird.

<a id="shaders-ssimdownscaler"></a>

## SSimDownscaler

Verfeinert das Verkleinern anhand lokaler Bildstruktur. Mitchell eignet sich als Ausgangspunkt. Überschärfung (THR) ergänzt die Schärfung.

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="shaders-ssimdownscaler-oversharp-thr"></a><a id="shaders-ssimdownscaler-threshold-thr"></a>**Überschärfung (THR)** | 0 | 0 bis 1 | Zusätzliche Schärfe zu SSIM. 0 ist die Vorgabe des Autors. |
| <a id="shaders-ssimdownscaler-debug-view-debug"></a>**Diagnoseansicht (DEBUG)** | Aus | Aus / Ein | Diagnoseansicht für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |

<a id="shaders-ssimdownscaler-chain-position"></a>

Die [Reihenfolge](#shaders-chain-controls-automatic-order) legt fest, wann der aktive Shader innerhalb seiner Stufe angewendet wird.

<a id="shaders-dpid"></a>

## DPID

Detailerhaltendes Verkleinern. Prüfe Bewegungen in Bereichen mit regelmäßigem Muster.

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="shaders-dpid-lbd-lbd"></a>**LBD (LBD)** | 1 | 0 bis 3 | LBD für diesen Shader anpassen. Der Standardwert entspricht der Vorgabe des Shaderautors. |

<a id="shaders-dpid-chain-position"></a>

Die [Reihenfolge](#shaders-chain-controls-automatic-order) legt fest, wann der aktive Shader innerhalb seiner Stufe angewendet wird.

<a id="shaders-ssimdownscaler-ar"></a>

## SSimDownscaler_AR

Die mitgelieferte Variante von SSimDownscaler begrenzt Überschwingen an harten Kanten. Ihre Kantenbegrenzung verwendet [Globale Unterdrückung von Ringing](DE-Scaling#scaling-filters-global-anti-ringing). **Überschärfung (THR)** regelt die zusätzliche Schärfung. Vergleiche beide Varianten bei gleicher Ausgabegröße.

<a id="shaders-shader-list-and-custom-files"></a>

## Eigene Shader

Lege mpv-kompatible **.glsl**- oder **.hook**-Dateien in **shaders\Custom** neben FrankyRenderer.ax ab. Shader-Pakete mit einer **input.conf** können eigene Einträge je Modus bereitstellen. Entpacke dafür das ganze Paket und erhalte den Verzeichnisaufbau. Der Renderer zeigt die erkannten Parameter an. Die Bedingungen des Shader-Hooks müssen zum Video und zur Verarbeitungsstufe passen.

Die mitgelieferten PlayKit-Shader stehen in **shaders\PlayKit**. Wenn du einen davon aus dem Verzeichnis entfernst, verschwindet er aus der Liste. Ein Update kann mitgelieferte Dateien erneut ablegen.
