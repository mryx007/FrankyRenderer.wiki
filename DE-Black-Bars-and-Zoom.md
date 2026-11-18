[English](https://github.com/mryx007/FrankyRenderer/wiki/Black-Bars-and-Zoom) · **Deutsch**

[Startseite](DE-Home) · [Menü bedienen](DE-Using-the-menu) · [Fehlerbehebung](DE-Troubleshooting)

**Menüpfad** Verarbeitung > Schwarze Balken / Zoom.

Die Erkennung sucht nach Balken, die im Videobild selbst gespeichert sind. Sie prüft den oberen und unteren Rand und begrenzt den Ausschnitt anhand der flacheren Seite. So soll ein dunkler Bildbereich an nur einer Kante den Ausschnitt nicht vergrößern. Änderungen um etwa ein halbes Prozent der Bildhöhe werden ignoriert. Die eingestellte Stabilitätsdauer bremst häufige Wechsel des Ausschnitts.

**Mitte** übernimmt die Position des Players. **Unten** oder **Oben** richtet das aktive Bild am entsprechenden Rand aus, sofern es in der Höhe in den Ausgabebereich passt. Die Skalierung bleibt dabei erhalten. Aktiviere die Erkennung, wenn die Balken im Video eingebrannt sind. Mit aktivem Untertitelschutz kann FrankyRenderer erkannte eingebrannte Untertitel aus einem abgeschnittenen oder verschobenen Balken am jeweiligen oberen oder unteren Bildschirmrand wieder einblenden. Die Erkennung basiert auf Bildmerkmalen und kann je nach Schrift und Szene variieren. Separate Untertitelspuren werden über den Untertitelpfad verarbeitet.

Vergleiche **Einpassen** und **Füllen** mit einem 2,39:1-Film auf einem 16:9-Bildschirm. Beim Einpassen bleibt der vollständige aktive Bildausschnitt erhalten. Beim Füllen können links und rechts Bildteile entfallen.

**Auf dieser Seite**

- [Erkennung und Zoom](#black-bars-zoom-detection-zoom)

<a id="black-bars-zoom-detection-zoom"></a>

## Erkennung und Zoom

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="black-bars-zoom-detection-zoom-vertical-image-position"></a>**Vertikale Bildposition** | Richtet das Bild oben oder unten aus. Mit „Eingebrannte Untertitel schützen“ bleiben Untertitel in den Balken sichtbar. |
| <a id="black-bars-zoom-detection-zoom-detect-hardcoded-black-bars"></a>**Im Video enthaltene schwarze Balken erkennen** | Analysiert decodierte Pixel, um Balken zu finden, die Teil des Videos sind. |
| <a id="black-bars-zoom-detection-zoom-crop-black-bars"></a>**Schwarze Balken abschneiden** | Entfernt erkannte Balken aus dem aktiven Bild, bevor es eingepasst oder vergrößert wird. |
| <a id="black-bars-zoom-detection-zoom-protect-burned-in-subtitles"></a>**Eingebrannte Untertitel schützen** | Stellt Balken vorübergehend wieder her, wenn sie sichtbaren Inhalt enthalten. |
| <a id="black-bars-zoom-detection-zoom-zoom-mode"></a>**Zoommodus** | Einpassen erhält den gesamten aktiven Inhalt. Ausfüllen bedeckt die Ausgabefläche und kann Bildinhalte abschneiden. |
| <a id="black-bars-zoom-detection-zoom-black-threshold"></a>**Schwarzschwelle** | Maximale Helligkeit erkannter Balken als Prozentsatz des decodierten Weißwerts in SDR. |
| <a id="black-bars-zoom-detection-zoom-detection-stability-seconds"></a>**Erkennungsstabilisierung (Sekunden)** | Zeit, nach der eine neu erkannte Balkenanordnung als stabil gilt. |
