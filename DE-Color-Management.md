[English](https://github.com/mryx007/FrankyRenderer/wiki/Color-Management) · **Deutsch**

[Startseite](DE-Home) · [Menü bedienen](DE-Using-the-menu) · [Quellen](DE-Sources)

**Menüpfad** Farbe > Kalibrierung. Hier passt du die Farben an deinen Bildschirm an.

**Auf dieser Seite**

- [ICC-Profil](#color-management-icc-profile)
- [3D-LUT](#color-management-3d-lut)
- [Bildschirm](#color-management-display)

<a id="color-management-icc-profile"></a>

## ICC-Profil

Ein ICC-Profil beschreibt die Farbwiedergabe des Displays. Wenn mehrere aktive Korrekturen dieselbe Abweichung beheben, kann die Wirkung zu stark ausfallen.

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="color-management-icc-profile-icc-profile-file"></a>**ICC-Profildatei** | Vor dem Aktivieren der ICC-Korrektur das ICC- oder ICM-Farbprofil des Bildschirms auswählen. |
| <a id="color-management-icc-profile-enable-icc-profile"></a>**ICC-Profil aktivieren** | Wendet die Farbkorrektur aus dem ausgewählten Anzeigeprofil an. |
| <a id="color-management-icc-profile-icc-rendering-intent"></a>**ICC-Wiedergabeabsicht** | Legt fest, wie das ICC-Profil Farben in den Farbumfang des Bildschirms überführt. |

<a id="color-management-3d-lut"></a>

## 3D-LUT

Eine 3D-LUT ersetzt Eingabefarben durch andere Farben. Bei **LUT aus dem Videoordner** passt etwa **Film.cube** zu **Film.mkv**.

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="color-management-3d-lut-lut-file"></a>**LUT-Datei** | Vor dem Aktivieren der LUT-Verarbeitung eine 3D-LUT-Datei im Format .cube auswählen. |
| <a id="color-management-3d-lut-enable-3d-lut"></a>**3D-LUT aktivieren** | Wendet die ausgewählte 3D-LUT in dem Verarbeitungsschritt an, den der LUT-Typ festlegt. |
| <a id="color-management-3d-lut-lut-type"></a>**LUT-Typ** | Standard behält die SDR-Kalibrier-LUT. Normalisiert nutzt lineares RGB; Konvertierung ersetzt Farbumrechnung, Tone Mapping und ICC. Muss zur LUT passen. |
| <a id="color-management-3d-lut-lut-from-video-folder"></a>**LUT aus dem Videoordner** | Nutzt eine .cube-Datei neben dem Video: zuerst eine mit dem Namen des Videos, sonst die einzige im Ordner. Andernfalls die LUT oben. |

<a id="color-management-display"></a>

## Bildschirm

Unter **Strg+J** siehst du das Quellgamma und, soweit verfügbar, das Ausgabegamma.

| Einstellung | Was sie bewirkt |
| --- | --- |
| <a id="color-management-display-display-gamut"></a>**Display-Farbraum** | Für einen Bildschirm mit großem Farbraum im nativen Modus, z. B. P3-D65. Verhindert übersättigte Farben. |
| <a id="color-management-display-display-gamma"></a>**Display-Gamma** | Wie der Bildschirm das Signal dekodiert, z. B. 2.4 bei vielen TVs. Wird genutzt, wenn HDR auf SDR umgerechnet wird, und von der SDR-Gamma-Verarbeitung. |
| <a id="color-management-display-display-contrast"></a>**Display-Kontrast** | Für BT.1886: der gemessene Kontrast des Bildschirms, z. B. 1000 für 1000:1. 0 bedeutet unendlich (OLED), dann entspricht BT.1886 genau 2.40. |
| <a id="color-management-display-sdr-gamma-processing"></a>**SDR-Gamma-Verarbeitung** | Aus lässt SDR unverändert. Sonst sieht SDR auf dem Bildschirm wie diese Gamma aus. |

---

[← HDR und Farbzuordnung](DE-HDR-and-Color-Mapping) · [Shader →](DE-Shaders)
