[English](https://github.com/mryx007/FrankyRenderer/wiki/General) · **Deutsch**

[Startseite](DE-Home) · [Menü bedienen](DE-Using-the-menu) · [Fehlerbehebung](DE-Troubleshooting)

Hier stellst du die Ausgabe, die Bildanalyse, den Hintergrund und den Anzeigemodus ein.

Die Strg+J-Statistik und die Bildanalyse erscheinen auf dem Bild. Die Schriftgröße der Statistik lässt sich pro Anzeige von 50 bis 200 % einstellen. 100 % entspricht der automatisch gewählten Größe.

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

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="general-output-output-texture-format"></a>**Ausgabe-Texturformat** | Auto (libplacebo) | Auto (libplacebo), 8-bit Integer (SDR), 10-bit Integer bevorzugen, 16-bit Float bevorzugen | Präzision der endgültigen Ausgabe-Textur. 'Auto' folgt der Ausgabeauswahl des Renderers. |
| <a id="general-output-rgb-output-levels"></a>**Ausgabebereich für RGB** | Auto (Ausgabe) | Auto (Ausgabe), Voll (PC, 0-255), Begrenzt (TV, 16-235) | RGB-Bereich an Einstellung des Displays und GPU-Treiber anpassen. |
| <a id="general-output-dither-target-bit-depth"></a>**Ziel-Bittiefe für Dithering** | Auto (Ausgabe-Textur) | Auto (Ausgabe-Textur), 4 Bit, 5 Bit, 6 Bit, 8 Bit, 10 Bit, 12 Bit, 16 Bit | Dithering an die tatsächliche Ausgabepräzision anpassen; 'Auto' folgt der Ausgabetextur. |
| <a id="general-output-max-frames-in-flight"></a>**Maximal gleichzeitig verarbeitete Bilder** | 0 | 0 bis 16 | 0 verwendet den Standardwert des Geräts. Ein größerer Puffer erhöht die Latenz. |

<a id="general-image-analysis"></a>

## Bildanalyse

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="general-image-analysis-image-analysis"></a>**Bildanalyse** | Aus | Aus / Ein | Wellenform, Histogramm, RGB-Parade, Falschfarben und Grauverlauf, vor oder nach der Farbumrechnung, ohne Untertitel. |
| <a id="general-image-analysis-statistics-text-size"></a><a id="general-image-analysis-statistics-in-video-area"></a>**Textgröße der Statistik (%)** | 100 | 50 bis 200 | Größe der Ctrl+J-Statistik. 100 ist die automatische Größe. |

<a id="general-display-mode"></a>

## Anzeigemodus

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="general-display-mode-switch-display-mode-in-fullscreen"></a>**Anzeigemodus im Vollbild wechseln** | Aus | Aus / Ein | Nimmt den Modus aus der Liste, dessen Bildwiederholrate das kleinste ganze Vielfache der Bildrate ist. Nur für dieses Display. |
| <a id="general-display-mode-allowed-modes"></a>**Zulässige Modi** | – | Eingabefeld | Durch Kommas getrennt, z. B. 2160p23. Nur 23 behält die Auflösung bei. 23, 29 und 59 stehen für 23,976, 29,97 und 59,94 Hz. |
| <a id="general-display-mode-pause-after-switching-seconds"></a>**Pause nach dem Wechsel (Sekunden)** | 2 | 0 bis 10 | Pausiert die Wiedergabe, während sich der Bildschirm nach einem Moduswechsel neu synchronisiert. |

<a id="general-background-transparency"></a>

## Hintergrund und Transparenz

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="general-background-transparency-background-red"></a>**Hintergrund: Rot** | 0 | 0 bis 1 | Rotanteil für unbedeckte Ränder und transparente Pixel. RGB-Bereich: 0 bis 1. |
| <a id="general-background-transparency-background-green"></a>**Hintergrund: Grün** | 0 | 0 bis 1 | Grünanteil für unbedeckte Ränder und transparente Pixel. RGB-Bereich: 0 bis 1. |
| <a id="general-background-transparency-background-blue"></a>**Hintergrund: Blau** | 0 | 0 bis 1 | Blauanteil für unbedeckte Ränder und transparente Pixel. RGB-Bereich: 0 bis 1. |
| <a id="general-background-transparency-background-transparency"></a>**Hintergrundtransparenz** | 0 | 0 bis 1 | 0 ist undurchsichtig, 1 ist transparent. Ändert den gerenderten Alphawert, nicht die Transparenz des Desktops oder Fensters in Windows. |
| <a id="general-background-transparency-corner-rounding"></a>**Eckenrundung** | 0 | 0 bis 1 | Relative Rundung der Videoecken. 0 behält rechteckige Ecken bei, 1 wendet die maximale Rundung an. |
| <a id="general-background-transparency-skip-target-clearing"></a>**Löschen der Ausgabefläche überspringen** | Standard (Aus) | Standard (Aus), Aus, Ein | Lässt das Löschen der Ränder um das Bild aus. Dort können alte Pixel stehen bleiben. Standard: Aus. |
| <a id="general-background-transparency-blend-against-tiles"></a>**Schachbretthintergrund verwenden** | Standard (Aus) | Standard (Aus), Aus, Ein | Stellt transparente Bildbereiche vor einem Schachbrettmuster dar. Standard: Aus. Die Musterfarben verändern keine undurchsichtigen Videobereiche. |
| <a id="general-background-transparency-light-tile-red"></a>**Helle Felder: Rot** | 0,93 | 0 bis 1 | Rotanteil der hellen Schachbrettfelder. Wird mit dem Schachbretthintergrund verwendet. |
| <a id="general-background-transparency-light-tile-green"></a>**Helle Felder: Grün** | 0,93 | 0 bis 1 | Grünanteil der hellen Schachbrettfelder. Wird mit dem Schachbretthintergrund verwendet. |
| <a id="general-background-transparency-light-tile-blue"></a>**Helle Felder: Blau** | 0,93 | 0 bis 1 | Blauanteil der hellen Schachbrettfelder. Wird mit dem Schachbretthintergrund verwendet. |
| <a id="general-background-transparency-dark-tile-red"></a>**Dunkle Felder: Rot** | 0,87 | 0 bis 1 | Rotanteil der dunklen Schachbrettfelder. Wird mit dem Schachbretthintergrund verwendet. |
| <a id="general-background-transparency-dark-tile-green"></a>**Dunkle Felder: Grün** | 0,87 | 0 bis 1 | Grünanteil der dunklen Schachbrettfelder. Wird mit dem Schachbretthintergrund verwendet. |
| <a id="general-background-transparency-dark-tile-blue"></a>**Dunkle Felder: Blau** | 0,87 | 0 bis 1 | Blauanteil der dunklen Schachbrettfelder. Wird mit dem Schachbretthintergrund verwendet. |
| <a id="general-background-transparency-tile-size-pixels"></a>**Mustergröße (Pixel)** | 32 | 2 bis 256 | Wiederholungsgröße des Schachbrettmusters in Ausgabepixeln. Standard: 32; manueller Bereich: 2 bis 256. |

<a id="general-diagnostics"></a>

## Diagnose

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="general-diagnostics-diagnostic-log"></a>**Diagnoseprotokoll** | Aus | Aus / Ein | Zeichnet den nächsten Start des Players für einen Fehlerbericht auf und schaltet sich danach selbst aus. |
| <a id="general-diagnostics-save-report"></a>**Bericht speichern** | – | Aktion | Speichert einen Bericht für eine Fehlermeldung auf dem Desktop. |

<a id="general-themes"></a>

## Darstellung

- **Thema** Indigo, Graphite, Midnight, Ocean oder Light.
- **Akzentfarbe** Wähle eine Farbe oder übernimm mit Windows den Systemakzent.
- **Sprache** Automatisch folgt der Windows-Anzeigesprache. Die verfügbaren Sprachen hängen vom Build ab.
- **Letzte Seite merken** Standardmäßig aus. Merkt sich die Seite, Registerkarte und Scrollposition des Einstellungsfensters.
