[English](https://github.com/mryx007/FrankyRenderer/wiki/Home) · **Deutsch**

Willkommen im **FrankyRenderer-Einstellungsleitfaden**.

Stand **18. November 2026**. Die Anleitung orientiert sich am Entwicklungsstand. Neuere Optionen sind in den [Nightly-Builds](https://github.com/mryx007/FrankyRenderer-Nightly/releases/latest) verfügbar.

## Einstellungen und Bedienung

| Seite | Thema |
| --- | --- |
| [Menü bedienen](DE-Using-the-menu) | Einstellungen finden, ändern und zurücksetzen |
| [Allgemein](DE-General) | Ausgabe, Bildanalyse, Anzeigemodus, Diagnose und Darstellung |
| [Verarbeitung](DE-Processing) | Bildbereinigung, Deinterlacing und Dithering |
| [Schwarze Balken und Zoom](DE-Black-Bars-and-Zoom) | Balkenerkennung, Zoom, vertikale Bildposition und eingebrannte Untertitel |
| [Skalierung](DE-Scaling) | Filter, Smooth Motion, RTX VSR und benutzerdefinierte Filter |
| [Farbanpassung](DE-Color-Adjustment) | Helligkeit, Kontrast, Gamma und weitere Bildregler |
| [Farbmanagement](DE-Color-Management) | Kalibrierung, ICC-Profile und 3D-LUTs |
| [HDR und Farbzuordnung](DE-HDR-and-Color-Mapping) | HDR-Ausgabe, Dolby Vision, Spitzenhelligkeit, Tone- und Gamut-Mapping |
| [Shader](DE-Shaders) | Mitgelieferte und eigene Shader, Einstellungen und Reihenfolge |
| [Profile](DE-Profiles) | Anzeigen, Ordnerregeln und Sicherung der Einstellungen |
| [Tastenkürzel](DE-Shortcuts) | Einstellungen und Renderer-Aktionen per Tastendruck |
| [Fehlerbehebung](DE-Troubleshooting) | Strg+J-Statistik, RTX-Probleme und Diagnosebericht |

## Neu und aktualisiert

- Mit der [vertikalen Bildposition](DE-Black-Bars-and-Zoom#black-bars-zoom-detection-zoom-vertical-image-position) rückst du das Bild an den oberen oder unteren Rand. Erkannte eingebrannte Untertitel können bei aktivem Schutz in abgeschnittenen Balken sichtbar bleiben.
- [Dolby Vision verwenden](DE-HDR-and-Color-Mapping#hdr-color-mapping-hdr-output-use-dolby-vision) lässt sich für die Wiedergabe der HDR10- oder HLG-Basisschicht von Profil 7 und 8 ausschalten.
- [LUT aus dem Videoordner](DE-Color-Management#color-management-3d-lut-lut-from-video-folder) wählt passend zum Video eine .cube-Datei.
- [Darstellung und Statistik](DE-General#general-themes), [automatische Shader-Reihenfolge und SSimDownscaler_AR](DE-Shaders#shaders-chain-controls-automatic-order), [Sicherung der Einstellungen](DE-Profiles#einstellungen-sichern-und-wiederherstellen) und [Strg+J-Anzeigen](DE-Troubleshooting#renderzeit-und-bildaussetzer) sind ebenfalls aktualisiert.

## Wiedergabe und Vergleich

Wähle FrankyRenderer in **MPC-BE ab 1.9.3**, **PotPlayer ab 261030 Beta (64 Bit)** mit nativer Unterstützung oder **MPC-HC ab 2.8.5.14** unter **Optionen > Wiedergabe > Ausgabe**.

Beim Wechsel von 1.2.1 oder älter auf einen aktuellen Nightly führe Install.cmd einmal als Administrator aus. Das entfernt das alte Installationsskript und die alte Sicherung der Registrierung.

Wähle vor Änderungen die richtige Anzeige und das richtige Profil. Vergleiche dieselbe Szene in Bewegung und als Standbild. Mit **Strg+J** siehst du, welche Verarbeitung tatsächlich läuft.

[Quellen](DE-Sources) · [Stable-Download](https://github.com/mryx007/FrankyRenderer/releases/latest) · [Nightly-Download](https://github.com/mryx007/FrankyRenderer-Nightly/releases/latest) · [Fehler melden](https://github.com/mryx007/FrankyRenderer/issues)
