[English](https://github.com/mryx007/FrankyRenderer/wiki/HDR-and-Color-Mapping) · **Deutsch**

[Startseite](DE-Home) · [Menü bedienen](DE-Using-the-menu) · [Fehlerbehebung](DE-Troubleshooting)

Tone Mapping passt den Helligkeitsumfang an. Gamut Mapping behandelt Farben außerhalb des Zielfarbraums. Die HDR-Ausgabe und der Schalter für Windows HDR beeinflussen, welchen Signalweg FrankyRenderer verwendet.

| Ziel | Passender Modus |
| --- | --- |
| HDR an ein Display mit eigener HDR-Verarbeitung übergeben | HDR durchreichen |
| HDR beibehalten und Spitzen für ein Display mit geringer Spitzenhelligkeit abrollen | HDR auf Spitzenhelligkeit der Anzeige abbilden |
| HDR auf einem SDR-Ausgabepfad ansehen | HDR in SDR umwandeln |

Im Modus für die Spitzenhelligkeit verwendet der Wert **0** den von Windows gemeldeten Wert. Beim manuellen Einstellen sind **80–10.000 Nits** gültig. Die SDR-Zielhelligkeit gehört zum SDR-Pfad. Mit **RTX Video HDR** kann der NVIDIA-Treiber SDR in HDR umwandeln. Er braucht eine RTX-GPU, aktiviertes Windows HDR und den passenden Schalter in der NVIDIA-App.

**Dolby Vision verwenden** ist standardmäßig aktiv. Aus nutzt für Profil 7 und 8 die kompatible HDR10- oder HLG-Basisschicht. Profil 5 behält die Dolby-Vision-Verarbeitung. Für den tatsächlichen Ausgabepfad sind die Ausgabeeinstellung und die Anzeige maßgeblich. Prüfe die Angaben unter Strg+J.

Für HDR10+ ist **Auto (Metadaten)** als Tone-Mapping-Funktion ein Ausgangspunkt. Für dynamische Helligkeitsanpassung kannst du die Spitzenerkennung und Spline vergleichen. Prüfe helle Details, Schatten und Helligkeitswechsel bei Szenenschnitten. Die Zonenregler unter Tone Controls wirken abhängig von der gewählten Helligkeitszone.

**Auf dieser Seite**

- [Ausgabe von HDR](#hdr-color-mapping-hdr-output)
- [Erkennung der Spitzenhelligkeit für HDR](#hdr-color-mapping-hdr-peak-detection)
- [Knickpunkt des Tone Mappings](#hdr-color-mapping-tone-mapping-knee)
- [Konstanten für Tone Mapping](#hdr-color-mapping-tone-mapping-constants)
- [Kontrastwiederherstellung](#hdr-color-mapping-contrast-recovery)
- [Konstanten für Gamut Mapping](#hdr-color-mapping-gamut-mapping-constants)
- [Qualität der LUTs für die Farbumrechnung](#hdr-color-mapping-mapping-lut-quality)
- [Visualisierung der Farbumrechnung](#hdr-color-mapping-mapping-visualization)
- [Erweiterung und Metadaten](#hdr-color-mapping-expansion-metadata)
- [Tiefen](#hdr-color-mapping-shadows)
- [Mitteltöne](#hdr-color-mapping-midtones)
- [Lichter](#hdr-color-mapping-highlights)

<a id="hdr-color-mapping-hdr-output"></a>

## Ausgabe von HDR

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="hdr-color-mapping-hdr-output-hdr-mode"></a>**Modus für HDR** | HDR in SDR umrechnen | HDR an den Bildschirm weitergeben, HDR an die Spitzenhelligkeit des Bildschirms anpassen, HDR in SDR umrechnen | HDR an das Display weitergeben; HDR behalten, aber Spitzlichter über der Display-Spitze absenken, für Bildschirme ohne eigenes Tone Mapping; oder in SDR umrechnen. |
| <a id="hdr-color-mapping-hdr-output-switch-windows-hdr"></a>**Windows-HDR umschalten** | Nicht ändern | Nicht ändern, Im Vollbild einschalten, Einschalten, Im Vollbild ein-/ausschalten, Ein-/ausschalten | Schaltet Windows-HDR für die Wiedergabe ein oder aus und stellt es danach wieder her. |
| <a id="hdr-color-mapping-hdr-output-hdr-target-peak-0-auto"></a>**Zielspitzenhelligkeit für HDR (0 = automatisch)** | 0 | 0 oder 80 bis 10.000 Nits | Spitzenhelligkeit für die Anpassung an die Display-Spitze, in Nits. 0 nimmt den Wert von Windows, bei manchen Laptops abhängig von der Helligkeit. |
| <a id="hdr-color-mapping-hdr-output-sdr-target-brightness-nits"></a>**Zielhelligkeit für SDR (Nits)** | 203 | 40 bis 1000 | Zielleuchtdichte für die Umrechnung von HDR in SDR und das Referenzweiß für SDR bei der Ausgabe von HDR. |
| <a id="hdr-color-mapping-hdr-output-tone-mapping-function"></a>**Funktion für Tone Mapping** | Automatisch (Metadaten) | Automatisch (Metadaten), Spline, BT.2390, BT.2446A, Reinhard, Mobius, Hable, ST 2094-40 (HDR10+), ST 2094-10, Abschneiden, Gamma, Linear, Lineares Licht | Komprimiert die Quellhelligkeit auf den Ausgabebereich. Darunter erscheinen die Einstellungen des jeweiligen Algorithmus. |
| <a id="hdr-color-mapping-hdr-output-gamut-mapping-function"></a>**Funktion für Gamut Mapping** | Standard (libplacebo) | Standard (libplacebo), Wahrnehmungsorientiert, Relativ farbmetrisch, Softclip, Sättigung, Entsättigen, Abdunkeln, Abschneiden, Absolut farbmetrisch, Farben außerhalb des Farbumfangs hervorheben, Linear | Überführt die Quellfarben in den unterstützten Farbumfang des Ausgabebildschirms. |
| <a id="hdr-color-mapping-hdr-output-rtx-video-hdr"></a>**RTX Video HDR** | Aus | Aus / Ein | KI-Umwandlung von SDR in HDR durch den NVIDIA-Treiber. Braucht Windows-HDR, eine RTX-GPU und RTX Video HDR in der NVIDIA App. |
| <a id="hdr-color-mapping-hdr-output-use-dolby-vision"></a>**Dolby Vision verwenden** | Ein | Aus / Ein | Aus spielt Dolby Vision Profil 7 und 8 als HDR10 oder HLG ab. Profil 5 nutzt immer Dolby Vision. |

<a id="hdr-color-mapping-hdr-peak-detection"></a>

## Erkennung der Spitzenhelligkeit für HDR

Die Glättung und Szenenschwellen bestimmen, wie schnell die geschätzte Spitzenhelligkeit auf Änderungen reagiert.

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="hdr-color-mapping-hdr-peak-detection-enable-peak-detection"></a>**Spitzenhelligkeitserkennung aktivieren** | Ein | Aus / Ein | Misst die Szenenhelligkeit, um das Tone Mapping für HDR an das Video anzupassen. |
| <a id="hdr-color-mapping-hdr-peak-detection-allow-delayed-peak-detection"></a>**Verzögerte Spitzenhelligkeitserkennung zulassen** | Aus | Aus / Ein | Verwendet eine verzögerte Helligkeitsmessung, um den Synchronisierungsaufwand zu verringern. |
| <a id="hdr-color-mapping-hdr-peak-detection-show-clipping"></a><a id="hdr-color-mapping-hdr-output-show-clipping"></a>**Übersteuerung anzeigen** | Aus | Aus / Ein | Hebt Werte außerhalb des Zielbereichs hervor, um die Umrechnungseinstellungen zu beurteilen. |
| <a id="hdr-color-mapping-hdr-peak-detection-smoothing-period"></a>**Glättungszeitraum** | 20 | 0 bis 1000 | Glättet die Messwerte der Spitzenhelligkeit über die Zeit. Höhere Werte verlangsamen die Anpassung. |
| <a id="hdr-color-mapping-hdr-peak-detection-scene-threshold-low"></a>**Untere Szenenwechselschwelle** | 1 | 0 bis 100 | Untere Schwelle für Szenenwechsel. Bestimmt zusammen mit der oberen Schwelle, wie schnell die Spitzenhelligkeitserkennung reagiert. |
| <a id="hdr-color-mapping-hdr-peak-detection-scene-threshold-high"></a>**Obere Szenenwechselschwelle** | 3 | 0 bis 100 | Obere Schwelle für Szenenwechsel. Darf nicht unter der unteren Schwelle liegen. |
| <a id="hdr-color-mapping-hdr-peak-detection-percentile"></a>**Perzentil** | 100 | 0 bis 100 | Verwendet ein Helligkeitsperzentil statt des hellsten einzelnen Pixels. 100 verwendet das Maximum. |
| <a id="hdr-color-mapping-hdr-peak-detection-black-cutoff"></a>**Schwarzuntergrenze** | 1 | 0 bis 100 | Schließt sehr dunkle Pixel aus der Statistik zur Erkennung der Spitzenhelligkeit in HDR aus. |

<a id="hdr-color-mapping-tone-mapping-knee"></a>

## Knickpunkt des Tone Mappings

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="hdr-color-mapping-tone-mapping-knee-knee-adaptation"></a>**Knickpunktanpassung** | 0,4 | 0 bis 1 | Passt den Knickpunkt an die Szenenhelligkeit an. Wird von ST 2094 und Spline verwendet. |
| <a id="hdr-color-mapping-tone-mapping-knee-knee-minimum"></a>**Minimaler Knickpunkt** | 0,1 | 0 bis 0,5 | Untergrenze des adaptiven Knickpunkts im normalisierten PQ-Wertebereich. |
| <a id="hdr-color-mapping-tone-mapping-knee-knee-maximum"></a>**Maximaler Knickpunkt** | 0,8 | 0,5 bis 1 | Obergrenze des adaptiven Knickpunkts im normalisierten PQ-Wertebereich. |
| <a id="hdr-color-mapping-tone-mapping-knee-knee-default"></a>**Standardknickpunkt** | 0,4 | 0 bis 1 | Verwendeter Knickpunkt, wenn die mittlere Szenenhelligkeit nicht verfügbar ist. Innerhalb von Minimum und Maximum halten. |
| <a id="hdr-color-mapping-tone-mapping-knee-bt-2390-knee-offset"></a>**Knickpunktversatz für BT.2390** | 1 | 0,5 bis 2 | Versatz der Schulter für BT.2390. Die Spezifikation verwendet 0,5; der Standardwert von libplacebo ist 1. |

<a id="hdr-color-mapping-tone-mapping-constants"></a>

## Konstanten für Tone Mapping

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="hdr-color-mapping-tone-mapping-constants-spline-slope-tuning"></a>**Steigungsanpassung für Spline** | 1,5 | 0 bis 10 | Stärke der szenenabhängigen Anpassung der Steigung für Spline. |
| <a id="hdr-color-mapping-tone-mapping-constants-spline-slope-offset"></a>**Steigungsversatz für Spline** | 0,2 | 0 bis 1 | Versatz für die Anpassung der Steigung für Spline. |
| <a id="hdr-color-mapping-tone-mapping-constants-spline-contrast"></a>**Kontrast für Spline** | 0,5 | 0 bis 1,5 | Kontrast um den Knickpunkt. Wirkt nur auf die Funktion Spline. |
| <a id="hdr-color-mapping-tone-mapping-constants-reinhard-contrast"></a>**Kontrast für Reinhard** | 0,5 | 0 bis 1 | Kontrast für Reinhard. Größere Werte erhöhen den Kontrast. |
| <a id="hdr-color-mapping-tone-mapping-constants-mobius-gamma-knee"></a>**Knickpunkt für Mobius / Gamma** | 0,3 | 0 bis 1 | Übergangspunkt für Tone Mapping mit Mobius und Gamma. |
| <a id="hdr-color-mapping-tone-mapping-constants-linear-exposure"></a>**Lineare Belichtung** | 1 | 0 bis 10 | Belichtungsmultiplikator für Tone Mapping mit Linear und Lineares Licht. 1 lässt die Belichtung unverändert. |

<a id="hdr-color-mapping-contrast-recovery"></a>

## Kontrastwiederherstellung

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="hdr-color-mapping-contrast-recovery-contrast-recovery"></a>**Kontrastwiederherstellung** | 0 | 0 bis 2 | Stellt lokalen Kontrast wieder her, der beim Tone Mapping verloren geht. 0 deaktiviert die Wiederherstellung. |
| <a id="hdr-color-mapping-contrast-recovery-contrast-smoothness"></a>**Kontrastglättung** | 3,5 | 1 bis 32 | Räumlicher Maßstab für die Kontrastwiederherstellung. Wird nur verwendet, wenn die Wiederherstellung über 0 liegt. |

<a id="hdr-color-mapping-gamut-mapping-constants"></a>

## Konstanten für Gamut Mapping

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="hdr-color-mapping-gamut-mapping-constants-perceptual-deadzone"></a>**Wahrnehmungsbezogener Schonbereich** | 0,3 | 0 bis 1 | Schützt Farben, die bereits innerhalb des Zielfarbumfangs liegen, vor wahrnehmungsorientierter Neuzuordnung. |
| <a id="hdr-color-mapping-gamut-mapping-constants-perceptual-strength"></a>**Stärke der Wahrnehmungsanpassung** | 0,8 | 0 bis 1 | Gewichtet die wahrnehmungsorientierte Farbumfangskompression gegenüber der farbmetrischen Zuordnung. |
| <a id="hdr-color-mapping-gamut-mapping-constants-colorimetric-gamma"></a>**Farbmetrisches Gamma** | 1,8 | 0 bis 10 | Gamma für die farbmetrische Begrenzung. Wirkt auf Relativ und verwandte Umrechnungsverfahren. |
| <a id="hdr-color-mapping-gamut-mapping-constants-softclip-knee"></a>**Knickpunkt für Softclip** | 0,7 | 0 bis 1 | Sättigungsschwelle, ab der die weiche Begrenzung beginnt. |
| <a id="hdr-color-mapping-gamut-mapping-constants-softclip-desaturation"></a>**Entsättigung für Softclip** | 0,35 | 0 bis 1 | Entsättigung nahe der Farbumfangsgrenze bei Verwendung von Softclip. |

<a id="hdr-color-mapping-mapping-lut-quality"></a>

## Qualität der LUTs für die Farbumrechnung

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="hdr-color-mapping-mapping-lut-quality-gamut-lut-intensity-size"></a>**LUT für den Farbumfang: Auflösung der Intensitätsachse** | 48 | 0 bis 1024 | Interne Auflösung der LUT für den Farbumfang entlang der Intensitätsachse. 0 verwendet die Vorgabe der Bibliothek. |
| <a id="hdr-color-mapping-mapping-lut-quality-gamut-lut-chroma-size"></a>**LUT für den Farbumfang: Auflösung der Chromaachse** | 32 | 0 bis 1024 | Interne Auflösung der LUT für den Farbumfang entlang der Chromaachse. 0 verwendet die Vorgabe der Bibliothek. |
| <a id="hdr-color-mapping-mapping-lut-quality-gamut-lut-hue-size"></a>**LUT für den Farbumfang: Auflösung der Farbtonachse** | 256 | 0 bis 1024 | Interne Auflösung der LUT für den Farbumfang entlang der Farbtonachse. 0 verwendet die Vorgabe der Bibliothek. |
| <a id="hdr-color-mapping-mapping-lut-quality-tricubic-gamut-interpolation"></a>**Trikubische Interpolation des Farbumfangs** | Aus | Aus / Ein | Verwendet trikubische Interpolation für die interne LUT für den Farbumfang. Benötigt zusätzliche GPU-Rechenleistung. |
| <a id="hdr-color-mapping-mapping-lut-quality-tone-mapping-lut-size"></a>**Größe der LUT für Tone Mapping** | 256 | 0 bis 4096 | Interne Auflösung der LUT für die Tonwertkurve. 0 verwendet die Vorgabe der Bibliothek. |

<a id="hdr-color-mapping-mapping-visualization"></a>

## Visualisierung der Farbumrechnung

Diese Anzeigen helfen bei der Kontrolle der Zuordnung. Schalte sie für normale Wiedergabe aus.

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="hdr-color-mapping-mapping-visualization-force-tone-mapping-lut"></a>**LUT für Tone Mapping erzwingen** | Aus | Aus / Ein | Verwendet auch für direkt berechenbare Tonwertkurven eine Nachschlagetabelle. |
| <a id="hdr-color-mapping-mapping-visualization-visualize-mapping-lut"></a>**LUT für die Farbumrechnung visualisieren** | Aus | Aus / Ein | Legt eine Diagnosevisualisierung über das Video. |
| <a id="hdr-color-mapping-mapping-visualization-visualization-left"></a>**Visualisierung: Links** | 0 | 0 bis 1 | Linker Rand der Visualisierung in normalisierten Ausgabekoordinaten (0 bis 1). |
| <a id="hdr-color-mapping-mapping-visualization-visualization-top"></a>**Visualisierung: Oben** | 0 | 0 bis 1 | Oberer Rand der Visualisierung in normalisierten Ausgabekoordinaten (0 bis 1). |
| <a id="hdr-color-mapping-mapping-visualization-visualization-right"></a>**Visualisierung: Rechts** | 1 | 0 bis 1 | Rechter Rand der Visualisierung in normalisierten Ausgabekoordinaten (0 bis 1). |
| <a id="hdr-color-mapping-mapping-visualization-visualization-bottom"></a>**Visualisierung: Unten** | 1 | 0 bis 1 | Unterer Rand der Visualisierung in normalisierten Ausgabekoordinaten (0 bis 1). |
| <a id="hdr-color-mapping-mapping-visualization-visualization-hue-radians"></a>**Visualisierung: Farbton (Radiant)** | 0 | -3,14159 bis 3,14159 | Farbtonschnitt der Farbumfangsvisualisierung von -pi bis pi. |
| <a id="hdr-color-mapping-mapping-visualization-visualization-rotation-radians"></a>**Visualisierung: Drehung (Radiant)** | 0 | 0 bis 1,5708 | Winkel der Farbumfangsvisualisierung von 0 bis pi/2. |

<a id="hdr-color-mapping-expansion-metadata"></a>

## Erweiterung und Metadaten

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="hdr-color-mapping-expansion-metadata-inverse-tone-mapping"></a>**Inverses Tone Mapping** | Aus | Aus / Ein | Erlaubt die Erweiterung der Helligkeit von SDR auf HDR. Benötigt eine unterstützte Tonwertkurve. |
| <a id="hdr-color-mapping-expansion-metadata-gamut-expansion"></a>**Farbumfangserweiterung** | Aus | Aus / Ein | Erlaubt die Erweiterung auf einen größeren Bildschirmfarbumfang. |
| <a id="hdr-color-mapping-expansion-metadata-tone-mapping-metadata"></a>**Metadaten für Tone Mapping** | Automatisch (Metadaten) | Automatisch (Metadaten), Keine, HDR10, HDR10+, CIE Y | Standard behält die automatische Auswahl der Metadaten für Dolby Vision und HDR10+ bei. Eine manuelle Auswahl überschreibt sie. |

<a id="hdr-color-mapping-shadows"></a>

## Tiefen

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="hdr-color-mapping-shadows-exposure"></a>**Belichtung** | 0 | -4 bis 4 | Passt die Helligkeit in diesem Tonwertbereich in HDR in Blendenstufen an. Positive Werte hellen auf, negative dunkeln ab. |
| <a id="hdr-color-mapping-shadows-contrast"></a>**Kontrast** | 0 | -1 bis 1 | Ändert den Kontrast in diesem Tonwertbereich in HDR. 0 ist neutral. |
| <a id="hdr-color-mapping-shadows-saturation"></a>**Sättigung** | 0 | -1 bis 1 | Ändert die Farbintensität in diesem Tonwertbereich in HDR. 0 ist neutral. |

<a id="hdr-color-mapping-midtones"></a>

## Mitteltöne

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="hdr-color-mapping-midtones-exposure"></a>**Belichtung** | 0 | -4 bis 4 | Passt die Helligkeit in diesem Tonwertbereich in HDR in Blendenstufen an. Positive Werte hellen auf, negative dunkeln ab. |
| <a id="hdr-color-mapping-midtones-contrast"></a>**Kontrast** | 0 | -1 bis 1 | Ändert den Kontrast in diesem Tonwertbereich in HDR. 0 ist neutral. |
| <a id="hdr-color-mapping-midtones-saturation"></a>**Sättigung** | 0 | -1 bis 1 | Ändert die Farbintensität in diesem Tonwertbereich in HDR. 0 ist neutral. |

<a id="hdr-color-mapping-highlights"></a>

## Lichter

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="hdr-color-mapping-highlights-exposure"></a>**Belichtung** | 0 | -4 bis 4 | Passt die Helligkeit in diesem Tonwertbereich in HDR in Blendenstufen an. Positive Werte hellen auf, negative dunkeln ab. |
| <a id="hdr-color-mapping-highlights-contrast"></a>**Kontrast** | 0 | -1 bis 1 | Ändert den Kontrast in diesem Tonwertbereich in HDR. 0 ist neutral. |
| <a id="hdr-color-mapping-highlights-saturation"></a>**Sättigung** | 0 | -1 bis 1 | Ändert die Farbintensität in diesem Tonwertbereich in HDR. 0 ist neutral. |

<a id="hdr-color-mapping-tone-controls"></a>

## Tonwertregler

Die Regler für [Schatten](#hdr-color-mapping-shadows), [Mitteltöne](#hdr-color-mapping-midtones) und [Lichter](#hdr-color-mapping-highlights) beeinflussen jeweils einen Teil des Helligkeitsbereichs.
