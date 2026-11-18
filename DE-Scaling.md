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

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="scaling-filters-image-upscaler"></a>**Bild-Hochskalierer** | Rekonstruiert Bilddetails beim Vergrößern des Videos. 'Benutzerdefiniert' übernimmt den ausgewählten Filter zur Bearbeitung. |
| <a id="scaling-filters-image-downscaler"></a>**Verkleinerung des Bildes** | Filtert das Bild beim Verkleinern des Videos. Benutzerdefiniert übernimmt den ausgewählten Filter zur Bearbeitung. |
| <a id="scaling-filters-plane-upscaler-chroma-alpha"></a>**Hochskalierung der Ebenen (Chroma / Alpha)** | Rekonstruiert unterabgetastete Ebenen für Chroma oder Alpha vor der Bildskalierung. |
| <a id="scaling-filters-plane-downscaler-chroma-alpha"></a>**Verkleinerung der Ebenen (Chroma / Alpha)** | Filtert die Ebenen für Chroma oder Alpha beim Verringern ihrer Auflösung. |
| <a id="scaling-filters-frame-mixer"></a>**Bildmischer** | Bestimmt bei Smooth Motion, wie benachbarte Videobilder gemischt werden. Mehr Mischung kann Bewegungen gleichmäßiger machen und zugleich sichtbare Doppelkonturen erzeugen. |
| <a id="scaling-filters-global-anti-ringing"></a>**Globale Unterdrückung von Ringing** | Unterdrückt helle und dunkle Säume an kontrastreichen Kanten, etwa um weiße Schrift. Hohe Stärke kann Kanten weicher wirken lassen. |
| <a id="scaling-filters-enable-smooth-motion"></a>**Smooth Motion aktivieren** | Mischt Videobilder, um Ruckeln bei unterschiedlichen Video- und Bildschirmbildraten zu verringern. |
| <a id="scaling-filters-present-in-advance"></a>**Bilder im Voraus ausgeben** | Bilder, die vorab an das Display gehen. Mehr fängt Renderspitzen ab, erhöht aber die Latenz. Automatisch erhöht nur nach verspäteten Bildern. |
| <a id="scaling-filters-oversample-threshold"></a>**Schwellenwert für Oversampling** | Zeigt ein ganzes Bild statt einer Mischung, wenn das andere weniger als diesen Anteil einer Bildwiederholung abdeckt. Weniger Doppelkanten; 0 mischt immer. |
| <a id="scaling-filters-skip-downscale-anti-aliasing"></a>**Kantenglättung beim Herunterskalieren überspringen** | Schnelleres Verkleinern ohne Kantenglättung. Kann Moiré und Treppenkanten erzeugen. |
| <a id="scaling-filters-preserve-frame-mixer-cache"></a>**Zwischenspeicher des Bildmischers beibehalten** | Verwendet gemischte Bilder nach Größen- oder Einstellungsänderungen weiter. Glattere Übergänge, kurz aber ältere Qualität. |

<a id="scaling-rtx-video-super-resolution"></a>

## RTX Video Super Resolution

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="scaling-rtx-video-super-resolution-rtx-video-super-resolution"></a>**RTX Video Super Resolution** | Fordert NVIDIA-Hochskalierung an, wenn das Videobild vergrößert wird. Vergleiche Schrift und feine Texturen mit dem normalen Skalierungsfilter. Super Resolution muss in der NVIDIA App aktiv sein. |

<a id="scaling-custom-image-upscaler"></a>

## Benutzerdefiniert: Hochskalierung des Bildes

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="scaling-custom-image-upscaler-enable-custom-settings"></a>**Benutzerdefinierte Einstellungen aktivieren** | Benutzerdefinierte Filtereinstellungen auf Grundlage des Ausgangsfilters verwenden. |
| <a id="scaling-custom-image-upscaler-starting-filter"></a>**Ausgangsfilter** | Basisvorlage für diesen benutzerdefinierten Filter. Ihre Werte werden übernommen, bis ein Parameter geändert wird. |
| <a id="scaling-custom-image-upscaler-kernel"></a>**Filterkern** | Rekonstruktionsfunktion. Automatisch übernimmt den Filterkern des Ausgangsfilters. |
| <a id="scaling-custom-image-upscaler-window"></a>**Fensterfunktion** | Auf den Filterkern angewendete Fensterfunktion. Automatisch übernimmt sie; Keine entfernt sie. |
| <a id="scaling-custom-image-upscaler-radius"></a>**Radius** | Stützradius des Filterkerns. Nur für größenveränderliche Filterkerne verfügbar. Größere Radien tasten mehr Pixel ab. |
| <a id="scaling-custom-image-upscaler-clamp"></a>**Begrenzung** | Unterdrückt negative Filtergewichte, um Ringing zu verringern. Höhere Werte machen das Ergebnis weicher. |
| <a id="scaling-custom-image-upscaler-blur"></a>**Unschärfe** | Multiplikator für die Filterbreite. Unter 1 wird das Bild schärfer, über 1 weicher. 0 verwendet den Standardwert des Filters. |
| <a id="scaling-custom-image-upscaler-taper"></a>**Abflachung** | Flacht das Zentrum des Rekonstruktionskerns ab. |
| <a id="scaling-custom-image-upscaler-anti-ringing"></a>**Unterdrückung von Ringing** | Unterdrückt Überschwinger für diesen Filter. 0 übernimmt die globale Stärke der Unterdrückung von Ringing. |
| <a id="scaling-custom-image-upscaler-kernel-parameter-1"></a>**Filterkernparameter 1** | Erster filterspezifischer Parameter. Nur verfügbar, wenn der ausgewählte Filterkern ihn unterstützt. |
| <a id="scaling-custom-image-upscaler-kernel-parameter-2"></a>**Filterkernparameter 2** | Zweiter filterspezifischer Parameter. Nur verfügbar, wenn der ausgewählte Filterkern ihn unterstützt. |
| <a id="scaling-custom-image-upscaler-window-parameter-1"></a>**Fensterparameter 1** | Erster fensterspezifischer Parameter. Nur verfügbar, wenn die ausgewählte Fensterfunktion ihn unterstützt. |
| <a id="scaling-custom-image-upscaler-window-parameter-2"></a>**Fensterparameter 2** | Zweiter fensterspezifischer Parameter. Nur verfügbar, wenn die ausgewählte Fensterfunktion ihn unterstützt. |
| <a id="scaling-custom-image-upscaler-polar-ewa"></a>**Polar (EWA)** | Einen zweidimensionalen EWA-Filter verwenden. Bildmischer bleiben immer eindimensional. |

<a id="scaling-custom-image-downscaler"></a>

## Benutzerdefiniert: Verkleinerung des Bildes

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="scaling-custom-image-downscaler-enable-custom-settings"></a>**Benutzerdefinierte Einstellungen aktivieren** | Benutzerdefinierte Filtereinstellungen auf Grundlage des Ausgangsfilters verwenden. |
| <a id="scaling-custom-image-downscaler-starting-filter"></a>**Ausgangsfilter** | Basisvorlage für diesen benutzerdefinierten Filter. Ihre Werte werden übernommen, bis ein Parameter geändert wird. |
| <a id="scaling-custom-image-downscaler-kernel"></a>**Filterkern** | Rekonstruktionsfunktion. Automatisch übernimmt den Filterkern des Ausgangsfilters. |
| <a id="scaling-custom-image-downscaler-window"></a>**Fensterfunktion** | Auf den Filterkern angewendete Fensterfunktion. Automatisch übernimmt sie; Keine entfernt sie. |
| <a id="scaling-custom-image-downscaler-radius"></a>**Radius** | Stützradius des Filterkerns. Nur für größenveränderliche Filterkerne verfügbar. Größere Radien tasten mehr Pixel ab. |
| <a id="scaling-custom-image-downscaler-clamp"></a>**Begrenzung** | Unterdrückt negative Filtergewichte, um Ringing zu verringern. Höhere Werte machen das Ergebnis weicher. |
| <a id="scaling-custom-image-downscaler-blur"></a>**Unschärfe** | Multiplikator für die Filterbreite. Unter 1 wird das Bild schärfer, über 1 weicher. 0 verwendet den Standardwert des Filters. |
| <a id="scaling-custom-image-downscaler-taper"></a>**Abflachung** | Flacht das Zentrum des Rekonstruktionskerns ab. |
| <a id="scaling-custom-image-downscaler-anti-ringing"></a>**Unterdrückung von Ringing** | Unterdrückt Überschwinger für diesen Filter. 0 übernimmt die globale Stärke der Unterdrückung von Ringing. |
| <a id="scaling-custom-image-downscaler-kernel-parameter-1"></a>**Filterkernparameter 1** | Erster filterspezifischer Parameter. Nur verfügbar, wenn der ausgewählte Filterkern ihn unterstützt. |
| <a id="scaling-custom-image-downscaler-kernel-parameter-2"></a>**Filterkernparameter 2** | Zweiter filterspezifischer Parameter. Nur verfügbar, wenn der ausgewählte Filterkern ihn unterstützt. |
| <a id="scaling-custom-image-downscaler-window-parameter-1"></a>**Fensterparameter 1** | Erster fensterspezifischer Parameter. Nur verfügbar, wenn die ausgewählte Fensterfunktion ihn unterstützt. |
| <a id="scaling-custom-image-downscaler-window-parameter-2"></a>**Fensterparameter 2** | Zweiter fensterspezifischer Parameter. Nur verfügbar, wenn die ausgewählte Fensterfunktion ihn unterstützt. |
| <a id="scaling-custom-image-downscaler-polar-ewa"></a>**Polar (EWA)** | Einen zweidimensionalen EWA-Filter verwenden. Bildmischer bleiben immer eindimensional. |

<a id="scaling-custom-plane-upscaler-chroma-alpha"></a>

## Benutzerdefiniert: Hochskalierung der Ebenen (Chroma / Alpha)

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="scaling-custom-plane-upscaler-chroma-alpha-enable-custom-settings"></a>**Benutzerdefinierte Einstellungen aktivieren** | Benutzerdefinierte Filtereinstellungen auf Grundlage des Ausgangsfilters verwenden. |
| <a id="scaling-custom-plane-upscaler-chroma-alpha-starting-filter"></a>**Ausgangsfilter** | Basisvorlage für diesen benutzerdefinierten Filter. Ihre Werte werden übernommen, bis ein Parameter geändert wird. |
| <a id="scaling-custom-plane-upscaler-chroma-alpha-kernel"></a>**Filterkern** | Rekonstruktionsfunktion. Automatisch übernimmt den Filterkern des Ausgangsfilters. |
| <a id="scaling-custom-plane-upscaler-chroma-alpha-window"></a>**Fensterfunktion** | Auf den Filterkern angewendete Fensterfunktion. Automatisch übernimmt sie; Keine entfernt sie. |
| <a id="scaling-custom-plane-upscaler-chroma-alpha-radius"></a>**Radius** | Stützradius des Filterkerns. Nur für größenveränderliche Filterkerne verfügbar. Größere Radien tasten mehr Pixel ab. |
| <a id="scaling-custom-plane-upscaler-chroma-alpha-clamp"></a>**Begrenzung** | Unterdrückt negative Filtergewichte, um Ringing zu verringern. Höhere Werte machen das Ergebnis weicher. |
| <a id="scaling-custom-plane-upscaler-chroma-alpha-blur"></a>**Unschärfe** | Multiplikator für die Filterbreite. Unter 1 wird das Bild schärfer, über 1 weicher. 0 verwendet den Standardwert des Filters. |
| <a id="scaling-custom-plane-upscaler-chroma-alpha-taper"></a>**Abflachung** | Flacht das Zentrum des Rekonstruktionskerns ab. |
| <a id="scaling-custom-plane-upscaler-chroma-alpha-anti-ringing"></a>**Unterdrückung von Ringing** | Unterdrückt Überschwinger für diesen Filter. 0 übernimmt die globale Stärke der Unterdrückung von Ringing. |
| <a id="scaling-custom-plane-upscaler-chroma-alpha-kernel-parameter-1"></a>**Filterkernparameter 1** | Erster filterspezifischer Parameter. Nur verfügbar, wenn der ausgewählte Filterkern ihn unterstützt. |
| <a id="scaling-custom-plane-upscaler-chroma-alpha-kernel-parameter-2"></a>**Filterkernparameter 2** | Zweiter filterspezifischer Parameter. Nur verfügbar, wenn der ausgewählte Filterkern ihn unterstützt. |
| <a id="scaling-custom-plane-upscaler-chroma-alpha-window-parameter-1"></a>**Fensterparameter 1** | Erster fensterspezifischer Parameter. Nur verfügbar, wenn die ausgewählte Fensterfunktion ihn unterstützt. |
| <a id="scaling-custom-plane-upscaler-chroma-alpha-window-parameter-2"></a>**Fensterparameter 2** | Zweiter fensterspezifischer Parameter. Nur verfügbar, wenn die ausgewählte Fensterfunktion ihn unterstützt. |
| <a id="scaling-custom-plane-upscaler-chroma-alpha-polar-ewa"></a>**Polar (EWA)** | Einen zweidimensionalen EWA-Filter verwenden. Bildmischer bleiben immer eindimensional. |

<a id="scaling-custom-plane-downscaler-chroma-alpha"></a>

## Benutzerdefiniert: Verkleinerung der Ebenen (Chroma / Alpha)

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="scaling-custom-plane-downscaler-chroma-alpha-enable-custom-settings"></a>**Benutzerdefinierte Einstellungen aktivieren** | Benutzerdefinierte Filtereinstellungen auf Grundlage des Ausgangsfilters verwenden. |
| <a id="scaling-custom-plane-downscaler-chroma-alpha-starting-filter"></a>**Ausgangsfilter** | Basisvorlage für diesen benutzerdefinierten Filter. Ihre Werte werden übernommen, bis ein Parameter geändert wird. |
| <a id="scaling-custom-plane-downscaler-chroma-alpha-kernel"></a>**Filterkern** | Rekonstruktionsfunktion. Automatisch übernimmt den Filterkern des Ausgangsfilters. |
| <a id="scaling-custom-plane-downscaler-chroma-alpha-window"></a>**Fensterfunktion** | Auf den Filterkern angewendete Fensterfunktion. Automatisch übernimmt sie; Keine entfernt sie. |
| <a id="scaling-custom-plane-downscaler-chroma-alpha-radius"></a>**Radius** | Stützradius des Filterkerns. Nur für größenveränderliche Filterkerne verfügbar. Größere Radien tasten mehr Pixel ab. |
| <a id="scaling-custom-plane-downscaler-chroma-alpha-clamp"></a>**Begrenzung** | Unterdrückt negative Filtergewichte, um Ringing zu verringern. Höhere Werte machen das Ergebnis weicher. |
| <a id="scaling-custom-plane-downscaler-chroma-alpha-blur"></a>**Unschärfe** | Multiplikator für die Filterbreite. Unter 1 wird das Bild schärfer, über 1 weicher. 0 verwendet den Standardwert des Filters. |
| <a id="scaling-custom-plane-downscaler-chroma-alpha-taper"></a>**Abflachung** | Flacht das Zentrum des Rekonstruktionskerns ab. |
| <a id="scaling-custom-plane-downscaler-chroma-alpha-anti-ringing"></a>**Unterdrückung von Ringing** | Unterdrückt Überschwinger für diesen Filter. 0 übernimmt die globale Stärke der Unterdrückung von Ringing. |
| <a id="scaling-custom-plane-downscaler-chroma-alpha-kernel-parameter-1"></a>**Filterkernparameter 1** | Erster filterspezifischer Parameter. Nur verfügbar, wenn der ausgewählte Filterkern ihn unterstützt. |
| <a id="scaling-custom-plane-downscaler-chroma-alpha-kernel-parameter-2"></a>**Filterkernparameter 2** | Zweiter filterspezifischer Parameter. Nur verfügbar, wenn der ausgewählte Filterkern ihn unterstützt. |
| <a id="scaling-custom-plane-downscaler-chroma-alpha-window-parameter-1"></a>**Fensterparameter 1** | Erster fensterspezifischer Parameter. Nur verfügbar, wenn die ausgewählte Fensterfunktion ihn unterstützt. |
| <a id="scaling-custom-plane-downscaler-chroma-alpha-window-parameter-2"></a>**Fensterparameter 2** | Zweiter fensterspezifischer Parameter. Nur verfügbar, wenn die ausgewählte Fensterfunktion ihn unterstützt. |
| <a id="scaling-custom-plane-downscaler-chroma-alpha-polar-ewa"></a>**Polar (EWA)** | Einen zweidimensionalen EWA-Filter verwenden. Bildmischer bleiben immer eindimensional. |

<a id="scaling-custom-frame-mixer"></a>

## Benutzerdefiniert: Bildmischer

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="scaling-custom-frame-mixer-enable-custom-settings"></a>**Benutzerdefinierte Einstellungen aktivieren** | Benutzerdefinierte Filtereinstellungen auf Grundlage des Ausgangsfilters verwenden. |
| <a id="scaling-custom-frame-mixer-starting-filter"></a>**Ausgangsfilter** | Basisvorlage für diesen benutzerdefinierten Filter. Ihre Werte werden übernommen, bis ein Parameter geändert wird. |
| <a id="scaling-custom-frame-mixer-kernel"></a>**Filterkern** | Rekonstruktionsfunktion. Automatisch übernimmt den Filterkern des Ausgangsfilters. |
| <a id="scaling-custom-frame-mixer-window"></a>**Fensterfunktion** | Auf den Filterkern angewendete Fensterfunktion. Automatisch übernimmt sie; Keine entfernt sie. |
| <a id="scaling-custom-frame-mixer-radius"></a>**Radius** | Stützradius des Filterkerns. Nur für größenveränderliche Filterkerne verfügbar. Größere Radien tasten mehr Pixel ab. |
| <a id="scaling-custom-frame-mixer-clamp"></a>**Begrenzung** | Unterdrückt negative Filtergewichte, um Ringing zu verringern. Höhere Werte machen das Ergebnis weicher. |
| <a id="scaling-custom-frame-mixer-blur"></a>**Unschärfe** | Multiplikator für die Filterbreite. Unter 1 wird das Bild schärfer, über 1 weicher. 0 verwendet den Standardwert des Filters. |
| <a id="scaling-custom-frame-mixer-taper"></a>**Abflachung** | Flacht das Zentrum des Rekonstruktionskerns ab. |
| <a id="scaling-custom-frame-mixer-anti-ringing"></a>**Unterdrückung von Ringing** | Unterdrückt Überschwinger für diesen Filter. 0 übernimmt die globale Stärke der Unterdrückung von Ringing. |
| <a id="scaling-custom-frame-mixer-kernel-parameter-1"></a>**Filterkernparameter 1** | Erster filterspezifischer Parameter. Nur verfügbar, wenn der ausgewählte Filterkern ihn unterstützt. |
| <a id="scaling-custom-frame-mixer-kernel-parameter-2"></a>**Filterkernparameter 2** | Zweiter filterspezifischer Parameter. Nur verfügbar, wenn der ausgewählte Filterkern ihn unterstützt. |
| <a id="scaling-custom-frame-mixer-window-parameter-1"></a>**Fensterparameter 1** | Erster fensterspezifischer Parameter. Nur verfügbar, wenn die ausgewählte Fensterfunktion ihn unterstützt. |
| <a id="scaling-custom-frame-mixer-window-parameter-2"></a>**Fensterparameter 2** | Zweiter fensterspezifischer Parameter. Nur verfügbar, wenn die ausgewählte Fensterfunktion ihn unterstützt. |
| <a id="scaling-custom-frame-mixer-polar-ewa"></a>**Polar (EWA)** | Einen zweidimensionalen EWA-Filter verwenden. Bildmischer bleiben immer eindimensional. |
