[English](https://github.com/mryx007/FrankyRenderer/wiki/General) · **Deutsch**

[Startseite](DE-Home) · [Menü bedienen](DE-Using-the-menu) · [Fehlerbehebung](DE-Troubleshooting)

Hier stellst du die Ausgabe, die Bildanalyse, den Hintergrund und den Anzeigemodus ein.

Die Strg+J-Statistik und die Bildanalyse erscheinen auf dem Bild.

Für die automatische Umschaltung im Vollbild legst du die erlaubten Modi pro Anzeige fest. Verwende nur Modi, die der Bildschirm über den aktuellen Anschluss unterstützt. Für einen Fernseher sind beispielsweise 2160p23, 2160p24, 2160p50 und 2160p60 mögliche Einträge. Der ursprüngliche Modus wird nach dem Verlassen des Vollbilds oder dem Anhalten wiederhergestellt.

**Auf dieser Seite**

- [Ausgabe](#general-output)
- [Bildanalyse](#general-image-analysis)
- [Anzeigemodus](#general-display-mode)
- [Hintergrund und Transparenz](#general-background-transparency)
- [Diagnose](#general-diagnostics)
- [Darstellung](#general-themes)

<a id="general-output"></a>

## Ausgabe

Prüfe RGB-Ausgabepegel und Eingangsbereich am Display gemeinsam. Bei einem Pegelkonflikt können Schwarz und Weiß abgeschnitten oder ausgewaschen wirken.

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="general-output-output-texture-format"></a>**Ausgabe-Texturformat** | Bestimmt, wie fein Helligkeiten und Farben im Ausgabebild abgestuft sind. Eine höhere Präzision kann sichtbare Stufen in weichen Verläufen reduzieren, wenn der Ausgabepfad sie unterstützt. |
| <a id="general-output-rgb-output-levels"></a>**Ausgabebereich für RGB** | Stimmt den Schwarz- und Weißpegel auf Bildschirm und Treiber ab. Ein falscher Bereich macht Schwarz grau oder verschluckt Details in Schatten und Lichtern. |
| <a id="general-output-dither-target-bit-depth"></a>**Ziel-Bittiefe für Dithering** | Passt das Dithering an die Bittiefe der Ausgabe an. Automatisch folgt dem Ausgabeformat. Eine passende Bittiefe kaschiert Stufen in Farbverläufen. |
| <a id="general-output-max-frames-in-flight"></a>**Maximal gleichzeitig verarbeitete Bilder** | Erlaubt der GPU, mehrere Bilder parallel vorzubereiten. Ein größerer Puffer kann Lastspitzen abfangen, erhöht aber die Latenz. 0 lässt das Gerät wählen. |

<a id="general-image-analysis"></a>

## Bildanalyse

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="general-image-analysis-image-analysis"></a>**Bildanalyse** | Wellenform, Histogramm, RGB-Parade, Falschfarben und Grauverlauf, vor oder nach der Farbumrechnung, ohne Untertitel. |
| <a id="general-image-analysis-statistics-text-size"></a><a id="general-image-analysis-statistics-in-video-area"></a>**Textgröße der Statistik (%)** | Größe der Ctrl+J-Statistik. 100 ist die automatische Größe. |

<a id="general-display-mode"></a>

## Anzeigemodus

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="general-display-mode-switch-display-mode-in-fullscreen"></a>**Anzeigemodus im Vollbild wechseln** | Nimmt den Modus aus der Liste, dessen Bildwiederholrate das kleinste ganze Vielfache der Bildrate ist. Nur für dieses Display. |
| <a id="general-display-mode-allowed-modes"></a>**Zulässige Modi** | Durch Kommas getrennt, z. B. 2160p23. Nur 23 behält die Auflösung bei. 23, 29 und 59 stehen für 23,976, 29,97 und 59,94 Hz. |
| <a id="general-display-mode-pause-after-switching-seconds"></a>**Pause nach dem Wechsel (Sekunden)** | Pausiert die Wiedergabe, während sich der Bildschirm nach einem Moduswechsel neu synchronisiert. |

<a id="general-background-transparency"></a>

## Hintergrund und Transparenz

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="general-background-transparency-background-red"></a>**Hintergrund: Rot** | Rotanteil für unbedeckte Ränder und transparente Pixel. |
| <a id="general-background-transparency-background-green"></a>**Hintergrund: Grün** | Grünanteil für unbedeckte Ränder und transparente Pixel. |
| <a id="general-background-transparency-background-blue"></a>**Hintergrund: Blau** | Blauanteil für unbedeckte Ränder und transparente Pixel. |
| <a id="general-background-transparency-background-transparency"></a>**Hintergrundtransparenz** | 0 ist undurchsichtig, 1 ist transparent. Ändert den gerenderten Alphawert, nicht die Transparenz des Desktops oder Fensters in Windows. |
| <a id="general-background-transparency-corner-rounding"></a>**Eckenrundung** | Relative Rundung der Videoecken. 0 behält rechteckige Ecken bei, 1 wendet die maximale Rundung an. |
| <a id="general-background-transparency-skip-target-clearing"></a>**Löschen der Ausgabefläche überspringen** | Lässt das Löschen der Ränder um das Bild aus. Dort können alte Pixel stehen bleiben. |
| <a id="general-background-transparency-blend-against-tiles"></a>**Schachbretthintergrund verwenden** | Stellt transparente Bildbereiche vor einem Schachbrettmuster dar. Die Musterfarben verändern keine undurchsichtigen Videobereiche. |
| <a id="general-background-transparency-light-tile-red"></a>**Helle Felder: Rot** | Rotanteil der hellen Schachbrettfelder. Wird mit dem Schachbretthintergrund verwendet. |
| <a id="general-background-transparency-light-tile-green"></a>**Helle Felder: Grün** | Grünanteil der hellen Schachbrettfelder. Wird mit dem Schachbretthintergrund verwendet. |
| <a id="general-background-transparency-light-tile-blue"></a>**Helle Felder: Blau** | Blauanteil der hellen Schachbrettfelder. Wird mit dem Schachbretthintergrund verwendet. |
| <a id="general-background-transparency-dark-tile-red"></a>**Dunkle Felder: Rot** | Rotanteil der dunklen Schachbrettfelder. Wird mit dem Schachbretthintergrund verwendet. |
| <a id="general-background-transparency-dark-tile-green"></a>**Dunkle Felder: Grün** | Grünanteil der dunklen Schachbrettfelder. Wird mit dem Schachbretthintergrund verwendet. |
| <a id="general-background-transparency-dark-tile-blue"></a>**Dunkle Felder: Blau** | Blauanteil der dunklen Schachbrettfelder. Wird mit dem Schachbretthintergrund verwendet. |
| <a id="general-background-transparency-tile-size-pixels"></a>**Mustergröße (Pixel)** | Höher macht die einzelnen Felder im Schachbrettmuster größer. |

<a id="general-diagnostics"></a>

## Diagnose

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="general-diagnostics-diagnostic-log"></a>**Diagnoseprotokoll** | Zeichnet den nächsten Start des Players für einen Fehlerbericht auf und schaltet sich danach selbst aus. |
| <a id="general-diagnostics-save-report"></a>**Bericht speichern** | Speichert einen Bericht für eine Fehlermeldung auf dem Desktop. |

<a id="general-themes"></a>

## Darstellung

- **Thema** Indigo, Graphite, Midnight, Ocean oder Light.
- **Akzentfarbe** Wähle eine Farbe oder übernimm mit Windows den Systemakzent.
- **Sprache** Automatisch folgt der Windows-Anzeigesprache. Die verfügbaren Sprachen hängen vom Build ab.
- **Letzte Seite merken** Standardmäßig aus. Merkt sich die Seite, Registerkarte und Scrollposition des Einstellungsfensters.
