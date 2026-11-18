[English](https://github.com/mryx007/FrankyRenderer/wiki/HDR-and-Color-Mapping) · **Deutsch**

[Startseite](DE-Home) · [Menü bedienen](DE-Using-the-menu) · [Fehlerbehebung](DE-Troubleshooting)

Tone Mapping passt den Helligkeitsumfang an. Gamut Mapping behandelt Farben außerhalb des Zielfarbraums. Die HDR-Ausgabe und der Schalter für Windows HDR beeinflussen, welchen Signalweg FrankyRenderer verwendet.

| Ziel | Passender Modus |
| --- | --- |
| HDR an ein Display mit eigener HDR-Verarbeitung übergeben | HDR durchreichen |
| HDR beibehalten und Spitzen für ein Display mit geringer Spitzenhelligkeit abrollen | HDR auf Spitzenhelligkeit der Anzeige abbilden |
| HDR auf einem SDR-Ausgabepfad ansehen | HDR in SDR umwandeln |

Im Modus für die Spitzenhelligkeit verwendet der Wert **0** den von Windows gemeldeten Wert. Die SDR-Zielhelligkeit gehört zum SDR-Pfad. Mit **RTX Video HDR** kann der NVIDIA-Treiber SDR in HDR umwandeln. Er braucht eine RTX-GPU, aktiviertes Windows HDR und den passenden Schalter in der NVIDIA-App.

**Dolby Vision verwenden** ist standardmäßig aktiv. Aus nutzt für Profil 7 und 8 die kompatible HDR10- oder HLG-Basisschicht. Profil 5 behält die Dolby-Vision-Verarbeitung. Für den tatsächlichen Ausgabepfad sind die Ausgabeeinstellung und die Anzeige maßgeblich. Prüfe die Angaben unter Strg+J.

Beginne mit **Automatisch (Metadaten)**. Der [Vergleich der Tone-Mapping-Funktionen](#choosing-a-tone-mapping-function) zeigt, welche Kurve sich für welchen Bildschirm und welches Material eignet.

**Auf dieser Seite**

- [Ausgabe von HDR](#hdr-color-mapping-hdr-output)
- [Welche Tone-Mapping-Funktion soll ich wählen?](#choosing-a-tone-mapping-function)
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

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="hdr-color-mapping-hdr-output-hdr-mode"></a>**Modus für HDR** | HDR an das Display weitergeben; HDR behalten, aber Spitzlichter über der Display-Spitze absenken, für Bildschirme ohne eigenes Tone Mapping; oder in SDR umrechnen. |
| <a id="hdr-color-mapping-hdr-output-switch-windows-hdr"></a>**Windows-HDR umschalten** | Schaltet Windows-HDR für die Wiedergabe ein oder aus und stellt es danach wieder her. |
| <a id="hdr-color-mapping-hdr-output-hdr-target-peak-0-auto"></a>**Zielspitzenhelligkeit für HDR (0 = automatisch)** | Gibt dem Renderer die Helligkeit vor, bis zu der er HDR-Spitzlichter abbildet. 0 übernimmt die Angabe von Windows. Der Regler ändert die Helligkeit des Panels nicht. |
| <a id="hdr-color-mapping-hdr-output-sdr-target-brightness-nits"></a>**Zielhelligkeit für SDR (Nits)** | Zielleuchtdichte für die Umrechnung von HDR in SDR und das Referenzweiß für SDR bei der Ausgabe von HDR. |
| <a id="hdr-color-mapping-hdr-output-tone-mapping-function"></a>**Funktion für Tone Mapping** | Legt fest, wie der Renderer helle Bildteile in den verfügbaren Helligkeitsbereich einpasst. Die [Auswahlhilfe](#choosing-a-tone-mapping-function) erklärt, wann welche Kurve sinnvoll ist. |
| <a id="hdr-color-mapping-hdr-output-gamut-mapping-function"></a>**Funktion für Gamut Mapping** | Überführt die Quellfarben in den unterstützten Farbumfang des Ausgabebildschirms. |
| <a id="hdr-color-mapping-hdr-output-rtx-video-hdr"></a>**RTX Video HDR** | KI-Umwandlung von SDR in HDR durch den NVIDIA-Treiber. Braucht Windows-HDR, eine RTX-GPU und RTX Video HDR in der NVIDIA App. |
| <a id="hdr-color-mapping-hdr-output-use-dolby-vision"></a>**Dolby Vision verwenden** | Aus spielt Dolby Vision Profil 7 und 8 als HDR10 oder HLG ab. Profil 5 nutzt immer Dolby Vision. |

<a id="choosing-a-tone-mapping-function"></a>

### Welche Tone-Mapping-Funktion soll ich wählen?

**Kurz gesagt:** Lass **Automatisch (Metadaten)** eingestellt. Für HDR auf einem SDR-Bildschirm lohnt sich ein Vergleich mit **BT.2446A**. Bei HDR-Durchreichung übernimmt der Bildschirm das Tone Mapping.

| Funktion | Wann sie hilft und was sich ändert |
| --- | --- |
| **Automatisch (Metadaten)** | Erste Wahl. Nutzt meist Spline und schaltet bei passenden HDR10+-Metadaten auf ST 2094-40. Unter **Strg+J → Tone mapping** siehst du die gewählte Kurve. |
| **Spline** | Wenn du eine Kurve fest vorgeben willst, auch bei HDR10+. Glättet helle Übergänge. Mit **Kontrast für Spline** bestimmst du den Kompromiss zwischen kräftigen Mitteltönen und Zeichnung in den Lichtern. |
| **BT.2390** | Wenn Wolken oder Reflexe auf deinem HDR-Bildschirm zu hell sind und der Rest schon passt. Senkt helle Spitzen sanft ab. |
| **BT.2446A** | Für HDR→SDR. Vergleiche mit Automatisch, wenn Gesichter zu dunkel wirken oder helle Flächen Details verlieren. |
| **Reinhard** | Für eine gleichmäßige Kompression. Glättet helle Spitzen, kann aber auch Mitteltöne dämpfen. |
| **Mobius** | Wenn Reinhard zu viel vom Bild verändert. Lässt dunklere Werte bis zum einstellbaren Knickpunkt weitgehend in Ruhe. |
| **Hable** | Für eine filmische Helligkeitskurve. Die Umbildung kann Gesichter und Schatten sichtbar abdunkeln. |
| **ST 2094-40 (HDR10+)** | Nutzt die mitgelieferte HDR10+-Kurve und passt sie an die Zielhelligkeit an. Fehlt sie, verwendet libplacebo eine Ersatzkurve. |
| **ST 2094-10** | Alternative für einen Szenenvergleich. Bezieht die mittlere Szenenhelligkeit in die Anpassung ein. |
| **Abschneiden** | Zum Prüfen, was ohne sanfte Kompression verloren geht. Alles oberhalb der Zielgrenze wird gleich hell. |
| **Gamma** | Ältere Kurve für einen Vergleich. Der Übergang zur Kompression ist abrupter und das Bild kann flacher wirken. |
| **Linear** | Skaliert den gesamten Bereich auf der HDR-Helligkeitsskala PQ. Verändert auch die Mitteltöne, oft deutlich. |
| **Lineares Licht** | Für kleine Änderungen der Zielspitze. Skaliert die tatsächliche Leuchtdichte proportional und kann bei HDR→SDR das ganze Bild stark abdunkeln. |

**Schnelltest:** Halte ein Bild mit einem Gesicht und einem hellen Fenster an. Ändere nur die Kurve. Bleiben Hauttöne natürlich und Details im Fenster sichtbar? [Technische Beschreibung in libplacebo](https://github.com/haasn/libplacebo/blob/29a56f9290bacc3f7c6bd899ac7a64ec4e68c8e2/docs/options.md#tone_mappingfunction)

<a id="hdr-color-mapping-hdr-peak-detection"></a>

## Erkennung der Spitzenhelligkeit für HDR

Die Glättung und Szenenschwellen bestimmen, wie schnell die geschätzte Spitzenhelligkeit auf Änderungen reagiert.

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="hdr-color-mapping-hdr-peak-detection-enable-peak-detection"></a>**Spitzenhelligkeitserkennung aktivieren** | Misst die Szenenhelligkeit, um das Tone Mapping für HDR an das Video anzupassen. |
| <a id="hdr-color-mapping-hdr-peak-detection-allow-delayed-peak-detection"></a>**Verzögerte Spitzenhelligkeitserkennung zulassen** | Verwendet eine verzögerte Helligkeitsmessung, um den Synchronisierungsaufwand zu verringern. |
| <a id="hdr-color-mapping-hdr-peak-detection-show-clipping"></a><a id="hdr-color-mapping-hdr-output-show-clipping"></a>**Übersteuerung anzeigen** | Hebt Werte außerhalb des Zielbereichs hervor, um die Umrechnungseinstellungen zu beurteilen. |
| <a id="hdr-color-mapping-hdr-peak-detection-smoothing-period"></a>**Glättungszeitraum** | Glättet die Messwerte der Spitzenhelligkeit über die Zeit. Höhere Werte verlangsamen die Anpassung. |
| <a id="hdr-color-mapping-hdr-peak-detection-scene-threshold-low"></a>**Untere Szenenwechselschwelle** | Legt fest, ab welchem Helligkeitssprung die Messung schneller reagiert. Niedriger reagiert schon auf kleinere Änderungen. Höher glättet mehr. |
| <a id="hdr-color-mapping-hdr-peak-detection-scene-threshold-high"></a>**Obere Szenenwechselschwelle** | Legt fest, ab welchem Helligkeitssprung die Glättung ganz aussetzt. Niedriger übernimmt die neue Helligkeit schon bei kleineren Szenensprüngen sofort. |
| <a id="hdr-color-mapping-hdr-peak-detection-percentile"></a>**Perzentil** | Bei 100 zählt die hellste gemessene Stelle. Ein kleinerer Wert gibt winzigen Lichtpunkten weniger Einfluss, etwa einer einzelnen Straßenlaterne in einer Nachtszene. |
| <a id="hdr-color-mapping-hdr-peak-detection-black-cutoff"></a>**Schwarzuntergrenze** | Schließt sehr dunkle Pixel aus der Statistik zur Erkennung der Spitzenhelligkeit in HDR aus. |

<a id="hdr-color-mapping-tone-mapping-knee"></a>

## Knickpunkt des Tone Mappings

Der Knickpunkt legt fest, um welche Helligkeit die Kurve ihren Verlauf ändert. Bei Spline und den adaptiven ST-2094-Kurven kann er von Szene zu Szene wandern. Wenn dir vor allem helle Details fehlen, vergleiche zuerst die [Tone-Mapping-Funktionen](#choosing-a-tone-mapping-function).

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="hdr-color-mapping-tone-mapping-knee-knee-adaptation"></a>**Knickpunktanpassung** | Höher passt die Helligkeit um den Knickpunkt stärker an den Zielbereich an. Niedriger hält sie eher nahe an der Quelle. Vergleiche mit Spline ein Gesicht in einer dunklen und einer hellen Szene. |
| <a id="hdr-color-mapping-tone-mapping-knee-knee-minimum"></a>**Minimaler Knickpunkt** | Begrenzt den Knickpunkt nach unten. Höher hindert dunkle Szenen daran, ihn sehr weit in die Schatten zu verschieben. |
| <a id="hdr-color-mapping-tone-mapping-knee-knee-maximum"></a>**Maximaler Knickpunkt** | Begrenzt den Knickpunkt nach oben. Niedriger hindert helle Szenen daran, ihn sehr weit in die Lichter zu verschieben. |
| <a id="hdr-color-mapping-tone-mapping-knee-knee-default"></a>**Standardknickpunkt** | Bestimmt, wo der Knickpunkt liegt, wenn die mittlere Szenenhelligkeit fehlt. Höher verschiebt diesen Ersatzpunkt zu helleren Bildteilen. |
| <a id="hdr-color-mapping-tone-mapping-knee-bt-2390-knee-offset"></a>**Knickpunktversatz für BT.2390** | Wirkt nur bei BT.2390. Höher lässt die Kompression bei niedrigeren Helligkeiten beginnen. Niedriger lässt mehr mittlere und helle Töne bis zum Übergang näher am Original. |

<a id="hdr-color-mapping-tone-mapping-constants"></a>

## Konstanten für Tone Mapping

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="hdr-color-mapping-tone-mapping-constants-spline-slope-tuning"></a>**Steigungsanpassung für Spline** | Bestimmt mit, wie stark der Unterschied zwischen Quell- und Zielspitze den Kontrast um den Knickpunkt beeinflusst. Die Wirkung hängt vom Bild und der Zielhelligkeit ab. |
| <a id="hdr-color-mapping-tone-mapping-constants-spline-slope-offset"></a>**Steigungsversatz für Spline** | Verschiebt die Grundanpassung der Spline-Steigung. Das verändert den Kontrast um den Knickpunkt, auch wenn Quell- und Zielspitze nahe beieinanderliegen. |
| <a id="hdr-color-mapping-tone-mapping-constants-spline-contrast"></a>**Kontrast für Spline** | Höher macht die Mitteltöne kontrastreicher. Niedriger lässt mehr Abstufungen in Lichtern und Tiefen sichtbar. Wirkt bei Spline, auch wenn Automatisch diese Kurve auswählt. |
| <a id="hdr-color-mapping-tone-mapping-constants-reinhard-contrast"></a>**Kontrast für Reinhard** | Höher hellt mittlere Werte relativ zur Zielspitze auf. Niedriger hält diese Töne dunkler. Wirkt nur bei Reinhard. |
| <a id="hdr-color-mapping-tone-mapping-constants-mobius-gamma-knee"></a>**Knickpunkt für Mobius / Gamma** | Höher lässt die Kompression erst bei helleren Bildteilen einsetzen. Niedriger bezieht mehr mittlere Töne ein. Wirkt nur bei Mobius und Gamma. |
| <a id="hdr-color-mapping-tone-mapping-constants-linear-exposure"></a>**Lineare Belichtung** | Ändert die Helligkeit bei Linear und Lineares Licht. Höher hellt auf, niedriger dunkelt ab. Bei 1 greift keine zusätzliche Verstärkung. |

<a id="hdr-color-mapping-contrast-recovery"></a>

## Kontrastwiederherstellung

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="hdr-color-mapping-contrast-recovery-contrast-recovery"></a>**Kontrastwiederherstellung** | Stellt lokalen Kontrast wieder her, der beim Tone Mapping verloren geht. 0 deaktiviert die Wiederherstellung. |
| <a id="hdr-color-mapping-contrast-recovery-contrast-smoothness"></a>**Kontrastglättung** | Räumlicher Maßstab für die Kontrastwiederherstellung. Wird nur verwendet, wenn die Wiederherstellung über 0 liegt. |

<a id="hdr-color-mapping-gamut-mapping-constants"></a>

## Konstanten für Gamut Mapping

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="hdr-color-mapping-gamut-mapping-constants-perceptual-deadzone"></a>**Wahrnehmungsbezogener Schonbereich** | Schützt Farben, die bereits innerhalb des Zielfarbumfangs liegen, vor wahrnehmungsorientierter Neuzuordnung. |
| <a id="hdr-color-mapping-gamut-mapping-constants-perceptual-strength"></a>**Stärke der Wahrnehmungsanpassung** | Gewichtet die wahrnehmungsorientierte Farbumfangskompression gegenüber der farbmetrischen Zuordnung. |
| <a id="hdr-color-mapping-gamut-mapping-constants-colorimetric-gamma"></a>**Farbmetrisches Gamma** | Gamma für die farbmetrische Begrenzung. Wirkt auf Relativ und verwandte Umrechnungsverfahren. |
| <a id="hdr-color-mapping-gamut-mapping-constants-softclip-knee"></a>**Knickpunkt für Softclip** | Sättigungsschwelle, ab der die weiche Begrenzung beginnt. |
| <a id="hdr-color-mapping-gamut-mapping-constants-softclip-desaturation"></a>**Entsättigung für Softclip** | Entsättigung nahe der Farbumfangsgrenze bei Verwendung von Softclip. |

<a id="hdr-color-mapping-mapping-lut-quality"></a>

## Qualität der LUTs für die Farbumrechnung

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="hdr-color-mapping-mapping-lut-quality-gamut-lut-intensity-size"></a>**LUT für den Farbumfang: Auflösung der Intensitätsachse** | Interne Auflösung der LUT für den Farbumfang entlang der Intensitätsachse. 0 verwendet die Vorgabe der Bibliothek. |
| <a id="hdr-color-mapping-mapping-lut-quality-gamut-lut-chroma-size"></a>**LUT für den Farbumfang: Auflösung der Chromaachse** | Interne Auflösung der LUT für den Farbumfang entlang der Chromaachse. 0 verwendet die Vorgabe der Bibliothek. |
| <a id="hdr-color-mapping-mapping-lut-quality-gamut-lut-hue-size"></a>**LUT für den Farbumfang: Auflösung der Farbtonachse** | Interne Auflösung der LUT für den Farbumfang entlang der Farbtonachse. 0 verwendet die Vorgabe der Bibliothek. |
| <a id="hdr-color-mapping-mapping-lut-quality-tricubic-gamut-interpolation"></a>**Trikubische Interpolation des Farbumfangs** | Verwendet trikubische Interpolation für die interne LUT für den Farbumfang. Benötigt zusätzliche GPU-Rechenleistung. |
| <a id="hdr-color-mapping-mapping-lut-quality-tone-mapping-lut-size"></a>**Größe der LUT für Tone Mapping** | Interne Auflösung der LUT für die Tonwertkurve. 0 verwendet die Vorgabe der Bibliothek. |

<a id="hdr-color-mapping-mapping-visualization"></a>

## Visualisierung der Farbumrechnung

Diese Anzeigen helfen bei der Kontrolle der Zuordnung. Schalte sie für normale Wiedergabe aus.

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="hdr-color-mapping-mapping-visualization-force-tone-mapping-lut"></a>**LUT für Tone Mapping erzwingen** | Verwendet auch für direkt berechenbare Tonwertkurven eine Nachschlagetabelle. |
| <a id="hdr-color-mapping-mapping-visualization-visualize-mapping-lut"></a>**LUT für die Farbumrechnung visualisieren** | Legt eine Diagnosevisualisierung über das Video. |
| <a id="hdr-color-mapping-mapping-visualization-visualization-left"></a>**Visualisierung: Links** | Linker Rand der Visualisierung in normalisierten Ausgabekoordinaten (0 bis 1). |
| <a id="hdr-color-mapping-mapping-visualization-visualization-top"></a>**Visualisierung: Oben** | Oberer Rand der Visualisierung in normalisierten Ausgabekoordinaten (0 bis 1). |
| <a id="hdr-color-mapping-mapping-visualization-visualization-right"></a>**Visualisierung: Rechts** | Rechter Rand der Visualisierung in normalisierten Ausgabekoordinaten (0 bis 1). |
| <a id="hdr-color-mapping-mapping-visualization-visualization-bottom"></a>**Visualisierung: Unten** | Unterer Rand der Visualisierung in normalisierten Ausgabekoordinaten (0 bis 1). |
| <a id="hdr-color-mapping-mapping-visualization-visualization-hue-radians"></a>**Visualisierung: Farbton (Radiant)** | Farbtonschnitt der Farbumfangsvisualisierung von -pi bis pi. |
| <a id="hdr-color-mapping-mapping-visualization-visualization-rotation-radians"></a>**Visualisierung: Drehung (Radiant)** | Winkel der Farbumfangsvisualisierung von 0 bis pi/2. |

<a id="hdr-color-mapping-expansion-metadata"></a>

## Erweiterung und Metadaten

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="hdr-color-mapping-expansion-metadata-inverse-tone-mapping"></a>**Inverses Tone Mapping** | Erlaubt die Erweiterung der Helligkeit von SDR auf HDR. Benötigt eine unterstützte Tonwertkurve. |
| <a id="hdr-color-mapping-expansion-metadata-gamut-expansion"></a>**Farbumfangserweiterung** | Erlaubt die Erweiterung auf einen größeren Bildschirmfarbumfang. |
| <a id="hdr-color-mapping-expansion-metadata-tone-mapping-metadata"></a>**Metadaten für Tone Mapping** | Standard behält die automatische Auswahl der Metadaten für Dolby Vision und HDR10+ bei. Eine manuelle Auswahl überschreibt sie. |

<a id="hdr-color-mapping-shadows"></a>

## Tiefen

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="hdr-color-mapping-shadows-exposure"></a>**Belichtung** | Passt die Helligkeit in diesem Tonwertbereich in HDR in Blendenstufen an. Positive Werte hellen auf, negative dunkeln ab. |
| <a id="hdr-color-mapping-shadows-contrast"></a>**Kontrast** | Ändert den Kontrast in diesem Tonwertbereich in HDR. 0 ist neutral. |
| <a id="hdr-color-mapping-shadows-saturation"></a>**Sättigung** | Ändert die Farbintensität in diesem Tonwertbereich in HDR. 0 ist neutral. |

<a id="hdr-color-mapping-midtones"></a>

## Mitteltöne

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="hdr-color-mapping-midtones-exposure"></a>**Belichtung** | Passt die Helligkeit in diesem Tonwertbereich in HDR in Blendenstufen an. Positive Werte hellen auf, negative dunkeln ab. |
| <a id="hdr-color-mapping-midtones-contrast"></a>**Kontrast** | Ändert den Kontrast in diesem Tonwertbereich in HDR. 0 ist neutral. |
| <a id="hdr-color-mapping-midtones-saturation"></a>**Sättigung** | Ändert die Farbintensität in diesem Tonwertbereich in HDR. 0 ist neutral. |

<a id="hdr-color-mapping-highlights"></a>

## Lichter

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="hdr-color-mapping-highlights-exposure"></a>**Belichtung** | Passt die Helligkeit in diesem Tonwertbereich in HDR in Blendenstufen an. Positive Werte hellen auf, negative dunkeln ab. |
| <a id="hdr-color-mapping-highlights-contrast"></a>**Kontrast** | Ändert den Kontrast in diesem Tonwertbereich in HDR. 0 ist neutral. |
| <a id="hdr-color-mapping-highlights-saturation"></a>**Sättigung** | Ändert die Farbintensität in diesem Tonwertbereich in HDR. 0 ist neutral. |

<a id="hdr-color-mapping-tone-controls"></a>

## Tonwertregler

Die Regler für [Schatten](#hdr-color-mapping-shadows), [Mitteltöne](#hdr-color-mapping-midtones) und [Lichter](#hdr-color-mapping-highlights) beeinflussen jeweils einen Teil des Helligkeitsbereichs.
