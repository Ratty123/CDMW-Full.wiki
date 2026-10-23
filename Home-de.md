# Crimson Desert Mod Workbench · Dokumentation

[⌂ Startseite](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [☰ Dokumentationsübersicht](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-de) · [🌐 Sprache](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Home-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Home-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Home-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant)

[⬇ Herunterladen](https://github.com/Ratty123/CDMW-Full/releases) · [Quelle](https://github.com/Ratty123/CDMW-Full) · [CHANGELOG.md](https://github.com/Ratty123/CDMW-Full/blob/main/CHANGELOG.md)

## Erste Schritte

[Erster-Lauf-Checkliste](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-de) · [Neuen Gegenstand erstellen](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-de) · [Mesh-Editor](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-de)

<a id="overview"></a>

## Uebersicht

| Bereich | Werkzeuge |
| --- | --- |
| Vermögenswerte | [Neuen Gegenstand erstellen](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-de#new_item_studio), [Archiv-Browser](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-de#archive_browser), [Modellbibliothek](https://github.com/Ratty123/CDMW-Full/wiki/Model-Library-de#model_library), und [Icon-Ersteller](https://github.com/Ratty123/CDMW-Full/wiki/Item-Icons-de#icon_creator) |
| Erstellen | [Mesh-Editor](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-de#mesh_editor), [Platzierung & Animationen](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-de#placement_studio), und [Texturen](https://github.com/Ratty123/CDMW-Full/wiki/Textures-de#workflow_overview) |
| Werkzeuge | [Mod-Verwaltung](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-de#mod_management) (einschließlich [Umpacken](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-de#mod_package_retrofit)), [Format-Explorer](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-de#format_explorer), [Übersetzungen](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-de#translation_studio), [Recherche](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-de#research), und [Textsuche](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-de#text_search) |

Befolgen Sie beim ersten Ausführen die folgenden Schritte: [Erster-Lauf-Checkliste](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-de#first_run_checklist). Der kompakte Arbeitsbereich ist das Layout beim ersten Start; eine gespeicherte Auswahl von Kompakt oder Klassisch bleibt maßgeblich.

> [!NOTE]
> Die Dokumentation beschreibt ihren jeweiligen Quellstand. Veröffentlichte Versionen und Entwicklungsstände können abweichen; prüfe die Versionshinweise, wenn Bedienelemente oder Ausgabeoptionen nicht zu deiner installierten Version passen.

<a id="safety"></a>

## Sicherheitsmodell

Die App ist konservativ, da es sich bei vielen DDS-Dateien um Datentexturen und nicht um gewöhnliche Bilder handelt. Eine Textur, die langweilig, flach, verrauscht oder voller Kanäle aussieht, enthält möglicherweise Normalen, Masken, Vektoren, Höhen oder Materialreaktionsdaten.

- **Textur-Richtlinie** und automatische Regeln versuchen, riskante technische Karten von der generischen sichtbaren PNG-/Upscale-Verarbeitung fernzuhalten.
- **Planer-Profile** und **Planerpfade** sind erweiterte Steuerelemente zum Ändern dieser Annahmen, wenn Sie die Dateifamilie kennen.
- **Vorschau Policy** ist die Preflight-Ansicht pro Datei. Verwenden Sie es vor großen Auflagen.
- **Probelauf** und kleine Ordnerfilter sind nützlich für die Validierung eines Plans, ohne sich auf einen vollständigen Ausgabedurchlauf festzulegen.
- Archiv-Patches erfordern explizite Aktionen und verwenden Backups, sofern unterstützt; Extraktion und Vorschau sind schreibgeschützt.

Wenn Sie nicht sicher sind, was eine Datei ist, klassifizieren oder überprüfen Sie sie in „Recherche“, bevor Sie ein aggressives Workflow-Profil zuweisen.

## Dokumentationsübersicht

- [Erster-Lauf-Checkliste](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-de)
- [Dokumentationsübersicht](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-de)
- [Archiv-Browser](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-de)
- [Neuen Gegenstand erstellen](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-de)
- [Mesh-Editor](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-de)
- [Texturen](https://github.com/Ratty123/CDMW-Full/wiki/Textures-de)
- [Platzierung & Animationen](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-de)
- [Modellbibliothek](https://github.com/Ratty123/CDMW-Full/wiki/Model-Library-de)
- [Icon-Ersteller](https://github.com/Ratty123/CDMW-Full/wiki/Item-Icons-de)
- [Mod-Verwaltung](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-de)
- [Unabhängige Gegenstände](https://github.com/Ratty123/CDMW-Full/wiki/Independent-Item-Packages-de)
- [Übersetzungen / Textsuche](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-de)
- [Format-Explorer / Recherche](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-de)
- [Profil und Einstellungen](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-de)
- [Fehlerbehebung und Grenzen](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-de)
- [Häufige Fragen](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-de)
- [Mitwirken](https://github.com/Ratty123/CDMW-Full/wiki/Contributing-de)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Home-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Home-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Home-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant)
