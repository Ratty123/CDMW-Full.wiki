# Crimson Desert Mod Workbench · Dokumentation

**Deutsch** · [🌐 Sprache](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<a id="contents"></a>

<details>
<summary>Inhalt</summary>

**Erste Schritte**

- [Startseite](#guide-home)
- [Checkliste zum Erststart](#guide-getting-started)
- [Dokumentationsübersicht](#guide-tools-and-navigation)
- [Häufige Fragen](#guide-faq)

**Vermögenswerte**

- [Archiv-Browser](#guide-archive-browser)
- [Neuen Gegenstand erstellen](#guide-create-new-item)
- [Modellbibliothek](#guide-model-library)
- [Icon-Ersteller](#guide-item-icons)

**Erstellen**

- [Mesh-Editor](#guide-mesh-editor)
- [Platzierung & Animationen](#guide-placement-and-animations)
- [Texturen](#guide-textures)

**Werkzeuge**

- [Mod-Verwaltung](#guide-mod-management)
- [Unabhängige Gegenstände](#guide-independent-item-packages)
- [Übersetzungen / Textsuche](#guide-translations-and-text-search)
- [Format-Explorer / Recherche](#guide-formats-and-research)

**Hilfe**

- [Profil und Einstellungen](#guide-settings-and-profiles)
- [Fehlerbehebung und Grenzen](#guide-troubleshooting-and-reporting)
- [Fehlercode-Bibliothek](#guide-error-code-library)
- [Mitwirken](#guide-contributing)

</details>

---

<a id="guide-home"></a>

## Startseite

[⬇ Download](https://github.com/Ratty123/CDMW-Full/releases) · [Quelle](https://github.com/Ratty123/CDMW-Full) · [CHANGELOG.md](https://github.com/Ratty123/CDMW-Full/blob/main/CHANGELOG.md)

<a id="start-here"></a>

### Erste Schritte

[Checkliste zum Erststart](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-getting-started) · [Neuen Gegenstand erstellen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-create-new-item) · [Mesh-Editor](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-mesh-editor)

<a id="overview"></a>

### Übersicht

| Bereich | Werkzeuge |
| --- | --- |
| Vermögenswerte | [Neuen Gegenstand erstellen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#new_item_studio), [Archiv-Browser](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#archive_browser), [Modellbibliothek](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#model_library), und [Icon-Ersteller](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#icon_creator) |
| Erstellen | [Mesh-Editor](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#mesh_editor), [Platzierung & Animationen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#placement_studio), und [Texturen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#workflow_overview) |
| Werkzeuge | [Mod-Verwaltung](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#mod_management), [Format-Explorer](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#format_explorer), [Übersetzungen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#translation_studio), [Recherche](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#research), und [Textsuche](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#text_search) |

- Befolgen Sie beim ersten Ausführen die folgenden Schritte: [Checkliste zum Erststart](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#first_run_checklist).
- Der kompakte Arbeitsbereich ist das Layout beim ersten Start; eine gespeicherte Auswahl von Kompakt oder Klassisch bleibt maßgeblich.

> [!NOTE]
> - Die Dokumentation beschreibt ihren jeweiligen Quellstand.
> - Veröffentlichte Versionen und Entwicklungsstände können abweichen; prüfen Sie die Versionshinweise, wenn Bedienelemente oder Ausgabeoptionen nicht zu Ihrer installierten Version passen.

<a id="safety"></a>

### Sicherheitsmodell

- Die App ist konservativ, da es sich bei vielen DDS-Dateien um Datentexturen und nicht um gewöhnliche Bilder handelt.
- Eine Textur, die langweilig, flach, verrauscht oder voller Kanäle aussieht, enthält möglicherweise Normalen, Masken, Vektoren, Höhen oder Materialreaktionsdaten.

- **Textur-Richtlinie** und automatische Regeln versuchen, riskante technische Karten von der generischen sichtbaren PNG-/Upscale-Verarbeitung fernzuhalten.
- **Planer-Profile** und **Planerpfade** sind erweiterte Steuerelemente zum Ändern dieser Annahmen, wenn Sie die Dateifamilie kennen.
- **Vorschau Policy** ist die Preflight-Ansicht pro Datei. Verwenden Sie es vor großen Auflagen.
- **Probelauf** und kleine Ordnerfilter sind nützlich für die Validierung eines Plans, ohne sich auf einen vollständigen Ausgabedurchlauf festzulegen.
- Archiv-Patches erfordern explizite Aktionen und verwenden Backups, sofern unterstützt; Extraktion und Vorschau sind schreibgeschützt.

Wenn Sie nicht sicher sind, was eine Datei ist, klassifizieren oder überprüfen Sie sie in „Recherche“, bevor Sie ein aggressives Workflow-Profil zuweisen.

### Dokumentationsübersicht

- [Checkliste zum Erststart](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-getting-started)
- [Dokumentationsübersicht](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-tools-and-navigation)
- [Archiv-Browser](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-archive-browser)
- [Neuen Gegenstand erstellen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-create-new-item)
- [Mesh-Editor](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-mesh-editor)
- [Texturen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-textures)
- [Platzierung & Animationen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-placement-and-animations)
- [Modellbibliothek](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-model-library)
- [Icon-Ersteller](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-item-icons)
- [Mod-Verwaltung](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-mod-management)
- [Unabhängige Gegenstände](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-independent-item-packages)
- [Übersetzungen / Textsuche](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-translations-and-text-search)
- [Format-Explorer / Recherche](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-formats-and-research)
- [Profil und Einstellungen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-settings-and-profiles)
- [Fehlerbehebung und Grenzen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-troubleshooting-and-reporting)
- [Fehlercode-Bibliothek](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-error-code-library)
- [Häufige Fragen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-faq)
- [Mitwirken](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-contributing)

[↑ Inhalt](#contents)

---

<a id="guide-getting-started"></a>

## Checkliste zum Erststart

<a id="first_run_checklist"></a>

1. Unter **Einstellungen > Darstellung**, wählen Sie die gewünschte Sprache, das gemeinsame Design und das Layout Kompakt oder Klassisch aus. Kompakt ist die Standardeinstellung beim ersten Start; eine gespeicherte Auswahl bleibt maßgeblich.
1. Unter **Einstellungen > Einrichtung**, führen Sie **Arbeitsbereich einrichten** aus, wenn die App die üblichen Arbeitsordner anlegen soll, und prüfen Sie anschließend den Status der mitgelieferten und optionalen Hilfsprogramme.
1. Unter **Einstellungen > Pfade > Archivspeicherorte**, setzen Sie **Spiel / Paket** auf den Crimson-Desert-Ordner oder den Paketstamm, bevor Sie den Archiv-Browser zum ersten Mal scannen.
1. Beginnen Sie im **Archiv-Browser** mit einer schreibgeschützten Erkundung: Scannen und filtern Sie, zeigen Sie Vorschauen an, prüfen Sie Asset-Family-Verknüpfungen und extrahieren Sie eine kleine Auswahl, bevor Sie ein Autorenwerkzeug öffnen.
1. Verwenden Sie die [Dokumentationsübersicht](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-tools-and-navigation) oder über die Suche ein Werkzeug auswählen.
1. Im **Texturen > Hochskalieren**, setzen Sie **Original-DDS-Stammordner**, **PNG-Stammordner**, und **Ausgabe-Stammordner**. Verwenden Sie zunächst **Deaktiviert** und anschließend ein konfiguriertes **Real-ESRGAN NCNN** oder **chaiNNer** Backend.
1. Lassen Sie die auf Erhaltung ausgerichtete Texturrichtlinie und die automatischen Regeln aktiviert, prüfen Sie den Plan in der Vorschau und testen Sie einen kleinen gefilterten Stapel, bevor Sie ihn erweitern.
1. Behandeln Sie Aktionen zum Patchen und Installieren von Archiven als bewusste Schreibvorgänge: Prüfen Sie Ziel, Bestätigung, Sicherung und Ausgabemodus. Gewöhnliche Vorschau, Extraktion und Erstellung loser Pakete patchen keine Archive.
1. Wenn die Einrichtung stabil ist, exportieren Sie unter **Einstellungen > Allgemein** ein App-Profil, damit Pfade, Einstellungen, Sprache und Layout gemeinsam wiederhergestellt werden können.

Wenn etwas fehlschlägt, öffnen Sie [Fehlerbehebung und Grenzen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#troubleshooting) und überprüfen Sie das Live-Protokoll, bevor Sie viele Einstellungen auf einmal ändern.

#### Referenzen

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#install)

[↑ Inhalt](#contents)

---

<a id="guide-tools-and-navigation"></a>

## Dokumentationsübersicht

| Name | Pfad |
|---|---|
| [Archive durchsuchen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-archive-browser) | Vermögenswerte > Archive durchsuchen |
| [Neuen Gegenstand erstellen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-create-new-item) | Vermögenswerte > Neuen Gegenstand erstellen |
| [Modellbibliothek](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-model-library) | Vermögenswerte > Modellbibliothek |
| [Gegenstandssymbole](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-item-icons) | Vermögenswerte > Gegenstandssymbole |
| [Mesh-Editor](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-mesh-editor) | Erstellen > Mesh-Editor |
| [Entwürfe & Mods](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-mesh-editor) | Erstellen > **Entwürfe & Mods** |
| [Platzierung & Animationen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-placement-and-animations) | Erstellen > Platzierung & Animationen |
| [Texturen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-textures) | Erstellen > Texturen |
| [Mod-Verwaltung](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-mod-management) | Werkzeuge > Mod-Verwaltung |
| [Dateiformate untersuchen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-formats-and-research) | Werkzeuge > Dateiformate untersuchen |
| [Übersetzungen bearbeiten](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-translations-and-text-search) | Werkzeuge > Übersetzungen bearbeiten |
| [Asset-Recherche](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-formats-and-research) | Werkzeuge > Asset-Recherche |
| [Dateitext durchsuchen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-translations-and-text-search) | Werkzeuge > Dateitext durchsuchen |

### Dokumentationsübersicht

- [Crimson Desert Mod Workbench · Dokumentation](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-home)
- [Checkliste zum Erststart](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-getting-started)
- [Archiv-Browser](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-archive-browser)
- [Neuen Gegenstand erstellen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-create-new-item)
- [Mesh-Editor](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-mesh-editor)
- [Texturen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-textures)
- [Platzierung & Animationen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-placement-and-animations)
- [Modellbibliothek](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-model-library)
- [Icon-Ersteller](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-item-icons)
- [Mod-Verwaltung](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-mod-management)
- [Unabhängige Gegenstände](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-independent-item-packages)
- [Übersetzungen / Textsuche](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-translations-and-text-search)
- [Format-Explorer / Recherche](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-formats-and-research)
- [Profil und Einstellungen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-settings-and-profiles)
- [Fehlerbehebung und Grenzen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-troubleshooting-and-reporting)
- [Fehlercode-Bibliothek](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-error-code-library)
- [Häufige Fragen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-faq)
- [Mitwirken](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#guide-contributing)

[↑ Inhalt](#contents)

---

<a id="guide-faq"></a>

## Häufige Fragen

<a id="faq"></a>

##### Muss ich einen DDS-Konverter installieren?

- Nein.
- CDMW-Pakete **cd-texture-dx.exe** und es für alle DDS-Vorschau- und Neuaufbau-Workflows verwenden.

##### Soll ich jede Textur hochskalieren?

- Nein.

1. Beginnen Sie mit sichtbaren Farben, Benutzeroberflächen oder emittierenden Texturen.

- **Normalen**, gepackte Masken, Vektoren, Höhenkarten und Verschiebungskarten sollten normalerweise zuerst erhalten bleiben, es sei denn, Sie kennen die Familie.

##### Wann sollte ich Textur-Ersetzer verwenden?

1. Verwenden Sie es für einmalig bearbeitete PNG/DDS Ersatz.
1. Verwenden Sie Textur-Workflow für die Batch-Neuerstellung oder Batch-Hochskalierung eines losen DDS-Baums.

##### Was ist das sicherste erste Backend?

1. Verwenden Sie **Deaktiviert** Zuerst, um Pfade und DDS-Neuaufbauverhalten zu beweisen.

- Dann testen Sie direkt **Real-ESRGAN NCNN** oder einem bekanntermaßen guten **chaiNNer** Kette auf einer kleinen Teilmenge.

##### Warum haben sich die Ausgabehelligkeit oder -details geändert?

- Upscale-Modelle und Korrekturmodi können Luminanz, Kontrast, Alpha oder Details verschieben.

1. Vergleichen Sie mit dem Original, testen Sie ein anderes Modell, reduzieren Sie aggressive Einstellungen oder versuchen Sie es mit der Source Match-Korrektur für sichtbare Texturen.

##### Kann die App Archive direkt patchen?

Nur für unterstützte Workflows.

> [!NOTE]
> Normales Durchsuchen, Vorschau und Extrahieren sind schreibgeschützt; Patch-Aktionen erfordern eine explizite Bestätigung und nutzen die Sicherungs-/Wiederherstellungsunterstützung, sofern implementiert.

##### Wo werden die Einstellungen gespeichert?

- Die Konfigurationsdatei und der Cache werden neben der ausführbaren Datei oder dem Auschecken der lokalen Quelle gespeichert.
- Siehe [Einstellungen, Dateien & Abhängigkeiten](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#settings_files).

##### Warum findet die Suche mein Thema nicht?

Versuchen Sie Funktionsnamen, Registerkartennamen, Dateitypen, Feldbeschriftungen oder Symptome wie `natives DDS`, `Helligkeit`, `Normal`, `Archiv`, `Profil`, oder `modfertig`.

[↑ Inhalt](#contents)

---

<a id="guide-archive-browser"></a>

## Archiv-Browser

<details>
<summary>Dokumentationsübersicht</summary>

- [Archiv-Browser](#archive_browser)
- [Archiv-Browserhandbücher](#archive_guides)
- [Prefab-Inspektor](#prefab_inspector)
- [HKX-Physik-Editor](#hkx_physics_editor)

</details>

<a id="archive_browser"></a>

### Archiv-Browser

- **Archiv-Browser** ist die In-App-Überprüfungsoberfläche für Crimson Desert-Paketdaten.
- Es kann Archive in der flachen oder Baumansicht durchsuchen, viele unterstützte Formate direkt in der Vorschau anzeigen, Dateien extrahieren und für unterstützte Arbeitsabläufe entweder die Spielarchive patchen oder modifizierbare lose Ausgaben mit Bestätigungs- und Backup-Unterstützung schreiben.

> [!WARNING]
> - **Erster Scan-Hinweis:** Satz **Einstellungen > Pfade > Archivspeicherorte > Spiel/Paket** zuerst.
> - Die optionale globale Begleitdatei-Indizierung kann lange dauern, da sie viele Material-Begleitdateien liest, um umgekehrte Texturverbindungen aufzubauen.
> - Wenn Sie es aktivieren, lassen Sie es abschließen.
> - Worker-Anzahl und Cache-Verhalten werden konfiguriert in **Einstellungen > Leistung**.

- Beim Scannen des Spielordners werden .CrimsonModsCache und bin64/.CrimsonModsCache standardmäßig ignoriert.
- Gespeicherte benutzerdefinierte Ausschlusslisten bleiben unverändert.
- Um den Cache manuell auszuschließen, fügen Sie bin64/.CrimsonModsCache unter **Einstellungen** > Pfade > Ignorierte Ordner hinzu und laden oder aktualisieren Sie anschließend die Archive.
- Es werden keine Dateien gelöscht.

- Wenn ein Scan fehlschlägt, zeigt das Fehlerfenster den Pfad des betroffenen Archivs an, sofern der Hintergrundprozess ihn bereitstellt.
- Bei einem erkannten Mod- oder Sicherungsordner speichert Ordner ausschließen und aktualisieren diesen Ordner unter Ignorierte Ordner und startet einen neuen Scan.
- Dabei werden keine Dateien gelöscht.
- Für Originalarchive des Spiels und unbekannte Ordner wird diese Aktion nicht angeboten.
- Prüfen Sie Details und überprüfen Sie gegebenenfalls die Installation.

| Bereich | Wofür es ist | Typische Aktionen |
| --- | --- | --- |
| Archivdateien | Durchsuchbarer Index der Paketeinträge. | Filtern, sortieren Sie Spalten, ändern Sie die Größe von Spalten, wechseln Sie zwischen Flach/Ordnern/Kategorien, wählen Sie Dateien oder Ordner aus und lesen Sie Die **Staat** Spalte für aktiven Mod/Original/beschattetes Duplikat Status. |
| Vorschau | Schneller Blick auf das ausgewählte Asset. | Bilder, farbcodierte Text-/XML-/HKX-Zusammenfassungen, binäre Zusammenfassungen, Audio/Video, 3D-Modelle und von der Begleitdatei abgeleiteter Materialkontext anzeigen. |
| Asset-Familie | On-Demand-Verbindungskarte für das ausgewählte Asset. | Klick **Asset-Familie** um die Beziehungsliste der Texturen, Material-Begleitdateien, Skelette, Animationen, Metadaten, Pakete, Auflösungsstatus und Nutzungsanzahlen zu laden oder auszublenden, ohne die anfängliche Vorschaubreite zu verringern. |
| Einzelheiten | Strukturierte Metadaten und Diagnosen. | Größen, Komprimierung, Paketbeschriftungen, Zeichenfolgen, Importzusammenfassungen, Vorschaudiagnosen und Warnungen prüfen. |
| Gegenstandsfinder | Visuelle Gegenstandssuche unterstützt durch Gegenstandsinformationen, Lokalisierung, Symbole und Archivbeziehungen. | Suchen Sie nach Gegenstandsname/Kategorie, durchsuchen Sie Symbole, springen Sie zurück zu Archiveinträgen und wählen Sie eine Platzierungsquelle aus den aufgelösten Gegenstandsassets aus. |
| Mesh-Aktionen | Untersuchung, Export und direkte Mesh-Erstellung. | Öffnen Sie die Datei in Mesh-Editor, exportieren Sie OBJ/FBX und deren Abhängigkeiten, prüfen Sie die Referenzen und halten Sie nicht zugehörige Workflows (HKX/Platzierung) getrennt. |
| Platzierung & Animationen | Überprüfung der Geräteplatzierung und Animation. | Öffnen Sie den eigenen Arbeitsbereich unter „Erstellen“. HKX-Physikdateien öffnen sich im HKX-Physik-Editor über das Menü „Werkzeuge“ oder das Kontextmenü der Datei. |

- Paketstämme scannen und den ermittelten Archivindex lokal zwischenspeichern.
- Filtern Sie nach Pfad, Paket, Ordner, wahrscheinlicher Rolle, Größe und Vorschaufähigkeit und wechseln Sie dann nach Bedarf zwischen flacher und Baumansicht.
- Verwenden Sie die **Staat** Spalte zum Verständnis von Duplikaten von Mod-Managern wie DMM: Aktive Mod-Zeilen überschreiben Originale, schattierte Zeilen sind vorhanden, aber nicht die aktive Nutzlast, und von Mods hinzugefügte Zeilen haben kein Original-Gegenstück.
- Vorschau unterstützter DDS/Bilder, textähnlicher Dateien, strukturierter Assets wie `.app_xml`, `.prefabdata_xml`, `.prefab`, `.levelinfo`, `.palevel`, `.roadsector`, `.road`, `.nav`, `.pabc`, `.pabv`, `.pabgb`, `.pabgh`, HKX/Havok-Zusammenfassungen, Audio/Video und Modellressourcen wie `.pam`, `.pamlod`, und `.pac`.
- Ausgewählte oder gefilterte Inhalte in einzelne Ordner extrahieren.
- Verwenden Sie **Gegenstandsfinder** wenn ein Name/eine Kategorie/ein Symbol besser ist Ausgangspunkt als ein Rohpfad; Rüstungs- und Pferdeausrüstungskategorien werden nach Möglichkeit aus Gegenstandsnamen, IDs und Spielmetadaten abgeleitet.
- Wählen Sie im Gegenstandsfinder Schiffe, um Schiffsausrüstung, Baupläne und Materialien zu durchsuchen. Aktivieren Sie Nur DLC-Gegenstände, um in jeder Kategorie neu hinzugekommene Gegenstände anzuzeigen; vom DLC aktualisierte Gegenstände des Grundspiels sind ausgeschlossen. Die Kategorieanzahlen richten sich nach dem Kontrollkästchen. Der Filter bleibt beim erneuten Öffnen des Finders erhalten. Leeren setzt ihn zurück.
- Sockelbare Abyss-Ausrüstung finden Sie unter Progression / Reward in Skill oder Stat. Hinweise auf Ausrüstungsplätze ordnen diese Gegenstände nicht den Rüstungskategorien zu.
- Verwenden Sie **Körper- und Gesichtssuche** zum Durchsuchen von Charaktermodellen und Aussehensvarianten einschließlich Kreaturen und Reittieren, mit Miniaturen und eigener interaktiver Vorschau.
- Referenzierte Modelltexturen untersuchen, unterstützte Meshes als OBJ/FBX mit Abhängigkeiten exportieren oder eines direkt in Mesh-Editor öffnen. Ersetzen/Import-Vorschau, Austauschen, Materialbearbeitung und Übergabe von Texturwerkzeugen sind keine Mesh-Aktionen der Kategorie Archiv-Browser.
- Verwenden Sie [Platzierung & Animationen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#placement_studio) um unterstützte Ausrüstungsplatzierung, Anbindungspunkte und Animationsersetzungen zu prüfen.
- Verwenden Sie [Prefab-Inspektor](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#prefab_inspector) um zu ändern, woraus ein Prefab besteht, und es als Mod zu speichern.
- DDS-Einträge untersuchen und extrahieren, ohne sie hier zu bearbeiten, und Backups wiederherstellen, die durch unterstützte Patch-Operationen (außer Texturen) erstellt wurden.
- Sounds als lose DMM-Mods ersetzen und Soundbanks bearbeiten: **WAV als lose Mod importieren** für eine `.wem`, und **Eingebetteten Sound als lose Mod ersetzen** oder **Soundbank als lose Mod bearbeiten** für eine `.bnk`. Die installierten Spielarchive werden nicht geändert. Siehe [Archiv-Browserhandbücher](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#archive_guides).
- Texturen zum Bearbeiten, Umfärben, Hochskalieren und Prüfen von Ersetzungen verwenden.

- DLC vom Oktober 2026: Scanne den vollständigen Spielordner, damit dlc/dlc_01 einbezogen wird.
- Durchsuchen, Extrahieren und Neuen Gegenstand erstellen unterstützen die kompakten Tabellen des Basisspiels und des DLCs.
- Leere DLC-Tabellen werden übersprungen; unvollständige, nicht leere Tabellen verhindern weiterhin das Laden.
- Neuen Gegenstand erstellen exportiert DMM-Mod-Ordner und .cdmw-Gegenstandspakete; andere Mod-Manager werden seit dem Update nicht unterstützt.
- Direktes Ändern der Archive und die Overlay-Installation bleiben nicht verfügbar.

> [!NOTE]
> Exportprüfungen belegen keine Kompatibilität im Spiel.

Bei einer kompakten PAMT-Erweiterungstabelle darf das abschließende Nullbyte fehlen, wenn die angegebene Größe exakt stimmt.

> [!NOTE]
> Ungültige Tabellen werden weiterhin abgewiesen; das Schreiben in Archive bleibt nicht unterstützt.

- Der Gegenstandsfinder zeigt ermittelte Schiffssymbole und Modellverknüpfungen; bei nicht verfügbaren Symbolen bleibt die Buchstabenkachel erhalten.
- Die Körper- und Gesichtssuche liest Charakternamen aus dem Grundspiel und dem DLC.

- Das DLC liefert eigene Kopien von etwa 13.500 Basisdateien mit, vor allem Texturen, Leveldaten und Modelle.
- Archiv-Browser, Vorschauen und Editoren öffnen die Kopie des DLC, die das Spiel voraussichtlich anstelle der Basisdatei lädt.
- Die Suche nach Gegenstandsnamen findet auch DLC-Gegenstände.
- Texturpakete können Texturen ersetzen, die nur das DLC mitliefert; ein solches Paket setzt das installierte DLC voraus.
- Audioeinträge bieten WAV als lose **Mod** importieren an, das eine lose Mod für DMM schreibt, statt die Spielarchive zu ändern.

Wenn eine DDS-Vorschau Rohbytes anzeigt, öffnen Sie Einzelheiten und geben Sie in Ihrem Bericht den Dateipfad und die mit Decoded preview failed beginnende Zeile an.

> [!NOTE]
> Lesbare Zeichenfolgen allein geben keinen Aufschluss über den Dekodierungsfehler.

- Vorbereitete Archivdateien und der DDS-Vorschau-Cache unterstützen lange Windows-Pfade ohne Änderungen an den Windows-Einstellungen.
- Falls der Zugriff weiterhin fehlschlägt, werden unter Details der Betriebssystemfehler und die Pfadlänge angezeigt.

- Öffnen Sie den DDS-Eintrag erneut oder wählen Sie Aktualisieren, um eine fehlgeschlagene Vorschau erneut zu versuchen.
- Die ersatzweise Anzeige von Rohbytes wird nicht als erfolgreiche Vorschau gespeichert.

- Nicht jedes Archivformat kann bearbeitet werden.
- Die Durchsuchungs- und Vorschauunterstützung ist umfassender als die Patchunterstützung.
- Verwenden Sie daher die sichtbaren Aktionen neben der Vorschau, um zu sehen, was derzeit für den ausgewählten Eintrag verfügbar ist.

- Wenn die referenzierten Texturen eines Modells nicht verfügbar sind, zeigt die Vorschau dessen Geometrie mit der Warnung Texturen nicht verfügbar.
- Standardtexturen eines anderen Materials werden nicht übernommen.

#### GLB-/FBX-/OBJ-Export

- Wählen Sie für ein einzelnes PAC-, PAM- oder PAMLOD-Modell Dieses Modell als GLB exportieren.... GLB steht für die Bearbeitung mit Rig an erster Stelle; FBX und OBJ bleiben verfügbar.
- GLB enthält begleitende Metadaten und gefundene Texturen sowie Gewichte, wenn Skelett und Knochenzuordnung aufgelöst werden können.
- Bewahren Sie die Begleitdateien für die Round-trip-Bearbeitung zusammen auf.
- Beachten Sie Exportwarnungen: Bei fehlendem Skelett oder ungeklärter Zuordnung enthält der Export keine nutzbaren Gewichte.
- OBJ enthält nur Geometrie.

Der OBJ-Export unterstützt chinesische und andere nicht englische Zeichen in Ausgabeordnern und Dateinamen, unabhängig von der Sprache der Benutzeroberfläche.

1. Wählen Sie PAC-, PAM- oder PAMLOD-Dateizeilen mit Strg oder Umschalt aus. Ordner und andere Dateitypen werden ausgeschlossen.
1. Wählen Sie für mehrere Modelle unter Export „Ausgewählte Modelle stapelweise als GLB exportieren...“ (oder FBX oder OBJ) und anschließend einen Ausgabeordner.
1. Jedes Modell erhält einen neuen Ordner mit seinen gefundenen Referenzdateien. Vorhandene Ordner bleiben erhalten. OBJ behält die Quellkoordinaten. Der PAC-Export als GLB oder FBX schlägt ohne nutzbares Skelett fehl, sofern Export ohne Skelett zulassen nicht aktiviert ist.
1. Modelle werden nacheinander exportiert. Abbrechen erhält abgeschlossene Exporte und stoppt die verbleibende Arbeit. Prüfen Sie die abschließenden Ergebnisse je Modell und verwenden Sie Bericht kopieren, um Fehler oder Warnungen zu teilen.

<a id="archive_guides"></a>

### Archiv-Browserhandbücher

#### Pakete scannen

1. Legen Sie den Paketstamm fest. **Einstellungen > Pfade > Archivspeicherorte**. Dies sollte der Crimson-Desert-Ordner oder Paketstamm sein, der die Spielarchivdateien enthält.
1. Klick **Scannen**. Verwenden Sie bei wiederholten Scans das zwischengespeicherte Ergebnis, wenn sich die Paketdateien nicht geändert haben.
1. Verwenden Sie die flache Ansicht, wenn Sie umfassend suchen, und die Baumansicht, wenn Sie Ordnern folgen.

> [!NOTE]
> - **Dinge schnell finden:** Die Hauptsuche prüft Pfade, Basisnamen und verknüpfte Gegenstands-/Lokalisierungsaliase, wenn der Gegenstandsnamenindex verfügbar ist.
> - **Gegenstandsname** zeigt einen direkten ItemInfo/Lokalisierung-zu-Modell-Hash-Namen, sofern verfügbar, Andernfalls wird die am besten verwandte Modellfamilie, das am besten verwandte Symbol, die beste Textur oder der am besten verwandte Begleitdateiname angezeigt.
> - Bewegen Sie den Mauszeiger über die Zelle, um zu sehen, ob der Name genau oder abgeleitet ist.
> - Ein abgeleiteter Name ist ein Navigationsbeweis, kein Beweis dafür, dass es sich bei der ausgewählten Datei um diesen Gegenstand handelt.

#### Nützliche Dateien finden

- Filtern Sie nach Pfadfragmenten, Paket, Dateierweiterung, Rolle, Größe und Vorschaufähigkeit.
- Verwenden Sie Einschlussfilter für das, was Sie möchten, und Ausschlussfilter für verrauschte Familien.
- Für Meshes und Begleitdateien klicken Sie auf **Asset-Familie** um verwandte Texturen, XML, Material-Begleitdateien zu laden, Skelette und Metadaten nur bei Bedarf.
- Verwenden Sie **Gegenstandsfinder** für eine auf Name/Symbol/Kategorie basierende Suche, wenn der Archivpfad unbekannt ist.

#### Rückwärtssuche nach Verweisen

1. Wählen Sie eine Textur, einen Sound, einen Animationsclip, einen Blend-Space, ein Aktionsdiagramm oder eine Sequenz, öffnen Sie Asset-Familie und klicken Sie auf Verweise suchen, um unterstützte Dateien in den geladenen Archiven zu durchsuchen.
1. Prüfen Sie Bestätigte Verweise getrennt von Namensbasierte Vermutungen. Verweisende Dateien erscheinen unter Verwendet von und Asset-Familie, ohne automatisch zu Exportabhängigkeiten zu werden.

Bestätigte Verweise kennzeichnet explizite Pfade oder Wwise-Medien-IDs.

> [!NOTE]
> Eine ID bestimmt weder die Sprache noch die zur Laufzeit verwendete Archivüberschreibung.

Vollständige Ereignis-, Musik- und Gameplay-Auslöserketten werden nicht rekonstruiert.

Bei der Suche nach Sounds werden zuerst Soundbanks und Textmetadaten geprüft.

> [!NOTE]
> Bank-IDs passen zu numerischen .wem-Dateinamen; benannte Sounds benötigen einen Pfad- oder Dateinamenverweis.

- Aktionsdiagramme, Blend-Spaces und Sequenzen speichern Clips und Unterdiagramme relativ zu den Ordnern, aus denen das Spiel sie liest.
- Diese Pfade gelten als bestätigte Verweise, und die Asset-Familie eines Aktionsdiagramms listet die Clips, Blend-Spaces, Unterdiagramme und Prefabs auf, die es nennt.

#### Ein Aktionsdiagramm bearbeiten

1. Klicke im Archiv-Browser auf **Aktionsdiagramme** und wähle **Aktionsdiagramm nach Charakter finden...**, wähle den Waffenslot eines Charakters und klicke auf **Diagramm bearbeiten**. Du kannst auch mit der rechten Maustaste auf ein Aktionsdiagramm (.paac) klicken und **Aktionsdiagramm bearbeiten...** wählen.
1. Unter jedem Slot listet die Suche die Diagramme auf, die das Diagramm des Slots einbindet. Welches Diagramm abgespielt wird, hängt von den ausgerüsteten Waffen ab; prüfe also den Slot für diese Ausrüstung und die Diagramme, die er einbindet: Kliffs Leerlauf mit zwei Waffen kommt aus dualweapon_upper, das sein SubWeapon-Diagramm einbindet.
1. Wähle auf dem Tab Animationen eine Animation aus. Ändere ihren Clip oder Blend-Space und klicke auf **Für diese Animation festlegen**; andere Animationen, die denselben Clip abspielen, behalten ihren.
1. **Clip-Länge übernehmen** setzt das Clip-Ende der Animation auf die Länge des Clips im Feld Clip. **Im Archiv-Browser zeigen** findet diesen Clip, damit du ihn in der Vorschau ansehen kannst, während der Editor geöffnet bleibt.
1. Klicke auf **Andere Diagramme mit diesem Clip...**, um zu sehen, welche anderen Diagramme den ausgewählten Clip abspielen und welche Charaktere sie nutzen. Das Spiel wählt ein Diagramm nach Charakter und Waffe in der Hand, also markiere jedes Diagramm, das sich ändern soll, und klicke auf **In markierten Diagrammen ändern**; sie erhalten beim Export dieselbe Clip-Änderung im selben Mod.
1. Gib neue Zeitwerte in der Spalte Neu unter Zeitsteuerung ein. Die Diagramm-Geschwindigkeitsrate über den Tabs skaliert das ganze Diagramm.
1. Manche Bewegungen wie Ausweichen und Rollen werden eventuell aus dem Unterkörper-Diagramm des Charakters abgespielt (bei Kliff basic_lower). Wenn eine Zeitänderung im Spiel nicht sichtbar ist, prüfe auch dieses Diagramm.
1. Wähle unter Frame-Ereignisse ein Ereignis aus, um seinen Sockel, sein Ausrüstungsteil, seinen Effekt, sein Prefab oder seinen Sequenzer zu ändern, oder Modus und Überblendzeit eines Sockel-Ereignisses. Wähle Nur diese Animation oder Jede Animation, die dieses Ereignis nutzt, und klicke dann auf **Ereignisfelder festlegen**.
1. Wähle auf dem Tab Namen und Pfade eine Tabelle, wähle einen Eintrag aus und klicke auf **Überall ersetzen**, um jede Verwendung im Diagramm zu ändern.
1. Klicke auf **Anwenden und neu lesen**. Die Tabellen und die Änderungsliste zeigen jetzt, was das bearbeitete Diagramm enthält.
1. Klicke auf **DMM-Mod exportieren...**, gib dem Mod einen Namen und klicke auf **An DMM senden**; aktiviere ihn dann in DMM und klicke auf Mount. **Mod-Ordner speichern...** schreibt denselben Mod-Ordner an einen anderen Ort.
1. Um mehrere Diagramme als einen Mod auszuliefern, exportiere jedes Diagramm unter demselben Mod-Namen und setze den Haken bei Die anderen Diagramme in einem Mod mit diesem Namen behalten. Um einen Mod später fortzusetzen, klicke auf **Aktionsdiagramme**, wähle **Aktionsdiagramm-Mod öffnen...** und wähle seinen Ordner.

Nur die oben genannten Felder lassen sich ändern.

> [!NOTE]
> - Verzweigungen, Bedingungen und andere Inhalte von Frame-Ereignissen bleiben wie ausgeliefert, und die gemeinsamen commonactioninfo-Tabellen können nicht bearbeitet werden.
> - CDMW warnt, wenn ein Clip, Blend-Space oder Sequenzer nicht in den Archiven des Spiels liegt oder ein Sockel-, Teil- oder Effektname nicht im Diagramm vorkommt; ein Sockel oder Teil, den der Charakter nicht hat, bewirkt nichts.

Ist ein neuer Clip länger oder kürzer, passe die Start- und Endzeit der Animation an.

> [!WARNING]
> Clip-Änderungen (sobald jedes Diagramm geändert war, das den Clip abspielt), die Diagramm-Geschwindigkeitsrate und Geschwindigkeitsfenster haben im Spiel funktioniert; andere Zeitwerte und Ereignisänderungen wurden im Spiel noch nicht getestet.

- Die Asset-Familie listet die Ereignismetadaten eines Clips, seinen Distanz-LOD und die Kopien in anderen Sprachausgaben als Pfadstruktur auf.
- Ein Lippensynchron-Clip und die Sprachzeile mit demselben Namen und derselben Sprache werden als Zeilenname gepaart; keine der Dateien nennt die andere.
- Die Details von Wwise-Sounds zeigen Codec, Länge, Schleifenpunkte und Marker.

> [!NOTE]
> Die Suche ist schreibgeschützt und kann abgebrochen werden.

Dateien über 32 MiB werden übersprungen; die Suche läuft in begrenzten Stapeln ohne festes Gesamtlimit für die gelesenen Bytes weiter, bis zu 2.000 Ergebnissen.

> [!NOTE]
> Prüfe die Anzahl übersprungener, unlesbarer und nicht unterstützter Dateien; keine Treffer bedeutet nicht ungenutzt.

#### Spieltabellenwerte bearbeiten

1. Klicken Sie im Archiv-Browser mit der rechten Maustaste auf eine Spieldatentabelle (`.staticinfoheader` oder `.staticinfobody`), etwa inventory oder dropsetinfo, und wählen Sie **Spieltabellenwerte bearbeiten...**.
1. Wählen Sie eine Tabelle, klicken Sie auf **Tabelle laden** und wählen Sie dann eine Zeile aus. Geben Sie einen Teil eines Namens oder einen Schlüssel ein, um die Zeilen zu filtern.
1. Wählen Sie einen Wert aus, geben Sie den neuen Wert ein und klicken Sie auf **Wert festlegen**. Die Änderungsliste sammelt alle Änderungen dieses Mods über alle Tabellen hinweg.
1. Geben Sie dem Mod einen Namen und klicken Sie auf **DMM-Mod schreiben…**, aktivieren Sie ihn dann in DMM und klicken Sie auf Mount.

- Angeboten werden Taschengrößen, Drop-Chancen und Mengen in Drop-Sets, die Chance, dass ein NPC seine Ausrüstung fallen lässt, die Erfahrung für jede Stufe, Fertigkeitsstufen und Abklingzeiten, Kopfgelderhöhungen, Söldnerlimits und Gameplay-Schalter.
- Drop-Chancen werden in Millionsteln angegeben: 1.000.000 bedeutet jedes Mal.

> [!NOTE]
> - Zeilen, die der DLC ändert, behalten die übrigen Werte des DLC, und Zeilen, die nur im DLC existieren, können nicht geändert werden, weil DMM die Kopie einer DLC-Tabelle aus einem Mod nicht übernimmt.
> - Um Tabellenänderungen mit einem neuen Gegenstand auszuliefern, verwenden Sie **Spieltabellenänderungen…** im Schritt Werte von Neuen Gegenstand erstellen; Gegenstandspakete (.cdmw) enthalten sie nicht.

Keine dieser Änderungen wurde im Spiel getestet.

#### Sounds ersetzen und Soundbanks bearbeiten

1. Um einen Sound zu ersetzen, klicken Sie mit der rechten Maustaste auf eine `.wem` und wählen Sie **WAV als lose Mod importieren**, oder klicken Sie mit der rechten Maustaste auf eine `.bnk` und wählen Sie **Eingebetteten Sound als lose Mod ersetzen** und dann einen der darin enthaltenen Sounds.
1. Wählen Sie das neue Audio. Eine mit Ihrer eigenen Wwise-Installation erstellte `.wem` wird unverändert verwendet; anderes Audio wird zu unkomprimiertem PCM mit den Kanälen und der Abtastrate des Originals und ist dadurch um ein Mehrfaches größer.
1. CDMW findet jede Soundbank, die diesen Sound abspielt, und schreibt sie zusammen mit der neuen Datei in einen Mod, sodass die Banken die neue Größe und das neue Format beschreiben. Beim ersten Durchsuchen aller Banken kann das eine Minute dauern.
1. Um die gespeicherten Werte einer Bank zu ändern, klicken Sie mit der rechten Maustaste auf eine `.bnk` und wählen Sie **Soundbank als lose Mod bearbeiten**. Ändern Sie Lautstärke, Tonhöhe, Filter, Verzögerungen, Schleifenanzahlen oder Playlist-Gewichtungen in der Spalte **Neu** oder fügen Sie diese Eigenschaften hinzu bzw. entfernen Sie sie. Sie können auch einem Zufallscontainer einen Sound hinzufügen (eine Kopie eines seiner Sounds, die Ihr Audio abspielt) oder einen daraus entfernen.
1. Wählen Sie den Exportordner, kopieren Sie den Mod dann in den Mod-Ordner von DMM, aktivieren Sie ihn und klicken Sie auf Mount.

- Bei einem Bus wirkt sich Volume nur auf Sounds aus, die direkt an diesen Bus geleitet werden; BusVolume ist die eigene Lautstärke des Busses.
- Musik behält die Clip-Länge des ursprünglichen Sounds: Ein längerer Ersatz wird abgeschnitten, auf einen kürzeren folgt Stille. Die Abschlussmeldung weist darauf hin.
- DMM behandelt Dateien in einem Sprachordner (zum Beispiel `sound\windows\english(us)\`) als Sprachvariante und verwendet sie nur, wenn diese Sprache in DMM ausgewählt ist.

> [!WARNING]
> - **Grenzen:** CDMW kann Wwise Vorbis nicht selbst kodieren.
> - Eine benannte Sprachzeile (eine `.wem` mit einem Namen statt einer Nummer) akzeptiert nur eine Wwise Vorbis `.wem`, weil das Spiel festlegt, wie sie dekodiert wird; das Ersetzen einer solchen Sprachzeile wurde noch nicht im Spiel getestet, ebenso wenig das Entfernen eines Sounds aus einem Container.
> - Sounds, die eine Bank nur mit einem unbekannten Präfix streamt oder die über die externen Quellen des Spiels abgespielt werden, werden abgelehnt.
> - Wertänderungen, hinzugefügte Eigenschaften, ausgetauschte Sounds, PCM und hinzugefügte Container-Sounds wurden über DMM im Spiel getestet.

#### Knochen zu einem Skelett hinzufügen

1. Klicken Sie mit der rechten Maustaste auf ein `.pab` Skelett und wählen Sie **Knochen hinzufügen...**.
1. Wählen Sie im Baum oder in der Vorder- und Seitenansicht den Knochen, an den neue Knochen angehängt werden sollen, und klicken Sie dann auf **Kindknochen hinzufügen** oder **Kette hinzufügen...** und legen Sie den Versatz jedes neuen Knochens fest.
1. Klick **Als Mod speichern...** , um ein modfertiges loses Paket zu schreiben, oder **Entwurf speichern...** , um später weiterzuarbeiten.
1. Wählen Sie für einen neuen Gegenstand stattdessen **Knochen hinzufügen...** in der Rig-Zeile von Neuen Gegenstand erstellen, damit ein importiertes Modell auf die neuen Knochen gewichtet werden kann und der Gegenstand sie mitliefert.

> [!WARNING]
> - **Experimentell:** Ein Skelett mit hinzugefügten Knochen wurde nicht im Spiel getestet.
> - Neue Knochen haben keine eigene Animation oder Physik, mitgelieferte Knochen können nicht umbenannt, entfernt oder neu angeordnet werden, und ein anderer Mod, der dieselbe Skelettdatei ersetzt, überschreibt die hinzugefügten Knochen.

#### Körper und Gesichter finden

- Nach dem Scan öffnen Sie **Körper- und Gesichtssuche**.

1. Wählen Sie **Körper** oder **Flächen**, dann **Einzelne Assets** oder **Aussehensvarianten**.

- Suchen Sie nach Charakternamen, IDs oder Pfaden und grenzen Sie Ergebnisse nach Komponente, Familie und Zuordnungszustand ein.

- **Verwendet von / Komponenten** verknüpft gemeinsam verwendete Meshes und Aussehensvarianten.
- **Direkte Dateien anzeigen** oder **Zugehörige Dateien anzeigen** öffnet die Auswahl im Archiv-Browser zum Extrahieren oder Exportieren.
- Miniaturen werden beim Browsen geladen.

- **Grundaussehen** wendet unterstützten Kontext an; vollständige Anpassungen werden nicht reproduziert.
- **Texturen nicht verfügbar** kennzeichnet eine reine Geometrievorschau.
- Integrierte Gesichter verwenden ihren Körper; nicht zugeordnete Modelle bleiben mit Nachweisen gelistet.

> [!NOTE]
> Nach einer Archivaktualisierung muss die Suche erneut geöffnet werden.

- Vorschauen behalten bei gemeinsam genutzten Skeletten die ausgewählte Gesichtsform bei.
- Gesichter ohne Formanpassungen behalten ihre ursprüngliche Geometrie.

- **FBX exportieren…** exportiert die ausgewählten Modelle als FBX-Dateien, jeweils mit der Gesichtsform, die die gewählte Erscheinung ihnen gibt.

1. Wählen Sie einen Ausgabeordner; der nächste Export beginnt dort.

- **Kliffs Look aus Character Creator…** exportiert den Look, den Khione95s Mod Character Creator Kliff gibt, als eine FBX pro Teil (Körper, Kopf, Haare und Bart), jeweils mit der Gesichtsform, die das Prefab im Spiel ihm gibt.
- Die Funktion liest die Dateien des Mods in `bin64\CharacterCreator` und ändert weder dort noch an Ihren Spielständen etwas.
- Die Schaltfläche ist verfügbar, wenn der Mod installiert ist; wählen Sie einen Ausgabeordner, und das Ergebnis listet die Dateien jedes Teils auf.

Größe, Kopfskalierung, Farben und Schieberegler werden angezeigt, aber nicht auf die FBX-Dateien angewendet.

> [!NOTE]
> - Nur Kliffs Look wird gelesen, da die Profile von Damiane und Oongka diese Figuren im Spiel nicht erreichen.
> - CDMW liest Character Creator 9.1.16 und lehnt andere Versionen ab.

| Ziel | Verwenden Sie | Notizen |
| --- | --- | --- |
| Suchen Sie ein Charakter- oder Gegenstandsmodell | Suchen Sie nach Dateistamm, Ordner oder Namen im Spiel; Verwenden Sie das **Gegenstandsname** Spalte, wenn verfügbar. | Der Tooltip identifiziert direkte Namen und abgeleitete Navigationsnachweise, ohne eine zweite Tabellenspalte für die Konfidenz aufzuwenden. |
| Angeben, welches Duplikat aktiv ist | Lesen Sie die **Staat** Spalte. | **Aktive Mod** ist die Ersatznutzlast, die derzeit ein Original übertrifft; **Schattiertes Original** oder **Verdeckte Mod** bedeutet, dass eine andere Zeile mit demselben virtuellen Pfad Priorität hat. |
| Von einem Modell verwendete Texturen finden | Wählen Sie das Modell aus und klicken Sie auf **Asset-Familie**. | Gelöst bedeutet, dass die App einen Archiveintrag gefunden hat; Teilweise bedeutet, dass Metadaten vorhanden sind, aber einige Texturdecodierungen oder Archivdaten unvollständig sind. |
| Geräteplatzierung überprüfen | Öffnen **Platzierung & Animationen**. | Bereiten Sie das Ziel und den Ersatz vor, vergleichen Sie deren Platzierung und Animation und überprüfen Sie dann die genauen Dateien vor dem Export. |
| Materialwerte finden | Suchen Sie nach `.pac_xml`, `.pam_xml`, `.pamlod_xml`, oder `.pami` Begleitdateien. | Die Begleitdatei und ihre Asset-Familie als schreibgeschützten Kontext prüfen. Mesh-Editor bietet experimentelles **Leuchten**, Transluzenz und **Shader-Experimente** für unterstützte Teile mit erfassten Materialabhängigkeiten. |
| Eine ausgewählte Datei verstehen | Öffnen **Einzelheiten**. | Zu den Details gehören Paket, Roh-/gespeicherte Größe, Komprimierung, Vorschaudiagnose, lesbare Zeichenfolgen und Importzusammenfassungen. |

#### Geänderte Duplikate und aktive Zeilen

- Wenn Original- und modifizierte Pakete denselben virtuellen Pfad enthalten, hält der Browser beide Zeilen sichtbar, sodass Sie genau überprüfen können, was vorhanden ist.
- **Aktive Mod** und **Aktives Original** markieren Sie die Zeile, die derzeit für diesen virtuellen Pfad gewinnt. **Beschattet** Zeilen haben niedrigere Priorität. **Von Mod hinzugefügt** bedeutet, dass die Datei nur in einem Mod-Paket vorhanden ist.
- Verwenden Sie dies, bevor Sie Dateien extrahieren oder ersetzen, damit Sie wissen, ob Sie Originalspieldaten oder einen DMM/Mod-Manager-Ersatz vor sich haben.

#### Dateipfade exportieren

- Wählen Sie Aktionen > Dateipfade exportieren..., um eine TXT- oder CSV-Referenz zu speichern, ohne Dateiinhalte zu extrahieren.
- Wählen Sie Alle Dateien, Gefilterte Ergebnisse, Ausgewählte Dateien (bis zu 4.096) oder Ausgewählter Ordner (einschließlich Unterordner). Gefilterte und Ordnerexporte verwenden die zuletzt angewendete Suche und enthalten auch passende Zeilen außerhalb der sichtbaren Seite.
- TXT schreibt einen archivrelativen Pfad pro Zeile. CSV ergänzt die Spalten filename, package und source_pamt. Doppelte Pfade bleiben erhalten, damit sich Archivkopien unterscheiden lassen.
- Alle Dateien umfasst nur den geladenen Katalog; ignorierte Ordner bleiben ausgeschlossen. Abbrechen lässt eine vorhandene Zieldatei unverändert. Die Liste ergänzt keine Installationspräfixe für Mod-Manager.

#### Extrahieren oder weitergeben

- Wählen Sie mit Strg oder Umschalt beliebige Dateitypen aus, klicken Sie mit der rechten Maustaste auf eine ausgewählte Zeile und wählen Sie Auswahl extrahieren. Unterschiedliche Formate können gemeinsam ausgewählt werden.
- Wählen Sie Gefilterte extrahieren unter Aktionen oder im Kontextmenü einer Datei, um alle Ergebnisse der angewendeten Suche zu extrahieren, einschließlich noch nicht geladener Seiten. Wenden Sie geänderte Filter zuerst mit Suchen an.
- Klicken Sie mit der rechten Maustaste auf einen Ordner und wählen Sie Ordner exportieren..., um seine passenden Inhalte und Unterordner zu extrahieren.
- Legen Sie unter **Archivspeicherorte** den Ordner für Extrahieren fest und prüfen Sie dann das Ziel und die Optionen für vorhandene Dateien. Die Dateien behalten ihre ursprünglichen Formate und Ordnerpfade; die OBJ/FBX-Konvertierung erfolgt separat.
- Die Auswahl einzelner Dateien ist auf 4.096 Zeilen begrenzt. Verwenden Sie für größere Mengen Gefilterte extrahieren oder Ordner exportieren....
- Exporte warten, bis jede Datei auf dem Datenträger ist, bevor sie Erfolg melden. Schalten Sie **Einstellungen > Leistung > Exportsicherheit** aus, um Exporte vieler Dateien deutlich zu beschleunigen; ein Stromausfall oder Systemabsturz direkt nach einem solchen Export kann einige exportierte Dateien leer oder unvollständig hinterlassen.
- Extrahieren Sie bei Bedarf unterstützte DDS/Bilder und öffnen Sie anschließend direkt das zugehörige Texturwerkzeug. Archiv-Browser hält die Texturverarbeitung von seiner normalen Aktionsfläche fern.

- Archiv-Patches werden absichtlich vom normalen Durchsuchen getrennt.
- Patch-Aktionen werden nur für unterstützte Formate angezeigt und verwenden eine explizite Bestätigung sowie Sicherung/Wiederherstellung, sofern verfügbar.
- Audio wird stattdessen als lose DMM-Mods geschrieben.

<a id="prefab_inspector"></a>

### Prefab-Inspektor

- Ein Prefab listet die Teile auf, aus denen ein Gegenstand oder Objekt besteht: sein Mesh und weitere Dateien, Sockel, Effekte und wo jedes Teil sitzt.
- Der Prefab-Inspektor zeigt diese Liste und lässt Sie sie ändern.
- Die Archive des Spiels werden nie verändert; Sie speichern das Ergebnis als Mod.

#### Prefab öffnen

1. Klicken Sie im Archiv-Browser mit der rechten Maustaste auf eine .prefab-Datei und wählen Sie **Prefab-Inspektor öffnen...** Der Fortschrittsbalken zeigt, wie die Datei gelesen und die Archive indiziert werden.
1. Aktivieren Sie **Nur Zeilen, die ich ändern kann**, um alles auszublenden, was Sie nicht bearbeiten können.

Jedes Objekt ist eine Überschrift, unter der seine Dateien, Texte und Werte stehen.

#### Ändern

- Doppelklicken Sie auf einen Dateipfad, um einen neuen einzugeben, oder wählen Sie **Gegen eine andere Datei austauschen...**, um aus den Dateien dieser Art im Spiel zu wählen. Jede Länge ist möglich.
- Doppelklicken Sie auf Text wie einen Sockelnamen, ein Tag oder einen Alias, um ihn zu ändern. Lassen Sie eine Zeile leer, um den Text zu löschen.
- Doppelklicken Sie auf eine Platzierung, um sie zu verschieben, zu drehen oder zu skalieren. Jeder Eintrag einer Platzierungsliste hat eine eigene Zeile.
- Doppelklicken Sie auf eine Zahl, einen Schalter oder einen Vektor, um den Wert zu ändern. Werte, deren Aufbau nicht bestätigt ist, etwa Farben, werden angezeigt, lassen sich aber nicht ändern.
- Klicken Sie mit der rechten Maustaste auf ein Objekt und wählen Sie **Dieses Objekt duplizieren** oder **Dieses Objekt entfernen**. Beides wirkt sofort; speichern Sie Zeilenänderungen daher vorher oder machen Sie sie rückgängig.
- Klicken Sie mit der rechten Maustaste auf eine Zeile und wählen Sie **Diese Zeile rückgängig machen**, oder klicken Sie auf **Alle Änderungen rückgängig machen**, um neu zu beginnen.

#### Speichern

1. Klicken Sie auf **Änderungen speichern...**, lesen Sie die Liste der Änderungen und alle Warnungen und bestätigen Sie.
1. Schließen Sie das Fenster und wählen Sie, wie gespeichert wird: **Gegenstandspaket (.cdmw)...** schreibt ein neues Gegenstandspaket für die Seite Mods, **Zu Gegenstandspaket hinzufügen...** fügt die Bearbeitung einem vorhandenen Paket als nächste Version hinzu, und **Ordner mit Einzeldateien...** schreibt einen Modordner für DMM.

Mit **Zu Gegenstandspaket hinzufügen...** kann das Prefab ein Mesh verwenden, das der Gegenstand des Pakets selbst hinzufügt.

Um Bearbeitungen wiederzuverwenden, speichert **Prefab-Bearbeitungs-JSON exportieren...** sie als Textdatei, und **Prefab-Bearbeitungs-JSON importieren...** wendet eine solche Datei auf das ausgewählte Prefab an und bietet dieselben drei Arten zum Speichern an.

> [!WARNING]
> - **Einschränkungen:** Das Laden bearbeiteter Prefabs im Spiel ist nicht getestet.
> - Etwa 0,5 % der Prefabs wird nur teilweise gelesen; bei diesen lässt sich ein Dateipfad nur durch einen genau gleich langen ersetzen, und sonst kann nichts geändert werden.
> - Ein Gegenstandspaket wird nicht geladen, wenn ein Spielupdate das ursprüngliche Prefab ändert, wenn die Bearbeitung an der Version eines anderen Mods vorgenommen wurde oder wenn ein Pfad auf eine Datei zeigt, die weder das Spiel noch das Paket bereitstellt.
> - Prefabs, die in 0.11.0-alpha.31 oder früher mit **Dieses Objekt duplizieren** oder **Dieses Objekt entfernen** gespeichert wurden, sind beschädigt; nehmen Sie diese Bearbeitungen an der Kopie des Spiels erneut vor.

<a id="hkx_physics_editor"></a>

### HKX-Physik-Editor

- Der HKX-Physik-Editor zeigt eine Havok-Physikdatei verständlich an und speichert Ihre Änderungen als DMM-Mod.

1. Wählen Sie im Archiv-Browser eine HKX-Datei und dann Werkzeuge > Physik / HKX > HKX-Physik bearbeiten, oder verwenden Sie das Kontextmenü der Datei.

| Registerkarte | Was Sie ändern können |
| --- | --- |
| Übersicht | Was die Datei ist, wie viele Gelenke und Namen sie hat und die Schritte zur Mod. |
| Gelenke | Wie weit sich jedes Ragdoll- oder Physiksystem-Gelenk beugt, verdreht und schwingt, in Grad, und wie steif es ist. Die Steifigkeit aller Gelenke lässt sich auf einmal skalieren. |
| Namen | Körper-, Knochen- und Gelenknamen, in beliebiger Länge. |
| Kollision | Ein Gegenstand oder Objekt kann die gesamte Kollisionsdatei eines anderen derselben Art übernehmen. |

#### Eine Ragdoll-Mod erstellen

1. Wählen Sie eine Datei im Ordner character/bin__/havokphysics und öffnen Sie den Editor.
1. Wählen Sie auf der Registerkarte „Gelenke“ ein Gelenk und ändern Sie seine Werte. Der Originalwert steht neben jedem Wert.
1. Klicken Sie auf „Als DMM-Mod speichern“, wählen Sie einen Ordner und einen Namen, aktivieren Sie die Mod dann in DMM und klicken Sie auf Mount.
1. Testen Sie sie im Spiel und ändern Sie jeweils nur eine Sache.

> [!WARNING]
> - **Grenzen:** Bearbeitete Physik ist im Spiel nicht getestet.
> - Kollisionsformen lassen sich weder skalieren noch einzeln bearbeiten, und Körper, Gelenke oder Stoff lassen sich nicht hinzufügen; keine HKX-Datei enthält Stoff.
> - Ein umbenannter Dateiabschnitt, ein Skelett oder ein Knochen kann eine Datei unbrauchbar machen.
> - Speichern ändert nie die Spielarchive.

#### Referenzen

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/README.md)

[↑ Inhalt](#contents)

---

<a id="guide-create-new-item"></a>

## Neuen Gegenstand erstellen

<details>
<summary>Dokumentationsübersicht</summary>

- [Vorlage](#new_item_studio-1)
- [Identität](#new_item_studio-2)
- [Paket fortsetzen](#new_item_studio-3)
- [Modell und Platzierung](#new_item_studio-4)
- [Statistiken und Preise](#new_item_studio-5)
- [Effekte & Vorteile](#new_item_studio-6)
- [Verteilung](#new_item_studio-7)
- [Ausgabe](#new_item_studio-8)
- [Fehlerbehebung](#new_item_studio-9)

</details>

<a id="new_item_studio"></a>

**Neuen Gegenstand erstellen** erstellt aus einer unterstützten Spielvorlage einen neuen Ausrüstungs- oder verwendbaren Gegenstand.

- DLC vom Oktober 2026: Scanne den vollständigen Spielordner, damit dlc/dlc_01 einbezogen wird.
- Durchsuchen, Extrahieren und Neuen Gegenstand erstellen unterstützen die kompakten Tabellen des Basisspiels und des DLCs.
- Leere DLC-Tabellen werden übersprungen; unvollständige, nicht leere Tabellen verhindern weiterhin das Laden.
- Neuen Gegenstand erstellen exportiert DMM-Mod-Ordner und .cdmw-Gegenstandspakete; andere Mod-Manager werden seit dem Update nicht unterstützt.
- Direktes Ändern der Archive und die Overlay-Installation bleiben nicht verfügbar.

> [!NOTE]
> Exportprüfungen belegen keine Kompatibilität im Spiel.

1. **Vorlage**: Suchen Sie nach internen Namen, Gegenstandsschlüsseln, Ausrüstungstypen oder einem beliebigen verfügbaren Namen in der Spielsprache. In der Tabelle werden englische Namen angezeigt, sofern verfügbar.
1. **Identität**Behalten Sie die zugewiesenen IDs bei oder wählen Sie „Manuell“. Englische Namen sind erforderlich; Bei fehlenden Einträgen in der Gegenstandssprache wird auf Englisch zurückgegriffen.
1. **Modell und Platzierung**: Behalten Sie die Vorlage bei oder importieren Sie glTF, GLB, OBJ, DAE, FBX oder einen ZIP. FBX benötigt den konfigurierten Konverter. Überprüfen Sie Platzierung, Materialien, Varianten, Farbstoffe und das Symbol.
1. **Statistiken und Preise**: Rohspielwerte mit der Vorlage vergleichen. Erweiterte Statistikänderungen bleiben experimentell.
1. **Effekte & Vorteile**: Wählen Sie spielrelevante Perks getrennt von visuellen Effekten. Standardmäßig sind höchstens vier Perks erlaubt; fünf bis acht erfordern den experimentellen Modus. Übernehmen Sie die vorbereitete Effektplatzierung, bevor Sie den Plan erstellen.
1. **Verteilung**: Prüfen Sie Händler, Herstellungsrezepte, unterstützte Belohnungsquellen und Gegenstandsgruppen. Gespeicherte Verteilungswege fließen in den endgültigen Plan ein.
1. **Ausgabe**: **Plan erstellen** ist schreibgeschützt. Exportieren Sie einen DMM-Mod-Ordner oder ein .cdmw-Gegenstandspaket.

Gültige Vorlagen-Sockel bleiben erhalten.

> [!NOTE]
> Die Übertragung von Rüstungsgewichten benötigt eine kompatible Vorlage oder einen verifizierten Körper als Quelle; deaktivieren Sie die Vorlagenphysik und prüfen Sie die Warnungen unter **Plan erstellen**.

- Jeder Mesh-Abschnitt ist auf 65,535 Vertices begrenzt.
- Färbungen importierter Modelle sind standardmäßig ausgeschaltet.

Archiv-Overlays sind deaktiviert, da sie mit dem DLC-Update nicht kompatibel sind.

> [!NOTE]
> Effekte dienen als angenäherte Vorschau und fügen keinen Elementarschaden hinzu.

> [!WARNING]
> Ein erfolgreicher Build oder Spielstart bestätigt weder das Ausrüsten noch Aussehen, Werte oder Verhalten in einem Spielstand.

<a id="new_item_studio-1"></a>

### Vorlage

1. Beginnen Sie mit einer Vorlage derselben Ausrüstungsfamilie.
1. Behalten Sie für einen ersten Test deren Originalmodell, vergeben Sie einen Namen, wählen Sie einen unterstützten Händlerweg und erstellen Sie ein separates Paket.

- So prüfen Sie Identität und Verteilung, bevor Sie importierte Geometrie, Materialien oder Effekte hinzufügen.

<a id="new_item_studio-2"></a>

### Identität

1. Name und Beschreibung bestimmen, was Spieler sehen.

- Automatische technische Kennungen vermeiden bekannte Kollisionen; Manuell ist eine erweiterte Wahl.
- Ein anderer Mod-Ordnername ändert Paketmetadaten, nicht die Gegenstandsidentität.
- Beim Aktualisieren eines vorhandenen unabhängigen Pakets muss dessen gewählte Paketidentität ausdrücklich erhalten bleiben.

<a id="new_item_studio-3"></a>

### Paket fortsetzen

- **Entwürfe & Mods** führt jedes .cdmw-Gegenstandspaket auf, das Sie hier schreiben.

1. Wählen Sie dort **Weiter bearbeiten**, um den Gegenstand mit den Einstellungen wieder zu öffnen, mit denen er geschrieben wurde.

- Erstellen Sie den Plan und wählen Sie dann im Schritt **Ausgabe** Fortgesetztes Paket aktualisieren, um ihn mit derselben Identität zurückzuschreiben.

- Ein fortgesetzter Gegenstand behält das fertige Modell aus dem Paket, mit Platzierung und Materialien wie geschrieben.
- Um Platzierung, Transparenz, Oberfläche oder Shader-Einstellungen zu ändern, importieren Sie das Quellmodell erneut.
- Ein eigenes Symbol, dessen Bild verschoben wurde, behält das Symbol des Pakets, bis Sie ein anderes Bild wählen.

<a id="new_item_studio-4"></a>

### Modell und Platzierung

1. **Importieren** Sie das Modell zusammen mit seinen referenzierten Texturen.

- FBX verwendet die konfigurierte Blender-Programmdatei.

1. Prüfen Sie jedes Teil und jede Variante; Rüstungen benötigen kompatible Skin-Gewichte und eine unterstützte Vorlage oder einen Körperspender.

> [!NOTE]
> Ein Abschnitt darf höchstens 65.535 Vertices enthalten.

> [!WARNING]
> Eine funktionierende Vorschau allein belegt keine Exportkompatibilität.

- Wählen Sie bei einem geriggten Modell vor dem Import **Gewichte beim nächsten Import**.
- **Von Vorlage übertragen** ersetzt die Gewichte des Modells durch die der Vorlage; verwenden Sie es für ein Modell, das nicht auf das Skelett dieses Spiels gewichtet wurde.

> [!NOTE]
> - Passt seine Armatur nicht zum Skelett der Vorlage, wird das Modell so verwendet, wie es erstellt wurde; prüfen Sie dann seine Platzierung.
> - **Importierte Gewichte beibehalten** behält Ihre Gewichte, aber nur auf dem eigenen Skelett der Vorlage: Wählen Sie **Rig als GLB exportieren…** in der Zeile Rig, gewichten Sie Ihr Modell in Blender auf dieses Rig, und verschieben, drehen oder skalieren Sie seine Knochen nicht und wenden Sie keine Pose als Ruhepose an.

Ein anderes Rig wird abgelehnt, und die Meldung nennt den Knochen mit der größten Abweichung.

- Rüstungen und Kleidung werden so platziert, wie sie exportiert wurden, ohne automatische Drehung oder Skalierung; exportieren Sie sie daher aufrecht stehend im Körperkoordinatensystem des Spiels.
- **An Vorlage anpassen** skaliert, dreht und verschiebt das Modell stattdessen auf die Vorlage; das Ergebnis steht in den Platzierungswerten, und **Drehung zurücksetzen** macht die Drehung rückgängig.

1. **Verschieben**, **Drehen** und **Skalierung** wählen die Vorschaugriffe.

- Platzierungszahlen erlauben genaue Werte; **Einheitlich skalieren** erhält beim Ändern einer Achse die Proportionen.

1. Prüfen Sie Charakterreferenz, Größe und Anbringung aus mehreren Blickwinkeln.
1. Wählen Sie **Platzierung anwenden** vor **Plan erstellen** und erneut nach Änderungen am importierten Modell oder seiner Platzierung.

- Das Aussehen gehört zur ausgewählten Modellvariante.

1. Prüfen Sie Materialien, Texturen, Leuchten, Transparenz und Symbol getrennt.

- Farbstoffe für importierte Modelle sind anfangs deaktiviert.

> [!NOTE]
> - Weiche Transparenz und gemalte Ausschnitte benötigen unterschiedliche Shader; überlappende transparente Flächen und nicht unterstützte Transmission können im Spiel anders aussehen.
> - Das Spiel zeigt auf transluzenten Teilen kein Leuchten.

1. Beachten Sie die Materialwarnungen im Plan.

<a id="new_item_studio-5"></a>

### Statistiken und Preise

1. Vergleiche Rohwerte vor einer Änderung mit der Vorlage.

- Preis- und Aufwertungsdaten sind vom Aussehen getrennt.

> [!WARNING]
> Erweiterte Werte, zusätzliche Stufen und Boni sind experimentell; ein vom Editor akzeptierter Wert beweist nicht, dass das Spiel ihn wie beabsichtigt auswertet.

- Stufe, Erforderliches Level und Maximale Haltbarkeit übernehmen die Vorlage, bis sie geändert werden.
- **Zurücksetzen** stellt die Übernahme wieder her.

> [!WARNING]
> Dies sind rohe Spielwerte; nicht verfügbare Layouts sind deaktiviert und Auswirkungen im Spiel ungeprüft.

> [!NOTE]
> Ausrüstungsrezepte ohne Überschreibungen bleiben mit v1 kompatibel; erweiterte Einstellungen benötigen den entsprechenden v2-Leser.

- Gegenstandseinstellungen ergänzt Reparaturmaterialien, Gegenstandsregeln, Extraktionsbelohnungen, Verwendungsaktionen, Abklingzeiten, Aufladungen und Beträge mit voller Bitbreite.

1. Laden Sie vor der Ressourcenauswahl die Gegenstandsverweise.

- Leere Überschreibungen übernehmen die Vorlage; leere Listen löschen den Inhalt.

1. Wählen Sie unter **Vorlage** die Kategorie Verwendbare Gegenstände für unterstützte Inventargegenstände; ihr ursprüngliches Aussehen bleibt erhalten.

> [!NOTE]
> Erweiterte Einstellungen benötigen item.properties Version 2.

> [!WARNING]
> Fehlende Abhängigkeiten und unbekannte Layouts werden abgelehnt; Verhalten im Spiel und in Spielständen bleibt ungeprüft.

- Werte und passive Fertigkeiten bearbeitet Regenerationszähler und rohe stufenabhängige Parameter innerhalb vorhandener Verbesserungsstufen.

1. Laden Sie Gegenstandsverweise, fügen Sie Werteeinträge hinzu oder entfernen Sie sie und bearbeiten Sie passive Ausrüstungsfertigkeiten samt Stufen.

- Leere Überschreibungen übernehmen die Vorlage; **Zurücksetzen** stellt die Übernahme wieder her.
- Passive Fertigkeitslisten können übernommen oder ausdrücklich geleert werden.

> [!NOTE]
> - Diese Einstellungen benötigen item.stats Version 1.
> - Fehlende Status- oder Fertigkeitsverweise werden abgelehnt.

> [!WARNING]
> Stufenabhängige Parameter sind rohe Bytes, keine festen Boni; ihre Bedeutung im Spiel bleibt ungeprüft.

- Inventar und Verbrauchsgegenstände bearbeitet Verbrauchsoptionen, rohe Typ- und Tag-IDs, Reserveplätze und die Materialeignung.
- Überschreiben ersetzt eine Liste; eine aktivierte leere Liste löscht sie.
- Einträge mit Semikolon trennen.
- Reserveplätze verwenden Platz:Bedingung, Materialgruppen Gruppe:Rohwert.
- Maximaler Stapel akzeptiert exakte ganze Zahlen bis 18.446.744.073.709.551.615; leer übernimmt die Vorlage.

> [!NOTE]
> - Größere Stapel und Inventaränderungen erfordern item.inventory Version 1.
> - Fehlende Material- oder Reserveplatzreferenzen werden abgewiesen.

> [!WARNING]
> Rohe IDs, Aufzählungen, Gruppenparameter sowie Spiel- und Spielstandeffekte bleiben ungeprüft.

- Erweiterte Gegenstandsdefinition gruppiert Text und Wissen, verknüpfte Gegenstände und Bündel, Merkmale, Ausrüstung und Schärfe, Darstellung sowie Welt- und Wirtschaftsfelder.

1. Definitionsverweise laden, ein Feld wählen und Ausgewähltes Feld überschreiben aktivieren.

- Wert bearbeiten; Listen zum Hinzufügen oder Zeilen zum Entfernen auswählen.
- Abwählen erbt; eine leere überschriebene Liste löscht den Inhalt.

> [!NOTE]
> - Zusatzbeschreibungen benötigen einen Quellgegenstand mit vorhandener Zusatzbeschreibung; Sprachüberschreibungen fallen auf Englisch oder Quelltext zurück.
> - Diese Einstellungen benötigen item.definition Version 1 und erhalten ältere Pakete.
> - Fehlende oder mehrdeutige Verweise werden abgelehnt.

> [!WARNING]
> Rohe Selektoren, Geldkennungen, Zuordnung, Respawn-Einheiten sowie Spiel- und Speicherauswirkungen bleiben ungeprüft.

- Zusätzliches Gegenstandsverhalten umfasst Klassifikation, Verknüpfungen, Metadaten, Beutevorgaben, Seiten und Untersuchungen, Inventarereignisse, Andockung, Währung sowie bedingte Symbole und Prefabs.

1. Laden Sie Verhaltensreferenzen, wählen Sie ein Feld und aktivieren Sie Ausgewähltes Feld überschreiben.

- **Bearbeiten** Sie den Wert; fügen Sie Listeneinträge hinzu oder entfernen Sie sie.
- Abschnitt aktivieren erstellt optionale Daten; das Entfernen der Wurzel löscht sie.
- Deaktivieren übernimmt die Vorlage.

> [!NOTE]
> Diese Einstellungen benötigen item.behavior Version 1.

- Verschachtelte Gegenstands- und Ressourcenverweise werden geprüft.

> [!WARNING]
> Bedeutungen roher Selektoren, Hashes, Ablageversatz-Bits, Währungseinheiten sowie Spiel- und Speichereffekte bleiben ungeprüft.

- Paket für bestehenden Gegenstand schreiben exportiert die aktuellen Kampf- und Gegenstandseinstellungen für die gewählte Vorlage ohne neuen Gegenstandsplan.
- Die vorhandene Gegenstandsidentität bleibt erhalten; neue Gegenstands-IDs werden nicht vergeben.
- Aussehen, neue Gegenstandsnamen und Ladenplatzierung verwenden den normalen Export neuer Gegenstände.

> [!NOTE]
> - Bestehende Gegenstände benötigen item.overrides Version 1 und passende Quellen.
> - Kompatible Felder werden kombiniert; widersprüchliche Ersetzungen und Änderungen an benötigten Fremdrecords werden verweigert.
> - Wählen Sie bestehende Lokalisierungsverweise; neuer lokalisierter Text benötigt einen neuen Gegenstand.

Undurchsichtige Hilfsdaten und Laufzeitsuchen bleiben Quellabhängigkeiten.

<a id="new_item_studio-6"></a>

### Effekte & Vorteile

1. Durchsuchen Sie die Effekte, filtern Sie nach Kategorie oder zeitlichem Verhalten und prüfen Sie den gewählten Effekt in der platzierten Vorschau.
1. Prüfen Sie Ebenen, Emitter und Anbringung und übernehmen Sie vorgemerkte Änderungen vor der Planung.

- Visuelle Effekte und spielerische Vorteile sind getrennt.

> [!WARNING]
> Behalten Sie die Standardgrenze von vier Vorteilen bei, sofern Sie nicht ausdrücklich die experimentelle höhere Grenze testen.

> [!NOTE]
> Sprite-Partikel ignorieren ungenutzte Mesh-Verweise, damit fehlende Mesh-Dateien sie nicht ausblenden.

- Mesh-Partikel behalten ihre Geometrie.
- Bandspuren und bewegte Emitterpfade werden nicht vollständig simuliert.
- Vom Träger erzeugte Partikel bleiben aus, wenn dessen Spawn-Anzahl null ist.
- Partikel mit unendlicher Lebensdauer, etwa die Flamme in Torch 4, bleiben in der Vorschau dort, wo ihre festgelegte Lebensdauer endet, und spielen ihre Animation weiter ab; wie das Spiel sie danach bewegt, ist nicht entschlüsselt.
- Schleife, standardmäßig aktiv, spielt einmalige Effekte erneut ab.

<a id="new_item_studio-7"></a>

### Verteilung

1. Legen Sie fest, wie Spieler den Gegenstand erhalten: über einen unterstützten Händler, ein Rezept, eine Belohnung oder eine Gegenstandsgruppe.
1. Prüfen Sie Mengen, Preise, Zutaten und Abhängigkeiten.

> [!WARNING]
> Rezept- und Belohnungsänderungen bleiben experimentell.

- Ein gültiger Gegenstandsdatensatz ohne funktionierenden Vergabeweg wird im normalen Spiel möglicherweise nie verfügbar.

<a id="new_item_studio-8"></a>

### Ausgabe

> [!NOTE]
> **Plan erstellen** ist schreibgeschützt.

1. Prüfe vor dem Export die geplanten Dateien, Warnungen und Fehler.

> [!WARNING]
> - Mod-Ordner · DMM schreibt einen Mod-Ordner für DMM (Definitive Mod Manager), optional mit ZIP-Datei.
> - Fügen Sie den Ordner in DMM hinzu und mounten Sie ihn dort.

DMM-Exporte enthalten die Texturdateien im Mod-Archiv. meta/0.pathc wird weggelassen, da DMM die Texturen beim Einbinden registriert.

**An DMM senden** schreibt denselben Mod direkt in den Mod-Ordner von DMM.

> [!NOTE]
> Wählen Sie beim ersten Mal den Ordner von DMM, der DMM.exe enthält, falls CDMW ihn nicht findet.

Aktivieren Sie den Mod dann in DMM und klicken Sie auf Mount.

1. Zu bestehender Mod hinzufügen erweitert ein ausgewähltes Paket.
1. Prüfe vor dem Export die enthaltenen Gegenstände und Dateien.

- Gegenstandspaket · .cdmw schreibt ein portables Paket, das die Identität des Gegenstands beibehält.

1. Fügen Sie es in der Mod-Verwaltung auf der Seite Mods hinzu und wählen Sie **An DMM senden**; DMM lädt es in das Spiel.

<a id="new_item_studio-9"></a>

### Fehlerbehebung

- Das erste Lesen der Archive, nachdem das Spiel oder eine Mod sie geändert hat, gleicht den zwischengespeicherten Archivkatalog mit den Indexdateien des Spiels ab.
- Auf einem langsamen Laufwerk kann das bis zu einer Minute dauern; spätere Lesevorgänge verwenden das Ergebnis wieder, bis sich die Archive erneut ändern.

- Ein Fehler beim ItemInfo-Layout kann nach einem Spielpatch auftreten, der Gegenstandsdatensätze ändert; kleine Patches erfordern nicht immer ein CDMW-Update.
- Prüfen Sie, ob Updates für CDMW und Gegenstandsmods verfügbar sind. „Fehlerbericht kopieren“ enthält die Quelltabelle und Details zum Lesevorgang.
- Ein unbekanntes Layout kann auch auf einen veralteten Mod oder beschädigte Daten hinweisen.

> [!NOTE]
> Meldet ein Import, dass die Gelenkpositionen der Ruhepose nicht zum Spiel-Rig passen, ist die Armatur des Modells nicht das Skelett der Vorlage.

1. Wählen Sie unter **Gewichte beim nächsten Import** die Option **Von Vorlage übertragen**, oder gewichten Sie das Modell auf das Rig aus **Rig als GLB exportieren…** und importieren Sie es erneut.

- Versionen vor 0.11.0-alpha.25 haben die Armatur ignoriert, daher kann ein Modell, das damals importiert wurde, jetzt abgelehnt werden.

- Meldet **Plan erstellen** nicht übernommene Änderungen, kehren Sie zum Modell- oder Effektschritt zurück und übernehmen Sie sie.
- Prüfen Sie bei fehlenden Texturen die Importabhängigkeiten.
- Lesen Sie bei fehlenden Ausgabeoptionen die Anforderungen des gewählten Managers.

> [!NOTE]
> Halten Sie Originalmodell, Arbeitsdateien, exportiertes Paket und Installationsbeleg getrennt, damit die Wiederherstellung nicht von der Vorschau abhängt.

#### Referenzen

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md)

[↑ Inhalt](#contents)

---

<a id="guide-model-library"></a>

## Modellbibliothek

<a id="model_library"></a>

- **Modellbibliothek** trennt die Suche nach wiederverwendbaren Modellen von der Archivprüfung.
- Scannen Sie konfigurierte Orte, prüfen Sie die verfügbare Vorschau und die Metadaten und wählen Sie dann aus.
- **In „Neuen Gegenstand erstellen“ verwenden** Das aufgelöste Modell wird in den geführten Autorenworkflow integriert.

- **Spiegeln** und **Lokal** wechseln zwischen dem Mirror-Katalog und Ihren eigenen Modellordnern. **Quellen** zeigt die Katalogeinstellungen oder Ordner der aktuellen Ansicht, und **Filter** fügt Lizenz-, Ersteller-, Format- und Spaltenfilter hinzu. Beide Bereiche lassen sich ausblenden.
- Verwenden Sie Filter und eine Vorschau, bevor Sie eine Quelle auswählen; die Bibliothek überschreibt keine mitgelieferten Assets im Hintergrund.
- Modelle, die heruntergeladen oder importiert werden müssen, werden aufgelöst, bevor Neuen Gegenstand erstellen den Modellierungsschritt öffnet.
- Platzierung, Materialprüfung, Ausgabeplanung und alle Entscheidungen bezüglich Archivänderungen verbleiben in Neuen Gegenstand erstellen.

#### Referenzen

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/model_library/README.md)

[↑ Inhalt](#contents)

---

<a id="guide-item-icons"></a>

## Icon-Ersteller

<a id="icon_creator"></a>

**Icon-Ersteller** Wandelt ein Quellbild mithilfe eines kompatiblen Archivziels als Format und Pfadautorität in ein Gegenstandssymbol-Asset um.

- Wählen Sie ein Bild aus oder senden Sie es ein, überprüfen Sie die Passform und verwenden Sie die Abmessungen des Zielsymbols und den DDS-Vertrag.
- Generieren Sie ein Ersatzpaket für ein vorhandenes Symbol oder lassen Sie Neuen Gegenstand erstellen das Ergebnis für eine neue Geräteidentität verwenden.
- Textur-Editor kann ein reduziertes Ergebnis direkt von seinem Modell an Icon-Ersteller senden. **Senden an** Menü.

#### Referenzen

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/item_icons/README.md)

[↑ Inhalt](#contents)

---

<a id="guide-mesh-editor"></a>

## Mesh-Editor

<details>
<summary>Dokumentationsübersicht</summary>

- [Mesh öffnen und bearbeiten](#mesh_editor-1)
- [Teile](#mesh_editor-2)
- [Ersatzmodelle importieren](#mesh_editor-3)
- [Materialexperimente](#mesh_editor-4)
- [Vertex-Parameter](#mesh_editor-5)
- [Erstellte Stoffprofile](#mesh_editor-6)
- [Haarwerkzeuge (Experimentell)](#mesh_editor-7)
- [Rig und Gewichte](#mesh_editor-8)
- [Formänderung und Anpassung](#mesh_editor-9)
- [Mesh-Bearbeitung abschließen](#mesh_editor-10)
- [Gespeicherte Entwürfe und erstellte Mods](#mesh_editor-11)
- [Mesh-Datei exportieren](#mesh_editor-12)
- [Mod erstellen](#mesh_editor-13)
- [Tastenkürzel](#mesh_editor-14)

</details>

<a id="mesh_editor"></a>

**Mesh-Editor** öffnet unterstützte Archive oder lokale Meshes im eingebetteten Rust/D3D12-Editor.

> [!NOTE]
> Ein fehlender oder inkompatibler Helfer blockiert die Bearbeitung und bietet „Wiederholen“ an.

<a id="mesh_editor-1"></a>

### Mesh öffnen und bearbeiten

- Wählen Sie „**Im Mesh-Editor öffnen**“ für ein unterstütztes PAC, PAM oder PAMLOD. Die importierte Geometrie verwendet die verfügbare Route **Free Edit**.
- Nutzen Sie Auswahl, Transformationen, Pinsel, Topologie, Bereinigung, Normalen, UVs, Ebenen und Morph & Refit, soweit aktiviert. Jedes deaktivierte Bedienelement erklärt seine Einschränkung.
- **Exact Game Asset** behält geschützte Quelldatensätze bei. **Free Edit** ermöglicht unterstützte Geometrieänderungen für eine neue validierte Ausgabe.
- Geometrieebenen funktionieren auch mit „Exakt“ für PAC-Dateien: Auswahl kopieren und Neue Ebene einfügen; beim Abschließen wird jede Kopie in das Spielteil geschrieben, aus dem sie stammt, nur in der höchsten Detailstufe. Eine Kopie muss innerhalb der Grenzen dieses Teils bleiben; PAM, PAMLOD und Archive Refit benötigen für neue Geometrie „**Freie Bearbeitung**“.
- **Ausgabe**, neben „**Mesh-Bearbeitung abschließen**“ und oben in Werkzeuge, zeigt den Weg, dem der Abschluss folgt. Öffnen Sie sie, um zwischen Exact und **Free Edit** zu wechseln, einen Paketordner für **Free Edit** zu wählen oder ein Paket in CDMW zu öffnen.
- Bearbeitungen und Rückgängig/Wiederholen bleiben in einer isolierten Sitzung, bis **Finish Edit Mesh** das Ergebnis validiert und veröffentlicht. Führen Sie die Validierung erneut durch, bevor Sie die geänderte Revision exportieren.

1. Mit **Orbit** navigieren Sie ohne Bearbeitung: Ziehen mit der rechten Maustaste dreht die Ansicht, mit der mittleren verschiebt sie; das Mausrad zoomt.

- **Fit** zeigt das ganze Mesh, **Frame Selected** die Auswahl.
- **Solid (Textured)** benötigt aufgelöste Materialien.
- **Solid + Wire**, **X-Ray**, **Normals**, **Bounds** und **Knochen** bieten Ansichten zur Prüfung.

- Sehr große Modelle mit vielen Materialien setzen ihre Materialien nur zusammen, solange sie in das Texturlimit von 768 MiB passen.
- Die übrigen Teile zeigen ihre einfachen Spieltexturen, und die Statuszeile nennt, wie viele Teile vereinfachte Materialien verwenden.

<a id="mesh_editor-2"></a>

### Teile

1. Öffnen Sie **Teile**, um **Farben pro Teil** und **Inselfarben** über beiden Listen zu finden.

- Diese Optionen stehen auch unter Ansichtsfenster > Anzeige und außerhalb von Formänderung und Anpassung zur Verfügung.
- Passende Farbfelder kennzeichnen Teile und Inseln; schalten Sie die aktive Farboption aus, um zur normalen Darstellung zurückzukehren.

- **Inselfarben** gilt in der Bearbeitungsansicht und lässt Auswahl, ausstehende Anpassungen, Texturen und Exporte unverändert.
- Neue lokale Geometrie bleibt grau, bis ihre Inseldaten aktualisiert werden.

- **Teile bei Hover öffnen** steht unter den Farboptionen in **Teile** und ist standardmäßig aus.
- Aktivieren Sie die Option, um die Liste beim Überfahren einer sichtbaren Oberfläche zu öffnen; gespeicherte Einstellungen bleiben erhalten.

1. Offene Listen markieren weiterhin passende Namen und scrollen sie ins Bild.

- Der gewählte Tab **Teile** oder **Mesh-Inseln**, die Auswahl und ausstehende Anpassungen bleiben erhalten.

- Bewege den Mauszeiger über einen Inselnamen in **Mesh-Inseln** oder Formänderung und Anpassung > Mesh-Inseln auswählen, um nur diese Insel im Ansichtsfenster hervorzuheben.
- Bewege den Zeiger über eine sichtbare Insel im Ansichtsfenster, um ihren Namen in den offenen Listen hervorzuheben und ins Bild zu scrollen.

1. Beim Verlassen verschwindet die Markierung.

- Auswahl und ausstehende Anpassungen bleiben unverändert; ausgeblendete Geometrie bleibt ausgeblendet.

- **Ansicht** verbirgt Geometrie nur in der Vorschau; **Mod** oder **Einschließen** steuern die Aufnahme in die Ausgabe.

1. Prüfen Sie das vorbereitete Ergebnis mit **Ausgabevorschau**.

- **Mesh-Inseln** erfasst nicht verbundene Bereiche eines Teils.

> [!NOTE]
> Nicht unterstützte Zuordnungen niedrigerer LODs verhindern den Ausschluss, statt zu erraten, welche Dreiecke verschwinden sollen.

<a id="mesh_editor-3"></a>

### Ersatzmodelle importieren

1. Mit **Import Replacement...** ersetzen Sie ein ganzes Archiv-Mesh oder ausgewählte Teile.

- Ordnen Sie jeden importierten Teil zu und wählen Sie Originalmaterialien oder importierte Materialien und Texturen.

- Importe behalten ihre dekodierte Größe und Position.
- **Fit** to Original ist optional; **Reset** Placement stellt die Importplatzierung wieder her.
- **Mod** bestimmt den Exportumfang; die Sichtbarkeit im Ansichtsfenster ist davon unabhängig.

> [!WARNING]
> - Meshes mit neutralem Erscheinungsbild zeigen eine Warnung „Experimentell“; Importe und die Mod-Auswahl sind ohne zusätzliche Aktivierung verfügbar.
> - Position, Maßstab oder Animation können im Spiel fehlerhaft sein.

Importe behalten ihre Platzierung; beim Export wird die neutrale Darstellungstransformation mit den übertragenen Skin-Gewichten umgekehrt.

> [!NOTE]
> Ungültige Geometrie und fehlende Abhängigkeiten blockieren weiterhin die Ausgabe.

- **Ausgabevorschau** zeigt das vorbereitete Ergebnis.
- Schließen Sie die Bearbeitung ab, validieren Sie und verwenden Sie **Mod erstellen**, um erforderliche Begleitdateien einzuschließen.
- Ersatzentwürfe speichern Geometrie, Teileauswahl, Materialien und Platzierung.

Die Ersetzung unterstützt jeweils eine geeignete PAC-, PAM- oder PAMLOD-Datei.

> [!NOTE]
> Entfernen Sie zuerst aktive Morph & Refit-Bindungen; nicht unterstützte Strukturen oder fehlende Abhängigkeiten verhindern **Apply**.

<a id="mesh_editor-4"></a>

<details>
<summary><strong>Materialexperimente</strong></summary>

1. Öffnen Sie **Teile** oben im Inspektor und wählen Sie dort Teile aus.
1. Wählen Sie **Zurück zum Inspektor** und öffnen Sie dann **Leuchten**, Transluzenz oder **Shader-Experimente** unter ihren eigenen Inspektor-Überschriften.

- Die **Teile**-Seite ersetzt den Inspektor, daher sind diese Abschnitte ausgeblendet, solange sie geöffnet ist.
- **Mesh-Inseln** ist ein eigener Reiter auf der **Teile**-Seite.
- Unterstützte Optionen hängen vom erfassten Quellshader und den Materialabhängigkeiten ab.

> **ℹ️ Info**
>
> Das Spiel zeigt auf transluzenten Teilen kein Leuchten.

1. **Anwenden** merkt die Änderung vor; Wiederherstellen und Rückgängig/Wiederholen stellen frühere Einstellungen wieder her.

- Beenden Sie und prüfen Sie die Bearbeitung und verwenden Sie **Mod erstellen**, um Materialbegleitdateien einzuschließen.

- **Teile** mit gemeinsamem Material-Wrapper benötigen übereinstimmende Einstellungen.
- Inkompatible Überschreibungen vor einem anderen Experiment wiederherstellen.
- Vorschauen nähern die Spielshader an; Brechung, Beleuchtung und Animation können im Spiel abweichen.

</details>

<a id="mesh_editor-5"></a>

<details>
<summary><strong>Vertex-Parameter</strong></summary>

1. **Mesh-Daten** > **Vertex-Parameter** öffnen und Vertices, Kanten, Flächen oder Teile wählen.
1. **Position**, **UV-Koordinaten**, **Normalen** und **Skin-Gewichte** prüfen, unterstützte Änderungen eingeben und **Anwenden** wählen, um den Stapel als einen Rückgängig-Schritt zu übernehmen.

- **Verwerfen** löscht ausstehende Eingaben.

> **ℹ️ Info**
>
> - Bearbeitung hängt von Format, LOD, Quellzuordnung und Ausgabeunterstützung ab.
> - Nicht unterstützte Kanäle bleiben schreibgeschützt; ein abgelehnter Stapel ändert keine Vertices.
> - UV1 und Vertex-Farben sind nicht bearbeitbar.
> - Skin-Gewichte benötigen ein unterstütztes exaktes PAC-LOD0-Layout und eine aufgelöste Knochenpalette; das separate Werkzeug Rig und Gewichte bleibt ausgeblendet.

</details>

<a id="mesh_editor-6"></a>

<details>
<summary><strong>Erstellte Stoffprofile</strong></summary>

**Vorschau**

1. **Mesh-Daten** > Stoff > Erstelltes Stoffprofil öffnen und eine erfasste Variante wählen.

> **ℹ️ Info**
>
> Profil in Vorschau verwenden lädt unterstützte Ausgangswerte; Vorschauregler ändern den Mod nicht.

**Bearbeiten**

1. Unter **Profil für Mod bearbeiten** die gemeinsame Zuordnungsgruppe und das Quellprofil wählen, dann die zu überschreibenden Rohwerte markieren.

- Profiländerung anwenden und **Profilzuordnung wiederherstellen** unterstützen Rückgängig/Wiederholen.

> **ℹ️ Info**
>
> Abschließen und **Mod erstellen** schließen das geklonte Profil, den Katalog und die Begleitdateizuordnung ein; ein einzelner PAC-Export kann diese Begleitdateien nicht enthalten.

> **ℹ️ Info**
>
> Die aktive Spielvariante wird nicht abgeleitet.

> **⚠️ Warnung**
>
> Profiländerungen erstellen keine Stoffführungen oder Knochenbindungen, und Vorschaubewegung belegt kein Verhalten im Spiel.

</details>

<a id="mesh_editor-7"></a>

<details>
<summary><strong>Haarwerkzeuge (Experimentell)</strong></summary>

> **⚠️ Warnung**
>
> Die Haarwerkzeuge für Kliff, Damiane und Oongka sind experimentell.

**Erstellen** beginnt auf einer leeren Kopfhaut zur Anpassung; **Bearbeiten** lädt eine vorhandene Frisur.

> **⚠️ Warnung**
>
> Haare und Bewegung wurden nicht im Spiel getestet und funktionieren möglicherweise nicht korrekt.

- **Draw** bietet **Freehand**, **Straight**, **Arc** und **Circle**.

1. Mit **Stroke smoothing**, **Bend**, **Follow scalp** und **Move reach** steuern Sie die Form.

- Mit Strg zeichnen Sie vorübergehend von der Kopfhaut weg; die Kollisionserkennung bleibt aktiv.

</details>

<a id="mesh_editor-8"></a>

<details>
<summary><strong>Rig und Gewichte</strong></summary>

> **ℹ️ Info**
>
> Rig und Gewichte ist vorübergehend in der Werkzeugleiste ausgeblendet.

Die Implementierung bleibt erhalten.

</details>

<a id="mesh_editor-9"></a>

### Formänderung und Anpassung

1. Beginnen Sie bei einem vorhandenen Gegenstand mit **Im Mesh-Editor öffnen**.
1. Laden Sie oder bestimmen Sie das Körpermodell als Treiber, laden Sie die Kleidungsstücke, wählen Sie deren Teile und binden Sie sie.
1. Prüfen Sie die Passform an Bündchen, Achseln, Gürteln und schmalen Verzierungen.
1. **Zurücksetzen** verwirft die Vorschau; **Backen** übernimmt sie.

- Refit verändert Geometrie, nicht Skelett oder Animation.

- **Backen** ist der letzte Schritt in Formänderung und Anpassung, nicht der Export.
- Nach **Backen** nennt der Bereich die nächsten Schritte: Wählen Sie oben rechts **Mesh-Bearbeitung abschließen** und danach auf der folgenden Seite **Mod erstellen**.
- Bei einer Ausgabe mit **Freie Bearbeitung** speichert Mesh-Bearbeitung abschließen stattdessen selbst das Paket.

- **Alle aktivierten Kleidungsstücke anpassen** beginnt bei neuen Einrichtungen mit 100 % Straffheit und behält ausdrücklich gewählte Einstellungen für Teile und Mesh-Inseln bei.
- Stofflagen bleiben getrennt; erkannte feste Accessoires und befestigte Schleifen behalten ihre Form.

1. Verwenden Sie Starre Komponente für nicht erkannte harte Details.

> [!NOTE]
> - Materialnamen allein bestimmen keine Steifigkeit.
> - Ausgeschlossene Flächen beeinflussen die Anpassung nicht.

1. **Zurücksetzen** verwirft die Vorschau; **Backen** übernimmt sie.

- Bei Kleidungsstücken aus dem Spielarchiv verwendet die **Anpassung** zusätzlich den Körper, für den sie gemacht wurden; er wird über ihr Skelett gefunden.
- Dieser Körper wird auf den aktuellen übertragen, und der Unterschied wird auf alle Lagen gemeinsam angewendet, sodass lockerer Faltenwurf, Lagenreihenfolge und starre Teile erhalten bleiben.
- Das Panel nennt den verwendeten Körper.

1. Schalten Sie „**Ursprungskörper verwenden**“ aus, um nur an den aktuellen Körper anzupassen.

> [!NOTE]
> Solange der Ursprungskörper verwendet wird, ändert die Straffheit nicht, wie eng der Stoff dem Körper folgt.

- Viele Outfits lassen Platz für darunter getragene Kleidung. „Zur Haut ziehen“ schließt bei Verwendung des Ursprungskörpers diesen Anteil der eigenen Lücke des Outfits zum Körper, bis hinunter zum eingestellten Abstand.
- Darüberliegende Lagen rücken mit, und Stoff, der deutlich vom Körper absteht, behält seinen Faltenwurf.
- Bei 0 %, der Voreinstellung, bleibt das Outfit wie gemacht.

> [!NOTE]
> Kann die **Anpassung** den Ursprungskörper nicht verwenden, nennt eine Zeile unter „**Alle aktivierten Kleidungsstücke anpassen**“ den Grund; diese **Anpassung** hat dann nur den aktuellen Körper verwendet.

- Diese **Anpassung** gibt Stoff nahe der Haut außerdem die Skin-Gewichte des aktuellen Körpers, sodass er sich mit diesem Körper bewegt statt mit dem, für den er gemacht wurde.

> [!NOTE]
> - Stoff, der frei von der Haut hängen soll, etwa ein Umhang neben dem Arm, behält seine eigenen Gewichte, und jedes starre oder kleine geschlossene Teil erhält einen einzigen Satz und verbiegt sich daher nicht.
> - **Teile**, deren Spieldatei keine neuen Gewichte speichern kann, behalten ihre eigenen, und die **Anpassung** nennt sie.

1. Schalten Sie „**Gewichte vom Körper übernehmen**“ aus, um die Gewichte des Outfits zu behalten.

- Bei voller Straffheit folgt der Stoff um die Taille den Körperkonturen, und flexible Gürtel passen sich darüber an.
- Stellen Sie Dolche und andere harte Teile auf Starre Komponente, damit sie ihrer angepassten Unterlage folgen, ohne sich zu verbiegen.

- Umgeschlagene Ränder behalten ihre ursprüngliche Breite, während sich der Stoff an den Körper und andere Schichten anpasst.
- Passende Materialnähte bleiben verbunden.
- Prüfen Sie vor „**Backen**“ alle Seiten; widersprüchliche Fixierungen können eine sichere Anpassung verhindern.

Die Neuanpassung erhält weiche Schattierung über Textur- und Materialnähte hinweg, ohne absichtlich harte Kanten abzurunden.

> [!NOTE]
> Sie fügt keine Polygone hinzu: Grobe Konturen und modellierte Falten können kantig bleiben.

Unpassende Formen müssen unter Umständen weiterhin manuell am Mesh bearbeitet werden.

- Kleine Kappen können mit einem größeren starren Zubehörteil im selben Teil verbunden bleiben, wenn ihre Inseleinstellungen übereinstimmen.
- Unterschiedliche Einstellungen, Körperbereiche oder Schutzmasken halten Inseln unabhängig.

- Große Anpassungen und Änderungen an Körperreglern können bis zu 90 Sekunden dauern.

1. Prüfen Sie vor Bake Manschetten, Achseln, Gürtel und feine Verzierungen; komplexe Falten können weiterhin manuelle Korrekturen erfordern.

- Machen Sie eine schlechte Übernahme rückgängig oder laden Sie vor einer erneuten Anpassung die Originalmeshes.

1. Beim Anpassen und Entfernen von Teilen ist folgende Reihenfolge zuverlässig: anpassen, prüfen, **Backen**, **Mesh-Bearbeitung abschließen**, dann **Nächsten Bearbeitungsdurchgang starten**.

- Schließen Sie unerwünschte Teile im nächsten Durchlauf aus und erstellen Sie die Mod.

> [!NOTE]
> Nicht unterstützte Topologie bleibt auch nach erneutem Öffnen nicht unterstützt.

- Körper und Kleidung behalten ihre getrennten ursprünglichen Archivpfade.

<a id="mesh_editor-10"></a>

### Mesh-Bearbeitung abschließen

> [!IMPORTANT]
> - Abschließen übernimmt eine geprüfte Revision in CDMW.
> - Es schreibt keinen Mod-Ordner und installiert kein Overlay.
> - Bei einem Mesh, das im Archiv-Browser geöffnet wurde, speichert es außerdem einen Entwurf, den Sie nach einem Neustart von CDMW fortsetzen können.
> - **Mod erstellen** kann diese Prüfung verwenden, bis eine weitere Bearbeitung die Revision ändert.
> - **Freie Bearbeitung** verwendet einen eigenen Paketexport.

- **Aktuelle Bearbeitung fortsetzen** setzt die übernommene Arbeitssitzung mit der Originalquelle als Referenz fort.

1. **Nächsten Bearbeitungsdurchgang starten** baut die übernommenen Spieldaten als neue Basis auf.

> [!NOTE]
> **Zum Archiv-Browser hinzufügen** erstellt **Bearbeitete Ergebnisse** für die aktuelle App-Sitzung; diese Einträge bleiben nach einem Neustart von CDMW nicht erhalten.

<a id="mesh_editor-11"></a>

### Gespeicherte Entwürfe und erstellte Mods

- Für ein im Archiv-Browser geöffnetes Mesh wird jedes Mal ein Entwurf gespeichert, wenn Sie **Mesh-Bearbeitung abschließen** wählen, damit Sie CDMW schließen und später weitermachen können.
- Änderungen, die im Editor noch offen sind, werden gespeichert, sobald Sie sie abschließen.
- **Mod erstellen** bewahrt den Bearbeitungsstand außerdem zusammen mit der Mod auf.

- Öffnen Sie **Entwürfe & Mods** über die Werkzeugliste. Auch **Frühere Arbeit fortsetzen...** im Mesh-Editor oder im Rechtsklickmenü eines Meshes im Archiv-Browser öffnet die Seite.
- Jede Zeile zeigt, wann der Eintrag gespeichert wurde, seinen Namen, die Spieldatei, ob es ein Entwurf oder eine erstellte Mod ist, den Bearbeitungsdurchgang und ob er zu den aktuellen Spieldateien passt.
- Wählen Sie eine Zeile und dann **Weiter bearbeiten**. CDMW wählt die Spieldatei im Archiv-Browser aus und stellt dann entfernte Teile, die Einrichtung von Formänderung und Anpassung und die angepasste Form wieder her.
- Wählen Sie im Mesh-Editor **Entwurf benennen...**, um dem geöffneten Entwurf einen Namen zu geben und sein Projekt auszuwählen. In **Entwürfe & Mods** können Sie unter Einzelheiten einen Namen, ein Projekt oder Ihre Notizen ändern; wählen Sie dann **Änderungen speichern**.
- Wählen Sie **Neues Projekt...**, um zusammengehörige Arbeiten zu gruppieren, und dann **In Projekt verschieben...**, um die ausgewählten Entwürfe und Mods hineinzulegen. Wenn Sie ein Projekt löschen, bleiben seine Entwürfe und Mods erhalten.
- Wählen Sie **Duplizieren...**, um einen Entwurf zu kopieren und eine Variante auszuprobieren, ohne das Original zu ändern.
- Wählen Sie **Löschen...**, um einen Entwurf zu entfernen. Bei einer erstellten Mod behält **Aus Liste entfernen...** den Mod-Ordner; mit **Ordner öffnen** können Sie ihre Dateien selbst löschen.
- Wählen Sie **Mod-Ordner hinzufügen...** für eine Mod, die mit einer früheren Version oder von jemand anderem erstellt wurde. **Weiter bearbeiten** öffnet ihr fertiges Mesh als neuen Bearbeitungsdurchgang, mit den Materialien, dem Skelett und den Texturen des Spiels.
- Neuen Gegenstand erstellen führt jedes .cdmw-Gegenstandspaket, das es schreibt, mit den Einstellungen auf, mit denen es geschrieben wurde. Wählen Sie das Paket aus und dann **Weiter bearbeiten**, um es in Neuen Gegenstand erstellen zu öffnen.
- Wählen Sie Gegenstandspaket hinzufügen... für eine .cdmw-Datei, die mit einer früheren Version oder von jemand anderem geschrieben wurde. **Weiter bearbeiten** stellt ihre Einstellungen dann aus dem Paket wieder her. Pakete anderer Werkzeuge, etwa Prefab- oder Texturpakete, werden aufgeführt, können aber nicht fortgesetzt werden.
- Bei einem Gegenstandspaket behält **Aus Liste entfernen...** die .cdmw-Datei und entfernt nur die gespeicherten Einstellungen.

- Wenn Sie eine Spieldatei öffnen, für die es schon Entwürfe gibt, fragt CDMW zuerst, noch bevor etwas geladen wird.

1. Wählen Sie Fortsetzen für den neuesten Entwurf, Neu beginnen, um die Spieldatei zu bearbeiten, oder **Entwurf auswählen...**, um einen anderen zu wählen.

- Ihre Entwürfe bleiben in jedem Fall erhalten.

- Wenn das Spiel die Datei geändert hat, seit die Arbeit gespeichert wurde, fragt CDMW nach, bevor es mit seiner gespeicherten Kopie der früheren Datei weitermacht.
- Der Verlauf für Rückgängig/Wiederholen wird nicht gespeichert.
- Ein wiederhergestellter älterer Speicherstand enthält eventuell nicht die neueste Bearbeitung.

<a id="mesh_editor-12"></a>

### Mesh-Datei exportieren

1. Öffnen Sie **Ausgabe** und wählen Sie Exportieren….
1. Wählen Sie GLB (.glb), FBX (.fbx) oder OBJ (.obj) und dann einen Dateinamen.

- GLB steht für die Bearbeitung geriggter Modelle an erster Stelle; OBJ enthält weder Armatur noch Gewichte.

1. Der Export speichert die aktuellen Änderungen und ihre CDMW-Begleitdateien, ohne die Bearbeitung abzuschließen.
1. Bewahren Sie die Dateien zusammen auf.

- Um eine bearbeitete Datei mit ihrer Begleitdatei zurückzuholen, wählen Sie Paket in CDMW öffnen... und dessen Ordner.
- Ein separater .gltf-Export ist nicht verfügbar.

1. Bewahren Sie für externe Bearbeitung die exportierte GLB-, FBX- oder OBJ-Datei zusammen mit den CDMW-Begleitdateien auf.

- Eine exakte Rückübernahme braucht stabile Vertex- und Gelenkidentitäten; topologieändernde Modifikatoren können sie ungültig machen.
- Erhalten Sie in Blender die _CDMW_VERTEX_ID-Attribute für GLB oder die CDMW_VERTEX_ID-UV-Ebene für FBX, exportieren Sie die vorgesehenen Meshes und die Armature und schließen Sie alle Knocheneinflüsse ein.

1. Folgen Sie den formatspezifischen Einstellungen im Leitfaden zum editierbaren Austausch.

<a id="mesh_editor-13"></a>

### Mod erstellen

- Build-Mod schreibt Pakete mit losen Dateien für DMM (Definitive Mod Manager).
- Andere Mod-Manager werden seit dem DLC-Update vom Oktober 2026 nicht unterstützt.

**Mod erstellen** enthält die erforderlichen erzeugten Begleitdateien.

> [!NOTE]
> Der Export einer einzelnen Mesh-Datei kann fehlen, wenn die Begleitdateien nicht mitgeführt werden können.

- Vorhandene Ausgabeordner und ZIPs werden nicht überschrieben.
- Prüfen Sie bei einem unklaren Ergebnis die fertige Ausgabe, bevor Sie es mit einem neuen Ziel erneut versuchen.

- Nach einer **Anpassung** lässt Build-Mod den Körper weg, an den das Outfit angepasst wurde, auch in einem späteren Bearbeitungsdurchgang.
- So ändert die Mod nur das Outfit, und andere Körper-Mods funktionieren weiter.
- Um auch deine Änderungen am Körper mitzuliefern, aktiviere **Körper einschließen** im Build-Mod-Fenster.

1. Öffnen Sie zur Exportprüfung die tatsächlich fertiggestellte Ausgabe samt Abhängigkeiten und vergleichen Sie eine bekannte Änderung.

> [!NOTE]
> Das Öffnen des Originalarchiveintrags oder Fortsetzen des laufenden Editors liest nicht die exportierten Bytes zurück.

- Vorschau und Paketprüfung bleiben von Tests im Spiel getrennt.

- **Mesh-Datei exportieren** schreibt eine separate neu erstellte Ressource.
- Archiv-Overlays sind deaktiviert, da sie mit dem DLC-Update nicht kompatibel sind.
- DMM-Archivgruppe schreibt das Mesh als Archivgruppe in einen Paketordner, den DMM über den Pfad bereitstellt; im Spiel wird nichts installiert. Frisuren werden immer so erstellt, zusammen mit ihrer Friseurauswahl.

1. Texturen zum Bearbeiten von Texturen verwenden; Haaraussehen hat außerdem eine eigene Übergabe zur DDS-Bearbeitung.
1. Neuen Gegenstand erstellen für eine neue Ausrüstungsidentität und Platzierung & Animationen für die Ausrüstungsplatzierung verwenden.

Mesh-Editor folgt der gewählten Oberflächensprache.

> [!NOTE]
> Die verfügbaren Werkzeuge hängen weiterhin vom Quellformat, der gewählten LOD und dem Ausgabeweg ab.

<a id="mesh_editor-14"></a>

### Tastenkürzel

- Klicken Sie zuerst in das Ansichtsfenster, damit der Editor Tasten empfängt.
- Tastenkürzel warten, während Sie in ein Textfeld tippen, und eine Taste bewirkt nichts, wo ihre Schaltfläche nicht verfügbar ist.

- Werkzeuge: Q Auswählen, G **Verschieben**, R **Drehen**, S **Skalierung**, Shift+G Greifen, Shift+S Glätten, I Aufblasen, P Zusammenziehen, Shift+W **Biegung**.
- Auswahl: 1, 2 und 3 wählen Scheitelpunkt, Kante und Fläche. B wählt Rechteck und C wählt Pinsel. A wählt alles aus, Alt+A hebt die Auswahl auf, Ctrl+I kehrt sie um und L wählt verbundene Elemente. Ctrl mit Plus oder Minus auf dem Ziffernblock vergrößert oder verkleinert die Auswahl. Shift+Z wechselt zwischen Sichtbar und **Röntgenansicht**.
- Halten Sie beim Auswählen Shift gedrückt, um hinzuzufügen; ein Shift-Klick schaltet ein Element um. Halten Sie Ctrl gedrückt, um abzuziehen. Die Einstellung Vorgang bleibt unverändert.
- **Ansicht**: F oder der Punkt auf dem Ziffernblock rahmt die Auswahl ein, Home passt das Mesh ein. Ziffernblock 1, 3 und 7 zeigen vorne, rechts und oben; mit Ctrl hinten, links und unten.
- Verlauf: Ctrl+Z macht rückgängig; Ctrl+Shift+Z oder Ctrl+Y stellt wieder her. Delete entfernt die Auswahl oder in den Haarwerkzeugen das ausgewählte Haar.
- Esc bricht eine Geste ab, schließt dann das vorderste schwebende Panel und kehrt dann zu **Umkreisen** zurück.

- Um eine Taste zu ändern, wählen Sie Tastenkürzel... im Ansichtsfenster oder in den Haarwerkzeugen.
- Klicken Sie auf ein Tastenkürzel und drücken Sie die neuen Tasten; Esc bricht ab, die Rücktaste entfernt es.
- Eine bereits belegte Taste wechselt zum neuen Befehl.
- Alle zurücksetzen stellt die Standardwerte wieder her.
- Seiten, die übrigen Auswahlformen, die Vorgangsoptionen und die Haarwerkzeuge haben anfangs keine Tasten.
- Änderungen bleiben für spätere Sitzungen erhalten.

#### Referenzen

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/README.md)
- [SHADER_CONTROLS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/SHADER_CONTROLS.md)

[↑ Inhalt](#contents)

---

<a id="guide-placement-and-animations"></a>

## Platzierung & Animationen

<a id="placement_studio"></a>

- **Platzierung & Animationen** ändert, wo ein Charakter eine Waffe trägt und welche Animationen dazugehören, und speichert das Ergebnis als Mod für DMM.
- Links ist die 3D-Ansicht; rechts befinden sich die Registerkarten **Lage**, **Animationen**, **Animation bearbeiten**, **Rüstung**, **Ihr Mod**, **Erweitert** und **Hilfe**.

**Eine Waffe an eine andere Körperstelle verschieben**

1. Wählen Sie **Charakter** und **Waffe** oben. Der passende Steckplatz wird automatisch gewählt.
1. Auf **Lage**, wählen Sie eine Stelle unter **Getragen an**. Die Waffe wird beim Wegstecken dorthin bewegt und erhält einen eigenen Befestigungspunkt, damit nichts anderes mitbewegt wird.
1. Festlegen **Anzeigen** bis **Weglegen**, probieren Sie Rüstung auf der Registerkarte **Rüstung** und drücken Sie **Clipping prüfen**.
1. Optional: auf der Registerkarte **Animationen**, wählen Sie **Animationen einer anderen Waffe verwenden…** , um eine Ziehanimation zuzuweisen, die die neue Stelle erreicht. Sie sehen vor jeder Änderung alle betroffenen Dateien und können das Ergebnis ansehen.

**Position oder Winkel fein abstimmen**

- **Lage > Feinabstimmung** zeigt bereits den Befestigungspunkt, der den Gegenstand so hält wie in der Ansicht. Verwenden Sie die **Verschieben** Schaltflächen und **Schritt**, geben Sie einen **Winkel**, oder wählen Sie **Verschieben**, **Drehen** oder **Neigung** und ziehen Sie in der Ansicht.
- Der Hinweis unter dem Punktnamen erklärt, was sich mitbewegt. Ein von mehreren Steckplätzen genutzter Befestigungspunkt kann nach einer Änderung nicht gespeichert werden, weil sich alle mitbewegen würden; verschieben Sie den Gegenstand mit **Getragen an** stattdessen.

**Eine Animation ändern oder neu erstellen**

1. Spielen Sie die Animation auf der Registerkarte **Animationen**, öffnen Sie **Animation bearbeiten** und wählen Sie **Laufende Animation bearbeiten**. **Neue Animation aus dieser Pose erstellen** erstellt stattdessen eine neue Animation aus der angezeigten Pose.
1. Wählen Sie einen **Knochen**, oder klicken Sie auf sein Gelenk in der Ansicht, bewegen Sie den Abspielkopf auf der Zeitleiste oben im Reiter und **Drehen** oder **Verschieben** Sie ihn. Jede Änderung setzt zu diesem Zeitpunkt einen Keyframe für diesen Knochen, zusätzlich zur Animation; zwischen Keyframes geht der Knochen sanft von einem zum nächsten über. Ziehen Sie einen Keyframe auf der Zeitleiste zu einem anderen Zeitpunkt oder entfernen Sie ihn per Rechtsklick.
1. Um eine Hand oder einen Fuß zu platzieren, verwenden Sie **Mit Hand oder Fuß ein Ziel erreichen**: **Verschieben** Sie die Hand oder den Fuß, und der Arm oder das Bein beugt sich, um sie dorthin zu bringen. **Hier fixieren** hält die Hand oder den Fuß an Ort und Stelle, etwa einen Fuß auf dem Boden oder eine Hand am Griff, bis zur Freigabe mit **Hier lösen**. Ist der Körper weiter entfernt, als der Arm oder das Bein reicht, streckt sich die Gliedmaße in Richtung des Zielpunkts.
1. Änderung **Geschwindigkeit** oder den verwendeten Animationsausschnitt, spielen Sie die Animation rückwärts ab, halten Sie die Endpose, ändern Sie die **Zurückgelegte Strecke**, **Links und rechts spiegeln**, oder übernehmen Sie einen Körperteil, etwa die Arme, aus der ausgewählten Animation auf der Registerkarte **Animationen**. Der Charakter zeigt jede Änderung sofort an.
1. **Eine weitere Animation anschließen** spielt die ausgewählte Animation aus dem Reiter **Animationen** direkt danach ab. Die beiden werden ineinander überblendet über die Dauer der **Überblendung**, und die Figur bewegt sich von der Endposition der ersten Animation aus in deren Blickrichtung weiter.
1. Zum Animieren in Blender wählen Sie **Für Blender exportieren…**, importieren Sie die .glb in Blender, animieren Sie die Gelenke, exportieren Sie glTF 2.0 mit der Animation und wählen Sie **Aus Blender importieren…**. **Knochen** werden anhand ihres Namens zugeordnet.
1. Prüfen **Ersetzt**, wo die zu ersetzende Spielanimation genannt wird, und wählen Sie dann **Zu „Ihr Mod“ hinzufügen**. Das Spiel fordert weiterhin diese Datei an und erhält die neue Bewegung; Kopien für die Ferne (LOD) werden nicht bearbeitet.

**Mod speichern**

1. Öffnen **Ihr Mod**. Jede Änderung wird verständlich beschrieben; entfernen Sie das Häkchen, um sie auszulassen, oder entfernen Sie die Änderung.
1. Geben Sie dem Mod einen Namen und wählen Sie **Direkt in den Mod-Ordner von DMM** oder **Ein Ordner meiner Wahl**, und drücken Sie dann **Als Mod speichern**.
1. Setzen Sie in DMM das Häkchen beim Mod und drücken Sie Mount. Die README.txt des Mods nennt die Prüfungen im Spiel.

> [!WARNING]
> **Erweitert** enthält alle Befestigungspunkte mit ihren Auswirkungen, neue Befestigungspunkte, Angetriebene Knochen (experimentell: Das Spiel liest diese Dateien möglicherweise nicht), Rig-Verhalten, die Umstellung von Aktionsdiagrammen und die genauen Dateiänderungen.

> [!WARNING]
> - **Experimentell:** Bearbeitete und neue Animationen, Ziel erreichen, Fixieren, Verbindungen und Timing-Anpassungen sowie Mods, die aus **Ihr Mod** gespeichert werden, wurden noch nicht im Spiel getestet.
> - Prüfen Sie das Ergebnis im Spiel, bevor Sie sich darauf verlassen.

Bei jedem Öffnen prüft die Registerkarte ihre Spieldateikopien gegen das installierte Spiel und erneuert sie nach einem Update.

> [!NOTE]
> - Änderungen von vor einem Update können nicht gespeichert werden.
> - Vorschauen und Prüfungen in diesem Werkzeug beweisen kein Verhalten im Spiel; testen Sie den Mod im Spiel.

#### Referenzen

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#placement--animations)

[↑ Inhalt](#contents)

---

<a id="guide-textures"></a>

## Texturen

<details>
<summary>Dokumentationsübersicht</summary>

- [Texturen](#workflow_overview)
- [Textur-Workflow-Anleitungen](#texture_workflow_guides)
- [Texturen: Bearbeiten](#texture_editor)
- [Texturen: Ersetzen](#replace_assistant)
- [Texturen: Umfärben](#texture_recolor)
- [Prüfen & Exportieren](#compare_review)
- [Workflow-Profile](#workflow_profiles)
- [Geordnete Regeln](#workflow_rules)
- [Gefundene Dateien](#workflow_matched_files)
- [DDS-Ausgabe und Staging](#dds_output)
- [Hochskalierung und Backends](#upscaling_backends)
- [Planerprofile](#workflow_planner_profiles)
- [Planerpfade](#workflow_planner_paths)

</details>

<a id="workflow_overview"></a>

### Texturen

**Texturen** behält dieselben Dokumente, Ebenen, den Verlauf, die Auswahl und die Bindungen an Original-DDS-Dateien in **Bearbeiten**, Ersetzen, Umfärben und Hochskalieren bei.

- **Bearbeiten**: Bilder hinzufügen oder ein vorhandenes Projekt öffnen, dann den Ebeneneditor verwenden.
- **Ersetzen**: Öffnen Sie einen Ordner mit extern bearbeiteten PNG/DDS-Dateien, ordnen Sie Originale automatisch zu und erstellen Sie eine Mod. **Ordner neu laden** aktualisiert den Stapel; Auswahl entfernen und Alles löschen verwalten ihn, ohne jede Datei zu bearbeiten.
- **Umfärben**: Mod-Ordner oder ZIP hinzufügen, Textur- oder unterstützte Materialfarbziele auswählen und eine Vorlage prüfen.
- **Hochskalieren**: Konfigurierten Original-DDS-Stammordner scannen oder aktuelle Assets verwenden, Ausgabepfade, Profile, Regeln und Backend einstellen und die Richtlinie prüfen.
- **Prüfen & Exportieren**: Export bearbeiteter Bilder, Ersetzungszuordnungen, Umfärbungspakete oder Hochskalierungsausgabe auswählen. Mehrdeutige Originale müssen ausdrücklich zugeordnet werden.

- Stapelaufträge bereiten ihre Ausgabe vor und übernehmen sie erst nach Erfolg.
- Bei Abbruch oder Fehler bleibt die vorherige Ausgabe erhalten.
- Diese Exportwege ändern weder Quellmods noch Spielarchive.

<a id="texture_workflow_guides"></a>

### Textur-Workflow-Anleitungen

#### DDS ohne Hochskalierung neu erstellen

1. Festlegen **Original-DDS-Stammordner**, **PNG-Stammordner**, und **Ausgabe-Stammordner**. Der mitgelieferte native DDS-Helfer wird automatisch ausgewählt.
1. Backend festlegen auf **Deaktiviert**.
1. Bearbeitete PNG-Dateien unter **PNG-Stammordner** unter Verwendung übereinstimmender relativer Pfade.
1. Verwenden Sie **Scannen**, dann **Vorschau Policy**, dann **Starten**.

#### Direkter NCNN-Upscale-Test

1. Konfigurieren Sie die ausführbare NCNN-Datei und den Modellordner.
1. Beginnen Sie nur mit Farbe/Benutzeroberfläche/emittierendem Inhalt oder weisen Sie den Dateien, die Sie testen möchten, genaue Pfadregeln zu.
1. Verwenden Sie einen bescheidenen Kachelwert, wenn der VRAM begrenzt ist. Wenn das Backend fehlschlägt, verringern Sie die Kachelgröße, bevor Sie Modelle ändern.
1. Im Vergleich überprüfen und erst dann den Filter erweitern.

#### Verwenden Sie Profile für einen gemischten Ordner.

1. **Erstellen** oder duplizieren Sie Workflow-Profile für sichtbare Farben, nur zur Beibehaltung technischer Karten und alle speziellen DDS-Ausgabeanforderungen.
1. Fügen Sie weitreichende globale Regeln für allgemeine Suffixfamilien oben hinzu.
1. Verwenden Sie **Gefundene Dateien** um genaue Pfadregeln für Ausnahmen im unteren Bereich zu erstellen.
1. Öffnen **Vorschau Policy** und bestätigen Sie die letzte Aktionsspalte vor der Ausführung.

<a id="texture_editor"></a>

### Texturen: Bearbeiten

**Texturen > Bearbeiten** bietet Ebenen, Masken, Auswahlen, Kanalsperren, Pinsel, Klonen/Heilen, Verwischen, Schärfen und Weichzeichnen.

- Beim Wechsel zu Umfärben oder Hochskalieren bleiben Sitzungen, Verlauf, Original-DDS und Zielzuordnungen erhalten.

1. Verwenden Sie **Prüfen & Exportieren** für DDS-, PNG-, Projekt- oder Ersetzungspaketausgabe.

- Übergaben an Icon Creator bleiben verfügbar.
- Einschränkungen für technische Maps gelten weiterhin.

<a id="replace_assistant"></a>

### Texturen: Ersetzen

1. Öffnen **Texturen > Ersetzen**.

- **Ordner öffnen** ersetzt den gemeinsamen Texturauftrag durch PNG/DDS-Dateien aus einem Ordner und seinen Unterordnern.
- **Ordner neu laden** liest diesen Ordner nach externen Änderungen erneut ein; **Dateien hinzufügen** fügt Dateien hinzu.
- Abgebrochene, fehlgeschlagene oder leere Ordnerimporte behalten den aktuellen Stapel bei.

1. Wählen Sie Zeilen für **Auswahl entfernen**, oder verwenden Sie **Alles löschen**.

- Kontrollkästchen bestimmen, welche Dateien exportiert werden.
- Vor dem Schließen vorhandener Editordokumente wird einmal nachgefragt; Quelldateien und frühere Pakete bleiben erhalten.

1. Unter **Originale automatisch zuordnen**, wählen Sie **Spielarchive** um das geladene Archiv abzugleichen, oder **Lokaler DDS-Ordner** und **Ordner auswählen...** um einen Ordner samt Unterordnern abzugleichen.

- Klicken Sie auf **Automatisch zuordnen** nach dem Hinzufügen von Originalen erneut.
- Die **Ausgewählte Datei** Zeile bietet **Lokale DDS auswählen...** und **Archiv-DDS auswählen...** um einer Ersetzung ein Original zuzuweisen.

Klären Sie fehlende oder mehrdeutige Originale, wählen Sie ein Paketprofil und erstellen Sie ein loses Ersetzungspaket.

> [!NOTE]
> Importierte Dateien werden nicht im Editor geöffnet.

**Im Editor öffnen** öffnet gezielt eine Textur; ihre aktuellen Änderungen bleiben für die Paketerstellung verfügbar.

<a id="texture_recolor"></a>

### Texturen: Umfärben

- **Texturen > Umfärben** akzeptiert einen losen Mod-Ordner oder eine ZIP-Datei.
- Die Ziele erscheinen in der gemeinsamen Asset-Liste.

1. Vorlage und Ziele auswählen, die Farbwirkung auf der gemeinsamen Zeichenfläche prüfen und bearbeitbare Texturen bei Bedarf unter **Bearbeiten** öffnen.

- Aktuelle Dokumentänderungen fließen in Umfärbungsvorschau und Export ein.
- Materialfarbziele behalten ihre Begleitdateizuordnung.

1. Verwenden Sie **Prüfen & Exportieren > Umfärbungspaket** zum Auswählen von Managerprofilen und Ausgabe.

- Quellen bleiben unverändert; erfolglose Aufträge behalten die vorherige Ausgabe.

<a id="compare_review"></a>

### Prüfen & Exportieren

**Prüfen & Exportieren** verwendet die ausgewählten Assets und den aktuellen Dokumentstand.

- **Bearbeitete Textur**: DDS oder PNG exportieren oder das Ebenenprojekt speichern.
- **Ersetzungszuordnungen**: öffnet den Reiter Ersetzen zum Importieren von Ordnern, Zuordnen von Originalen und Erstellen von Paketen. Wählen Sie mehrdeutige Zuordnungen ausdrücklich aus.
- **Umfärbungspaket**: Managerprofil und Ausgabeort für die aktuelle Umfärbungsvorlage auswählen.
- **Hochskalierungspaket**: Stapelfortschritt und Ausgabeeinstellungen prüfen.

- Die gemeinsame Zeichenfläche bietet Original- und geteilte Ansichten.

1. Exportergebnisse bleiben beim Moduswechsel verfügbar; fehlgeschlagene oder abgebrochene Stapelaufträge behalten frühere nutzbare Ausgaben.

<a id="workflow_profiles"></a>

### Workflow-Profile

<details>
<summary>Workflow-Profile</summary>

- **Workflow-Profile** sind wiederverwendbare benannte Override-Sets.
- Sie werden durch geordnete Regeln zugewiesen und überschreiben nur die von Ihnen ausgefüllten Felder.
- Leere Felder erben die aktuellen globalen Workflow-Einstellungen.

#### Ausgewählte Profilfelder

- **Name**: Anzeigename, der in der Regeltabelle verwendet wird und Tabelle mit übereinstimmenden Dateien.
- **Aktion**: Erzwingen Sie einen Aktionsmodus für übereinstimmende Dateien. `Planer erben` lässt den Planer entscheiden; `Hochskalieren und dann neu aufbauen`, `Aus PNG neu erstellen`, `Behalten Original`, und `Überspringen` Dieses Ergebnis erzwingen.
- **DDS-Format / DDS-Größe / Mipmaps**: Optionale DDS-Ausgabeüberschreibungen, die angewendet werden, nachdem die Datei abgeglichen wurde.
- **Direktes NCNN-Modell/Skalierung/Kachel / Zusätzliche Argumente / Nachkorrektur**: optionale Direct-NCNN-Überschreibungen pro Datei. Diese sind nur wichtig, wenn das ausgewählte Backend direkt ist **Real-ESRGAN NCNN**.

#### Starterprofile

- **Starter-Farbe/Albedo**: Batch-Upscale-Basislinie für sichtbare Farbstiltexturen.
- **Basis-Normalenkarte**: Preserve-First-Basislinie für Normalkarten.
- **Starter-Höhe/Verschiebung**: Preserve-First-Basislinie für skalare Höhen-/Verschiebungskarten.
- **Starter Spiegelnd**: Preserve-First-Basislinie für spiegelartige Skalarmasken.

- Die Starter sind als vernünftige Standardwerte gedacht, nicht als universelle „beste“ Antworten.
- Wenn eine Dateifamilie wirklich durch einen Neuaufbau oder direktes NCNN gepusht werden sollte, duplizieren Sie den Starter und erstellen Sie eine aggressivere Variante.

</details>

<a id="workflow_rules"></a>

### Geordnete Regeln

<details>
<summary>Geordnete Regeln</summary>

- **Geordnete Regeln** werden von oben nach unten ausgewertet mit **Letzte Übereinstimmung gewinnt**.
- Regeln für exakte Pfade und Glob-Muster verwenden dieselbe Liste.

#### Ausgewählte Regelfelder

- **Aktiviert**: deaktivierte Regeln bleiben in der Liste, werden aber ignoriert.
- **Treffer**: `Glob-Muster` entspricht Basisnamen oder relativen Pfadmustern; `Genauer Pfad` Zielt auf einen genauen Verwandten Pfad.
- **Muster**: der Glob oder exakte relative Pfad zum Abgleich.
- **Workflow-Profil**: Weist eines der oben genannten wiederverwendbaren Workflow-Profile zu.
- **Semantik**: Optionale manuelle Semantik Überschreibung wie zum Beispiel `normal:normal` oder `height:displacement`.
- **Planerprofil**: optionale Überschreibung des Verarbeitungsprofils, die Planerannahmen wie bevorzugte Komprimierung, Farbraum und Beibehaltungsverhalten ändert. Siehe [Planerprofile](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#workflow_planner_profiles).
- **Farbraum**: optionale Überschreibung des Farbraums auf Regelebene.
- **Alpha-Richtlinie**: optionale Überschreibung der Alpha-Verarbeitung auf Regelebene.
- **Planerpfad**: optionale Pfadüberschreibung, die dem Planer mitteilt, welche Zwischenroute er bevorzugen soll. Siehe [Planerpfade](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#workflow_planner_paths).

#### Autoren-Notizen

- Breite Familienregeln oben und einmalige Korrekturen für exakte Pfade unten platzieren.
- Verwenden Sie die [Gefundene Dateien](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#workflow_matched_files) Tabelle, wenn Sie ausgewählte Zeilen schnell in Zuweisungsregeln für genaue Pfade umwandeln möchten.
- Wenn Sie nicht sicher sind, überprüfen Sie das Ergebnis in **Vorschau Policy** vor der Ausführung **Starten**.

</details>

<a id="workflow_matched_files"></a>

### Gefundene Dateien

<details>
<summary>Gefundene Dateien</summary>

**Gefundene Dateien** ist eine Live-Tabelle für den aktuellen Workflow-Match-Satz: DDS-Dateien unter **Original-DDS-Stammordner** die auch mit dem aktuellen Ordner-/Dateifilter übereinstimmen.

#### Spalten

- **Pfad**: Relativer Pfad innerhalb des aktuellen Original-DDS-Stammverzeichnisses.
- **Semantik**: aktuell abgeleiteter oder überschriebener semantischer Typ/Subtyp.
- **Regel**: die letzte übereinstimmende geordnete Regel.
- **Arbeitsablauf**: das zugewiesene Workflow-Profil, falls vorhanden.
- **DDS-Ausgabe**: Zusammenfassung der effektiven DDS-Ausgabeüberschreibung.
- **NCNN**: Zusammenfassung der effektiven direkten NCNN für diese Datei.
- **Aktion**: endgültige geplante Aktion, nachdem Planer, Regel, Profil, Backend und Sicherheitslogik kombiniert wurden.

- **Profil zuweisen** erstellt neue Regeln für den genauen Pfad für die ausgewählten Zeilen.
- Da es sich bei geordneten Regeln um Siege im letzten Spiel handelt, werden diese einmaligen Zuweisungsregeln am Ende der aktuellen Regelliste angehängt.

</details>

<a id="dds_output"></a>

### DDS-Ausgabe und Staging

<details>
<summary>DDS-Ausgabe und Staging</summary>

> **ℹ️ Info**
>
> **DDS-Ausgabe** Definiert die globalen Wiederherstellungsstandardwerte für Dateien, die keine Workflow-Profil-Überschreibung erhalten.

- **Format**: Passen Sie das ursprüngliche DDS an oder erzwingen Sie ein unterstütztes natives DDS-Format.
- **Größe**: Neuaufbau auf PNG-Größe, Original-DDS-Größe oder eine benutzerdefinierte Größe.
- **Mipmaps**: Behalten Sie die ursprüngliche Anzahl bei, generieren Sie eine vollständige Kette, verwenden Sie einen einzelnen MIP oder erzwingen Sie eine benutzerdefinierte Anzahl.
- **DDS-Staging**: Bei Aktivierung mit einem Hochskalierungs-Backend konvertiert die App zunächst übereinstimmende DDS-Dateien in ein Staging-PNG-Stammverzeichnis, bevor das Backend ausgeführt wird.

- Workflow-Profile können diese pro Datei überschreiben.
- Aus diesem Grund sollte die DDS-**Ausgabe** als die globale Standardebene betrachtet werden, nicht immer als das Endergebnis.

</details>

<a id="upscaling_backends"></a>

### Hochskalierung und Backends

<details>
<summary>Hochskalierung und Backends</summary>

Die App unterstützt drei High-Level-Modi in **Hochskalierung**.

- **Deaktiviert**: Kein hochwertiges Backend. Der Workflow kann DDS weiterhin aus vorhandenen PNG-Eingaben neu erstellen.
- **Real-ESRGAN NCNN**: direktes In-App-Backend mit globalem Modell, Skalierung, Kachel, zusätzlichen Argumenten, Wiederholungs-/Fallback-Verhalten und optionaler Nachkorrektur.
- **chaiNNer**: externes kettenbasiertes Backend. Die Kette bleibt die Quelle der Wahrheit für das, was tatsächlich passiert.

#### Wichtige Hinweise

- Direct-NCNN-Überschreibungen pro Datei gelten nur, wenn das ausgewählte Backend direkt ist **Real-ESRGAN NCNN**.
- Automatische Texturregeln und Planerverhalten sind auch dann noch wichtig, wenn ein hochwertiges Backend aktiviert ist.
- **Ausführungszusammenfassung** ist die schreibgeschützte Preflight-Ansicht für aktuelle Quellen, Backend, Texturvoreinstellungen und Exportverhalten.
- **Vorschau Policy** ist die Planansicht pro Datei für den aktuellen Workflow-Match-Satz.

</details>

<a id="workflow_planner_profiles"></a>

### Planerprofile

<details>
<summary>Planerprofile</summary>

- **Planerprofil** ist ein Low-Level-Verarbeitungsprofil, das vom Planer verwendet wird.
- Es beeinflusst das bevorzugte Texturformat, den Farbraum, die Alpha-Richtlinie, den MIP-Hinweis, die zulässigen Pfadtypen und das „Zuerst bewahren“-Verhalten.

- `color_default`: sichtbare Farbtexturen. Bevorzugt sRGB-fähige Farbverarbeitung und Farbstil-MIP-Behandlung.
- `color_cutout_alpha`: sichtbare Texturen mit ausgeschnittenem Alpha, wobei die Alphaabdeckung sorgfältiger beibehalten werden sollte.
- `ui_alpha`: Sichtbare Texturen im UI-Stil mit Alpha.
- `normal_bc5`: Normalkarten. Linear, BC5-orientiert, Erhaltung zuerst.
- `scalar_bc4`: generische Einzelkanal-Skalar-/Maskendaten. Linear, BC4-orientiert, zuerst erhalten.
- `scalar_high_precision_bc4`: geeignete skalare technische Karten, die den hochpräzisen technischen Pfad anstelle des generischen sichtbaren PNG-Pfads verwenden können.
- `packed_mask_preserve_layout`: Masken und Antwortkarten für gepackte Kanäle. Zuerst beibehalten, um Kanaldrift zu vermeiden.
- `premultiplied_alpha_review_required`: vormultiplizierter Alpha-Inhalt, der manuell überprüft werden sollte.
- `float_or_vector_preserve_only`: Gleitkomma-, Vektor- oder andere präzisionsempfindliche technische Daten, die nur erhalten bleiben sollten.

In der Praxis verwenden Sie Workflow-Profile für das benutzerorientierte Stapelverhalten und Planerprofile nur, wenn Sie die technischen Annahmen des Planers für eine übereinstimmende Datei oder Dateifamilie ausdrücklich ändern müssen.

</details>

<a id="workflow_planner_paths"></a>

### Planerpfade

<details>
<summary>Planerpfade</summary>

**Planerpfad** wählt die Zwischenroute, die der Planer für eine übereinstimmende Datei bevorzugen sollte.

- `visible_color_png_path`: PNG-Pfad für sichtbare Farben: allgemeine 8-Bit-Bildzwischenstufe für farbähnliche Texturen.
- `technical_preserve_path`: Technischer Erhaltungspfad: lässt die Original-DDS unverändert, weil dem aktuellen Ablauf für diese Textur nicht vertraut wird.
- `technical_high_precision_path`: Technischer Hochpräzisionspfad: verwendet hochbittiefe PNG-Zwischendaten für geeignete skalare technische Texturen statt des allgemeinen Pfads für sichtbare Farben.

#### Backend-Verhalten

- **Backend deaktiviert**: Pfad mit sichtbarer Farbe wird aus aktuellen PNG-Eingaben neu erstellt. Der hochpräzise Pfad kann aus gültigen PNG-Daten mit hoher Bittiefe neu erstellt werden, sofern vorhanden.
- **Direktes Real-ESRGAN NCNN**: sichtbarer Farbpfad wird unterstützt. Der technische Hochpräzisionspfad wird in der aktuellen Tranche nicht unterstützt, daher hat die Beibehaltung des Verhaltens Vorrang, wenn dieser Pfad ausgewählt wird.
- **chaiNNer**: In der aktuellen Tranche wird nur dem Pfad für sichtbare Farben vertraut. Technische Konservierungs-/Hochpräzisionspfade bleiben zuerst erhalten.

1. Verwenden Sie Planerpfad-Überschreibungen sorgfältig.

- Technische Texturen erzwingen `visible_color_png_path` wird absichtlich als Option mit höherem Risiko behandelt.

</details>

#### Referenzen

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/texture_workflow/README.md)
- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/replace_assistant/README.md)

[↑ Inhalt](#contents)

---

<a id="guide-mod-management"></a>

## Mod-Verwaltung

<details>
<summary>Dokumentationsübersicht</summary>

- [Mod-Verwaltung](#mod_management)
- [Retrofit/Repackage](#mod_package_retrofit)
- [Mod-fertige Pakete und Ausgabe](#mod_packaging)

</details>

<a id="mod_management"></a>

### Mod-Verwaltung

- DMM (Definitive Mod Manager) lädt die Gegenstände von CDMW in das Spiel.
- Die Mod-Verwaltung führt eine Liste von .cdmw-Gegenstandspaketen und sendet sie als einen Mod an DMM.

1. Wählen Sie unter Mods Gegenstandspakete hinzufügen und wählen Sie die .cdmw-Dateien aus.
1. Wählen Sie die zu sendenden Pakete aus, oder wählen Sie keines aus, um alle zu senden, und wählen Sie **An DMM senden**. Wählen Sie beim ersten Mal den Ordner von DMM, der DMM.exe enthält, falls CDMW ihn nicht findet.
1. Aktivieren Sie in DMM den Mod namens CDMW items, klicken Sie auf Mount und starten Sie das Spiel aus DMM.

- Pakete, die vor der Einführung der Erweiterung .cdmw gespeichert wurden, enden auf .cditem.
- Sie werden weiterhin geladen und müssen nicht konvertiert werden.

- Erneutes Senden ersetzt CDMW items.

1. Behalten Sie alle Ihre CDMW-Gegenstände in diesem einen Mod: Ein DMM-Mod enthält vollständige Gegenstands- und Ladentabellen, daher ersetzen zwei solche Mods gegenseitig ihre Gegenstände.

- Jeder Gegenstand behält seine ID von einem Senden zum nächsten, damit Spielstände ihre Gegenstände wiederfinden; CDMW speichert die IDs im Ordner .cdmw im Spielordner.

Senden Sie die Gegenstände nach einem Spielupdate erneut.

> [!NOTE]
> Ein Paket, das mit einer inkompatiblen Spielabhängigkeit abgelehnt wird, muss zuerst in Neuen Gegenstand erstellen aktualisiert werden.

Ein DMM-Mod, der die Gegenstands- oder Ladentabellen ersetzt, kann die Gegenstände von CDMW verdecken.

<a id="mod_package_retrofit"></a>

### Retrofit/Repackage

- Das Umwandeln von Mods zwischen Mod-Managern wird nicht mehr angeboten.
- Seit dem DLC-Update vom Oktober 2026 schreibt CDMW Mods nur noch für DMM (Definitive Mod Manager) und neue Gegenstände zusätzlich als .cdmw-Pakete.

<a id="mod_packaging"></a>

### Mod-fertige Pakete und Ausgabe

- Build-Mod schreibt Pakete mit losen Dateien für DMM (Definitive Mod Manager).
- Andere Mod-Manager werden seit dem DLC-Update vom Oktober 2026 nicht unterstützt.

Die App hält die normale Workflow-Ausgabe und die modfähige Paketerstellung getrennt, sodass Sie die Ergebnisse überprüfen können, bevor Sie sie in einen Mod-Manager einfügen.

- **Ausgabe-Stammordner** ist der normale DDS-Ergebnisordner für Textur-Workflow.
- **Mod-bereiter Export** schreibt einen paketpräfixierten losen Baum mit `manifest.json` und optionale Manager-Metadaten, wenn dieser Exportmodus aktiviert ist.
- **Ziel-Mod-Manager**: Pakete werden für DMM geschrieben. Mesh-, Textur- und neue Gegenstandspakete haben unterschiedliche Strukturen und Kompatibilitätsgrenzen. Behalten Sie die erzeugte Ordnerstruktur und die Beschreibungsdateien bei; übertragen Sie Metadatenregeln nicht aus einem anderen Arbeitsablauf.
- **Textur-Ersetzer** ist normalerweise der sauberste Pfad für eine einmalige, modifizierbare Texturausgabe, da sie mit der bearbeiteten Datei und ihren Dateien beginnt stimmt mit dem Original überein.
- **Archiv-Browser** Patch-Workflows sind explizite, bestätigte Vorgänge mit Sicherungs-/Wiederherstellungsunterstützung, sofern implementiert. Sie sind nicht Teil des gewöhnlichen Browsens.

Empfohlene Vorgehensweise: in einen Überprüfungsordner einbauen, in Compare oder einem externen Viewer überprüfen, dann kopieren oder Ihren Mod-Manager auf den endgültigen Mod-Ready-Ordner verweisen.

#### Referenzen

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md#output-review-and-mod-management)

[↑ Inhalt](#contents)

---

<a id="guide-independent-item-packages"></a>

## Unabhängige Gegenstände

1. Name und Beschreibung bestimmen, was Spieler sehen.

- Automatische technische Kennungen vermeiden bekannte Kollisionen; Manuell ist eine erweiterte Wahl.
- Ein anderer Mod-Ordnername ändert Paketmetadaten, nicht die Gegenstandsidentität.
- Beim Aktualisieren eines vorhandenen unabhängigen Pakets muss dessen gewählte Paketidentität ausdrücklich erhalten bleiben.

1. Zu bestehender Mod hinzufügen erweitert ein ausgewähltes Paket.
1. Prüfe vor dem Export die enthaltenen Gegenstände und Dateien.

- Gegenstandspaket · .cdmw schreibt ein portables Paket, das die Identität des Gegenstands beibehält.

1. Fügen Sie es in der Mod-Verwaltung auf der Seite Mods hinzu und wählen Sie **An DMM senden**; DMM lädt es in das Spiel.

#### Referenzen

- [INDEPENDENT_ITEMS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/INDEPENDENT_ITEMS.md)
- [VIRTUAL_LOADER.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/VIRTUAL_LOADER.md)
- [INDEPENDENT_TEXTURES.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/INDEPENDENT_TEXTURES.md)

[↑ Inhalt](#contents)

---

<a id="guide-translations-and-text-search"></a>

## Übersetzungen / Textsuche

<details>
<summary>Dokumentationsübersicht</summary>

- [Übersetzungen](#translation_studio)
- [Textsuche](#text_search)

</details>

<a id="translation_studio"></a>

### Übersetzungen

- **Übersetzungen** ist der Spieltext-Arbeitsbereich für die Suche.
- `.paloc` Tabellen.
- Es behält eine Arbeitssprache und eine optionale Referenzsprache im Blick, während die Bearbeitungen bis zum Export getrennt bleiben.

1. Öffnen Sie vorhandene .paloc-Dateien ohne Spielinstallation oder laden Sie die aktuellen Sprachtabellen aus dem konfigurierten Spielordner.

- Der Export behält den ursprünglichen Archivpfad jeder Tabelle bei und bewahrt bei einem Fehler das bestehende Paket.

- Wählen Sie eine Sprache und optional eine Referenz, laden Sie sie und suchen Sie anschließend nach Schlüsseln und Text oder filtern Sie nach Gruppe.
- Doppelklicken Sie auf die Spalte „Text“, um sie zu bearbeiten. Hervorhebungen, Tooltips mit Originaltext, **Zeile zurücksetzen**, **Bearbeitet only**, und **Alles zurücksetzen** um den Änderungssatz eindeutig zu halten.
- Die optionale KI-Übersetzung mit eigenem Schlüssel ist in den Einstellungen verfügbar; für die normale manuelle Bearbeitung ist sie nicht erforderlich.
- Der Export speichert die bearbeitete Sprache als Mod für den ausgewählten unterstützten Manager. Die mitgelieferte Archivtabelle wird durch normale Bearbeitungen nicht verändert.

<a id="text_search"></a>

### Textsuche

**Textsuche** ist für die Suche nach Archiven oder losen Dateien in textähnlichen Assets wie `.xml`, `.json`, `.cfg`, `.lua`und ähnliche Formate.

- Suchen Sie mit Vorschau und syntaxfarbenem Übereinstimmungskontext.
- Arbeiten gegen Archivdaten oder lose Ordner.
- Im Pfadfilter passt normaler Text an jeder Stelle im Pfad. Mit \* oder ? als Platzhalter passt \*.xml auf Dateinamen und object/\* auf diesen Ordner in jeder Tiefe.
- Wenn Regex aktiviert ist, markieren ^ und $ den Anfang und das Ende jeder Zeile.
- Übereinstimmende Ergebnisse exportieren und dabei die Ordnerstruktur beibehalten.

#### Referenzen

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/text_search/README.md)

[↑ Inhalt](#contents)

---

<a id="guide-formats-and-research"></a>

## Format-Explorer / Recherche

<details>
<summary>Dokumentationsübersicht</summary>

- [Format-Explorer](#format_explorer)
- [Recherche](#research)

</details>

<a id="format_explorer"></a>

### Format-Explorer

**Format-Explorer** Die Funktion beantwortet die Frage, welches Spielformat vorliegt, wie weit der aktuelle Build darauf zugreifen kann und welches Workbench-Werkzeug den unterstützten Bearbeitungspfad besitzt.

- Suchen oder filtern Sie nach Dateierweiterung und Bereich oder zeigen Sie nur aktuell bearbeitbare Formate an.
- Wählen Sie eine Zeile aus, um deren Nachweise und verbleibende Einschränkungen zu lesen, anstatt die Statusfarbe als Nachweis zu verwenden.
- Werkzeugverknüpfungen verweisen direkt auf den zugehörigen Arbeitsbereich. Die Daten stammen aus demselben Fähigkeitsmanifest wie der Projektdekodierungsbericht, daher teilen sich die beiden Oberflächen eine gemeinsame Datenquelle.

<a id="research"></a>

### Recherche

Asset-Recherche untersucht die Texturen in der aktuell gefilterten Liste des Archiv-Browsers: wie sie sich zu Sets gruppieren, welchen Typ jede Textur hat, was auf sie verweist und wie Ihre neu erstellten Texturen im Vergleich zu den Originalen abschneiden.

> [!NOTE]
> Sie liest die Archive nur und ändert keine Spieldateien.

1. Laden Sie die Archive im Archiv-Browser und filtern Sie ihn auf die Dateien, die Sie untersuchen möchten.
1. Öffnen Sie Asset-Recherche unter Werkzeuge und klicken Sie auf **Research aktualisieren**. Textursets, Klassifizierungsprüfung, Wärmebild und Texturanalyse zeigen diesen Stand, bis Sie erneut aktualisieren; Referenzen sucht im aktuellen Archiv, und UI-Beschränkungen hat einen eigenen Scan.
1. Wählen Sie in der Registerkartenzeile eine Seite. Auf den meisten Seiten listet der Bereich Archivdateien rechts dieselben Dateien auf; wählen Sie eine aus, um sie in der Vorschau zu sehen. Klassifizierungsprüfung und Texturanalyse zeigen dort stattdessen eigene Details.

| Seite | Was sie zeigt | Was zu tun ist |
| --- | --- | --- |
| Textursets | Zusammengehörige Texturen, zu Sets gruppiert, und der Typ jeder Textur. | Wählen Sie ein Set aus und klicken Sie auf **Ausgewähltes Set extrahieren**, um seine Texturen und Sidecar-Dateien gemeinsam zu extrahieren. |
| Klassifizierungsprüfung | Texturen, die nicht sicher klassifiziert werden konnten, mit Vorschau und den Gründen für jeden Vorschlag. | Wählen Sie eine Beschriftung. Wählen Sie unter „Speichern für“ diese Datei, die unbekannten Dateien dieser Familie oder die unbekannten Dateien der ausgewählten Familien. „Entfernen aus“ löscht gespeicherte Beschriftungen wieder. |
| Referenzen | Materialien, Sidecar-Dateien und XML-Dateien, die auf eine Textur verweisen, oder die Texturen, die ein Material verwendet. | Klicken Sie unter Archivdateien auf **Referenzen finden** oder doppelklicken Sie auf eine Datei. Sie können auch einen Archivpfad eingeben und auf Lösen klicken. |
| UI-Beschränkungen | UI-Texturen, deren Bildschirmgröße durch ein GetRect-Feld im UI-XML des Spiels festgelegt ist. | Klicken Sie auf **Scannen Sie UI-Rect-Referenzen**. Wird nur eine solche Textur hochskaliert, wird sie im Spiel nicht größer. |
| Wärmebild | Wo sich Texturen häufen, sortiert nach Systembereich, Ordner und Paket. | Bewegen Sie den Mauszeiger über eine Zeile, um Beispielpfade zu sehen. |
| Texturanalyse | Mip-Ketten, Normal Maps und Speicherbudget Ihrer neu erstellten Texturen im Vergleich zu den Originalen. | Legen Sie unter Texturen beide DDS-Ordner fest, die Originale und Ihre neu erstellten Texturen, und aktualisieren Sie dann. Wählen Sie eine Zeile für Details oder exportieren Sie den Bericht als CSV oder JSON. |
| Notizen | Ihre eigenen Notizen und Schlagworte zu Archivdateien, Textsuche-Ergebnissen oder verglichenen Dateien. | Wählen Sie ein Ziel, schreiben Sie die Notiz und klicken Sie auf **Notiz speichern**. Notizen werden neben der EXE gespeichert. |

- Gespeicherte Beschriftungen bleiben auf diesem PC.
- Spätere Scans und die Texturrichtlinien für den Build verwenden sie wieder.

> [!WARNING]
> - Texturtypen und Referenzen stammen aus Dateinamen, Pfaden und Sidecar-Dateien.
> - Betrachten Sie sie als zu prüfende Hinweise, nicht als Beweis dafür, wie das Spiel eine Textur verwendet.

#### Referenzen

- [crimson-desert-research.md](https://github.com/Ratty123/CDMW-Full/blob/main/docs/crimson-desert-research.md)
- [archive_content_capabilities.v1.json](https://github.com/Ratty123/CDMW-Full/blob/main/schemas/archive_content_capabilities.v1.json)

[↑ Inhalt](#contents)

---

<a id="guide-settings-and-profiles"></a>

## Profil und Einstellungen

<details>
<summary>Dokumentationsübersicht</summary>

- [Profil und Einstellungen](#profile_settings)
- [Fenster & Layout](#window_layout)
- [Einstellungen, Dateien & Abhängigkeiten](#settings_files)

</details>

<a id="profile_settings"></a>

### Profil und Einstellungen

- **Profil > Profil exportieren** schreibt sowohl die Workflow-Konfiguration als auch einen vollständigen Einstellungs-Snapshot.
- Aktuelle Profile umfassen Pfade, Workflow-Regeln/-Profile, Mod-Paket-Metadaten, aktuelle Archiv-Browser-Steuerelemente, Aussehen, Sprache, Startwiederherstellung, Leistung, Archiv-Cache/Indizierungseinstellungen, 3D-Vorschau-Grafiksteuerelemente, Textur-Ersetzer-Optionen, Textur-Editor-Pinsel-/Werkzeugeinstellungen, Sicherheitsaufforderungen und gespeicherte Fenstergeometrie.

- Ein App-Profil ist ein App-weiter Schnappschuss, kein separates Profil pro Registerkarte. Es enthält Werkzeugeinstellungen und ein getrenntes Fensterlayout in dieser einen Profildatei.
- **Importieren Profile** stellt zuerst die Workflow-Konfiguration wieder her und lädt dann die gespeicherten App-Einstellungen in die Live-**Einstellungen**, den Textur-Ersatz und den Textur-Editor neu.
- **Import** lehnt eine Datei ab, die weder Konfigurationsfelder noch einen Einstellungs-Snapshot enthält, anstatt sie zu akzeptieren und Setzen Sie Ihr Setup leise auf die Standardeinstellungen zurück. Ein Profil, dessen Einstellungs-Snapshot leer ist, lässt die gespeicherten Einstellungen in Ruhe, anstatt sie zu löschen.
- Profile speichern keine geöffneten Archive, aktiven Dokumente oder Projektsitzungen pro Registerkarte.
- **Diagnose exportieren** enthält die gleiche Profilnutzlast sowie Protokolle, Cache-Zusammenfassungen, Kettenanalyse, Absturzkontext (sofern verfügbar), eine einfügbare Problemzusammenfassung, README, Lizenz und Hinweise von Drittanbietern. Berichte bleiben lokal, bis Sie sie exportieren und freigeben.

Die **Einstellungen** enthalten in der linken Liste fünf Seiten: **Einrichtung**, **Allgemein**, **Pfade**, **Leistung**, und **Darstellung**.

- **Einstellungen / Einrichtung** enthält die Initialisierung des Arbeitsbereichs, die Erkennung externer Werkzeuge und den Status der Hilfsprogramme zur Ressourcenerstellung.
- **Einstellungen / Allgemein** bündelt automatisches Laden von Archiven, Cache-Voreinstellung, Wiederherstellung des letzten Tabs, Bereinigungsbestätigungen, Diagnosekontext, ausführliche Archiv-Browser-Protokollierung und direkten Profilimport/-export. Archivfilter starten nach dem Programmstart neutral.
- **Einstellungen / Pfade** enthält Stammverzeichnisse für Arbeitsabläufe, Archivspeicherorte, Spiel-/Paketverzeichnisse und Extraktionsverzeichnisse.
- **Einstellungen / Leistung** Steuert Workload-Voreinstellungen, Archivlisten-Batching/Nutzung nativer Hilfsprogramme, optionale DDS-bezogene Indizierung, Vorschau-Caches und Vorschau-Paket-Caching.
- **Einstellungen / Darstellung** steuert Layout, gemeinsames Design, Speicherung der Bereichsgrößen, alle 14 integrierten Anwendungssprachen sowie importierte benutzerdefinierte Sprachdateien, Schriftarten, Dichte, Protokollfarben, Vorschaufarben und 3D-Grafikvorgaben. **Vorschaueinstellungen...** öffnet das vorhandene vollständige Fenster mit den Vorschaueinstellungen und verwendet dieselben aktiven Steuerelemente und gespeicherten Werte.

- Sprachexport schreibt eine JSON-Datei mit englischen Schlüsseln und übersetzten Werten.

1. Lassen Sie die Schlüssel unverändert, bearbeiten Sie nur die Werte und importieren Sie dann die Datei aus „**Einstellungen**/Darstellung“.

<a id="window_layout"></a>

### Fenster & Layout

1. Unter **Einstellungen** > Darstellung > Anordnung Kompakt oder Klassisch auswählen und neu starten.

Kompakt ist die Standardeinstellung; eine gespeicherte Layoutwahl bleibt erhalten.

Wählen Sie im Layout „Kompakt“ in der Seitenleiste Discord oberhalb von „Hilfe“, um die Einladung zur Community in Ihrem Standardbrowser zu öffnen.

<a id="settings_files"></a>

### Einstellungen, Dateien & Abhängigkeiten

Die App speichert ihre lokalen Einstellungen und den Archivcache neben dem Auschecken der ausführbaren Datei oder der lokalen Quelle.

- Die portable Windows-Datei heißt CDMW.exe.
- Die Version finden Sie unter Info oder in den Windows-Dateieigenschaften; die Einstellungsdatei heißt weiterhin CrimsonDesertModWorkbench.cfg.

- **Konfigurationsdatei**: `CrimsonDesertModWorkbench.cfg`
- **Archiv-Cache**: `workspace/cache`
- **README**: `README.md`
- **Lizenz**: `LICENSE`
- **Hinweise von Drittanbietern**: `THIRD_PARTY_NOTICES.md`

#### Externe Anforderungen

- **cd-texture-dx.exe** ist gebündelt und für die DDS-Vorschau, die DDS-zu-PNG-Konvertierung und den Vergleich erforderlich Vorschau und DDS-Neuerstellung.
- **Real-ESRGAN NCNN** und **chaiNNer** sind optionale Backends.

#### Referenzen

- [Microsoft DirectXTex-Projekt](https://github.com/microsoft/DirectXTex)
- [chaiNNer-Downloadseite](https://chainner.app/download/)
- [Real-ESRGAN NCNN Vulkan](https://github.com/xinntao/Real-ESRGAN-ncnn-vulkan)
- [Crimson Desert-Entpacker](https://www.nexusmods.com/crimsondesert/mods/62)

[↑ Inhalt](#contents)

---

<a id="guide-troubleshooting-and-reporting"></a>

## Fehlerbehebung und Grenzen

<a id="troubleshooting"></a>

- **Nativer DDS-Helfer fehlt**: DDS-Vorschau und Neuaufbau stoppen mit einem expliziter Native-Backend-Fehler. Überprüfen Sie Folgendes: `cd-texture-dx.exe` wurde neben der App gepackt.
- **Fehlende NCNN-Modelle**: direktes NCNN erfordert eine gültige ausführbare Datei und Übereinstimmung `.param` / `.bin` Modelle.
- **Keine passenden PNG-Ausgaben**: Wenn das ausgewählte Backend keine verwendbare PNG-Ausgabe erzeugt, muss bei der DDS-Neuerstellung nichts konvertiert werden.
- **Falsche Kettenpfade**: Hartcodierte Kettenpfade können dazu führen, dass die Kette aus dem falschen Verzeichnis liest oder in das falsche Verzeichnis schreibt.
- **Helligkeits- oder Detaildrift**: Ausgaben sorgfältig vergleichen, ein anderes Modell testen oder direkte NCNN-Nachkorrektur ändern.
- **Archivvorschau-Grenzwerte**: ungewöhnliche DDS-Layouts und sehr große Archivscans sind immer noch Best-Effort-Fälle.
- **Technisch Texturen**: Die Preserve-First-Behandlung ist immer noch die sicherere Standardeinstellung für Normalen, Masken, gepackte Kanäle, Vektoren und andere präzisionsempfindliche Karten Karten.

<a id="dds-raw-preview"></a>

### Rohbytes statt einer DDS-Vorschau

`Showing raw stored bytes because the decoded preview path failed.`

- Diese Warnung kann bei DDS-Einträgen im Archiv-Browser erscheinen, wenn die normale Dekodierung der Vorschau fehlschlägt.
- CDMW zeigt dann die gespeicherten Archivbytes statt des dekodierten Bildes an.
- Es handelt sich um eine Warnung zum Ersatzverfahren, nicht um einen nummerierten Fehlercode.
- Sie allein beweist nicht, dass die DDS-Datei beschädigt ist.

1. Öffnen Sie Einzelheiten für den ausgewählten Eintrag.
1. Kopieren Sie die vollständige Fehlerzeile einschließlich des Textes nach dem Doppelpunkt. `Decoded preview failed: ...`
1. Geben Sie in Ihrem Bericht den vollständigen Pfad des Archiveintrags, das Paket, die CDMW-Version und die Aktion an, die die Warnung ausgelöst hat.

Der zugrunde liegende Fehler kann die Archivdekomprimierung, die Rekonstruktion einer partiellen DDS-Datei oder das native DDS-Hilfsprogramm betreffen.

> [!NOTE]
> Richten Sie den nächsten Schritt nach diesem Fehler aus; die Warnung zum Ersatzverfahren nennt keine allgemeingültige Lösung.

`Readable strings from the first 128.0 KB of binary data:`

Dies sind druckbare Textfragmente aus Binärdaten, nicht der Dekodierungsfehler.

> [!NOTE]
> Unleserliche Zeichenfolgen lassen keinen Rückschluss auf die Ursache zu.

`String scan truncated to keep the preview responsive.`

Die Suche endet nach den ersten 128 KB, damit die Vorschau reaktionsfähig bleibt.

> [!NOTE]
> Das bedeutet nicht, dass die DDS-Datei selbst abgeschnitten ist.

Benannte Fehler und Warnungen finden Sie in der [Fehlercode-Bibliothek](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#error_code_library).

### Problem melden

- **Problem melden** befindet sich unter Unterstützen Sie mich in der Seitenleiste und auch unter Hilfe.
- Nenne installierte Version, genaue Aktion, Schritte zur Wiederholung, erwartetes und tatsächliches Ergebnis sowie relevante Spiel- oder Managereinstellungen.
- Bereite Diagnoseentwurf und Screenshots vor und prüfe sie vor dem Senden.
- Berichte gehen in einen separaten privaten Posteingang; halte Beweislinks privat.

#### Referenzen

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#privacy-and-support)
- [SECURITY.md](https://github.com/Ratty123/CDMW-Full/blob/main/SECURITY.md)

[↑ Inhalt](#contents)

---

<a id="guide-error-code-library"></a>

## Fehlercode-Bibliothek

<details>
<summary>Dokumentationsübersicht</summary>

- [Fehlercode-Bibliothek](#error_code_library)
- [Archivfehlermeldungen](#error_messages_archive)
- [Dateiformat-Fehlermeldungen](#error_messages_formats)
- [Mesh- und Bearbeitungsfehlermeldungen](#error_messages_mesh)
- [Materialfehlermeldungen](#error_messages_materials)
- [Texturfehlermeldungen](#error_messages_textures)
- [Fehlermeldungen bei der Gegenstandserstellung](#error_messages_items)
- [Platzierungs- und Animationsfehlermeldungen](#error_messages_placement)
- [Paket- und Wiederherstellungsfehlermeldungen](#error_messages_packages)
- [Fehlermeldungen zu unabhängigen Gegenständen und dem Loader](#error_messages_independent)
- [Übersetzungs- und Anbieterfehlermeldungen](#error_messages_translations)
- [Einstellungs- und Startfehlermeldungen](#error_messages_settings)
- [Fehlermeldungen zu Aufnahmen und Forschung](#error_messages_capture)
- [Weitere Anwendungsfehlermeldungen](#error_messages_other)
- [Windows- und externe Werkzeugfehler](#external_errors)

</details>

<a id="error_code_library"></a>

### Fehlercode-Bibliothek

Der vollständige Meldungsindex liegt in den unten verlinkten Dateien dieses Wikis, da GitHub die darstellbare Textmenge einer Seite begrenzt. Die Dateien enthalten jede erfasste Meldung, ihre Quelle und die zugehörige Abhilfegruppe. Die JSON-Datei ist für Suchwerkzeuge und KI-Assistenten gedacht.

[Vollständiger Meldungsindex (JSON)](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/index.json#sha256=f247d24f324b974a671d5c38830ab5b1c2a91da8c8abdc8886d7aa743ed93364)

Suchen Sie nach dem genauen Code aus der Meldung, dem Live-Protokoll oder dem Diagnosebericht. Groß- und Kleinschreibung sind relevant. Derselbe Code kann unterschiedliche Details haben; bewahren Sie die vollständige Meldung und den auslösenden Vorgang auf.

Diese Bibliothek umfasst benannte CDMW-Fehler, Validierungsbefunde und Diagnosecodefamilien des dokumentierten Quellstands. Einige registrierte Codes sind reserviert und erscheinen möglicherweise nicht in jeder Version. Beliebigen Windows-Fehlern, Prozessrückgabewerten oder Fehlern anderer Mod-Manager werden keine CDMW-Bedeutungen zugewiesen.

Diagnosetexte werden für die Suche unverändert zitiert, einschließlich englischer Meldungen. Geschweifte Klammern kennzeichnen zur Laufzeit eingesetzte Werte oder eine Codefamilie. Die begleitenden Hinweise sind übersetzt. Quellverweise zeigen die für die Prüfung verantwortliche Komponente; die installierte Version kann vom derzeit veröffentlichten Quellcode abweichen.

Beachten Sie den Schweregrad im tatsächlichen Bericht: error, fatal und blocker stoppen üblicherweise den betroffenen Vorgang; warning verlangt eine Prüfung; info und erfolgreiche Aufnahmezustände sind keine Fehler. Ein veraltetes Ergebnis wird normalerweise verworfen, um neuere Arbeit zu schützen. Eine erfolgreiche Prüfung beweist weder Aussehen noch Spielverhalten oder Spielstandkompatibilität.

Prüfen Sie vor einem erneuten Schreibversuch das Ziel und den Wiederherstellungsbericht. Bewahren Sie Originaleingabe und Sicherungen auf. Umgehen Sie keine Sicherheitsablehnung, löschen Sie keine Wiederherstellungsdateien und installieren Sie Mods nicht wiederholt neu, nur um einen Code zu beseitigen. Bleibt die Ursache unklar, verwenden Sie „Problem melden“ mit Code, vollständigen Details, CDMW-Version, gewähltem Manager und Reproduktionsschritten.

Der Meldungsindex enthält Fehler ohne Code, Prüfverweigerungen, Warnungen sowie native und Hilfsprogrammdiagnosen. Suchen Sie auch nach einem charakteristischen Teil der Meldung. Klammern und Prozentplatzhalter stehen für Laufzeitwerte wie Pfade, Zahlen oder vorgelagerte Fehler; Sie müssen diese Zeichen nicht eingeben.

Jede Gruppe nennt mögliche Ursachen und Abhilfen, danach die Meldungen und ihre verantwortlichen Quelldateien. Eine Ursache ist ein Anhaltspunkt, keine allein durch den Wortlaut bewiesene Diagnose. Befolgen Sie genauere Hinweise in der tatsächlichen Fehlermeldung. Gleiche Meldungen können aus unterschiedlichen Werkzeugen stammen.

Die Quellprüfung umfasst Anwendungs-Python, Funktionswerkzeuge und eigene Rust-, C++- und .NET-Hilfsprogramme. Unit-Tests, Entwicklungs-Testumgebungen, generierte Dateien und eingebundene Fremdbibliotheken sind ausgenommen. Ein Eintrag kann zu einem optionalen Hilfsprogramm oder einem geschützten Pfad gehören, den Ihre installierte Version nicht verwendet.

Manche Fehler enthalten nur eine zur Laufzeit übergebene Ausnahme, Betriebssystemmeldung, Anbieterantwort oder Unterprozessausgabe. Ihre möglichen Texte bilden keine endliche CDMW-Liste. Die Hinweise zu externen Fehlern erklären, wie Sie die Quelle bestimmen und die benötigten Diagnosedetails bewahren.

- [Archivfehlermeldungen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#error_messages_archive)
- [Dateiformat-Fehlermeldungen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#error_messages_formats)
- [Mesh- und Bearbeitungsfehlermeldungen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#error_messages_mesh)
- [Materialfehlermeldungen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#error_messages_materials)
- [Texturfehlermeldungen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#error_messages_textures)
- [Fehlermeldungen bei der Gegenstandserstellung](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#error_messages_items)
- [Platzierungs- und Animationsfehlermeldungen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#error_messages_placement)
- [Paket- und Wiederherstellungsfehlermeldungen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#error_messages_packages)
- [Fehlermeldungen zu unabhängigen Gegenständen und dem Loader](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#error_messages_independent)
- [Übersetzungs- und Anbieterfehlermeldungen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#error_messages_translations)
- [Einstellungs- und Startfehlermeldungen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#error_messages_settings)
- [Fehlermeldungen zu Aufnahmen und Forschung](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#error_messages_capture)
- [Weitere Anwendungsfehlermeldungen](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#error_messages_other)
- [Windows- und externe Werkzeugfehler](https://github.com/Ratty123/CDMW-Full/wiki/Deutsch#external_errors)

<a id="errors-native_tools"></a>

<details>
<summary><strong>Kennungen nativer Hilfsprogramme und Funktionswerkzeuge</strong></summary>

Diese Kennungen stammen aus nativen Hilfsprogrammen, Texturaufträgen und Funktionsprüfungen. Ein Enum-Name oder numerischer nativer Status benennt die meldende Komponente; er ist keine Windows-Fehlernummer. Lesen Sie die zugehörige Meldung und den passenden Meldungsabschnitt zu Ursachen und Abhilfe. Prüfen Sie bei fehlenden Berichten oder fehlgeschlagener Veröffentlichung Hilfsprogrammausgabe und endgültiges Ziel vor einem erneuten Versuch.

**`ArchiveError::Cancelled`**

- [Abgebrochene Vorgänge](#errors-recovery-cancelled)
- `operation cancelled`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::CountOverflow`**

- [Ressourcen- und Formatgrenzen](#errors-recovery-limits)
- `archive table count is not representable`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::DecodedSize`**

- [Ungültige oder unvollständige Dateidaten](#errors-recovery-format)
- `decoded entry size mismatch: expected {expected}, actual {actual}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::EmptyPath`**

- [Keine verarbeitbaren Inhalte](#errors-recovery-empty)
- `virtual path is empty for entry {0}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::EntryTooLarge`**

- [Ressourcen- und Formatgrenzen](#errors-recovery-limits)
- `archive entry exceeds configured limit ({actual} > {limit} bytes)`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::IndexTooLarge`**

- [Ressourcen- und Formatgrenzen](#errors-recovery-limits)
- `archive index exceeds configured limit ({actual} > {limit} bytes)`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::InvalidArchiveRoot`**

- [Ungültige Werte oder Auswahl](#errors-recovery-input)
- `invalid archive root: {0}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::InvalidPathOffset`**

- [Ungültige Werte oder Auswahl](#errors-recovery-input)
- `invalid virtual path record at offset {0}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::InvalidPayloadIndex`**

- [Ungültige oder unvollständige Dateidaten](#errors-recovery-format)
- `payload index {payload_index} is outside the PAZ table`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::Io`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)
- `I/O error: {0}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::Lz4`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)
- `LZ4 block failed: {0}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::PartialDds`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)
- `Partial DDS reconstruction failed: {0}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::PathCycle`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)
- `virtual path parent cycle at offset {0}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::PathLimit`**

- [Ressourcen- und Formatgrenzen](#errors-recovery-limits)
- `virtual path exceeds configured depth or byte limit`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::PayloadRange`**

- [Ungültige oder unvollständige Dateidaten](#errors-recovery-format)
- `payload range is outside {path}: offset={offset}, size={size}, file={file_size}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::SourceChanged`**

- [Geänderter oder veralteter Zustand](#errors-recovery-stale)
- `source file changed during read: {0}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::SparseDds`**

- [Ungültige oder unvollständige Dateidaten](#errors-recovery-format)
- `Sparse DDS reconstruction failed: {0}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::TooManyEntries`**

- [Ressourcen- und Formatgrenzen](#errors-recovery-limits)
- `archive contains {actual} entries, exceeding configured limit {limit}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::Truncated`**

- [Ungültige oder unvollständige Dateidaten](#errors-recovery-format)
- `archive index is truncated while reading {0}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::UnsupportedCompression`**

- [Nicht unterstützte Vorgänge](#errors-recovery-unsupported)
- `unsupported archive compression type {0}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::UnsupportedEncryption`**

- [Nicht unterstützte Vorgänge](#errors-recovery-unsupported)
- `unsupported archive encryption type {0}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`CDMW_ARCHIVE_BUFFER_TOO_SMALL`**

- [Ressourcen- und Formatgrenzen](#errors-recovery-limits)
- `CDMW_ARCHIVE_BUFFER_TOO_SMALL = 5`

**Quelle**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_ARCHIVE_FORMAT_ERROR`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)
- `CDMW_ARCHIVE_FORMAT_ERROR = 3`

**Quelle**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_ARCHIVE_INVALID_ARGUMENT`**

- [Ungültige Werte oder Auswahl](#errors-recovery-input)
- `CDMW_ARCHIVE_INVALID_ARGUMENT = 1`

**Quelle**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_ARCHIVE_IO_ERROR`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)
- `CDMW_ARCHIVE_IO_ERROR = 2`

**Quelle**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_ARCHIVE_UNSUPPORTED`**

- [Nicht unterstützte Vorgänge](#errors-recovery-unsupported)
- `CDMW_ARCHIVE_UNSUPPORTED = 4`

**Quelle**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_FULL_ARCHIVE_BUFFER_TOO_SMALL`**

- [Ressourcen- und Formatgrenzen](#errors-recovery-limits)
- `CDMW_FULL_ARCHIVE_BUFFER_TOO_SMALL = 5`

**Quelle**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_FULL_ARCHIVE_FORMAT_ERROR`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)
- `CDMW_FULL_ARCHIVE_FORMAT_ERROR = 3`

**Quelle**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_FULL_ARCHIVE_INVALID_ARGUMENT`**

- [Ungültige Werte oder Auswahl](#errors-recovery-input)
- `CDMW_FULL_ARCHIVE_INVALID_ARGUMENT = 1`

**Quelle**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_FULL_ARCHIVE_IO_ERROR`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)
- `CDMW_FULL_ARCHIVE_IO_ERROR = 2`

**Quelle**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_FULL_ARCHIVE_UNSUPPORTED`**

- [Nicht unterstützte Vorgänge](#errors-recovery-unsupported)
- `CDMW_FULL_ARCHIVE_UNSUPPORTED = 4`

**Quelle**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_MESH_AUTHORITY_REJECTED`**

- [Ungültige Werte oder Auswahl](#errors-recovery-input)
- `CDMW_MESH_AUTHORITY_REJECTED = 2`

**Quelle**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_BUFFER_TOO_SMALL`**

- [Ressourcen- und Formatgrenzen](#errors-recovery-limits)
- `CDMW_MESH_INTERACTION_BUFFER_TOO_SMALL = 9`

**Quelle**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_BUSY`**

- [Dateien in Verwendung](#errors-recovery-locked)
- `CDMW_MESH_INTERACTION_BUSY = 7`

**Quelle**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_INTERNAL_ERROR`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)
- `CDMW_MESH_INTERACTION_INTERNAL_ERROR = 11`

**Quelle**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_INVALID_ARGUMENT`**

- [Ungültige Werte oder Auswahl](#errors-recovery-input)
- `CDMW_MESH_INTERACTION_INVALID_ARGUMENT = 1`

**Quelle**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_INVALID_SIZE`**

- [Ungültige Werte oder Auswahl](#errors-recovery-input)
- `CDMW_MESH_INTERACTION_INVALID_SIZE = 2`

**Quelle**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_INVALID_STATE`**

- [Ungültige Werte oder Auswahl](#errors-recovery-input)
- `CDMW_MESH_INTERACTION_INVALID_STATE = 8`

**Quelle**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_REJECTED`**

- [Ungültige Werte oder Auswahl](#errors-recovery-input)
- `CDMW_MESH_INTERACTION_REJECTED = 10`

**Quelle**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_REVISION_MISMATCH`**

- [Geänderter oder veralteter Zustand](#errors-recovery-stale)
- `CDMW_MESH_INTERACTION_REVISION_MISMATCH = 6`

**Quelle**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_SESSION_EXISTS`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)
- `CDMW_MESH_INTERACTION_SESSION_EXISTS = 5`

**Quelle**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_SESSION_NOT_FOUND`**

- [Fehlende Dateien oder Ressourcen](#errors-recovery-missing)
- `CDMW_MESH_INTERACTION_SESSION_NOT_FOUND = 4`

**Quelle**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_UNSUPPORTED_VERSION`**

- [Einstellungen, Schemata und Versionen](#errors-recovery-configuration)
- `CDMW_MESH_INTERACTION_UNSUPPORTED_VERSION = 3`

**Quelle**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`EmbeddedWindowError::InvalidParentHandle`**

- [Ungültige Werte oder Auswahl](#errors-recovery-input)
- `embedded parent HWND is invalid`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_win32_embed/src/lib.rs)

**`EmbeddedWindowError::UnexpectedWindowHandle`**

- [Ungültige Werte oder Auswahl](#errors-recovery-input)
- `the created window is not a Win32 window`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_win32_embed/src/lib.rs)

**`EmbeddedWindowError::UnsupportedPlatform`**

- [Nicht unterstützte Vorgänge](#errors-recovery-unsupported)
- `embedded child windows are supported on Windows only`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_win32_embed/src/lib.rs)

**`EmbeddedWindowError::WindowHandleUnavailable`**

- [Fehlende Dateien oder Ressourcen](#errors-recovery-missing)
- `the created window has no native HWND`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_win32_embed/src/lib.rs)

**`EvidenceError::DestinationExists`**

- [Vorhandene oder widersprüchliche Ausgabe](#errors-recovery-conflict)
- `destination already exists; refusing non-atomic replacement: {0}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_evidence/src/lib.rs)

**`EvidenceError::InvalidDestination`**

- [Keine verarbeitbaren Inhalte](#errors-recovery-empty)
- `destination has no usable file name: {0}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_evidence/src/lib.rs)

**`EvidenceError::Io`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)
- `I/O error: {0}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_evidence/src/lib.rs)

**`EvidenceError::Json`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)
- `JSON error: {0}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_evidence/src/lib.rs)

**`FormatError::EmptyGeometry`**

- [Keine verarbeitbaren Inhalte](#errors-recovery-empty)
- `no validated renderable geometry was found`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::InvalidHeader`**

- [Ungültige oder unvollständige Dateidaten](#errors-recovery-format)
- `mesh header is invalid`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::InvalidIndex`**

- [Ressourcen- und Formatgrenzen](#errors-recovery-limits)
- `mesh contains an out-of-range triangle index`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::InvalidMagic`**

- [Nicht unterstützte Vorgänge](#errors-recovery-unsupported)
- `mesh container magic is unsupported`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::InvalidSkeleton`**

- [Ungültige Werte oder Auswahl](#errors-recovery-input)
- `PAB skeleton hierarchy is invalid: {0}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::NonFiniteGeometry`**

- [Ungültige oder unvollständige Dateidaten](#errors-recovery-format)
- `mesh contains non-finite decoded geometry`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::ParDecompression`**

- [Ungültige oder unvollständige Dateidaten](#errors-recovery-format)
- `compressed PAR section failed to decompress: {0}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::ResourceLimit`**

- [Ressourcen- und Formatgrenzen](#errors-recovery-limits)
- `mesh table exceeds configured resource limits`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::Truncated`**

- [Ressourcen- und Formatgrenzen](#errors-recovery-limits)
- `{0} input is too small or truncated`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::UnsupportedExtension`**

- [Nicht unterstützte Vorgänge](#errors-recovery-unsupported)
- `unsupported mesh extension`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::UnsupportedLayout`**

- [Nicht unterstützte Vorgänge](#errors-recovery-unsupported)
- `unsupported or ambiguous mesh layout: {0}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`HairError::Cancelled`**

- [Abgebrochene Vorgänge](#errors-recovery-cancelled)
- `Hair preparation cancelled`

**Quelle**: [`hair.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/hair.rs)

**`HairError::Invalid`**

- [Ungültige Werte oder Auswahl](#errors-recovery-input)
- `Invalid hair authoring state: {0}`

**Quelle**: [`hair.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/hair.rs)

**`InteractionError::Busy`**

- [Dateien in Verwendung](#errors-recovery-locked)
- `another modal operator already owns pointer input`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::InvalidShape`**

- [Ungültige Werte oder Auswahl](#errors-recovery-input)
- `selection shape contains invalid coordinates`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::InvalidTransition`**

- [Ungültige Werte oder Auswahl](#errors-recovery-input)
- `operator transition is invalid`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::Mesh`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)
- `mesh operation failed: {0}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::ShapeLimit`**

- [Ressourcen- und Formatgrenzen](#errors-recovery-limits)
- `selection shape exceeds the retained-point limit`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::StaleSnapshot`**

- [Geänderter oder veralteter Zustand](#errors-recovery-stale)
- `interaction snapshot is stale`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`LoaderError::Busy`**

- [Dateien in Verwendung](#errors-recovery-locked)
- `the bounded loader queue is busy`

**Quelle**: [`loader.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/loader.rs)

**`LoaderError::Disconnected`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)
- `the loader worker is no longer available`

**Quelle**: [`loader.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/loader.rs)

**`MaterialSidecarError::InvalidEncoding`**

- [Ungültige oder unvollständige Dateidaten](#errors-recovery-format)
- `material sidecar is not valid UTF-8`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`MaterialSidecarError::ResourceLimit`**

- [Ressourcen- und Formatgrenzen](#errors-recovery-limits)
- `material sidecar exceeds the {MATERIAL_SIDECAR_MAX_BYTES}-byte resource limit`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`MeshError::EmptyOperation`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)
- `operation has no eligible elements`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::InvalidSource`**

- [Ungültige Werte oder Auswahl](#errors-recovery-input)
- `source document contains an invalid vertex or face`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::Invariant`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)
- `topology invariant failed: {0}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::MissingLod`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)
- `source document has no editable LOD`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::ResourceLimit`**

- [Ressourcen- und Formatgrenzen](#errors-recovery-limits)
- `resource limit exceeded`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::StaleHandle`**

- [Geänderter oder veralteter Zustand](#errors-recovery-stale)
- `stale or missing element handle`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`OracleError::Cancelled`**

- [Abgebrochene Vorgänge](#errors-recovery-cancelled)
- `export cancelled`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::CountOverflow`**

- [Ressourcen- und Formatgrenzen](#errors-recovery-limits)
- `resource count is not representable`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::DestinationExists`**

- [Vorhandene oder widersprüchliche Ausgabe](#errors-recovery-conflict)
- `output already exists: {0}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::Evidence`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)
- `evidence error: {0}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::Io`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)
- `I/O error: {0}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::Json`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)
- `JSON error: {0}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`RenderError::Device`**

- [Grafik- und Renderingfehler](#errors-recovery-gpu)
- `wgpu device request failed: {0}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::GpuFault`**

- [Grafik- und Renderingfehler](#errors-recovery-gpu)
- `GPU rendering stopped: {0}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::InvalidOverlay`**

- [Ungültige Werte oder Auswahl](#errors-recovery-input)
- `overlay line geometry is invalid: {0}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::InvalidSnapshot`**

- [Ungültige Werte oder Auswahl](#errors-recovery-input)
- `draw snapshot material ownership is invalid: {0}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::NoAdapter`**

- [Grafik- und Renderingfehler](#errors-recovery-gpu)
- `no Direct3D 12 adapter is available`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::ResourceLimit`**

- [Grafik- und Renderingfehler](#errors-recovery-gpu)
- `draw snapshot exceeds GPU index limits`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::Surface`**

- [Grafik- und Renderingfehler](#errors-recovery-gpu)
- `window surface creation failed: {0}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::SurfaceFormat`**

- [Keine verarbeitbaren Inhalte](#errors-recovery-empty)
- `window surface has no supported format`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::SurfaceFrame`**

- [Grafik- und Renderingfehler](#errors-recovery-gpu)
- `surface frame failed: {0}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::Texture`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)
- `DDS texture upload failed: {0}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`ReplayError::Interaction`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)
- `interaction failed: {0}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_replay/src/lib.rs)

**`ReplayError::InvalidOrdinal`**

- [Fehlende Dateien oder Ressourcen](#errors-recovery-missing)
- `replay references an element ordinal that does not exist`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_replay/src/lib.rs)

**`ReplayError::Mesh`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)
- `mesh operation failed: {0}`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_replay/src/lib.rs)

**`SessionError::InvalidManifest`**

- [Ungültige Werte oder Auswahl](#errors-recovery-input)
- `CDMW session manifest is invalid: {0}`

**Quelle**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`SessionError::InvalidPayload`**

- [Ungültige oder unvollständige Dateidaten](#errors-recovery-format)
- `CDMW session payload is invalid: {0}`

**Quelle**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`SessionError::Io`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)
- `CDMW session IO failed: {0}`

**Quelle**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`SessionError::Json`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)
- `CDMW session JSON failed: {0}`

**Quelle**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`SessionError::Protocol`**

- [Einstellungen, Schemata und Versionen](#errors-recovery-configuration)
- `CDMW session protocol failed: {0}`

**Quelle**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`TextureError::InvalidDimensions`**

- [Ungültige Werte oder Auswahl](#errors-recovery-input)
- `DDS dimensions or mip count are invalid`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::InvalidHeader`**

- [Ungültige oder unvollständige Dateidaten](#errors-recovery-format)
- `DDS magic or header size is invalid`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::InvalidPixelPayload`**

- [Ungültige oder unvollständige Dateidaten](#errors-recovery-format)
- `RGBA8 pixel payload length does not match the requested DDS dimensions`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::ResourceLimit`**

- [Ressourcen- und Formatgrenzen](#errors-recovery-limits)
- `DDS payload exceeds the {DDS_MAX_PAYLOAD_BYTES}-byte resource limit`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::Truncated`**

- [Fehlende Dateien oder Ressourcen](#errors-recovery-missing)
- `DDS header is missing or truncated`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::TruncatedPayload`**

- [Ungültige oder unvollständige Dateidaten](#errors-recovery-format)
- `DDS mip payload is truncated`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::UnsupportedDecode`**

- [Nicht unterstützte Vorgänge](#errors-recovery-unsupported)
- `DDS format is not supported for CPU material composition`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::UnsupportedUpload`**

- [Grafik- und Renderingfehler](#errors-recovery-gpu)
- `DDS format or resource kind is not supported for direct 2D GPU upload`

**Quelle**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`accepted`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)

**Quelle**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`access_denied`**

- [Zugriff verweigert](#errors-recovery-permission)

**Quelle**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`animation_family_mismatch`**

- [Ausgabe- und Veröffentlichungsfehler](#errors-recovery-write)
- `{operation.operation_id} would write {command.game_path}, which is in the {family} family — not one of this equipment unit's target families ({', '.join(scope.allowed_animation_families)})`
- `{path} belongs to the {family} family, which is not one of the selected equipment unit's target families ({', '.join(sorted(allowed_families))})`

**Quelle**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`animation_out_of_scope`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)
- `{operation.operation_id} would replace {command.game_path}, which its own animation target allowlist does not name`
- `{path} would be replaced but is not in the operation's animation target allowlist`

**Quelle**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`atomic_publication_failed`**

- [Ausgabe- und Veröffentlichungsfehler](#errors-recovery-write)

**Quelle**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`case_left_behind`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)
- `{link.part_name} ({link.role}) stays on its old socket while {unit.primary_part} moves; the two may separate or snap`

**Quelle**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`case_not_handled`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)
- `{unit.primary_part} moves but its {link.role} {link.part_name} was not, and no exception was confirmed`

**Quelle**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`descriptor_file_out_of_scope`**

- [Ausgabe- und Veröffentlichungsfehler](#errors-recovery-write)
- `{path} changed but is not a descriptor file the selected operation may write`

**Quelle**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`descriptor_out_of_scope`**

- [Ungültige Werte oder Auswahl](#errors-recovery-input)
- `{operation.operation_id} changed {command.target}, which its own allowlist does not name ({', '.join(scope.allowed_descriptor_parts) or 'nothing'})`
- `{part} changed but is not part of the selected operation (allowed: {', '.join(sorted(allowed_parts)) or 'none'})`

**Quelle**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`destination_unrecorded`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)
- `This placement operation did not record its destination socket, so the orientation zone check could not run`

**Quelle**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`donor_risk`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)

**Quelle**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`foreign_command`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)
- `{operation.operation_id} carries commands from {', '.join(sorted(stray))}`

**Quelle**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`invalid_decode_request`**

- [Nicht unterstützte Vorgänge](#errors-recovery-unsupported)
- `unsupported output pixel type: {output_pixel_type}`

**Quelle**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`invalid_encode_request`**

- [Ungültige Werte oder Auswahl](#errors-recovery-input)

**Quelle**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`invalid_path`**

- [Ungültige Werte oder Auswahl](#errors-recovery-input)

**Quelle**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`invalid_png_input`**

- [Ungültige Werte oder Auswahl](#errors-recovery-input)

**Quelle**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`invalid_report_json`**

- [Ungültige Werte oder Auswahl](#errors-recovery-input)

**Quelle**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`io_error`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)

**Quelle**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`large_replacement`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)
- `{len(changed.animation_paths)} animation files would be replaced`

**Quelle**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`locked`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)

**Quelle**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`missing`**

- [Fehlende Dateien oder Ressourcen](#errors-recovery-missing)

**Quelle**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`missing_input`**

- [Fehlende Dateien oder Ressourcen](#errors-recovery-missing)
- `PNG input does not exist: {request.input_path}`

**Quelle**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`missing_job_results`**

- [Fehlende Dateien oder Ressourcen](#errors-recovery-missing)
- `native report omitted {len(missing_jobs)} requested job(s)`

**Quelle**: [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`missing_report`**

- [Fehlende Dateien oder Ressourcen](#errors-recovery-missing)

**Quelle**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`missing_report_items`**

- [Fehlende Dateien oder Ressourcen](#errors-recovery-missing)

**Quelle**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`model_mismatch`**

- [Ungültige Werte oder Auswahl](#errors-recovery-input)
- `The selected operations belong to different characters: {', '.join(sorted(models))}`
- `{operation.operation_id} is scoped to {operation.scope.model} but its equipment unit belongs to {unit.model}`

**Quelle**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`native_decode_failed`**

- [Ungültige oder unvollständige Dateidaten](#errors-recovery-format)
- `native texture decode item failed`

**Quelle**: [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`native_helper_missing`**

- [Fehlende oder inkompatible Hilfsprogramme](#errors-recovery-helper)

**Quelle**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`native_item_failed`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)

**Quelle**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`nonzero_returncode`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)

**Quelle**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`operation_conflict`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)

**Quelle**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`orientation_unreviewed`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)
- `The aim for {', '.join(sorted(borrowed_aims))} was borrowed or authored by hand and has not been marked reviewed`

**Quelle**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`orientation_zone_mismatch`**

- [Ungültige Werte oder Auswahl](#errors-recovery-input)
- `{command.target} hangs on {destination} ({want_zone}) but is aimed by {child}, which belongs to the {have_zone}`

**Quelle**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`overwrite_rejected`**

- [Vorhandene oder widersprüchliche Ausgabe](#errors-recovery-conflict)
- `output exists and overwrite=false: {request.output_path}`

**Quelle**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`path_too_long`**

- [Ressourcen- und Formatgrenzen](#errors-recovery-limits)

**Quelle**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`placement_missing`**

- [Fehlende Dateien oder Ressourcen](#errors-recovery-missing)
- `{operation.operation_id} is a placement operation but records no route change, so nothing would move`

**Quelle**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preparation_blocked`**

- [Ungültige Werte oder Auswahl](#errors-recovery-input)
- `The operation contains blocked preparation checks`

**Quelle**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preparation_invalid`**

- [Ungültige Werte oder Auswahl](#errors-recovery-input)
- `The operation preparation record is invalid`

**Quelle**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preparation_mismatch`**

- [Ungültige oder unvollständige Dateidaten](#errors-recovery-format)
- `The operation payload differs from its reviewed preparation`

**Quelle**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preparation_source_changed`**

- [Geänderter oder veralteter Zustand](#errors-recovery-stale)
- `Preparation source changed; refresh and prepare the operation again: {path}`

**Quelle**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preview_deferred_by_environment`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)

**Quelle**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`shared_socket_modified`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)
- `{socket_name} is used by {', '.join(users)} and was changed in place; clone it and reroute only this operation's rows`

**Quelle**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`socket_file_out_of_scope`**

- [Ausgabe- und Veröffentlichungsfehler](#errors-recovery-write)
- `{operation.operation_id} changed {command.game_path}, which its own allowlist does not name`
- `{path} changed but is not a socket file the selected operation may write`

**Quelle**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`undefined_socket`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)
- `{command.target}.{command.field_name} points at {command.text}, which no packaged file defines`

**Quelle**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`unknown_operation`**

- [Ungültige Werte oder Auswahl](#errors-recovery-input)
- `Operation {oid} is not in the session history, so it cannot be packaged`

**Quelle**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`unsafe_dds_input`**

- [Unerwartete oder weitergegebene Fehler](#errors-recovery-internal)

**Quelle**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

</details>

<a id="errors-archive"></a>

<details>
<summary><strong>Archivvorgänge</strong></summary>

Diese Codes stammen vom Archivprozess, seiner Verbindung zu CDMW oder der Katalogwiederherstellung. Der betroffene Lese-, Such- oder Exportvorgang stoppt; ein Fehler allein bedeutet kein beschädigtes Archiv. Prüfen Sie den gemeldeten Pfad und die Phase. Beenden Sie konkurrierende Dateivorgänge, prüfen Sie Zugriff und freien Speicher und versuchen Sie es erneut. Scannen Sie nach Spiel- oder Mod-Updates die aktuellen Quellen erneut. Verwenden Sie bei fehlenden oder inkompatiblen Hilfsprogrammen eine vollständige, zusammenpassende CDMW-Ausgabe. Wiederholte Abstürze, Protokollfehler oder Zeitüberschreitungen benötigen den kopierten Fehlerbericht.

**`backend_incompatible`**

- Das Archivhilfsprogramm oder seine Bibliothek passt nicht zu dieser Version oder Architektur. Verwenden Sie zusammenpassende Komponenten.

**Quelle**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`backend_unavailable`**

- `The standalone archive backend is unavailable.`

**Quelle**: [`controller.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/controller.py), [`filter_workers.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/filter_workers.py), [`scan_lifecycle.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/scan_lifecycle.py)

**`client_shutdown`**

- `Archive backend request stopped during application shutdown.`

**Quelle**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`dispatch_failed`**

- CDMW konnte die Archivanfrage nicht senden. Prüfen Sie die zugehörige Ausnahme und versuchen Sie es nach Wiederherstellung der Verbindung erneut.

**Quelle**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`duplicate_request`**

- `The request id is already active.`

**Quelle**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`file_sharing`**

- [Dateien in Verwendung](#errors-recovery-locked)

**Quelle**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`invalid_archive`**

- Der native Leser hat das Archivformat abgelehnt. Prüfen Sie, ob Index- und Datendateien zusammengehören; dieser Code allein beweist keine Beschädigung.

**Quelle**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`invalid_data`**

- Der Hintergrundprozess hat Daten mit unerwarteter Struktur gefunden. Bewahren Sie die Eingabe auf und fügen Sie die Details einem Bericht bei.

**Quelle**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`invalid_result`**

- `Archive backend returned an invalid result.`

**Quelle**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`invalid_stream_payload`**

- `Archive backend returned an invalid {kind} payload.`

**Quelle**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`item_names_unavailable`**

- Der Gegenstandsnamenskatalog konnte nicht vorbereitet werden. Prüfen Sie die gemeldete Quelle oder Indexierungswarnung und scannen Sie erneut.
- `Item-name indexing did not produce an available catalogue.`

**Quelle**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py), [`remote_finder_warmup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/remote_finder_warmup.py)

**`operation_timeout`**

- [Zeitüberschreitungen](#errors-recovery-timeout)

**Quelle**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`permission_denied`**

- [Zugriff verweigert](#errors-recovery-permission)

**Quelle**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`process_start_failed`**

- `Archive backend process failed to start: {detail}`

**Quelle**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`protocol_failure`**

- Die Kommunikation mit dem Archivprozess war ungültig oder unvollständig. Starten Sie mit zusammenpassenden Komponenten neu und melden Sie wiederholte Fehler.

**Quelle**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py), [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`protocol_mismatch`**

- `Unsupported worker protocol version.`

**Quelle**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`query_recovery_failed`**

- `Archive query could not be retried after worker restart.`
- `Recovered query could not be dispatched.`
- `Recovered query target has an unsupported payload.`

**Quelle**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`recovery_fingerprint_changed`**

- `Archive sources changed while the worker was restarting; stale queries were not retried.`

**Quelle**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`recovery_open_failed`**

- `Archive session reopen could not be dispatched.`

**Quelle**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`recovery_session_missing`**

- `Archive session could not be reopened after worker restart.`

**Quelle**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`request_stalled`**

- `Archive operation stopped making progress for five minutes.`

**Quelle**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`source_missing`**

- [Fehlende Dateien oder Ressourcen](#errors-recovery-missing)

**Quelle**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`stale_generation`**

- `Archive backend request was superseded before dispatch.`
- `Archive backend response was invalidated by a newer UI generation.`

**Quelle**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`stale_response`**

- `Archive backend response correlation failed.`

**Quelle**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`startup_timeout`**

- Das Archivhilfsprogramm war innerhalb der Startfrist nicht bereit. Prüfen Sie fehlende Dateien, Sicherheitsblockierungen und das Ende des Diagnoseprotokolls.
- `Archive backend did not become ready within 10 seconds.`

**Quelle**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`unknown_error`**

- Die fehlgeschlagene Komponente lieferte keinen bekannten Code. Bewahren Sie die vollständige Meldung und den Diagnosebericht auf.

**Quelle**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`unsupported_ignored_folders`**

- `The archive backend does not support custom ignored folders. Update or rebuild CDMW before scanning with these exclusions.`

**Quelle**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`unsupported_operation`**

- [Nicht unterstützte Vorgänge](#errors-recovery-unsupported)
- `Unsupported worker operation '{request.Operation}'.`

**Quelle**: [`WorkerRuntime.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerRuntime.cs), [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`worker_crashed`**

- `Archive backend stopped unexpectedly.`
- `The archive worker exited before this operation could start.`
- `Unresponsive archive worker is being stopped.`

**Quelle**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py), [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`worker_failure`**

- Im Hintergrundprozess ist eine nicht klassifizierte Ausnahme aufgetreten. Zur Diagnose werden die vollständigen Ausnahmedetails benötigt.
- `Archive backend request failed.`

**Quelle**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py), [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`worker_missing`**

- Die ausführbare Archivdatei oder eine erforderliche Bibliothek fehlt. Stellen Sie eine vollständige, zusammenpassende CDMW-Installation wieder her.

**Quelle**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py), [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`write_failed`**

- `Archive backend request could not be written.`

**Quelle**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

</details>

<a id="errors-mesh_runtime"></a>

<details>
<summary><strong>Laufzeit des Mesh-Editors</strong></summary>

Diese stabilen Codes kennzeichnen Materialübertragung, Ansichtsänderungen, Bearbeitungssitzungen, Zurückschreiben und Paketveröffentlichung. Lösen Sie bei fehlenden Texturen die Importabhängigkeiten auf. Bewahren Sie bei Rendererfehlern einen abgeschlossenen Entwurf auf und öffnen Sie den Editor erneut. Warten Sie auf ausstehende Änderungen; machen Sie abgelehnte Änderungen rückgängig oder kehren Sie zum zuletzt übernommenen Netz zurück. Prüfen Sie die Ausgabe vor einem erneuten Erstellversuch. Codes für veraltete Generationen verwerfen normalerweise überholte Antworten und erfordern nur dann Maßnahmen, wenn auch der aktuelle Vorgang hängt.

**`EDIT_FINISH_PENDING_COMMANDS`**

- Der Abschluss wartet auf ausstehende Bearbeitungsbefehle. Lassen Sie diese vor dem Abschließen fertig werden.

**Quelle**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`EDIT_REQUEST_STALE`**

- Die Bearbeitungsantwort gehört zu einer älteren Anfrage und kann das aktuelle Netz nicht verändern.

**Quelle**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`EDIT_SELECTION_GENERATION_MISMATCH`**

- Die Auswahl gehört zu einer anderen Netzgeneration. Wählen Sie die gewünschte Geometrie erneut aus.

**Quelle**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`EDIT_SESSION_RECOVERY_REQUIRED`**

- Die Bearbeitungssitzung kann nicht sicher fortgesetzt werden. Kehren Sie zum zuletzt übernommenen Netz oder gespeicherten Entwurf zurück.

**Quelle**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_COMPILE_FAILED`**

- Die Materialkompilierung ist fehlgeschlagen. Prüfen Sie die Compilerdetails und versuchen Sie es für das betroffene Material erneut.

**Quelle**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_IMPORT_MANIFEST_MISSING`**

- Die Metadaten der importierten Texturen fehlen. Lösen Sie die Texturen auf oder importieren Sie sie mit ihrem Manifest erneut.

**Quelle**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_NO_TEXTURE_RESOURCES`**

- Es wurden keine verwendbaren Texturressourcen aufgelöst. Prüfen Sie den Import und die Texturpfade.

**Quelle**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_PUBLICATION_SEND_FAILED`**

- Die Materialaktualisierung konnte den Renderer nicht erreichen. Öffnen Sie den Editor erneut und wiederholen Sie den Vorgang.

**Quelle**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_PUBLICATION_STALE`**

- Ein neueres Materialergebnis hat dieses ersetzt; das veraltete Ergebnis wird ignoriert.

**Quelle**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_REQUIRED_TEXTURE_MISSING`**

- Eine erforderliche Textur fehlt. Stellen Sie die Datei wieder her oder lösen Sie die Abhängigkeit erneut auf.

**Quelle**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_ROLE_ACK_TIMEOUT`**

- Der Renderer hat die Materialaktualisierung nicht rechtzeitig bestätigt. Wiederholen Sie sie für dieses Material und melden Sie wiederholte Zeitüberschreitungen.

**Quelle**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_ROLE_UPDATE_REJECTED`**

- Der Renderer hat eine Materialaktualisierung abgelehnt. Prüfen Sie vor einem erneuten Versuch die Ablehnungsdetails.

**Quelle**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`PACKAGE_ATOMIC_COMMIT_FAILED`**

- Das vorbereitete Paket konnte nicht veröffentlicht werden. Prüfen Sie Ziel, Berechtigungen und vollständigen Fehler vor einem erneuten Versuch.

**Quelle**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`PACKAGE_RESOURCE_REFERENCE_MISSING`**

- Ein Paket verweist auf eine fehlende Ressource. Stellen Sie die Abhängigkeit vor dem erneuten Erstellen wieder her.

**Quelle**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`RENDERER_GENERATION_RETIRED`**

- Die Antwort stammt von einer außer Betrieb genommenen Rendererinstanz und wird ignoriert.

**Quelle**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`RENDERER_PROCESS_UNAVAILABLE`**

- Der Renderer läuft nicht oder ist nicht erreichbar. Bewahren Sie übernommene Arbeit auf und öffnen Sie den Editor erneut.

**Quelle**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`VIEW_MODE_SEND_FAILED`**

- Die Anfrage zum Ansichtsmodus konnte den Renderer nicht erreichen. Öffnen Sie den Editor erneut.

**Quelle**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`VIEW_MODE_STALE_UPDATE`**

- Eine Antwort zum Ansichtsmodus gehört zu einem älteren Zustand und wird ignoriert.

**Quelle**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`WRITEBACK_EXACT_WRITER_REQUIRED`**

- Der für diese Änderung erforderliche exakte Ausgabeschreiber ist nicht verfügbar. Verwenden Sie einen unterstützten Ausgabeweg und erzwingen Sie kein Zurückschreiben.

**Quelle**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`WRITEBACK_OUTPUT_SIGNATURE_MISMATCH`**

- Die neu erstellte Ausgabe entspricht nicht der erwarteten Formatsignatur. Brechen Sie ab und melden Sie die fehlgeschlagene Ausgabeprüfung.

**Quelle**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`WRITEBACK_PROVENANCE_MISSING`**

- Das Zurückschreiben kann die Herkunft der bearbeiteten Geometrie nicht nachweisen. Kehren Sie zum übernommenen Netz und passenden Bearbeitungspaket zurück.

**Quelle**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`WRITEBACK_TOPOLOGY_UNSUPPORTED`**

- Die Topologieänderung kann über diesen Ausgabeweg nicht sicher geschrieben werden. Machen Sie sie rückgängig oder verwenden Sie Free Edit.

**Quelle**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

</details>

<a id="errors-topology"></a>

<details>
<summary><strong>Topologie und Herkunft</strong></summary>

Die exakte Neuerstellung benötigt eine nachgewiesene Beziehung zwischen bearbeiteter Geometrie und Originalnetz. Diese Blockierungen verweigern die Ausgabe, wenn diese Beziehung, die unterstützte Struktur oder die Prüfung erhaltener Bytes fehlschlägt. Machen Sie die nicht unterstützte Änderung rückgängig oder öffnen Sie das ursprüngliche Bearbeitungspaket; verwenden Sie Free Edit für ein externes Bearbeitungspaket, wenn eine exakte Spielausgabe nicht möglich ist. Erfinden Sie keine Scheitelpunktidentitäten und entfernen Sie keine Herkunftsprüfungen. Ein PAC-Abschnitt ist auf 65.535 Scheitelpunkte und eine unterstützte Skinning-Zeile auf sechs positive Einflüsse begrenzt.

**`TOPOLOGY_BOUNDS_EXCEED_SOURCE`**

- Die neu erstellte Geometrie überschreitet die unterstützten Grenzen der Quellstruktur.

**Quelle**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_CONTRACT_UNSUPPORTED`**

- Version oder Struktur des Topologievertrags wird nicht unterstützt.
- `Topology {label} {parsed} is negative.`

**Quelle**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_EMPTY_SUBMESH_UNSUPPORTED`**

- Die Änderung würde ein Teilnetz leeren; dieser Neuerstellungsweg kann das nicht schreiben.
- `A topology result must keep at least one triangle.`
- `An empty topology result cannot retain triangles.`

**Quelle**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_FACE_ORIGIN_INVALID`**

- Einer Ausgabefläche fehlt eine gültige Zuordnung zur ursprünglichen Fläche.
- `Output triangle {position} names pre-operation face {face_index} outside [0, {previous.output_face_count}).`

**Quelle**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_OPERATION_NOT_REBUILDABLE`**

- Diese Topologieoperation gehört nicht zu den vom exakten Schreiber unterstützten Operationen.
- `Topology provenance was submitted without an authorized topology change.`

**Quelle**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py), [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_PAC_INDEX_LIMIT_EXCEEDED`**

- Der Abschnitt überschreitet die PAC-Kapazität für Scheitelpunkte oder Indizes.

**Quelle**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_PROTECTED_BYTES_DIVERGE`**

- Bytes, die der exakte Schreibvorgang erhalten muss, wurden unerwartet verändert.

**Quelle**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_PROVENANCE_REQUIRED`**

- Der Änderung fehlt eine verwendbare Herkunftszuordnung zur Originalgeometrie.

**Quelle**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_REVISION_DISCONTINUOUS`**

- Verkettete Topologieänderungen bilden keinen durchgängigen Revisionsverlauf.

**Quelle**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_SKIN_INFLUENCE_CAPACITY_EXCEEDED`**

- Ein abgeleiteter Scheitelpunkt benötigt mehr Knocheneinflüsse, als die unterstützte Zeile speichern kann.

**Quelle**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_VERTEX_ORIGIN_INVALID`**

- Ein Ausgabescheitelpunkt hat ungültige Quellindizes oder Mischgewichte.
- `Output vertex {index} has more than one blend derivation.`
- `Output vertex {output_index} copies pre-operation vertex {copy_index} outside [0, {previous_count}).`
- `Output vertex {output_index} has neither a copy source nor a blend derivation.`
- `Output vertex {output_index} is both a copy and a blend derivation.`
- `Topology weight {value} is not a real number.`
- `Topology weight {value} must be finite and strictly positive.`
- `Vertex blend factor {parsed_factor} must lie strictly between 0 and 1.`
- `Vertex blend for output vertex {index} references a pre-operation vertex outside [0, {previous_count}).`
- `Vertex blend must carry index, left, right, and factor; got {len(values)} value(s).`
- `Vertex blend names output vertex {index} outside [0, {output_vertex_count}).`
- `Vertex blend(s) {missing} do not correspond to a derived output vertex.`
- `Vertex origin has no parents.`
- `Vertex origin has {len(raw_parents)} parent(s) but {len(raw_weights)} weight(s).`
- `Vertex origin merged to a non-positive parent weight.`
- `Vertex origin normalization produced a non-positive weight.`
- `Vertex origin parent {parent} is outside the original vertex range [0, {original_vertex_count}).`
- `Vertex origin weights do not sum to a positive total.`
- `Vertex origin weights sum to {math.fsum(normalized)} after normalization.`

**Quelle**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

</details>

<a id="errors-mesh_validation"></a>

<details>
<summary><strong>Netzvalidierung und Import</strong></summary>

Diese Befunde stammen aus Netzlesen, Importprüfung, Operationsvalidierung und Exportprüfungen. Eine Blockierung verhindert die betroffene Neuerstellung; Warnungen und Unterschiede müssen geprüft werden. Korrigieren Sie das genannte Teil, die Fläche, den Scheitelpunkt, das Material oder die Begleitdatei und validieren Sie erneut. Bewahren Sie passende Originale und Identitätsdaten auf. Stellen Sie entfernte Begleitdateien wieder her oder verwenden Sie eine unterstützte Änderung statt eines erzwungenen inkompatiblen Ersatzes. Melden Sie auch, wenn unveränderte gültige Eingaben fehlschlagen.

**`BONE_DATA_CHANGED`**

- `A direct topology vertex did not preserve its original bone indices or weights.`
- `Bone indices or weights changed.`
- `Topology output does not carry one skin row per output vertex.`

**Quelle**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`EMPTY_MESH_ASSET`**

- `MeshAsset has no LODs.`

**Quelle**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`FALLBACK_SCAN_REBUILD_BLOCKED`**

- `Fallback-scan mesh layouts are preview-only until explicitly overridden.`

**Quelle**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`INVALID_INDEX_RANGE`**

- `Index buffer references a missing vertex.`

**Quelle**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`INVALID_VERTEX_POSITION`**

- `Vertex position is NaN, infinite, or malformed.`

**Quelle**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`LOD_COUNT_CHANGED`**

- `LOD count changed.`

**Quelle**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`MATERIAL_SLOT_COUNT_CHANGED`**

- `Material slot count changed.`

**Quelle**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`NORMAL_DATA_MISSING`**

- `Original normals are not preserved.`

**Quelle**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`RAW_VERTEX_RECORDS_CHANGED`**

- `A derived topology vertex must not carry a synthesized raw record.`
- `A direct topology vertex did not preserve its original raw record.`
- `Original raw vertex records were not preserved.`
- `Topology output does not carry one raw vertex record entry per output vertex.`

**Quelle**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SOURCE_INDEX_COUNT_CHANGED`**

- `A topology-changed submesh must retain the original source index count.`
- `Submesh source index count changed.`

**Quelle**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SOURCE_INDEX_MAP_MISSING`**

- `A topology-changed submesh must leave the same-count source index map empty.`
- `Each edited index must map back to an original source index.`

**Quelle**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SOURCE_VERTEX_MAP_MISSING`**

- `Each edited vertex must map back to an original source vertex.`
- `Topology source vertex map does not match the validated vertex origins.`

**Quelle**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SOURCE_VERTEX_OFFSET_CHANGED`**

- `A derived topology vertex must report no original record offset.`
- `A direct topology vertex did not preserve its original record offset.`

**Quelle**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SUBMESH_COUNT_CHANGED`**

- `Submesh count changed.`

**Quelle**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SUBMESH_INDEX_COUNT_CHANGED`**

- `Submesh index count changed.`

**Quelle**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SUBMESH_VERTEX_COUNT_CHANGED`**

- `Submesh vertex count changed.`

**Quelle**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`TANGENT_DATA_MISSING`**

- `Original tangent data is not preserved.`

**Quelle**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`UNKNOWN_FIELDS_CHANGED`**

- `Unknown submesh fields were not preserved.`

**Quelle**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`UNKNOWN_SECTIONS_CHANGED`**

- `Unknown binary sections were not preserved.`

**Quelle**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`UV_DATA_MISSING`**

- `Original UV channel is not preserved.`

**Quelle**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`VERTEX_STRIDE_CHANGED`**

- `Original vertex stride changed.`

**Quelle**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`blocked_edit_operation`**

- `Edit operation is blocked by default: {name}.`

**Quelle**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`bone_weight_row_mismatch`**

- `Bone index and weight row lengths differ.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`bounds_mismatch`**

- `Geometry extends outside stored mesh bounds; update bounds before export.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`capture_file_collected`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`capture_file_timeout`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`degenerate_face`**

- `Face uses the same vertex more than once.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`disallowed_edit_operation`**

- `Edit operation is not allowed by sidecar rules: {name}.`

**Quelle**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`duplicate_face`**

- `Duplicate triangle found.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`empty_mesh`**

- `Mesh has no parts to export.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`empty_part`**

- `Mesh part has no vertices.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`existing_game_window_running`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`calibrate_crimson_startup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/calibrate_crimson_startup.py)

**`hair_output`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`mesh_service_rebuild.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_rebuild.py)

**`import_failed`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`mesh_pipeline.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/mesh_pipeline.py)

**`inferred_parse_confidence`**

- `Parser confidence is inferred; verify the no-op round-trip before final rebuild.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_bone_index`**

- `Vertex references an invalid or missing bone.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_bone_weight`**

- `Vertex has an invalid bone weight.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_face`**

- `Face is not a valid triangle.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_face_index`**

- `Face references a missing vertex.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_operation_submesh`**

- `Edit operation targets a missing submesh.`

**Quelle**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`invalid_safe_skin_weight_row`**

- `Safe PAC skin-weight rows must contain one to six unique slots from the original palette and finite, nonnegative normalized weights.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_vertex_position`**

- `Vertex position is missing or non-finite.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`large_scale_bounds`**

- `Mesh bounds are very large; verify scale before export.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`lod_count_changed`**

- `LOD count changed; LOD replacement is blocked by default.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`lod_identity_changed`**

- `LOD identity metadata was not preserved.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`lod_submesh_count_changed`**

- `LOD submesh count changed; topology replacement is blocked by default.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`material_slot_changed`**

- `Material slot changes are blocked by default; preserve the original material unless an explicit safe material operation exists.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`material_slot_count_changed`**

- `Material slot count changed; material replacement is blocked by default.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`material_slot_count_mismatch`**

- `Edited part count differs from original material slot count.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`mesh_edit_dotnet_save_failed`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`tab_dotnet_launch.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_dotnet_launch.py)

**`missing-sidecars`**

- `Material sidecars were not resolved. Import can continue, but texture bindings may be incomplete.`

**Quelle**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`missing-uvs`**

- `Missing UVs can make textures invisible or incorrect in-game.`

**Quelle**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`missing_edit_operation`**

- `Edit operation is missing.`

**Quelle**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`missing_edit_operations`**

- `Imported OBJ sidecar rebuild requires explicit Mesh Editor v2 edit operations.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_material_slot`**

- `Mesh part has no material slot.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_normals`**

- `Normal count does not match vertex count.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_referenced_texture`**

- `Referenced texture is not available: {texture}.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_skeleton_metadata`**

- `Skinned mesh export needs linked skeleton metadata before export.{detail}`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_tangents`**

- `Tangents/bitangents are missing; generate them before final export if the target shader needs them.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_texture_reference`**

- `Mesh part has no referenced texture.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`no_op_roundtrip_not_passed`**

- `No-op round-trip status is {status}; rebuild is blocked.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`no_op_roundtrip_tolerant_differences`**

- `No-op round-trip passed with documented non-identical bytes.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`no_op_roundtrip_unexpected_differences`**

- `No-op round-trip has unexpected byte differences.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`operation_source_map_invalid`**

- `Same-count edit operation source vertex map contains invalid entries.`
- `Topology edit operation source vertex map contains invalid entries.`

**Quelle**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`operation_source_map_missing`**

- `Safe edit operation requires a source vertex map for every edited vertex.`
- `Topology edit operation requires one source vertex map entry per output vertex.`

**Quelle**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`operation_vertex_count_mismatch`**

- `Edit operation expected {operation.vertex_count} vertices but {target_description}.`
- `Topology edit operation expected {operation.vertex_count} vertices but submesh has {actual}.`

**Quelle**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`original-sidecar-baseline-missing`**

- `The tool could not recover the original archive sidecar bindings for one or more selected targets, so binding-level compatibility checks are incomplete.`

**Quelle**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`paired-pamlod-restored`**

- `Paired PAMLOD rebuild is prepared for {paired_lod_path}.`

**Quelle**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`part_has_no_faces`**

- `Mesh part has no faces and will not render.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`pasted_copy_not_exact`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`mesh_pac_paste_fold.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/modding/mesh_pac_paste_fold.py)

**`pose_completed`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`pose_failed`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`pose_skipped`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`pose_unknown`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`preserved_unnormalized_bone_weights`**

- `Bone weights are not normalized, but they match the original asset and will be preserved.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`renderdoc_capture_launch_requested`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`replacement_mapping`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`mesh_replacement_output.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_replacement_output.py)

**`replacement_writer`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`mesh_service_rebuild.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_rebuild.py)

**`selected-sidecar-no-bindings`**

- `The selected material sidecar file(s) were loaded, but no supported material/texture bindings were detected. Import can continue, but compatibility checks are limited.`

**Quelle**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`shutdown_failed`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`calibrate_crimson_startup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/calibrate_crimson_startup.py)

**`shutdown_requested`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`calibrate_crimson_startup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/calibrate_crimson_startup.py)

**`shutdown_skipped`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`calibrate_crimson_startup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/calibrate_crimson_startup.py)

**`sidecar-binding-targets-changed`**

- `{len(changed)} sidecar binding locator(s) now point to different texture target(s). This can change how the model shades or make parts render incorrectly.`

**Quelle**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`sidecar-bindings-added`**

- `{len(added)} extra sidecar binding locator(s) were added compared with the original archive sidecar. This is allowed, but it should be reviewed if the model is expected to remain game-compatible.`

**Quelle**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`sidecar-bindings-missing`**

- `{len(missing)} original sidecar binding locator(s) are missing from the selected local sidecar set. Missing bindings can leave textures, masks, or support maps unassigned.`

**Quelle**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`sidecar_material_name_changed`**

- `OBJ sidecar material changed for submesh {submesh_index}: expected {expected_material}, got {actual_material}.`

**Quelle**: [`mesh_obj_importer.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/modding/mesh_obj_importer.py)

**`sidecar_texture_path_changed`**

- `OBJ sidecar texture changed for submesh {submesh_index}: expected {expected_texture}, got {actual_texture}.`

**Quelle**: [`mesh_obj_importer.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/modding/mesh_obj_importer.py)

**`sidecar_warning`**

- `Sidecar import warning.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_layout_unproven`**

- `Safe skin-weight replacement requires the proven 40-byte pac_slot_u10x6 layout.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_operation_requires_exact_pac`**

- `Bone indices and weights must match the original asset unless an explicit safe skinning operation exists.`
- `Safe skin-weight replacement is available only for exact PAC LOD 0 output.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_palette_changed`**

- `Safe PAC skin-weight replacement requires the original submesh palette metadata.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_protected_influences_present`**

- `This PAC uses protected extra influence lanes, so its skin weights cannot be edited safely.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_source_map_changed`**

- `Safe PAC skin-weight replacement requires the original one-to-one LOD 0 source map.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_source_offsets_changed`**

- `Safe PAC skin-weight replacement requires every original vertex-record offset.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_topology_changed`**

- `Safe PAC skin-weight replacement requires unchanged vertex and face topology.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skinning_count_mismatch`**

- `An explicit skin-weight edit must retain complete bone index/weight rows.`
- `Bone index/weight rows must match vertex count.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skinning_data_changed`**

- `Bone indices and weights must match the original asset unless an explicit safe skinning operation exists.`
- `Safe skin-weight replacement is available only for exact PAC LOD 0 output.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`source_index_count_changed`**

- `Source index count was not preserved.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`source_vertex_map_invalid`**

- `Changed geometry source vertex map contains invalid entries.`
- `Changed geometry source vertex map disagrees with the validated topology origins.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`source_vertex_map_missing`**

- `Changed geometry requires a source vertex map for every edited vertex.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`source_vertex_offsets_changed`**

- `Source vertex offsets were not preserved.`
- `Topology source vertex offsets disagree with the validated vertex origins.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`submesh-count-drift`**

- `Static replacement changed the parsed output submesh count after mapped or empty draw sections were rebuilt. This is expected when replacing a mesh with a different part layout; review the static mapping summary if parts are missing.`
- `Submesh count changed compared with the original mesh. This can break bindings or make parts invisible.`

**Quelle**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`submesh_index_count_changed`**

- `Submesh index count changed; topology replacement is blocked by default.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`submesh_vertex_count_changed`**

- `Submesh vertex count changed; topology replacement is blocked by default.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`supplemental-targets-restored`**

- `Recovered {len(mapped)} selected supplemental target path(s).`

**Quelle**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`tangent_count_mismatch`**

- `Tangent count does not match vertex count.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`texture_reference_changed`**

- `Texture reference changes are blocked by default; preserve the original texture unless an explicit safe material operation exists.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`too_many_bone_influences`**

- `Vertex has more than {influence_limit} bone influences.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`topology_operation_contract_unsupported`**

- `Topology edit operation names an unsupported provenance contract.`

**Quelle**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`topology_operation_metadata_missing`**

- `Topology edit operation is missing metadata: {', '.join(missing)}.`

**Quelle**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`topology_operation_provenance_missing`**

- `Topology edit operation requires validated topology provenance on its submesh.`

**Quelle**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`unknown_fields_changed`**

- `Unknown submesh fields were not preserved.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unknown_parse_confidence`**

- `Parser confidence is unknown: {confidence}.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unknown_sections_changed`**

- `Unknown binary sections were not preserved.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unmapped-sidecar-targets`**

- `{len(unmapped)} selected sidecar file(s) could not be mapped back to archive targets. Examples: {_summarize_import_values(names)}.`

**Quelle**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`unnormalized_bone_weights`**

- `Vertex bone weights are not normalized.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unsafe_parse_confidence`**

- `Parser confidence is {confidence}; rebuild is blocked until the layout is exact or inferred.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unsupported_edit_operation`**

- `Edit operation is not supported for safe rebuild: {name}.`

**Quelle**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`unsupported_mesh_format`**

- `Unsupported game mesh format for export: {mesh_format or 'unknown'}.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unsupported_operation_lod`**

- `Only LOD 0 edit operations are supported by the current rebuild path.`

**Quelle**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`unsupported_pose_action`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`unsupported_{mesh_format}_topology_change`**

- `{mesh_format.upper()} export cannot use this topology change safely yet.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`untracked_edit_channel`**

- `Mesh channel changed without a matching safe edit operation: {channel}.`
- `Mesh submesh count changed without a matching safe edit operation.`

**Quelle**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`uv_count_mismatch`**

- `UV count does not match vertex count.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`vertex_stride_changed`**

- `Original vertex stride was not preserved.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`zero_scale_bounds`**

- `Mesh bounds are effectively zero-sized.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`{code}_blocks_rebuild`**

- `{message} Rebuild is blocked until the sidecar metadata is restored or an explicit safe material operation exists.`

**Quelle**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

</details>

<a id="errors-panels"></a>

<details>
<summary><strong>Netzübersichten und Wiederherstellung</strong></summary>

Diese Codes bedeuten, dass ein Bereich keine aktuelle Übersicht oder Validierung liefern kann. Er darf keinen alten Python-Schnappschuss als aktuelles natives Netz anzeigen. Warten Sie auf das Ende aktiver Bearbeitungen, wählen Sie das Netz erneut und aktualisieren Sie den Bericht. Bleibt der Fehler bestehen, öffnen Sie den zuletzt übernommenen Entwurf und melden Sie ihn. Eine fehlende Übersicht ist keine erfolgreiche Validierung.

**`mesh_editor_ui_state_invariant_failed`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`ui_state_reducer.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/ui_state_reducer.py)

**`native_compare_snapshot_unavailable`**

- `native mesh editor compare summary unavailable; Python mesh state is stale`

**Quelle**: [`mesh_service_uv.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_uv.py)

**`native_skeleton_snapshot_unavailable`**

- `native mesh editor skeleton summary unavailable; Python mesh state is stale`

**Quelle**: [`mesh_service_rigging.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_rigging.py)

**`native_uv_snapshot_unavailable`**

- `native mesh editor UV summary unavailable; Python mesh state is stale`

**Quelle**: [`mesh_service_uv.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_uv.py)

**`native_workspace_snapshot_unavailable`**

- `native mesh editor workspace summary failed; Python mesh state is stale`

**Quelle**: [`mesh_service_uv.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_uv.py)

**`rebuild_cancelled`**

- `Rebuild report cancelled.`

**Quelle**: [`tab_reports.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_reports.py)

**`rebuild_worker_failed`**

- `Rebuild report failed.`

**Quelle**: [`tab_reports.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_reports.py)

**`unexpected_{panel_name.value}_summary_failure`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`tab_panel_state.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_panel_state.py)

**`validation_worker_failed`**

- `Validation failed: {message}`

**Quelle**: [`tab_reports.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_reports.py)

**`{panel_name.value}_provider_unavailable`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`tab_panel_state.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_panel_state.py)

</details>

<a id="errors-new_item"></a>

<details>
<summary><strong>Validierung beim Erstellen neuer Gegenstände</strong></summary>

Diese Codes stammen aus der Gegenstandsspezifikation und den Bearbeitungsregeln. Das genannte Feld oder der Schritt zeigt, was zu korrigieren ist; Fehler blockieren Planung oder Ausgabe, Warnungen beschreiben experimentelle oder ungewöhnliche Optionen. Korrigieren Sie Bereiche, Kennungen und erforderliche Namen, laden Sie passende Gegenstandsreferenzen, wählen Sie kompatible Datensätze und übernehmen Sie vorgemerkte Platzierungen oder Effekte vor der erneuten Planung. Eine fehlende Referenz kann auf geänderte Vorlagen oder Spieldaten hinweisen. Verwenden Sie keine geratenen Roh-IDs.

**`authoring.invalid`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`controller.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/controller.py)

**`body_visibility.invalid`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`bonuses.levels`**

- `Choose each enhancement level at most once.`

**Quelle**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`bonuses.range`**

- `Bonuses require a valid BuffInfo key and signed parameter level.`

**Quelle**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`buy_price.duplicate`**

- `Level {edit.level} prices item {edit.item_key} twice.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`buy_price.level`**

- `Enchant level {edit.level} is negative.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`buy_price.not_in_template`**

- `Level {edit.level} of {template.internal_name} has no buy price in item {edit.item_key}.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`buy_price.range`**

- `Prices are unsigned 32-bit; {edit.price} is not.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`desc_key.needed`**

- `The template has a description; the clone needs a description key too (leave both keys unset to allocate them together).`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`desc_key.same_as_name`**

- `The description key must differ from the name key.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.emitters.invalid`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.layer.invalid`**

- `Invalid layer name or visibility.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.layers.limit`**

- `An item supports at most 16 effect layers.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.look.color`**

- `The effect look's colour is three components between 0 and 1.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.look.unproven`**

- `A look edits the cloned effect's named colours, brightness, particle scale, spawn counts and lifetimes in place; which of them the game honours is unproven until the first in-game look.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.look.{name}`**

- `The effect look's {name} is a factor between 0.05 and 20 (1 = as shipped).`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.offset`**

- `The effect position is three metre-scale numbers within 5 of the item's origin.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.rotation`**

- `The effect rotation is three Euler degrees about the item's axes (x, then y, then z), each within 180.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.scale`**

- `The effect scale is a factor between 0.01 and 10.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.shape`**

- ``An effect is named `<stem>.<kind>.effect`, with a shipped level, action, gimmick, system or sequencer reference.``

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.unknown`**

- `No shipped effect is named {stem}.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.unproven`**

- `The visual effect is grafted into every compatible prefab the item owns as an EffectComponent. Compatibility is checked structurally; verify the final placement and fit in game.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`enhancement.own_unproven`**

- `Cloned enhancement rows are unproven in game; sharing the template's rows is the verified form.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`enhancement.shared`**

- `The item enhances through the template's own transition rows, which name the template.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`glow.invalid`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`icon.generated_for_template_model`**

- `A generated icon on the template's model will look like the template's icon; that is allowed, but check it is what you want.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`internal_name.empty`**

- `Give the item an internal name.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`internal_name.same_as_template`**

- `The clone needs its own internal name.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`internal_name.shape`**

- `Internal names are ASCII letters, digits and underscores, starting with a letter, at most 64 characters.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`internal_name.taken`**

- `An item named {name} already exists.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_behavior.invalid`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_definition.invalid`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_groups.ignored`**

- `The listed item groups are ignored while the template's groups are selected.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_groups.unknown`**

- `Unknown item group key(s): {', '.join((str(k) for k in unknown))}.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_inventory.invalid`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_key.range`**

- `Item keys are positive 32-bit integers.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_key.taken`**

- `Item key {spec.item_key} is already used.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_property.range`**

- `{name} must be an integer in 0..{maximum}.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_settings.invalid`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_settings.use_model`**

- `Inventory-use templates keep their source appearance; equipment model and effect authoring require an equipment template.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_stats.invalid`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`max_stack.range`**

- `Max stack count is a positive 32-bit integer.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`model_placement_not_applied`**

- `{self.model_import.label} is imported but its placement is not applied yet: step 3, Apply the placement.`

**Quelle**: [`controller.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/controller.py)

**`names.empty`**

- `The {code} display name is empty; leave the language out to fall back to English.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`names.english_missing`**

- `An English display name is required; other languages default to it.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`names.language_unknown`**

- `{code} is not one of the shipped language tables.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.insert_unsupported`**

- `Adding a stock entry is not available in this build; swap an existing entry instead.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.none`**

- `No shop placement: the item will exist but nothing in the game hands it out.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.old_item_missing`**

- `Choose which stock entry the new item replaces.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.old_item_not_in_store`**

- `{store} does not stock {placement.old_item_name}.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.price`**

- `A placement price is a non-negative 32-bit integer.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.price_ignored`**

- `StoreInfo entries carry no price of their own; the shop prices the item from its buy-price list, so this price is not written.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.price_missing`**

- `No shop price is set. Add one before placing the item in a shop.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.stock_count`**

- `A stock count is 1 or more (0xFFFFFFFF for unlimited).`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.store_missing`**

- `Choose a store.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.store_unknown`**

- `There is no store named {store}.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.swap_not_for_dmm`**

- `DMM can only add stock lines, so a Swap placement cannot be sent to DMM or written as a DMM mod folder. Choose Add to shop for an item that goes to DMM.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`price.duplicate`**

- `Item {edit.item_key} is priced twice.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`price.not_in_template`**

- `{template.internal_name} has no price in item {edit.item_key}.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`price.range`**

- `Prices are unsigned 32-bit; {edit.price} is not.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`recipes.inputs`**

- `Recipe inputs need a supported item or group and a positive quantity.`

**Quelle**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`recipes.keys`**

- `Choose each valid source recipe once.`

**Quelle**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`recipes.outputs`**

- `Recipe outputs require valid quantities and enhancement levels.`

**Quelle**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`rewards.route`**

- `Choose a supported reward consumer, entry and quantity range.`

**Quelle**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`shader_controls.invalid`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`slots.capacity`**

- `The selected perks need more slots. Increase capacity or explicitly remove perks.`

**Quelle**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py), [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`slots.experimental`**

- `More than five slots is experimental.`

**Quelle**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`slots.no_stat_block`**

- `The template's socket boundary has not been decoded.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`slots.range`**

- `Each slot needs an item key and positive unlock amount; values must fit u32.`

**Quelle**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`slots.too_many`**

- `At most eight socket slots fit the supported row.`

**Quelle**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`slots.unknown_material`**

- `A socket unlock material is missing from the active item table.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.no_stat_block`**

- `{template.internal_name}'s stat block did not decode, so its socket items cannot be replaced.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.not_gear`**

- `Not Abyss Gear socket items (nothing shipped embeds them): {', '.join((str(k) for k in odd))}.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.range`**

- `Socket items are positive 32-bit item keys.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.too_many`**

- `At most {MAX_SOCKET_ITEMS} socket items fit the row.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.unknown_item`**

- `Not item keys: {', '.join((str(k) for k in unknown))}.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.unproven`**

- `No shipped item carries more than {MAX_SHIPPED_SOCKET_ITEMS} socket items; more is unproven in game.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.duplicate`**

- `Level {edit.level} sets stat {edit.status_key} twice.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.level`**

- `Enchant level {edit.level} is negative.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.not_in_template`**

- `Level {edit.level} of {template.internal_name} has no {edit.status_key} entry; adding stats needs the stat-block rebuild, which this build does not have.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.range`**

- `Stat values are signed 32-bit; {edit.value} is not.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.unknown_status`**

- `{edit.status_key} is not a StatusInfo key.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stem.same_as_template`**

- `The new model family needs its own stem.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stem.shape`**

- `Model stems are lowercase letters, digits and underscores, at most 64 characters, no path separators.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stem.taken`**

- `Stem {stem} cannot be used: {reason}.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stem.unused`**

- `A stem was given but the item keeps the template's model and icon, so it is not used.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`surface_settings.invalid`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.mismatch`**

- `The snapshot describes a different template than the spec names.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.missing`**

- `Choose a template item.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.no_owned_stems`**

- `{template.internal_name} owns no prefab stems to clone (all of its parts are borrowed).`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.no_stat_block`**

- `{template.internal_name}'s stat block did not decode; stats and prices cannot be edited on this template.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.not_equipment`**

- `{template.internal_name} has no equip type; only equipment can be cloned into a new item.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.placement`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`template.unknown`**

- `Item {template.key} is not in the table.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`translucency.invalid`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`variant.dye`**

- `Dye assignments need exact names and three supported slot indices.`

**Quelle**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant.glow`**

- `Variant glow needs three color components and a supported intensity.`

**Quelle**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant.material`**

- `Choose a supported variant material route.`

**Quelle**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant.placement`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant.translucency`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant_placement_not_applied`**

- `Apply the imported placement for {state.appearance.model_path} in step 3.`

**Quelle**: [`controller.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/controller.py)

**`{field_name}.shape`**

- `Localisation keys are short ASCII identifiers.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`{field_name}.taken`**

- `Localisation key {value} already exists.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`{field_name}.unconventional`**

- `The game derives this key from the item key; a different key is carried in the row but the name stays blank in game. Leave it unset to allocate the derived one.`

**Quelle**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

</details>

<a id="errors-dds"></a>

<details>
<summary><strong>Prüfung von DDS-Texturen</strong></summary>

Diese Befunde prüfen DDS-Header, Format, Abmessungen, Mipmaps und Nutzdaten vor Verwendung oder Export. Fatale Befunde verweigern unsichere Daten. Exportieren Sie erneut aus der Originaltextur mit unterstütztem Format und vollständiger Mipmap-Kette; prüfen Sie abgeschnittene Dateien und freien Speicher. Erhalten Sie technische Maps. Informationen wie gültige Nutzdaten oder eine erforderliche PATHC-Registrierung beschreiben das Format und melden keine Beschädigung.

**`bad_dimensions`**

- `DDS dimensions are invalid: {width}x{height}.`

**Quelle**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`bad_header_size`**

- `DDS header size is {header_size}, expected 124.`

**Quelle**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`bad_magic`**

- `DDS magic is missing.`

**Quelle**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`bad_pixel_format_size`**

- `DDS pixel format size is {pf_size}, expected 32.`

**Quelle**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`depth_zero`**

- `DDS depth field is 0; preserve the target template/PATHC context for Crimson replacements.`

**Quelle**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`dx10_header_too_short`**

- `DDS declares a DX10 header, but the 20-byte DX10 payload is missing.`

**Quelle**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`effective_last4`**

- `Effective Crimson last4 class is 0x{effective_last4}.`

**Quelle**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`header_too_short`**

- `DDS header is too short: {len(blob)} bytes.`

**Quelle**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`last4_mismatch`**

- `DDS header last4 is 0x{crimson_last4_header}; expected 0x{effective_last4} for this path/format.`

**Quelle**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`mip_count_zero`**

- `DDS mip count field is 0; treating it as 1.`

**Quelle**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`missing_mips`**

- `DDS mip chain has {mip_count} level(s); {expected_mips} would be a full chain for {width}x{height}.`

**Quelle**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`non_power_of_two_dims`**

- `DDS dimensions are not powers of two: {width}x{height}.`

**Quelle**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`overlay_patched`**

- `DDS header last4 already matches 0x{effective_last4}.`

**Quelle**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`payload_size_valid`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`payload_truncated`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`requires_pathc`**

- `DDS format {dds_format or dxgi_format} uses DX10 metadata and should be registered through PATHC/manifest metadata.`

**Quelle**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_alpha_layout`**

- `DDS uses an unsupported alpha-only layout: bits={rgb_bit_count}.`

**Quelle**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_dxgi_format`**

- `DDS uses an unknown DXGI format id: {dxgi_format}.`

**Quelle**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_fourcc`**

- `DDS uses an unknown legacy FOURCC: {pretty_fourcc}.`

**Quelle**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_luminance_layout`**

- `DDS uses an unsupported luminance layout: bits={rgb_bit_count}.`

**Quelle**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_pixel_format_flags`**

- `DDS uses unsupported pixel format flags: 0x{pf_flags}.`

**Quelle**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_rgb_layout`**

- `DDS uses an unsupported RGB layout: bits={rgb_bit_count}.`

**Quelle**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

</details>

<a id="errors-materials"></a>

<details>
<summary><strong>Materialien und Texturzuordnungen</strong></summary>

Diese Diagnosen stammen aus der Prüfung importierter Materialien, der Vorschausynthese und Paketmaterialprüfungen. Ursachen können fehlende Dateien, falsche Texturrollen, nicht unterstützte Shaderfunktionen oder geänderte Begleitdateien sein. Verbinden Sie die richtigen Quelltexturen und prüfen Sie Alpha, Farbraum, Normalen-Maps und gepackte Kanäle. Informationen über Synthese oder Ersatzverfahren beschreiben Vorschauentscheidungen und beweisen keinen defekten Spiel-Mod. Prüfen Sie Material und exportierte Abhängigkeiten; eine funktionierende Vorschau belegt keine Spielkompatibilität.

**`base_texture_used_as_emissive`**

- `Same DDS is bound to both base/color and emissive parameters; source emissive authority is ambiguous.`

**Quelle**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`compiler_failed`**

- `{type(exc).__name__}: {exc}`

**Quelle**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`compiler_fallback`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`compiler_manifest_invalid`**

- `canonical material compiler exceeded the generated-channel limit`
- `canonical material compiler returned an invalid generated-channel list`
- `canonical material compiler returned an invalid submesh list`
- `canonical material compiler returned an invalid submesh row`
- `canonical material compiler returned invalid channel metadata`

**Quelle**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`compiler_owner_conservation_failed`**

- `generated PAC channels were rejected because their exact material owner was not conserved`

**Quelle**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`generated_base_luminance_capped`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`generated_channel_encode_failed`**

- `{encode_channel}: {type(exc).__name__}: {exc}`

**Quelle**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`generated_channel_missing`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`generated_channel_outside_owned_root`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`inspection_failed`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`material_synthesis_budget_exceeded`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`material_synthesis_fallback`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`missing_payload`**

- `DDS payload bytes and source file are unavailable.`

**Quelle**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`multi_role_texture_binding`**

- `DDS has multiple material binding roles; verify routing is intentional.`

**Quelle**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`neutral_metal_base_synthesized`**

- `weapon/armor metal had no reliable full base albedo; neutral base seeded from vertex/material/category hints`

**Quelle**: [`native_preview_material_contract.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/native_preview_material_contract.py)

**`no_reliable_full_base_albedo`**

- `Crimson texturelayer diffuse inputs were retained as masked layer contribution, not whole-surface albedo`

**Quelle**: [`native_preview_material_contract.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/native_preview_material_contract.py)

**`normal_format_not_bc5`**

- `Normal texture is not BC5; verify tangent-space XY packing and normal Y policy.`

**Quelle**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`normal_srgb_format`**

- `Normal texture uses an sRGB format; normals should be linear.`

**Quelle**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`normal_y_policy`**

- `Normal Y policy is recorded for preview/export review.`

**Quelle**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`normal_y_policy_unconfirmed`**

- `Normal source filename did not declare green_up/directx; verify Y was not flipped incorrectly.`

**Quelle**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_alpha_from_texture_channel`**

- `Source packed material texture alpha channel carries technical data, not visible opacity.`
- `Source texture alpha channel carries visible opacity evidence.`

**Quelle**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_alpha_intent_without_opacity_evidence`**

- `Material name/class implies glass or translucent response, but no alpha/opacity source channel was found.`

**Quelle**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_alpha_without_opacity_texture`**

- `Source material declares alpha but no opacity/alpha texture slot is present.`

**Quelle**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_base_texture_bound_as_emissive`**

- `Texture name/path looks like a base color texture but is routed through an emissive slot.`

**Quelle**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_base_texture_bound_as_normal`**

- `Texture name/path looks like a base color texture but is routed through a normal slot.`

**Quelle**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_emissive_scalar_no_texture`**

- `Source material has emissive scalar/color data but no emissive texture.`

**Quelle**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_legacy_fixed_function_workflow`**

- `Source material uses legacy fixed-function/scalar channels rather than glTF PBR workflow.`

**Quelle**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_material_response_texture_bound_as_base`**

- `Texture name/path looks like packed material response data but is routed through a base color slot.`

**Quelle**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_missing_base_color`**

- `Source material has no base-color texture in the package preview model.`

**Quelle**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_missing_emissive`**

- `Source material has no emissive texture or scalar hint.`

**Quelle**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_missing_metalness`**

- `Source material has no metalness texture or scalar hint; preview/export must use defaults or target response.`

**Quelle**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_missing_roughness`**

- `Source material has no roughness texture or scalar hint; preview/export must use defaults or target response.`

**Quelle**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_missing_roughness_metalness`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_missing_{channel}`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_packed_a_channel_technical`**

- `Source packed material texture alpha channel carries technical data, not visible opacity.`
- `Source texture alpha channel carries visible opacity evidence.`

**Quelle**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_spec_gloss_derived_material_channels`**

- `Specular/glossiness source channels will derive roughness/metalness for Crimson material masks.`

**Quelle**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_spec_gloss_texture_as_base_color`**

- `Specular/gloss texture appears to be used as base color; verify source workflow routing.`

**Quelle**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_spec_gloss_texture_bound_as_base`**

- `Texture name/path looks like specular-glossiness data but is routed through a base color slot.`

**Quelle**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_vertex_alpha_opacity`**

- `Source material has vertex alpha opacity data.`

**Quelle**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_vertex_color_present`**

- `Source material has vertex color data that can tint or replace base color.`

**Quelle**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`technical_slot_srgb_format`**

- `Technical/material slot uses sRGB format; packed scalar channels should be linear.`

**Quelle**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`texture_bound_to_visible_and_technical_roles`**

- `Same DDS is bound to visible color/emissive and technical material roles.`

**Quelle**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`texturelayer_kept_masked`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`native_preview_material_contract.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/native_preview_material_contract.py)

**`uncompressed_channel_order`**

- `Uncompressed DDS channel order detected: {channel_order.upper()}. Verify RGBA/BGRA expectations.`

**Quelle**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`visible_color_linear_format_review`**

- `Visible color DDS is not marked sRGB; verify intended color space.`

**Quelle**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`visible_color_technical_format`**

- `Visible color slot uses a scalar/vector technical DDS format.`

**Quelle**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

</details>

<a id="errors-independent"></a>

<details>
<summary><strong>Unabhängige Gegenstände und Spielstandnachweise</strong></summary>

Dies sind Isolations- und Nachweisdiagnosen für experimentelle unabhängige Gegenstände. Sie beschreiben gemeinsame Dateien, Abhängigkeiten oder veränderte und unvollständige Sitzungsnachweise; sie belegen keine Spielstandsicherheit. Stellen Sie eine konsistente Paketauswahl und den passenden Beleg wieder her, behalten Sie geprüfte Sicherungen und verwenden Sie den dokumentierten Wiederherstellungsweg. Ändern Sie keinen Beleg, um eine Abweichung zu verbergen, und entfernen Sie keinen Gegenstand allein aufgrund eines Informationscodes aus einem Spielstand.

**`:bindings`**

- `Retained provider bindings have not changed.`

**Quelle**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:environment`**

- `Executable, recorded runtime files, compiler and physical underlay remain the same.`

**Quelle**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:other-packages`**

- `Other selected package content and bindings remain the same.`

**Quelle**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:provider`**

- `Provider presence follows the intended experiment stage.`

**Quelle**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:restored-context`**

- `Restored package content, bindings, source contracts and prepared output match the baseline.`

**Quelle**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:same-absent-context`**

- `The prepared absent-provider context stayed the same.`

**Quelle**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:selected-files`**

- `Every explicitly selected save file exists in this copy.`

**Quelle**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`absent-load-input`**

- `The absent-provider load starts with the original selected save bytes.`

**Quelle**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`absent-load-no-save`**

- `The selected save bytes did not change during the reported load-only case.`

**Quelle**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`added-proposed-provider`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`baseline-provider`**

- `The baseline selects the provider virtually.`

**Quelle**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`borrowed-contribution-resources`**

- `Decoded contribution references still reach borrowed source resources.`

**Quelle**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`changed-proposed-context`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`changed-proposed-provider`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`existing-content-edits`**

- `The package intentionally owns assignments to existing game content.`

**Quelle**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`missing-proposed-provider`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`new-absent-save`**

- `The reported absent-provider save has different selected bytes; this alone does not prove a game write.`

**Quelle**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`no-new-item`**

- `The package does not define a new inventory item.`

**Quelle**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`package-dependency`**

- `The contribution depends on other packages with exact installation pins.`

**Quelle**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`restore-new-save-input`**

- `The restored-provider load starts with the newly written copy, not the original recovery save.`

**Quelle**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`restore-save-attempt-input`**

- `The restored-provider case retains the attempted-save bytes. A failed or unknown attempt does not establish a committed save.`

**Quelle**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`restored-load-no-save`**

- `The selected save bytes stayed unchanged during the restored-provider load-only case. Different bytes, including possible autosaves, leave this sequence inconsistent and unverified.`

**Quelle**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`shared-file-composition`**

- `This backend composes shared game files. Native independent registration and resource discovery are not proven.`

**Quelle**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`shared-integration`**

- `Acquisition changes add membership to existing shop or item-group records.`

**Quelle**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`unknown-proposed-context`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`unverified-resource-assessment`**

- `No final resource ownership assessment was captured.`

**Quelle**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`unverified-resource-boundaries`**

- `The resource graph lists unverified boundaries or a partial edge inventory.`

**Quelle**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

</details>

<a id="errors-capture"></a>

<details>
<summary><strong>Aufnahme- und Vergleichsdiagnosen</strong></summary>

Diese Kennungen stammen aus Aufnahme- und Vergleichswerkzeugen. Manche melden erfolgreiche Aktionen; andere eine fehlende oder abweichende Fensteraufnahme oder einen nicht verfügbaren Vergleich. Prüfen Sie Zielfenster, Fokus, Aufnahmeberechtigungen und übereinstimmende Referenzbedingungen. Farb- und Helligkeitsunterschiede sind Prüfhinweise, keine automatischen Korrekturen oder Belege für Spieltreue. Bewahren Sie Originalbild und Diagnosedetails auf.

**`capture_blocked`**

- `Start/load the game, then rerun capture or pass --launch-game when launch is intended.`

**Quelle**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`client_to_screen_failed`**

- `Could not map game client point to screen.`

**Quelle**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`comparison_unavailable`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`focus_failed`**

- `Game window did not have focus after prompt interaction.`
- `Game window did not have focus; skipped key {key_label}.`
- `Game window did not have focus; skipped window capture.`
- `Game window did not have focus; skipped {button_key} mouse click.`

**Quelle**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`game_exe_missing`**

- `Crimson Desert executable is missing: {exe}`

**Quelle**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`game_launch_failed`**

- `Could not launch Crimson Desert: {exc}`

**Quelle**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`game_launch_requested`**

- `Launched Crimson Desert process.`

**Quelle**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`game_window_not_found`**

- `No running Crimson Desert game window was found.`

**Quelle**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`increase_masked_detail_contrast`**

- `Preview has weaker masked detail contrast than the reference; increase masked detail contrast before brightness hacks.`

**Quelle**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_masked_gold_strength`**

- `Reference contains gold that preview under-represents; raise masked gold strength or mask contrast.`

**Quelle**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_masked_green_strength`**

- `Reference contains green that preview under-represents; raise masked green strength or mask visibility.`

**Quelle**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_masked_silver_strength`**

- `Reference contains silver that preview under-represents; raise masked silver strength or neutral metal base visibility.`

**Quelle**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_preview_luma_or_source_brightness`**

- `Preview is darker than the reference; raise source brightness slightly or lift the neutral metal base/tone response.`

**Quelle**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_red_gem_or_emissive_strength`**

- `Reference contains red that preview under-represents; check gem base/emissive color and red channel handling.`

**Quelle**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_tint_or_mask_saturation`**

- `Preview is less saturated than the reference; increase tint strength or masked green/gold/silver layer visibility.`

**Quelle**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`key_send_failed`**

- `Could not send key {key_label} to game window.`

**Quelle**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`key_sent`**

- `Sent key {key_label} to game window.`

**Quelle**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`lower_roughness_or_raise_reflection`**

- `Preview lacks highlights; lower roughness or raise specular/environment reflection.`

**Quelle**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`missing_masked_details`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`mouse_click_sent`**

- `Sent {button_key} mouse click to game window.`

**Quelle**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`mouse_move_failed`**

- `Could not move cursor inside game window.`

**Quelle**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`raise_roughness_or_reduce_reflection`**

- `Preview has too many highlights; raise roughness or reduce specular/environment reflection.`

**Quelle**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`reduce_blue_gem_or_check_channel_swizzle`**

- `Preview has more blue than the reference; check gem base/emissive color and possible red/blue channel swizzle.`

**Quelle**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`reduce_preview_luma_or_source_brightness`**

- `Preview is brighter than the reference; lower source brightness or compress the metal base tone response.`

**Quelle**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`reduce_tint_or_mask_saturation`**

- `Preview is more saturated than the reference; reduce tint strength or masked layer saturation.`

**Quelle**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`source_missing`**

- [Fehlende Dateien oder Ressourcen](#errors-recovery-missing)
- `Source mod directory is missing: {source}`

**Quelle**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`too_bright`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_dark`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_dull`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_glossy`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_matte`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_saturated`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`unexpected_blue`**

- Die begleitenden Details nennen den fehlerhaften Wert oder die Abhängigkeit. Befolgen Sie die Wiederherstellungshinweise dieses Abschnitts.

**Quelle**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`unexpected_mod_name`**

- `Refusing to sync anything except TestRunSword.`

**Quelle**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`unsupported_mouse_button`**

- `Unsupported mouse button: {button}`

**Quelle**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`unsupported_platform`**

- `In-game window capture is only available on Windows.`
- `Key send is only available on Windows.`
- `Mouse input is only available on Windows.`
- `Window capture is only available on Windows.`
- `Window interaction is only available on Windows.`

**Quelle**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_capture_failed`**

- `Could not capture game window: {exc}`

**Quelle**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_captured`**

- `Captured game client area.`

**Quelle**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_interacted_for_keyboard_prompts`**

- `Focused game window and clicked inside client area.`

**Quelle**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_rect_empty`**

- `Game client bounds were empty.`

**Quelle**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_rect_failed`**

- `Could not read game client bounds.`

**Quelle**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

</details>

<a id="error_messages_archive"></a>

### Archivfehlermeldungen

[Vollständige Meldungsliste öffnen](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/archive.txt)

<a id="error_messages_formats"></a>

### Dateiformat-Fehlermeldungen

[Vollständige Meldungsliste öffnen](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/formats.txt)

<a id="error_messages_mesh"></a>

### Mesh- und Bearbeitungsfehlermeldungen

[Vollständige Meldungsliste öffnen](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/mesh.txt)

<a id="error_messages_materials"></a>

### Materialfehlermeldungen

[Vollständige Meldungsliste öffnen](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/materials.txt)

<a id="error_messages_textures"></a>

### Texturfehlermeldungen

[Vollständige Meldungsliste öffnen](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/textures.txt)

<a id="error_messages_items"></a>

### Fehlermeldungen bei der Gegenstandserstellung

[Vollständige Meldungsliste öffnen](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/items.txt)

<a id="error_messages_placement"></a>

### Platzierungs- und Animationsfehlermeldungen

[Vollständige Meldungsliste öffnen](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/placement.txt)

<a id="error_messages_packages"></a>

### Paket- und Wiederherstellungsfehlermeldungen

[Vollständige Meldungsliste öffnen](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/packages.txt)

<a id="error_messages_independent"></a>

### Fehlermeldungen zu unabhängigen Gegenständen und dem Loader

[Vollständige Meldungsliste öffnen](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/independent.txt)

<a id="error_messages_translations"></a>

### Übersetzungs- und Anbieterfehlermeldungen

[Vollständige Meldungsliste öffnen](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/translations.txt)

<a id="error_messages_settings"></a>

### Einstellungs- und Startfehlermeldungen

[Vollständige Meldungsliste öffnen](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/settings.txt)

<a id="error_messages_capture"></a>

### Fehlermeldungen zu Aufnahmen und Forschung

[Vollständige Meldungsliste öffnen](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/capture.txt)

<a id="error_messages_other"></a>

### Weitere Anwendungsfehlermeldungen

[Vollständige Meldungsliste öffnen](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/other.txt)

<a id="external_errors"></a>

### Windows- und externe Werkzeugfehler

Bewahren Sie vollständige Meldung, Werkzeugname, Vorgang und Fehlernamensraum auf. Windows-Fehler, HTTP-Status, HRESULT, nativer Status und Prozess-Exitcode sind unterschiedliche Systeme. Dieselbe Dezimalzahl kann jeweils etwas anderes bedeuten; Exitcode 1 oder 2 allein benennt keinen bestimmten CDMW-Fehler.

Bei Windows-Dateifehlern bedeuten 2 oder 3 meist eine fehlende Datei oder einen fehlenden Pfad; 5 verweigerten Zugriff; 32 oder 33 einen Freigabe- oder Sperrkonflikt; 112 einen vollen Datenträger; 123 oder 206 einen ungültigen oder zu langen Namen. Prüfen Sie den gemeldeten Pfad und Vorgang. Diese Bedeutungen gelten für Win32-Fehlernummern, nicht für beliebige Prozess-Exitcodes.

Windows-Ladefehler 126, 127 oder 193 können eine fehlende Abhängigkeit, einen fehlenden Einstiegspunkt oder ein inkompatibles Programm anzeigen. Das genannte Programm kann vorhanden sein, während eine Abhängigkeit fehlt. Stellen Sie die vollständige passende Distribution wieder her und prüfen Sie die Startdetails des Hilfsprogramms.

Ein Prozessende mit NTSTATUS 0xC0000005 bedeutet eine Zugriffsverletzung; 0xC000007B ein ungültiges Binärformat; 0xC0000135 eine fehlende DLL; 0xC0000142 eine fehlgeschlagene DLL-Initialisierung. Ein Protokoll kann denselben 32-Bit-Wert als vorzeichenbehaftete Dezimalzahl zeigen. Bewahren Sie Absturzprotokoll und Version auf. Diese Werte benennen eine Fehlerklasse, nicht die fehlerhafte Datei oder eine sichere Abhilfe.

Bewahren Sie bei NCNN, chaiNNer, Blender, OpenImageIO, Audiokonvertern und anderen externen Werkzeugen Programmversion, Arbeitsschritt, Exit-Status und Standardfehlerausgabe auf. Prüfen Sie Modell, Eingabeformat, Ausgabepfad und werkzeugspezifische Voraussetzungen. CDMW kann nicht jeder Meldung eines anderen Programms eine allgemeingültige Bedeutung zuweisen.

Bewahren Sie bei HTTP- oder KI-Anbieterfehlern Status und Fehlertyp des Anbieters auf. Authentifizierungsfehler, Ratenbegrenzungen, nicht verfügbare Modelle, fehlerhafte Anfragen und Serverfehler benötigen unterschiedliche Maßnahmen. Beachten Sie die aktuelle Dokumentation und Wiederholungsanweisungen des Anbieters. Veröffentlichen Sie keine Zugangsdaten und erwarten Sie nicht, dass ständige Wiederholungen eine ungültige Anfrage beheben.

Wenn kein Code oder hilfreiches Detail erscheint, verwenden Sie Problem melden und fügen Sie den geprüften Diagnosebericht bei. Beschreiben Sie die angeklickte Funktion, den Eingabetyp, das erwartete Ergebnis und ob auch ein unverändertes Original fehlschlägt. Ein fehlender Fehlercode bedeutet keinen Erfolg.

[Windows-Systemfehlerreferenz](https://learn.microsoft.com/en-us/windows/win32/debug/system-error-codes--0-499-) · [Windows-NTSTATUS-Referenz](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-erref/596a1078-e883-4972-9bbc-49e60bebca55)

<a id="errors-recovery"></a>

<details>
<summary><strong>Hinweise zur Fehlerbehebung</strong></summary>

<a id="errors-recovery-preview"></a>

#### Ersatzvorschau mit Rohbytes

Öffnen Sie Einzelheiten und kopieren Sie die vollständige Zeile Decoded preview failed sowie den ausgewählten Archivpfad und das Paket. Geben Sie die CDMW-Version und die ausgeführte Aktion im Bericht an. Zeichenfolgen aus den gespeicherten Bytes nennen weder die Ursache noch beweisen sie eine Dateibeschädigung. Die Grenze von 128 KB gilt für die Textsuche, nicht für die Datei. Richten Sie eine mögliche Lösung nach dem zugrunde liegenden Fehler aus.

</details>

<a id="errors-recovery-missing"></a>

<details>
<summary><strong>Fehlende Dateien oder Ressourcen</strong></summary>

Eine Quelldatei oder ein Quellordner existiert nicht mehr. Prüfen Sie den eingestellten Pfad und scannen Sie erneut.

</details>

<a id="errors-recovery-helper"></a>

<details>
<summary><strong>Fehlende oder inkompatible Hilfsprogramme</strong></summary>

Ein Hilfsprogramm, eine Bibliothek oder eine erforderliche Laufzeit fehlt, ist blockiert oder stammt aus einem anderen Build. Verwenden Sie eine vollständige, passende CDMW-Distribution und prüfen Sie den gemeldeten Programmpfad. Bewahren Sie die Fehlerausgabe auf; laden Sie keine einzelnen DLLs von fremden Seiten herunter.

</details>

<a id="errors-recovery-permission"></a>

<details>
<summary><strong>Zugriff verweigert</strong></summary>

Das Betriebssystem hat den Dateizugriff verweigert. Prüfen Sie Ordnerberechtigungen und Dateischutz.

</details>

<a id="errors-recovery-locked"></a>

<details>
<summary><strong>Dateien in Verwendung</strong></summary>

Ein anderer Prozess hält eine widersprüchliche Dateisperre. Beenden Sie den konkurrierenden Vorgang und versuchen Sie es erneut.

</details>

<a id="errors-recovery-space"></a>

<details>
<summary><strong>Datenträgerspeicher und Arbeitsspeicher</strong></summary>

Der Vorgang konnte nicht genügend Datenträger- oder Arbeitsspeicher erhalten. Prüfen Sie Ausgabe- und temporäre Laufwerke, schließen Sie unnötige Aufgaben und verkleinern Sie die Eingabe. Bewahren Sie Wiederherstellungsdateien auf; das Erhöhen einer Sicherheitsgrenze behebt die Ursache nicht.

</details>

<a id="errors-recovery-timeout"></a>

<details>
<summary><strong>Zeitüberschreitungen</strong></summary>

Der Backend-Vorgang hat sein Zeitlimit überschritten. Prüfen Sie die letzte Phase und versuchen Sie es nach Beseitigung der Ursache erneut.

</details>

<a id="errors-recovery-cancelled"></a>

<details>
<summary><strong>Abgebrochene Vorgänge</strong></summary>

Der Vorgang wurde abgebrochen oder sein Besitzer geschlossen. Ein Abbruch belegt keine beschädigte Eingabe. Bewahren Sie den letzten angenommenen Arbeitsstand auf und prüfen Sie Ausgabe oder Wiederherstellungsbericht vor einem neuen Versuch.

</details>

<a id="errors-recovery-unsupported"></a>

<details>
<summary><strong>Nicht unterstützte Vorgänge</strong></summary>

Das Backend unterstützt den angeforderten Vorgang oder die Eingabe nicht. Verwenden Sie einen unterstützten Weg.

</details>

<a id="errors-recovery-format"></a>

<details>
<summary><strong>Ungültige oder unvollständige Dateidaten</strong></summary>

Der Leser hat einen unerwarteten Header, eine Kodierung, ein Layout oder unvollständige Nutzdaten gefunden. Prüfen Sie Dateityp und passende Begleitdateien. Versuchen Sie ein unverändertes Original oder exportieren Sie mit unterstützten Einstellungen neu. Ein Lesefehler allein belegt keine beschädigte Spielinstallation.

</details>

<a id="errors-recovery-input"></a>

<details>
<summary><strong>Ungültige Werte oder Auswahl</strong></summary>

Ein erforderlicher Wert, eine Auswahl oder eine Beziehung erfüllt die Regeln des Werkzeugs nicht. Korrigieren Sie das genannte Feld, den Bereich, den Gegenstand oder die Abhängigkeit und erstellen Sie den Plan oder Prüfbericht erneut. Übernehmen Sie Kennungen aus den passenden Quelldaten, statt Ersatzwerte zu erraten.

</details>

<a id="errors-recovery-limits"></a>

<details>
<summary><strong>Ressourcen- und Formatgrenzen</strong></summary>

Die Eingabe überschreitet eine Größen-, Anzahl-, Index- oder Ressourcengrenze. Verkleinern Sie die betroffene Auswahl oder exportieren Sie unterstützte Teilmengen. Eine Formatgrenze kann einen anderen Ablauf erfordern; entfernen Sie nicht die Schutzprüfung und erzwingen Sie kein abgeschnittenes Ergebnis.

</details>

<a id="errors-recovery-empty"></a>

<details>
<summary><strong>Keine verarbeitbaren Inhalte</strong></summary>

Dem Vorgang fehlen verwendbare Eingaben, eine Auswahl, passende Ergebnisse oder ausstehende Änderungen. Prüfen Sie Filter und Pfade, laden Sie die benötigten Daten und wählen Sie die gewünschten Inhalte. Eine leere Ausgabe belegt keinen erfolgreichen Export oder eine erfolgreiche Installation.

</details>

<a id="errors-recovery-conflict"></a>

<details>
<summary><strong>Vorhandene oder widersprüchliche Ausgabe</strong></summary>

Das Ziel existiert bereits oder kollidiert mit einem anderen Paket oder Vorgang. Prüfen Sie es und wählen Sie einen getrennten Ausgabenamen oder den vorgesehenen Ersetzungsablauf. Löschen Sie keine unbekannten Dateien und kombinieren Sie keine überlappenden Mods, um die Warnung zu unterdrücken.

</details>

<a id="errors-recovery-stale"></a>

<details>
<summary><strong>Geänderter oder veralteter Zustand</strong></summary>

Quelle, Auswahl, Revision oder Ergebnis passen nicht mehr zum aktiven Vorgang. Aktualisieren Sie aus der aktuellen Quelle und wiederholen Sie Auswahl oder Prüfung. Bewahren Sie angenommene Arbeit auf; alte Antworten werden gegebenenfalls bewusst ignoriert, statt neuere Änderungen zu überschreiben.

</details>

<a id="errors-recovery-integrity"></a>

<details>
<summary><strong>Integritäts- und Identitätsprüfungen</strong></summary>

Bytes, Hash, Signatur oder Quellidentität stimmen nicht mit der erwarteten Ein- oder Ausgabe überein. Bewahren Sie Originale und Fehlerbericht auf, stellen Sie passende Begleitdateien wieder her und stoppen Sie wiederholte Schreibversuche. Ändern Sie kein Manifest oder Protokoll, um die Abweichung zu verbergen.

</details>

<a id="errors-recovery-recovery"></a>

<details>
<summary><strong>Sicherheits- und Wiederherstellungsverweigerungen</strong></summary>

Der Vorgang kann die Sicherheit eines Schreib-, Rollback- oder Wiederherstellungsschritts nicht bestätigen. Bewahren Sie Sicherungen und Protokolle auf, prüfen Sie den Wiederherstellungsbericht und folgen Sie dem dokumentierten Ablauf für genau dieses Ziel. Umgehen Sie keine Bestätigung und entfernen Sie keine Wiederherstellungsdaten.

</details>

<a id="errors-recovery-gpu"></a>

<details>
<summary><strong>Grafik- und Renderingfehler</strong></summary>

Der Renderer konnte ein Gerät, eine Oberfläche, einen Shader oder eine Texturressource nicht erstellen oder verwenden. Bewahren Sie angenommene Arbeit auf, prüfen Sie Grafikbackend und unterstützten Treiber und öffnen Sie die Vorschau erneut. Melden Sie wiederholte Geräteverluste oder Abstürze mit dem nativen Protokoll; eine leere Vorschau belegt kein leeres Asset.

</details>

<a id="errors-recovery-network"></a>

<details>
<summary><strong>Netzwerk- und Anbieterfehler</strong></summary>

Ein externer Dienst war nicht erreichbar oder antwortete mit einem Fehler. Prüfen Sie Verbindung, konfigurierten Dienst und dessen Status. Beachten Sie eine angegebene Wartezeit vor dem nächsten Versuch. Bewahren Sie HTTP-Status und Antwortdetails auf, entfernen Sie aber Zugangsdaten vor dem Teilen.

</details>

<a id="errors-recovery-authentication"></a>

<details>
<summary><strong>Zugangsdaten, Berechtigungen und Kontingente</strong></summary>

Der externe Dienst hat Zugangsdaten, Zugriff oder Nutzungslimits abgelehnt. Prüfen Sie Anbieter, Kontoberechtigung und verfügbares Kontingent. Nehmen Sie niemals API-Schlüssel, Autorisierungsheader oder private Tokens in einen Bericht auf.

</details>

<a id="errors-recovery-configuration"></a>

<details>
<summary><strong>Einstellungen, Schemata und Versionen</strong></summary>

Einstellungen, Dokumentschema oder Protokoll passen nicht zu diesem Build. Verwenden Sie zueinander passende Anwendungs- und Hilfsprogrammversionen, prüfen Sie die genannte Einstellung und öffnen oder exportieren Sie im unterstützten Format neu. Bewahren Sie die ursprüngliche Konfiguration vor Änderungen auf.

</details>

<a id="errors-recovery-write"></a>

<details>
<summary><strong>Ausgabe- und Veröffentlichungsfehler</strong></summary>

Schreiben, Prüfen oder Veröffentlichen der Ausgabe ist fehlgeschlagen. Prüfen Sie Ziel, freien Speicherplatz, Berechtigungen und vollständigen Bericht. Eine vorbereitete Datei ist noch keine fertige Ausgabe; prüfen Sie den endgültigen Pfad vor Wiederholung, Ersetzung oder Installation.

</details>

<a id="errors-recovery-internal"></a>

<details>
<summary><strong>Unerwartete oder weitergegebene Fehler</strong></summary>

Die Komponente hat angehalten oder einen Fehler weitergegeben, dessen genaue Ursache in den begleitenden Details steht. Notieren Sie Vorgang, vollständige Meldung, Anwendungs-/Hilfsprogrammversion und reproduzierbare Eingabe. Öffnen Sie den letzten angenommenen Arbeitsstand; melden Sie wiederholte Fehler, statt den Vorgang zu erzwingen.

</details>

[↑ Inhalt](#contents)

---

<a id="guide-contributing"></a>

## Mitwirken

<a id="contributing"></a>

1. Die Beitragsrichtlinie des Repositorys beschreibt Entwicklungsanforderungen und Meldewege.

- Beschreiben Sie die Aufgabe, das erwartete Ergebnis und ein reproduzierbares Beispiel.

1. Halten Sie Codeänderungen gezielt und führen Sie die Prüfungen für das betroffene Verhalten aus.

- Berichten Sie Quellcode-, Paket-, Vorschau- und Spielprüfungen getrennt.

1. Halten Sie die Hilfe und das GitHub-Wiki in allen 14 Sprachen auf demselben Stand, sobald eine der beiden Seiten bearbeitet wird.

- Vergleichen Sie vor dem Export das aktuell veröffentlichte Wiki mit der gemeinsamen Dokumentationsquelle und übernehmen Sie Korrekturen, die nur auf GitHub stehen, in die Hilfe und ihre Übersetzungen.
- Erzeugen und prüfen Sie alle Anleitungen und Diagnosereferenzen erneut und kontrollieren Sie nach einer genehmigten Aktualisierung das veröffentlichte Wiki.
- Vorhandene Programmdateien behalten die bei ihrer Erstellung gebündelte Hilfe, bis sie neu gebaut werden.

1. Bewahre detaillierte Formatbefunde in der öffentlichen Forschungsreferenz und genaue Verträge in der Dokumentation der zuständigen Funktion auf.

> [!NOTE]
> Beiträge dürfen keine Spielassets, extrahierten Archive, privaten Diagnosen oder Build-Ausgaben enthalten.

- Sicherheitssensible Meldungen folgen der Sicherheitsrichtlinie.

- [Mitwirken](https://github.com/Ratty123/CDMW-Full/blob/main/CONTRIBUTING.md)
- [Aus Quellcode bauen](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#build-from-source)
- [Tests](https://github.com/Ratty123/CDMW-Full/blob/main/tests/README.md)
- [Sicherheit](https://github.com/Ratty123/CDMW-Full/blob/main/SECURITY.md)

[↑ Inhalt](#contents)

---

CDMW `0.12.0-alpha.2` · `611e4beabf02`
