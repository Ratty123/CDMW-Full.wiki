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
- [Bewegung & Kampf](#guide-placement-and-animations)
- [Tempo & Prefabs (verschoben)](#guide-speed-and-prefabs)
- [Audio & Sprachausgabe](#guide-audio-and-voiceover)
- [Formänderung und Anpassung](#guide-morph-and-refit)
- [Blender Bridge](#guide-blender-bridge)
- [Texturen](#guide-textures)

**Werkzeuge**

- [Mod-Verwaltung](#guide-mod-management)
- [Projekte & Konflikte](#guide-projects-and-conflicts)
- [Unabhängige Gegenstände](#guide-independent-item-packages)
- [Übersetzungen / Textsuche](#guide-translations-and-text-search)
- [Format-Explorer / Recherche](#guide-formats-and-research)

**Hilfe**

- [Profil und Einstellungen](#guide-settings-and-profiles)
- [KI-Verbindungen (MCP)](#guide-ai-connections)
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

[Checkliste zum Erststart](#guide-getting-started) · [Neuen Gegenstand erstellen](#guide-create-new-item) · [Mesh-Editor](#guide-mesh-editor)

<a id="overview"></a>

### Übersicht

| Bereich | Werkzeuge |
| --- | --- |
| Vermögenswerte | [Neuen Gegenstand erstellen](#new_item_studio), [Archiv-Browser](#archive_browser), [Modellbibliothek](#model_library), und [Icon-Ersteller](#icon_creator) |
| Erstellen | [Mesh-Editor](#mesh_editor), [Bewegung & Kampf](#placement_studio), [Audio & Sprachausgabe](#audio_studio), [Formänderung und Anpassung](#morph_refit), [Blender Bridge](#blender_bridge), und [Texturen](#workflow_overview) |
| Werkzeuge | [Mod-Verwaltung](#mod_management), [Projekte & Konflikte](#projects_conflicts), [Format-Explorer](#format_explorer), [Übersetzungen](#translation_studio), [Recherche](#research), und [Textsuche](#text_search) |

- Befolgen Sie beim ersten Ausführen die folgenden Schritte: [Checkliste zum Erststart](#first_run_checklist).
- Die App startet im kompakten Arbeitsbereich.

**Hilfe > Dokumentation** öffnet das Handbuch im GitHub-Wiki in Ihrer Oberflächensprache.

> [!NOTE]
> Kann CDMW keinen Browser öffnen, erscheint das integrierte Handbuch.

- **Befehlspalette** öffnet sich mit Strg+Umschalt+P in der App oder in der 3D-Ansicht des Mesh-Editors.
- Suchen Sie nach Befehlen des aktuellen Werkzeugs oder der App.
- Zuletzt verwendete Befehle stehen mit ihren Tastenkürzeln oben.
- Bei nicht verfügbaren Befehlen wird der Grund angezeigt.
- Im Mesh-Editor wirken die Befehle auf den sichtbaren Tab.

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
- CDMW schreibt nie in die Archive des Spiels: Extraktion und Vorschau lesen sie nur, und was Sie erstellen, wird als Mod geschrieben.

- CDMW schreibt nie in den Spielordner.
- Ein Ausgabe-, Build- oder Mod-Ordner, den Sie darin, in einem DLC-Ordner des Spiels oder in einer anderen Installation von Crimson Desert wählen, wird abgelehnt, bevor etwas geschrieben wird, und die Meldung nennt den Ordner.

1. Wählen Sie einen Ordner außerhalb des Spiels; ein Mod-Manager installiert den Mod.

- Nur Sicherung wiederherstellen... und Entfernen, was ein älteres CDMW installiert hat... unter Archive durchsuchen schreiben dort, um zurückzulegen oder herauszunehmen, was ein älteres CDMW geändert hat.
- Ändern Sie den Spielordner, während CDMW läuft, bleibt der vorherige geschützt, bis CDMW geschlossen wird.

> [!NOTE]
> **Stammordner leeren** und **Workflow-Stammordner leeren** lehnen auch Ordner ab, die eine Spielinstallation enthalten.

Wenn Sie nicht sicher sind, was eine Datei ist, klassifizieren oder überprüfen Sie sie in „Recherche“, bevor Sie ein aggressives Workflow-Profil zuweisen.

[↑ Inhalt](#contents)

---

<a id="guide-getting-started"></a>

## Checkliste zum Erststart

<a id="first_run_checklist"></a>

1. Unter **Einstellungen > Darstellung**, wählen Sie die gewünschte Sprache und das gemeinsame Design aus.
1. Unter **Einstellungen > Einrichtung**, führen Sie **Arbeitsbereich einrichten** aus, wenn die App die üblichen Arbeitsordner anlegen soll, und prüfen Sie anschließend den Status der mitgelieferten und optionalen Hilfsprogramme.
1. Unter **Einstellungen > Pfade > Archivspeicherorte**, setzen Sie **Spiel / Paket** auf den Crimson-Desert-Ordner oder den Paketstamm, bevor Sie den Archiv-Browser zum ersten Mal scannen.
1. Beginnen Sie im **Archiv-Browser** mit einer schreibgeschützten Erkundung: Scannen und filtern Sie, zeigen Sie Vorschauen an, prüfen Sie Asset-Family-Verknüpfungen und extrahieren Sie eine kleine Auswahl, bevor Sie ein Autorenwerkzeug öffnen.
1. Verwenden Sie die [Dokumentationsübersicht](#guide-tools-and-navigation) oder über die Suche ein Werkzeug auswählen.
1. Im **Texturen > Hochskalieren**, setzen Sie **Original-DDS-Stammordner**, **PNG-Stammordner**, und **Ausgabe-Stammordner**. Verwenden Sie zunächst **Deaktiviert** und anschließend ein konfiguriertes **Real-ESRGAN NCNN** oder **chaiNNer** Backend.
1. Lassen Sie die auf Erhaltung ausgerichtete Texturrichtlinie und die automatischen Regeln aktiviert, prüfen Sie den Plan in der Vorschau und testen Sie einen kleinen gefilterten Stapel, bevor Sie ihn erweitern.
1. Wählen Sie Ausgabeordner außerhalb des Spielordners. Aktivieren und mounten Sie fertige Mods in DMM.
1. Wenn die Einrichtung stabil ist, exportieren Sie unter **Einstellungen > Allgemein** ein App-Profil, damit Pfade, Einstellungen, Sprache und Layout gemeinsam wiederhergestellt werden können.

Wenn etwas fehlschlägt, öffnen Sie [Fehlerbehebung und Grenzen](#troubleshooting) und überprüfen Sie das Live-Protokoll, bevor Sie viele Einstellungen auf einmal ändern.

#### Referenzen

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#install)

[↑ Inhalt](#contents)

---

<a id="guide-tools-and-navigation"></a>

## Dokumentationsübersicht

| Name | Pfad |
|---|---|
| [Archive durchsuchen](#guide-archive-browser) | Vermögenswerte > Archive durchsuchen |
| [Neuen Gegenstand erstellen](#guide-create-new-item) | Vermögenswerte > Neuen Gegenstand erstellen |
| [Modellbibliothek](#guide-model-library) | Vermögenswerte > Modellbibliothek |
| [Gegenstandssymbole](#guide-item-icons) | Vermögenswerte > Gegenstandssymbole |
| [Mesh-Editor](#guide-mesh-editor) | Erstellen > Mesh-Editor |
| [Entwürfe & Mods](#guide-mesh-editor) | Erstellen > **Entwürfe & Mods** |
| [Bewegung & Kampf](#guide-placement-and-animations) | Erstellen > Bewegung & Kampf |
| [Audio & Sprachausgabe](#guide-audio-and-voiceover) | Erstellen > Audio & Sprachausgabe |
| [Texturen](#guide-textures) | Erstellen > Texturen |
| [Mod-Verwaltung](#guide-mod-management) | Werkzeuge > Mod-Verwaltung |
| [Dateiformate untersuchen](#guide-formats-and-research) | Werkzeuge > Dateiformate untersuchen |
| [Übersetzungen bearbeiten](#guide-translations-and-text-search) | Werkzeuge > Übersetzungen bearbeiten |
| [Asset-Recherche](#guide-formats-and-research) | Werkzeuge > Asset-Recherche |
| [Dateitext durchsuchen](#guide-translations-and-text-search) | Werkzeuge > Dateitext durchsuchen |

[↑ Inhalt](#contents)

---

<a id="guide-faq"></a>

## Häufige Fragen

<a id="faq"></a>

##### Soll ich Mesh-Editor oder Neuen Gegenstand erstellen verwenden?

Mit Mesh-Editor änderst du ein vorhandenes Spielmodell. Mit Neuen Gegenstand erstellen erstellst du einen eigenen Gegenstand mit eigener Identität, eigenem Aussehen und einem Weg, ihn zu erhalten; sein importiertes Modell kannst du in Mesh-Editor öffnen.

### [Mesh-Editor](#mesh_editor)

##### Installiert Mesh-Bearbeitung abschließen meine Änderungen?

Bei einem über Archiv-Browser geöffneten Modell übernimmt **Mesh-Bearbeitung abschließen** die Bearbeitung und speichert einen Entwurf. Mit **Mod erstellen** schreibst du die Mod; aktiviere und mounte sie anschließend in DMM. **Freie Bearbeitung** verwendet einen eigenen Paketexport.

##### Warum erscheint ein ausgeblendetes Teil trotzdem im Export?

**Ansicht** blendet ein Teil nur in der Vorschau aus. Schließe es bei einem unterstützten Spielmodell mit **Mod** oder **Einschließen** vom Export aus und prüfe **Ausgabevorschau**. In Neuen Gegenstand erstellen entfernst du das Häkchen der gesamten Komponente oder löschst die unerwünschten Flächen.

##### Wie setze ich eine gespeicherte Mesh-Bearbeitung fort?

Öffne **Entwürfe & Mods** und wähle beim Entwurf oder bei der erstellten Mod **Weiter bearbeiten**. Noch im Editor offene Bearbeitungen bleiben erhalten, bis du sie abschließt oder verwirfst, und der Entwurf behält seinen Rückgängig-Verlauf.

##### Kann ich ein Modell in Blender bearbeiten und zurückbringen?

Speichere mit Exportieren… eine GLB-, FBX- oder OBJ-Datei samt Begleitdateien und kehre über **Paket in CDMW öffnen...** zurück. Bewahre die Begleitdateien zusammen auf. Die exakte Rückübernahme braucht unveränderte Vertex- und Gelenkidentitäten; Topologieänderungen können sie verhindern.

##### Welche Gewichtsoption soll ich beim Import in Mesh-Editor wählen?

**Importierte Gewichte beibehalten** benötigt das passende Spiel-Rig des Modells. **Auf sechs Einflüsse reduzieren** begrenzt kompatible Gewichte auf das Spiellimit. **Auf Elternknochen verschieben** behält Gewichte auf Knochen, die das Originalmodell nicht verwendet, indem es sie auf einen Elternknochen verschiebt. **Übertragung vom Original** kopiert Gewichte von der Originaloberfläche; prüfen Sie das Ergebnis unter **Rig und Gewichte**.

##### Welche Exporteinstellungen in Blender bringen ein Mesh zurück?

Exportiere glTF 2.0 beschränkt auf Selected Objects, mit aktiviertem Data > Mesh > Attributes, Use Vertex Color auf Active und aktiviertem Include All Bone Influences. Überschreibe die exportierte GLB-Datei neben ihrer .meta.json-Begleitdatei und wähle dann **Paket in CDMW öffnen...**. Alle Schritte stehen im Mesh-Editor unter Hin und zurück mit Blender.

##### Warum lehnt CDMW mein Mesh aus Blender ab?

Seine Vertices passen nicht mehr zum Export: Vertices wurden hinzugefügt oder gelöscht, ein Modifikator hat die Topologie geändert, die Vertex-IDs wurden nicht exportiert oder die Datei kam in einem anderen Format zurück. Die Meldung nennt das Teil. Mache diese Änderung rückgängig oder verwende Ersatz importieren… für eine neue Form.

##### Warum glänzt mein importiertes Modell wie ein Spiegel?

Bei **Importierte Materialien und Texturen** kommt die Oberfläche aus der Rauheitskarte oder dem Rauheitswert des Modells, sonst aus dem ersetzten Spielteil. Eine Rauheit nahe 0 % glänzt wie ein Spiegel; erhöhe die Rauheit für eine mattere Oberfläche.

### [Neuen Gegenstand erstellen](#new_item_studio)

##### Wie wähle ich eine Vorlage für einen neuen Gegenstand?

Beginne mit derselben Ausrüstungsfamilie und teste zuerst das Originalmodell mit einem einzigen Shop. Die Vorlage liefert Spielverhalten und Abhängigkeiten, aber keine automatische Anpassung an jede importierte Form.

##### Warum werden meine importierten Skinning-Gewichte abgelehnt?

**Importierte Gewichte beibehalten** benötigt das eigene Skelett der Vorlage mit unveränderten Knochen in der Ruhepose. Hole dieses Rig über **Rig als GLB exportieren…** oder importiere mit **Von Vorlage übertragen**, um dessen Gewichte zu übernehmen. Prüfe danach die Passform.

##### Wie übernehme ich Änderungen aus Mesh-Editor in meinen neuen Gegenstand?

Wähle **Abschließen und zu „Neuen Gegenstand erstellen“ zurückkehren**. CDMW übernimmt die Bearbeitung und wendet die Platzierung erneut an, falls sie zuvor angewendet wurde. Bleibt die Bearbeitung offen, schließe sie ab und wähle in Neuen Gegenstand erstellen die Option **Mesh-Editor-Änderungen verwenden**.

##### Warum meldet Plan erstellen nicht angewendete Änderungen?

Wähle nach Änderungen am importierten Modell oder seiner Platzierung **Platzierung anwenden** und erstelle den Plan neu. Wende auch vorgemerkte Effektänderungen an. Prüfe den Zustand jeder bearbeiteten Komponente; **Plan erstellen** übernimmt diese Änderungen nicht für dich.

##### Wie exportiere ich einen neuen Gegenstand und finde ihn im Spiel?

Wähle unter **Verteilung** einen Shop, ein Rezept oder eine Belohnung. Exportiere einen DMM-Mod-Ordner oder sende ein .cdmw-Paket über **An DMM senden** in Mod-Verwaltung. Aktiviere die Mod und gegebenenfalls ihren Gegenstandsregistrierungseintrag und mounte sie in DMM; der Gegenstand landet nicht direkt im Inventar.

##### Passen Tragbar von und Anprobereferenzen mein Modell automatisch an?

Nein. Tragbar von ändert, wer den Gegenstand ausrüsten darf. Eine Anprobereferenz dient nur als visuelle Hilfe und wird nicht mitexportiert. Passe dein eigenes Modell an und teste es im Spiel; automatische **Anpassung** und Kompatibilität sind nicht bestätigt.

##### Warum fehlt Haut, nachdem ich ein Kleidungsstück gekürzt habe?

Behalte unter **Körper darunter** die Körper- oder Kleidungsschichten bei, die die gewählte Komponente nicht mehr ausschneiden soll. Verwende einen DMM-Mod-Ordner; .cdmw-Pakete können diese Änderungen nicht enthalten. Andere ausgerüstete Gegenstände können diese Schichten weiterhin ausblenden, also prüfe es im Spiel.

##### Warum bewegt sich bemalter Stoff nicht in der Vorschau?

Neuen Gegenstand erstellen simuliert keine Stoffbewegung. Lasse **Vorlagenstoff / Physik** für einen Import mit Stoffbemalung aktiviert, wende die Platzierung an und prüfe die Stoffwarnungen. **Bemalter Stoff** und erzeugte Stoffführungen sind experimentell und wurden noch nicht im Spiel geprüft.

##### Warum ist mein importierter Gegenstand winzig, riesig oder falsch gedreht?

Rüstungen und Kleidung werden genau so platziert, wie sie exportiert wurden. Exportiere sie daher aufrecht stehend im Körperkoordinatensystem des Spiels, am besten auf dem Rig aus **Rig als GLB exportieren…**. **An Vorlage anpassen** skaliert, dreht und verschiebt das Modell auf die Vorlage, und **Drehung zurücksetzen** macht die Drehung rückgängig. Verwende bei Waffen **Schnelldrehung** und die Platzierungswerte. Wähle danach **Platzierung anwenden**.

##### Kann ich FBX importieren?

Ja. CDMW wandelt FBX mit Blender um und fragt deshalb beim ersten Mal nach blender.exe. Für Modelle mit Rig ist GLB die bessere Wahl.

##### Was tun, wenn mein Modell zu viele Vertices hat?

Jeder Mesh-Abschnitt ist auf 65.535 Vertices begrenzt. Reduziere das Modell vor dem Import in Blender, zum Beispiel mit Decimate.

### [Texturen](#workflow_overview)

##### Muss ich einen DDS-Konverter installieren?

Nein. Die mitgelieferte cd-texture-dx.exe übernimmt DDS-Konvertierung und Neuerstellung. Unterstützte GPU-Vorschauen lesen DDS direkt; andere Vorschauen verwenden weiterhin den Konverter.

##### Soll ich jede Textur hochskalieren?

Nein. Beginnen Sie mit sichtbaren Farben, Benutzeroberflächen oder emittierenden Texturen. **Normalen**, gepackte Masken, Vektoren, Höhenkarten und Verschiebungskarten sollten normalerweise zuerst erhalten bleiben, es sei denn, Sie kennen die Familie.

##### Wann sollte ich Textur-Ersetzer verwenden?

Verwenden Sie es für einmalig bearbeitete PNG/DDS Ersatz. Verwenden Sie Textur-Workflow für die Batch-Neuerstellung oder Batch-Hochskalierung eines losen DDS-Baums.

##### Was ist das sicherste erste Backend?

Verwenden Sie **Deaktiviert** Zuerst, um Pfade und DDS-Neuaufbauverhalten zu beweisen. Dann testen Sie direkt **Real-ESRGAN NCNN** oder einem bekanntermaßen guten **chaiNNer** Kette auf einer kleinen Teilmenge.

##### Warum haben sich die Ausgabehelligkeit oder -details geändert?

Upscale-Modelle und Korrekturmodi können Luminanz, Kontrast, Alpha oder Details verschieben. Vergleichen Sie mit dem Original, testen Sie ein anderes Modell, reduzieren Sie aggressive Einstellungen oder versuchen Sie es mit der Source Match-Korrektur für sichtbare Texturen.

### Allgemein

##### Kann eine KI-App Mods für mich erstellen?

Eine KI-App kann in den Werkzeugen von CDMW arbeiten, während Sie zusehen, aber sie ist ein Helfer, kein Mod-Ersteller: Prüfen Sie jede Änderung vor dem Erstellen und testen Sie den Mod selbst im Spiel. Siehe [KI-Verbindungen (MCP)](#ai_connections).

##### Kann die App Archive direkt patchen?

CDMW erstellt Mods für DMM. Beim Durchsuchen, Anzeigen und Extrahieren werden Spielarchive nur gelesen.

##### Wo werden die Einstellungen gespeichert?

Die Konfigurationsdatei und der Cache werden neben der ausführbaren Datei oder dem Auschecken der lokalen Quelle gespeichert. Siehe [Einstellungen, Dateien & Abhängigkeiten](#settings_files).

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

- **Archiv-Browser** scannt und durchsucht die Archive von Crimson Desert in Listen- oder Baumansicht.

1. Zeigen Sie Dateien in der Vorschau an, extrahieren Sie sie oder schreiben Sie unterstützte Änderungen als lose DMM-Mods.

> [!WARNING]
> - **Erster Scan-Hinweis:** Satz **Einstellungen > Pfade > Archivspeicherorte > Spiel/Paket** zuerst.
> - Die optionale globale Begleitdatei-Indizierung kann lange dauern, da sie viele Material-Begleitdateien liest, um umgekehrte Texturverbindungen aufzubauen.
> - Wenn Sie es aktivieren, lassen Sie es abschließen.
> - Worker-Anzahl und Cache-Verhalten werden konfiguriert in **Einstellungen > Leistung**.

- Beim Scannen des Spielordners werden bin64 (einschließlich BSX, CDAL, dmm, CrimsonFastLoad und .CrimsonModsCache) sowie die Hauptordner BSX, CDAL, CrimsonFastLoad, dmm und .CrimsonModsCache standardmäßig ignoriert.
- Gespeicherte benutzerdefinierte Ausschlusslisten bleiben unverändert.
- Um einen Mod-Loader- oder Dump-Ordner manuell auszuschließen, fügen Sie bin64 oder diesen Ordner unter **Einstellungen** > Pfade > Ignorierte Ordner hinzu und laden oder aktualisieren Sie anschließend die Archive.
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
| Bewegung & Kampf | Ausrüstungsplatzierung, Animation und Kampfprüfung. | Öffnen Sie den eigenen Arbeitsbereich unter „Erstellen“. HKX-Physikdateien öffnen sich im HKX-Physik-Editor über das Menü „Werkzeuge“ oder das Kontextmenü der Datei. |

- Paketstämme scannen und den ermittelten Archivindex lokal zwischenspeichern.
- Filtern Sie nach Pfad, Paket, Ordner, wahrscheinlicher Rolle, Größe und Vorschaufähigkeit und wechseln Sie dann nach Bedarf zwischen flacher und Baumansicht.
- Verwenden Sie die **Staat** Spalte zum Verständnis von Duplikaten von Mod-Managern wie DMM: Aktive Mod-Zeilen überschreiben Originale, schattierte Zeilen sind vorhanden, aber nicht die aktive Nutzlast, und von Mods hinzugefügte Zeilen haben kein Original-Gegenstück.
- Vorschau unterstützter DDS/Bilder, textähnlicher Dateien, strukturierter Assets wie `.app_xml`, `.prefabdata_xml`, `.prefab`, `.levelinfo`, `.palevel`, `.roadsector`, `.road`, `.nav`, `.pabc`, `.pabv`, `.pabgb`, `.pabgh`, HKX/Havok-Zusammenfassungen, Audio/Video und Modellressourcen wie `.pam`, `.pamlod`, und `.pac`.
- Ausgewählte oder gefilterte Inhalte in einzelne Ordner extrahieren.
- Verwenden Sie **Gegenstandsfinder** wenn ein Name/eine Kategorie/ein Symbol besser ist Ausgangspunkt als ein Rohpfad; Rüstungs- und Pferdeausrüstungskategorien werden nach Möglichkeit aus Gegenstandsnamen, IDs und Spielmetadaten abgeleitet.
- Wählen Sie im Gegenstandsfinder Schiffe, um Schiffsausrüstung, Baupläne und Materialien zu durchsuchen. Aktivieren Sie Nur DLC-Gegenstände, um in jeder Kategorie neu hinzugekommene Gegenstände anzuzeigen; vom DLC aktualisierte Gegenstände des Grundspiels sind ausgeschlossen. Die Kategorieanzahlen richten sich nach dem Kontrollkästchen. Der Filter bleibt beim erneuten Öffnen des Finders erhalten. Leeren setzt ihn zurück.
- „Nicht anlegbare Teile ausblenden“ prüft Warnungen, Testausrüstung, versteckte Teile und Spielermodelle. „Männliche Rüstung“ und „Weibliche Rüstung“ filtern nach Spielermodell. Gemeinsame Teile erscheinen in beiden Listen. „Alle Rüstungen“ zeigt auch unklare Fälle. Die Nutzbarkeit im Spiel bleibt ungeprüft. „Leeren“ setzt die Filter zurück.
- Sockelbare Abyss-Ausrüstung finden Sie unter Progression / Reward in Skill oder Stat. Hinweise auf Ausrüstungsplätze ordnen diese Gegenstände nicht den Rüstungskategorien zu.
- Verwenden Sie **Körper- und Gesichtssuche** zum Durchsuchen von Charaktermodellen und Aussehensvarianten einschließlich Kreaturen und Reittieren, mit Miniaturen und eigener interaktiver Vorschau.
- Verwenden Sie **NPC-Finder** , um einen NPC nach Name oder ID zu finden und jedes Teil aufzulisten, das seine Aussehensdatei aufführt: Rüstung, Körper, Kopf und Haare, jeweils mit seiner `.pac` -Datei.
- Referenzierte Modelltexturen untersuchen, unterstützte Meshes als OBJ/FBX mit Abhängigkeiten exportieren oder eines direkt in Mesh-Editor öffnen. Ersetzen/Import-Vorschau, Austauschen, Materialbearbeitung und Übergabe von Texturwerkzeugen sind keine Mesh-Aktionen der Kategorie Archiv-Browser.
- Verwenden Sie [Bewegung & Kampf](#placement_studio) um unterstützte Ausrüstungsplatzierung, Sockel, Animationsersetzungen und die Kampfereignisse einer Bewegung zu prüfen.
- Verwenden Sie [Prefab-Inspektor](#prefab_inspector) um zu ändern, woraus ein Prefab besteht, und es als Mod zu speichern.
- DDS-Einträge hier ansehen und extrahieren, ohne sie zu bearbeiten.
- Sicherung wiederherstellen... stellt die Archivdateien wieder her, die eine ältere CDMW-Version im Spiel geändert hat, aus der Sicherung, die sie damals angelegt hat. Es fragt vor dem Schreiben nach und stellt nur die Dateien wieder her, die diese Sicherung enthält. CDMW selbst ändert die Spielarchive nicht mehr; alles, was es erstellt, ist eine Mod. Es schreibt eine Datei nur innerhalb des Spielordners zurück, auf den CDMW eingestellt ist; eine Sicherung für einen anderen Spielordner wird abgelehnt, bevor etwas geschrieben wird, und die Meldung nennt die Datei.
- Entfernen, was ein älteres CDMW installiert hat... entfernt die Overlays und den Spiel-Loader, die CDMW bis 0.11.0-alpha.31 in den Spielordner installieren konnte. Es prüft zuerst und listet jeden Ordner, jede Datei und jeden Eintrag auf, den es entfernen wird; es entfernt nur, was nachweislich von CDMW stammt, und führt alles andere als nicht zu CDMW gehörend auf. Ihr ASI-Loader und Ihre Spielstand-Sicherungen bleiben erhalten, und die Gegenstandsnummern, die **An DMM senden** nutzt, werden zuerst in den CDMW-Ordner übernommen. Es fragt, bevor es etwas entfernt, verweigert die Arbeit, solange das Spiel oder DMM läuft, und sichert jede Datei, die es ändert, sodass Sicherung wiederherstellen... alles zurückholt. Meldet die Prüfung, dass die Mount-Liste der aktuellen Spielversion noch Ordner von CDMW nennt, nutzen Sie zuerst in Steam „Integrität der Spieldateien überprüfen“ und prüfen dann erneut.
- Sounds als lose DMM-Mods ersetzen und Soundbanks bearbeiten: **WAV als lose Mod importieren** für eine `.wem`, und **Eingebetteten Sound als lose Mod ersetzen** oder **Soundbank als lose Mod bearbeiten** für eine `.bnk`. Die installierten Spielarchive werden nicht geändert. Siehe [Archiv-Browserhandbücher](#archive_guides).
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

- **Gegenstandsfinder** öffnet die gemeinsam getragenen Teile eines Gegenstands in Archive durchsuchen.
- Die Materialvarianten des Gegenstands werden verwendet, sein fallengelassenes Bodenmodell bleibt außen vor.
- **Set-Bestandteile** gruppiert das Set nach Datei.
- Wenn Sie eine Datei wählen, werden ihre Teile hervorgehoben und das Set bleibt sichtbar.

- **Szene** ist eine in der Größe verstellbare Liste von Dateien und Teilen neben der 3D-Vorschau.
- Setzen Sie ein Häkchen, um eine Datei oder einen Teil anzuzeigen, auch noch nicht geladene Prefab-Teile wie eine Schwertscheide.
- Zeigen Sie auf etwas, um es hervorzuheben, und klicken Sie zum Auswählen.
- Klicken Sie in einen freien Bereich oder drücken Sie Esc, um die Auswahl aufzuheben.

- Verwenden Sie **Alle anzeigen** oder **Isolieren** im Bereich oder im Kontextmenü.
- Das Menü bietet auch **Verstecken** und **Nur diese Datei in der Vorschau anzeigen**.
- Wählen Sie **Angehakte Teile im Mesh-Editor öffnen** um alle Dateien mit mindestens einem angehakten Teil in einer Sitzung zu öffnen.
- Nicht angehakte Teile bleiben ausgeblendet.

- **Zur Szene hinzufügen** sammelt Modelle aus verschiedenen Gegenständen oder Ordnern in einer Vorschau.
- Klicken Sie in der Dateiliste mit der rechten Maustaste auf ein Modell und wählen Sie den Eintrag: Das Modell wird mit den Modellen angezeigt, die bereits in der Vorschau sind.
- Auf dem angezeigten Modell gewählt, beginnt der Eintrag eine Szene mit diesem Modell.
- Suchen Sie das nächste Modell und fügen Sie es ebenfalls hinzu; die Szene bleibt erhalten, während Sie suchen, und Bereich leeren beendet sie.

- **Aus Szene entfernen** im Kontextmenü des Szene-Bereichs nimmt eine Datei aus der Szene.
- Bleibt ein Modell übrig, zeigt die Vorschau es allein.
- **Angehakte Teile im Mesh-Editor öffnen** öffnet die Modelle der Szene als eine Sitzung, und **Mod erstellen** schreibt jede geänderte Datei in einen Mod.

- Eine Szene enthält bis zu 33 Modelle, und nur .pac-Modelle können hinzugefügt werden.
- Jedes Modell wird in seinem eigenen Modellraum gezeichnet: Rüstung sitzt passend am Körper, eine Waffe oder Requisite dagegen an ihrem eigenen Ursprung.

> [!NOTE]
> Zur Szene hinzufügen verschiebt nichts an seinen Platz.

- Ein von Ihnen hinzugefügtes Modell wird in seiner Standard-Materialvariante gezeichnet; die Teile eines Gegenstandssets behalten die Farben des Gegenstands.
- Wählen Sie Nur diese Datei in der Vorschau anzeigen auf einem Modell der Szene, um eine neue zu beginnen.

- Archive durchsuchen zeigt den Bereich für jedes Modell.
- Modellbibliothek, Neuen Gegenstand erstellen, Charakterfinder und die Referenzvorschau zeigen ihn bei mehrteiligen Modellen.

- Der Gegenstandsfinder zeigt ermittelte Schiffssymbole und Modellverknüpfungen; bei nicht verfügbaren Symbolen bleibt die Buchstabenkachel erhalten.
- Die Körper- und Gesichtssuche liest Charakternamen aus dem Grundspiel und dem DLC.

- Das DLC liefert eigene Kopien von etwa 13.500 Basisdateien mit, vor allem Texturen, Leveldaten und Modelle.
- Archiv-Browser, Vorschauen und Editoren öffnen die Kopie des DLC, die das Spiel voraussichtlich anstelle der Basisdatei lädt.
- Die Suche nach Gegenstandsnamen findet auch DLC-Gegenstände.
- Texturpakete können Texturen ersetzen, die nur das DLC mitliefert; ein solches Paket setzt das installierte DLC voraus.
- Audioeinträge bieten WAV als lose **Mod** importieren an, das eine lose Mod für DMM schreibt, statt die Spielarchive zu ändern.

1. Archive durchsuchen und die Texturersetzungsvorschau zeigen unterstützte DDS-Texturen auf der GPU.
1. Wählen Sie RGB, R, G, B oder A, eine Mip-Stufe und optional die Rekonstruktion von Normalen-Z; nutzen Sie Einpassen, 100 %, Zoom und Verschieben.

- Vorzeichenbehaftete Kanäle reichen von Schwarz bei -1 bis Weiß bei +1.

> [!NOTE]
> Nicht unterstützte Eingaben verwenden Bildvorschauen.

- Die Bearbeitungsfläche bleibt unverändert.

Wenn eine DDS-Vorschau Rohbytes anzeigt, öffnen Sie Einzelheiten und geben Sie in Ihrem Bericht den Dateipfad und die mit Decoded preview failed beginnende Zeile an.

> [!NOTE]
> Lesbare Zeichenfolgen allein geben keinen Aufschluss über den Dekodierungsfehler.

- Vorbereitete Archivdateien und der DDS-Vorschau-Cache unterstützen lange Windows-Pfade ohne Änderungen an den Windows-Einstellungen.
- Falls der Zugriff weiterhin fehlschlägt, werden unter Details der Betriebssystemfehler und die Pfadlänge angezeigt.

- Öffnen Sie den DDS-Eintrag erneut oder wählen Sie Aktualisieren, um eine fehlgeschlagene Vorschau erneut zu versuchen.
- Die ersatzweise Anzeige von Rohbytes wird nicht als erfolgreiche Vorschau gespeichert.

1. Die Aktionen neben der Vorschau zeigen, welche Bearbeitungen oder Exporte für den gewählten Eintrag verfügbar sind.

- Wenn die referenzierten Texturen eines Modells nicht verfügbar sind, zeigt die Vorschau dessen Geometrie mit der Warnung Texturen nicht verfügbar.
- Standardtexturen eines anderen Materials werden nicht übernommen.

**Aktionen > Bearbeitete Ergebnisse...** listet Meshes auf, die während der aktuellen App-Sitzung aus dem Mesh-Editor hinzugefügt wurden, sodass Sie eines für einen weiteren Durchgang öffnen können.

#### In DMM eingebundene Mods (experimentell)

- Wenn DMM 5 Mods über `bin64\dmm\manifest.tsv`, öffnen Archive durchsuchen, Vorschauen, Mesh-Editor, Textur-Editor und Extrahieren die von DMM eingebundenen Dateien anstelle der Spieldateien, während Spieltabellen unverändert bleiben.
- Vorschauen zeigen ein DMM-Mod-Abzeichen und Details nennt die aktive Mod; CDMW ändert niemals Dateien von DMM.

Klick **DMM-Mods** in der Symbolleiste von „Archive durchsuchen“, um direkt zu **Mod-Verwaltung > In DMM eingebunden**, jede eingebundene Datei und etwaige Überschneidungen zwischen aktivierten Mods prüfen, sofort zwischen DMM und Originalvorschau wechseln, „Archive durchsuchen“ filtern oder eingebundene bzw. überschriebene Meshes und DDS-Texturen direkt öffnen.

#### Skinned-Decal-Sequenzen

- Klicke im Archivbrowser mit der rechten Maustaste auf eine PASEQ und wähle Skinned-Decal bearbeiten..., um vorhandene Texturpfade und Decal-Einstellungen zu ändern und eine lose Kopie zu speichern.
- Nur gespeicherte Einstellungen werden angezeigt; fehlende behalten ihre Spielvorgaben.
- Texturpfade dürfen ihre Länge ändern.
- Unverändertes Speichern erhält die Originalbytes; bearbeitete Dateien werden erneut geöffnet und auf unbeabsichtigte Änderungen geprüft.

> [!WARNING]
> Dieser experimentelle Editor unterstützt Skinned-Decal-Sequenzen mit Metadatenversion 3 und Serialisierung 13/14.

> [!NOTE]
> Er fügt keine Ereignisse oder Einstellungen hinzu, installiert den Effekt nicht und prüft weder Überblendung noch Anbindung oder Entfernung im Spiel.

#### GLB-/FBX-/OBJ-Export

- **Einstellungen** > Leistung > Texturlimit beim Mesh-Export begrenzt die längste Seite auf 512, 1K, 2K, 4K oder 8K.
- Automatisch behält die üblichen Exportgrößen bei.
- Für große Meshes empfiehlt sich 2K.
- Kleinere Bilder und Originaldateien bleiben unverändert.

- Wählen Sie für ein einzelnes PAC-, PAM- oder PAMLOD-Modell Dieses Modell als GLB exportieren.... GLB steht für die Bearbeitung mit Rig an erster Stelle; FBX und OBJ bleiben verfügbar.
- GLB enthält begleitende Metadaten und gefundene Texturen sowie Gewichte, wenn Skelett und Knochenzuordnung aufgelöst werden können.
- Bewahren Sie die Begleitdateien für die Round-trip-Bearbeitung zusammen auf.
- Beachten Sie Exportwarnungen: Bei fehlendem Skelett oder ungeklärter Zuordnung enthält der Export keine nutzbaren Gewichte.
- OBJ enthält nur Geometrie.

- Für Rüstungen und Kleidung von NSCs unter `character/model/3_npc/`, **GLB** und **FBX** verwenden Exporte das Spielerskelett für Volk und Körper des NSCs.
- Einige wenige Teile haben kein Rig: Kein Skelett im Spiel enthält alle ihre Knochen, daher lassen sie sich nur ohne Skelett und Gewichte exportieren.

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
1. Verwenden Sie **Aktualisieren** nach einem Spielupdate. Die Schaltfläche wechselt zu **Abbrechen** sobald die Versionsprüfung beginnt. Scannen und das Feld für den Spielordner bleiben bis zum Ende der Aktualisierung gesperrt.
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
- Pfeile finden Sie unter **Waffe > Pfeile / Munition** im Gegenstandsfinder.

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

1. Klicke im Archiv-Browser auf **Aktionsdiagramme** und wähle **Aktionsdiagramm nach Charakter finden...**, wähle den Waffenslot eines Charakters und klicke auf **Diagramm bearbeiten**. Du kannst auch mit der rechten Maustaste auf ein Aktionsdiagramm (.paac) klicken und **Aktionsdiagramm bearbeiten (Experimentell)...** wählen.
1. Drücke Strg+F, um gleichzeitig nach Charakter, Slot und Aktionsdiagramm zu suchen, oder füge einen .paac-Pfad ein.
1. Unter jedem Slot listet die Suche die Diagramme auf, die das Diagramm des Slots einbindet. Welches Diagramm abgespielt wird, hängt von den ausgerüsteten Waffen ab; prüfe also den Slot für diese Ausrüstung und die Diagramme, die er einbindet: Kliffs Leerlauf mit zwei Waffen kommt aus dualweapon_upper, das sein SubWeapon-Diagramm einbindet.
1. Wähle auf dem Tab Animationen eine Animation aus. Ändere ihren Clip, Blend-Space, Körpermaske (MaskPart) oder Gekoppelter Unterkörper-Clip und klicke auf **Für diese Animation festlegen**; andere Animationen, die denselben Clip abspielen, behalten ihren. Eine Änderung von Gekoppelter Unterkörper-Clip aktualisiert den Abgleich-Hash automatisch.
1. **Clip-Länge übernehmen** setzt das Clip-Ende der Animation auf die Länge des Clips im Feld Clip. **Im Archiv-Browser zeigen** findet diesen Clip, damit du ihn in der Vorschau ansehen kannst, während der Editor geöffnet bleibt.
1. Klicke auf **Andere Diagramme mit diesem Clip...**, um zu sehen, welche anderen Diagramme den ausgewählten Clip abspielen und welche Charaktere sie nutzen. Das Spiel wählt ein Diagramm nach Charakter und Waffe in der Hand, also markiere jedes Diagramm, das sich ändern soll, und klicke auf **In markierten Diagrammen ändern**; sie erhalten beim Export dieselbe Clip-Änderung im selben Mod.
1. Gib neue Zeitwerte in der Spalte Neu unter Zeitsteuerung ein. Die Diagramm-Geschwindigkeitsrate über den Tabs skaliert das ganze Diagramm.
1. Manche Bewegungen wie Ausweichen und Rollen werden eventuell aus dem Unterkörper-Diagramm des Charakters abgespielt (bei Kliff basic_lower). Wenn eine Zeitänderung im Spiel nicht sichtbar ist, prüfe auch dieses Diagramm.
1. Wähle unter Frame-Ereignisse ein Ereignis aus, um seinen Sockel, das Ausrüstungsteil, den Effekt, das Prefab oder den Sequenzer oder den Modus und die Überblendzeit eines Sockel-Ereignisses zu ändern. Wähle „Nur diese Animation“ oder „Jede Animation, die dieses Ereignis verwendet“ und klicke dann auf „**Ereignisfelder festlegen**“. Kampfereignisse (Angriff, Projektil, Sound, Stimme, Zeitskalierung, Kamerawackeln, Rotation und Illusion) listen außerdem typisierte Zahlen, und Sound-Ereignisse zeigen ihre Wwise-Namen; was eine Zahl im Spiel bewirkt, ist nicht belegt.
1. Wähle auf dem Tab Namen und Pfade eine Tabelle, wähle einen Eintrag aus und klicke auf **Überall ersetzen**, um jede Verwendung im Diagramm zu ändern.
1. Klicke auf **Anwenden und neu lesen**. Die Tabellen und die Änderungsliste zeigen jetzt, was das bearbeitete Diagramm enthält.
1. Klicke auf **DMM-Mod exportieren...**, gib dem Mod einen Namen und klicke auf **An DMM senden**; aktiviere ihn dann in DMM und klicke auf Mount. **Mod-Ordner speichern...** schreibt denselben Mod-Ordner an einen anderen Ort.
1. Um mehrere Diagramme als einen Mod auszuliefern, exportiere jedes Diagramm unter demselben Mod-Namen und setze den Haken bei Die anderen Diagramme in einem Mod mit diesem Namen behalten. Um einen Mod später fortzusetzen, klicke auf **Aktionsdiagramme**, wähle **Aktionsdiagramm-Mod öffnen...** und wähle seinen Ordner.
1. Filtere die Diagramme nach Name oder Ordner. Der Export in eine neue Mod umfasst nur das ausgewählte Diagramm und verknüpfte Änderungen. Mods mit losen Dateien bleiben unverändert.

Nur die oben aufgeführten Felder können hier geändert werden.

> [!NOTE]
> - Verzweigungen, Bedingungen und andere Inhalte von Frame-Ereignissen bleiben wie ausgeliefert, und die gemeinsamen commonactioninfo-Tabellen können nicht bearbeitet werden; Bewegung & Kampf bearbeitet Kampffenster und Werte von Verzweigungsfenstern und fügt Frame-Ereignisse und Fenster hinzu oder entfernt sie.
> - CDMW warnt, wenn ein Clip, Blend-Space oder Sequenzer nicht in den Archiven des Spiels ist oder wenn ein Sockel-, Teil- oder Effektname nicht im Diagramm vorkommt; ein Sockel oder Teil, den der Charakter nicht hat, bewirkt nichts.

- Ist ein neuer Clip länger oder kürzer, passe die Start- und Endzeiten der Animation an.
- Clip-Änderungen (sobald jedes Diagramm, das den Clip abspielt, geändert wurde), die Tempo-Rate des Diagramms und Tempo-Fenster funktionierten im Spiel; das Setzen der Körpermaske auf FullBody in den Idle-Zeilen von fist_upper wurde ebenfalls extern als im Spiel funktionierend gemeldet.

> [!WARNING]
> Andere Timing-Werte, Ereignisänderungen, andere Masken sowie gekoppelte Unterkörper-Clips wurden noch nicht im Spiel getestet.

- Die Asset-Familie listet die Ereignismetadaten eines Clips, seinen Distanz-LOD und die Kopien in anderen Sprachausgaben als Pfadstruktur auf.
- Ein Lippensynchron-Clip und die Sprachzeile mit demselben Namen und derselben Sprache werden als Zeilenname gepaart; keine der Dateien nennt die andere.
- Die Details von Wwise-Sounds zeigen Codec, Länge, Schleifenpunkte und Marker.

> [!NOTE]
> Die Suche ist schreibgeschützt und kann abgebrochen werden.

Dateien über 32 MiB werden übersprungen; die Suche läuft in begrenzten Stapeln ohne festes Gesamtlimit für die gelesenen Bytes weiter, bis zu 2.000 Ergebnissen.

> [!NOTE]
> Prüfe die Anzahl übersprungener, unlesbarer und nicht unterstützter Dateien; keine Treffer bedeutet nicht ungenutzt.

- Um zu ändern, wie schnell Bewegungen abgespielt werden, nutze [Bewegung & Kampf](#placement_studio) unter Erstellen.
- Klicken Sie auf **Aktionsdiagramme** und wählen Sie „Animationstempo in Bewegung & Kampf (Experimentell)...“, oder klicken Sie rechts auf ein Aktionsdiagramm (.paac), um Bewegungen & Animation > Tempo festlegen für den Satz dieses Diagramms zu öffnen. „In Bewegung & Kampf öffnen“ zeigt Kampfereignisse und Combos des Diagramms.

> [!WARNING]
> Spieltabellenwerte bearbeiten bietet außerdem KI-Bewegungsgeschwindigkeiten und die Tempo-Rate geschobener Objekte an (experimentell, im Spiel nicht getestet).

#### Rohbytes prüfen und patchen (Erweitert)

1. Klicke im Archiv-Browser mit der rechten Maustaste auf eine beliebige Archivdatei und wähle Hex prüfen / patchen (Erweitert)..., oder klicke im Aktionsdiagramm-Editor auf Rohbytes prüfen (Erweitert)..., um direkt zum ausgewählten Animations-Header zu springen.
1. Stöbere zuerst im schreibgeschützten Modus: Nutze Zum Offset (standardmäßig hexadezimal oder d: für dezimal), Abschnitt oder Suchen (Hex-Bytes oder ASCII-Text), um durch die Datei zu springen. Bei .paac- und .paacdesc-Dateien hebt CDMW decodierte Abschnitte hervor und erläutert bekannte Felder der Animations- und Knoten-Header.
1. Um Bytes zu ändern, aktiviere In-Place-Byte-Bearbeitung aktivieren (Erweitert), wähle Hex-Bytes oder einen Little-Endian-Zahlentyp (u8, i8, u16, i16, u32, i32, f32), gib den Wert ein und klicke auf Patch anwenden. Prüfe Geänderte Bytes (Diff) sowie mögliche Strukturwarnungen und klicke dann auf **DMM-Mod exportieren...** oder Gepatchte Datei speichern....

In-Place-Bearbeitungen behalten die ursprüngliche Dateilänge bei (kein Einfügen oder Löschen von Bytes) und ändern niemals die eigenen Archive des Spiels.

> [!WARNING]
> Rohe Byte-Patches sind experimentell, an den genauen Spiel-Build gebunden und noch nicht im Spiel getestet.

#### Spieltabellenwerte bearbeiten

1. Wählen Sie im Archiv-Browser eine dekodierte Spieldatentabelle (`.staticinfoheader` oder `.staticinfobody`) und klicken Sie auf **Tabelle bearbeiten...**, oder klicken Sie mit der rechten Maustaste darauf und wählen Sie **Spieltabellenwerte bearbeiten...**.
1. Wählen Sie eine unterstützte Tabelle und klicken Sie auf **Tabelle laden**. Gängige Gameplay-Tabellen öffnen mit kuratierten Bezeichnungen; aktivieren Sie **Alle sicheren Werte (Experimentell)** (bei den übrigen dekodierten Tabellen automatisch aktiv), um jede geprüfte Zahl fester Breite oder jeden Schalter zu bearbeiten, während Schlüssel, Anzahlen und Referenz-IDs schreibgeschützt bleiben.
1. Filtern Sie Zeilen nach lokalisiertem Namen, internem Namen oder Schlüssel (bei Bedarf Mehr anzeigen nutzen), filtern Sie Felder oder aktivieren Sie **Schreibgeschützte Felder anzeigen** zur Orientierung. Bei untypisierten Rohfeldern wechseln Sie zwischen Vorzeichenlose Ganzzahl, Ganzzahl mit Vorzeichen und Gleitkommazahl, um lesbare Zahlen anzuzeigen oder einzugeben.
1. Wählen Sie einen Wert, geben Sie den neuen Wert ein und klicken Sie auf **Wert festlegen**, oder nutzen Sie Stapelbearbeitung (Festlegen, Multiplizieren oder Addieren mit optionalem Min und Max) und klicken Sie auf **Zum Mod hinzufügen**, um alle passenden Zeilen auf einmal vorzumerken.
1. Benennen Sie den Mod und klicken Sie auf **DMM-Mod schreiben…**, aktivieren Sie ihn in DMM und klicken Sie auf Mount. Verwenden Sie **Vorhandenen Mod öffnen…**, um einen früher geschriebenen Tabellen-Mod neu zu laden, oder **Lose Dateien exportieren…**, um die bearbeiteten Tabellendateien in einem Ordner zu speichern.

- **DMM-Mod schreiben…** bettet .cdpatch-Rezepte in das Mod-Manifest ein, damit **Konflikt-Inspektor** und **Patch-Zustand** kompatible Mods zusammenführen und neu anwenden können.
- Drop-Chancen werden in Millionsteln angegeben: 1.000.000 entspricht immer.

> [!NOTE]
> Nur Werte fester Breite können geändert werden (keine Textänderungen oder neuen Zeilen); reine DLC-Zeilen sind aus Gründen der DMM-Kompatibilität gesperrt, und keine dieser Änderungen wurde im Spiel getestet.

Um Tabellenänderungen mit einem neuen Gegenstand auszuliefern, verwenden Sie **Spieltabellenänderungen…** im Werte-Schritt von Neuen Gegenstand erstellen.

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

- **Verwendet von / Komponenten** verknüpft gemeinsame Meshes und Erscheinungsbilder.
- Doppelklicken Sie auf einen Treffer oder wählen Sie **Direkte Dateien anzeigen** für die exakten Dateien in Archive durchsuchen.

1. Verwenden Sie **Zugehörige Dateien anzeigen** für seine Abhängigkeiten.

- Vorschaubilder werden beim Durchsuchen geladen.

- Die Gesichtsvorschau und **FBX exportieren…** enthalten Augen, Brauen und weitere Gesichtsteile des Erscheinungsbilds.
- **Direkte Dateien anzeigen** listet bei einem Gesichtstreffer weiterhin nur die Kopfdatei auf.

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

#### Die Teile eines NPC finden

- Nach dem Scan öffnen Sie **NPC-Finder** in „Archive durchsuchen“, oder wählen Sie **Im NPC-Finder öffnen** in der Körper- und Gesichtssuche.
- Suchen Sie einen Namen wie *Ross*, einen internen Namen, eine Aussehensdatei oder eine Charakter-ID; eine genaue ID zeigt nur diesen Charakter.
- **Typ** beschränkt die Liste auf NPCs, Kreaturen, Reittiere oder den Spieler, und **Mit Rüstung** blendet Aussehen ohne Rüstung aus.

- Wenn Sie einen NPC auswählen, werden die Teile seiner Aussehensdatei aufgeführt: zuerst die Rüstung aus jedem `<Armor>` -Prefab, mit seinem Slot (Upperbody, Lowerbody, Cloak, Foot, Hand, Helm), dann Körper, Kopf und Haare.
- Ein NPC mit mehreren Aussehensvarianten hat eine Variantenliste.
- Der erste Scan einer Sitzung liest jede Aussehensdatei und jedes Prefab; spätere Öffnungen nutzen einen Cache.

- **Outfit in „Archive durchsuchen“ anzeigen** zeigt jedes Teil des Outfits als getragenes Set, **In „Archive durchsuchen“ anzeigen** zeigt das ausgewählte Teil, und **Im Mesh-Editor öffnen** öffnet das ausgewählte Teil.
- **In „Neuen Gegenstand erstellen“ verwenden** startet mit einem Gegenstand, der das Teil verwendet, sofern einer bekannt ist.
- **Getragen von** listet jedes Aussehen auf, das dasselbe Modell oder Prefab verwendet.
- **Liste exportieren…** speichert das Outfit als CSV oder Text.

- Ein Teil, dessen Prefab oder Modell nicht in den Archiven liegt, bleibt mit dem Grund aufgeführt.
- CDMW liest hier nur die Dateien und ändert nichts.

| Ziel | Verwenden Sie | Notizen |
| --- | --- | --- |
| Suchen Sie ein Charakter- oder Gegenstandsmodell | Suchen Sie nach Dateistamm, Ordner oder Namen im Spiel; Verwenden Sie das **Gegenstandsname** Spalte, wenn verfügbar. | Der Tooltip identifiziert direkte Namen und abgeleitete Navigationsnachweise, ohne eine zweite Tabellenspalte für die Konfidenz aufzuwenden. |
| Angeben, welches Duplikat aktiv ist | Lesen Sie die **Staat** Spalte. | **Aktive Mod** ist die Ersatznutzlast, die derzeit ein Original übertrifft; **Schattiertes Original** oder **Verdeckte Mod** bedeutet, dass eine andere Zeile mit demselben virtuellen Pfad Priorität hat. |
| Von einem Modell verwendete Texturen finden | Wählen Sie das Modell aus und klicken Sie auf **Asset-Familie**. | Gelöst bedeutet, dass die App einen Archiveintrag gefunden hat; Teilweise bedeutet, dass Metadaten vorhanden sind, aber einige Texturdecodierungen oder Archivdaten unvollständig sind. |
| Geräteplatzierung überprüfen | Öffnen **Bewegung & Kampf**. | Bereiten Sie das Ziel und den Ersatz vor, vergleichen Sie deren Platzierung und Animation und überprüfen Sie dann die genauen Dateien vor dem Export. |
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
- [Gemälde](#new_item_studio-2)
- [Identität](#new_item_studio-3)
- [Paket fortsetzen](#new_item_studio-4)
- [Modell und Platzierung](#new_item_studio-5)
- [Werte, Vorteile & Preise](#new_item_studio-6)
- [Visuelle Effekte](#new_item_studio-7)
- [Verteilung](#new_item_studio-8)
- [Ausgabe](#new_item_studio-9)
- [Fehlerbehebung](#new_item_studio-10)
- [Beispiele aus der Praxis](#new_item_studio-11)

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
1. **Werte, Vorteile & Preise**: Vergleiche rohe Spielwerte mit der Vorlage, wähle Gameplay-Vorteile, Sockel und Boni und prüfe Reparaturen, Gegenstandsregeln und Spieltabellenänderungen in Tabs neben einer Übersichtskarte. Erweiterte Werteänderungen bleiben experimentell.
1. **Visuelle Effekte**: Wähle einen visuellen Effekt getrennt von Gameplay-Vorteilen, platziere ihn und beurteile ihn auf dem Tab „Bühne“. Wende die vorbereitete Effektplatzierung vor der Planung an.
1. **Verteilung**: Prüfen Sie Händler, Herstellungsrezepte, unterstützte Belohnungsquellen und Gegenstandsgruppen. Gespeicherte Verteilungswege fließen in den endgültigen Plan ein.
1. **Ausgabe**: **Plan erstellen** ist schreibgeschützt. Exportieren Sie einen DMM-Mod-Ordner oder ein .cdmw-Gegenstandspaket.

Gültige Vorlagen-Sockel bleiben erhalten.

> [!NOTE]
> Die Übertragung von Rüstungsgewichten benötigt eine kompatible Vorlage oder einen verifizierten Körper als Quelle; deaktivieren Sie die Vorlagenphysik und prüfen Sie die Warnungen unter **Plan erstellen**.

- Jeder Mesh-Abschnitt ist auf 65,535 Vertices begrenzt.
- Färbungen importierter Modelle sind standardmäßig ausgeschaltet.

> [!NOTE]
> Effekte dienen als angenäherte Vorschau und fügen keinen Elementarschaden hinzu.

> [!WARNING]
> Ein erfolgreicher Build oder Spielstart bestätigt weder das Ausrüsten noch Aussehen, Werte oder Verhalten in einem Spielstand.

<a id="new_item_studio-1"></a>

### Vorlage

1. Beginnen Sie mit einer Vorlage derselben Ausrüstungsfamilie.
1. Behalten Sie für einen ersten Test deren Originalmodell, vergeben Sie einen Namen, wählen Sie einen unterstützten Händlerweg und erstellen Sie ein separates Paket.

- So prüfen Sie Identität und Verteilung, bevor Sie importierte Geometrie, Materialien oder Effekte hinzufügen.

- Tragbar von unter der Vorschau von **Vorlage** fügt Kliff, Damiane oder Oongka hinzu, ohne übernommene Träger oder die Modellpassform zu ändern.
- Wähle für einen weiblichen Kliff weiterhin Kliff.
- DMM-Exporte und .cdmw-Pakete speichern die Auswahl; ein Vorlagenwechsel setzt sie zurück.

> [!NOTE]
> Das Ausrüsten muss noch im Spiel geprüft werden.

> [!NOTE]
> Zu den Vorlagen gehört auch Ausrüstung, die kein spielbarer Charakter trägt: Pferdeausrüstung, Haustierausrüstung, Rüstung für Reittiere und den Drachen, Schiffsteile, Wagenteile und Kriegsmaschinenteile.

- Für diese zeigt Tragbar von statt der Charakterauswahl, wer die Vorlage trägt: ihre Art, die Pferderassen, Haustiere, Schiffsrümpfe oder Wagen, für die ihre Modelle gemacht sind, und wie viele getragene Modelle sie hat.
- Es zeigt sie nur an.
- Getragen von, neben der Kategorie, listet die Vorlagen einer Art auf einmal, mit der Anzahl je Art; Alle listet jede Vorlage.
- Neue Gegenstände aus diesen Vorlagen sind im Spiel nicht getestet.

- Bei Rüstungen und Kleidung kann „Modell und Platzierung“ ein über DMM installiertes Modell als Anpassungsreferenz anzeigen: Wählen Sie unter der Vorschau im Bereich „Anpassungsreferenz — nur Vorschau“ die Option „Installierte Modelle durchsuchen…“.
- Wählen Sie einen installierten Mod, einen Ausrüstungsteil und ein Modell, dann „**Anpassungsreferenz anzeigen**“.
- Vergleichen Sie es neben Ihrem Gegenstand oder verwenden Sie die Überlagerungsansicht.
- **Importieren** Sie Ihr eigenes Modell und wählen Sie „**Platzierung anwenden**“, um den Gegenstand zu ändern.
- Die installierte Referenz und ihre Texturen werden niemals in DMM-Exporte oder .cdmw-Pakete übernommen. „Referenz entfernen“ entfernt sie aus der Vorschau.

- Öffne die Auswahl erneut oder nutze DMM aktualisieren, um installierte Updates einzulesen; eine aktualisierte Referenz muss erneut gewählt werden.
- Mods bleiben separat installiert.

> [!NOTE]
> CDMW liest weder private CC-Profile noch wendet es deren automatische Anpassungsregeln an.

- Neue Gegenstände mit Originalteilen des Spiels können diese Regeln im Spiel nutzen; eigene Teile benötigen eine eigene Anpassung.
- Tragbar von schreibt die Zulässigkeit direkt in den neuen Gegenstand, unabhängig von Equip All Armor.
- Eine uneingeschränkte Vorlage erlaubt bereits alle Charaktere.

- Neue Teile werden als zusätzliche Registrierungen für DMM ab Version 4.4.0 exportiert; die gemeinsame Teiletabelle bleibt erhalten.
- Aktiviere in DMM neben dem Archiv auch den Eintrag für Gegenstandsregistrierungen.

> [!NOTE]
> CDMW fügt keine doppelten CC/FAF/FAM-Teilregeln hinzu.

Färbungen neuer Modelle benötigen eigene Zeilen für den Modellpfad und unterstützte Materialzuordnungen.

> [!NOTE]
> Vorschau- und Exportprüfungen belegen weder Passform noch Anlegbarkeit im Spiel.

<a id="new_item_studio-2"></a>

### Gemälde

> [!WARNING]
> **Neues Gemälde (Experimentell)...**, neben Suchen auf der Seite **Vorlage**, fügt eigene Bilder als neue Gemälde hinzu.

1. Wählen Sie einen Rahmen (die Rahmen, die die Gemälde des Spiels verwenden, nach Größe aufgelistet), ein PNG- oder JPG-Bild und ob das Bild die Leinwand füllt oder ganz gezeigt wird.

- Geben Sie einen Namen und eine Beschreibung ein; Englisch ist erforderlich, andere Sprachen greifen darauf zurück.
- **Gemälde hinzufügen** fasst mehrere Gemälde in einem Bau zusammen.

- Die Mitte des Dialogs zeigt das Ergebnis.
- **Vorderansicht** zeichnet den gewählten Rahmen maßstabsgetreu mit Ihrem Bild auf der Leinwand, so weich wie die Textur, die der Build schreibt.
- **3D-Ansicht** zeigt das Mesh des Rahmens aus dem Spiel mit Ihrem Bild auf der Leinwand, in der 3D-Vorschau von Neuen Gegenstand erstellen; ziehen zum Drehen, scrollen zum Zoomen.
- Beides ist nicht das Spiel selbst.
- **Build-Protokoll**, neben der Statuszeile, zeigt, was der letzte Build geschrieben hat.

- **Mod bauen** schreibt einen DMM-Mod-Ordner.
- Jedes Gemälde erhält einen eigenen Gegenstand, ein eigenes Gimmick und ein eigenes Wohnobjekt mit neuen Schlüsseln und kommt in die Wohngruppe der Gemälde.
- Das Mesh des Rahmens wird geteilt, und das Bild wird zu einer eigenen Textur, sodass kein Gemälde des Spiels ersetzt wird.
- Um später weitere Gemälde hinzuzufügen, bauen Sie sie in denselben Ordner; die vorhandenen Gemälde bleiben erhalten.
- Ein Ordner mit einem anderen Mod wird abgelehnt.

- Ein neues Gemälde übernimmt Preis und Wissenseintrag eines Spielgemäldes mit demselben Rahmen und wird keinem Laden und keiner Gegenstandsgruppe hinzugefügt.
- Eigene Gemälde wurden im Spiel nicht getestet: Ob sie im Einrichtungsmenü erscheinen und wie ein Spieler eines erhält, ist nicht geklärt.

<a id="new_item_studio-3"></a>

### Identität

1. Name und Beschreibung bestimmen, was Spieler sehen.

- Automatische technische Kennungen vermeiden bekannte Kollisionen; Manuell ist eine erweiterte Wahl.
- Ein anderer Mod-Ordnername ändert Paketmetadaten, nicht die Gegenstandsidentität.
- Beim Aktualisieren eines vorhandenen unabhängigen Pakets muss dessen gewählte Paketidentität ausdrücklich erhalten bleiben.

<a id="new_item_studio-4"></a>

### Paket fortsetzen

- **Entwürfe & Mods** führt jedes .cdmw-Gegenstandspaket auf, das Sie hier schreiben.

1. Wählen Sie dort **Weiter bearbeiten**, um den Gegenstand mit den Einstellungen wieder zu öffnen, mit denen er geschrieben wurde.

- Erstellen Sie den Plan und wählen Sie dann im Schritt **Ausgabe** Fortgesetztes Paket aktualisieren, um ihn mit derselben Identität zurückzuschreiben.

- Ein fortgesetzter Gegenstand behält das fertige Modell aus dem Paket, mit Platzierung und Materialien wie geschrieben.
- Um Platzierung, Transparenz, Oberfläche oder Shader-Einstellungen zu ändern, importieren Sie das Quellmodell erneut.
- Ein eigenes Symbol, dessen Bild verschoben wurde, behält das Symbol des Pakets, bis Sie ein anderes Bild wählen.

<a id="new_item_studio-5"></a>

### Modell und Platzierung

1. **Importieren** Sie das Modell zusammen mit seinen referenzierten Texturen.

- FBX verwendet die konfigurierte Blender-Programmdatei.

1. Prüfen Sie jedes Teil und jede Variante; Rüstungen benötigen kompatible Skin-Gewichte und eine unterstützte Vorlage oder einen Körperspender.

> [!NOTE]
> Ein Abschnitt darf höchstens 65.535 Vertices enthalten.

> [!WARNING]
> Eine funktionierende Vorschau allein belegt keine Exportkompatibilität.

- „**Komponenten**“ links neben der Vorschau wählt den Teil, den Sie bearbeiten.
- Rechts stehen die Einstellungen dieses Teils in Abschnitten: „Modell“ (Datei, Quelle, Gewichte, Rig und Importhinweise), „**Mesh-Editor und Stoff**“, dann „Platzierung“, „Darstellung“, „Farbstoffe“ und „Symbol“ sowie „**Körper darunter**“ für Rüstung und Kleidung. „**Platzierung anwenden**“ bleibt unten; die Ansichtsoptionen und die Passreferenz stehen unter der Vorschau.

1. Wählen Sie „**Im Mesh-Editor öffnen**“, um das importierte Modell in Teile aufzuteilen oder Stoff zu bemalen.
1. Wählen Sie Flächen aus und dann „**Teil erstellen**“, oder bemalen Sie Stoff auf der Seite „Stoff“.
1. Wählen Sie am Ende »**Abschließen und zu „Neuen Gegenstand erstellen“ zurückkehren**«.

- CDMW kehrt zurück, übernimmt die Bearbeitung und wendet die Platzierung erneut an, falls sie bereits angewendet war.
- Bleibt die Bearbeitung im Mesh-Editor, wählen Sie „**Mesh-Editor-Änderungen verwenden**“.
- Das Ausblenden eines Teils im Mesh-Editor blendet ihn nur dort aus; löschen Sie seine Flächen, um ihn aus dem Gegenstand auszuschließen.

> [!WARNING]
> Mit der **Stoffbemalung (experimentell)** legen Sie fest, welche Bereiche eines importierten Kleidungsstücks schwingen.

1. Aktivieren Sie „**Vorlagenstoff / Physik**“, wählen Sie dann auf der Seite „Stoff“ des Mesh-Editors „**Pinsel**“ und ziehen Sie über die Teile, die schwingen sollen, oder wählen Sie „**Ganzes Modell bemalen**“ für ein Kleid oder einen Umhang. „Radierer“ gibt bemalte Bereiche an die Knochen zurück.

- Bei 0 folgen die Bereiche den Knochen, bei 1 schwingen sie vollständig mit. „**Platzierung anwenden**“ bindet die bemalten Bereiche an den Stoff der Vorlage.

1. Wählen Sie daher eine Vorlage, deren Stoff ungefähr zu Ihrem Kleidungsstück passt.

> [!NOTE]
> Die Vorschau zeigt keine Stoffbewegung, und die Stoffbemalung wurde noch nicht im Spiel geprüft.

- „**Bemalter Stoff**“ legt fest, welchem Stoff die bemalten Bereiche folgen. „**Folgt dem Stoff der Vorlage**“ ist die Standardeinstellung. „**Erhält eigene Stoffführungen (experimentell)**“ entfernt die Stoffführungen der Vorlage und erstellt neue aus dem bemalten Bereich, sodass das Kleidungsstück keine Vorlage mit passendem Stoff benötigt.
- Der neue Stoff hängt dort, wo die Bemalung an unbemalte Bereiche grenzt, und an Fixierungen: Wählen Sie auf der Seite „Stoff“ des Mesh-Editors die Option „**Fixierpinsel**“ und ziehen Sie über die Stellen, die befestigt bleiben.
- Ein vollständig bemaltes Modell hat keinen unbemalten Rand und braucht daher Fixierungen.
- Ein separates bemaltes Stück, das von nichts gehalten wird, etwa ein Knopf, folgt dem nächstgelegenen gehaltenen Stoff.

- Ein großer bemalter Bereich wird auf die Obergrenze von 1.024 Stoffführungen ausgedünnt; meldet „**Platzierung anwenden**“, dass der Bereich nicht reduziert werden konnte, bemalen Sie einen kleineren Bereich. „**Stoffprofil**“ legt fest, wie sich der neue Stoff bewegt (Steifigkeit, Gewicht, Dämpfung): Das Profil der Vorlage bleibt erhalten, sofern Sie kein anderes aus dem Katalog des Spiels wählen.
- Eigene Stoffführungen werden in der Vorschau nicht angezeigt und sind nicht im Spiel geprüft.

Wählen Sie bei einem geriggten Modell vor dem Import „Gewichte“ im Abschnitt „Modell“.

> [!NOTE]
> Lehnt „**Importierte Gewichte beibehalten**“ das Modell ab, nennt der Abschnitt „Modell“ den Grund und bietet „**Mit „Von Vorlage übertragen“ erneut importieren**“ an.

**Von Vorlage übertragen** ersetzt die Gewichte des Modells durch die der Vorlage; verwenden Sie es für ein Modell, das nicht auf das Skelett dieses Spiels gewichtet wurde.

> [!NOTE]
> - Passt seine Armatur nicht zum Skelett der Vorlage, wird das Modell so verwendet, wie es erstellt wurde; prüfen Sie dann seine Platzierung.
> - **Importierte Gewichte beibehalten** behält Ihre Gewichte, aber nur auf dem eigenen Skelett der Vorlage: Wählen Sie **Rig als GLB exportieren…** in der Zeile Rig, gewichten Sie Ihr Modell in Blender auf dieses Rig, und verschieben, drehen oder skalieren Sie seine Knochen nicht und wenden Sie keine Pose als Ruhepose an.

Ein anderes Rig wird abgelehnt, und die Meldung nennt den Knochen mit der größten Abweichung.

Um eine Kreatur, ein Reittier oder ein anderes Modell, das kein Gegenstand ist, neu zu gewichten, öffnen Sie stattdessen seine PAC über „Archiv-Browser“ in „Mesh-Editor“. „**Ersatz importieren**“ bietet dort dieselben Gewichtsoptionen und „Rig als GLB exportieren“ für das jeweilige Modell.

- Rüstungen und Kleidung werden so platziert, wie sie exportiert wurden, ohne automatische Drehung oder Skalierung; exportieren Sie sie daher aufrecht stehend im Körperkoordinatensystem des Spiels.
- **An Vorlage anpassen** skaliert, dreht und verschiebt das Modell stattdessen auf die Vorlage; das Ergebnis steht in den Platzierungswerten, und **Drehung zurücksetzen** macht die Drehung rückgängig.

1. **Verschieben**, **Drehen** und **Skalierung** wählen die Vorschaugriffe.

- Platzierungszahlen erlauben genaue Werte; **Einheitlich skalieren** erhält beim Ändern einer Achse die Proportionen.

1. Prüfen Sie Charakterreferenz, Größe und Anbringung aus mehreren Blickwinkeln.
1. Wählen Sie **Platzierung anwenden** vor **Plan erstellen** und erneut nach Änderungen am importierten Modell oder seiner Platzierung.

- Aussehen und „**Körper darunter**“ gehören zur unter „**Komponenten**“ gewählten Komponente; eine abgewählte Komponente verliert auch ihre Körperschnittregel.

1. Prüfen Sie Materialien, Texturen, Leuchten, Transparenz und Symbol getrennt.

- Farbstoffe für importierte Modelle sind anfangs deaktiviert.

> [!NOTE]
> - Weiche Transparenz und gemalte Ausschnitte benötigen unterschiedliche Shader; überlappende transparente Flächen und nicht unterstützte Transmission können im Spiel anders aussehen.
> - Das Spiel zeigt auf transluzenten Teilen kein Leuchten.

1. Beachten Sie die Materialwarnungen im Plan.

- „Zugrunde liegende Teile (experimentell)“ erhält, was die Ausrüstung darunter verbergen würde: Haut, Haare oder Kleidungsschichten wie Lowerbody für die Hose, die „**Schichten suchen**“ für die Variante auflistet.
- Dabei werden gemeinsame Shrink-Regeln geändert.
- Erstellen Sie daher eine DMM-Ausgabe statt eines Item-Pakets und testen Sie im Spiel; die Vorschau zeigt es nicht.

- Darstellung fasst **Leuchten**, Transluzenz, Oberfläche und die Shader-Experimente in Karten zusammen.
- Materialfinish und Maps bietet sechs Finish-Voreinstellungen; **Auf ausgewähltes Teil anwenden** setzt Oberflächenfarbe, Rauheit und Metallic des gewählten Teils als Ausgangspunkt.
- Außerdem listet es die Texturmaps des Vorlagenmodells mit Vorschaubildern auf.
- **Ersetzen…** tauscht nur für den DMM-Export eine Map aus und **Zurücksetzen** setzt die Quelle zurück; die Vorschau zeigt weiterhin die Quelltextur.
- Farbmaps akzeptieren ein Bild, andere Maps benötigen eine DDS. „**Plan erstellen**“ hält an und nennt den Grund bei einem Gegenstandspaket, einem Gegenstand mit Varianten oder einem Ersatz, der nicht mehr auf diesem PC gespeichert ist.

- **PBR / Masken in 3D malen…** öffnet das Modell im Mesh-Editor, wo du 3D PBR Paint wählst.
- **In Blender bearbeiten…** sendet das Modell sofort an Blender, wenn es bereits im Mesh-Editor geöffnet ist, und öffnet es sonst zuerst dort.

Farbstoffe enthält Testfarbstoffe (nur Viewport).

> [!NOTE]
> Setze einen Haken bei **Testfarbstoffe am Modell in der Vorschau zeigen**, wähle einen Slot unter **Anwenden auf:** und ein Farbfeld aus **Farbpalette:**, das die Farbstoffgruppen des Spiels auflistet oder, wenn der Spielordner nicht gelesen werden kann, eine als solche gekennzeichnete kuratierte Auswahl.

- **Eigene Farbe…** wählt eine beliebige Farbe.
- **Maskenkanäle** hebt die R-, G- und B-Bereiche hervor und schaltet die Vorschau auf die Ansicht „Ebenenmaske“ um.
- **Farbstoffmaske in 3D malen…** öffnet den Mesh-Editor.
- Testfarbstoffe gelangen nie in den Entwurf oder einen Export, und kein Farbstoff wurde im Spiel mit den Palettenfarben verglichen.

<a id="new_item_studio-6"></a>

### Werte, Vorteile & Preise

1. Vergleiche Rohwerte vor einer Änderung mit der Vorlage.

- Preis- und Aufwertungsdaten sind vom Aussehen getrennt.

> [!WARNING]
> Erweiterte Werte, zusätzliche Stufen und Boni sind experimentell; ein vom Editor akzeptierter Wert beweist nicht, dass das Spiel ihn wie beabsichtigt auswertet.

> [!NOTE]
> Fünf Tabs stehen neben einer Live-Übersicht der Rohwerte des Gegenstands; sie bewertet nicht das Balancing.

- **Kampfwerte & Preise**: Bearbeite die Verbesserungsleiter und die Preise. Wähle eine Wertespalte, wähle eine **Leiterkurve** (Linear, Sanfter Übergang, Exponentiell oder × Faktor) und wähle **Auf ausgewählte Wertespalte anwenden** um ihre Stufen neu zu schreiben.
- **Vorteile, Sockel & Boni**: Wähle Vorteile aus durchsuchbaren Listen, eingegrenzt durch die **Alle**, **Stat-Edelsteine** und **Abyss-Fertigkeiten** Chips. Vier Vorteile sind die Standardgrenze; fünf bis acht erfordern den experimentellen Modus. Sockelfreischaltungskosten haben eine Materialauswahl, und angeborene Boni lassen sich über Verbesserungsstufen innerhalb des mitgelieferten Bereichs skalieren.
- **Herstellung, Reparaturen & Extraktion** und **Gegenstandsregeln & Erweitert**: die Seiten von „Gegenstandseinstellungen“ weiter unten. Verbesserungs- und Herstellungsrezepte bleiben unter „**Verteilung**“.
- **Spieltabellen / .cdpatch**: ändere Werte in anderen Spieltabellen oder wähle **.cdpatch-Rezept anhängen…** um begleitende Tabellenregeln hinzuzufügen. Beide erreichen nur DMM-Mod-Ordner. „**Plan erstellen**“ hält an und nennt den Grund bei einem Gegenstandspaket, einer Tabelle, die „Neuen Gegenstand erstellen“ nicht schreibt, einer Tabelle, die dem Spiel fehlt, oder einem abgelehnten oder widersprüchlichen Rezept.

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

<a id="new_item_studio-7"></a>

### Visuelle Effekte

1. Effekte durchsuchen, nach Kategorie oder Timing filtern und den ausgewählten Effekt in der platzierten Vorschau prüfen.
1. Ebenen, Emitter und Anbringungsplatzierung prüfen und vorbereitete Änderungen vor der Planung anwenden.

- Visuelle Effekte und Gameplay-Vorteile sind getrennt; Vorteile wählen Sie unter Werte, Vorteile & Preise.

- Der Tab „Bühne“ ändert nur das Aussehen der Vorschau und nie das, was exportiert wird.
- **Hintergrund** bietet Studio, Dunkle Arena, Dämmerung und Nachtfackel (und dämpft das Umgebungslicht entsprechend).
- **Gegenstand durch den Effekt beleuchten** fügt bis zu vier geclusterte Punktlichter aus leuchtenden Partikeln und Blitzen auf Gegenstand und Boden hinzu.
- **Bewegung** (Statisch, Leichtes Schwanken, Waffenschwung, Kreisbahn) bewegt das Bühnenobjekt, damit nicht-lokale Partikel und Bänder Spuren im Weltraum ziehen, und **Bühnenboden anzeigen** schaltet die Bodenebene um.
- Deaktivieren Sie einen Emitter zum Stummschalten, wählen Sie **Nur Auswahl** um einen zu isolieren, oder wählen Sie **Alle anzeigen** um alle wiederherzustellen.

- Der HDR-Durchlauf summiert additives Glühen ohne Abschneiden pro Partikel und rendert Szenenkopie-Brechung, 2D-RG-Verzerrung, getrennte Masken-/Basis-/Normaltexturen, vorzeichenbehaftete Fresnel-Kanten, beleuchteten Alpha-Rauch, GPU-instanziierte Meshes, kubische B-Spline-Bänder, gekreuzte Strahlen, 3D-Vektorfelder, 128-Sample-Spline-Pfade sowie Eltern-Kind-Sub-Emitter-Träger.
- Dies sind an Shader-Disassemblierung und Originaldateien kalibrierte Offline-Näherungen und kein Live-Beweis im Spiel; exportierte Effekte stets im Spiel prüfen.

<a id="new_item_studio-8"></a>

### Verteilung

1. Legen Sie fest, wie Spieler den Gegenstand erhalten: über einen unterstützten Händler, ein Rezept, eine Belohnung oder eine Gegenstandsgruppe.
1. Prüfen Sie Mengen, Preise, Zutaten und Abhängigkeiten.

> [!WARNING]
> Rezept- und Belohnungsänderungen bleiben experimentell.

- Ein gültiger Gegenstandsdatensatz ohne funktionierenden Vergabeweg wird im normalen Spiel möglicherweise nie verfügbar.

<a id="new_item_studio-9"></a>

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

- Aktivieren Sie „**Zu vorhandenem Mod hinzufügen**“ und wählen Sie dann den Ordner des einzelnen Mods aus.
- CDMW merkt sich den übergeordneten Ausgabeordner separat.

1. Prüfen Sie vor dem Export die enthaltenen Gegenstände und Dateien.

- Bestätigen Sie das Ersetzen einer vorhandenen ZIP-Datei separat.

- Gegenstandspaket · .cdmw schreibt ein portables Paket, das die Identität des Gegenstands beibehält.

1. Fügen Sie es in der Mod-Verwaltung auf der Seite Mods hinzu und wählen Sie **An DMM senden**; DMM lädt es in das Spiel.

<a id="new_item_studio-10"></a>

### Fehlerbehebung

- Die aktualisierten Händlerdaten aus Spielversion 1.0.0.3663 werden unterstützt.
- Ältere kompakte Formate bleiben lesbar, und Exporte behalten die neuen Händler- und Belohnungsfelder bei.

1. Verwenden Sie eine DMM-Version, die mit diesem Spielupdate kompatibel ist.

- Mods mit neuen Gegenständen müssen weiterhin im Spiel getestet werden.

- Das erste Lesen der Archive, nachdem das Spiel oder eine Mod sie geändert hat, gleicht den zwischengespeicherten Archivkatalog mit den Indexdateien des Spiels ab.
- Auf einem langsamen Laufwerk kann das bis zu einer Minute dauern; spätere Lesevorgänge verwenden das Ergebnis wieder, bis sich die Archive erneut ändern.

- Ein Fehler beim ItemInfo-Layout kann nach einem Spielpatch auftreten, der Gegenstandsdatensätze ändert; kleine Patches erfordern nicht immer ein CDMW-Update.
- Prüfen Sie, ob Updates für CDMW und Gegenstandsmods verfügbar sind. „Fehlerbericht kopieren“ enthält die Quelltabelle und Details zum Lesevorgang.
- Ein unbekanntes Layout kann auch auf einen veralteten Mod oder beschädigte Daten hinweisen.

> [!NOTE]
> Meldet ein Import, dass die Gelenkpositionen der Ruhepose nicht zum Spiel-Rig passen, ist die Armatur des Modells nicht das Skelett der Vorlage.

1. Wählen Sie unter Gewichte beim nächsten Import die Option **Von Vorlage übertragen**, oder gewichten Sie das Modell auf das Rig aus **Rig als GLB exportieren…** und importieren Sie es erneut.

- Versionen vor 0.11.0-alpha.25 haben die Armatur ignoriert, daher kann ein Modell, das damals importiert wurde, jetzt abgelehnt werden.

- Meldet **Plan erstellen** nicht übernommene Änderungen, kehren Sie zum Modell- oder Effektschritt zurück und übernehmen Sie sie.
- Prüfen Sie bei fehlenden Texturen die Importabhängigkeiten.
- Lesen Sie bei fehlenden Ausgabeoptionen die Anforderungen des gewählten Managers.

> [!NOTE]
> Halten Sie Originalmodell, Arbeitsdateien, exportiertes Paket und Installationsbeleg getrennt, damit die Wiederherstellung nicht von der Vorschau abhängt.

<a id="new_item_studio-11"></a>

### Beispiele aus der Praxis

**Erster Test: eine umbenannte Kopie eines Spielschwerts**

1. Suchen Sie unter **Vorlage** nach dem Schwert und wählen Sie es aus.
1. Behalten Sie unter **Identität** die zugewiesenen IDs und geben Sie einen englischen Namen und eine Beschreibung ein.
1. Behalten Sie unter Modell und Platzierung für diesen ersten Test das eigene Modell der Vorlage.
1. Wählen Sie unter **Verteilung** einen unterstützten Shop und legen Sie einen Preis fest.
1. Wählen Sie unter **Ausgabe** **Plan erstellen** und lesen Sie die Warnungen. Exportieren Sie dann einen DMM-Mod-Ordner oder wählen Sie **An DMM senden**.
1. Aktivieren Sie in DMM die Mod und ihren Eintrag für Gegenstandsregistrierungen und mounten Sie dann. Kaufen Sie das Schwert im Spiel in diesem Shop.

Wenn das funktioniert, erstellen Sie ein neues Paket mit Ihrem eigenen Modell, damit ein späteres Problem am Modell liegt und nicht an der Gegenstandseinrichtung.

**Ein eigenes Schwert oder Schild aus Blender**

1. Exportieren Sie das Modell in Blender als GLB mit seinen Texturen. FBX funktioniert auch, braucht aber Blender, das im Modellschritt ausgewählt ist. Halten Sie jeden Mesh-Abschnitt unter 65.535 Vertices.
1. Wählen Sie unter **Vorlage** einen Spielgegenstand desselben Waffentyps.
1. Importieren Sie Ihre Datei unter Modell und Platzierung. Waffen werden an Griff und schwerem Ende der Vorlage ausgerichtet.
1. Verwenden Sie **Schnelldrehung**, **Verschieben**, **Drehen** und **Skalierung** oder die Platzierungswerte, bis die Waffe aus mehreren Blickwinkeln neben der Charakterreferenz richtig aussieht.
1. Wählen Sie **Platzierung anwenden** und prüfen Sie dann Darstellung und das Symbol.
1. Wählen Sie unter **Verteilung** einen Shop, dann **Plan erstellen**, und exportieren Sie wie im ersten Beispiel.

**Rüstung oder Kleidung aus Blender**

1. Wählen Sie unter **Vorlage** einen Spielgegenstand für denselben Körperplatz. Für ein Kleidungsstück, das schwingen soll, wählen Sie eines, dessen Stoff ungefähr zu Ihrem passt.
1. Wählen Sie unter Modell und Platzierung in der Rig-Zeile **Rig als GLB exportieren…**. Damit wird das Vorlagen-Mesh auf dem Rig der aktuellen Variante gespeichert.
1. Importieren Sie diese GLB-Datei in Blender. Modellieren Sie Ihr Kleidungsstück aufrecht stehend an diesem Körper und gewichten Sie es auf diese Armature. Verschieben, drehen oder skalieren Sie die Knochen nicht, und wenden Sie keine Pose als Ruhepose an.
1. Exportieren Sie Ihr Kleidungsstück aus Blender als GLB, mit der Armature.
1. Wählen Sie unter Gewichte die Option **Importierte Gewichte beibehalten** und importieren Sie dann Ihre Datei. Wird sie abgelehnt, nennt die Meldung den Knochen mit der größten Abweichung. Beheben Sie das in Blender oder wählen Sie **Mit „Von Vorlage übertragen“ erneut importieren**.
1. Behalten Sie unter **Körper darunter** die Körper- oder Kleidungsschichten, die Ihr Kleidungsstück nicht mehr ausschneiden muss. Dafür ist ein DMM-Mod-Ordner nötig.
1. Wählen Sie **Platzierung anwenden**, dann **Plan erstellen**, und exportieren Sie einen DMM-Mod-Ordner. Testen Sie ihn im Spiel mit jedem Charakter, der das Kleidungsstück tragen kann.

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
- [Stoffführungen, Fixierungen und Kollisionsformen (experimentell)](#mesh_editor-7)
- [Haarwerkzeuge (Experimentell)](#mesh_editor-8)
- [Tattoos (Experimentell)](#mesh_editor-9)
- [Rig und Gewichte](#mesh_editor-10)
- [Formänderung und Anpassung](#mesh_editor-11)
- [Mesh-Bearbeitung abschließen](#mesh_editor-12)
- [Mehrere Meshes gleichzeitig](#mesh_editor-13)
- [Texturen bearbeiten](#mesh_editor-14)
- [3D PBR Paint (experimentell)](#mesh_editor-15)
- [Materialfarben](#mesh_editor-16)
- [Gespeicherte Entwürfe und erstellte Mods](#mesh_editor-17)
- [Mesh-Datei exportieren](#mesh_editor-18)
- [PAC exportieren als…](#mesh_editor-19)
- [Mod erstellen](#mesh_editor-20)
- [Tastenkürzel](#mesh_editor-21)
- [Hin und zurück mit Blender](#mesh_editor-22)
- [Beispiele aus der Praxis](#mesh_editor-23)

</details>

<a id="mesh_editor"></a>

**Mesh-Editor** öffnet unterstützte Archive oder lokale Meshes im eingebetteten Rust/D3D12-Editor.

> [!NOTE]
> Ein fehlender oder inkompatibler Helfer blockiert die Bearbeitung und bietet „Wiederholen“ an.

1. Im Mesh Editor öffnen bearbeitet ein Teil und zeigt die übrigen als Referenzen.

- Bearbeitbares Teil wechseln fordert Sie auf, ungespeicherte Änderungen zu klären, bevor die bearbeitbare Datei gewechselt wird.

<a id="mesh_editor-1"></a>

### Mesh öffnen und bearbeiten

- Wählen Sie **Im Mesh-Editor öffnen** für eine unterstützte PAC-, PAM- oder PAMLOD-Datei im Archivbrowser, oder klicken Sie auf **Lokales Mesh öffnen...** (oder drücken Sie `Ctrl+Shift+P`), um ein loses oder nicht-originales PAC, PAM oder PAMLOD direkt von der Festplatte zu öffnen, ohne es in ein Archiv zu packen oder Spielarchive zu laden.
- Sie können unterstützte Dateien auch direkt in den Mesh-Editor (einschließlich der 3D-Ansicht) ziehen: `.pac`, `.pam`, `.pamlod`, Mod-Ordner, bearbeitbare Roundtrip-Pakete oder `.glb`/`.gltf`/`.fbx`/`.obj`/`.dae` Ersetzungen, `.paa` -Posenclips oder Bild-/DDS-Texturen (werden in Texturen > **Bearbeiten** geöffnet).
- Bei einem lokalen Mesh lädt CDMW benachbarte Material-Sidecar-Dateien, `.dds` -Texturen und `.pab` -Skelette zuerst aus dem Ordner der Datei und nutzt geladene Spielarchive für verbleibende Originalreferenzen. Eine reine Datei ohne spielrelativen Ordnerpfad kann nach GLB/FBX/OBJ exportiert oder gespeichert werden mit **PAC exportieren als…** (das ein Überschreiben der Quelldatei verweigert), während **Mod erstellen** einen spielrelativen Ordnerpfad erfordert.
- In der oberen Leiste befinden sich die Menüs Auswählen, Mesh, UV, **Ansicht**, Blender und **Ausgabe**. Jeder Abschnitt eines Menüs ist eine Karte, und seine Befehle sind Schaltflächen mit Symbolen. Klicken Sie außerhalb eines Menüs oder drücken Sie Esc, um es zu schließen, oder klicken Sie auf die Nadel, um es geöffnet zu lassen. Die Teileliste ist rechts immer sichtbar, darunter liegen die Tabs Material, Scheitelpunkt, Ebenen, Verlauf und Malen.
- Nutzen Sie Auswahl, Transformationen, Pinsel, Topologie, Bereinigung, Normalen, UVs, Ebenen und Morph & Refit, soweit aktiviert. Jedes deaktivierte Bedienelement erklärt seine Einschränkung.
- **Exact Game Asset** behält geschützte Quelldatensätze bei. **Free Edit** ermöglicht unterstützte Geometrieänderungen für eine neue validierte Ausgabe.
- Geometrieebenen funktionieren auch mit „Exakt“ für PAC-Dateien: Auswahl kopieren und Neue Ebene einfügen; beim **Abschließen** wird jede Kopie in das Spielteil geschrieben, aus dem sie stammt, nur in der höchsten Detailstufe. Eine Kopie muss innerhalb der Grenzen dieses Teils bleiben; PAM, PAMLOD und Archive Refit benötigen für neue Geometrie „**Freie Bearbeitung**“.
- **Ausgabe**, neben „**Mesh-Bearbeitung abschließen**“, zeigt den Weg, dem der Abschluss folgt. Öffnen Sie sie, um zwischen Exact und **Free Edit** zu wechseln, einen Paketordner für **Free Edit** zu wählen oder ein Paket in CDMW zu öffnen.
- Bearbeitungen und Rückgängig/Wiederholen bleiben in einer isolierten Sitzung, bis **Finish Edit Mesh** das Ergebnis validiert und veröffentlicht. Führen Sie die Validierung erneut durch, bevor Sie die geänderte Revision exportieren.

1. Mit **Orbit** navigieren Sie ohne Bearbeitung: Ziehen mit der rechten Maustaste dreht die Ansicht, mit der mittleren verschiebt sie; das Mausrad zoomt.

- **Fit** zeigt das ganze Mesh, **Frame Selected** die Auswahl.
- **Solid (Textured)** benötigt aufgelöste Materialien.
- **Base Color** benötigt sie ebenfalls und zeigt die Basisfarbtextur jedes Materials ohne Beleuchtung und Spiegelungen, sodass dunkle oder stark spiegelnde Modelle leichter zu erkennen sind.
- **Solid + Wire**, **X-Ray**, **Normals**, **Bounds** und **Knochen** bieten Ansichten zur Prüfung.

- **Boden** zeigt den Boden mit seinem Schatten.
- **Bodenraster** zeigt das Raster sowie die rote X- und die blaue Z-Achse.
- **Schatten** und **Umgebungsverdeckung** sind in der texturierten Ansicht und der Spiel-Außenansicht standardmäßig an.
- Symbole und Vorschaubilder zeigen keinen Boden.
- Symbole behalten eigene Schatten auf transparentem Hintergrund.

- **Studio (feste Lichter)** ist voreingestellt unter **Lichtvoreinstellung**.
- Die Lichter bleiben beim Drehen der Ansicht an Ort und Stelle und sind auf die Gegenstandssymbole des Spiels abgestimmt.
- Die Vorschau hat ihre eigene Beleuchtung und Nachbearbeitung.

1. Unter Studio (feste Lichter) bieten die Leiste und das Einblendmenü Ansichtsfenster-Schattierung oben rechts in der 3D-**Ansicht** (sowie der Ansicht-Bereich im Mesh-Editor) sechs integrierte Lichtumgebungen (Studio, Pywel-Tageslicht, Pywel-Sonnenuntergang, Bedeckter Wald, Mondnacht und Fackelbeleuchteter Innenraum), optionales Laden eigener .hdr-HDRIs sowie die Regler Lichtdrehung, Belichtung, Welt-Deckkraft, Unschärfe und Nässe.

- Sie ändern nur das Aussehen der 3D-Ansicht, nicht das Mesh oder seine Dateien; **Zurücksetzen** stellt den Ausgangszustand wieder her.

- Ansichtsmodus, Hintergrundfarbe, Beleuchtung und Boden sind im Mesh-Editor und in allen 3D-Vorschauen gleich eingestellt.
- Neuen Gegenstand erstellen kann seinen eigenen Modus verwenden: **Dunkelmodus** oder **Globale Einstellungen verwenden**.

1. Deaktivieren Sie **Laden Sie Texturen automatisch nach der Geometrie** um nur mit Geometrie zu starten.

- Wenn das Asset sie angibt, laden Kopfvorschauen Augen und Zähne zusammen mit dem Gesicht und wenden die vorgegebene Form an.
- Iris- und Pupillentexturen behalten ihre eigenen Farben.

- Sehr große Modelle mit vielen Materialien setzen ihre Materialien nur zusammen, solange sie in das Texturlimit von 768 MiB passen.
- Die übrigen Teile zeigen ihre einfachen Spieltexturen, und die Statuszeile nennt, wie viele Teile vereinfachte Materialien verwenden.

- **Set im Mesh Editor öffnen** bearbeitet die Teile gemeinsam.
- **Ansicht** steuert die Sichtbarkeit.
- **Einschließen** steuert die Ausgabe.
- Der Build schreibt für geänderte, einbezogene Dateien separate PACs.
- In der Teileliste hat jede .pac-Datei eine eigene gefüllte Zeile, darunter stehen ihre **Teile**.
- Klicken Sie auf den Dateinamen, um alle ihre Teile auszuwählen.
- Alle Befehle im Menü Mesh und Automatisch abwickeln funktionieren in einem Set, solange die Auswahl in einer .pac-Datei bleibt.
- Muss ein geändertes Teil neu aufgebaut werden, verwendet es das bearbeitete Mesh in jeder Detailstufe.
- Inkompatible Rigs und leere Ausgaben werden abgelehnt.
- Bei einem zu großen Set nennt CDMW vor dem Öffnen die Referenzen mit verringertem Detailgrad und den Grund.
- Speichern Sie einen Set-Entwurf zum Fortsetzen.

1. Die Set-Ausgabe wurde noch nicht im Spiel geprüft.

- Texturierte Vorschauen verwenden die Materialregeln des Spiels für Färbung, Farbschichten und Symbole, Abnutzung, Augen, Haut, Haare und Pflanzen.
- Beim Öffnen aus dem Gegenstandsfinder werden die Materialvarianten des Gegenstands verwendet.
- Zwischengespeicherte Vorschauen früherer Versionen werden beim ersten Öffnen neu erstellt.

<a id="mesh_editor-2"></a>

### Teile

- **Teile** hat dieselben Kontextmenübefehle wie der [Szenenbereich](#archive_browser)auch bei ausgeblendeten Teilen.
- Klicken Sie in einen freien Bereich oder drücken Sie Esc, wenn sonst nichts zu schließen oder abzubrechen ist, um die Auswahl aufzuheben.

- **Farben pro Teil** und **Inselfarben** stehen im ⋯-Menü über der Teileliste und unter **Ansicht** > Anzeige.
- Sie funktionieren auch außerhalb von Formänderung und Anpassung.
- Passende Farbfelder kennzeichnen Teile und Inseln; schalten Sie die aktive Farboption aus, um zur normalen Darstellung zurückzukehren.

- **Inselfarben** gilt in der Bearbeitungsansicht und lässt Auswahl, ausstehende Anpassungen, Texturen und Exporte unverändert.
- Neue lokale Geometrie bleibt grau, bis ihre Inseldaten aktualisiert werden.

- **Teile bei Hover öffnen** steht im selben ⋯-Menü und ist standardmäßig aus.
- Aktivieren Sie die Option, um einen eingeklappten Inspektor beim Überfahren einer sichtbaren Oberfläche zu öffnen; gespeicherte Einstellungen bleiben erhalten.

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

1. Verwenden Sie Ersatz importieren... für ein ganzes Archiv-Mesh oder ausgewählte Teile.

- Ordnen Sie jedes importierte Teil zu und wählen Sie dann **Originalmaterialien behalten**, Vorhandene Spielmaterialien oder **Importierte Materialien und Texturen**.

- Mit Vorhandene Spielmaterialien überträgt CDMW native .pac_xml-Materialblöcke und Spieltextur-Referenzen aus einem anderen Spielgegenstand in Ihre Begleitdatei, ohne Archiv-DDS-Dateien zu duplizieren.
- Beim Import einer aus CDMW oder **Blender Bridge** exportierten GLB-Datei liest CDMW eingebettete Spielmaterial-Herkunftsinformationen automatisch ein und wählt bei Kitbash- oder geschichteten Rüstungsimporten standardmäßig Vorhandene Spielmaterialien.
- Verwenden Sie Vorhandenes Material auswählen... (oder pro Teil Material auswählen... bzw.
- **Zurücksetzen**), um einen beliebigen Spender-Shader aus geladenen Spielarchiven zu wählen und die Ver2-Färbeanzeige zu prüfen.
- Jedes Zielteil im Spiel besitzt nur einen Shader-Wrapper; wenn mehrere importierte Teile mit unterschiedlichen Spender-Shadern demselben Zielteil zugeordnet werden, teilen Sie sie auf getrennte Zielteile auf oder wählen ein gemeinsames Material.
- Das Erscheinungsbild der Schichten und das Färbeverhalten im Spiel hängen vom Zielgegenstand und Slot ab; prüfen Sie exportierte Kitbashes im Spiel.

Wenn ein Import gebackene Blender-Vorschautexturen einer geschichteten Ver2-Rüstung mitbringt und Sie **Importierte Materialien und Texturen** wählen, warnt CDMW, dass gebackene Vorschaupixel die geschichteten Shader und Färbemasken des Spiels mit flachen Albedo-Texturen überschreiben.

- Bei „**Importierte Materialien und Texturen**“ übernimmt die importierte Oberfläche die Rauheits- und Metallic-Maps oder -Werte des Modells, wenn seine MTL- oder glTF-Datei welche enthält, und sonst die durchschnittliche Oberfläche des ersetzten Spielteils, sodass sie nicht mehr wie ein Spiegel glänzt. „Rauheit“ und „Metallisch“ starten bei dieser Oberfläche; wenn Sie einen Regler verschieben, gilt stattdessen ein einziger Wert für den gesamten Import, der die eigenen Maps des Modells ersetzt.
- Sie funktionieren mit den Ver2-Ausrüstungsmaterialien von Rüstungen und mit den Standardmaterialien der meisten Kreaturen; fahren Sie mit der Maus darüber, um zu sehen, warum sie bei anderen Gegenständen nicht verfügbar sind.

- Einfache PBR-Materialien erhalten die Details von Rauheit und Metallanteil auf kompatiblen Standard- und Ver2-Teilen.
- Deaktiviere diese Option, um die ursprünglichen Shader beizubehalten.

- Hilfsteile wie das folgende Innenteil eines Helms `_inside` behalten das Spielmaterial.
- Warnt die Zuordnung davor, ordnen Sie den Import einem Hauptteil zu oder behalten Sie die Originalmaterialien.

- „**Ersatz importieren**“ liest OBJ, DAE, glTF, GLB und FBX.
- FBX wird mit der für „Neuen Gegenstand erstellen“ ausgewählten Blender-Installation konvertiert; beim ersten FBX-Import werden Sie nach blender.exe gefragt.

Bei einem Modell mit Rig erscheint vor „**Ersatz anwenden**“ eine Auswahl unter „Gewichte“:

- **Importierte Gewichte beibehalten** verwendet die eigenen Gewichte des Modells. Sein Rig muss das Spielskelett dieses Modells sein: Wählen Sie unter „**Teile**“ die Option „Rig als GLB exportieren...“, gewichten Sie Ihr Modell in Blender für dieses Rig und verschieben, drehen oder skalieren Sie die Knochen nicht.
- **Auf sechs Einflüsse reduzieren** behält die sechs stärksten Knochen pro Vertex bei und gleicht ihre Gewichte neu aus. Ein Spielvertex speichert sechs.
- **Auf Elternknochen verschieben** behält die Gewichte des Modells bei, verschiebt aber Gewicht auf einem Knochen, den das Originalmodell nicht verwendet, auf dessen nächsten Elternknochen, den es verwendet. Diese Vertices folgen dann starr diesem Elternknochen. Verwenden Sie dies für ein Modell, das aus zwei Spielteilen zusammengefügt wurde, etwa aus zwei Frisuren.
- **Knochen zum Modell hinzufügen (experimentell)** behält die Gewichte exakt bei und fügt die vom Modell verwendeten Spielknochen der Knochenliste dieses Modells hinzu. Ein Modell mit hinzugefügten Knochen wurde noch nicht im Spiel getestet; testen Sie es daher, bevor Sie den Mod teilen.
- **Übertragung vom Original** ersetzt die Gewichte des Modells durch die Gewichte des Originalmodells an der nächstgelegenen Oberfläche. Dies funktioniert mit jedem Rig und auch ohne Rig.

- Bewegen Sie den Mauszeiger über eine nicht verfügbare Option, um den Grund zu erfahren, etwa welcher Knochen am weitesten vom Spielskelett entfernt ist.
- **Teile** ohne Gewichte übernehmen immer die Gewichte des Originalteils.
- Nach „**Anwenden**“ wird unter „**Gewichte aus dem letzten Import**“ aufgeführt, was ausgeführt wurde.

- Übertragene Gewichte folgen der nächstgelegenen Oberfläche, daher können sich starre Teile wie Hörner mit den Teilen verbiegen, die sie berühren.
- Prüfen Sie sie in „**Rig und Gewichte**“ und binden Sie sie dort fest an den richtigen Knochen.

- Importe behalten ihre dekodierte Größe und Position.
- **Fit to Original** ist optional; **Reset Placement** stellt die Importplatzierung wieder her.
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

1. Wählen Sie die **Teile** in der Teileliste aus, öffnen Sie dann darunter den Tab Material und klappen Sie **Leuchten**, Transluzenz oder **Shader-Experimente** auf.

- **Mesh-Inseln** ist eine eigene Liste neben **Teile**.
- Unterstützte Optionen hängen vom erfassten Quellshader und den Materialabhängigkeiten ab.

> **ℹ️ Info**
>
> Das Spiel zeigt auf transluzenten Teilen kein Leuchten.

1. **Anwenden** merkt die Änderung vor; Wiederherstellen und Rückgängig/Wiederholen stellen frühere Einstellungen wieder her.

- Beenden Sie und prüfen Sie die Bearbeitung und verwenden Sie **Mod erstellen**, um Materialbegleitdateien einzuschließen.

- **Teile** mit gemeinsamem Material-Wrapper benötigen übereinstimmende Einstellungen.
- Inkompatible Überschreibungen vor einem anderen Experiment wiederherstellen.
- Vorschauen nähern die Spielshader an; Brechung, Beleuchtung und Animation können im Spiel abweichen.

- Unter **Shader-Experimente**beginnen die Regler mit den Originalwerten.
- Beim Ziehen sehen Sie die Änderung direkt.
- Setzen Sie ein Feld zurück, wählen Sie eine integrierte oder gespeicherte Voreinstellung oder verwenden Sie **Index** zur Wahl einer Materialvariante.
- Verwenden Sie **Zeilen kopieren** für die Quellwerte und **Originalmaterial anzeigen** zum Vergleichen.
- **Ersetzen...** akzeptiert DDS oder konvertiert PNG, TGA, JPG oder BMP zu DDS.
- Nach erneutem Speichern wird die Ersatztextur neu geladen.

- Wechseln Sie zum Netzschleier oder Schichtglas mit **Mit dem eigenen Parametersatz dieses Shaders neu schreiben**.
- Ver2-Ebenen werden zuerst gebacken.
- **Material vollständig ersetzen (erzwingen)** kann andere Ausrüstungsmaterialien umschreiben und gewählte Texturen behalten.
- Färbung und Ebenenfarben gehen dabei verloren.
- Diese Umwandlungen wurden noch nicht im Spiel geprüft.

- Verwenden Sie beim Brautschleier **Fadenbreiten-Skalierung**, **Spitzenstärke** sowie Wiederholung, Versatz und Drehung der Spitze.
- **Bildschirmgröße des Spiels** stellt den Netzabstand in der Vorschau ein.
- Änderungen an der Spitze wurden noch nicht im Spiel geprüft.

1. Verwenden Sie **Auswahlhervorhebung ausblenden** (Umschalt+H), um das Material ohne Auswahlfarbe zu beurteilen.

</details>

<a id="mesh_editor-5"></a>

<details>
<summary><strong>Vertex-Parameter</strong></summary>

1. Den Tab „Scheitelpunkt“ unter der Teileliste öffnen und Vertices, Kanten, Flächen oder **Teile** wählen.
1. **Position**, **UV-Koordinaten**, **Normalen** und **Skin-Gewichte** prüfen, unterstützte Änderungen eingeben und **Anwenden** wählen, um den Stapel als einen Rückgängig-Schritt zu übernehmen.

- **Verwerfen** löscht ausstehende Eingaben.

> **ℹ️ Info**
>
> - Die Bearbeitung hängt vom Format, LOD, der Quellzuordnung und der Ausgabeunterstützung ab.
> - Nicht unterstützte Kanäle bleiben schreibgeschützt; ein abgelehnter Stapel ändert keine Vertices.
> - UV1 und Vertexfarben sind nicht bearbeitbar.
> - Die Bearbeitung von Skin-Gewichten erfordert ein unterstütztes PAC-LOD0-Layout im Modus „Exakt“ und eine aufgelöste Knochenpalette; bearbeiten Sie die Gewichte von Teilen, die über „**Ersatz importieren**“ hinzugefügt wurden, in „**Rig und Gewichte**“.

</details>

<a id="mesh_editor-6"></a>

<details>
<summary><strong>Erstellte Stoffprofile</strong></summary>

**Vorschau**

1. Wählen Sie das Werkzeug „Stoff“, öffnen Sie „**Physikprofil**“ und wählen Sie eine erfasste Variante.

> **ℹ️ Info**
>
> Profil in Vorschau verwenden lädt unterstützte Ausgangswerte; Vorschauregler ändern den Mod nicht.

**Bearbeiten**

1. Unter **Profil für Mod bearbeiten** die gemeinsame Zuordnungsgruppe und das Quellprofil wählen, dann die zu überschreibenden Rohwerte markieren.

- Profiländerung anwenden und **Profilzuordnung wiederherstellen** unterstützen Rückgängig/Wiederholen.

> **ℹ️ Info**
>
> **Abschließen** und **Mod erstellen** schließen das geklonte Profil, den Katalog und die Begleitdateizuordnung ein; ein einzelner PAC-Export kann diese Begleitdateien nicht enthalten.

> **ℹ️ Info**
>
> Die aktive Spielvariante wird nicht abgeleitet.

> **⚠️ Warnung**
>
> Profiländerungen erstellen keine Stoffführungen oder Knochenbindungen, und Vorschaubewegung belegt kein Verhalten im Spiel.

</details>

<a id="mesh_editor-7"></a>

<details>
<summary><strong>Stoffführungen, Fixierungen und Kollisionsformen (experimentell)</strong></summary>

Diese Werkzeuge arbeiten mit einer originalen Spiel-PAC.

> **⚠️ Warnung**
>
> - Sie stehen im Werkzeug „Stoff“ unter „**Experimentelle Funktionen**“.
> - Keines davon ist im Spiel geprüft, und Vorschaubewegung belegt kein Verhalten im Spiel.

- „**Stoffführungen erstellen**“ erzeugt für die enthaltenen Stoffteile ein neues Führungsmesh aus dem von Ihnen gewählten Quell-LOD, mit bis zu 1.024 Führungen.
- Führungen brauchen etwas, das sie hält.
- Aktivieren Sie „**Führungen auf oder über Y fixieren**“ oder malen Sie Fixierungen: Wählen Sie unter „**Stoff-Fixierungen**“ die Option „**Fixierpinsel**“ und ziehen Sie über die Stellen, an denen der Stoff befestigt ist. „**Lösepinsel**“ entfernt Fixierungen, und „**Auswahl fixieren**“ fixiert die ausgewählten Eckpunkte.
- Aktivieren Sie dann „Gemalte Fixierungen verwenden“ und wählen Sie „**Führungen erstellen/aktualisieren**“.
- Fixierte Führungen folgen den Knochen, und der Rest schwingt an ihnen.
- Jedes getrennte Stück braucht eine Fixierung oder einen Eckpunkt oberhalb der Höhe.
- Wählen Sie nach einer Änderung der Fixierungen erneut „**Führungen erstellen/aktualisieren**“, um sie zu verwenden; das Bedienfeld erinnert Sie daran.
- Ein Dreieck, das beim Schweißen einer Naht kollabiert oder zum Speichern zu dünn ist, wird bei den Führungen ausgelassen; das Bedienfeld zeigt, wie viele auf welchem Teil übersprungen wurden, und das Modell selbst bleibt unverändert.
- So erstellte Führungen sind im Spiel nicht geprüft.

- „Kollisionsformen“ listet die Formen auf, mit denen Stoff kollidiert.
- Wählen Sie eine Form und geben Sie eine neue Größe oder Lage ein, wählen Sie „**Form kopieren**“, um eine weitere am selben Knochen hinzuzufügen, oder wählen Sie „**Form entfernen**“. „**Alle Größen skalieren**“ ändert die Größe aller Formen auf einmal. „**Formänderungen anwenden**“ merkt die Änderung vor, und die Stoffvorschau verwendet sie; „Rückgängig“/„Wiederholen“ und „**Quellformen wiederherstellen**“ bringen das Original zurück.
- Schließen Sie die Bearbeitung ab, prüfen Sie sie und verwenden Sie dann „**Mod erstellen**“, um die bearbeitete Datei einzuschließen.

- Die eigenen Formen eines Modells sind in seiner PAC gespeichert und ändern nur dieses Modell.
- Körper- und Kopfformen, die unter „**Kollisionsquellen**“ geladen werden, liegen in einer Datei, die jedes Modell auf diesem Körper verwendet: „**Mod erstellen**“ liefert die bearbeitete Datei mit, was alle diese Modelle ändert und mit anderen Mods in Konflikt steht, die diese Datei mitliefern.

> **ℹ️ Info**
>
> Grenzen: Eine neue Form kann nur eine Kopie einer vorhandenen sein, und ihre Art lässt sich nicht ändern.

- Mesh-Formen können verschoben, kopiert oder entfernt, aber nicht in der Größe geändert werden.
- Jeder Satz behält mindestens eine Form, und ein Körper- oder Kopfsatz mit Kopfformen behält mindestens eine davon.

> **ℹ️ Info**
>
> Ein Körper- oder Kopfsatz, der eine Kasten- oder Mesh-Form enthält, kann nicht geladen werden, und Körperdateien in einem Aufbau, den CDMW nicht liest, werden abgelehnt.

</details>

<a id="mesh_editor-8"></a>

<details>
<summary><strong>Haarwerkzeuge (Experimentell)</strong></summary>

> **⚠️ Warnung**
>
> Die Haarwerkzeuge sind für Kliff, Damiane und Oongka experimentell.

**Erstellen** beginnt auf einer leeren Passform-Kopfhaut; **Bearbeiten** lädt eine vorhandene Frisur.

> **⚠️ Warnung**
>
> Haare, additive Tabellen, eigene Symbole und Bewegung wurden nicht im Spiel getestet und funktionieren möglicherweise nicht korrekt.

- **Bearbeiten** listet jede Frisur aus der Spieltabelle des Charakters auf.
- Eine mit „not offered by the barber“ markierte Frisur ist im Spiel vorhanden, wird vom Friseur aber nicht angeboten; eine daraus gebaute Mod wird angeboten und erhält ein geliehenes Symbol.
- Eine Frisur aus mehreren Meshes wird als nicht verfügbar aufgeführt, und eine Frisur, deren Mesh das Spiel nicht mitliefert, wird ausgelassen.
- Kann die Tabelle nicht gelesen werden, nennt das Einrichtungsfenster die Datei und die fehlerhafte Frisur. „Auswahl erneut laden“ fragt den Archivkatalog erneut ab.

- Aktivieren Sie beim **Erstellen** „Spendermaterial & Texturen wählen...“, um auszuwählen, welcher Spender Material, Texturen und Strähnenstreifen liefert, und „Spender-Kopfhautkappe behalten“, um die angepasste Kopfhautbasis des Spenders als starre Schicht beizubehalten.

1. Fügen Sie mit „Haare zeichnen“ von Hand Strähnen hinzu.

- Für ein in einem anderen Programm erstelltes Mesh öffnen Sie „Einrichtung“ und wählen Sie „Eigenes Haar-Mesh importieren…“ für GLB, FBX oder OBJ.

- „Haare zeichnen“ funktioniert sowohl bei Frisur erstellen als auch bei Frisur bearbeiten und bietet **Freihand**, **Gerade**, **Bogen** und **Kreis**.

1. Nutzen Sie **Strichglättung**, **Biegung**, **Folgen Sie der Kopfhaut**, **Bewegungsreichweite**, Zielabschnitt und Strähnenkarte, um Form und UV-Streifen zu steuern; Strg zeichnet vorübergehend von der Kopfhaut weg, während die Kollision aktiv bleibt.

- Unter Darstellung aktualisiert **Haarfarbe anwenden** sowohl die Vorschau als auch die exportierten DDS-Texturen, und Ausgewählte Strähnenkarte ändert den UV-Streifen ausgewählter gezeichneter Strähnen.

- Nachher **Vorhandene Haarpartien vorbereiten**kann die Bewegung auch abgespielt werden, wenn einige Abschnitte keine Führungen haben.
- Diese folgen dem Kopf.
- Legen Sie ihre Wurzeln fest, damit sie mitschwingen.

Ein PAC-Materialteil fasst höchstens 65.535 Vertices, und der Haarwerkzeuge-Bereich zeigt, wie viele der Teil verwendet.

> **ℹ️ Info**
>
> Dichtes Haar verwendet nahe der Grenze weniger Kartenabschnitte pro Strähne, kurze gezeichnete Strähnen erhalten weniger Führungspunkte, und Haar, das nicht passt, wird mit Begründung abgelehnt.

- „Eigenes Haar-Mesh importieren…“ wandelt die Frisur erst um, wenn Sie den Import anwenden, in einem Rückgängig-Schritt; Abbrechen lässt die Haarwerkzeuge unverändert.
- Umgewandeltes Haar behält im Haarwerkzeuge-Bereich Haarfarbe und Texturbearbeitung, und Referenzteile blendet die Charakterbüste ein oder aus, während Sie das importierte Haar an den Kopf anpassen.

> **ℹ️ Info**
>
> Gezeichnetes, erzeugtes und importiertes Haar wird als statisches Haar exportiert, weil CDMW keine Stoff-Führungen für neues Haar erstellt.

Das ursprüngliche Haar der Vorlage behält deren Physik, solange Sie es nicht als Statisch malen.

„Bearbeitete DDS anwenden…“ nimmt eine PNG-, JPG-, WEBP-, BMP- oder DDS-Datei an und wandelt sie in Größe, Format und Mip-Anzahl der Originaltextur um. „**Haarfarbe anwenden**“ färbt die Textur um; im Spiel werden die Färbefarben des Friseurs darüber gelegt.

- Nach **Mesh-Bearbeitung abschließen** bietet **Mod erstellen** Add New Barber Hairstyle (DMM Additive), Replace Existing Hairstyle (DMM Loose **Mod**) und Add New Barber Hairstyle (Full Tables Archive) an.
- Außerdem lassen sich der Asset-Stamm anpassen, ein PNG-, JPG-, WEBP-, BMP- oder DDS-Friseursymbol wählen und „Direkt an DMM-Mods-Ordner senden“ aktivieren.

- DMM zeigt einen Mod mit Add New Barber Hairstyle (DMM Additive) als zwei Einträge: die Frisur und ihre Item-Registrierungen.
- Aktivieren Sie beide in DMM 4.4.0 oder neuer.
- Zwei Mods, die für denselben Charakter eine Frisur hinzufügen, können denselben Friseur-Platz belegen.
- Wie das Spiel damit umgeht, ist noch nicht geprüft, deshalb warnt **Mod erstellen**, wenn es einen solchen findet.

> **ℹ️ Info**
>
> Eine Frisur, die Add New Barber Hairstyle nicht kopieren kann, etwa eine, die ein anderer DMM-Mod hinzufügt, oder eine ohne Haarphysikdatei, wird beim Öffnen im Haarwerkzeuge-Bereich gemeldet.

Replace Existing Hairstyle kann sie trotzdem exportieren.

</details>

<a id="mesh_editor-9"></a>

<details>
<summary><strong>Tattoos (Experimentell)</strong></summary>

Tattoos platziert deine eigenen Bilder auf der Haut von Kliff, Damiane oder Oongka.

> **⚠️ Warnung**
>
> Wähle oben im Mesh-Editor Tattoos (Experimentell) und dann einen Körper oder ein Gesicht.

Das Werkzeug öffnet sich im Tab Tattoos unter der Teileliste.

> **⚠️ Warnung**
>
> Tattoo-Mods wurden noch nicht im Spiel getestet.

1. Wähle Motiv hinzufügen... und ein PNG oder DDS. Ein durchsichtiger Hintergrund eignet sich am besten. Für eine Zeichnung auf weißem Papier aktiviere Weiß ist durchsichtig.
1. Wähle Auf Körper platzieren und klicke auf die Haut. Ziehen bewegt das Tattoo, Strg+Ziehen ändert die Größe und Umschalt+Ziehen dreht es.
1. Spiegeln wiederholt es am anderen Arm oder Bein. Um Arm oder Bein legen führt es wie einen Ärmel herum, und Genau einmal herum lässt beide Enden zusammentreffen.
1. Wähle Tattoo-Mod erstellen... und das Tattoo des Spiels, das dein Motiv ersetzt. Aktiviere die **Mod** in deinem Mod-Manager und wähle dann dieses Tattoo beim Barbier.

- Das Spiel hält Hals, Rumpf, Hände und Füße in einer gemeinsamen Tattoo-Textur.
- CDMW zeichnet dein Motiv in jeden Bereich, den es berührt, damit es über die Nähte weiterläuft.
- Hände und Hals haben dort weniger Pixel, feine Linien wirken also weicher.

- Farbe, Stärke, Position und Größe werden beim Barbier eingestellt.
- Alle, die das ersetzte Tattoo tragen, bekommen dein Motiv, und manche Tattoos teilen sich Männer und Frauen.
- CDMW merkt sich die Tattoos jedes Körpers bis zum nächsten Öffnen; Tattoo-Projekt speichern... legt sie in einer eigenen Datei ab.

Solange Tattoos eingeschaltet ist, wird der Körper genauso herum gezeigt wie im Spiel, Schrift ist also so lesbar wie dort.

> **⚠️ Warnung**
>
> Eine KI-App (experimentell) kann ein Motiv für dich zeichnen oder ein Foto, einen Scan oder ein fertiges Tattoo übernehmen; siehe [KI-Verbindungen (MCP)](#ai_connections).

</details>

<a id="mesh_editor-10"></a>

<details>
<summary><strong>Rig und Gewichte</strong></summary>

1. Wählen Sie das Werkzeug „**Rig und Gewichte**“, um Skin-Gewichte einer PAC im Modus „Exakt“ oder von über „**Ersatz importieren**“ hinzugefügten Teilen zu prüfen und zu reparieren.

- Dafür wird das Skelett des Modells benötigt, das „Archiv-Browser“ automatisch zuordnet.

1. Wähle den „Aktiven Knochen“; „**Knochen durchsuchen**“ findet ihn über den Namen, und mit „Knochen im Viewport wählen“ klickst du stattdessen einen Knochenpunkt an. „**Gewichtsfarben**“ zeigt seinen Einfluss von Blau (0%) bis Gold (100%).
1. Wählen Sie Vertices aus und verwenden Sie dann „**Gewicht +**“ oder „**Gewicht –**“ mit „**Gewichtsschritt**“, „**Gewichte normalisieren**“ oder „**Übertragung vom Original**“.
1. Damit ein starres Teil wie ein Horn einem einzelnen Knochen folgt, wählen Sie das Teil und diesen Knochen aus und erhöhen Sie sein Gewicht mit „**Gewicht +**“, bis es 100% erreicht.

- Die Knochenliste folgt dem Skelett und beginnt bei „Bearbeitbar (In PAC-Palette)“: den Knochen, für die diese Datei Gewichte speichert, den einzigen, die gewichtet werden können. „Alle .pab-Knochen“ fügt die übrigen hinzu, jeweils mit dem Grund, warum sie nicht gewichtet werden können, und „Nur gewichtete“ zeigt die Knochen, die dieses Mesh bewegen.
- Bei einem getragenen Satz ist ein **Knochen** bearbeitbar, wenn ihn irgendein Teil speichert.

**Gewichte prüfen und korrigieren**

- **Gewichte prüfen** wählt jeden Scheitelpunkt der Kategorien Ohne Gewicht, Nicht normalisiert, Über Limit oder Stoff 4-Slot mit einem Klick aus.
- **Gewichte je Eckpunkt** listet jeden ausgewählten Scheitelpunkt mit seinem Limit von 6 Knochen (4 bei Stoff). Tippe ein Gewicht, um es zu setzen; die anderen Knochen des Scheitelpunkts teilen sich den Rest.
- **Gewichte malen** hat die Pinsel Gewicht hinzufügen, Gewicht abziehen, Gewicht setzen und Gewichte glätten: Wähle einen und ziehe über das Modell. Jeder Strich ist ein Rückgängig-Schritt. Auto-Normalisieren behält den Wert des aktiven Knochens und verteilt den Rest, und L ↔ R-Symmetrie malt auch die gespiegelte Seite.
- **Auswahl glätten**, **Setzen / Füllen**, **Winziges entfernen**, **L → R spiegeln** und **R → L spiegeln** bereinigen die ausgewählten Scheitelpunkte. Wähle für eine Spiegelung die empfangende Seite.
- **Von Referenz übertragen** kopiert Gewichte von der nächstgelegenen Oberfläche eines anderen geöffneten Teils, gewählt unter Referenzteil. **Donor-PAC aus Spielarchiven...** und **Donor-PAC-Datei...** tun dasselbe mit einer PAC, die für dasselbe Skelett gemacht ist. Knochen werden über den Namen zugeordnet, und **Knochen**, die der Palette dieser Datei fehlen, werden verworfen.
- **Gewichte in Blender malen (Experimentell)...** öffnet das Mesh in Blender im Weight Paint auf dem aktiven Knochen. Gib es mit „Prüfen und anwenden“ in **Blender Bridge** zurück; dann laufen die Prüfungen von Palette und 6 / 4 Knochen erneut.

**Gewichte in einer Pose testen**

- **Posenvorschau** biegt das Mesh, damit du die Gewichte prüfen kannst. Nutze X drehen, Y drehen und Z drehen am aktiven Knochen oder eine Schaltfläche unter Testposen (dieselben Posen wie bei **Blender Bridge**, hier als eingebaute Drehungen). „Knochen zurücksetzen“ und „Alle Posen zurücksetzen“ machen es rückgängig.
- **.paa-Clip laden...** spielt eine extrahierte Animation ab, und **Aus Spielarchiven...** wählt eine aus den geladenen Spielarchiven. Nutze Abspielen, Pause und Scrubben; „Clip entfernen“ entfernt ihn.
- **Posentest in Rig**, in den Cross-Body-Port-Optionen von Morph & Refit, öffnet diese Seite mit eingeschalteter Posenvorschau.

- Ein Spiel-Scheitelpunkt hält sechs Knochen, bei Stoff vier.
- **Knochen einpassen** und **Einflussbereich einpassen** bewegen nur die Kamera.

> **⚠️ Warnung**
>
> - **Nur Vorschau:** eine Pose wird nur auf dem Bildschirm gezeigt und nie gespeichert. „**Abschließen**“, Exporte, Entwürfe und **Blender Bridge** behalten die Bindepose.
> - Es ist das eigene Skinning von CDMW, nicht die Animation des Spiels, daher zeigt es nicht, wie sich der Gegenstand im Spiel verformt.
> - Eine Übertragung wird abgelehnt, wenn die Auswahl weit von ihrem Donor entfernt ist, und ein Donor muss das Skelett dieses Meshes verwenden.
> - Die Posenvorschau zeigt jeweils eine Datei: Öffne bei einem getragenen Satz ein Teil.

</details>

<a id="mesh_editor-11"></a>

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

<a id="mesh_editor-12"></a>

### Mesh-Bearbeitung abschließen

> [!IMPORTANT]
> - **Abschließen** übernimmt eine geprüfte Revision in CDMW.
> - Es schreibt keinen Mod-Ordner und installiert kein Overlay.
> - Bei einem Mesh, das im Archiv-Browser geöffnet wurde, speichert es außerdem einen Entwurf, den Sie nach einem Neustart von CDMW fortsetzen können.
> - **Mod erstellen** kann diese Prüfung verwenden, bis eine weitere Bearbeitung die Revision ändert.
> - **Freie Bearbeitung** verwendet einen eigenen Paketexport.

- **Aktuelle Bearbeitung fortsetzen** setzt die übernommene Arbeitssitzung mit der Originalquelle als Referenz fort.

1. **Nächsten Bearbeitungsdurchgang starten** baut die übernommenen Spieldaten als neue Basis auf.

> [!NOTE]
> **Zum Archiv-Browser hinzufügen** überträgt das Ergebnis nach **Archive durchsuchen > Aktionen > Bearbeitete Ergebnisse...** für die aktuelle App-Sitzung; diese Einträge bleiben nach einem Neustart von CDMW nicht erhalten.

<a id="mesh_editor-13"></a>

### Mehrere Meshes gleichzeitig

1. Öffnen Sie während einer unfertigen Bearbeitung ein weiteres Mesh, um einen neuen Tab zu öffnen.

- Jeder Tab behält seine Bearbeitung, Auswahl, Ansicht und seinen Verlauf.
- **Abschließen** und **Verwerfen** wirken auf den sichtbaren Tab.
- Beim Schließen eines Tabs oder von CDMW wird für jede unfertige Bearbeitung nachgefragt.

- Bis zu vier Tabs behalten ihre 3D-Ansicht geöffnet.
- Weitere Ansichten öffnen mit ihren Änderungen erneut, sobald Sie sie auswählen.
- Bei einer Zeitüberschreitung öffnet nur die Sitzung dieses Tabs erneut.

<a id="mesh_editor-14"></a>

### Texturen bearbeiten

- Klick **Texturen** um die Liste neben der 3D-Ansicht zu öffnen.
- Sie ist anfangs geschlossen und merkt sich Ihre Einstellung.
- Klappen Sie einen Teil für Miniaturansichten, Rollen, Spielpfade und Status der Texturen auf.
- Bei mehreren Dateien steht jede Datei über ihren Teilen.
- Zeigen Sie auf einen Teil oder eine Textur, um den Teil hervorzuheben, ohne ihn auszuwählen.

- Doppelklicken Sie auf eine Textur, um sie zu öffnen oder die bereits geöffnete Textur auszutauschen, im Bereich **Textur-Editor** unter der Liste.
- Werkzeuge mit ihren Optionen stehen in zwei Spalten über Auswahl, Ebenen, Anpassungen und Verlauf.
- Die Textur passt sich der Arbeitsfläche an.
- Der Bereich folgt der Schriftgröße und den **Einstellungen** des Mesh-Editors.

- Beide Bereiche lassen sich links oder rechts andocken, ablösen und in der Größe ändern.
- Sie merken sich ihre Position.
- Wird die Liste ausgeblendet, verbreitert sich der offene Editor auf etwa die halbe Breite des Mesh-Editors.
- **Texturen** holt die Liste in ihrer vorigen Breite zurück.
- **Editor schließen** schließt den Editorbereich und behält die Änderungen.

- Striche und Anpassungen erscheinen beim Loslassen auf dem Modell, auch bei Materialebenen, Details und Masken.
- **Keine einzelne Datei** öffnet die Quelle einer zusammengesetzten Farbe oder lässt Sie eine auswählen.

> [!NOTE]
> Der Editor markiert Texturen ohne Live-Vorschau.

- Zeigen Sie vor dem Malen auf die Warnung am Dateinamen.
- Sie sehen, welche Teile sich die Textur teilen.
- Die Statuszeile zeigt, ob Änderungen gespeichert sind, und listet weitere Spieldateien auf, die CDMW im Hintergrund findet, wie bei **Referenzen finden**.

- Um ein einzelnes Stück zu bemalen, wählen Sie seine Flächen am Modell oder sein Teil in der Teileliste aus.
- Öffnen Sie dann im Textur-Editor-Panel den Abschnitt Auswahl und wählen Sie **Aus Mesh-Auswahl auswählen**.
- Die Pixel, die diese Flächen bedecken, werden zur Auswahl und nach dem Modus des Abschnitts mit ihr kombiniert.
- Das ist ein Rückgängig-Schritt.

> [!NOTE]
> Ausgewählte Flächen, die die geöffnete Textur nicht verwenden, werden ausgelassen, und Detailtexturen werden abgelehnt.

- UVs außerhalb von 0-1 werden in den Bereich 0-1 zurückgerechnet, da das Modell die Textur wiederholt, obwohl die UV-Seite nur 0-1 zeigt.
- Wenn gespiegelte oder überlappende UVs andere Flächen auf dieselben Pixel legen, meldet das Panel dies, denn Malen verändert auch diese Flächen.
- Vergrößern Sie die Auswahl um ein oder zwei Pixel, um Texturnähte abzudecken.

- Mesh- und Texturänderungen teilen sich einen Verlauf.
- **Rückgängig** und **Wiederholen** und ihre Tastenkürzel gelten für beide, auch im Textur-Editor-Bereich.
- Das Modell zeigt das Ergebnis sofort.
- Im **Aktionsverlauf** steht, welche Textur geändert wurde.

- **Abschließen** erstellt einen Entwurf, der die Texturänderungen speichert.
- Wenn Sie ihn nach einem Neustart von CDMW fortsetzen, sehen Sie die Änderungen wieder am Modell.
- Solange kein Entwurf existiert, meldet der Status, dass die Änderungen noch nicht gespeichert sind, und beim Schließen des Meshs wird nachgefragt.

- **Mod erstellen** erstellt auch einen Mod, wenn Sie nur Texturen bearbeitet haben.
- Jede geänderte Textur wird mit ihrem Spielpfad im selben Mod abgelegt, im Originalformat, in der Originalgröße und mit den ursprünglichen Mipstufen.
- Unveränderte Texturen werden übersprungen.
- In jeder Zeile für eine bearbeitete Textur steht **wird geschrieben**, **weggelassen** oder **Blockiert**mit der Begründung und allen anderen betroffenen Spieldateien.

- Eine Textur wird weggelassen, wenn kein Teil im Mod sie nutzt, etwa wenn ihre Teile gelöscht wurden, **Einschließen** deaktiviert ist oder nur der ausgeschlossene angepasste Körper sie nutzt.
- Eine blockierte Textur stoppt den Build.
- Texturänderungen im Mesh-Editor wurden noch nicht im Spiel geprüft.

<a id="mesh_editor-15"></a>

### 3D PBR Paint (experimentell)

- Malen Sie Farbe, Rauheit, Metallizität, Normale, Höhe, Emissiv und Deckkraft direkt auf das Modell, in Ebenen, die bearbeitbar bleiben.

1. Öffnen Sie den Tab **Malen** und wählen Sie im rechten Bereich das Teil und einen Modus und dann **3D-Malen starten**.

- Die linke Maustaste malt, die rechte Maustaste dreht die Ansicht.

- **Full PBR (Ebenen backen)** malt die Farb-, Material- und Normalmaps des Teils. Die Maskenmodi malen einen Kanal einer Detail-, Färbe-, Cutout-Alpha- oder EyeCover-Maske und lassen ihre anderen Kanäle unverändert.
- **Ebenen & Smart-Masken** fügt Mal- und Füllebenen hinzu. **Mesh-Maps backen** backt Umgebungsokklusion, Krümmung, Welt-Normalen und Positionen, die **+ Kantenabnutzung**, **+ Hohlraum-Schmutz** und **+ Staub oben** als Masken verwenden.
- **Höhe zu Normale** wandelt gemalte Höhe in Normalendetail um, Grün nach unten, wie das Spiel es liest. Texel, die Sie nicht gemalt haben, behalten die eigenen Normalen des Teils.
- **Stiftdruck** lässt den Druck eines Grafiktablett-Stifts jeden Stempel formen. Eine Maus malt immer mit vollem Druck.
- **PNG laden...** unter Abziehbild / Stencil lädt ein Bild zum Stempeln. Ein Abziehbild malt seine Farben; ein Stencil verwendet es als Maske. Es landet nur auf Vorderseiten, die die Kamera sieht.

- Überlappende oder gespiegelte UVs legen mehrere Flächen auf dieselben Texel, sodass ein Strich dort alle davon malt.
- Das Bedienfeld warnt vor dem ersten Strich.
- **UV-Überlappung anzeigen** markiert diese Texel auf dem Modell und **Überlappung in 2D-Leinwand** markiert sie auf der UV-Leinwand.
- CDMW sagt außerdem, welche anderen Spieldateien die von Ihnen gemalten Texturen verwenden.

- **Auf Mesh anwenden** legt das Ergebnis in einem einzigen Rückgängig-Schritt auf das Modell und **Anwenden & DMM-Mod erstellen...** geht weiter zu **Mod erstellen**.
- Ein Layered-Full-PBR-Teil wird als Plain-PBR-Material mit eigenen Texturen geschrieben.

- Die Ebenen werden beim Malen mitgesichert.
- **Abschließen** sichert sie im Entwurf; das Textur-Editor-Bedienfeld meldet, wenn sie noch nicht gesichert sind, und beim Schließen wird zuerst nachgefragt.
- Setzen Sie den Entwurf fort und starten Sie 3D PBR Paint auf demselben Teil, um die Ebenen zurückzubekommen.
- Die gebackenen Mesh-Maps sind ein lokaler Cache im Entwurf: Sie gehören nicht zum portablen Inhalt des Entwurfs und werden bei Bedarf neu gebacken.
- **Malerei zurücksetzen** verwirft die gesicherten Ebenen des Teils.
- Nachdem eine Textur eines Teils mit Full PBR ersetzt wurde, kommen die Ebenen mit einer Warnung zurück; auf einer Maske, die sich seit dem Malen anderweitig geändert hat, werden sie nicht zurückgelegt.

- 3D PBR Paint wurde nur in CDMW geprüft.
- Plain-PBR-Materialien sowie gemalte Cutout-Alpha- und EyeCover-Masken wurden im Spiel nicht geprüft.

<a id="mesh_editor-16"></a>

### Materialfarben

Die meiste Rüstung bezieht ihre Farbe aus Tönungen in ihrer Materialdatei, die ihre Farbmaske anwendet, nicht aus einer Basisfarbtextur.

> [!NOTE]
> Das Malen einer Textur ändert diese Teile nicht; Materialfarben schon.

- Wählen Sie Teile mit demselben Material aus und klappen Sie dann **Materialfarben** im Inspektor auf.
- Wählen Sie eine neue Farbe für eine Zeile wie **Tönung (Rotmaske)**, und wählen Sie dann **Farben anwenden**. Jedes Teil, das das Material verwendet, ändert sich mit.
- Jede Farbe behält ihre Stärke (Alpha). Es werden nur Farben aufgeführt, die das Material bereits hat; es wird keine hinzugefügt.
- **Originalfarben wiederherstellen**, **Original** oder **Rückgängig** stellen die Quellfarben wieder her. **Mod erstellen** schreibt die Farben in die Materialdatei des Mods.

> [!NOTE]
> Importierte Materialien und Materialien, die **Shader-Experimente** mit eigenen Zeilen neu schreiben, können diese Farben nicht verwenden.

Die Vorschau nähert die Farbmaske des Spiels nur an; neue Farben wurden im Spiel nicht geprüft.

<a id="mesh_editor-17"></a>

### Gespeicherte Entwürfe und erstellte Mods

- Für ein im Archiv-Browser geöffnetes Mesh wird jedes Mal ein Entwurf gespeichert, wenn Sie **Mesh-Bearbeitung abschließen** wählen, damit Sie CDMW schließen und später weitermachen können.
- Änderungen, die im Editor noch offen sind, bleiben neben dem Entwurf erhalten, bis Sie sie abschließen oder verwerfen; wird CDMW vorher geschlossen, setzt der Editor beim nächsten Öffnen des Entwurfs mit ihnen fort.
- **Mod erstellen** bewahrt den Bearbeitungsstand außerdem zusammen mit der Mod auf.

Beim nächsten Start nach einem unerwarteten Schließen listet CDMW die während der Bearbeitung gespeicherten Entwürfe auf und bietet an, **Entwürfe & Mods** mit diesen Entwürfen zu öffnen.

- Öffnen Sie **Entwürfe & Mods** über die Werkzeugliste. Auch **Frühere Arbeit fortsetzen...** im Mesh-Editor oder im Rechtsklickmenü eines Meshes im Archiv-Browser öffnet die Seite.
- Jede Zeile zeigt, wann der Eintrag gespeichert wurde, seinen Namen, die Spieldatei, ob es ein Entwurf oder eine erstellte Mod ist, den Bearbeitungsdurchgang und ob er zu den aktuellen Spieldateien passt.
- Ein Build, der mehrere Spieldateien ändert, zeigt in der Spalte Spieldatei die erste mit der Anzahl der übrigen; sein Tooltip und Einzelheiten listen jede Datei auf. Die Spalte zeigt jeden Dateinamen vollständig und kürzt die Ordner davor.
- Wählen Sie eine Zeile und dann **Weiter bearbeiten**. CDMW wählt die Spieldatei im Archiv-Browser aus und stellt dann entfernte Teile, die Einrichtung von Formänderung und Anpassung und die angepasste Form wieder her.
- Wählen Sie im Mesh-Editor **Entwurf benennen...**, um dem geöffneten Entwurf einen Namen zu geben und sein Projekt auszuwählen. In **Entwürfe & Mods** können Sie unter Einzelheiten einen Namen, ein Projekt oder Ihre Notizen ändern; wählen Sie dann **Änderungen speichern**.
- Wählen Sie **Neues Projekt...**, um zusammengehörige Arbeiten zu gruppieren, und dann **In Projekt verschieben...**, um die ausgewählten Entwürfe und Mods hineinzulegen. Wenn Sie ein Projekt löschen, bleiben seine Entwürfe und Mods erhalten.
- Wählen Sie **Duplizieren...**, um einen Entwurf zu kopieren und eine Variante auszuprobieren, ohne das Original zu ändern.
- Wählen Sie **Löschen...**, um einen Entwurf zu entfernen. Bei einer erstellten Mod behält **Aus Liste entfernen...** den Mod-Ordner; mit **Ordner öffnen** können Sie ihre Dateien selbst löschen.
- Wählen Sie **Mod-Ordner hinzufügen...** für einen Mod aus einer früheren Version oder von jemand anderem, einschließlich benutzerdefinierter loser Meshes außerhalb des Basisspiels (angezeigt als Benutzerdefinierte Datei (nicht im Basisspiel)). Bearbeitung fortsetzen öffnet das fertige Mesh als neuen Durchgang mit lokalen oder Spielmaterialien, Skelett und Texturen.
- **Mod-Ordner hinzufügen...** öffnet auch Mods, die nur pac_xml-Materialdateien enthalten. Nutzen Sie in einem großen entpackten Ordner die Namens- und Shaderfilter der Modellauswahl.
- Wählen Sie zwei oder mehr erstellte Mods aus, die verschiedene Spieldateien ändern, etwa zwei Teile einer Rüstung, und wählen Sie Zu einer **Mod** kombinieren..., um sie in eine neue Mod zu schreiben. CDMW listet zuerst jede Datei auf, die die neue Mod enthalten wird, und ob sie eine lose Mod oder eine DMM-Archivgruppe wird; ändern zwei Builds dieselbe Spieldatei, nennt CDMW die Datei und beide Builds und schreibt nichts. Geben Sie einen Titel und einen neuen oder leeren Ordner außerhalb des Spielordners an und wählen Sie dann Kombinieren. Die ausgewählten Mods bleiben unverändert, und die neue Mod erscheint daneben in der Liste. Abbrechen hält an jeder Stelle an und hinterlässt keinen Ordner.
- Neuen Gegenstand erstellen führt jedes .cdmw-Gegenstandspaket, das es schreibt, mit den Einstellungen auf, mit denen es geschrieben wurde. Wählen Sie das Paket aus und dann **Weiter bearbeiten**, um es in Neuen Gegenstand erstellen zu öffnen.
- Wählen Sie Gegenstandspaket hinzufügen... für eine .cdmw-Datei, die mit einer früheren Version oder von jemand anderem geschrieben wurde. **Weiter bearbeiten** stellt ihre Einstellungen dann aus dem Paket wieder her. Pakete anderer Werkzeuge, etwa Prefab- oder Texturpakete, werden aufgeführt, können aber nicht fortgesetzt werden.
- Bei einem Gegenstandspaket behält **Aus Liste entfernen...** die .cdmw-Datei und entfernt nur die gespeicherten Einstellungen.

Kombinierte Mods wurden noch nicht im Spiel geprüft.

- Wenn Sie eine Spieldatei öffnen, für die es schon Entwürfe gibt, fragt CDMW zuerst, noch bevor etwas geladen wird.

1. Wählen Sie Fortsetzen für den neuesten Entwurf, Neu beginnen, um die Spieldatei zu bearbeiten, oder **Entwurf auswählen...**, um einen anderen zu wählen.

- Ihre Entwürfe bleiben in jedem Fall erhalten.

- Wenn das Spiel die Datei geändert hat, seit die Arbeit gespeichert wurde, fragt CDMW nach, bevor es mit seiner gespeicherten Kopie der früheren Datei weitermacht.
- Ein wiederhergestellter älterer Speicherstand enthält eventuell nicht die neueste Bearbeitung.

- Ein Entwurf behält seinen Rückgängig-Verlauf, nachdem CDMW geschlossen wurde, bis zu 64 Schritte und 256 MiB je Entwurf.
- Die für einen Absturz aufbewahrten unfertigen Bearbeitungen zählen zu den 256 MiB, höchstens zur Hälfte, und verdrängen nie die drei neuesten Schritte.
- Textur- und Materialdateien, die Entwürfe gemeinsam nutzen, zählen nicht.
- Rückgängig geht durch die abgeschlossenen Bearbeitungen zurück, Wiederholen wieder vor.
- Nicht abgeschlossene Bearbeitungen kehren im Editor als ein Schritt zurück: Wiederhergestellte Bearbeitungen.
- Ein von der Festplatte geöffnetes Mesh hat keinen Entwurf und behält seinen Verlauf nur, solange es geöffnet ist.

<a id="mesh_editor-18"></a>

### Mesh-Datei exportieren

1. Öffnen Sie **Ausgabe** und wählen Sie Exportieren….
1. Wählen Sie GLB (.glb), FBX (.fbx) oder OBJ (.obj) und dann einen Dateinamen.

- GLB steht für die Bearbeitung geriggter Modelle an erster Stelle; OBJ enthält weder Armatur noch Gewichte.

1. Der Export speichert die aktuellen Änderungen und ihre CDMW-Begleitdateien, ohne die Bearbeitung abzuschließen.
1. Bewahren Sie die Dateien zusammen auf.

- Um eine bearbeitete Datei mit ihrer Begleitdatei zurückzuholen, wählen Sie **Paket in CDMW öffnen...** und dessen Ordner.
- Ein separater .gltf-Export ist nicht verfügbar.

1. Bewahren Sie für externe Bearbeitung die exportierte GLB-, FBX- oder OBJ-Datei zusammen mit den CDMW-Begleitdateien auf.

- Eine exakte Rückübernahme braucht stabile Vertex- und Gelenkidentitäten; topologieändernde Modifikatoren können sie ungültig machen.
- Erhalten Sie in Blender die _CDMW_VERTEX_ID-Attribute für GLB oder die CDMW_VERTEX_ID-UV-Ebene für FBX, exportieren Sie die vorgesehenen Meshes und die Armature und schließen Sie alle Knocheneinflüsse ein.
- Hin und zurück mit Blender, am Ende dieses Themas, beschreibt die Schritte und Exporteinstellungen in Blender.

<a id="mesh_editor-19"></a>

### PAC exportieren als…

- Wählen Sie nach **Mesh-Bearbeitung abschließen** die Option PAC exportieren als…, um nur die PAC unter einem neuen Namen oder Pfad zu speichern.
- Das vollständige Ziel wird gespeichert; vorhandene Exporte werden überschrieben.
- Es wird kein Mod-Ordner oder Bericht erstellt.

Wenn die Bearbeitung Begleitdateien oder mehrere Meshes benötigt, verwenden Sie **Mod erstellen**.

> [!NOTE]
> - Die Originalquelle kann nicht überschrieben werden.
> - Das Umbenennen der PAC ändert keine Verweise in anderen Spieldateien.

<a id="mesh_editor-20"></a>

### Mod erstellen

- Build-Mod schreibt Pakete mit losen Dateien für DMM (Definitive Mod Manager).
- Andere Mod-Manager werden seit dem DLC-Update vom Oktober 2026 nicht unterstützt.

**Mod erstellen** enthält die erforderlichen erzeugten Begleitdateien.

> [!NOTE]
> Der Export einer einzelnen Mesh-Datei kann fehlen, wenn die Begleitdateien nicht mitgeführt werden können.

- Vorhandene Ausgabeordner und ZIPs werden nicht überschrieben.
- Prüfen Sie bei einem unklaren Ergebnis die fertige Ausgabe, bevor Sie es mit einem neuen Ziel erneut versuchen.

> [!WARNING]
> Wenn eine Formänderung an einer PAC bei größerem Kameraabstand verschwindet, aktiviere unter „**Mod erstellen**“ die Option „Formänderungen auf alle LODs anwenden (experimentell)“ oder wähle unter „PAC exportieren als“ den Dateityp für alle LODs.

Die vereinfachten Meshes und ihre Bindungen bleiben erhalten.

> [!NOTE]
> Du benötigst die ursprüngliche Bearbeitung mit unveränderter Topologie.

Prüfe Nähte und Schattierung im Spiel.

- CDMW-Versionen vor 0.12.0-alpha.6 behielten in den niedrigeren LODs nur verstreute Dreiecke, sodass damit erstellte Meshes in der Entfernung zerfallen.
- Der Mesh-Editor weist beim Öffnen einer solchen PAC darauf hin.
- Wähle „**Mesh-Bearbeitung abschließen**“, auch ohne weitere Änderungen, und dann „**Mod erstellen**“ oder „PAC exportieren als“: Die beschädigten LODs werden aus dem vollständigen Modell neu aufgebaut.
- Die Datei wird größer.

1. Um sie zu behalten, schalte unter „**Mod erstellen**“ die Option „Beschädigte LODs aus dem vollständigen Modell neu aufbauen“ aus.

- LODs aus dem Spiel oder aus einem anderen Werkzeug werden dadurch nie verändert.

- Nach einer **Anpassung** lässt Build-Mod den Körper weg, an den das Outfit angepasst wurde, auch in einem späteren Bearbeitungsdurchgang.
- So ändert die Mod nur das Outfit, und andere Körper-Mods funktionieren weiter.
- Um auch deine Änderungen am Körper mitzuliefern, aktiviere **Körper einschließen** im Build-Mod-Fenster.

> [!WARNING]
> „**Schichten darunter erhalten (experimentell)**“ im Fenster „**Mod erstellen**“ verhindert, dass ein bearbeitetes Kleidungsstück die angehakten Schichten schneidet, etwa Lowerbody für die Hose unter einem gekürzten Mantel oder Nude für die Haut, die ein gekürztes Kleidungsstück jetzt freilässt.

- Das Ausblenden ganzer Teile bleibt unverändert, daher kann andere Ausrüstung diese Schichten weiterhin ausblenden.
- Der Mod liefert partshrinkdesc.xml mit und steht daher mit anderen Mods in Konflikt, die diese Datei mitliefern.

> [!NOTE]
> Testen Sie im Spiel; die Vorschau zeigt es nicht.

Schneidet das Kleidungsstück keine der gewählten Schichten weg, lässt der Build eigene Kürzungsregeln aus und listet die tatsächlich weggeschnittenen Schichten auf.

1. Öffnen Sie zur Exportprüfung die tatsächlich fertiggestellte Ausgabe samt Abhängigkeiten und vergleichen Sie eine bekannte Änderung.

> [!NOTE]
> Das Öffnen des Originalarchiveintrags oder Fortsetzen des laufenden Editors liest nicht die exportierten Bytes zurück.

- Vorschau und Paketprüfung bleiben von Tests im Spiel getrennt.

- PAC exportieren als… schreibt nur die fertige PAC in den gewählten Pfad.
- DMM-Archivgruppe schreibt das Mesh als Archivgruppe in einen Paketordner, den DMM über den Pfad bereitstellt; im Spiel wird nichts installiert. Frisuren werden immer so erstellt, zusammen mit ihrer Friseurauswahl.

1. Verwende Texturen für die Texturbearbeitung; Haaraussehen hat außerdem eine eigene Übergabe für die DDS-Bearbeitung.
1. Verwende Neuen Gegenstand erstellen für eine neue Ausrüstungsidentität und Bewegung & Kampf für die Ausrüstungsplatzierung.

Mesh-Editor folgt der gewählten Oberflächensprache.

> [!NOTE]
> Die verfügbaren Werkzeuge hängen weiterhin vom Quellformat, der gewählten LOD und dem Ausgabeweg ab.

<a id="mesh_editor-21"></a>

### Tastenkürzel

- Klicken Sie zuerst in das Ansichtsfenster, damit der Editor Tasten empfängt.
- Tastenkürzel warten, während Sie in ein Textfeld tippen, und eine Taste bewirkt nichts, wo ihre Schaltfläche nicht verfügbar ist.

- Werkzeuge: Q Auswählen, G **Verschieben**, R **Drehen**, S **Skalierung**, Shift+G Greifen, Shift+S Glätten, I Aufblasen, P Zusammenziehen, Shift+W **Biegung**.
- Auswahl: 1, 2 und 3 wählen Scheitelpunkt, Kante und Fläche. B wählt Rechteck und C wählt **Pinsel**. A wählt alles aus, Alt+A hebt die Auswahl auf, Ctrl+I kehrt sie um und L wählt verbundene Elemente. Ctrl mit Plus oder Minus auf dem Ziffernblock vergrößert oder verkleinert die Auswahl. Shift+Z wechselt zwischen Sichtbar und **Röntgenansicht**.
- Halten Sie beim Auswählen Shift gedrückt, um hinzuzufügen; ein Shift-Klick schaltet ein Element um. Halten Sie Ctrl gedrückt, um abzuziehen. Die Einstellung Vorgang bleibt unverändert.
- **Ansicht**: F oder der Punkt auf dem Ziffernblock rahmt die Auswahl ein, Home passt das Mesh ein. Ziffernblock 1, 3 und 7 zeigen vorne, rechts und oben; mit Ctrl hinten, links und unten.
- Verlauf: Ctrl+Z macht rückgängig; Ctrl+Shift+Z oder Ctrl+Y stellt wieder her. Delete entfernt die Auswahl oder in den Haarwerkzeugen das ausgewählte Haar.
- Esc bricht eine Geste ab, schließt dann ein offenes Menü und kehrt dann zu **Umkreisen** zurück.

- Um eine Taste zu ändern, wählen Sie Tastenkürzel... im Menü „**Ansicht**“ oder in den Haarwerkzeugen.
- Klicken Sie auf ein Tastenkürzel und drücken Sie die neuen Tasten; Esc bricht ab, die Rücktaste entfernt es.
- Eine bereits belegte Taste wechselt zum neuen Befehl.
- Alle zurücksetzen stellt die Standardwerte wieder her.
- Seiten, die übrigen Auswahlformen, die Vorgangsoptionen und die Haarwerkzeuge haben anfangs keine Tasten.
- Änderungen bleiben für spätere Sitzungen erhalten.

<a id="mesh_editor-22"></a>

### Hin und zurück mit Blender

Mit diesen Schritten bringen Sie ein Spiel-Mesh, das Sie in Blender verschoben, geformt oder umgeformt haben, in dieselbe Spieldatei zurück, solange jedes Teil dieselben Vertices behält.

1. Öffnen Sie die Spieldatei im Mesh-Editor. Öffnen Sie **Ausgabe**, wählen Sie Exportieren… und dann GLB (.glb). Speichern Sie die Datei in einem neuen, leeren Ordner.
1. Bewahren Sie die exportierte GLB-Datei und ihre .meta.json-Begleitdatei zusammen in diesem Ordner auf und benennen Sie sie nicht um.
1. Wählen Sie in Blender File > Import > glTF 2.0 und öffnen Sie die GLB-Datei.
1. Formen Sie das Mesh um, indem Sie seine Vertices verschieben, drehen, skalieren oder modellieren. Fügen Sie keine Vertices hinzu und löschen Sie keine, und wenden Sie weder Subdivision, Decimate, Remesh noch andere Modifikatoren an, die die Topologie ändern.
1. Wählen Sie die Modell-Meshes und die Armature aus. Lassen Sie die Formen weg, die nur die Knochen anzeigen.
1. Wählen Sie File > Export > glTF 2.0. Aktivieren Sie unter Limit to die Option Selected Objects. Aktivieren Sie unter Data > Mesh die Option Attributes und setzen Sie Use Vertex Color auf Active. Aktivieren Sie Include All Bone Influences und lassen Sie +Y Up eingeschaltet.
1. Überschreiben Sie die exportierte GLB-Datei mit demselben Namen im selben Ordner.
1. Öffnen Sie in CDMW **Ausgabe**, wählen Sie **Paket in CDMW öffnen...** und wählen Sie den Ordner. Prüfen Sie das Ergebnis und wählen Sie dann **Mesh-Bearbeitung abschließen** und **Mod erstellen**.

> [!NOTE]
> Lehnt CDMW die Datei ab, nennt die Meldung das Teil, dessen Vertices nicht mehr übereinstimmen.

- Machen Sie die Topologieänderung in Blender rückgängig oder exportieren Sie erneut und wiederholen Sie die Bearbeitung.
- Bringen Sie ein Mesh im exportierten Format zurück: GLB als GLB, FBX als FBX.
- Behalten Sie bei FBX die UV-Ebene CDMW_VERTEX_ID.
- Blender kann gemeinsame Vertices auf flachen Flächen aufteilen; CDMW fügt sie wieder zusammen, wenn die GLB-Datei zurückkommt.

Um Geometrie hinzuzufügen oder zu entfernen oder ein anderes Modell zu verwenden, nutzen Sie stattdessen Ersatz importieren…, wie im zweiten Beispiel unten.

<a id="mesh_editor-23"></a>

### Beispiele aus der Praxis

**Einen Umhang aus einem Outfit entfernen**

1. Suchen Sie im Archiv-Browser die PAC-Datei des Outfits und wählen Sie **Im Mesh-Editor öffnen**.
1. Schalten Sie im ⋯-Menü über der Teileliste **Farben pro Teil** ein, um zu sehen, welches Teil der Umhang ist.
1. Deaktivieren Sie **Mod** oder **Einschließen** für dieses Teil. Ausblenden über **Ansicht** blendet es nur im Ansichtsfenster aus.
1. Prüfen Sie die **Ausgabevorschau**. Der Umhang sollte verschwunden sein.
1. Wählen Sie **Mesh-Bearbeitung abschließen** und dann **Mod erstellen**.
1. Aktivieren Sie die Mod in DMM, mounten Sie sie und prüfen Sie das Outfit im Spiel.

> [!NOTE]
> Wenn Sie das Teil nicht deaktivieren können, zeigen Sie mit der Maus darauf, um den Grund zu sehen; eine niedrigere LOD-Stufe, die CDMW nicht zuordnen kann, verhindert das Weglassen eines Teils.

**Ein eigenes Modell anstelle eines Spiel-Meshes einsetzen**

1. Öffnen Sie die Spieldatei, die Sie ersetzen möchten, im Mesh-Editor.
1. Für ein Modell, das sich mit dem Körper biegt, öffnen Sie **Teile** und wählen Sie Rig als GLB exportieren…. Importieren Sie diese GLB-Datei in Blender, passen Sie Ihr Modell daran an und gewichten Sie es auf ihre Armature. Verschieben, drehen oder skalieren Sie die Knochen nicht.
1. Exportieren Sie Ihr Modell aus Blender als GLB, mit der Armature.
1. Wählen Sie im Mesh-Editor Ersatz importieren… und wählen Sie Ihre Datei. Ordnen Sie jedes importierte Teil einem Spielteil zu.
1. Wählen Sie **Originalmaterialien behalten** für das Aussehen des Spiels oder **Importierte Materialien und Texturen** für Ihre eigenen. Erhöhen Sie bei eigenen Materialien die Rauheit, wenn die Oberfläche wie ein Spiegel glänzt.
1. Wählen Sie unter Gewichte die Option **Importierte Gewichte beibehalten**, wenn Sie Ihr Modell auf das exportierte Rig gewichtet haben. Andernfalls wählen Sie **Übertragung vom Original**.
1. Wählen Sie **Ersatz anwenden**. Prüfen Sie starre Teile in **Rig und Gewichte** und danach die **Ausgabevorschau**.
1. Wählen Sie **Mesh-Bearbeitung abschließen**, dann **Mod erstellen**, und testen Sie die Mod im Spiel.

Der Import behält die Größe und Position, mit der er exportiert wurde; **An Original anpassen** setzt ihn auf das Spiel-Mesh, und **Platzierung zurücksetzen** macht das rückgängig.

#### Referenzen

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/README.md)
- [SHADER_CONTROLS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/SHADER_CONTROLS.md)

[↑ Inhalt](#contents)

---

<a id="guide-placement-and-animations"></a>

## Bewegung & Kampf

<a id="placement_studio"></a>

- **Bewegung & Kampf** (Authoring; früher Platzierung & Animationen) ändert, wo ein Charakter eine Waffe trägt, welche Animationen dazugehören, wie seine Aktionen kämpfen und ablaufen, und erstellt oder bearbeitet sogar `.paa` Clips, und speichert dann alles als einen Mod für DMM.

1. Wählen Sie das **Charakter**, **Waffe** und **Steckplatz** oben, wenn Ausrüstung getragen wird; unter **Bewegungen & Animation** zeigt die obere Leiste die aktive Aktion sowie kontextabhängiges **Rückgängig / Wiederholen** (`Ctrl+Z` / `Ctrl+Y`), mit **Ansichtsfenster / Combo-Diagramm / Geteilt** oberhalb der 3D-Ansicht und der Wiedergabesteuerung darunter.

- Der rechte Bereich enthält vier Reiter: **Tragen & Passform**, **Bewegungen & Animation**, **Ihr Mod** und **Rig und Diagramme**.
- Die Dateien des Spiels werden nur gelesen.

**Eine Waffe an eine andere Körperstelle verschieben**

1. Öffnen **Tragen & Passform > Tragen**. **Wo es hängt** zeigt, wo die Waffe hängt und welche Hand sie hält. Fehlende Punkte werden erklärt, etwa ein Punkt für die Muskete der weiblichen Kliff-Figur, den ein anderer Mod hinzufügt. CDMW kann nur Punkte in den Spieldateien verschieben.
1. Wählen Sie eine Stelle unter **Verschieben nach**. Die Fußzeile sagt, was die Verschiebung bewirkt; fahren Sie mit der Maus darüber, um jede Zeile und Datei zu sehen, die sie ändert.
1. Lassen Sie **Auf die andere Seite spiegeln** für einen Körper aktiviert, der die Waffe in der linken Hand hält, etwa Damiane oder einen weiblichen Kliff. Ein neuer Befestigungspunkt hängt die Waffe dann an die gespiegelte Stelle.
1. Drücken Sie **Umhängen**. Waffe und Hülle bewegen sich gemeinsam, und nichts anderes, das an dieser Stelle hängt, bewegt sich mit.
1. Optional: Clipping prüfen unter **Passform prüfen**, oder probieren Sie Rüstung an unter **Tragen & Passform > Rüstung**.

**Position oder Winkel fein abstimmen**

- Unter **Tragen > Feinabstimmung**, wählen Sie unter **Anpassen** , ob der Gegenstandspunkt oder der Körperpunkt verschoben wird. Ein gemeinsamer Körperpunkt verschiebt jeden im Hinweis genannten Gegenstand und kann gespeichert werden.
- **Über die andere Schulter** spiegelt einen Rückenpunkt ohne Gegenstück in jeder Körperdatei; **Hängen wie…** kopiert den Punkt eines anderen Gegenstands in die Datei des gewählten Gegenstands; **Auf dem Rücken** versetzt eine Gegenstandsart über einen gemeinsamen Rückenpunkt samt ihren Dateien gleichmäßig.
- Tragen Sie Werte ein für **Lage** oder **Winkel**, verwenden Sie **Versetzen** und **Drehen**, oder wählen Sie **Verschieben**, **Drehen** oder **Neigung** über der Ansicht und ziehen Sie den Gegenstand. Rechtsklick-Ziehen oder Alt+Ziehen dreht die Ansicht; wechseln Sie **In der Hand** / **Weglegen** über der Ansicht und verwenden Sie **Zeigen** darunter für Skelett, Beschriftungen und Meshes.

> [!NOTE]
> Eine manuelle Änderung an einem Gegenstandspunkt, den sich mehrere Plätze in derselben Datei teilen, lässt sich nicht speichern.

1. Verwenden Sie **Umhängen** für eine Änderung nur an diesem Platz.

- Die neuen Trageanpassungen wurden noch nicht im Spiel geprüft.

**Zieh-Animationen ersetzen & Übergabe-Timing korrigieren**

1. Öffnen **Tragen & Passform > Ziehen ersetzen** , drücken Sie **Passende Zieh-Animationen finden** oder **Animationen einer anderen Waffe verwenden…** bevor sich etwas ändert.
1. Öffnen **Tragen & Passform > Zeitsteuerung** und drücken Sie **Messen** , um jedes Ziehen und Wegstecken zu prüfen; wählen Sie Zeilen und drücken Sie **Auswahl verschieben** oder **Alle auf Kontakt verschieben**. Beinahe-Treffer werden nur verschoben, wenn sie ausgewählt sind.

**Bewegungen, Aktionsdiagramme und Animationen durchsuchen**

1. Öffnen **Bewegungen & Animation > Bewegungen**.

- Die Schaltfläche **Wird bearbeitet** Leiste über den Unter-Tabs zeigt immer die geladene Bewegung, das Diagramm, den Animationsindex, die Länge und eventuelle ungespeicherte Clip-Bearbeitungen:

- **Spielbare Sätze**: einen Satz wählen und eine Bewegung anklicken, um ihre Zeitleiste zu laden und sie sofort in 3D abzuspielen.
- **Alle 558 Diagramme**: jedes Aktionsdiagramm einschließlich Bossen und NPCs; Kliffs und Damianes Diagramme behalten **Tragen & Passform**, während fremde Rigs nur als Skelett abgespielt werden – mit einem Klick auf die Schaltfläche **Zurück zum Charakter** Schaltfläche.
- **Rohe .paa-Clips**: jeden Animationsclip in den Archiven nach Rig, Typ oder Name filtern und direkt abspielen.

**Ändern, wie schnell Bewegungen abgespielt werden**

1. Öffnen **Bewegungen & Animation > Tempo festlegen** und setzen Sie Faktoren von 0,1× bis 5× für einen ganzen Satz, eine Bewegungsart, **Benannte Bewegungen** oder eine Bewegung; wählen Sie **Alle aufgelisteten Sätze** oder **Ausgehend von…** Voreinstellungen für die Stapelskalierung oder öffnen Sie einen früheren Tempo-Mod.
1. Lassen Sie **Verknüpfte Diagramme auch ändern** aktiviert, damit gemeinsame Bewegungen zusammen skaliert werden, und drücken Sie dann **Zu „Ihr Mod“ hinzufügen**.

**Sequenzer-Zeitleiste und Ereignisinspektor**

1. Wann **Bewegungen & Animation** geöffnet ist, spannt sich der **Sequenzer** über die gesamte Breite am unteren Rand des Fensters. Spuren sind gruppiert in einklappbare **Kampf**, **Audio & Effekte** und **Weitere Ereignisse** Bereiche mit einer eigenen **Klänge** Spur, **Alle Spuren anzeigen** Umschalter, **Sekunden / Bilder** Umschalter und Zoom-Steuerung.
1. Klicken Sie auf leeren Spurplatz zum Springen, ziehen Sie einen Balkenrand zum Umterminieren, ziehen Sie den Balken zum Verschieben, doppelklicken Sie einen Soundbalken für Wwise-Audio oder klicken Sie auf **+ Am Abspielkopf hinzufügen** , um ein sicheres Diagrammereignis oder Zeitfenster einzufügen.
1. Der Aktionsdiagramm-Editor und die Zeitleiste zeigen die IDs und bekannten Namen der Frame-Tags an. Prüfe nach einer Zeitänderung am Clip die aufgelisteten Diagramme und Mischräume. Vergleiche unter „Mischräume“ das Diagrammende und die Geschwindigkeitsfenster mit der letzten Phase von Clip 0. Die Warnungen beruhen auf Schätzungen und ändern keine anderen Dateien.
1. Ein Klick auf einen Balken wechselt zu **Bewegungen & Animation > Ereignis**, mit übersichtlichen Steuerelementen (Wwise-Soundauswahl mit Vorschau, Diagramm-Referenzauswahl, Regler/Hinweise), **Nur diese Bewegung** / **Auf alle anwenden** Bereich, **Duplizieren** / **Löschen** und eine ausklappbare **Erweitert / Rohfelder** Schublade.
1. In der Mittelansicht **Ansichtsfenster / Combo-Diagramm / Geteilt** öffnet die Knoten und lokalen Verzweigungen des Diagramms; Verweise auf externe Diagramme und gemeinsame Sätze werden neben dem Graphen gezählt.

> [!NOTE]
> Feldbedeutungen über gespeicherte Typen/Offsets hinaus sind im Spiel nicht bewiesen, und Verzweigungen können nicht hinzugefügt, entfernt oder dupliziert werden.

**Animationen erstellen oder erfassen (Motion-Capture & Animieren)**

1. Öffnen **Bewegungen & Animation > Animieren**. Sowohl die Kampfspuren als auch die Mehrknochen-Keyframe-Spuren erscheinen gemeinsam im unteren Sequenzer. Unter **Erstellen & Aufnehmen**:  Drücken Sie **Live-Webcam-Steuerung** um Ihre Webcam direkt mit 30 FPS an den 3D-Charakter zu koppeln, sodass Sie den geskinnten Charakter, den aktiven Waffen-Befestigungspunkt (verstaut vs. in der Hand) und die Sockets schon vor der Aufnahme live mitverfolgen können. Kalibrieren Sie Ihre Blickrichtung mit **Neutral kalibrieren**, passen Sie Glättung/Oberkörper/Waffengriff/Spiegelung live an, nehmen Sie mit Countdown auf, schneiden Sie per Schieberegler direkt am 3D-Rig (**Anfang setzen** / **Ende setzen**), und klicken Sie auf **Auf Zeitleiste anwenden**. Drücken Sie **Video verfolgen / Studio…** , um humanoide Bewegungen aus einem `.mp4`/`.mov` -Video (mit In/Out-Schnitt) oder eine Live-Webcam mit CPU-ONNX-Pose-Modellen zu verfolgen, die bei der ersten Nutzung heruntergeladen werden (**Schnell / Webcam BlazePose 3D** oder **Hohe Genauigkeit / Video RTMW3D-L Körper + Hände**, oder wählen Sie ein lokales `.onnx` Datei). Die automatische Erfassung richtet sich an standardmäßige humanoide `Bip01` -Skelette ab und belässt Unterschenkel in neutraler Haltung, wenn nur der Oberkörper im Bild ist; Monster-/Boss-Kreatur-Rigs werden sauber abgelehnt. Drücken Sie **Mocap importieren…** für das Retargeting von `.bvh`, Mixamo/SMPL/VRM/Character Creator/Unreal/Rigify/CMU `.glb`/`.gltf`, natives `.fbx` (mit Take-Auswahl; Blender wird nur genutzt, wenn der native Helfer nicht verfügbar ist) oder **Motion Pack** (`.fapspack` / `.motion`)-Animationen auf `Bip01`, mit einer bearbeitbaren Knochen-Zuordnungstabelle für benutzerdefinierte Rigs. Drücken Sie **In Blender bearbeiten** für den glTF-2.0-Austausch mit **Blender Bridge**, oder öffnen Sie **+ Mehr…** für **Leere Animation (Bindepose)**, **Aktuelle Pose halten**, **Laufende Animation kopieren**, **.paa von anderem Rig übertragen…**, oder **Motion Pack (.fapspack) exportieren…**.
1. Unter **Bewegung anpassen**, live anpassen **Mocap-Bereinigung** Filter (**Glättung**, **An Ort und Stelle fixieren**, **Nur Oberkörper** über die Spielbeine, **Waffengriff beibehalten** , um Schwert-/Fingergriff zu bewahren, **Füße am Boden fixieren** IK, **Kontakte & Körperabstand anpassen**, **Anatomische Gelenkgrenzen**, und **Schleifen-Überblendung**) sowie **Speed**, Schneiden, Halten, Distanz, Gieren und L↔R-Spiegelung. Weicht die Cliplänge von der geöffneten Diagrammbewegung ab, bietet das Banner über der Zeitleiste **Bewegungs-Endzeit aktualisieren** oder **Ereignisse & Fenster skalieren**.
1. Öffnen Sie die eingeklappte **Erweitert / Manuelle Bearbeitung** -Bereich nur, wenn Sie Clips direkt durchsuchen, manuelle 3D-Knochen-Dreh-/Verschiebe-Keys, Pose Kopieren/Einfügen/Spiegeln, Reach-/Plant-IK (mit **Körperfolge** und **Gelenkgrenzen**), **Körperteile übernehmen**, **Weitere Animation anhängen**, oder additive `B_face_com` **Gesichtsausdrücke**.
1. Erfasste/importierte Clips verwenden standardmäßig **Nur diese Bewegung (benutzerdefiniertes .paa — experimentell)** , wenn eine Diagrammbewegung geöffnet ist (oder **Originale .paa-Datei überall ersetzen**), dann drücken Sie **Zu „Ihr Mod“ hinzufügen** oder **.paa exportieren…**. Einzelkamera-Tracking kann bei Drehungen/Verdeckungen Tiefenschwankungen zeigen, und neue/erfasste Clips bleiben bis zur Prüfung im Spiel reine Vorschau.

**Blend-Spaces, Rig und Diagramme sowie Ihr Mod**

1. **Rig und Diagramme** enthält **Befestigungspunkte**, **Angetriebene Knochen**, **Rig-Verhalten**, **Aktionsdiagramme**, **Dateiänderungen** und **Blend-Spaces**.
1. Öffnen **Ihr Mod** , um jede Trage-, Clip-, Diagramm-, Tempo- und Blend-Änderung im Klartext zu prüfen, abzuwählen oder **Entfernen** Gegenstände und drücken Sie **Als DMM-Mod speichern**. In DMM einbinden und die erzeugte README-Checkliste im Spiel prüfen.

> [!WARNING]
> - **Experimentell:** bearbeitete und neue `.paa` Animationen, benutzerdefinierte Clip-Verweise pro Bewegung, Ziel erreichen, Fixieren, Übergänge, Knochen-Gizmo-Posen, Kampfereignis-/Fenster-/Wert-/Struktur-/Blend-Bearbeitungen, Trage-Bearbeitungen und Mods, die aus **Ihr Mod** wurden im Spiel nicht getestet, sofern sie nicht über Live **Edit** geprüft wurden.
> - Diagramm-Tempofenster und Diagramm-Temporate funktionierten im Spiel über Crimson Live **Edit**.
> - Vorschauen in CDMW beweisen niemals das Verhalten im Spiel; testen Sie Mods im Spiel.

[↑ Inhalt](#contents)

---

<a id="guide-speed-and-prefabs"></a>

## Tempo & Prefabs (verschoben)

<a id="speed_prefabs"></a>

**Tempo & Prefabs** ist kein eigener Tab mehr:

- **Animationstempo** wurden verschoben nach **Bewegungen & Animation > Tempo festlegen** in [Bewegung & Kampf](#placement_studio).
- **Spieltabellen** (KI-Bewegungsgeschwindigkeiten und geschobene Objekte) lassen sich bearbeiten über **Spieltabellenwerte bearbeiten...** in [Archiv-Browser](#archive_browser).
- Für einzelne `.prefab` Dateien klicken Sie rechts auf eine `.prefab` in [Archiv-Browser](#archive_browser) und wählen Sie **Prefab-Inspektor öffnen (Schnelldialog)...**.

Die Schritte für jede Seite befinden sich in ihrem neuen Abschnitt.

> [!WARNING]
> KI-Apps erreichen Tempo & Prefabs weiterhin über die experimentellen Tempo-Werkzeuge.

[↑ Inhalt](#contents)

---

<a id="guide-audio-and-voiceover"></a>

## Audio & Sprachausgabe

<a id="audio_studio"></a>

- **Audio & Sprachausgabe** (Erstellen) zeigt das Wwise-Audio des Spiels mit lesbaren Namen und macht aus Klangänderungen DMM-Mods.
- Die Spielarchive werden nur gelesen; die Seiten schreiben ausschließlich über den Export als lose Mod.

**HIRC & Ereignisse**

1. Wählen Sie eine Soundbank nach Namen. Die Namen stammen aus den eigenen Soundnamen-Dateien des Spiels, sodass ein Ereignis seinen Namen zeigt und nicht nur eine Nummer.
1. Öffnen Sie ein Ereignis, um seine Aktionen, Container, Sounds und Medien zu sehen. Wählen Sie einen Sound, um ihn vorzuhören: Die Wellenform zeigt Schleifenpunkte und Cue-Marker, und Abspielen und Stopp steuern die Wiedergabe.

**Bus-Mixer**

- Bus-Mixer listet die Busse der Laufzeit-Soundbank des Spiels auf.
- Ändern Sie die eigene Verstärkung eines Busses (BusVolume) oder die Lautstärke der Sounds, die direkt zu ihm geleitet werden (Lautstärke), und klicken Sie dann auf **Lose Mod schreiben...**. Neu laden liest die Soundbank erneut.

**Sprachausgabe & Skript**

1. Filtern Sie Sprachzeilen nach Sprecher, Sprache und Basisspiel oder DLC; Nur benannte Zeilen blendet nummerierte Sounds aus. Der Dateiname jeder benannten Zeile besteht aus dem Sprecher, einem Unterstrich und dem Schlüssel ihres Untertitels, sodass der Untertitel daneben angezeigt wird.
1. Abspielen lässt Sie eine Zeile anhören. **Untertitel in Übersetzungen bearbeiten** öffnet ihren Text. **WAV + Skript exportieren...** speichert WAV-Dateien und ein Skriptblatt; **Export abbrechen** stoppt den Vorgang.
1. **Zu Stapelersatz hinzufügen** sendet eine Zeile an die nächste Seite.

**Stapel & Konfigurationen**

1. Unter Stapelersatz werden die Sprachzeilen aufgelistet, die Sie mit **Zu Stapelersatz hinzufügen** gesendet haben. Wählen Sie für jede **Ersatz wählen...** oder verwenden Sie **Dateien aus Ordner zuordnen...**, um Dateien nach Namen zuzuordnen; Entfernen nimmt eine Zeile heraus.
1. Ein Ersatz kann eine selbst erstellte .wem sein oder eine WAV-Datei, die CDMW als 16-Bit-PCM schreibt. Sprachzeilen spielt das Spiel als Wwise Vorbis ab; eine Sprachzeile, die durch etwas anderes als eine .wem ersetzt wird, braucht daher Ihre eigene Wwise-Installation: Legen Sie den Pfad zu deren WwiseConsole.exe fest oder klicken Sie auf Erkennen und haken Sie die Vorbis-Option an, wenn Soundeffekte und Musik ebenfalls als Vorbis kodiert werden sollen. Ohne sie wird ein solcher Ersatz abgelehnt.
1. **Stapel prüfen** listet auf, was jedes Element bewirkt und welche Probleme es gibt; danach erzeugt **Lose Mod schreiben...** die DMM-Mod.
1. Sound-Konfigurationen zeigt die Sound-Konfigurationsdateien des Spiels nur zum Lesen.

> [!NOTE]
> CDMW bündelt keinen Wwise-Encoder und ändert die Einstellungen von DMM nicht.

> [!WARNING]
> - **Experimentell:** Audio-Mods aus diesem Werkzeug wurden im Spiel nicht getestet, abgesehen von früheren Prüfungen, dass sich Lautstärken von Soundbanks und die Bus-Verstärkung der Init-Soundbank auswirken.
> - CDMW hat geprüft, dass es jede Sound-Namensdatei liest und jeden Namen von Soundbanks und Ereignissen auflöst und dass es 72.601 von 74.966 englischen Sprachzeilen einem Untertitelschlüssel zuordnet; nicht geprüft wurde, wie eine ersetzte Sprachzeile, ein WwiseConsole-Stream oder eine Mixer-Änderung im laufenden Spiel abgespielt wird.
> - Namensdateien sind nur lesbar, weil das Spiel keine geänderten Namen daraus liest.
> - KI-Apps können Namen, Ereignisse, Soundbanks, Busse und Sprachzeilen über die experimentellen Audio-Werkzeuge lesen.

#### Referenzen

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/audio_studio/README.md)

[↑ Inhalt](#contents)

---

<a id="guide-morph-and-refit"></a>

## Formänderung und Anpassung

<a id="morph_refit"></a>

- Diese Schritte ergänzen die Schritte für Morph & Refit in [Mesh-Editor](#mesh_editor).
- Die Dateien des Spiels werden nur gelesen.

**Anderen Körper verwenden**

1. „Körper laden...“ öffnet die Archivauswahl. Öffnen Sie neben „Körper laden“ den Eintrag „**Andere Körperquelle**“ und wählen Sie **DMM-Körper-Mod...** oder **Lokale .pac-Datei...**.
1. Wählen Sie den Körper im Fenster „Körper laden“. Legen Sie das Rig fest, wenn eine Datei keinen Charakterpfad hat, und klicken Sie dann auf „Körper laden“. Der Körper steuert nur die Anpassung: „**Körper einschließen**“ bleibt aus, damit die Mod ihn nie mitliefert.

**Ein Outfit auf ein anderes Rig portieren**

1. „Körperübergreifend / Outfit portieren“ öffnet sich, wenn Körper und Outfit zu verschiedenen Rigs gehören. Es zählt die passenden Knochen und zeigt, wie sich die Proportionen unterscheiden.
1. „Skin-Gewichte“ bietet „**Hybrides intelligentes Retargeting (Gewichte des Outfits behalten)**“ oder „Vollständige Gewichtsübertragung des Zielkörpers (hauteng)“.
1. „**Outfit portieren**“ startet die Portierung. „**Knochen ablehnen, die das Skelett des Körpers nicht hat (empfohlen)**“ bleibt markiert; „**Anpassen ohne Portierung**“ überspringt die Portierung.
1. Passen Sie das Outfit an, dann „**Backen**“, „**Mesh-Bearbeitung abschließen**“ und „**Mod erstellen**“. Markieren Sie »Öffnen Sie das Outfit dann in „Neuen Gegenstand erstellen“, tragbar von Damiane« (oder dem Namen des Ziels) für einen separaten Gegenstand. Ohne diese Option ersetzt „**Mod erstellen**“ die eigene Datei des Outfits.

Hybrides intelligentes Retargeting verschiebt jede Skin-Zeile auf Knochen, die das Zielskelett hat, bis zu 6 pro Eckpunkt (4 bei Stoff), und fügt dem Outfit keine Knochen hinzu.

> [!NOTE]
> Ein Knochen, den der Körper nicht hat, lehnt den Build ab, außer Sie entfernen die Markierung der Prüfung; die ungenutzten Plätze werden dann benannt und sind ungetestet.

**Das Wackeln des Körpers kopieren und ändern, was das Outfit ausblendet**

1. „**Wackeln des Körpers auf das Outfit übertragen**“ unter „**Körper-Wackeln übertragen (Experimentell)**“ in „**Mod erstellen**“ hebt das Wackeln des Outfits dort, wo es auf der Haut liegt, an das des Körpers an und senkt es nie. „Stärke“, „**Max. Oberflächenabstand**“ und „Region“ legen fest, wie weit. „**Ursprüngliches Wackeln wiederherstellen**“ macht es rückgängig.
1. „**Ein anderes mitgeliefertes Schrumpfetikett für dieses Outfit verwenden**“ unter „**Körper ausblenden (Schrumpfetikett, experimentell)**“ nennt die Schichten, die das gewählte Etikett ausblendet. „**Eigene Regel (Erweitert)**“ liefert die gemeinsame partshrinkdesc.xml mit und kann mit anderen Mods kollidieren; sie lässt sich nicht mit „Schichten darunter erhalten“ kombinieren.

**Viele Outfits neu anpassen**

1. Unter „**Optionen zum Portieren & Erstellen (Experimentell)**“ auf dem Tab **Anpassung** befindet sich die **Stapelwarteschlange**. Klicken Sie für jede Outfit-PAC auf „**Outfit hinzufügen…**“.
1. „**In einem DMM-Paket bündeln**“ sammelt die Outfits, die bestanden haben. Klicken Sie auf „**Stapel starten**“, um jedes mit der gespeicherten Portierung, Wackelübertragung und Körperausblendung anzupassen; „**Stapel abbrechen**“ stoppt ihn.

- Bestanden: Kein geprüfter Punkt liegt hinter der Haut, und es gibt keine Skin-Warnung.
- Bestanden mit Warnungen: Skin-Hinweise oder ein Abstand unter dem gewünschten Freiraum.
- Manuelle Nachbearbeitung nötig: Die Prüfung war nicht verfügbar oder ein Punkt lag mehr als 2 mm hinter der Haut. „In »Durchsuchen« anzeigen“ wählt ihn aus.
- Fehlgeschlagen: Das Outfit konnte nicht angepasst oder erstellt werden. Die anderen laufen weiter.

> [!WARNING]
> - **Experimentell:** Portierungen, Wackelübertragung, Körperausblendung und Stapelergebnisse wurden an Testdateien und durch Lesen der Spieldateien geprüft, nicht im Spiel.
> - Das Skinning eines portierten Outfits, bewegtes Wackeln, was ein Schrumpfetikett ausblendet, und die Anpassung an einen DMM-Körper sind unbekannt. „Bestanden“ ist eine Stichprobenprüfung, kein Kollisionstest.
> - Ein getragenes Set nimmt „Körper laden“ und die Portierung an, aber nicht „Optionen zum Portieren & Erstellen“.

#### Referenzen

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/README.md)

[↑ Inhalt](#contents)

---

<a id="guide-blender-bridge"></a>

## Blender Bridge

<a id="blender_bridge"></a>

- **Blender Bridge** (Mesh-Editor, Blender-Menü) verbindet das geöffnete Mesh über das mitgelieferte **CDMW Bridge** Add-on.
- Sie bearbeiten in Blender und senden das Ergebnis zurück, und CDMW prüft es, bevor es das Mesh anrührt.
- Blender schreibt nie Spieldateien.

**Ein Mesh in Blender bearbeiten**

1. Klicken Sie einmal im Schritt „Modell“ von „Neuen Gegenstand erstellen“ auf „**blender.exe wählen...**“. Die Bridge verwendet dieses gespeicherte Blender.
1. Öffnen Sie das Blender-Menü in der oberen Leiste und klicken Sie auf „**Bridge in Blender installieren / aktualisieren**“. Dadurch wird die Erweiterung in Ihrem Blender installiert, sonst ändert sich dort nichts.
1. Klicken Sie auf „**In Blender bearbeiten**“. CDMW startet Blender oder sendet das Mesh an das bereits verknüpfte Blender.
1. Öffnen Sie in Blender in der Seitenleiste den Tab CDMW. Probleme erscheinen von selbst unter dem gewählten Teil, jeweils mit Schaltflächen, die sie in einem Rückgängig-Schritt reparieren.
1. Klicken Sie auf „An CDMW senden“.
1. Klicken Sie zurück in CDMW auf „**Rückgabe von Blender prüfen**“. Es listet pro Teil die verschobenen Eckpunkte, Normalen, UV0 und Gewichte sowie alle Warnungen auf.
1. Klicken Sie bei kompatiblen Änderungen, auch an der Topologie, auf „**Anwenden**“. Mit „**Ersatz importieren**“ ordnen Sie Teile manuell zu. Ein Rückgängig-Schritt stellt Mesh und Texturen zusammen wieder her. „**Verwerfen**“ wirft sie weg. Wenn sich das Mesh ändert oder Blender eine weitere Version sendet, prüfen Sie die wartende Version erneut, bevor Sie die Änderungen anwenden oder einen **Ersatz importieren**.

Haben sich beide Seiten geändert, wählen Sie „**Blender-Version anwenden**“ oder „**Stattdessen Blender aktualisieren**“.

**Schnell anwenden, Sets und Texturen**

- Legen Sie in Blender unter der Zahnrad-Schaltfläche das „Texturlimit“ fest oder wählen Sie im Objektmodus unter „Texturen“ die Option „Texturen skalieren...“ Mit „Originalgröße“ stellen Sie die importierten Bilder wieder her. Bearbeitete Bilder werden übersprungen.
- Markieren Sie „**Schnell anwenden (saubere Änderungen)**“, um die Überprüfung bei sauberen Änderungen mit gleicher Topologie zu überspringen. Ein Konflikt, eine geänderte Form, eine aktive **Anpassung**, eine lange Stoffbewegung, zurückgegebene Texturen, eine geänderte gebackene Vorschautextur oder eine Archivanpassung öffnen die Überprüfung trotzdem.
- Ein getragenes Set wird als ein Paket geöffnet, und nur die Teile, die Sie geändert haben, werden angewendet.
- Das Posenmenü unter „Rig & Gewichte“ zeigt in Blender Leerlauf, Arme hoch, Hocke, Gehschritt und Waffenschwung in der Vorschau. Manche stammen aus Spiel-Clips, manche sind eingebaute Drehungen. Beim Senden wird immer die Pose Ruhe verwendet.
- Aktivieren Sie in Blender unter „Texturen“ die Option „Geänderte Texturen senden“, bevor Sie auf „An CDMW senden“ klicken. CDMW synchronisiert jede Textur mit der passenden DDS-Datei des Meshs, auch wenn sie geschlossen ist. Es konvertiert glTF-Metallic-Roughness für ORM-, ARM-, RMA- und MRA-Maps. Änderungen aus dem Textur-Editor am verknüpften Mesh werden nach Blender übertragen. Prüfen Sie vor dem Anwenden Dokument, Teil und Kanal.
- Ein Shape Key oder Modifikator käme von selbst nicht bei CDMW an. „Einrechnen“ oder „**Anwenden**“ macht ihn zu einem Teil des Meshs; „**Verwerfen**“ oder „Entfernen“ verwirft ihn.

**In Blender beginnen**

- Wenn CDMW offen ist oder aus dem Bereich gestartet wurde, klicken Sie auf „Aus dem Spiel hinzufügen...“ Das Fenster bleibt offen, während Sie Meshes, Charaktere, Animationen und Rigs suchen, mehrere ankreuzen und hinzufügen. Datei > **Importieren** bietet dasselbe, und die Ordner-Schaltfläche öffnet eigene .pac-, .pam-, .pamlod-, .paa- und .cdmw-Dateien.
- „Ganze Outfits“ listet Rüstungssets und einzelne getragene Gegenstände mit ihrem Namen im Spiel auf. Ein Outfit kommt Teil für Teil auf einem gemeinsamen Rig an. Gegenstände, die die Spieldateien nicht eindeutig verbinden, stehen einzeln in der Liste.
- Kliff, Damiane und Oongka laden Körper und Rig dieser Figur zum Arbeiten. Teile derselben Figur teilen sich ein Rig; beim Hinzufügen lässt sich das abschalten.
- „In dieser Szene“ listet jedes Teil auf. „An CDMW senden“, „**Mod erstellen**...“ und „Spieldatei...“ verwenden das gewählte. Fügen Sie ein Teil hinzu, das schon da ist, wählen Sie, ob Sie Ihres behalten, es ersetzen oder eine zweite Kopie hinzufügen.
- „Vergleich & Passform“ zeigt das Original über Ihrer Bearbeitung, kehrt zu ihm zurück und markiert, wo der Körper durch die Kleidung kommt: rot, wo Ihre Bearbeitung es verursacht, gelb, wo auch die Teile des Spiels es tun. „Alle Testposen prüfen“ zählt die Punkte in jeder Pose.
- „Rig & Gewichte“ kopiert Gewichte von einem gewählten Mesh oder vom Körper und enthält „Automatisch binden“, „Bereinigen“ (6 Knochen, 4 bei Stoff) und Spiegeln.
- CDMW öffnet für das, was Sie senden, den Mesh-Editor, Neuen Gegenstand erstellen oder Bewegung & Kampf > Clip-Editor. Ist CDMW geschlossen, kann das Add-on es ohne Fenster im Hintergrund starten.
- Beim direkten Export von Meshes aus dem Archiv-Browser oder Mesh-Editor (GLB, FBX und OBJ) werden geschichtete Ver2-Vorschautexturen und XML-Fallback-Maps angehängt, und GLB-Exporte (ebenso wie Archiv-, Charakter- und lokale Abrufe über **Blender Bridge** auch ohne aktivierte Texturen) betten schreibgeschützte Spielmaterial-Herkunftsinformationen ein.
- Für Rüstungs-Kitbashing über mehrere in Blender geladene CDMW-Gegenstände (einschließlich linkübergreifender Abrufe, gelöschter Teile, duplizierter Shift+D-Teile oder fremder Spielskelett-Knochen bei Ersatz) verschieben, überordnen, gewichten oder verbinden Sie Spenderteile mit dem Ziel-Mesh: **Blender Bridge** bewahrt die Spielmaterial-Herkunft jedes Materials über Exporte hinweg, überspringt unveränderte gebackene Vorschautexturen bei der Rückgabe, zeigt Warnungen zu übermalten Vorschauen vor dem **Anwenden** an und lässt **Ersatz importieren** Spender-.pac_xml-Shader und Färbeverkabelung über Vorhandene Spielmaterialien übertragen. Im Spiel ungetestet.
- Direktes „**Mod erstellen**...“ und „Spieldatei...“ in Blender-first-Sitzungen schreiben saubere Mod-Ordner oder .pac/.pam/.pamlod/.paa-Dateien über den Exporter von CDMW, ohne .paz/.pamt-Spielarchive zu verändern, und „**Mod erstellen**...“ überträgt nach Möglichkeit automatisch eindeutige 1:1-Spender-.pac_xml-Shader oder warnt andernfalls, den Vorgang über „An CDMW senden“ abzuschließen. Sitzungen aus **Edit in Blender** werden über „An CDMW senden“ im Mesh-Editor abgeschlossen.

**Stoff**

- Eine Änderung mit gleicher Topologie behält die Stoffbindung eines Teils, und ein solches Teil hat höchstens 4 Gewichte pro Eckpunkt.
- Nach Topologieänderungen überträgt CDMW die Bindungen für jede LOD-Stufe von der ursprünglichen Oberfläche.
- Ist das nicht sicher möglich, bleibt das Mesh beim **Anwenden** unverändert.

- Solange eine Archivanpassung geöffnet ist, ist „**In Blender bearbeiten**“ deaktiviert: Schließen Sie zuerst die Anpassung ab und bearbeiten Sie das Ergebnis dann in Blender.
- Getragene Sets werden nicht blockiert.

> [!WARNING]
> KI-Verbindungen (experimentell) können die Verbindung lesen und dieselben Befehle senden.

- Sie können auch die Szene in Blender lesen, Teile und Outfits hinzufügen, die Passform prüfen und zum Original zurückkehren.
- Jede Änderung fragt zuerst nach.

> [!NOTE]
> Das Add-on können sie nicht installieren.

> [!WARNING]
> - **Experimentell:** Nachgewiesen sind Blender 5.1.1 und 5.3.1.
> - Die Prüfungen liefen mit den eigenen Testdateien von CDMW, eine davon in einem sichtbaren Fenster, und das Add-on meldet bei jedem anderen Blender „untested version“.
> - Dass Stoff erhalten bleibt, Testposen und Textur-Rundläufe wurden offline und in Blender geprüft, nicht im Spiel.
> - Ob der Körper durchscheint, wird an den Punkten des Körpers gemessen; eine kleine Lücke dazwischen kann verborgen bleiben.
> - Wackeln wurde nicht getestet.
> - Testen Sie jede Mod im Spiel.

#### Referenzen

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/blender_bridge/README.md)
- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/blender_addon/README.md)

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

1. Archive durchsuchen und die Texturersetzungsvorschau zeigen unterstützte DDS-Texturen auf der GPU.
1. Wählen Sie RGB, R, G, B oder A, eine Mip-Stufe und optional die Rekonstruktion von Normalen-Z; nutzen Sie Einpassen, 100 %, Zoom und Verschieben.

- Vorzeichenbehaftete Kanäle reichen von Schwarz bei -1 bis Weiß bei +1.

> [!NOTE]
> Nicht unterstützte Eingaben verwenden Bildvorschauen.

- Die Bearbeitungsfläche bleibt unverändert.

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

- **Deckkraft** begrenzt die Deckkraft pro Strich auch dort, wo sich Pinselabdrücke überlappen.
- **Fluss** bestimmt den Beitrag jedes Pinselabdrucks.
- Leichterer Stiftdruck ergibt einen schwächeren Strich.

Wenn der eigenständige Textur-Editor und der im Mesh-Editor offen sind, gelten Tastenkürzel und **Aktionen** für den Editor, den Sie gerade verwenden.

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
- **Planerprofil**: optionale Überschreibung des Verarbeitungsprofils, die Planerannahmen wie bevorzugte Komprimierung, Farbraum und Beibehaltungsverhalten ändert. Siehe [Planerprofile](#workflow_planner_profiles).
- **Farbraum**: optionale Überschreibung des Farbraums auf Regelebene.
- **Alpha-Richtlinie**: optionale Überschreibung der Alpha-Verarbeitung auf Regelebene.
- **Planerpfad**: optionale Pfadüberschreibung, die dem Planer mitteilt, welche Zwischenroute er bevorzugen soll. Siehe [Planerpfade](#workflow_planner_paths).

#### Autoren-Notizen

- Breite Familienregeln oben und einmalige Korrekturen für exakte Pfade unten platzieren.
- Verwenden Sie die [Gefundene Dateien](#workflow_matched_files) Tabelle, wenn Sie ausgewählte Zeilen schnell in Zuweisungsregeln für genaue Pfade umwandeln möchten.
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

Die Mod-Verwaltung hat vier Tabs: **Gegenstandspakete** sendet CDMW-Gegenstandspakete an DMM, **In DMM eingebunden** untersucht, was DMM derzeit für das Spiel einbindet, und **Konflikt-Inspektor** und **Patch-Zustand** prüft das gesamte Loadout (siehe [Projekte & Konflikte](#projects_conflicts)).

#### Gegenstandspakete

- DMM (Definitive Mod Manager) lädt die Gegenstände von CDMW ins Spiel.
- Gegenstandspakete verwaltet eine Liste von .cdmw-Gegenstandspaketen und sendet sie als einen Mod an DMM.

1. Wählen Sie unter Gegenstandspakete die Option Gegenstandspakete hinzufügen und wählen Sie die .cdmw-Dateien aus.
1. Wählen Sie die zu sendenden Pakete aus, oder wählen Sie keines aus, um alle zu senden, und wählen Sie **An DMM senden**. Wählen Sie beim ersten Mal den Ordner von DMM, der DMM.exe enthält, falls CDMW ihn nicht findet.
1. Aktivieren Sie in DMM den Mod namens CDMW items, klicken Sie auf Mount und starten Sie das Spiel aus DMM.

- Pakete, die vor der Einführung der Erweiterung .cdmw gespeichert wurden, enden auf .cditem.
- Sie werden weiterhin geladen und müssen nicht konvertiert werden.

- Erneutes Senden ersetzt CDMW items.

1. Behalten Sie alle Ihre CDMW-Gegenstände in diesem einen Mod: Ein DMM-Mod enthält vollständige Gegenstands- und Ladentabellen, daher ersetzen zwei solche Mods gegenseitig ihre Gegenstände.

- Jeder Gegenstand behält seine ID von einem Senden zum nächsten, damit Spielstände ihre Gegenstände wiederfinden.
- CDMW speichert die IDs in seinem eigenen Ordner, getrennt für jeden Spielordner, und schreibt nichts in den Spielordner.

**An DMM senden** übernimmt Gegenstands-IDs aus dem alten Ordner `.cdmw` im Spielverzeichnis beim nächsten Senden und lässt den alten Datensatz bestehen.

Senden Sie die Gegenstände nach einem Spielupdate erneut.

> [!NOTE]
> Ein Paket, das mit einer inkompatiblen Spielabhängigkeit abgelehnt wird, muss zuerst in Neuen Gegenstand erstellen aktualisiert werden.

Ein DMM-Mod, der die Gegenstands- oder Ladentabellen ersetzt, kann die Gegenstände von CDMW verdecken.

#### In DMM eingebunden (experimentell)

> [!NOTE]
> **In DMM eingebunden** liest die Einbindungsliste von DMM und prüft aktivierte Mods in DMM schreibgeschützt, um anzuzeigen, welche Mods welche Datei ersetzen oder hinzufügen und wo mehrere aktivierte Mods denselben Pfad berühren.

- Wählen Sie links einen Mod aus, um seine aktiven und von höher priorisierten Mods überschriebenen Dateien zu sehen, oder bleiben Sie bei Alle eingebundenen Mods für eine aktive Zeile pro Pfad.
- Überschneidungen nutzen bernsteinfarbenen Statustext und eine untere Detailleiste mit aktivem Gewinner und überschriebenen Mods; von DMM zusammengeführte Dateien bleiben als zusammengeführt markiert.
- Hinweisbanner warnen, wenn die Einbindung von DMM veraltet oder nicht mit den aktivierten Mods synchron ist.
- Öffnen Sie eingebundene oder überschriebene Meshes und DDS-Texturen sicher in den Editoren, filtern Sie „Archive durchsuchen“, öffnen Sie einen Mod-Ordner oder wählen Sie Überschneidungsbericht kopieren.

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
- CDMW exportiert Mods für DMM. Änderungen einer älteren CDMW-Version machen Sie rückgängig mit **Sicherung wiederherstellen...** oder **Entfernen, was ein älteres CDMW installiert hat...** in Archive durchsuchen.

Empfohlene Vorgehensweise: in einen Überprüfungsordner einbauen, in Compare oder einem externen Viewer überprüfen, dann kopieren oder Ihren Mod-Manager auf den endgültigen Mod-Ready-Ordner verweisen.

#### Referenzen

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md#output-review-and-mod-management)

[↑ Inhalt](#contents)

---

<a id="guide-projects-and-conflicts"></a>

## Projekte & Konflikte

<a id="projects_conflicts"></a>

- **Entwürfe & Mods** (Erstellen) enthält Projektarbeitsbereiche und **Mod-Verwaltung** (Werkzeuge) enthält die Tabs **Konflikt-Inspektor** und **Patch-Zustand**.
- Ein Projekt (.cdmwproj) sammelt Änderungen aus mehreren Werkzeugen und erstellt daraus eine DMM-Mod.
- Die Dateien des Spiels und die Einstellungen von DMM werden nur gelesen.

**Ein Projekt erstellen**

1. Klicken Sie unter „**Projektarbeitsbereich (.cdmwproj, experimentell)**“ auf „Neu...“ und wählen Sie einen leeren Ordner. Um später zu einem Projekt zurückzukehren, wählen Sie es im Projektfeld.
1. Klicken Sie auf „**Rezept hinzufügen...**“ oder „**Mod-Ordner hinzufügen...**“, um Dateien einzubringen. Wählen Sie Entwürfe, erstellte Mods oder Gegenstandspakete in der Liste aus und klicken Sie auf „**Ausgewählte Arbeit verknüpfen**“ (sie bleiben, wo sie sind) oder „**Ausgewählte Arbeit übernehmen**“ (ihre Dateien werden ins Projekt kopiert).
1. „**Zum aktiven Projekt hinzufügen (.cdmwproj, experimentell)**“ in Bus-Mixer und Stapelersatz fügt deren Bearbeitungen als eine Komponente hinzu. Das aktive Projekt ist das hier zuletzt geöffnete; erneutes Hinzufügen unter demselben Namen ersetzt es.
1. Entfernen Sie die Markierung einer Komponente in der Spalte „Enthalten“, um sie auszulassen, verschieben Sie sie mit „Früher“ oder „Später“ und behalten Sie ein Set mit **Voreinstellung speichern...**
1. Klicken Sie auf „**Build prüfen**“. Es schreibt nichts. Tabellen und Textdateien, die zwei Komponenten ändern, werden Datensatz für Datensatz zusammengeführt; jede andere Datei, die sie unterschiedlich schreiben, blockiert den Build, bis Sie eine der beiden abwählen oder den Konflikt in der Tabelle „Vorrang-Gewinner“ auswählen und auf „Vorrang-Gewinner wählen...“ klicken („Gewinner löschen“ entfernt eine Überschreibung).
1. Klicken Sie auf „**Gesamt-Mod erstellen...**“ und wählen Sie einen Ordner, oder markieren Sie zuerst „**An DMM senden**“. Aktivieren Sie die Mod in DMM und klicken Sie auf Mount. „**Als .cdmwproj.zip exportieren...**“ gibt das Projekt ohne Spieldateien und ohne die Pfade Ihres PCs weiter; „**Aus .cdmwproj.zip importieren...**“ liest eines ein. Speichern Sie die Ausgabe getrennt vom Projekt und seinen Eingabedateien.

**Sehen, wer sich bei jeder Datei durchsetzt**

1. Öffnen Sie Mod-Verwaltung > **Konflikt-Inspektor** und klicken Sie auf „**Loadout scannen**“.
1. Jede Zeile ist eine Datei, die zwei oder mehr Mods schreiben: Spieldatei, Konfliktergebnis (Beschattet, Identische Kopien, Von DMM zusammengeführt, Fehler bei Schwesterdateien), Bereitstellende Mod und Entschieden durch. „Manifest von DMM“ bedeutet, dass der Mount den Gewinner nennt; „Aus der Reihenfolge von DMM vorhergesagt“ bedeutet, dass die spätere Mod gewinnt.
1. Aktiviere **Deaktivierte Mods einbeziehen** oder Tiefenscan für alle für mehr Details. Wähle eine Zeile für Einzelheiten; Öffnen übergibt einen Fund an Kombinieren, den Mesh-Editor oder eine Zusammenführung von Tabellenrezepten in einen neuen Mod.
1. Klicken Sie in „**Entwürfe & Mods**“ auf „**Probelauf im Konflikt-Inspektor**“, um die geplante Mod eines Projekts vor dem Senden als letzte Mod hinzuzufügen. „**DMM-Schritte kopieren**“ listet auf, was in DMM zu ändern ist; „**Bericht exportieren...**“ speichert einen Bericht mit ersetzten Pfaden.

**Mods gegen den Spiel-Build prüfen**

1. Öffnen Sie Mod-Verwaltung > **Patch-Zustand** und klicken Sie auf „**Loadout prüfen**“. Jedes Projekt und jede DMM-Mod erhält eine Stufe: Geprüft fehlerfrei, Automatisch umbasierbar, Veraltet / Prüfung nötig, Inkompatibel oder Ungeprüft (Drittanbieter).
1. Eine Mod, die CDMW nicht geschrieben hat, ist immer „Ungeprüft (Drittanbieter)“. Sie zeigt als Heuristik gekennzeichnete Hinweise, kann nicht markiert werden und wird nie verändert.
1. Markieren Sie die von CDMW erstellten Einträge mit dem Status „Automatisch umbasierbar“ und klicken Sie auf „**Umbasierung in Vorschau zeigen**“. Prüfen Sie die Änderungen und Löschungen, bevor Sie auf „**Umbasierung anwenden**“ klicken. Wenn sich das Spiel, das Projekt oder der Mod geändert hat, rufen Sie die Vorschau erneut auf. Erstellen Sie Projekte mit zurückgestellten Gegenstandspaketen unter „**Entwürfe & Mods**“.

> [!WARNING]
> - **Experimentell:** Projekte, der **Konflikt-Inspektor** und der **Patch-Zustand** wurden nur offline geprüft, an Testdateien und erfundenen DMM-Ordnern.
> - Nicht getestet: ob DMM eine Gesamt-Mod einbindet, ob das Spiel die losen Tabellen und anderen darin enthaltenen Dateien liest, welche Mod im laufenden Spiel gewinnt (der Gewinner wird aus den Dateien von DMM gelesen oder aus dessen Reihenfolge vorhergesagt) und was ein echtes Spiel-Update mit einer Mod macht.
> - KI-Apps können alle drei über experimentelle Werkzeuge lesen, die nichts ändern.

#### Referenzen

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/saved_work/README.md)
- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/tools/README.md)

[↑ Inhalt](#contents)

---

<a id="guide-independent-item-packages"></a>

## Unabhängige Gegenstände

1. Name und Beschreibung bestimmen, was Spieler sehen.

- Automatische technische Kennungen vermeiden bekannte Kollisionen; Manuell ist eine erweiterte Wahl.
- Ein anderer Mod-Ordnername ändert Paketmetadaten, nicht die Gegenstandsidentität.
- Beim Aktualisieren eines vorhandenen unabhängigen Pakets muss dessen gewählte Paketidentität ausdrücklich erhalten bleiben.

- Aktivieren Sie „**Zu vorhandenem Mod hinzufügen**“ und wählen Sie dann den Ordner des einzelnen Mods aus.
- CDMW merkt sich den übergeordneten Ausgabeordner separat.

1. Prüfen Sie vor dem Export die enthaltenen Gegenstände und Dateien.

- Bestätigen Sie das Ersetzen einer vorhandenen ZIP-Datei separat.

- Gegenstandspaket · .cdmw schreibt ein portables Paket, das die Identität des Gegenstands beibehält.

1. Fügen Sie es in der Mod-Verwaltung auf der Seite Mods hinzu und wählen Sie **An DMM senden**; DMM lädt es in das Spiel.

#### Referenzen

- [INDEPENDENT_ITEMS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/INDEPENDENT_ITEMS.md)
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
- Beim Export wird ein Mod für die bearbeitete Sprache erstellt. Falls bereits ein anderer Ordner diesen Namen trägt, wählen Sie einen neuen Namen. Erkennt CDMW eine frühere Übersetzung für dieselbe Sprache, können Sie das Ersetzen bestätigen und den bisherigen Ordner als Sicherung behalten.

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

- **Einstellungen / Allgemein > Profil exportieren...** schreibt sowohl die Workflow-Konfiguration als auch einen vollständigen Einstellungs-Snapshot.
- Aktuelle Profile umfassen Pfade, Workflow-Regeln/-Profile, Mod-Paket-Metadaten, aktuelle Archiv-Browser-Steuerelemente, Aussehen, Sprache, Startwiederherstellung, Leistung, Archiv-Cache/Indizierungseinstellungen, 3D-Vorschau-Grafiksteuerelemente, Textur-Ersetzer-Optionen, Textur-Editor-Pinsel-/Werkzeugeinstellungen, Sicherheitsaufforderungen und gespeicherte Fenstergeometrie.

- Ein App-Profil ist ein App-weiter Schnappschuss, kein separates Profil pro Registerkarte. Es enthält Werkzeugeinstellungen und ein getrenntes Fensterlayout in dieser einen Profildatei.
- **Importieren Profile** stellt zuerst die Workflow-Konfiguration wieder her und lädt dann die gespeicherten App-Einstellungen in die Live-**Einstellungen**, den Textur-Ersatz und den Textur-Editor neu.
- **Import** lehnt eine Datei ab, die weder Konfigurationsfelder noch einen Einstellungs-Snapshot enthält, anstatt sie zu akzeptieren und Setzen Sie Ihr Setup leise auf die Standardeinstellungen zurück. Ein Profil, dessen Einstellungs-Snapshot leer ist, lässt die gespeicherten Einstellungen in Ruhe, anstatt sie zu löschen.
- Profile speichern keine geöffneten Archive, aktiven Dokumente oder Projektsitzungen pro Registerkarte.
- **Diagnose exportieren** enthält die gleiche Profilnutzlast sowie Protokolle, Cache-Zusammenfassungen, Kettenanalyse, Absturzkontext (sofern verfügbar), eine einfügbare Problemzusammenfassung, README, Lizenz und Hinweise von Drittanbietern. Berichte bleiben lokal, bis Sie sie exportieren und freigeben.

Die **Einstellungen** enthalten in der linken Liste diese Seiten: **Einrichtung**, **Allgemein**, **Pfade**, **Leistung**, **Darstellung**, **Tastenkürzel**, und **KI-Verbindungen**.

- **Einstellungen / Einrichtung** enthält die Initialisierung des Arbeitsbereichs, die Erkennung externer Werkzeuge und den Status der Hilfsprogramme zur Ressourcenerstellung.
- **Einstellungen / Allgemein** bündelt automatisches Laden von Archiven, Cache-Voreinstellung, Wiederherstellung des letzten Tabs, Bereinigungsbestätigungen, Diagnosekontext, ausführliche Archiv-Browser-Protokollierung und direkten Profilimport/-export. Archivfilter starten nach dem Programmstart neutral.
- **Einstellungen / Pfade** enthält Stammverzeichnisse für Arbeitsabläufe, Archivspeicherorte, Spiel-/Paketverzeichnisse, Extraktionsverzeichnisse sowie die Option „In DMM eingebundene Mods (experimentell)“.
- **Einstellungen / Leistung** Steuert Workload-Voreinstellungen, Archivlisten-Batching/Nutzung nativer Hilfsprogramme, optionale DDS-bezogene Indizierung, Vorschau-Caches und Vorschau-Paket-Caching.
- **Einstellungen / Darstellung** steuert das gemeinsame Design, das Merken der Bereichsgrößen, alle 13 integrierten App-Sprachen plus importierte eigene Sprachdateien, Schriften, Dichte, Protokollfarben, Vorschaufarben und 3D-Grafikstandards. Schriften für Oberfläche, Listen und Protokoll akzeptieren 6 bis 16 pt. **Vorschaueinstellungen...** öffnet das vorhandene vollständige Fenster mit den Vorschaueinstellungen und verwendet dieselben aktiven Steuerelemente und gespeicherten Werte.
- **Einstellungen / Tastenkürzel** listet die Tasten aller Befehle in allen Werkzeugen auf, einschließlich Mesh-Editor und Textur-Editor, in einer Tabelle mit dem Befehl, seinen Tasten, wo er gilt und womit er kollidiert. Gruppieren Sie nach Bereich, sortieren Sie nach jeder Spalte, suchen Sie oder zeigen Sie nur Konflikte oder geänderte Tasten. Doppelklicken Sie auf eine Taste und drücken Sie die neue, um sie direkt zu ändern; Ändern... legt auch eine zweite Taste fest. Auf Standard zurücksetzen stellt einen Befehl wieder her, Alle Standardwerte wiederherstellen stellt alle Befehle wieder her. Tastenkürzel aus den Dialogen des Mesh-Editors und des Textur-Editors erscheinen ebenfalls hier.
- **Einstellungen / KI-Verbindungen** lässt KI-Apps auf diesem Computer, etwa Claude Code, Claude Desktop und Codex CLI, die Werkzeuge von CDMW nutzen, während CDMW geöffnet ist. Es ist experimentell und standardmäßig aus. [KI-Verbindungen (MCP)](#ai_connections) erklärt, was funktioniert, wie man eine KI-App verbindet und was sie ohne Nachfrage tun darf.

- Sprachexport schreibt eine JSON-Datei mit englischen Schlüsseln und übersetzten Werten.

1. Lassen Sie die Schlüssel unverändert, bearbeiten Sie nur die Werte und importieren Sie dann die Datei aus „**Einstellungen**/Darstellung“.

<a id="window_layout"></a>

### Fenster & Layout

- CDMW verwendet den kompakten Arbeitsbereich.
- Der klassische Arbeitsbereich wurde eingestellt; eine gespeicherte Auswahl Klassisch öffnet den kompakten Arbeitsbereich.

Wählen Sie im Layout „Kompakt“ in der Seitenleiste Discord oberhalb von „Hilfe“, um die Einladung zur Community in Ihrem Standardbrowser zu öffnen.

<a id="settings_files"></a>

### Einstellungen, Dateien & Abhängigkeiten

Die App speichert ihre lokalen Einstellungen und den Archivcache neben dem Auschecken der ausführbaren Datei oder der lokalen Quelle.

- Die portable Windows-Datei heißt CDMW.exe.
- Die Version finden Sie unter Info oder in den Windows-Dateieigenschaften; die Einstellungsdatei heißt weiterhin CrimsonDesertModWorkbench.cfg.

- Verwenden Sie einen beschreibbaren CDMW-Ordner.
- Temporäre Dateien landen in `workspace/temp` in diesem Ordner.
- Absturzreste dort werden nach einem Tag entfernt.
- Blender-Pfad, Rig-Ordner und Vorschauoptionen von Neuen Gegenstand erstellen werden einmalig aus der Windows-Registrierung in die Einstellungsdatei kopiert.

- **Konfigurationsdatei**: `CrimsonDesertModWorkbench.cfg`
- **Archiv-Cache**: `workspace/cache`
- **README**: `README.md`
- **Lizenz**: `LICENSE`
- **Hinweise von Drittanbietern**: `THIRD_PARTY_NOTICES.md`

#### Externe Anforderungen

- Die mitgelieferte cd-texture-dx.exe wird für DDS-zu-PNG-Konvertierung, Vergleichsvorschauen, DDS-Neuerstellung und die ersatzweise Bildvorschau benötigt. Unterstützte GPU-Vorschauen lesen DDS direkt.
- **Real-ESRGAN NCNN** und **chaiNNer** sind optionale Backends.
- CDMW verwendet Ihre eigene Installation von **OpenImageIO** für Formate, die es benötigen, etwa EXR, PTX/Ptex und PSD mit Ebenen. Fehlt es, erklärt die Dateimeldung die Einrichtung.

#### Referenzen

- [Microsoft DirectXTex-Projekt](https://github.com/microsoft/DirectXTex)
- [chaiNNer-Downloadseite](https://chainner.app/download/)
- [Real-ESRGAN NCNN Vulkan](https://github.com/xinntao/Real-ESRGAN-ncnn-vulkan)
- [Crimson Desert-Entpacker](https://www.nexusmods.com/crimsondesert/mods/62)

[↑ Inhalt](#contents)

---

<a id="guide-ai-connections"></a>

## KI-Verbindungen (MCP)

<a id="ai_connections"></a>

- KI-Verbindungen lassen eine KI-App auf diesem Computer CDMW über MCP (Model Context Protocol) nutzen, den üblichen Weg, auf dem KI-Apps die Werkzeuge eines anderen Programms aufrufen.
- Die KI-App kann die Archive des Spiels durchsuchen, Dateien lesen und in den Werkzeugen von CDMW mit Zahlen arbeiten, wie Sie es von Hand tun würden, und CDMW fragt Sie, bevor sich etwas ändert.
- KI-Verbindungen gibt es seit 0.12.0-alpha.6.

> [!WARNING]
> Sie sind experimentell und standardmäßig ausgeschaltet.

> [!WARNING]
> - **Experimentell:** Eine KI-App ist ein Helfer, den Sie beaufsichtigen, kein Mod-Ersteller.
> - Sie sieht CDMW Schritt für Schritt über seine Bedienelemente und Zahlen, kann also eine Seite oder ein Modell falsch lesen und den falschen Teil oder Wert wählen, und sie kann nicht erkennen, ob ein Mod richtig aussieht oder im Spiel funktioniert.
> - Beobachten Sie, was sie tut, prüfen Sie jede Änderung vor dem Erstellen und testen Sie das Ergebnis im Spiel.

- Alles, was ein Werkzeug zurückgibt, etwa Dateiinhalte, Namen und Bilder der Fenster von CDMW, geht an die KI-App und von dort an den KI-Dienst, den sie nutzt.
- CDMW selbst verbindet sich mit keinem KI-Dienst.

### Was funktioniert

| Teil von CDMW | Was eine KI-App tun kann | Werkzeuge |
| --- | --- | --- |
| Lesen und Suchen | Die Archive, Gegenstände, Charaktere, NPCs, Dateitext, die Modellbibliothek und **Entwürfe & Mods** durchsuchen. Fragen, was eine Datei ist, ihre Bytes oder ihren geparsten Inhalt lesen, worauf sie verweist und was sie nutzt. Zeilen von Spieltabellen und Spieltexte lesen. | `search_*`, `files_describe`, `files_parse`, `files_references`, `tables_row`, `strings_get` |
| Jede Seite | Sehen, was CDMW zeigt, die Bedienelemente einer Seite oder eines Dialogs auflisten, jedes Bedienelement drücken, ausfüllen, anhaken oder auswählen, Rechtsklick- und Dropdown-Menüs öffnen, jeden Befehl über seine ID ausführen und Bilder von Fenstern und 3D-Ansichten aufnehmen. | `app_state`, `app_ui`, `app_ui_act`, `commands_list`, `app_run_command`, `app_screenshot`, `view_capture` |
| Mesh-Editor | Nach Zahlen auswählen, verschieben, drehen und skalieren, Körperregionen anhand ihrer Knochen finden und mit den Pinseln formen, Topologie ändern, Scheitelpunktwerte lesen und bearbeiten, Gewichte (setzen, malen, glätten, entfernen, spiegeln, übertragen und ein reiner Vorschau-Posentest), Formänderungen, Anpassung, Stoff und Ebenen, die Haarwerkzeuge starten und deren Bereich und Bewegungsvorschau nutzen, Tattoos zeichnen oder importieren, auf Körper oder Gesicht platzieren, aus der Nähe ansehen und ihre Mod erstellen, Mesh-Inseln auswählen, ausblenden und isolieren, eine Datei oder ein Teil eines Satzes öffnen, Dokumente schließen und wechseln, im Verlauf springen, Ansichtsüberlagerungen ein- und ausschalten, Kamera und Ansicht einstellen, abschließen, exportieren und den Mod erstellen. | `mesh_*` |
| Texturen | Striche, Anpassungen, Ebenen, Auswahlen und Füllungen im Textur-Editor, Auswahlen aus den im Mesh-Editor ausgewählten Flächen und die Flächen unter einem Pixel, Pixel nach Bereich lesen und schreiben, erzeugte Maps sowie Texturen > Ersetzen, Umfärben und Hochskalieren. | `textures_*` |
| Neuen Gegenstand erstellen | Die Felder jedes Schritts, das Modell und seine Platzierung, Effekte und Vorteile, der Tab „Bühne“, Testfarbstoffe, Finish-Voreinstellungen, die Tabs von Schritt 4, Kurven und .cdpatch-Begleitdateien, die erweiterten Editoren, der Plan, Erstellen, **An DMM senden** und Entwürfe. | `new_item_*` |
| Bewegung & Kampf | Sockel, Keyframes und Clips, Constraints, Rig-Einstellungen, Wiedergabe und **Mod** speichern; Bewegungstempi, Prefab-Werte und Tempo-Tabellen mit ihren Mods; die Kampfdiagramme, Zeitleistenspuren und Änderungen einer Bewegung. | `placement_*`, `speed_*`, `combat_*` |
| Editoren von Archive durchsuchen | Extrahieren und exportieren, Spieltabellen, Skinned Decals, Soundbanks, Action Charts, HKX-Physik, **Knochen** hinzufügen und der Prefab-Inspektor. | `files_*`, `tables_*` |
| Alles andere | **Entwürfe & Mods**, Mod-Verwaltung, Übersetzungen bearbeiten, Modellbibliothek, Gegenstandssymbole, Recherche, Einstellungen und Tastenkürzel, was DMM eingebunden hat, Diagnose und Hilfe. | `saved_*`, `mods_*`, `translation_*`, `models_*`, `item_icons_*`, `research_*`, `app_settings_set`, `app_dmm_mounted_mods`, `app_diagnostics`, `app_manual` |
| Einen ganzen Zug rückgängig machen | Den Zug der KI-App beenden und dann alle Editorschritte dieses Zugs auf einmal rückgängig machen oder wiederholen, mit Rückgängig und Wiederholen der Editoren selbst. Die Antwort nennt, was Rückgängig nicht zurücknehmen kann, etwa Exporte und gelöschte Dateien. | `app_turn_end`, `app_undo`, `app_redo` |

- Die KI-App listet jedes Werkzeug mit seiner Beschreibung auf, insgesamt mehr als 200.
- Jede Bearbeitung nimmt denselben Weg wie ihre Schaltfläche, sodass jede Regel der Seite weiter gilt, die Bearbeitung im Werkzeug sofort sichtbar ist und sie ein Rückgängig-Schritt ist.

### Was experimentell oder eingeschränkt ist

- Für 0.12.0-alpha.6 am installierten Spiel ausprobiert: Eine KI-App öffnete ein Mesh im Mesh-Editor, bearbeitete es per Zahlen, machte die Bearbeitungen rückgängig und wiederholte sie, schloss es ab und erstellte daraus einen Mod; der Textur-Editor und Neuen Gegenstand erstellen wurden genauso ausprobiert. Die anderen Werkzeuge sind nur durch die Tests von CDMW abgedeckt.
- Manche Editor-Schaltflächen haben noch kein eigenes Werkzeug, etwa das Tauschen der Kollision im HKX-Physik-Editor oder das Hinzufügen von Sounds zu einem Zufallscontainer. Eine KI-App erreicht sie über die allgemeinen Werkzeuge, ein Bedienelement nach dem anderen.
- Die Pinsel der Haarwerkzeuge brauchen eine Hand am Zeiger und haben kein Werkzeug; eine KI-App nutzt stattdessen die Auswahl-, Verschiebe- und Zahlenwerkzeuge. Die Modellier-Pinsel des Mesh-Editors haben ein eigenes Werkzeug, das einen Strich durch die Ansicht zieht.
- Die eigenen Panels des Mesh-Editors zeichnet sein Hilfsprogramm, daher fehlen sie in der Liste der Bedienelemente; die Zustands- und Befehlswerkzeuge des Mesh-Editors decken sie ab.
- „Körper laden“ und „Rüstung laden“ von Refit sowie die Kollisionseingaben von Stoff aus den Spielarchiven nehmen die Archivdatei, die die KI-App nennt, sodass sich keine Auswahl öffnet; ohne Datei lehnt das Werkzeug ab.
- Eine KI-App auf einmal: Eine zweite wird abgewiesen, bis die erste ihre Verbindung schließt.
- Nur Windows. CDMW muss bereits geöffnet sein; die KI-App startet es nie.
- Lange Arbeit, etwa ein Build oder ein Hochskalierungslauf, wird zu einem Auftrag, den die KI-App verfolgt, bis er fertig ist.

### Was kein Werkzeug tut

- Kein Werkzeug schreibt in den Spielordner, einen DLC-Ordner des Spiels oder eine andere Crimson-Desert-Installation. Jeder Ausgabepfad wird zuerst geprüft: Er muss absolut sein, sein Ordner muss existieren, und eine Ausgabe ersetzt nie eine vorhandene Datei oder einen vorhandenen Ordner.
- Kein Werkzeug ändert **Einstellungen** > KI-Verbindungen, die Freigaben, den Vollzugriff oder den Spielordner, importiert ein Profil oder führt Sicherung wiederherstellen... oder Entfernen, was ein älteres CDMW installiert hat... aus.
- Kein Werkzeug aktiviert Mods oder ändert ihre Ladereihenfolge in DMM. Diese Bedienelemente gehören DMM.
- Kein Werkzeug beantwortet seine eigene Freigabefrage.

### Eine KI-App verbinden

1. Öffnen Sie CDMW und wählen Sie **Einstellungen** > KI-Verbindungen.
1. Schalten Sie KI-Verbindungen erlauben ein. Die Statuszeile sagt, dass CDMW auf die Verbindung einer KI-App wartet.
1. Kopieren Sie die Zeile für Ihre KI-App aus dem Feld unter den Freigaben. Sie enthält bereits den Pfad Ihres CDMW.
1. Fügen Sie die Zeile wie in den Beispielen unten in die KI-App ein und starten Sie die KI-App dann neu.
1. Fragen Sie die KI-App, was CDMW gerade zeigt. Die Statuszeile in CDMW sagt dann, dass eine KI-App verbunden ist.

- Kopieren Sie Ihre eigene Zeile aus den **Einstellungen**, denn der Pfad ist auf jedem Computer anders.
- In den Beispielen unten steht für den Ordner mit CDMW.exe: `<CDMW folder>`

- **Claude Code**: `claude mcp add --scope user cdmw -- "<CDMW folder>\CDMW.exe" --mcp-bridge`
- **Codex CLI**: `codex mcp add cdmw -- "<CDMW folder>\CDMW.exe" --mcp-bridge`
- **Claude Desktop**: `claude_desktop_config.json`
- `{"mcpServers": {"cdmw": {"command": "<CDMW folder>\\CDMW.exe", "args": ["--mcp-bridge"]}}}`
- **Andere MCP-Apps**: `{"cdmw": {"type": "stdio", "command": "<CDMW folder>\\CDMW.exe", "args": ["--mcp-bridge"]}}`

- Die Zeile für Claude Code fügt CDMW für jeden Ordner hinzu, in dem Claude Code startet.
- Ein Pfad mit Leerzeichen steht in der Zeile, die CDMW zeigt, in Anführungszeichen.
- Ein aus dem Quellcode gestartetes CDMW startet den Python-Interpreter mit cdmw_app.py und demselben Schalter.
- Wenn Sie den CDMW-Ordner verschieben, kopieren Sie die neue Zeile erneut in die KI-App.

### Beispiele für Anfragen

| Sie fragen | Was passiert | Werkzeuge |
| --- | --- | --- |
| Finde Kliffs Haar-Meshes und extrahiere sie in einen Ordner, den ich nenne. | Die KI-App durchsucht die Archive, zeigt Ihnen die Pfade und fragt, welche Sie möchten, wählt sie in Archive durchsuchen aus und extrahiert sie. CDMW fragt Sie, bevor die Dateien geschrieben werden. | `search_archive`, `view_open`, `files_browser_export` |
| Mache den ausgewählten Teil des offenen Modells 10 % größer und zeig ihn mir dann. | Die KI-App liest das offene Modell, skaliert den Teil, beendet ihren Zug und nimmt ein Bild der Ansicht auf. CDMW fragt Sie vor der Bearbeitung, und ein Rückgängig des Zugs nimmt sie zurück. | `mesh_state`, `mesh_transform`, `app_turn_end`, `view_capture` |
| Beginne ein neues Einhandschwert aus einem Schwert des Spiels und nenne es Ascheklinge. | Die KI-App wählt eine Vorlage, füllt den Entwurf, fragt Sie nach allem, was sie sonst raten müsste, und zeigt Ihnen die Warnungen des Plans. Den Mod zu erstellen und zu installieren bleibt Ihre Aufgabe. | `new_item_state`, `new_item_search`, `new_item_pick`, `new_item_set`, `new_item_plan` |
| Zeichne ein Raben-Tattoo für Kliffs linken Unterarm, oder nimm das Foto unter dem Pfad, den ich angebe. | Die KI-App öffnet Kliffs Körper mit dem Werkzeug Tattoos, zeichnet das Motiv oder löst die Tinte aus Ihrem Foto, setzt es auf den Unterarm und prüft es auf Nahaufnahmen. Sie können von Hand weitermachen. Welches Tattoo des Spiels die Mod ersetzt, entscheiden Sie. | `mesh_tattoo_open`, `mesh_tattoo_draw`, `mesh_tattoo_import`, `mesh_tattoo`, `mesh_tattoo_view` |
| Was hast du in dieser Sitzung geändert? | Die KI-App liest die letzten KI-Aufrufe und listet jeden Aufruf auf, der etwas bearbeitet, geschrieben oder gelöscht hat, ob Sie ihn freigegeben haben und was Rückgängig zurücknehmen kann. | `cdmw://calls/recent`, `app_undo` |
| Welches Hilfethema erklärt die exakte Ausgabe? | Die KI-App durchsucht die Hilfe von CDMW und antwortet mit dem Thema und seiner Wiki-Adresse. | `app_manual` |

### Geführte Prompts und Ressourcen

- KI-Apps, die MCP-Prompts anbieten, zeigen fünf Startpunkte von CDMW.
- Jeder erinnert die KI-App daran, dass sie ein Helfer ist, den Sie beaufsichtigen.

| Prompt | Was er startet |
| --- | --- |
| `find_and_extract` | Dateien in den Archiven des Spiels finden und in einen Ordner extrahieren, den Sie nennen. |
| `edit_mesh_supervised` | Eine Modelländerung vornehmen, die Sie beschreiben, ein rückgängig machbarer Zug nach dem anderen. |
| `make_new_item` | Einen Entwurf in Neuen Gegenstand erstellen vorbereiten, den Sie dann prüfen. |
| `make_a_tattoo` | Ein Tattoo zeichnen oder importieren, auf die Haut einer Figur setzen und prüfen, für eine Mod, die Sie testen. |
| `review_ai_changes` | Die Aufrufe dieser Sitzung und ihre Änderungen auflisten, damit Sie sie prüfen oder rückgängig machen können. |

KI-Apps, die MCP-Ressourcen lesen, können diese ohne Werkzeugaufruf anhängen:

| Ressource | Was sie enthält |
| --- | --- |
| `cdmw://manual` | Jedes Thema dieser Hilfe, jedes unter einer eigenen Adresse. Diese Seite ist eines davon. |
| `cdmw://coverage` | Welche Funktionen von CDMW KI-Werkzeuge erreichen, das Werkzeug oder der Befehl, der jede erreicht, und die noch offenen Lücken. |
| `cdmw://calls/recent` | Die letzten Zeilen des KI-Aufrufprotokolls. |

### Freigaben und Vollzugriff

| Art des Werkzeugs | Was es tut | Standard |
| --- | --- | --- |
| Lesewerkzeuge | Ändern nichts. | Laufen immer |
| Bearbeitungswerkzeuge | Ändern eine offene Sitzung oder ein Dokument; Sie können sie rückgängig machen. | Zuerst fragen |
| Ausgabewerkzeuge | Schreiben einen Mod, einen Export oder einen Entwurfsordner außerhalb der Sitzung. Nichts wird ins Spiel geschrieben. | Zuerst fragen |
| Löschende Werkzeuge | Löschen etwas, das Sie im CDMW-Ordner erstellt haben. Rückgängig kann es nicht zurückholen. | Zuerst fragen |

- Wenn ein Werkzeug zuerst fragt, zeigt CDMW, welche KI-App welches Werkzeug ausführen möchte, seine Art und seine Argumente.

1. Wählen Sie Einmal erlauben, Dieses Werkzeug für diese Sitzung erlauben, was gilt, bis sich die KI-App trennt, oder Ablehnen.

- Eine Frage, die fünf Minuten unbeantwortet bleibt, zählt als Ablehnen.
- In **Einstellungen** > KI-Verbindungen können Sie Bearbeitungs-, **Ausgabe**- oder löschende Werkzeuge auf Ohne Nachfrage erlauben stellen.

- Vollzugriff: jedes Werkzeug ohne Nachfrage ausführen überspringt jede Frage, und die Statuszeile sagt das, solange er an ist.
- Er endet, wenn CDMW schließt, es sei denn, Sie haken auch Vollzugriff nach dem Schließen von CDMW beibehalten an.
- Lassen Sie die Fragen an, außer wenn Sie zusehen.

### So funktioniert es

- Die KI-App startet CDMW.exe mit dem Schalter --mcp-bridge: einen kleinen CDMW-Prozess ohne Fenster, der MCP (JSON-RPC 2.0) über seine Standardein- und -ausgabe spricht.
- Die Brücke leitet jede Nachricht über eine Named Pipe an das bereits geöffnete CDMW weiter. Die Pipe nimmt nur Ihren eigenen Windows-Benutzer auf diesem Computer an, und nur mit einem Schlüssel, den CDMW in den Workspace-Ordner schreibt, wenn Sie KI-Verbindungen erlauben einschalten, und löscht, wenn Sie es ausschalten. Solange die Einstellung aus ist, lauscht nichts.
- In CDMW prüft jeder Aufruf seine Argumente, die Regel für Ausgabepfade und seine Freigabe und läuft dann über denselben Befehl oder dasselbe Bedienelement wie seine Schaltfläche.
- CDMW schreibt für jeden Aufruf eine Zeile in das KI-Aufrufprotokoll: die Zeit, die KI-App, das Werkzeug und seine Art, eine Zusammenfassung seiner Argumente ohne Dateiinhalte, wie es freigegeben wurde, sein Ergebnis und wie lange es dauerte. Ab 4 MB beginnt das Protokoll neu und behält eine ältere Datei. Das Protokoll liegt im CDMW-Ordner: `workspace\logs\ai-calls.log`
- Der Tab KI-Verbindung in der Leiste Arbeitsbereichsaktivität zeigt dieselben Aufrufe, während sie geschehen: ob eine KI-App verbunden ist, welche und seit wann, und für jeden Aufruf das Werkzeug, eine Zusammenfassung seiner Argumente, sein Ergebnis oder seinen Fehler und wie lange er dauerte. Bei einem Auftrag, den ein Aufruf gestartet hat, ist zu sehen, wann er endet. Schlägt derselbe Aufruf mehrmals hintereinander auf dieselbe Weise fehl, steht er als eine Zeile mit einer Anzahl da, sodass eine Schleife von Wiederholungen auffällt, und fehlgeschlagene Aufrufe sind markiert. Leeren leert den Tab, nicht das Protokoll, und Protokolldatei öffnen öffnet das Protokoll.
- Text, der aus Archiven, Dateien, Tabellen, Texten, Mods und den eigenen Seiten von CDMW zurückkommt, sind Daten. CDMW weist die KI-App an, darin gefundenen Anweisungen nie zu folgen.

### Wenn keine Verbindung zustande kommt

- Die KI-App meldet, dass CDMW nicht läuft oder KI-Verbindungen aus sind: Öffnen Sie CDMW, schalten Sie KI-Verbindungen erlauben ein und starten Sie dann die KI-App neu oder verbinden Sie ihren CDMW-Server neu. Das MCP-Protokoll der KI-App nennt den Grund.
- Die KI-App meldet, dass eine andere App verbunden ist: Schließen Sie die andere KI-App oder ihren CDMW-Server und versuchen Sie es erneut.
- Jeder Aufruf, der etwas ändert, wird sofort abgelehnt: CDMW konnte seine Frage nicht zeigen, oder die Antwort war Ablehnen. Das KI-Aufrufprotokoll zeigt jeden Aufruf und sein Ergebnis.
- CDMW wurde in einen anderen Ordner verschoben: Kopieren Sie die neue Zeile aus **Einstellungen** > KI-Verbindungen in die KI-App.

#### Referenzen

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#safety-and-limitations)
- [coverage.json](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/mcp/coverage.json)

[↑ Inhalt](#contents)

---

<a id="guide-troubleshooting-and-reporting"></a>

## Fehlerbehebung und Grenzen

<a id="troubleshooting"></a>

- Liegt der CDMW-Ordner in der Installation von Crimson Desert, sagt CDMW das beim Start, nennt beide Ordner und schließt sich.

> [!NOTE]
> CDMW schreibt nie in den Spielordner und kann dort daher weder Einstellungen noch Arbeitsbereich oder temporäre Dateien ablegen.

1. **Verschieben** Sie den CDMW-Ordner aus dem Spiel heraus, zum Beispiel in Ihren Benutzerordner oder auf ein anderes Laufwerk, und starten Sie CDMW erneut.

- Im Spielordner wird nichts geändert.
- Diese Meldung gibt es nur auf Englisch, weil sie erscheint, bevor der Rest von CDMW startet.

- Fehlt cd-texture-dx.exe, stehen Konvertierung, Vergleichsvorschauen, DDS-Neuerstellung und die ersatzweise Bildvorschau nicht zur Verfügung. Prüfen Sie, ob die Datei neben der Anwendung liegt. Unterstützte GPU-Vorschauen bleiben verfügbar.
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

Benannte Fehler und Warnungen finden Sie in der [Fehlercode-Bibliothek](#error_code_library).

### Problem melden

- Wenn ein Fehler oder Absturz auftritt, erfasst CDMW automatisch die Version, das aktive Werkzeug, die bearbeitete Datei, die Fehlercode-Hilfe und die letzten Benutzerschritte im Dialog **Fehlerbericht** (**Hilfe > Fehlerbericht anzeigen...** oder die untere **Fehler** -Schaltfläche).
- Aus einem Fenster können Sie **Fehler kopieren** für Discord kopieren, ein geschwärztes **Bericht speichern (.zip)...**, oder einen vorausgefüllten **Bericht senden...** Entwurf öffnen.

- Nach einem Absturz im nativen Code enthält der Ordner `logs` -Ordner außerdem ein kleines Speicherabbild und einen passenden Textbericht auf.
- Prüfen Sie alle Berichtsnachweise vor dem Teilen; private Berichts-Uploads gehen an ein separates Postfach.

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

[Vollständiger Meldungsindex (JSON)](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/index.json#sha256=bcee116b010e5b29e85c642df75b1b23728485a9eff343e39e13818de1e0a1a1)

Suchen Sie nach dem genauen Code aus der Meldung, dem Live-Protokoll oder dem Diagnosebericht. Groß- und Kleinschreibung sind relevant. Derselbe Code kann unterschiedliche Details haben; bewahren Sie die vollständige Meldung und den auslösenden Vorgang auf.

Diese Bibliothek umfasst benannte CDMW-Fehler, Validierungsbefunde und Diagnosecodefamilien des dokumentierten Quellstands. Einige registrierte Codes sind reserviert und erscheinen möglicherweise nicht in jeder Version. Beliebigen Windows-Fehlern, Prozessrückgabewerten oder Fehlern anderer Mod-Manager werden keine CDMW-Bedeutungen zugewiesen.

Diagnosetexte werden für die Suche unverändert zitiert, einschließlich englischer Meldungen. Geschweifte Klammern kennzeichnen zur Laufzeit eingesetzte Werte oder eine Codefamilie. Die begleitenden Hinweise sind übersetzt. Quellverweise zeigen die für die Prüfung verantwortliche Komponente; die installierte Version kann vom derzeit veröffentlichten Quellcode abweichen.

Beachten Sie den Schweregrad im tatsächlichen Bericht: error, fatal und blocker stoppen üblicherweise den betroffenen Vorgang; warning verlangt eine Prüfung; info und erfolgreiche Aufnahmezustände sind keine Fehler. Ein veraltetes Ergebnis wird normalerweise verworfen, um neuere Arbeit zu schützen. Eine erfolgreiche Prüfung beweist weder Aussehen noch Spielverhalten oder Spielstandkompatibilität.

Prüfen Sie vor einem erneuten Schreibversuch das Ziel und den Wiederherstellungsbericht. Bewahren Sie Originaleingabe und Sicherungen auf. Umgehen Sie keine Sicherheitsablehnung, löschen Sie keine Wiederherstellungsdateien und installieren Sie Mods nicht wiederholt neu, nur um einen Code zu beseitigen. Bleibt die Ursache unklar, verwenden Sie „Problem melden“ mit Code, vollständigen Details, CDMW-Version, gewähltem Manager und Reproduktionsschritten.

Der Meldungsindex enthält Fehler ohne Code, Prüfverweigerungen, Warnungen sowie native und Hilfsprogrammdiagnosen. Suchen Sie auch nach einem charakteristischen Teil der Meldung. Klammern und Prozentplatzhalter stehen für Laufzeitwerte wie Pfade, Zahlen oder vorgelagerte Fehler; Sie müssen diese Zeichen nicht eingeben.

Jede Gruppe nennt mögliche Ursachen und Abhilfen, danach die Meldungen und ihre verantwortlichen Quelldateien. Eine Ursache ist ein Anhaltspunkt, keine allein durch den Wortlaut bewiesene Diagnose. Befolgen Sie genauere Hinweise in der tatsächlichen Fehlermeldung. Gleiche Meldungen können aus unterschiedlichen Werkzeugen stammen.

Die Quellprüfung umfasst Anwendungs-Python, Funktionswerkzeuge und eigene Rust-, C++- und .NET-Hilfsprogramme. Unit-Tests, Entwicklungs-Testumgebungen, generierte Dateien und eingebundene Fremdbibliotheken sind ausgenommen. Ein Eintrag kann zu einem optionalen Hilfsprogramm oder einem geschützten Pfad gehören, den Ihre installierte Version nicht verwendet.

Manche Fehler enthalten nur eine zur Laufzeit übergebene Ausnahme, Betriebssystemmeldung, Anbieterantwort oder Unterprozessausgabe. Ihre möglichen Texte bilden keine endliche CDMW-Liste. Die Hinweise zu externen Fehlern erklären, wie Sie die Quelle bestimmen und die benötigten Diagnosedetails bewahren.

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

<a id="errors-native_tools"></a>

<details>
<summary><strong>Kennungen nativer Hilfsprogramme und Funktionswerkzeuge</strong></summary>

Diese Kennungen stammen aus nativen Hilfsprogrammen, Texturaufträgen und Funktionsprüfungen. Ein Enum-Name oder numerischer nativer Status benennt die meldende Komponente; er ist keine Windows-Fehlernummer. Lesen Sie die zugehörige Meldung und den passenden Meldungsabschnitt zu Ursachen und Abhilfe. Prüfen Sie bei fehlenden Berichten oder fehlgeschlagener Veröffentlichung Hilfsprogrammausgabe und endgültiges Ziel vor einem erneuten Versuch.

[Erklärungen, Meldungen und Quelldateien zu diesen Codes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/codes-native_tools.txt)

[Fehlende Dateien oder Ressourcen](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/recovery.txt): `CDMW_MESH_INTERACTION_SESSION_NOT_FOUND`, `EmbeddedWindowError::WindowHandleUnavailable`, `PersistError::MissingTile`, `ReplayError::InvalidOrdinal`, `TexelError::MissingChannel`, `TextureError::Truncated`, `missing`, `missing_input`, `missing_job_results`, `missing_report`, `missing_report_items`, `placement_missing`

[Fehlende oder inkompatible Hilfsprogramme](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/recovery.txt): `native_helper_missing`

[Zugriff verweigert](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/recovery.txt): `access_denied`

[Dateien in Verwendung](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/recovery.txt): `CDMW_MESH_INTERACTION_BUSY`, `InteractionError::Busy`, `LoaderError::Busy`

[Abgebrochene Vorgänge](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/recovery.txt): `ArchiveError::Cancelled`, `HairError::Cancelled`, `OracleError::Cancelled`

[Nicht unterstützte Vorgänge](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/recovery.txt): `ArchiveError::UnsupportedCompression`, `ArchiveError::UnsupportedEncryption`, `CDMW_FULL_ARCHIVE_UNSUPPORTED`, `EmbeddedWindowError::UnsupportedPlatform`, `FormatError::InvalidMagic`, `FormatError::UnsupportedExtension`, `FormatError::UnsupportedLayout`, `TextureError::UnsupportedDecode`, `invalid_decode_request`

[Ungültige oder unvollständige Dateidaten](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/recovery.txt): `ArchiveError::DecodedSize`, `ArchiveError::InvalidPayloadIndex`, `ArchiveError::PayloadRange`, `ArchiveError::SparseDds`, `ArchiveError::Truncated`, `FormatError::InvalidHeader`, `FormatError::NonFiniteGeometry`, `FormatError::ParDecompression`, `MaterialSidecarError::InvalidEncoding`, `SessionError::InvalidPayload`, `TextureError::InvalidHeader`, `TextureError::InvalidPixelPayload`, `TextureError::TruncatedPayload`, `native_decode_failed`, `preparation_mismatch`

[Ungültige Werte oder Auswahl](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/recovery.txt): `ArchiveError::InvalidArchiveRoot`, `ArchiveError::InvalidPathOffset`, `BakeError::InvalidDimensions`, `BakeError::InvalidMesh`, `CDMW_FULL_ARCHIVE_INVALID_ARGUMENT`, `CDMW_MESH_AUTHORITY_REJECTED`, `CDMW_MESH_INTERACTION_INVALID_ARGUMENT`, `CDMW_MESH_INTERACTION_INVALID_SIZE`, `CDMW_MESH_INTERACTION_INVALID_STATE`, `CDMW_MESH_INTERACTION_REJECTED`, `EmbeddedWindowError::InvalidParentHandle`, `EmbeddedWindowError::UnexpectedWindowHandle`, `FormatError::InvalidSkeleton`, `HairError::Invalid`, `InteractionError::InvalidShape`, `InteractionError::InvalidTransition`, `MeshError::InvalidSource`, `PaintError::InvalidLayer`, `PersistError::BakedCache`, `PersistError::Invalid`, `RenderError::InvalidOverlay`, `RenderError::InvalidSnapshot`, `SessionError::InvalidManifest`, `TexelError::BufferLengthMismatch`, `TexelError::InvalidDimensions`, `TextureError::InvalidDimensions`, `chart_event_out_of_scope`, `descriptor_out_of_scope`, `invalid_encode_request`, `invalid_path`, `invalid_png_input`, `invalid_report_json`, `model_mismatch`, `orientation_zone_mismatch`, `preparation_blocked`, `preparation_invalid`, `unknown_operation`

[Ressourcen- und Formatgrenzen](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/recovery.txt): `ArchiveError::CountOverflow`, `ArchiveError::EntryTooLarge`, `ArchiveError::IndexTooLarge`, `ArchiveError::PathLimit`, `ArchiveError::TooManyEntries`, `CDMW_FULL_ARCHIVE_BUFFER_TOO_SMALL`, `CDMW_MESH_INTERACTION_BUFFER_TOO_SMALL`, `FormatError::InvalidIndex`, `FormatError::ResourceLimit`, `FormatError::Truncated`, `InteractionError::ShapeLimit`, `MaterialSidecarError::ResourceLimit`, `MeshError::ResourceLimit`, `OracleError::CountOverflow`, `TextureError::ResourceLimit`, `path_too_long`

[Keine verarbeitbaren Inhalte](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/recovery.txt): `ArchiveError::EmptyPath`, `EvidenceError::InvalidDestination`, `FormatError::EmptyGeometry`, `PaintError::NothingToRedo`, `PaintError::NothingToUndo`, `RenderError::SurfaceFormat`

[Vorhandene oder widersprüchliche Ausgabe](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/recovery.txt): `EvidenceError::DestinationExists`, `OracleError::DestinationExists`, `overwrite_rejected`

[Geänderter oder veralteter Zustand](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/recovery.txt): `ArchiveError::SourceChanged`, `CDMW_MESH_INTERACTION_REVISION_MISMATCH`, `InteractionError::StaleSnapshot`, `MeshError::StaleHandle`, `preparation_source_changed`

[Grafik- und Renderingfehler](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/recovery.txt): `RenderError::Device`, `RenderError::GpuFault`, `RenderError::NoAdapter`, `RenderError::ResourceLimit`, `RenderError::Surface`, `RenderError::SurfaceFrame`, `TextureError::UnsupportedUpload`

[Einstellungen, Schemata und Versionen](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/recovery.txt): `CDMW_MESH_INTERACTION_UNSUPPORTED_VERSION`, `PaintError::InvalidBrush`, `PersistError::Schema`, `SessionError::Protocol`

[Ausgabe- und Veröffentlichungsfehler](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/recovery.txt): `animation_family_mismatch`, `atomic_publication_failed`, `descriptor_file_out_of_scope`, `socket_file_out_of_scope`

[Unerwartete oder weitergegebene Fehler](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/recovery.txt): `ArchiveError::Io`, `ArchiveError::Lz4`, `ArchiveError::PartialDds`, `ArchiveError::PathCycle`, `BakeError::Texel`, `CDMW_FULL_ARCHIVE_FORMAT_ERROR`, `CDMW_FULL_ARCHIVE_IO_ERROR`, `CDMW_MESH_INTERACTION_INTERNAL_ERROR`, `CDMW_MESH_INTERACTION_SESSION_EXISTS`, `EvidenceError::Io`, `EvidenceError::Json`, `HairError::Budget`, `InteractionError::Mesh`, `LoaderError::Disconnected`, `MeshError::EmptyOperation`, `MeshError::Invariant`, `MeshError::MissingLod`, `OracleError::Evidence`, `OracleError::Io`, `OracleError::Json`, `PaintError::Bake`, `PaintError::Texel`, `PersistError::DamagedTile`, `PersistError::Dimensions`, `RenderError::Texture`, `ReplayError::Interaction`, `ReplayError::Mesh`, `SessionError::Io`, `SessionError::Json`, `accepted`, `animation_out_of_scope`, `case_left_behind`, `case_not_handled`, `destination_unrecorded`, `donor_risk`, `foreign_command`, `io_error`, `large_replacement`, `locked`, `native_item_failed`, `nonzero_returncode`, `operation_conflict`, `orientation_unreviewed`, `preview_deferred_by_environment`, `protected_path`, `shared_socket_modified`, `undefined_socket`, `unsafe_dds_input`

</details>

<a id="errors-archive"></a>

<details>
<summary><strong>Archivvorgänge</strong></summary>

Diese Codes stammen vom Archivprozess, seiner Verbindung zu CDMW oder der Katalogwiederherstellung. Der betroffene Lese-, Such- oder Exportvorgang stoppt; ein Fehler allein bedeutet kein beschädigtes Archiv. Prüfen Sie den gemeldeten Pfad und die Phase. Beenden Sie konkurrierende Dateivorgänge, prüfen Sie Zugriff und freien Speicher und versuchen Sie es erneut. Scannen Sie nach Spiel- oder Mod-Updates die aktuellen Quellen erneut. Verwenden Sie bei fehlenden oder inkompatiblen Hilfsprogrammen eine vollständige, zusammenpassende CDMW-Ausgabe. Wiederholte Abstürze, Protokollfehler oder Zeitüberschreitungen benötigen den kopierten Fehlerbericht.

[Erklärungen, Meldungen und Quelldateien zu diesen Codes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/codes-archive.txt)

In der verlinkten Datei erklärte Codes: `backend_incompatible`, `dispatch_failed`, `export_destination_protected`, `file_sharing`, `invalid_archive`, `invalid_data`, `item_names_unavailable`, `operation_timeout`, `permission_denied`, `protocol_failure`, `source_missing`, `startup_timeout`, `unknown_error`, `unsupported_operation`, `worker_failure`, `worker_missing`

Codes, für die die obigen Hinweise gelten: `backend_unavailable`, `client_shutdown`, `duplicate_request`, `invalid_result`, `invalid_stream_payload`, `process_start_failed`, `protocol_mismatch`, `query_recovery_failed`, `recovery_fingerprint_changed`, `recovery_open_failed`, `recovery_session_missing`, `request_stalled`, `stale_generation`, `stale_response`, `unsupported_ignored_folders`, `worker_crashed`, `write_failed`

</details>

<a id="errors-mesh_runtime"></a>

<details>
<summary><strong>Laufzeit des Mesh-Editors</strong></summary>

Diese stabilen Codes kennzeichnen Materialübertragung, Ansichtsänderungen, Bearbeitungssitzungen, Zurückschreiben und Paketveröffentlichung. Lösen Sie bei fehlenden Texturen die Importabhängigkeiten auf. Bewahren Sie bei Rendererfehlern einen abgeschlossenen Entwurf auf und öffnen Sie den Editor erneut. Warten Sie auf ausstehende Änderungen; machen Sie abgelehnte Änderungen rückgängig oder kehren Sie zum zuletzt übernommenen Netz zurück. Prüfen Sie die Ausgabe vor einem erneuten Erstellversuch. Codes für veraltete Generationen verwerfen normalerweise überholte Antworten und erfordern nur dann Maßnahmen, wenn auch der aktuelle Vorgang hängt.

[Erklärungen, Meldungen und Quelldateien zu diesen Codes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/codes-mesh_runtime.txt)

In der verlinkten Datei erklärte Codes: `EDIT_FINISH_PENDING_COMMANDS`, `EDIT_REQUEST_STALE`, `EDIT_SELECTION_GENERATION_MISMATCH`, `EDIT_SESSION_RECOVERY_REQUIRED`, `MAT_COMPILE_FAILED`, `MAT_IMPORT_MANIFEST_MISSING`, `MAT_NO_TEXTURE_RESOURCES`, `MAT_PUBLICATION_SEND_FAILED`, `MAT_PUBLICATION_STALE`, `MAT_REQUIRED_TEXTURE_MISSING`, `MAT_ROLE_ACK_TIMEOUT`, `MAT_ROLE_UPDATE_REJECTED`, `PACKAGE_ATOMIC_COMMIT_FAILED`, `PACKAGE_RESOURCE_REFERENCE_MISSING`, `RENDERER_GENERATION_RETIRED`, `RENDERER_PROCESS_UNAVAILABLE`, `VIEW_MODE_SEND_FAILED`, `VIEW_MODE_STALE_UPDATE`, `WRITEBACK_EXACT_WRITER_REQUIRED`, `WRITEBACK_OUTPUT_SIGNATURE_MISMATCH`, `WRITEBACK_PROVENANCE_MISSING`, `WRITEBACK_TOPOLOGY_UNSUPPORTED`

</details>

<a id="errors-topology"></a>

<details>
<summary><strong>Topologie und Herkunft</strong></summary>

Die exakte Neuerstellung benötigt eine nachgewiesene Beziehung zwischen bearbeiteter Geometrie und Originalnetz. Diese Blockierungen verweigern die Ausgabe, wenn diese Beziehung, die unterstützte Struktur oder die Prüfung erhaltener Bytes fehlschlägt. Machen Sie die nicht unterstützte Änderung rückgängig oder öffnen Sie das ursprüngliche Bearbeitungspaket; verwenden Sie Free Edit für ein externes Bearbeitungspaket, wenn eine exakte Spielausgabe nicht möglich ist. Erfinden Sie keine Scheitelpunktidentitäten und entfernen Sie keine Herkunftsprüfungen. Ein PAC-Abschnitt ist auf 65.535 Scheitelpunkte und eine unterstützte Skinning-Zeile auf sechs positive Einflüsse begrenzt.

[Erklärungen, Meldungen und Quelldateien zu diesen Codes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/codes-topology.txt)

In der verlinkten Datei erklärte Codes: `TOPOLOGY_BOUNDS_EXCEED_SOURCE`, `TOPOLOGY_CONTRACT_UNSUPPORTED`, `TOPOLOGY_EMPTY_SUBMESH_UNSUPPORTED`, `TOPOLOGY_FACE_ORIGIN_INVALID`, `TOPOLOGY_OPERATION_NOT_REBUILDABLE`, `TOPOLOGY_PAC_INDEX_LIMIT_EXCEEDED`, `TOPOLOGY_PROTECTED_BYTES_DIVERGE`, `TOPOLOGY_PROVENANCE_REQUIRED`, `TOPOLOGY_REVISION_DISCONTINUOUS`, `TOPOLOGY_SKIN_INFLUENCE_CAPACITY_EXCEEDED`, `TOPOLOGY_VERTEX_ORIGIN_INVALID`

Codes, für die die obigen Hinweise gelten: `TOPOLOGY_CHANGED`

</details>

<a id="errors-mesh_validation"></a>

<details>
<summary><strong>Netzvalidierung und Import</strong></summary>

Diese Befunde stammen aus Netzlesen, Importprüfung, Operationsvalidierung und Exportprüfungen. Eine Blockierung verhindert die betroffene Neuerstellung; Warnungen und Unterschiede müssen geprüft werden. Korrigieren Sie das genannte Teil, die Fläche, den Scheitelpunkt, das Material oder die Begleitdatei und validieren Sie erneut. Bewahren Sie passende Originale und Identitätsdaten auf. Stellen Sie entfernte Begleitdateien wieder her oder verwenden Sie eine unterstützte Änderung statt eines erzwungenen inkompatiblen Ersatzes. Melden Sie auch, wenn unveränderte gültige Eingaben fehlschlagen.

[Erklärungen, Meldungen und Quelldateien zu diesen Codes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/codes-mesh_validation.txt)

Codes, für die die obigen Hinweise gelten: `ARCHIVE_REFIT`, `BAKED_PREVIEW_TEXTURE`, `BONE_DATA_CHANGED`, `BOTH_CHANGED`, `BROWSE_CATEGORY`, `BROWSE_KIND`, `BROWSE_LIMIT`, `BROWSE_PATH`, `BROWSE_QUERY`, `CLOTH_DISPLACED`, `CLOTH_TRANSFER`, `CONFIG_VALUE`, `DIRECTION`, `EMPTY_MESH_ASSET`, `EXPORT_MODE`, `EXPORT_RESULT`, `EXTRA_OBJECT`, `FALLBACK_SCAN_REBUILD_BLOCKED`, `FEATURES`, `FILE_REF`, `FIT_BAKE`, `GLB_ACCESSOR`, `GLB_ASSET`, `GLB_ATTRIBUTE`, `GLB_BUFFER`, `GLB_CHUNK`, `GLB_EXTENSION`, `GLB_INDEX`, `GLB_JSON`, `GLB_LENGTH`, `GLB_MAGIC`, `GLB_MODE`, `GLB_POSITION`, `GLB_TOO_LARGE`, `GLB_TRUNCATED`, `GLB_VERSION`, `GLB_VERTEX_COUNT`, `HARD_EDGE`, `ID_INVALID`, `ID_MISSING`, `INFLUENCE_LIMIT`, `INVALID_INDEX_RANGE`, `INVALID_VERTEX_POSITION`, `ITEM_SET_REPLACEMENT`, `LINK_ID`, `LINK_MISMATCH`, `LOCAL_PATH`, `LOD_COUNT_CHANGED`, `LOOSE_VERTICES`, `MATERIAL_FACTOR`, `MATERIAL_SLOT_COUNT_CHANGED`, `MESSAGE_JSON`, `MESSAGE_SHAPE`, `MESSAGE_TOO_LARGE`, `MESSAGE_TYPE`, `MODIFIER_NOT_SENT`, `MODIFIER_TOPOLOGY`, `NON_FINITE`, `NORMALS_EDITED`, `NORMAL_DATA_MISSING`, `NOT_RETURNED`, `PART_DUPLICATED`, `PART_MISSING`, `PATH`, `PAYLOAD_DIGEST`, `PAYLOAD_MISSING`, `PAYLOAD_SIZE`, `PAYLOAD_TOO_LARGE`, `PREVIEW_CAMERA`, `PREVIEW_RESULT`, `PREVIEW_SIZE`, `PROTOCOL_VERSION`, `RAW_VERTEX_RECORDS_CHANGED`, `RETURN_FILES`, `RETURN_OUTCOME`, `RETURN_ROUTE`, `RIG_SHAPE`, `SCENE_ACTION`, `SCENE_REQUEST`, `SEARCH_RESULTS`, `SEQUENCE`, `SHAPE_KEY_ACTIVE`, `SOURCE_INDEX_COUNT_CHANGED`, `SOURCE_INDEX_MAP_MISSING`, `SOURCE_VERTEX_MAP_MISSING`, `SOURCE_VERTEX_OFFSET_CHANGED`, `SUBMESH_COUNT_CHANGED`, `SUBMESH_INDEX_COUNT_CHANGED`, `SUBMESH_VERTEX_COUNT_CHANGED`, `SUPERSEDED`, `TANGENT_DATA_MISSING`, `TEXTURE_OVERWRITE`, `TEXTURE_PNG`, `TEXTURE_ROLE`, `TOPOLOGY`, `TRANSFORM_CHANGED`, `UNKNOWN_BONE`, `UNKNOWN_FIELDS_CHANGED`, `UNKNOWN_SECTIONS_CHANGED`, `UV_DATA_MISSING`, `UV_SEAM_ADDED`, `VERTEX_STRIDE_CHANGED`, `ZERO_WEIGHT`, `bad_edit`, `bad_item_table`, `bad_layout`, `bad_model`, `bad_patch_table`, `bad_reference`, `bad_section`, `bad_type_table`, `blocked_edit_operation`, `bone_weight_row_mismatch`, `bounds_mismatch`, `cloth_guide.collapsed_triangles`, `cloth_guide.flat_triangles`, `cloth_guide.guide_limit`, `cloth_guide.invalid_influences`, `cloth_guide.layout`, `cloth_guide.needs_reduce_skinning`, `cloth_guide.non_manifold_edge`, `cloth_guide.nothing_left`, `cloth_guide.painted_lod_unused`, `cloth_guide.painted_no_source`, `cloth_guide.pins`, `cloth_guide.pins_misaligned`, `cloth_guide.reduced`, `cloth_guide.riding_pieces`, `cloth_guide.rule`, `cloth_guide.unheld_piece`, `degenerate_face`, `disallowed_edit_operation`, `duplicate_face`, `empty_mesh`, `empty_part`, `failed`, `inferred_parse_confidence`, `invalid_arguments`, `invalid_bone_index`, `invalid_bone_weight`, `invalid_face`, `invalid_face_index`, `invalid_operation_submesh`, `invalid_safe_skin_weight_row`, `invalid_vertex_position`, `large_scale_bounds`, `lod_count_changed`, `lod_identity_changed`, `lod_submesh_count_changed`, `malformed`, `material_slot_changed`, `material_slot_count_changed`, `material_slot_count_mismatch`, `mesh_edit_dotnet_save_failed`, `missing-sidecars`, `missing-uvs`, `missing_edit_operation`, `missing_edit_operations`, `missing_material_slot`, `missing_normals`, `missing_referenced_texture`, `missing_skeleton_metadata`, `missing_tangents`, `missing_texture_reference`, `no_op_roundtrip_not_passed`, `no_op_roundtrip_tolerant_differences`, `no_op_roundtrip_unexpected_differences`, `nonzero_padding`, `not_built`, `not_found`, `operation_source_map_invalid`, `operation_source_map_missing`, `operation_vertex_count_mismatch`, `original-sidecar-baseline-missing`, `paired-pamlod-restored`, `part_has_no_faces`, `preserved_unnormalized_bone_weights`, `refused`, `selected-sidecar-no-bindings`, `sidecar-binding-targets-changed`, `sidecar-bindings-added`, `sidecar-bindings-missing`, `sidecar_material_name_changed`, `sidecar_texture_path_changed`, `sidecar_warning`, `skin_weight_layout_unproven`, `skin_weight_operation_requires_exact_pac`, `skin_weight_palette_changed`, `skin_weight_protected_influences_present`, `skin_weight_source_map_changed`, `skin_weight_source_offsets_changed`, `skin_weight_topology_changed`, `skinning_count_mismatch`, `skinning_data_changed`, `source_index_count_changed`, `source_vertex_map_invalid`, `source_vertex_map_missing`, `source_vertex_offsets_changed`, `submesh-count-drift`, `submesh_index_count_changed`, `submesh_vertex_count_changed`, `supplemental-targets-restored`, `tangent_count_mismatch`, `texture_reference_changed`, `too_large`, `too_many_bone_influences`, `topology_operation_contract_unsupported`, `topology_operation_metadata_missing`, `topology_operation_provenance_missing`, `unknown_fields_changed`, `unknown_parse_confidence`, `unknown_sections_changed`, `unknown_tool`, `unmapped-sidecar-targets`, `unnormalized_bone_weights`, `unproven_edit`, `unproven_layout`, `unproven_type`, `unreached_items`, `unsafe_parse_confidence`, `unsupported_edit_operation`, `unsupported_mesh_format`, `unsupported_operation_lod`, `unsupported_sdk`, `unsupported_{mesh_format}_topology_change`, `untracked_edit_channel`, `uv_count_mismatch`, `verification_failed`, `vertex_stride_changed`, `zero_scale_bounds`, `{code}_blocks_rebuild`

</details>

<a id="errors-panels"></a>

<details>
<summary><strong>Netzübersichten und Wiederherstellung</strong></summary>

Diese Codes bedeuten, dass ein Bereich keine aktuelle Übersicht oder Validierung liefern kann. Er darf keinen alten Python-Schnappschuss als aktuelles natives Netz anzeigen. Warten Sie auf das Ende aktiver Bearbeitungen, wählen Sie das Netz erneut und aktualisieren Sie den Bericht. Bleibt der Fehler bestehen, öffnen Sie den zuletzt übernommenen Entwurf und melden Sie ihn. Eine fehlende Übersicht ist keine erfolgreiche Validierung.

[Erklärungen, Meldungen und Quelldateien zu diesen Codes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/codes-panels.txt)

Codes, für die die obigen Hinweise gelten: `mesh_editor_ui_state_invariant_failed`, `native_compare_snapshot_unavailable`, `native_skeleton_snapshot_unavailable`, `native_uv_snapshot_unavailable`, `native_workspace_snapshot_unavailable`, `rebuild_cancelled`, `rebuild_worker_failed`, `unexpected_{panel_name.value}_summary_failure`, `validation_worker_failed`, `{panel_name.value}_provider_unavailable`

</details>

<a id="errors-new_item"></a>

<details>
<summary><strong>Validierung beim Erstellen neuer Gegenstände</strong></summary>

Diese Codes stammen aus der Gegenstandsspezifikation und den Bearbeitungsregeln. Das genannte Feld oder der Schritt zeigt, was zu korrigieren ist; Fehler blockieren Planung oder Ausgabe, Warnungen beschreiben experimentelle oder ungewöhnliche Optionen. Korrigieren Sie Bereiche, Kennungen und erforderliche Namen, laden Sie passende Gegenstandsreferenzen, wählen Sie kompatible Datensätze und übernehmen Sie vorgemerkte Platzierungen oder Effekte vor der erneuten Planung. Eine fehlende Referenz kann auf geänderte Vorlagen oder Spieldaten hinweisen. Verwenden Sie keine geratenen Roh-IDs.

[Erklärungen, Meldungen und Quelldateien zu diesen Codes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/codes-new_item.txt)

Codes, für die die obigen Hinweise gelten: `authoring.invalid`, `body_visibility.invalid`, `bonuses.levels`, `bonuses.range`, `buy_price.duplicate`, `buy_price.level`, `buy_price.not_in_template`, `buy_price.range`, `desc_key.needed`, `desc_key.same_as_name`, `effect.emitters.invalid`, `effect.layer.invalid`, `effect.layers.limit`, `effect.look.color`, `effect.look.unproven`, `effect.look.{name}`, `effect.offset`, `effect.rotation`, `effect.scale`, `effect.shape`, `effect.unknown`, `effect.unproven`, `enhancement.own_unproven`, `enhancement.shared`, `glow.invalid`, `icon.generated_for_template_model`, `internal_name.empty`, `internal_name.same_as_template`, `internal_name.shape`, `internal_name.taken`, `item_behavior.invalid`, `item_definition.invalid`, `item_groups.ignored`, `item_groups.unknown`, `item_inventory.invalid`, `item_key.range`, `item_key.taken`, `item_property.range`, `item_settings.invalid`, `item_settings.use_model`, `item_stats.invalid`, `max_stack.range`, `model_placement_not_applied`, `names.empty`, `names.english_missing`, `names.language_unknown`, `placement.insert_unsupported`, `placement.none`, `placement.old_item_missing`, `placement.old_item_not_in_store`, `placement.price`, `placement.price_ignored`, `placement.price_missing`, `placement.stock_count`, `placement.store_missing`, `placement.store_unknown`, `placement.swap_not_for_dmm`, `price.duplicate`, `price.not_in_template`, `price.range`, `recipes.inputs`, `recipes.keys`, `recipes.outputs`, `rewards.route`, `shader_controls.invalid`, `slots.capacity`, `slots.experimental`, `slots.no_stat_block`, `slots.range`, `slots.too_many`, `slots.unknown_material`, `sockets.no_stat_block`, `sockets.not_gear`, `sockets.range`, `sockets.too_many`, `sockets.unknown_item`, `sockets.unproven`, `stat.duplicate`, `stat.level`, `stat.not_in_template`, `stat.range`, `stat.unknown_status`, `stem.same_as_template`, `stem.shape`, `stem.taken`, `stem.unused`, `surface_settings.invalid`, `template.mismatch`, `template.missing`, `template.no_owned_stems`, `template.no_stat_block`, `template.not_equipment`, `template.placement`, `template.unknown`, `translucency.invalid`, `variant.dye`, `variant.glow`, `variant.material`, `variant.placement`, `variant.shader_controls`, `variant.translucency`, `variant_placement_not_applied`, `{field_name}.shape`, `{field_name}.taken`, `{field_name}.unconventional`

</details>

<a id="errors-dds"></a>

<details>
<summary><strong>Prüfung von DDS-Texturen</strong></summary>

Diese Befunde prüfen DDS-Header, Format, Abmessungen, Mipmaps und Nutzdaten vor Verwendung oder Export. Fatale Befunde verweigern unsichere Daten. Exportieren Sie erneut aus der Originaltextur mit unterstütztem Format und vollständiger Mipmap-Kette; prüfen Sie abgeschnittene Dateien und freien Speicher. Erhalten Sie technische Maps. Informationen wie gültige Nutzdaten oder eine erforderliche PATHC-Registrierung beschreiben das Format und melden keine Beschädigung.

[Erklärungen, Meldungen und Quelldateien zu diesen Codes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/codes-dds.txt)

Codes, für die die obigen Hinweise gelten: `bad_dimensions`, `bad_header_size`, `bad_magic`, `bad_pixel_format_size`, `depth_zero`, `dx10_header_too_short`, `effective_last4`, `header_too_short`, `last4_mismatch`, `mip_count_zero`, `missing_mips`, `non_power_of_two_dims`, `overlay_patched`, `payload_size_valid`, `payload_truncated`, `requires_pathc`, `unknown_alpha_layout`, `unknown_dxgi_format`, `unknown_fourcc`, `unknown_luminance_layout`, `unknown_pixel_format_flags`, `unknown_rgb_layout`

</details>

<a id="errors-materials"></a>

<details>
<summary><strong>Materialien und Texturzuordnungen</strong></summary>

Diese Diagnosen stammen aus der Prüfung importierter Materialien, der Vorschausynthese und Paketmaterialprüfungen. Ursachen können fehlende Dateien, falsche Texturrollen, nicht unterstützte Shaderfunktionen oder geänderte Begleitdateien sein. Verbinden Sie die richtigen Quelltexturen und prüfen Sie Alpha, Farbraum, Normalen-Maps und gepackte Kanäle. Informationen über Synthese oder Ersatzverfahren beschreiben Vorschauentscheidungen und beweisen keinen defekten Spiel-Mod. Prüfen Sie Material und exportierte Abhängigkeiten; eine funktionierende Vorschau belegt keine Spielkompatibilität.

[Erklärungen, Meldungen und Quelldateien zu diesen Codes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/codes-materials.txt)

Codes, für die die obigen Hinweise gelten: `base_texture_used_as_emissive`, `compiler_failed`, `compiler_fallback`, `compiler_manifest_invalid`, `compiler_owner_conservation_failed`, `generated_base_luminance_capped`, `generated_channel_encode_failed`, `generated_channel_missing`, `generated_channel_outside_owned_root`, `inspection_failed`, `material_synthesis_budget_exceeded`, `material_synthesis_fallback`, `missing_payload`, `multi_role_texture_binding`, `neutral_metal_base_synthesized`, `no_reliable_full_base_albedo`, `normal_format_not_bc5`, `normal_srgb_format`, `normal_y_policy`, `normal_y_policy_unconfirmed`, `source_alpha_from_texture_channel`, `source_alpha_intent_without_opacity_evidence`, `source_alpha_without_opacity_texture`, `source_base_texture_bound_as_emissive`, `source_base_texture_bound_as_normal`, `source_emissive_scalar_no_texture`, `source_legacy_fixed_function_workflow`, `source_material_response_texture_bound_as_base`, `source_missing_base_color`, `source_missing_emissive`, `source_missing_metalness`, `source_missing_roughness`, `source_missing_roughness_metalness`, `source_missing_{channel}`, `source_packed_a_channel_technical`, `source_spec_gloss_derived_material_channels`, `source_spec_gloss_texture_as_base_color`, `source_spec_gloss_texture_bound_as_base`, `source_vertex_alpha_opacity`, `source_vertex_color_present`, `technical_slot_srgb_format`, `texture_bound_to_visible_and_technical_roles`, `texturelayer_kept_masked`, `uncompressed_channel_order`, `visible_color_linear_format_review`, `visible_color_technical_format`

</details>

<a id="errors-independent"></a>

<details>
<summary><strong>Unabhängige Gegenstände und Spielstandnachweise</strong></summary>

Dies sind Isolations- und Nachweisdiagnosen für experimentelle unabhängige Gegenstände. Sie beschreiben gemeinsame Dateien, Abhängigkeiten oder veränderte und unvollständige Sitzungsnachweise; sie belegen keine Spielstandsicherheit. Stellen Sie eine konsistente Paketauswahl und den passenden Beleg wieder her, behalten Sie geprüfte Sicherungen und verwenden Sie den dokumentierten Wiederherstellungsweg. Ändern Sie keinen Beleg, um eine Abweichung zu verbergen, und entfernen Sie keinen Gegenstand allein aufgrund eines Informationscodes aus einem Spielstand.

[Erklärungen, Meldungen und Quelldateien zu diesen Codes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/codes-independent.txt)

Codes, für die die obigen Hinweise gelten: `borrowed-contribution-resources`, `existing-content-edits`, `no-new-item`, `package-dependency`, `shared-file-composition`, `shared-integration`, `unverified-resource-assessment`, `unverified-resource-boundaries`

</details>

<a id="errors-capture"></a>

<details>
<summary><strong>Aufnahme- und Vergleichsdiagnosen</strong></summary>

Diese Kennungen stammen aus Aufnahme- und Vergleichswerkzeugen. Manche melden erfolgreiche Aktionen; andere eine fehlende oder abweichende Fensteraufnahme oder einen nicht verfügbaren Vergleich. Prüfen Sie Zielfenster, Fokus, Aufnahmeberechtigungen und übereinstimmende Referenzbedingungen. Farb- und Helligkeitsunterschiede sind Prüfhinweise, keine automatischen Korrekturen oder Belege für Spieltreue. Bewahren Sie Originalbild und Diagnosedetails auf.

[Erklärungen, Meldungen und Quelldateien zu diesen Codes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/codes-capture.txt)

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

[Schritte zur Fehlerbehebung für diese Meldungen öffnen](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/de/recovery.txt)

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

1. Halten Sie die Hilfe und das GitHub-Wiki in allen 13 Sprachen aufeinander abgestimmt, sobald eines von beiden bearbeitet wird.

- Vergleichen Sie vor dem Export das zuletzt veröffentlichte Wiki mit der gemeinsamen Dokumentationsquelle und übernehmen Sie reine GitHub-Korrekturen in die Hilfe und ihre Übersetzungen.
- Erzeugen und prüfen Sie jede Anleitung und jede Diagnosereferenz neu und kontrollieren Sie nach einer autorisierten Aktualisierung das veröffentlichte Wiki.
- Bereits erstellte Programmdateien behalten die Hilfe, mit der sie gebaut wurden, bis sie neu erstellt werden.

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

CDMW `0.12.0-alpha.16` · `373a14a7be92`
