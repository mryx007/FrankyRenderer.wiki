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

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="color-management-display-display-gamut"></a>**Display-Farbraum** | BT.709 | BT.709, SMPTE C, EBU / PAL, BT.2020, DCI-P3 (DCI-Weiß), P3-D65 (Display P3) | Für einen Bildschirm mit großem Farbraum im nativen Modus, z. B. P3-D65. Verhindert übersättigte Farben. |
| <a id="color-management-display-display-gamma"></a>**Display-Gamma** | Auto | Auto, 1.80, 1.85, 1.90, 1.95, 2.00, 2.05, 2.10, 2.15, 2.20, 2.25, 2.30, 2.35, 2.40, 2.45, 2.50, 2.55, 2.60, 2.65, 2.70, 2.75, 2.80, BT.1886 | Wie der Bildschirm das Signal dekodiert, z. B. 2.4 bei vielen TVs. Wird genutzt, wenn HDR auf SDR umgerechnet wird, und von der SDR-Gamma-Verarbeitung. |
| <a id="color-management-display-display-contrast"></a>**Display-Kontrast** | 0 | 0 bis 1e+06 | Für BT.1886: der gemessene Kontrast des Bildschirms, z. B. 1000 für 1000:1. 0 bedeutet unendlich (OLED), dann entspricht BT.1886 genau 2.40. |
| <a id="color-management-display-sdr-gamma-processing"></a>**SDR-Gamma-Verarbeitung** | Aus | Aus, 1.80, 1.85, 1.90, 1.95, 2.00, 2.05, 2.10, 2.15, 2.20, 2.25, 2.30, 2.35, 2.40, 2.45, 2.50, 2.55, 2.60, 2.65, 2.70, 2.75, 2.80 | Aus lässt SDR unverändert. Sonst sieht SDR auf dem Bildschirm wie diese Gamma aus. |

<a id="color-management-icc-profile"></a>

## ICC-Profil

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="color-management-icc-profile-icc-profile-file"></a>**ICC-Profildatei** | – | Aktion | Vor dem Aktivieren der ICC-Korrektur das ICC- oder ICM-Farbprofil des Bildschirms auswählen. |
| <a id="color-management-icc-profile-enable-icc-profile"></a>**ICC-Profil aktivieren** | Aus | Aus / Ein | Wendet die Farbkorrektur aus dem ausgewählten Anzeigeprofil an. |
| <a id="color-management-icc-profile-icc-rendering-intent"></a>**ICC-Wiedergabeabsicht** | Relativ farbmetrisch | Relativ farbmetrisch, Wahrnehmungsorientiert | Legt fest, wie das ICC-Profil Farben in den Farbumfang des Bildschirms überführt. |

<a id="color-management-3d-lut"></a>

## 3D-LUT

| Einstellung | Standard | Bereich oder Auswahl | Funktion |
| --- | --- | --- | --- |
| <a id="color-management-3d-lut-lut-file"></a>**LUT-Datei** | – | Aktion | Vor dem Aktivieren der LUT-Verarbeitung eine 3D-LUT-Datei im Format .cube auswählen. |
| <a id="color-management-3d-lut-enable-3d-lut"></a>**3D-LUT aktivieren** | Aus | Aus / Ein | Wendet die ausgewählte 3D-LUT in dem Verarbeitungsschritt an, den der LUT-Typ festlegt. |
| <a id="color-management-3d-lut-lut-from-video-folder"></a>**LUT aus dem Videoordner** | Aus | Aus / Ein | Nutzt eine .cube-Datei neben dem Video: zuerst eine mit dem Namen des Videos, sonst die einzige im Ordner. Andernfalls die LUT oben. |
| <a id="color-management-3d-lut-lut-type"></a>**LUT-Typ** | Standard (Kalibrierung für SDR) | Standard (Kalibrierung für SDR), Unbekannt, Nativ, Normalisiert, Konvertierung | Standard behält die SDR-Kalibrier-LUT. Normalisiert nutzt lineares RGB; Konvertierung ersetzt Farbumrechnung, Tone Mapping und ICC. Muss zur LUT passen. |
