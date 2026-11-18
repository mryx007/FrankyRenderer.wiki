[English](https://github.com/mryx007/FrankyRenderer/wiki/Processing) · **Deutsch**

[Startseite](DE-Home) · [Menü bedienen](DE-Using-the-menu) · [Fehlerbehebung](DE-Troubleshooting)

**Menüpfad** Verarbeitung > Bildbereinigung oder Deinterlacing und Dithering. Für Ausschnitt, Balkenerkennung und Untertitel siehe [Schwarze Balken und Zoom](DE-Black-Bars-and-Zoom).

Debanding kann sichtbare Stufen in Himmeln oder Schatten glätten. Zu hohe Werte können feine Strukturen abschwächen. Vergleiche eine Stelle mit sichtbarem Verlauf und eine mit Textur. Adaptive Schärfung kann Konturen und Kompressionsartefakte gleichermaßen verstärken.

Deinterlacing betrifft Halbbildmaterial. Prüfe bewegte Kanten auf Kammstrukturen und gleichmäßige Bewegung. Dithering kaschiert Stufen, die beim Runden auf die Ausgabebittiefe entstehen. Aufwendige Fehlerdiffusion kann bei hoher Auflösung mehr GPU-Zeit benötigen und bei großen Ausgaben auf Blue Noise zurückfallen.

**Auf dieser Seite**

- [Debanding](#processing-debanding)
- [Adaptives Nachschärfen](#processing-adaptive-sharpen)
- [Deinterlacing](#processing-deinterlacing)
- [Dithering](#processing-dithering)

<a id="processing-debanding"></a>

## Debanding

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="processing-debanding-debanding"></a>**Debanding** | Aus | Aus / Ein | Verringert sichtbare Abstufungen in weichen Farbverläufen. Zu starke Einstellungen können feine Details entfernen. |
| <a id="processing-debanding-iterations"></a>**Durchläufe** | 1 | 0 bis 16 | Mehr Durchläufe entfernen stärkere Farbabstufungen, können aber Details verlieren lassen. |
| <a id="processing-debanding-threshold"></a>**Schwellenwert** | 3 | 0 bis 1000 | Schwellenwert für Farbunterschiede bei der Erkennung von Farbabstufungen. |
| <a id="processing-debanding-radius"></a>**Radius** | 16 | 0 bis 1000 | Suchradius in Pixeln. |
| <a id="processing-debanding-grain"></a>**Körnung** | 4 | 0 bis 1000 | Nach dem Debanding hinzugefügte Körnung. |

<a id="processing-adaptive-sharpen"></a>

## Adaptives Nachschärfen

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="processing-adaptive-sharpen-enhance-edges-and-details"></a>**Kanten und Details verstärken** | Aus | Aus / Ein | Adaptives Nachschärfen mit integrierter Unterdrückung von Artefakten durch Ringing anwenden. |
| <a id="processing-adaptive-sharpen-strength"></a>**Stärke** | 0,5 | 0 bis 2 | Stärke des adaptiven Nachschärfens. 0 deaktiviert den Schärfungseffekt. |

<a id="processing-deinterlacing"></a>

## Deinterlacing

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="processing-deinterlacing-algorithm"></a>**Algorithmus** | Bwdif | Aus, Bwdif, Yadif | Verarbeitungsmethode auswählen. Aus überspringt diesen Verarbeitungsschritt. |
| <a id="processing-deinterlacing-field-order"></a>**Halbbildreihenfolge** | Automatisch (Quellkennzeichnungen) | Automatisch (Quellkennzeichnungen), Oberes Halbbild zuerst, Unteres Halbbild zuerst | Automatisch folgt den Quellkennzeichnungen. Nur überschreiben, wenn Bewegungen in Material mit Zeilensprung die falsche Halbbildreihenfolge haben. |

<a id="processing-dithering"></a>

## Dithering

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="processing-dithering-algorithm"></a>**Algorithmus** | Blaues Rauschen (empfohlen) | Blaues Rauschen (empfohlen), Geordnetes Dithering, Zufälliges Dithering, Aus, Fehlerdiffusion: Simple, Fehlerdiffusion: False Floyd-Steinberg, Fehlerdiffusion: Sierra Lite, Fehlerdiffusion: Floyd-Steinberg, Fehlerdiffusion: Atkinson, Fehlerdiffusion: Jarvis-Judice-Ninke, Fehlerdiffusion: Stucki, Fehlerdiffusion: Burkes, Fehlerdiffusion: Sierra 2, Fehlerdiffusion: Sierra 3 | Fehlerdiffusion kostet mehr GPU-Zeit. Große Verfahren fallen bei hohen Auflösungen auf Blue Noise zurück. |
| <a id="processing-dithering-change-dither-for-every-frame"></a>**Dithermuster bei jedem Bild ändern** | Aus | Aus / Ein | Verändert das Dithermuster mit der Zeit, statt ein festes Muster beizubehalten. |
