# Profil und Einstellungen

[⌂ Startseite](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [☰ Dokumentationsübersicht](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-de) · [🌐 Sprache](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Dokumentationsübersicht</summary>

- [Profil und Einstellungen](#profile_settings)
- [Fenster & Layout](#window_layout)

</details>

<a id="profile_settings"></a>

## Profil und Einstellungen

**Profil > Profil exportieren** schreibt sowohl die Workflow-Konfiguration als auch einen vollständigen Einstellungs-Snapshot. Aktuelle Profile umfassen Pfade, Workflow-Regeln/-Profile, Mod-Paket-Metadaten, aktuelle Archivbrowser-Steuerelemente, Aussehen, Sprache, Startwiederherstellung, Leistung, Archiv-Cache/Indizierungseinstellungen, 3D-Vorschau-Grafiksteuerelemente, Texture-Replacer-Optionen, Texture-Editor-Pinsel-/Werkzeugeinstellungen, Sicherheitsaufforderungen und gespeicherte Fenstergeometrie.

- Ein App-Profil ist ein App-weiter Schnappschuss, kein separates Profil pro Registerkarte. Es enthält Werkzeugeinstellungen und ein getrenntes Fensterlayout in dieser einen Profildatei.
- **Importieren Profile** stellt zuerst die Workflow-Konfiguration wieder her und lädt dann die gespeicherten App-Einstellungen in die Live-Einstellungen, den Textur-Ersatz und den Textur-Editor neu.
- Import lehnt eine Datei ab, die weder Konfigurationsfelder noch einen Einstellungs-Snapshot enthält, anstatt sie zu akzeptieren und Setzen Sie Ihr Setup leise auf die Standardeinstellungen zurück. Ein Profil, dessen Einstellungs-Snapshot leer ist, lässt die gespeicherten Einstellungen in Ruhe, anstatt sie zu löschen.
- Profile speichern keine geöffneten Archive, aktiven Dokumente oder Projektsitzungen pro Registerkarte.
- **Diagnose exportieren** enthält die gleiche Profilnutzlast sowie Protokolle, Cache-Zusammenfassungen, Kettenanalyse, Absturzkontext (sofern verfügbar), eine einfügbare Problemzusammenfassung, README, Lizenz und Hinweise von Drittanbietern. Berichte bleiben lokal, bis Sie sie exportieren und freigeben.

Die Einstellungen enthalten in der linken Liste fünf Seiten: **Einrichtung**, **Allgemein**, **Pfade**, **Leistung**, und **Darstellung**.

- **Einstellungen / Einrichtung** enthält die Initialisierung des Arbeitsbereichs, die Erkennung externer Werkzeuge und den Status der Hilfsprogramme zur Ressourcenerstellung.
- **Einstellungen / Allgemein** bündelt automatisches Laden von Archiven, Cache-Voreinstellung, Wiederherstellung des letzten Tabs, Bereinigungsbestätigungen, Diagnosekontext, ausführliche Archiv-Browser-Protokollierung und direkten Profilimport/-export. Archivfilter starten nach dem Programmstart neutral.
- **Einstellungen / Pfade** enthält Stammverzeichnisse für Arbeitsabläufe, Archivspeicherorte, Spiel-/Paketverzeichnisse und Extraktionsverzeichnisse.
- **Einstellungen / Leistung** Steuert Workload-Voreinstellungen, Archivlisten-Batching/Nutzung nativer Hilfsprogramme, optionale DDS-bezogene Indizierung, Vorschau-Caches und Vorschau-Paket-Caching.
- **Einstellungen / Darstellung** steuert Layout, gemeinsames Design, Speicherung der Bereichsgrößen, alle 14 integrierten Anwendungssprachen sowie importierte benutzerdefinierte Sprachdateien, Schriftarten, Dichte, Protokollfarben, Vorschaufarben und 3D-Grafikvorgaben. **Vorschaueinstellungen...** öffnet das vorhandene vollständige Fenster mit den Vorschaueinstellungen und verwendet dieselben aktiven Steuerelemente und gespeicherten Werte.

Sprachexport schreibt eine JSON-Datei mit englischen Schlüsseln und übersetzten Werten. Lassen Sie die Schlüssel unverändert, bearbeiten Sie nur die Werte und importieren Sie dann die Datei aus „Einstellungen/Darstellung“.

<a id="window_layout"></a>

## Fenster & Layout

Unter Einstellungen > Darstellung > Anordnung Kompakt oder Klassisch auswählen und neu starten.

Kompakt ist die Standardeinstellung; eine gespeicherte Layoutwahl bleibt erhalten.

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-zh-Hant)
