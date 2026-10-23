# Mesh-Editor

[⌂ Startseite](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [☰ Dokumentationsübersicht](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-de) · [🌐 Sprache](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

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
- [Beenden Sie die Netzbearbeitung](#mesh_editor-10)
- [Entwürfe](#mesh_editor-11)
- [Mesh-Datei exportieren](#mesh_editor-12)
- [Build-Mod](#mesh_editor-13)

</details>

<a id="mesh_editor"></a>

**Mesh-Editor** öffnet unterstützte Archive oder lokale Netze im eingebetteten Rust/D3D12-Editor. Ein fehlender oder inkompatibler Helfer blockiert die Bearbeitung und bietet „Wiederholen“ an.

<a id="mesh_editor-1"></a>

## Mesh öffnen und bearbeiten

- Wählen Sie „Im Mesh-Editor öffnen“ für ein unterstütztes PAC, PAM oder PAMLOD. Die importierte Geometrie verwendet die verfügbare Route Free Edit.
- Nutzen Sie Auswahl, Transformationen, Pinsel, Topologie, Bereinigung, Normalen, UVs, Ebenen und Morph & Refit, soweit aktiviert. Jedes deaktivierte Bedienelement erklärt seine Einschränkung.
- Exact Game Asset behält geschützte Quelldatensätze bei. Free Edit ermöglicht unterstützte Geometrieänderungen für eine neue validierte Ausgabe.
- Bearbeitungen und Rückgängig/Wiederholen bleiben in einer isolierten Sitzung, bis Finish Edit Mesh das Ergebnis validiert und veröffentlicht. Führen Sie die Validierung erneut durch, bevor Sie die geänderte Revision exportieren.

Mit Orbit navigieren Sie ohne Bearbeitung: Ziehen mit der rechten Maustaste dreht die Ansicht, mit der mittleren verschiebt sie; das Mausrad zoomt. Fit zeigt das ganze Mesh, Frame Selected die Auswahl. Solid (Textured) benötigt aufgelöste Materialien. Solid + Wire, X-Ray, Normals, Bounds und Bones bieten Ansichten zur Prüfung.

<a id="mesh_editor-2"></a>

## Teile

Ansicht verbirgt Geometrie nur in der Vorschau; Mod oder Einschliessen steuern die Aufnahme in die Ausgabe. Prüfe das vorbereitete Ergebnis mit Ausgabevorschau. Netzinseln erfasst nicht verbundene Bereiche eines Teils. Nicht unterstützte Zuordnungen niedrigerer LODs verhindern den Ausschluss, statt zu erraten, welche Dreiecke verschwinden sollen.

<a id="mesh_editor-3"></a>

## Ersatzmodelle importieren

Mit Import Replacement... ersetzen Sie ein ganzes Archiv-Mesh oder ausgewählte Teile. Ordnen Sie jeden importierten Teil zu und wählen Sie Originalmaterialien oder importierte Materialien und Texturen.

Importe behalten ihre dekodierte Größe und Position. Fit to Original ist optional; Reset Placement stellt die Importplatzierung wieder her. Mod bestimmt den Exportumfang; die Sichtbarkeit im Ansichtsfenster ist davon unabhängig.

Meshes mit neutralem Erscheinungsbild zeigen eine Warnung „Experimentell“; Importe und die Mod-Auswahl sind ohne zusätzliche Aktivierung verfügbar. Position, Maßstab oder Animation können im Spiel fehlerhaft sein. Importe behalten ihre Platzierung; beim Export wird die neutrale Darstellungstransformation mit den übertragenen Skinning-Gewichten umgekehrt. Ungültige Geometrie und fehlende Abhängigkeiten blockieren weiterhin die Ausgabe.

Output Preview zeigt das vorbereitete Ergebnis. Schließen Sie die Bearbeitung ab, validieren Sie und verwenden Sie Build Mod, um erforderliche Begleitdateien einzuschließen. Ersatzentwürfe speichern Geometrie, Teileauswahl, Materialien und Platzierung.

Die Ersetzung unterstützt jeweils eine geeignete PAC-, PAM- oder PAMLOD-Datei. Entfernen Sie zuerst aktive Morph & Refit-Bindungen; nicht unterstützte Strukturen oder fehlende Abhängigkeiten verhindern Apply.

<a id="mesh_editor-4"></a>

## Materialexperimente

Wähle Teile aus und öffne Leuchten, Translucency oder Shader-Experimente unter ihren eigenen Inspektor-Überschriften. Teile kann bei der Materialbearbeitung eingeklappt bleiben. Netzinseln beginnt eingeklappt in Teile. Unterstützte Optionen hängen vom erfassten Quellshader und den Materialabhängigkeiten ab. Apply merkt die Änderung vor; Restore und Undo/Redo stellen frühere Einstellungen wieder her. Beende und prüfe die Bearbeitung und verwende Build-Mod, um Materialbegleitdateien einzuschließen.

Teile mit gemeinsamem Material-Wrapper benötigen übereinstimmende Einstellungen. Inkompatible Überschreibungen vor einem anderen Experiment wiederherstellen. Vorschauen nähern die Spielshader an; Brechung, Beleuchtung und Animation können im Spiel abweichen.

<a id="mesh_editor-5"></a>

## Vertex-Parameter

Mesh-Daten > Vertex-Parameter öffnen und Vertices, Kanten, Flächen oder Teile wählen. Position, UV-Koordinaten, Normalen und Skin-Gewichte prüfen, unterstützte Änderungen eingeben und Anwenden wählen, um den Stapel als einen Rückgängig-Schritt zu übernehmen. Verwerfen löscht ausstehende Eingaben.

Bearbeitung hängt von Format, LOD, Quellzuordnung und Ausgabeunterstützung ab. Nicht unterstützte Kanäle bleiben schreibgeschützt; ein abgelehnter Stapel ändert keine Vertices. UV1 und Vertex-Farben sind nicht bearbeitbar. Skin-Gewichte benötigen ein unterstütztes exaktes PAC-LOD0-Layout und eine aufgelöste Knochenpalette; das separate Werkzeug Rig & Weights bleibt ausgeblendet.

<a id="mesh_editor-6"></a>

## Erstellte Stoffprofile

Mesh-Daten > Stoff > Erstelltes Stoffprofil öffnen und eine erfasste Variante wählen. Profil in Vorschau verwenden lädt unterstützte Ausgangswerte; Vorschauregler ändern den Mod nicht.

Unter Profil für Mod bearbeiten die gemeinsame Zuordnungsgruppe und das Quellprofil wählen, dann die zu überschreibenden Rohwerte markieren. Profiländerung anwenden und Profilzuordnung wiederherstellen unterstützen Rückgängig/Wiederholen. Abschließen und Build-Mod schließen das geklonte Profil, den Katalog und die Begleitdateizuordnung ein; ein einzelner PAC-Export kann diese Begleitdateien nicht enthalten.

Die aktive Spielvariante wird nicht abgeleitet. Profiländerungen erstellen keine Stoffführungen oder Knochenbindungen, und Vorschaubewegung belegt kein Verhalten im Spiel.

<a id="mesh_editor-7"></a>

## Haarwerkzeuge (Experimentell)

Die Haarwerkzeuge für Kliff, Damiane und Oongka sind experimentell. Erstellen beginnt auf einer leeren Kopfhaut zur Anpassung; Bearbeiten lädt eine vorhandene Frisur. Haare und Bewegung wurden nicht im Spiel getestet und funktionieren möglicherweise nicht korrekt.

Draw bietet Freehand, Straight, Arc und Circle. Mit Stroke smoothing, Bend, Follow scalp und Move reach steuern Sie die Form. Mit Strg zeichnen Sie vorübergehend von der Kopfhaut weg; die Kollisionserkennung bleibt aktiv.

<a id="mesh_editor-8"></a>

## Rig und Gewichte

Rig & Weights ist vorübergehend in der Werkzeugleiste ausgeblendet. Die Implementierung bleibt erhalten.

<a id="mesh_editor-9"></a>

## Formänderung und Anpassung

Beginne bei einem vorhandenen Gegenstand mit Original ändern. Lade oder bestimme das Körpermodell als Treiber, lade die Kleidungsstücke, wähle deren Teile und binde sie. Prüfe die Passform an Bündchen, Achseln, Gürteln und schmalen Verzierungen. Zurücksetzen verwirft die Vorschau; Backen übernimmt sie. Refit verändert Geometrie, nicht Skelett oder Animation.

Fit to body zeigt eine Vorschau aller gebundenen Kleidungsstücke im Modus Surface mit 100% Intensität und mindestens 0.1% Abstand. Ein Körperregler ist nicht erforderlich. Reset verwirft die Vorschau; Bake übernimmt sie.

Große Anpassungen und Änderungen an Körperreglern können bis zu 90 Sekunden dauern. Prüfen Sie vor Bake Manschetten, Achseln, Gürtel und feine Verzierungen; komplexe Falten können weiterhin manuelle Korrekturen erfordern. Machen Sie eine schlechte Übernahme rückgängig oder laden Sie vor einer erneuten Anpassung die Originalmeshes.

Beim Anpassen und Entfernen von Teilen ist folgende Reihenfolge zuverlässig: anpassen, prüfen, Backen, Beenden Sie die Netzbearbeitung, dann Start next edit pass. Schließe unerwünschte Teile im nächsten Durchlauf aus und baue die Mod. Nicht unterstützte Topologie bleibt auch nach erneutem Öffnen nicht unterstützt. Körper und Kleidung behalten ihre getrennten ursprünglichen Archivpfade.

<a id="mesh_editor-10"></a>

## Beenden Sie die Netzbearbeitung

> [!IMPORTANT]
> Finish übernimmt eine geprüfte Revision in CDMW. Es schreibt keinen Mod-Ordner, installiert kein Overlay und garantiert keinen gespeicherten, wiederherstellbaren Entwurf. Build-Mod kann diese Prüfung verwenden, bis eine weitere Bearbeitung die Revision ändert. Kostenlose Bearbeitung verwendet einen eigenen Paketexport.

Resume current edit setzt die übernommene Arbeitssitzung mit der Originalquelle als Referenz fort. Start next edit pass baut die übernommenen Spieldaten als neue Basis auf. Add to Archive Browser erstellt Edited results für die aktuelle App-Sitzung; diese Einträge bleiben nach einem Neustart von CDMW nicht erhalten.

<a id="mesh_editor-11"></a>

## Entwürfe

Die Entwurfswiederherstellung benötigt ein zugeordnetes Projekt und passende Quelldaten. Bewahre Projektbeschreibung, Workspace-Manifest und gespeicherte Generationen zusammen auf. Abweichende Quelldaten verhindern die Wiederherstellung. Eine wiederhergestellte ältere Generation beweist nicht, dass die neueste Bearbeitung oder das exportierte Paket wiederhergestellt wurde.

<a id="mesh_editor-12"></a>

## Mesh-Datei exportieren

Bewahre für externe Bearbeitung die exportierte GLB-, FBX- oder OBJ-Datei zusammen mit den CDMW-Begleitdateien auf. Eine exakte Rückübernahme braucht stabile Vertex- und Gelenkidentitäten; topologieändernde Modifikatoren können sie ungültig machen. Erhalte in Blender die _CDMW_VERTEX_ID-Attribute für GLB oder die CDMW_VERTEX_ID-UV-Ebene für FBX, exportiere die vorgesehenen Meshes und die Armature und schließe alle Knocheneinflüsse ein. Folge den formatspezifischen Einstellungen im Leitfaden zum editierbaren Austausch.

<a id="mesh_editor-13"></a>

## Build-Mod

Build-Mod enthält die erforderlichen erzeugten Begleitdateien. Der Export einer einzelnen Mesh-Datei kann fehlen, wenn die Begleitdateien nicht mitgeführt werden können. Vorhandene Ausgabeordner und ZIPs werden nicht überschrieben. Prüfe bei einem unklaren Ergebnis die fertige Ausgabe, bevor du es mit einem neuen Ziel erneut versuchst.

Öffne zur Exportprüfung die tatsächlich fertiggestellte Ausgabe samt Abhängigkeiten und vergleiche eine bekannte Änderung. Das Öffnen des Originalarchiveintrags oder Fortsetzen des laufenden Editors liest nicht die exportierten Bytes zurück. Vorschau und Paketprüfung bleiben von Tests im Spiel getrennt.

- Mesh-Datei exportieren schreibt ein separates neu erstelltes Asset. Build Mod schreibt ein loses Manager-Paket oder ein DMM-Archivgruppenpaket.
- Die Installation als Overlay erfordert eine Überprüfung, Bestätigung, ein geschlossenes Spiel und eine verifizierte Wiederherstellung. „Letzte Overlay-Installation wiederherstellen“ verwendet die gespeicherte Quittung.

Texturen zum Bearbeiten von Texturen verwenden; Haaraussehen hat außerdem eine eigene Übergabe zur DDS-Bearbeitung. Neuen Gegenstand erstellen für eine neue Ausrüstungsidentität und Platzierung & Animationen für die Ausrüstungsplatzierung verwenden.

Mesh Editor folgt der gewählten Oberflächensprache. Die verfügbaren Werkzeuge hängen weiterhin vom Quellformat, der gewählten LOD und dem Ausgabeweg ab.

### Referenzen

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/README.md)
- [SHADER_CONTROLS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/SHADER_CONTROLS.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-zh-Hant)
