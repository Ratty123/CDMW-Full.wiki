# Mod-Verwaltung

[⌂ Startseite](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [☰ Dokumentationsübersicht](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-de) · [🌐 Sprache](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Dokumentationsübersicht</summary>

- [Mod-Verwaltung](#mod_management)
- [Retrofit/Repackage](#mod_package_retrofit)
- [Mod-fertige Pakete und Ausgabe](#mod_packaging)

</details>

<a id="mod_management"></a>

## Mod-Verwaltung

Oeffnen **Dienstprogramme > Mod-Verwaltung** ohne zuerst ein Element zu erstellen oder die Archive „Neues Element erstellen“ zu lesen.

- **Uebersicht** zeigt Installationsstatus, fehlende Archivordner und Schnellzugriffe an. **Installierte Mods** listet CDMW-Installationen mit Modellvorschau auf. **Unabhängige Gegenstände** installiert experimentelle .cditem-Pakete.
- **Umpacken** konvertiert Mod-Ordner oder ZIPs für einen unterstützten Manager und zeigt die Ergebnisse auf derselben Seite an.
- **Mods zusammenführen** fasst kompatible Mod-Ordner in einem separaten Paket zusammen. **Mods auf Spielupdates prüfen** vergleicht aufgezeichnete Quelldaten mit dem aktuellen Spiel.
- **Wiederherstellung** bietet Aktionen zum Neuaufbau, erneuten Anwenden und Neubeginn sowie die Prüfung von Änderungen an Originalarchiven vor deren Übertragung in ein Overlay.
- Entfernung und Wiederherstellung erfordern eine Überprüfung und Bestätigung, dann bleibt der bestehende Backup- und Rollback-Workflow erhalten. Die Vorschau schreibt nicht in Spielarchive.

<a id="mod_package_retrofit"></a>

## Retrofit/Repackage

Oeffnen **Hilfsprogramme > Mod-Verwaltung > Umpacken** um vorhandene Mod-Ordner oder ZIPs für einen unterstützten Manager zu prüfen und zu konvertieren.

- Öffnen Sie die vorhandene Modifikation, überprüfen Sie die erkannten Dateien und Metadaten und wählen Sie das gewünschte Ziellayout.
- Das neu verpackte Ergebnis wird als separate Ausgabedatei geschrieben, anstatt die mitgelieferten Spielarchive zu verändern.
- Überprüfen Sie das Ergebnis vor der Installation anhand der generierten Manager-Metadaten und des Ordnerberichts.

<a id="mod_packaging"></a>

## Mod-fertige Pakete und Ausgabe

Die App hält die normale Workflow-Ausgabe und die modifizierbare Verpackung getrennt, sodass Sie die Ergebnisse überprüfen können, bevor Sie sie in einen Mod-Manager einfügen.

- **Ausgabe-Stamm** ist der normale DDS-Ergebnisordner für Texture Workflow.
- **Mod-bereiter Export** schreibt einen paketpräfixierten losen Baum mit `manifest.json` und optionale Manager-Metadaten, wenn dieser Exportmodus aktiviert ist.
- **Ziel Mod Managers**: Wähle ein Profil, das das verwendete Werkzeug unterstützt. Mesh-, Textur- und neue Gegenstandspakete haben unterschiedliche Strukturen und Kompatibilitätsgrenzen. Behalte die erzeugte Ordnerstruktur und die Beschreibungsdateien bei; übertrage Metadatenregeln nicht aus einem anderen Arbeitsablauf.
- **Textur-Ersetzer** ist normalerweise der sauberste Pfad für eine einmalige, modifizierbare Texturausgabe, da sie mit der bearbeiteten Datei und ihren Dateien beginnt stimmt mit dem Original überein.
- **Archiv-Browser** Patch-Workflows sind explizite, bestätigte Vorgänge mit Sicherungs-/Wiederherstellungsunterstützung, sofern implementiert. Sie sind nicht Teil des gewöhnlichen Browsens.

Empfohlene Vorgehensweise: in einen Überprüfungsordner einbauen, in Compare oder einem externen Viewer überprüfen, dann kopieren oder Ihren Mod-Manager auf den endgültigen Mod-Ready-Ordner verweisen.

### Referenzen

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md#output-review-and-mod-management)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-zh-Hant)
