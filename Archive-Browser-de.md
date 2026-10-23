# Archiv-Browser

[⌂ Startseite](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [☰ Dokumentationsübersicht](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-de) · [🌐 Sprache](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Dokumentationsübersicht</summary>

- [Archiv-Browser](#archive_browser)
- [Archiv-Browserhandbücher](#archive_guides)

</details>

<a id="archive_browser"></a>

## Archiv-Browser

**Archiv-Browser** ist die In-App-Überprüfungsoberfläche für Crimson Desert-Paketdaten. Es kann Archive in der flachen oder Baumansicht durchsuchen, viele unterstützte Formate direkt in der Vorschau anzeigen, Dateien extrahieren und für unterstützte Arbeitsabläufe entweder die Spielarchive patchen oder modifizierbare lose Ausgaben mit Bestätigungs- und Backup-Unterstützung schreiben.

> [!WARNING]
> **Erster Scan-Hinweis:** Satz **Einstellungen > Pfade > Archivspeicherorte > Spiel/Paket** zuerst. Die optionale globale Sidecar-Indizierung kann lange dauern, da sie viele Material-Sidecars liest, um umgekehrte Texturverbindungen aufzubauen. Wenn Sie es aktivieren, lassen Sie es abschließen. Worker-Anzahl und Cache-Verhalten werden konfiguriert in **Einstellungen > Leistung**.

| Bereich | Wofür es ist | Typische Aktionen |
| --- | --- | --- |
| Archivdateien | Durchsuchbarer Index der Paketeinträge. | Filtern, sortieren Sie Spalten, ändern Sie die Größe von Spalten, wechseln Sie zwischen Flach/Ordnern/Kategorien, wählen Sie Dateien oder Ordner aus und lesen Sie Die **Staat** Spalte für aktiven Mod/Original/beschattetes Duplikat Status. |
| Vorschau | Schneller Blick auf das ausgewählte Asset. | Bilder, farbcodierte Text-/XML-/HKX-Zusammenfassungen, binäre Zusammenfassungen, Audio/Video, 3D-Modelle und vom Sidecar abgeleiteter Materialkontext anzeigen. |
| Asset-Familie | On-Demand-Verbindungskarte für das ausgewählte Asset. | Klick **Asset-Familie** um die Beziehungsliste der Texturen, Material-Sidecars, Skelette, Animationen, Metadaten, Pakete, Auflösungsstatus und Nutzungsanzahlen zu laden oder auszublenden, ohne die anfängliche Vorschaubreite zu verringern. |
| Einzelheiten | Strukturierte Metadaten und Diagnosen. | Größen, Komprimierung, Paketbeschriftungen, Zeichenfolgen, Importzusammenfassungen, Vorschaudiagnosen und Warnungen prüfen. |
| Gegenstandsfinder | Visuelle Elementsuche unterstützt durch Elementinformationen, Lokalisierung, Symbole und Archivbeziehungen. | Suchen Sie nach Artikelname/Kategorie, durchsuchen Sie Symbole, springen Sie zurück zu Archiveinträgen und wählen Sie eine Platzierungsquelle aus den aufgelösten Artikelbeständen aus. |
| Mesh-Aktionen | Untersuchung, Export und direkte Mesh-Erstellung. | Öffnen Sie die Datei in Mesh-Editor, exportieren Sie OBJ/FBX und deren Abhängigkeiten, prüfen Sie die Referenzen und halten Sie nicht zugehörige Workflows (HKX/Platzierung) getrennt. |
| Platzierung & Animationen | Überprüfung der Geräteplatzierung und Animation. | Öffnen Sie den dedizierten Arbeitsbereich über Authoring. HKX-Aktionen fehlen vorübergehend in den Kontextmenüs „Extras“ und „Datei“. Die schreibgeschützte Prüfung bleibt weiterhin verfügbar. |

- Paketstämme scannen und den ermittelten Archivindex lokal zwischenspeichern.
- Filtern Sie nach Pfad, Paket, Ordner, wahrscheinlicher Rolle, Größe und Vorschaufähigkeit und wechseln Sie dann nach Bedarf zwischen flacher und Baumansicht.
- Verwenden Sie die **Staat** Spalte zum Verständnis von Duplikaten von Mod-Managern wie DMM: Aktive Mod-Zeilen überschreiben Originale, schattierte Zeilen sind vorhanden, aber nicht die aktive Nutzlast, und von Mods hinzugefügte Zeilen haben kein Original-Gegenstück.
- Vorschau unterstützter DDS/Bilder, textähnlicher Dateien, strukturierter Assets wie `.app_xml`, `.prefabdata_xml`, `.prefab`, `.levelinfo`, `.palevel`, `.roadsector`, `.road`, `.nav`, `.pabc`, `.pabv`, `.pabgb`, `.pabgh`, HKX/Havok-Zusammenfassungen, Audio/Video und Modellressourcen wie `.pam`, `.pamlod`, und `.pac`.
- Ausgewählte oder gefilterte Inhalte in einzelne Ordner extrahieren.
- Verwenden Sie **Gegenstandsfinder** wenn ein Name/eine Kategorie/ein Symbol besser ist Ausgangspunkt als ein Rohpfad; Rüstungs- und Pferdeausrüstungskategorien werden nach Möglichkeit aus Gegenstandsnamen, IDs und Spielmetadaten abgeleitet.
- Verwenden Sie **Körper- und Gesichtssuche** zum Durchsuchen von Charaktermodellen und Aussehensvarianten einschließlich Kreaturen und Reittieren, mit Miniaturen und eigener interaktiver Vorschau.
- Referenzierte Modelltexturen untersuchen, unterstützte Meshes als OBJ/FBX mit Abhängigkeiten exportieren oder eines direkt in Mesh-Editor öffnen. Ersetzen/Import-Vorschau, Austauschen, Materialbearbeitung und Übergabe von Texturwerkzeugen sind keine Mesh-Aktionen der Kategorie Archiv-Browser.
- Verwenden Sie [Platzierung & Animationen](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-de#placement_studio) um unterstützte Ausrüstungsplatzierung, Anbindungspunkte und Animationsersetzungen zu prüfen.
- DDS-Einträge untersuchen und extrahieren, ohne sie hier zu bearbeiten, unterstützte Audioeinträge patchen und Backups wiederherstellen, die durch unterstützte Patch-Operationen (außer Texturen) erstellt wurden.
- Texturen zum Bearbeiten, Umfärben, Hochskalieren und Prüfen von Ersetzungen verwenden.

Nicht jedes Archivformat kann bearbeitet werden. Die Durchsuchungs- und Vorschauunterstützung ist umfassender als die Patchunterstützung. Verwenden Sie daher die sichtbaren Aktionen neben der Vorschau, um zu sehen, was derzeit für den ausgewählten Eintrag verfügbar ist.

<a id="archive_guides"></a>

## Archiv-Browserhandbücher

### Pakete scannen

1. Legen Sie den Paketstamm fest. **Einstellungen > Pfade > Archivspeicherorte**. Dies sollte der Crimson-Desert-Ordner oder Paketstamm sein, der die Spielarchivdateien enthält.
1. Klick **Scannen**. Verwenden Sie bei wiederholten Scans das zwischengespeicherte Ergebnis, wenn sich die Paketdateien nicht geändert haben.
1. Verwenden Sie die flache Ansicht, wenn Sie umfassend suchen, und die Baumansicht, wenn Sie Ordnern folgen.

> [!NOTE]
> **Dinge schnell finden:** Die Hauptsuche prüft Pfade, Basisnamen und verknüpfte Element-/Lokalisierungsaliase, wenn der Elementnamenindex verfügbar ist. **Artikelname** zeigt einen direkten ItemInfo/Lokalisierung-zu-Modell-Hash-Namen, sofern verfügbar, Andernfalls wird die am besten verwandte Modellfamilie, das am besten verwandte Symbol, die beste Textur oder der am besten verwandte Beiwagenname angezeigt. Bewegen Sie den Mauszeiger über die Zelle, um zu sehen, ob der Name genau oder abgeleitet ist. Ein abgeleiteter Name ist ein Navigationsbeweis, kein Beweis dafür, dass es sich bei der ausgewählten Datei um dieses Element handelt.

### Nützliche Dateien finden

- Filtern Sie nach Pfadfragmenten, Paket, Dateierweiterung, Rolle, Größe und Vorschaufähigkeit.
- Verwenden Sie Einschlussfilter für das, was Sie möchten, und Ausschlussfilter für verrauschte Familien.
- Für Netze und Sidecars klicken Sie auf **Asset-Familie** um verwandte Texturen, XML, Material-Sidecars zu laden, Skelette und Metadaten nur bei Bedarf.
- Verwenden Sie **Gegenstandsfinder** für eine auf Name/Symbol/Kategorie basierende Suche, wenn der Archivpfad unbekannt ist.

### Körper und Gesichter finden

Nach dem Scan öffnen Sie **Körper- und Gesichtssuche**. Wählen Sie **Körper** oder **Flächen**, dann **Einzelne Assets** oder **Aussehensvarianten**. Suchen Sie nach Charakternamen, IDs oder Pfaden und grenzen Sie Ergebnisse nach Komponente, Familie und Zuordnungszustand ein.

**Verwendet von / Komponenten** verknüpft gemeinsam verwendete Meshes und Aussehensvarianten. **Direkte Dateien anzeigen** oder **Zugehörige Dateien anzeigen** öffnet die Auswahl im Archivbrowser zum Extrahieren oder Exportieren. Miniaturen werden beim Browsen geladen.

**Grundaussehen** wendet unterstützten Kontext an; vollständige Anpassungen werden nicht reproduziert. **Texturen nicht verfügbar** kennzeichnet eine reine Geometrievorschau. Integrierte Gesichter verwenden ihren Körper; nicht zugeordnete Modelle bleiben mit Nachweisen gelistet. Nach einer Archivaktualisierung muss die Suche erneut geöffnet werden.

| Ziel | Verwenden Sie | Notizen |
| --- | --- | --- |
| Suche ein Charakter- oder Gegenstandsmodell | Suche nach Dateistamm, Ordner oder Namen im Spiel; Verwenden Sie das **Artikelname** Spalte, wenn verfügbar. | Der Tooltip identifiziert direkte Namen und abgeleitete Navigationsnachweise, ohne eine zweite Tabellenspalte für die Konfidenz aufzuwenden. |
| Angeben, welches Duplikat aktiv ist | Lesen Sie die **Staat** Spalte. | **Aktiver Mod** ist die Ersatznutzlast, die derzeit ein Original übertrifft; **Schattiertes Original** oder **Schattierter Mod** bedeutet, dass eine andere Zeile mit demselben virtuellen Pfad Priorität hat. |
| Von einem Modell verwendete Texturen finden | Wählen Sie das Modell aus und klicken Sie auf **Asset-Familie**. | Gelöst bedeutet, dass die App einen Archiveintrag gefunden hat; Teilweise bedeutet, dass Metadaten vorhanden sind, aber einige Texturdecodierungen oder Archivdaten unvollständig sind. |
| Geräteplatzierung überprüfen | Oeffnen **Platzierung & Animationen**. | Bereiten Sie das Ziel und den Ersatz vor, vergleichen Sie deren Platzierung und Animation und überprüfen Sie dann die genauen Dateien vor dem Export. |
| Materialwerte finden | Suchen Sie nach `.pac_xml`, `.pam_xml`, `.pamlod_xml`, oder `.pami` Sidecars. | Die Begleitdatei und ihre Asset-Familie als schreibgeschützten Kontext prüfen. Mesh-Editor bietet experimentelles Leuchten, Transluzenz und Shader-Experimente für unterstützte Teile mit erfassten Materialabhängigkeiten. |
| Eine ausgewählte Datei verstehen | Oeffnen **Einzelheiten**. | Zu den Details gehören Paket, Roh-/gespeicherte Größe, Komprimierung, Vorschaudiagnose, lesbare Zeichenfolgen und Importzusammenfassungen. |

### Geänderte Duplikate und aktive Zeilen

- Wenn Original- und modifizierte Pakete denselben virtuellen Pfad enthalten, hält der Browser beide Zeilen sichtbar, sodass Sie genau überprüfen können, was vorhanden ist.
- **Aktiver Mod** und **Aktives Original** markieren Sie die Zeile, die derzeit für diesen virtuellen Pfad gewinnt. **Beschattet** Zeilen haben niedrigere Priorität. **Mod hinzugefügt** bedeutet, dass die Datei nur in einem Mod-Paket vorhanden ist.
- Verwenden Sie dies, bevor Sie Dateien extrahieren oder ersetzen, damit Sie wissen, ob Sie Originalspieldaten oder einen DMM/Mod-Manager-Ersatz vor sich haben.

### Extrahieren oder weitergeben

- **Auswahl exportieren** ist der sicherste Pfad für eine kleine Anzahl von Dateien.
- **Alle exportieren** oder die gefilterte Extraktion ist nützlich, nachdem Sie überprüft haben, dass der Filter genau Ihren Erwartungen entspricht.
- Extrahieren Sie bei Bedarf unterstützte DDS/Bilder und öffnen Sie anschließend direkt das zugehörige Texturwerkzeug. Archiv-Browser hält die Texturverarbeitung von seiner normalen Aktionsfläche fern.

Archiv-Patches werden absichtlich vom normalen Durchsuchen getrennt. Patch-Aktionen werden nur für unterstützte Formate angezeigt und verwenden eine explizite Bestätigung sowie Sicherung/Wiederherstellung, sofern verfügbar.

### Referenzen

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/README.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-zh-Hant)
