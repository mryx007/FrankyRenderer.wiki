[English](https://github.com/mryx007/FrankyRenderer/wiki/Color-Management) · **Deutsch**

[Startseite](DE-Home) · [Menü bedienen](DE-Using-the-menu) · [Fehlerbehebung](DE-Troubleshooting)

**Menüpfad** Farbe > Kalibrierung.

Ein ICC-Profil beschreibt die Farbwiedergabe eines Displays. Eine 3D-LUT ordnet Eingabefarben neuen Ausgabefarben zu. Wähle den LUT-Typ passend zum Zweck deiner .cube-Datei. Bei gleichzeitiger Nutzung mehrerer Korrekturen kann dieselbe Anpassung doppelt angewendet werden.

Mit **LUT aus dem Videoordner** und aktivierter **3D-LUT** sucht FrankyRenderer zuerst nach einer .cube-Datei mit demselben Basisnamen wie das Video. Zu Film.mkv passt Film.cube. Ohne Namensübereinstimmung wird eine einzelne .cube-Datei im Ordner verwendet. Bei keiner oder mehreren möglichen Dateien greift die im Menü konfigurierte LUT.

Unter **Anzeige** kannst du Farbraum und Gamma des Displays beschreiben. **SDR-Gamma-Verarbeitung** passt die SDR-Wiedergabe an das gewünschte Gamma an. Strg+J zeigt das Quellgamma und, soweit verfügbar, das Gamma für die Ausgabe.

**Auf dieser Seite**

- [Bildschirm](#color-management-display)
- [ICC-Profil](#color-management-icc-profile)
- [3D-LUT](#color-management-3d-lut)

<a id="color-management-display"></a>

## Bildschirm

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="color-management-display-display-gamut"></a>**Display-Farbraum** | Für einen Bildschirm mit großem Farbraum im nativen Modus, z. B. P3-D65. Verhindert übersättigte Farben. |
| <a id="color-management-display-display-gamma"></a>**Display-Gamma** | Wie der Bildschirm das Signal dekodiert, z. B. 2.4 bei vielen TVs. Wird genutzt, wenn HDR auf SDR umgerechnet wird, und von der SDR-Gamma-Verarbeitung. |
| <a id="color-management-display-display-contrast"></a>**Display-Kontrast** | Für BT.1886: der gemessene Kontrast des Bildschirms, z. B. 1000 für 1000:1. 0 bedeutet unendlich (OLED), dann entspricht BT.1886 genau 2.40. |
| <a id="color-management-display-sdr-gamma-processing"></a>**SDR-Gamma-Verarbeitung** | Aus lässt SDR unverändert. Sonst sieht SDR auf dem Bildschirm wie diese Gamma aus. |

<a id="color-management-icc-profile"></a>

## ICC-Profil

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="color-management-icc-profile-icc-profile-file"></a>**ICC-Profildatei** | Vor dem Aktivieren der ICC-Korrektur das ICC- oder ICM-Farbprofil des Bildschirms auswählen. |
| <a id="color-management-icc-profile-enable-icc-profile"></a>**ICC-Profil aktivieren** | Wendet die Farbkorrektur aus dem ausgewählten Anzeigeprofil an. |
| <a id="color-management-icc-profile-icc-rendering-intent"></a>**ICC-Wiedergabeabsicht** | Legt fest, wie das ICC-Profil Farben in den Farbumfang des Bildschirms überführt. |

<a id="color-management-3d-lut"></a>

## 3D-LUT

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="color-management-3d-lut-lut-file"></a>**LUT-Datei** | Vor dem Aktivieren der LUT-Verarbeitung eine 3D-LUT-Datei im Format .cube auswählen. |
| <a id="color-management-3d-lut-enable-3d-lut"></a>**3D-LUT aktivieren** | Wendet die ausgewählte 3D-LUT in dem Verarbeitungsschritt an, den der LUT-Typ festlegt. |
| <a id="color-management-3d-lut-lut-from-video-folder"></a>**LUT aus dem Videoordner** | Nutzt eine .cube-Datei neben dem Video: zuerst eine mit dem Namen des Videos, sonst die einzige im Ordner. Andernfalls die LUT oben. |
| <a id="color-management-3d-lut-lut-type"></a>**LUT-Typ** | Standard behält die SDR-Kalibrier-LUT. Normalisiert nutzt lineares RGB; Konvertierung ersetzt Farbumrechnung, Tone Mapping und ICC. Muss zur LUT passen. |
