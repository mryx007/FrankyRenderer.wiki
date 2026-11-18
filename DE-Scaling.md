[English](https://github.com/mryx007/FrankyRenderer/wiki/Scaling) · **Deutsch**

[Startseite](DE-Home) · [Menü bedienen](DE-Using-the-menu) · [Fehlerbehebung](DE-Troubleshooting)

<a id="choosing-a-filter"></a>

## Filter auswählen

Wähle zuerst, welche Größe sich ändert. Ausschlaggebend ist die Fläche des Videos. Ein 1080p-Video kann auf einem 4K-Bildschirm im kleinen Fenster verkleinert werden.

| Aufgabe | Einstellung | Startpunkt |
| --- | --- | --- |
| 1080p hoch auf 4K | Bild-Hochskalierer | auto oder lanczos |
| 4K runter auf 1080p | Bild-Herunterskalierer | mitchell oder lanczos |
| Farbinformation bei 4:2:0 rekonstruieren | Ebenen-Hochskalierer | auto oder ewa_lanczos |
| 24 fps an 60 Hz anpassen | Frame-Mixer | Smooth Motion mit auto oder oversample |
| Pixelgrafik mit harten Blöcken vergrößern | Bild-Hochskalierer | nearest |

| GPU-Aufwand bei räumlicher Skalierung | Beispiele |
| --- | --- |
| Sehr gering bis gering | nearest, bilinear, box, oversample, hermite, bicubic, gaussian |
| Mittel | catmull_rom, mitchell, lanczos |
| Hoch bis sehr hoch | ewa_lanczos, ewa_lanczossharp, ewa_lanczos4sharpest |
| Variabel | auto und custom |

Der Aufwand ist eine grobe Einordnung. Ausgabefläche, Bildrate, GPU und weitere Effekte beeinflussen die Renderzeit. Vergleiche bei identischer Szene und Fenstergröße sowohl das Ergebnis als auch die Strg+J-Statistik. Feine Kanten zeigen Ringing, gemusterte Flächen beim Verkleinern zeigen Alias-Effekte.

Smooth Motion mischt vorhandene Bilder über die Zeit. **Oversample Threshold** bestimmt bei geeigneten Mixern, ab wann ein ganzes Bild gegenüber einer leichten Mischung bevorzugt wird. **Present in Advance** setzt den zeitlichen Vorlauf. Automatisch startet mit einem Bildwiederholintervall und erhöht den Vorlauf, wenn Bilder verpasst werden. **Clamped Mitchell** ist als mitchell_clamp verfügbar.

Eigene Filter beginnen mit der gewählten Rolle und einem Ausgangsfilter. **none** bleibt für geeignete Hauptfilter und beim Fenster verfügbar. Als Ausgangsfilter oder Filterkern eines benutzerdefinierten Filters ist es nicht verfügbar.

**Auf dieser Seite**

- [Filter](#scaling-filters)
- [RTX Video Super Resolution](#scaling-rtx-video-super-resolution)
- [Benutzerdefiniert: Hochskalierung des Bildes](#scaling-custom-image-upscaler)
- [Benutzerdefiniert: Verkleinerung des Bildes](#scaling-custom-image-downscaler)
- [Benutzerdefiniert: Hochskalierung der Ebenen (Chroma / Alpha)](#scaling-custom-plane-upscaler-chroma-alpha)
- [Benutzerdefiniert: Verkleinerung der Ebenen (Chroma / Alpha)](#scaling-custom-plane-downscaler-chroma-alpha)
- [Benutzerdefiniert: Bildmischer](#scaling-custom-frame-mixer)

<a id="scaling-filters"></a>

## Filter

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="scaling-filters-image-upscaler"></a>**Bild-Hochskalierer** | auto | auto, none, custom, nearest, bilinear, oversample, bicubic, gaussian, catmull_rom, lanczos, ewa_lanczos, ewa_lanczossharp, ewa_lanczos4sharpest | Rekonstruiert Bilddetails beim Vergrößern des Videos. 'Benutzerdefiniert' übernimmt den ausgewählten Filter zur Bearbeitung. |
| <a id="scaling-filters-image-downscaler"></a>**Verkleinerung des Bildes** | auto | auto, none, custom, box, hermite, bilinear, bicubic, gaussian, catmull_rom, mitchell, lanczos | Filtert das Bild beim Verkleinern des Videos. Benutzerdefiniert übernimmt den ausgewählten Filter zur Bearbeitung. |
| <a id="scaling-filters-plane-upscaler-chroma-alpha"></a>**Hochskalierung der Ebenen (Chroma / Alpha)** | auto | auto, none, custom, nearest, bilinear, oversample, bicubic, gaussian, catmull_rom, lanczos, ewa_lanczos, ewa_lanczossharp, ewa_lanczos4sharpest | Rekonstruiert unterabgetastete Ebenen für Chroma oder Alpha vor der Bildskalierung. |
| <a id="scaling-filters-plane-downscaler-chroma-alpha"></a>**Verkleinerung der Ebenen (Chroma / Alpha)** | auto | auto, none, custom, box, hermite, bilinear, bicubic, gaussian, catmull_rom, mitchell, lanczos | Filtert die Ebenen für Chroma oder Alpha beim Verringern ihrer Auflösung. |
| <a id="scaling-filters-frame-mixer"></a>**Bildmischer** | auto | auto, none, custom, oversample, hermite, linear, cubic, mitchell_clamp | Zeitlicher Filter für Smooth Motion. Kombiniert Bilder, statt Bilddetails hinzuzufügen. |
| <a id="scaling-filters-global-anti-ringing"></a>**Globale Unterdrückung von Ringing** | 0 | 0 bis 1 | Unterdrückt Überschwinger an Kanten. |
| <a id="scaling-filters-enable-smooth-motion"></a>**Smooth Motion aktivieren** | Aus | Aus / Ein | Mischt Videobilder, um Ruckeln bei unterschiedlichen Video- und Bildschirmbildraten zu verringern. |
| <a id="scaling-filters-present-in-advance"></a>**Bilder im Voraus ausgeben** | Automatisch | Automatisch, 1 Bildwiederholung, 2 Bildwiederholungen, 3 Bildwiederholungen, 4 Bildwiederholungen | Bilder, die vorab an das Display gehen. Mehr fängt Renderspitzen ab, erhöht aber die Latenz. Automatisch erhöht nur nach verspäteten Bildern. |
| <a id="scaling-filters-oversample-threshold"></a>**Schwellenwert für Oversampling** | 0 | 0 bis 0,5 | Zeigt ein ganzes Bild statt einer Mischung, wenn das andere weniger als diesen Anteil einer Bildwiederholung abdeckt. Weniger Doppelkanten; 0 mischt immer. |
| <a id="scaling-filters-skip-downscale-anti-aliasing"></a>**Kantenglättung beim Herunterskalieren überspringen** | Standard (Aus) | Standard (Aus), Aus, Ein | Schnelleres Verkleinern ohne Kantenglättung. Kann Moiré und Treppenkanten erzeugen. Standard: Aus. |
| <a id="scaling-filters-preserve-frame-mixer-cache"></a>**Zwischenspeicher des Bildmischers beibehalten** | Standard (Aus) | Standard (Aus), Aus, Ein | Verwendet gemischte Bilder nach Größen- oder Einstellungsänderungen weiter. Glattere Übergänge, kurz aber ältere Qualität. Standard: Aus. |

<a id="scaling-rtx-video-super-resolution"></a>

## RTX Video Super Resolution

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="scaling-rtx-video-super-resolution-rtx-video-super-resolution"></a>**RTX Video Super Resolution** | Aus | Aus / Ein | Fordert Hochskalierung mit KI über den Grafiktreiber von NVIDIA an. Super Resolution muss in der NVIDIA App aktiviert sein. |

<a id="scaling-custom-image-upscaler"></a>

## Benutzerdefiniert: Hochskalierung des Bildes

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="scaling-custom-image-upscaler-enable-custom-settings"></a>**Benutzerdefinierte Einstellungen aktivieren** | Aus | Aus / Ein | Benutzerdefinierte Filtereinstellungen auf Grundlage des Ausgangsfilters verwenden. |
| <a id="scaling-custom-image-upscaler-starting-filter"></a>**Ausgangsfilter** | auto | auto, nearest, bilinear, oversample, bicubic, gaussian, catmull_rom, lanczos, ewa_lanczos, ewa_lanczossharp, ewa_lanczos4sharpest | Basisvorlage für diesen benutzerdefinierten Filter. Ihre Werte werden übernommen, bis ein Parameter geändert wird. |
| <a id="scaling-custom-image-upscaler-kernel"></a>**Filterkern** | auto | auto, box, dirichlet, triangle, cosine, hann, hanning, hamming, welch, kaiser, blackman, bohman, gaussian, quadratic, quadric, sinc, jinc, sphinx, cubic, hermite, bicubic, bcspline, catmull_rom, mitchell, robidoux, robidouxsharp, spline16, spline36, spline64, oversample | Rekonstruktionsfunktion. Automatisch übernimmt den Filterkern des Ausgangsfilters. |
| <a id="scaling-custom-image-upscaler-window"></a>**Fensterfunktion** | auto | auto, none, box, dirichlet, triangle, cosine, hann, hanning, hamming, welch, kaiser, blackman, bohman, gaussian, quadratic, quadric, sinc, jinc, sphinx, cubic, hermite, bicubic, bcspline, catmull_rom, mitchell, robidoux, robidouxsharp, spline16, spline36, spline64, oversample | Auf den Filterkern angewendete Fensterfunktion. Automatisch übernimmt sie; Keine entfernt sie. |
| <a id="scaling-custom-image-upscaler-radius"></a>**Radius** | 3 | 0 bis 16 | Stützradius des Filterkerns. Nur für größenveränderliche Filterkerne verfügbar. Größere Radien tasten mehr Pixel ab. |
| <a id="scaling-custom-image-upscaler-clamp"></a>**Begrenzung** | 0 | 0 bis 1 | Unterdrückt negative Filtergewichte, um Ringing zu verringern. Höhere Werte machen das Ergebnis weicher. |
| <a id="scaling-custom-image-upscaler-blur"></a>**Unschärfe** | 0 | 0 bis 100 | Multiplikator für die Filterbreite. Unter 1 wird das Bild schärfer, über 1 weicher. 0 verwendet den Standardwert des Filters. |
| <a id="scaling-custom-image-upscaler-taper"></a>**Abflachung** | 0 | 0 bis 1 | Flacht das Zentrum des Rekonstruktionskerns ab. |
| <a id="scaling-custom-image-upscaler-anti-ringing"></a>**Unterdrückung von Ringing** | 0 | 0 bis 1 | Unterdrückt Überschwinger für diesen Filter. 0 übernimmt die globale Stärke der Unterdrückung von Ringing. |
| <a id="scaling-custom-image-upscaler-kernel-parameter-1"></a>**Filterkernparameter 1** | 0 | -100 bis 100 | Erster filterspezifischer Parameter. Nur verfügbar, wenn der ausgewählte Filterkern ihn unterstützt. |
| <a id="scaling-custom-image-upscaler-kernel-parameter-2"></a>**Filterkernparameter 2** | 0 | -100 bis 100 | Zweiter filterspezifischer Parameter. Nur verfügbar, wenn der ausgewählte Filterkern ihn unterstützt. |
| <a id="scaling-custom-image-upscaler-window-parameter-1"></a>**Fensterparameter 1** | 0 | -100 bis 100 | Erster fensterspezifischer Parameter. Nur verfügbar, wenn die ausgewählte Fensterfunktion ihn unterstützt. |
| <a id="scaling-custom-image-upscaler-window-parameter-2"></a>**Fensterparameter 2** | 0 | -100 bis 100 | Zweiter fensterspezifischer Parameter. Nur verfügbar, wenn die ausgewählte Fensterfunktion ihn unterstützt. |
| <a id="scaling-custom-image-upscaler-polar-ewa"></a>**Polar (EWA)** | Ausgangsfilter übernehmen | Ausgangsfilter übernehmen, Aus, Ein | Einen zweidimensionalen EWA-Filter verwenden. Bildmischer bleiben immer eindimensional. |

<a id="scaling-custom-image-downscaler"></a>

## Benutzerdefiniert: Verkleinerung des Bildes

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="scaling-custom-image-downscaler-enable-custom-settings"></a>**Benutzerdefinierte Einstellungen aktivieren** | Aus | Aus / Ein | Benutzerdefinierte Filtereinstellungen auf Grundlage des Ausgangsfilters verwenden. |
| <a id="scaling-custom-image-downscaler-starting-filter"></a>**Ausgangsfilter** | auto | auto, box, hermite, bilinear, bicubic, gaussian, catmull_rom, mitchell, lanczos | Basisvorlage für diesen benutzerdefinierten Filter. Ihre Werte werden übernommen, bis ein Parameter geändert wird. |
| <a id="scaling-custom-image-downscaler-kernel"></a>**Filterkern** | auto | auto, box, dirichlet, triangle, cosine, hann, hanning, hamming, welch, kaiser, blackman, bohman, gaussian, quadratic, quadric, sinc, jinc, sphinx, cubic, hermite, bicubic, bcspline, catmull_rom, mitchell, robidoux, robidouxsharp, spline16, spline36, spline64, oversample | Rekonstruktionsfunktion. Automatisch übernimmt den Filterkern des Ausgangsfilters. |
| <a id="scaling-custom-image-downscaler-window"></a>**Fensterfunktion** | auto | auto, none, box, dirichlet, triangle, cosine, hann, hanning, hamming, welch, kaiser, blackman, bohman, gaussian, quadratic, quadric, sinc, jinc, sphinx, cubic, hermite, bicubic, bcspline, catmull_rom, mitchell, robidoux, robidouxsharp, spline16, spline36, spline64, oversample | Auf den Filterkern angewendete Fensterfunktion. Automatisch übernimmt sie; Keine entfernt sie. |
| <a id="scaling-custom-image-downscaler-radius"></a>**Radius** | 1 | 0 bis 16 | Stützradius des Filterkerns. Nur für größenveränderliche Filterkerne verfügbar. Größere Radien tasten mehr Pixel ab. |
| <a id="scaling-custom-image-downscaler-clamp"></a>**Begrenzung** | 0 | 0 bis 1 | Unterdrückt negative Filtergewichte, um Ringing zu verringern. Höhere Werte machen das Ergebnis weicher. |
| <a id="scaling-custom-image-downscaler-blur"></a>**Unschärfe** | 0 | 0 bis 100 | Multiplikator für die Filterbreite. Unter 1 wird das Bild schärfer, über 1 weicher. 0 verwendet den Standardwert des Filters. |
| <a id="scaling-custom-image-downscaler-taper"></a>**Abflachung** | 0 | 0 bis 1 | Flacht das Zentrum des Rekonstruktionskerns ab. |
| <a id="scaling-custom-image-downscaler-anti-ringing"></a>**Unterdrückung von Ringing** | 0 | 0 bis 1 | Unterdrückt Überschwinger für diesen Filter. 0 übernimmt die globale Stärke der Unterdrückung von Ringing. |
| <a id="scaling-custom-image-downscaler-kernel-parameter-1"></a>**Filterkernparameter 1** | 0 | -100 bis 100 | Erster filterspezifischer Parameter. Nur verfügbar, wenn der ausgewählte Filterkern ihn unterstützt. |
| <a id="scaling-custom-image-downscaler-kernel-parameter-2"></a>**Filterkernparameter 2** | 0 | -100 bis 100 | Zweiter filterspezifischer Parameter. Nur verfügbar, wenn der ausgewählte Filterkern ihn unterstützt. |
| <a id="scaling-custom-image-downscaler-window-parameter-1"></a>**Fensterparameter 1** | 0 | -100 bis 100 | Erster fensterspezifischer Parameter. Nur verfügbar, wenn die ausgewählte Fensterfunktion ihn unterstützt. |
| <a id="scaling-custom-image-downscaler-window-parameter-2"></a>**Fensterparameter 2** | 0 | -100 bis 100 | Zweiter fensterspezifischer Parameter. Nur verfügbar, wenn die ausgewählte Fensterfunktion ihn unterstützt. |
| <a id="scaling-custom-image-downscaler-polar-ewa"></a>**Polar (EWA)** | Ausgangsfilter übernehmen | Ausgangsfilter übernehmen, Aus, Ein | Einen zweidimensionalen EWA-Filter verwenden. Bildmischer bleiben immer eindimensional. |

<a id="scaling-custom-plane-upscaler-chroma-alpha"></a>

## Benutzerdefiniert: Hochskalierung der Ebenen (Chroma / Alpha)

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="scaling-custom-plane-upscaler-chroma-alpha-enable-custom-settings"></a>**Benutzerdefinierte Einstellungen aktivieren** | Aus | Aus / Ein | Benutzerdefinierte Filtereinstellungen auf Grundlage des Ausgangsfilters verwenden. |
| <a id="scaling-custom-plane-upscaler-chroma-alpha-starting-filter"></a>**Ausgangsfilter** | auto | auto, nearest, bilinear, oversample, bicubic, gaussian, catmull_rom, lanczos, ewa_lanczos, ewa_lanczossharp, ewa_lanczos4sharpest | Basisvorlage für diesen benutzerdefinierten Filter. Ihre Werte werden übernommen, bis ein Parameter geändert wird. |
| <a id="scaling-custom-plane-upscaler-chroma-alpha-kernel"></a>**Filterkern** | auto | auto, box, dirichlet, triangle, cosine, hann, hanning, hamming, welch, kaiser, blackman, bohman, gaussian, quadratic, quadric, sinc, jinc, sphinx, cubic, hermite, bicubic, bcspline, catmull_rom, mitchell, robidoux, robidouxsharp, spline16, spline36, spline64, oversample | Rekonstruktionsfunktion. Automatisch übernimmt den Filterkern des Ausgangsfilters. |
| <a id="scaling-custom-plane-upscaler-chroma-alpha-window"></a>**Fensterfunktion** | auto | auto, none, box, dirichlet, triangle, cosine, hann, hanning, hamming, welch, kaiser, blackman, bohman, gaussian, quadratic, quadric, sinc, jinc, sphinx, cubic, hermite, bicubic, bcspline, catmull_rom, mitchell, robidoux, robidouxsharp, spline16, spline36, spline64, oversample | Auf den Filterkern angewendete Fensterfunktion. Automatisch übernimmt sie; Keine entfernt sie. |
| <a id="scaling-custom-plane-upscaler-chroma-alpha-radius"></a>**Radius** | 0 | 0 bis 16 | Stützradius des Filterkerns. Nur für größenveränderliche Filterkerne verfügbar. Größere Radien tasten mehr Pixel ab. |
| <a id="scaling-custom-plane-upscaler-chroma-alpha-clamp"></a>**Begrenzung** | 0 | 0 bis 1 | Unterdrückt negative Filtergewichte, um Ringing zu verringern. Höhere Werte machen das Ergebnis weicher. |
| <a id="scaling-custom-plane-upscaler-chroma-alpha-blur"></a>**Unschärfe** | 0 | 0 bis 100 | Multiplikator für die Filterbreite. Unter 1 wird das Bild schärfer, über 1 weicher. 0 verwendet den Standardwert des Filters. |
| <a id="scaling-custom-plane-upscaler-chroma-alpha-taper"></a>**Abflachung** | 0 | 0 bis 1 | Flacht das Zentrum des Rekonstruktionskerns ab. |
| <a id="scaling-custom-plane-upscaler-chroma-alpha-anti-ringing"></a>**Unterdrückung von Ringing** | 0 | 0 bis 1 | Unterdrückt Überschwinger für diesen Filter. 0 übernimmt die globale Stärke der Unterdrückung von Ringing. |
| <a id="scaling-custom-plane-upscaler-chroma-alpha-kernel-parameter-1"></a>**Filterkernparameter 1** | 0 | -100 bis 100 | Erster filterspezifischer Parameter. Nur verfügbar, wenn der ausgewählte Filterkern ihn unterstützt. |
| <a id="scaling-custom-plane-upscaler-chroma-alpha-kernel-parameter-2"></a>**Filterkernparameter 2** | 0 | -100 bis 100 | Zweiter filterspezifischer Parameter. Nur verfügbar, wenn der ausgewählte Filterkern ihn unterstützt. |
| <a id="scaling-custom-plane-upscaler-chroma-alpha-window-parameter-1"></a>**Fensterparameter 1** | 0 | -100 bis 100 | Erster fensterspezifischer Parameter. Nur verfügbar, wenn die ausgewählte Fensterfunktion ihn unterstützt. |
| <a id="scaling-custom-plane-upscaler-chroma-alpha-window-parameter-2"></a>**Fensterparameter 2** | 0 | -100 bis 100 | Zweiter fensterspezifischer Parameter. Nur verfügbar, wenn die ausgewählte Fensterfunktion ihn unterstützt. |
| <a id="scaling-custom-plane-upscaler-chroma-alpha-polar-ewa"></a>**Polar (EWA)** | Ausgangsfilter übernehmen | Ausgangsfilter übernehmen, Aus, Ein | Einen zweidimensionalen EWA-Filter verwenden. Bildmischer bleiben immer eindimensional. |

<a id="scaling-custom-plane-downscaler-chroma-alpha"></a>

## Benutzerdefiniert: Verkleinerung der Ebenen (Chroma / Alpha)

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="scaling-custom-plane-downscaler-chroma-alpha-enable-custom-settings"></a>**Benutzerdefinierte Einstellungen aktivieren** | Aus | Aus / Ein | Benutzerdefinierte Filtereinstellungen auf Grundlage des Ausgangsfilters verwenden. |
| <a id="scaling-custom-plane-downscaler-chroma-alpha-starting-filter"></a>**Ausgangsfilter** | auto | auto, box, hermite, bilinear, bicubic, gaussian, catmull_rom, mitchell, lanczos | Basisvorlage für diesen benutzerdefinierten Filter. Ihre Werte werden übernommen, bis ein Parameter geändert wird. |
| <a id="scaling-custom-plane-downscaler-chroma-alpha-kernel"></a>**Filterkern** | auto | auto, box, dirichlet, triangle, cosine, hann, hanning, hamming, welch, kaiser, blackman, bohman, gaussian, quadratic, quadric, sinc, jinc, sphinx, cubic, hermite, bicubic, bcspline, catmull_rom, mitchell, robidoux, robidouxsharp, spline16, spline36, spline64, oversample | Rekonstruktionsfunktion. Automatisch übernimmt den Filterkern des Ausgangsfilters. |
| <a id="scaling-custom-plane-downscaler-chroma-alpha-window"></a>**Fensterfunktion** | auto | auto, none, box, dirichlet, triangle, cosine, hann, hanning, hamming, welch, kaiser, blackman, bohman, gaussian, quadratic, quadric, sinc, jinc, sphinx, cubic, hermite, bicubic, bcspline, catmull_rom, mitchell, robidoux, robidouxsharp, spline16, spline36, spline64, oversample | Auf den Filterkern angewendete Fensterfunktion. Automatisch übernimmt sie; Keine entfernt sie. |
| <a id="scaling-custom-plane-downscaler-chroma-alpha-radius"></a>**Radius** | 0 | 0 bis 16 | Stützradius des Filterkerns. Nur für größenveränderliche Filterkerne verfügbar. Größere Radien tasten mehr Pixel ab. |
| <a id="scaling-custom-plane-downscaler-chroma-alpha-clamp"></a>**Begrenzung** | 0 | 0 bis 1 | Unterdrückt negative Filtergewichte, um Ringing zu verringern. Höhere Werte machen das Ergebnis weicher. |
| <a id="scaling-custom-plane-downscaler-chroma-alpha-blur"></a>**Unschärfe** | 0 | 0 bis 100 | Multiplikator für die Filterbreite. Unter 1 wird das Bild schärfer, über 1 weicher. 0 verwendet den Standardwert des Filters. |
| <a id="scaling-custom-plane-downscaler-chroma-alpha-taper"></a>**Abflachung** | 0 | 0 bis 1 | Flacht das Zentrum des Rekonstruktionskerns ab. |
| <a id="scaling-custom-plane-downscaler-chroma-alpha-anti-ringing"></a>**Unterdrückung von Ringing** | 0 | 0 bis 1 | Unterdrückt Überschwinger für diesen Filter. 0 übernimmt die globale Stärke der Unterdrückung von Ringing. |
| <a id="scaling-custom-plane-downscaler-chroma-alpha-kernel-parameter-1"></a>**Filterkernparameter 1** | 0 | -100 bis 100 | Erster filterspezifischer Parameter. Nur verfügbar, wenn der ausgewählte Filterkern ihn unterstützt. |
| <a id="scaling-custom-plane-downscaler-chroma-alpha-kernel-parameter-2"></a>**Filterkernparameter 2** | 0 | -100 bis 100 | Zweiter filterspezifischer Parameter. Nur verfügbar, wenn der ausgewählte Filterkern ihn unterstützt. |
| <a id="scaling-custom-plane-downscaler-chroma-alpha-window-parameter-1"></a>**Fensterparameter 1** | 0 | -100 bis 100 | Erster fensterspezifischer Parameter. Nur verfügbar, wenn die ausgewählte Fensterfunktion ihn unterstützt. |
| <a id="scaling-custom-plane-downscaler-chroma-alpha-window-parameter-2"></a>**Fensterparameter 2** | 0 | -100 bis 100 | Zweiter fensterspezifischer Parameter. Nur verfügbar, wenn die ausgewählte Fensterfunktion ihn unterstützt. |
| <a id="scaling-custom-plane-downscaler-chroma-alpha-polar-ewa"></a>**Polar (EWA)** | Ausgangsfilter übernehmen | Ausgangsfilter übernehmen, Aus, Ein | Einen zweidimensionalen EWA-Filter verwenden. Bildmischer bleiben immer eindimensional. |

<a id="scaling-custom-frame-mixer"></a>

## Benutzerdefiniert: Bildmischer

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="scaling-custom-frame-mixer-enable-custom-settings"></a>**Benutzerdefinierte Einstellungen aktivieren** | Aus | Aus / Ein | Benutzerdefinierte Filtereinstellungen auf Grundlage des Ausgangsfilters verwenden. |
| <a id="scaling-custom-frame-mixer-starting-filter"></a>**Ausgangsfilter** | auto | auto, oversample, hermite, linear, cubic, mitchell_clamp | Basisvorlage für diesen benutzerdefinierten Filter. Ihre Werte werden übernommen, bis ein Parameter geändert wird. |
| <a id="scaling-custom-frame-mixer-kernel"></a>**Filterkern** | auto | auto, box, dirichlet, triangle, cosine, hann, hanning, hamming, welch, kaiser, blackman, bohman, gaussian, quadratic, quadric, sinc, jinc, sphinx, cubic, hermite, bicubic, bcspline, catmull_rom, mitchell, robidoux, robidouxsharp, spline16, spline36, spline64, oversample | Rekonstruktionsfunktion. Automatisch übernimmt den Filterkern des Ausgangsfilters. |
| <a id="scaling-custom-frame-mixer-window"></a>**Fensterfunktion** | auto | auto, none, box, dirichlet, triangle, cosine, hann, hanning, hamming, welch, kaiser, blackman, bohman, gaussian, quadratic, quadric, sinc, jinc, sphinx, cubic, hermite, bicubic, bcspline, catmull_rom, mitchell, robidoux, robidouxsharp, spline16, spline36, spline64, oversample | Auf den Filterkern angewendete Fensterfunktion. Automatisch übernimmt sie; Keine entfernt sie. |
| <a id="scaling-custom-frame-mixer-radius"></a>**Radius** | 0 | 0 bis 16 | Stützradius des Filterkerns. Nur für größenveränderliche Filterkerne verfügbar. Größere Radien tasten mehr Pixel ab. |
| <a id="scaling-custom-frame-mixer-clamp"></a>**Begrenzung** | 0 | 0 bis 1 | Unterdrückt negative Filtergewichte, um Ringing zu verringern. Höhere Werte machen das Ergebnis weicher. |
| <a id="scaling-custom-frame-mixer-blur"></a>**Unschärfe** | 0 | 0 bis 100 | Multiplikator für die Filterbreite. Unter 1 wird das Bild schärfer, über 1 weicher. 0 verwendet den Standardwert des Filters. |
| <a id="scaling-custom-frame-mixer-taper"></a>**Abflachung** | 0 | 0 bis 1 | Flacht das Zentrum des Rekonstruktionskerns ab. |
| <a id="scaling-custom-frame-mixer-anti-ringing"></a>**Unterdrückung von Ringing** | 0 | 0 bis 1 | Unterdrückt Überschwinger für diesen Filter. 0 übernimmt die globale Stärke der Unterdrückung von Ringing. |
| <a id="scaling-custom-frame-mixer-kernel-parameter-1"></a>**Filterkernparameter 1** | 0 | -100 bis 100 | Erster filterspezifischer Parameter. Nur verfügbar, wenn der ausgewählte Filterkern ihn unterstützt. |
| <a id="scaling-custom-frame-mixer-kernel-parameter-2"></a>**Filterkernparameter 2** | 0 | -100 bis 100 | Zweiter filterspezifischer Parameter. Nur verfügbar, wenn der ausgewählte Filterkern ihn unterstützt. |
| <a id="scaling-custom-frame-mixer-window-parameter-1"></a>**Fensterparameter 1** | 0 | -100 bis 100 | Erster fensterspezifischer Parameter. Nur verfügbar, wenn die ausgewählte Fensterfunktion ihn unterstützt. |
| <a id="scaling-custom-frame-mixer-window-parameter-2"></a>**Fensterparameter 2** | 0 | -100 bis 100 | Zweiter fensterspezifischer Parameter. Nur verfügbar, wenn die ausgewählte Fensterfunktion ihn unterstützt. |
| <a id="scaling-custom-frame-mixer-polar-ewa"></a>**Polar (EWA)** | Ausgangsfilter übernehmen | Ausgangsfilter übernehmen, Aus, Ein | Einen zweidimensionalen EWA-Filter verwenden. Bildmischer bleiben immer eindimensional. |
