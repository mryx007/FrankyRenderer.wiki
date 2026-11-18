[English](https://github.com/mryx007/FrankyRenderer/wiki/Processing) · **Deutsch**

[Startseite](DE-Home) · [Menü bedienen](DE-Using-the-menu) · [Fehlerbehebung](DE-Troubleshooting)

**Menüpfad** Verarbeitung > Bildbereinigung oder Deinterlacing und Dithering. Für Ausschnitt, Balkenerkennung und Untertitel siehe [Schwarze Balken und Zoom](DE-Black-Bars-and-Zoom).

Bei sichtbaren Stufen im Himmel helfen [Debanding](#processing-debanding) oder [Dithering](#processing-dithering). Kammkanten bei Bewegung in alten TV-Aufnahmen sind ein Fall für [Deinterlacing](#processing-deinterlacing).

**Auf dieser Seite**

- [Debanding](#processing-debanding)
- [Adaptives Nachschärfen](#processing-adaptive-sharpen)
- [Deinterlacing](#processing-deinterlacing)
- [Dithering](#processing-dithering)

<a id="processing-debanding"></a>

## Debanding

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="processing-debanding-debanding"></a>**Debanding** | Verringert sichtbare Abstufungen in weichen Farbverläufen. Zu starke Einstellungen können feine Details entfernen. |
| <a id="processing-debanding-iterations"></a>**Durchläufe** | Mehr Durchläufe entfernen stärkere Farbabstufungen, können aber Details verlieren lassen. |
| <a id="processing-debanding-threshold"></a>**Schwellenwert** | Höher glättet auch deutlichere Stufen. Zu hoch kann gewollte Farbgrenzen oder feine Texturen verwischen. |
| <a id="processing-debanding-radius"></a>**Radius** | Höher bezieht weiter entfernte Bildpunkte ein. Das hilft bei breiten Stufen, kann aber feine Strukturen glätten. |
| <a id="processing-debanding-grain"></a>**Körnung** | Fügt nach der Glättung leichtes Rauschen hinzu, das verbliebene Stufen kaschiert. Je höher, desto sichtbarer die Körnung. |

<a id="processing-adaptive-sharpen"></a>

## Adaptives Nachschärfen

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="processing-adaptive-sharpen-enhance-edges-and-details"></a>**Kanten und Details verstärken** | Adaptives Nachschärfen mit integrierter Unterdrückung von Artefakten durch Ringing anwenden. |
| <a id="processing-adaptive-sharpen-strength"></a>**Stärke** | Stärke des adaptiven Nachschärfens. 0 deaktiviert den Schärfungseffekt. |

<a id="processing-deinterlacing"></a>

## Deinterlacing

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="processing-deinterlacing-algorithm"></a>**Algorithmus** | Bwdif und Yadif bauen aus Halbbildern vollständige Bilder. Probier Bwdif zuerst, wenn bei alten TV-Aufnahmen Kammkanten auftreten. Aus lässt die Halbbilder unverarbeitet. |
| <a id="processing-deinterlacing-field-order"></a>**Halbbildreihenfolge** | Automatisch folgt den Quellkennzeichnungen. Nur überschreiben, wenn Bewegungen in Material mit Zeilensprung die falsche Halbbildreihenfolge haben. |

<a id="processing-dithering"></a>

## Dithering

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="processing-dithering-algorithm"></a>**Algorithmus** | Blaues Rauschen kaschiert Farbstufen mit einem feinen Muster. Geordnetes Dithering kann ein regelmäßiges Raster zeigen. Fehlerdiffusion braucht mehr GPU-Zeit und kann bei hoher Auflösung auf blaues Rauschen zurückfallen. |
| <a id="processing-dithering-change-dither-for-every-frame"></a>**Dithermuster bei jedem Bild ändern** | Verändert das Dithermuster mit der Zeit, statt ein festes Muster beizubehalten. |
