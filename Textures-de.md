# Texturen

[⌂ Startseite](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [☰ Dokumentationsübersicht](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-de) · [🌐 Sprache](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Dokumentationsübersicht</summary>

- [Texturen](#workflow_overview)
- [Textur-Workflow-Anleitungen](#texture_workflow_guides)
- [Texturen: Bearbeiten](#texture_editor)
- [Texturen: Ersetzen](#replace_assistant)
- [Texturen: Umfaerben](#texture_recolor)
- [Prüfen und exportieren](#compare_review)
- [Workflow-Profile](#workflow_profiles)
- [Geordnete Regeln](#workflow_rules)
- [Gefundene Dateien](#workflow_matched_files)
- [DDS-Ausgabe und Staging](#dds_output)
- [Hochskalierung und Backends](#upscaling_backends)
- [Planerprofile](#workflow_planner_profiles)
- [Planerpfade](#workflow_planner_paths)

</details>

<a id="workflow_overview"></a>

## Texturen

**Texturen** behält dieselben Dokumente, Ebenen, den Verlauf, die Auswahl und die Bindungen an Original-DDS-Dateien in Bearbeiten, Ersetzen, Umfaerben und Hochskalieren bei.

- **Bearbeiten**: Bilder hinzufügen oder ein vorhandenes Projekt öffnen, dann den Ebeneneditor verwenden.
- **Ersetzen**: Öffnen Sie einen Ordner mit extern bearbeiteten PNG/DDS-Dateien, ordnen Sie Originale automatisch zu und erstellen Sie eine Mod. Ordner neu laden aktualisiert den Stapel; Auswahl entfernen und Alles loeschen verwalten ihn, ohne jede Datei zu bearbeiten.
- **Umfaerben**: Mod-Ordner oder ZIP hinzufügen, Textur- oder unterstützte Materialfarbziele auswählen und eine Vorlage prüfen.
- **Hochskalieren**: Konfigurierten Original-DDS-Stammordner scannen oder aktuelle Assets verwenden, Ausgabepfade, Profile, Regeln und Backend einstellen und die Richtlinie prüfen.
- **Prüfen und exportieren**: Export bearbeiteter Bilder, Ersetzungszuordnungen, Umfärbungspakete oder Hochskalierungsausgabe auswählen. Mehrdeutige Originale müssen ausdrücklich zugeordnet werden.

Stapelaufträge bereiten ihre Ausgabe vor und übernehmen sie erst nach Erfolg. Bei Abbruch oder Fehler bleibt die vorherige Ausgabe erhalten. Diese Exportwege ändern weder Quellmods noch Spielarchive.

<a id="texture_workflow_guides"></a>

## Textur-Workflow-Anleitungen

### DDS ohne Hochskalierung neu erstellen

1. Eingestellt **Original-DDS-Stamm**, **PNG-Stamm**, und **Ausgabe-Stamm**. Der mitgelieferte native DDS-Helfer wird automatisch ausgewählt.
1. Backend festlegen auf **Deaktiviert**.
1. Bearbeitete PNG-Dateien unter **PNG-Stamm** unter Verwendung übereinstimmender relativer Pfade.
1. Verwenden Sie **Scannen**, dann **Vorschau Policy**, dann **Starten**.

### Direkter NCNN-Upscale-Test

1. Konfigurieren Sie die ausführbare NCNN-Datei und den Modellordner.
1. Beginnen Sie nur mit Farbe/Benutzeroberfläche/emittierendem Inhalt oder weisen Sie den Dateien, die Sie testen möchten, genaue Pfadregeln zu.
1. Verwenden Sie einen bescheidenen Kachelwert, wenn der VRAM begrenzt ist. Wenn das Backend fehlschlägt, verringern Sie die Kachelgröße, bevor Sie Modelle ändern.
1. Im Vergleich überprüfen und erst dann den Filter erweitern.

### Verwenden Sie Profile für einen gemischten Ordner.

1. Erstellen oder duplizieren Sie Workflow-Profile für sichtbare Farben, nur zur Beibehaltung technischer Karten und alle speziellen DDS-Ausgabeanforderungen.
1. Fügen Sie weitreichende globale Regeln für allgemeine Suffixfamilien oben hinzu.
1. Verwenden Sie **Gefundene Dateien** um genaue Pfadregeln für Ausnahmen im unteren Bereich zu erstellen.
1. Oeffnen **Vorschau Policy** und bestätigen Sie die letzte Aktionsspalte vor der Ausführung.

<a id="texture_editor"></a>

## Texturen: Bearbeiten

**Texturen > Bearbeiten** bietet Ebenen, Masken, Auswahlen, Kanalsperren, Pinsel, Klonen/Heilen, Verwischen, Schärfen und Weichzeichnen.

Beim Wechsel zu Umfärben oder Hochskalieren bleiben Sitzungen, Verlauf, Original-DDS und Zielzuordnungen erhalten. Verwenden Sie **Prüfen und exportieren** für DDS-, PNG-, Projekt- oder Ersetzungspaketausgabe. Übergaben an Icon Creator bleiben verfügbar. Einschränkungen für technische Maps gelten weiterhin.

<a id="replace_assistant"></a>

## Texturen: Ersetzen

Oeffnen **Texturen > Ersetzen**. **Ordner öffnen** ersetzt den gemeinsamen Texturauftrag durch PNG/DDS-Dateien aus einem Ordner und seinen Unterordnern. **Ordner neu laden** liest diesen Ordner nach externen Änderungen erneut ein; **Dateien hinzufuegen** fügt Dateien hinzu. Abgebrochene, fehlgeschlagene oder leere Ordnerimporte behalten den aktuellen Stapel bei.

Wählen Sie Zeilen für **Auswahl entfernen**, oder verwenden Sie **Alles loeschen**. Kontrollkästchen bestimmen, welche Dateien exportiert werden. Vor dem Schließen vorhandener Editordokumente wird einmal nachgefragt; Quelldateien und frühere Pakete bleiben erhalten.

Unter **Originale automatisch zuordnen**, wählen Sie **Spielarchive** um das geladene Archiv abzugleichen, oder **Lokaler DDS-Ordner** und **Ordner auswählen...** um einen Ordner samt Unterordnern abzugleichen. Klicken Sie auf **Automatisch zuordnen** nach dem Hinzufügen von Originalen erneut. Die **Ausgewählte Datei** Zeile bietet **Lokale DDS auswählen...** und **Archiv-DDS auswählen...** um einer Ersetzung ein Original zuzuweisen.

Klären Sie fehlende oder mehrdeutige Originale, wählen Sie ein Paketprofil und erstellen Sie ein loses Ersetzungspaket. Importierte Dateien werden nicht im Editor geöffnet. **Im Editor öffnen** öffnet gezielt eine Textur; ihre aktuellen Änderungen bleiben für die Paketerstellung verfügbar.

<a id="texture_recolor"></a>

## Texturen: Umfaerben

**Texturen > Umfaerben** akzeptiert einen losen Mod-Ordner oder eine ZIP-Datei. Die Ziele erscheinen in der gemeinsamen Asset-Liste.

Vorlage und Ziele auswählen, die Farbwirkung auf der gemeinsamen Zeichenfläche prüfen und bearbeitbare Texturen bei Bedarf unter Bearbeiten öffnen. Aktuelle Dokumentänderungen fließen in Umfärbungsvorschau und Export ein. Materialfarbziele behalten ihre Begleitdateizuordnung.

Verwenden Sie **Prüfen und exportieren > Umfärbungspaket** zum Auswählen von Managerprofilen und Ausgabe. Quellen bleiben unverändert; erfolglose Aufträge behalten die vorherige Ausgabe.

<a id="compare_review"></a>

## Prüfen und exportieren

**Prüfen und exportieren** verwendet die ausgewählten Assets und den aktuellen Dokumentstand.

- **Bearbeitete Textur**: DDS oder PNG exportieren oder das Ebenenprojekt speichern.
- **Ersetzungszuordnungen**: öffnet den Reiter Ersetzen zum Importieren von Ordnern, Zuordnen von Originalen und Erstellen von Paketen. Wählen Sie mehrdeutige Zuordnungen ausdrücklich aus.
- **Umfärbungspaket**: Managerprofil und Ausgabeort für die aktuelle Umfärbungsvorlage auswählen.
- **Hochskalierungspaket**: Stapelfortschritt und Ausgabeeinstellungen prüfen.

Die gemeinsame Zeichenfläche bietet Original- und geteilte Ansichten. Exportergebnisse bleiben beim Moduswechsel verfügbar; fehlgeschlagene oder abgebrochene Stapelaufträge behalten frühere nutzbare Ausgaben.

<a id="workflow_profiles"></a>

## Workflow-Profile

<details>
<summary>Workflow-Profile</summary>

**Workflow-Profile** sind wiederverwendbare benannte Override-Sets. Sie werden durch geordnete Regeln zugewiesen und überschreiben nur die von Ihnen ausgefüllten Felder. Leere Felder erben die aktuellen globalen Workflow-Einstellungen.

### Ausgewählte Profilfelder

- **Name**: Anzeigename, der in der Regeltabelle verwendet wird und Tabelle mit übereinstimmenden Dateien.
- **Aktion**: Erzwingen Sie einen Aktionsmodus für übereinstimmende Dateien. `Planer erben` lässt den Planer entscheiden; `Hochskalieren und dann neu aufbauen`, `Aus PNG neu erstellen`, `Behalten Original`, und `Überspringen` Dieses Ergebnis erzwingen.
- **DDS-Format / DDS-Größe / Mipmaps**: Optionale DDS-Ausgabeüberschreibungen, die angewendet werden, nachdem die Datei abgeglichen wurde.
- **Direktes NCNN-Modell/Skalierung/Kachel / Zusätzliche Argumente / Nachkorrektur**: optionale Direct-NCNN-Überschreibungen pro Datei. Diese sind nur wichtig, wenn das ausgewählte Backend direkt ist **Real-ESRGAN NCNN**.

### Starterprofile

- **Starter-Farbe/Albedo**: Batch-Upscale-Basislinie für sichtbare Farbstiltexturen.
- **Starter normal**: Preserve-First-Basislinie für Normalkarten.
- **Starter-Höhe/Verschiebung**: Preserve-First-Basislinie für skalare Höhen-/Verschiebungskarten.
- **Starter Spiegelnd**: Preserve-First-Basislinie für spiegelartige Skalarmasken.

Die Starter sind als vernünftige Standardwerte gedacht, nicht als universelle „beste“ Antworten. Wenn eine Dateifamilie wirklich durch einen Neuaufbau oder direktes NCNN gepusht werden sollte, duplizieren Sie den Starter und erstellen Sie eine aggressivere Variante.

</details>

<a id="workflow_rules"></a>

## Geordnete Regeln

<details>
<summary>Geordnete Regeln</summary>

**Geordnete Regeln** werden von oben nach unten ausgewertet mit **Letzte Übereinstimmung gewinnt**. Regeln für exakte Pfade und Glob-Muster verwenden dieselbe Liste.

### Ausgewählte Regelfelder

- **Aktiviert**: deaktivierte Regeln bleiben in der Liste, werden aber ignoriert.
- **Treffer**: `Glob-Muster` entspricht Basisnamen oder relativen Pfadmustern; `Genauer Pfad` Zielt auf einen genauen Verwandten Pfad.
- **Muster**: der Glob oder exakte relative Pfad zum Abgleich.
- **Workflow-Profil**: Weist eines der oben genannten wiederverwendbaren Workflow-Profile zu.
- **Semantik**: Optionale manuelle Semantik Überschreibung wie zum Beispiel `normal:normal` oder `height:displacement`.
- **Planerprofil**: optionale Überschreibung des Verarbeitungsprofils, die Planerannahmen wie bevorzugte Komprimierung, Farbraum und Beibehaltungsverhalten ändert. Siehe [Planerprofile](https://github.com/Ratty123/CDMW-Full/wiki/Textures-de#workflow_planner_profiles).
- **Farbraum**: optionale Überschreibung des Farbraums auf Regelebene.
- **Alpha-Richtlinie**: optionale Überschreibung der Alpha-Verarbeitung auf Regelebene.
- **Planerpfad**: optionale Pfadüberschreibung, die dem Planer mitteilt, welche Zwischenroute er bevorzugen soll. Siehe [Planerpfade](https://github.com/Ratty123/CDMW-Full/wiki/Textures-de#workflow_planner_paths).

### Autoren-Notizen

- Breite Familienregeln oben und einmalige Korrekturen für exakte Pfade unten platzieren.
- Verwenden Sie die [Gefundene Dateien](https://github.com/Ratty123/CDMW-Full/wiki/Textures-de#workflow_matched_files) Tabelle, wenn Sie ausgewählte Zeilen schnell in Zuweisungsregeln für genaue Pfade umwandeln möchten.
- Wenn Sie nicht sicher sind, überprüfen Sie das Ergebnis in **Vorschau Policy** vor der Ausführung **Starten**.

</details>

<a id="workflow_matched_files"></a>

## Gefundene Dateien

<details>
<summary>Gefundene Dateien</summary>

**Gefundene Dateien** ist eine Live-Tabelle für den aktuellen Workflow-Match-Satz: DDS-Dateien unter **Original-DDS-Stamm** die auch mit dem aktuellen Ordner-/Dateifilter übereinstimmen.

### Spalten

- **Pfad**: Relativer Pfad innerhalb des aktuellen Original-DDS-Stammverzeichnisses.
- **Semantik**: aktuell abgeleiteter oder überschriebener semantischer Typ/Subtyp.
- **Regel**: die letzte übereinstimmende geordnete Regel.
- **Arbeitsablauf**: das zugewiesene Workflow-Profil, falls vorhanden.
- **DDS-Ausgabe**: Zusammenfassung der effektiven DDS-Ausgabeüberschreibung.
- **NCNN**: Zusammenfassung der effektiven direkten NCNN für diese Datei.
- **Aktion**: endgültige geplante Aktion, nachdem Planer, Regel, Profil, Backend und Sicherheitslogik kombiniert wurden.

**Profil zuweisen** erstellt neue Regeln für den genauen Pfad für die ausgewählten Zeilen. Da es sich bei geordneten Regeln um Siege im letzten Spiel handelt, werden diese einmaligen Zuweisungsregeln am Ende der aktuellen Regelliste angehängt.

</details>

<a id="dds_output"></a>

## DDS-Ausgabe und Staging

<details>
<summary>DDS-Ausgabe und Staging</summary>

**DDS-Ausgabe** Definiert die globalen Wiederherstellungsstandardwerte für Dateien, die keine Workflow-Profil-Überschreibung erhalten.

- **Format**: Passen Sie das ursprüngliche DDS an oder erzwingen Sie ein unterstütztes natives DDS-Format.
- **Groesse**: Neuaufbau auf PNG-Größe, Original-DDS-Größe oder eine benutzerdefinierte Größe.
- **Mipmaps**: Behalten Sie die ursprüngliche Anzahl bei, generieren Sie eine vollständige Kette, verwenden Sie einen einzelnen MIP oder erzwingen Sie eine benutzerdefinierte Anzahl.
- **DDS-Staging**: Bei Aktivierung mit einem Hochskalierungs-Backend konvertiert die App zunächst übereinstimmende DDS-Dateien in ein Staging-PNG-Stammverzeichnis, bevor das Backend ausgeführt wird.

Workflow-Profile können diese pro Datei überschreiben. Aus diesem Grund sollte die DDS-Ausgabe als die globale Standardebene betrachtet werden, nicht immer als das Endergebnis.

</details>

<a id="upscaling_backends"></a>

## Hochskalierung und Backends

<details>
<summary>Hochskalierung und Backends</summary>

Die App unterstützt drei High-Level-Modi in **Hochskalierung**.

- **Deaktiviert**: Kein hochwertiges Backend. Der Workflow kann DDS weiterhin aus vorhandenen PNG-Eingaben neu erstellen.
- **Real-ESRGAN NCNN**: direktes In-App-Backend mit globalem Modell, Skalierung, Kachel, zusätzlichen Argumenten, Wiederholungs-/Fallback-Verhalten und optionaler Nachkorrektur.
- **chaiNNer**: externes kettenbasiertes Backend. Die Kette bleibt die Quelle der Wahrheit für das, was tatsächlich passiert.

### Wichtige Hinweise

- Direct-NCNN-Überschreibungen pro Datei gelten nur, wenn das ausgewählte Backend direkt ist **Real-ESRGAN NCNN**.
- Automatische Texturregeln und Planerverhalten sind auch dann noch wichtig, wenn ein hochwertiges Backend aktiviert ist.
- **Ausfuehrungszusammenfassung** ist die schreibgeschützte Preflight-Ansicht für aktuelle Quellen, Backend, Texturvoreinstellungen und Exportverhalten.
- **Vorschau Policy** ist die Planansicht pro Datei für den aktuellen Workflow-Match-Satz.

</details>

<a id="workflow_planner_profiles"></a>

## Planerprofile

<details>
<summary>Planerprofile</summary>

**Planerprofil** ist ein Low-Level-Verarbeitungsprofil, das vom Planer verwendet wird. Es beeinflusst das bevorzugte Texturformat, den Farbraum, die Alpha-Richtlinie, den MIP-Hinweis, die zulässigen Pfadtypen und das „Zuerst bewahren“-Verhalten.

- `color_default`: sichtbare Farbtexturen. Bevorzugt sRGB-fähige Farbverarbeitung und Farbstil-MIP-Behandlung.
- `color_cutout_alpha`: sichtbare Texturen mit ausgeschnittenem Alpha, wobei die Alphaabdeckung sorgfältiger beibehalten werden sollte.
- `ui_alpha`: Sichtbare Texturen im UI-Stil mit Alpha.
- `normal_bc5`: normale Karten. Linear, BC5-orientiert, Erhaltung zuerst.
- `scalar_bc4`: generische Einzelkanal-Skalar-/Maskendaten. Linear, BC4-orientiert, zuerst erhalten.
- `scalar_high_precision_bc4`: geeignete skalare technische Karten, die den hochpräzisen technischen Pfad anstelle des generischen sichtbaren PNG-Pfads verwenden können.
- `packed_mask_preserve_layout`: Masken und Antwortkarten für gepackte Kanäle. Zuerst beibehalten, um Kanaldrift zu vermeiden.
- `premultiplied_alpha_review_required`: vormultiplizierter Alpha-Inhalt, der manuell überprüft werden sollte.
- `float_or_vector_preserve_only`: Gleitkomma-, Vektor- oder andere präzisionsempfindliche technische Daten, die nur erhalten bleiben sollten.

In der Praxis verwenden Sie Workflow-Profile für das benutzerorientierte Stapelverhalten und Planerprofile nur, wenn Sie die technischen Annahmen des Planers für eine übereinstimmende Datei oder Dateifamilie ausdrücklich ändern müssen.

</details>

<a id="workflow_planner_paths"></a>

## Planerpfade

<details>
<summary>Planerpfade</summary>

**Planerpfad** wählt die Zwischenroute, die der Planer für eine übereinstimmende Datei bevorzugen sollte.

- `visible_color_png_path`: PNG-Pfad für sichtbare Farben: allgemeine 8-Bit-Bildzwischenstufe für farbähnliche Texturen.
- `technical_preserve_path`: Technischer Erhaltungspfad: lässt die Original-DDS unverändert, weil dem aktuellen Ablauf für diese Textur nicht vertraut wird.
- `technical_high_precision_path`: Technischer Hochpräzisionspfad: verwendet hochbittiefe PNG-Zwischendaten für geeignete skalare technische Texturen statt des allgemeinen Pfads für sichtbare Farben.

### Backend-Verhalten

- **Backend deaktiviert**: Pfad mit sichtbarer Farbe wird aus aktuellen PNG-Eingaben neu erstellt. Der hochpräzise Pfad kann aus gültigen PNG-Daten mit hoher Bittiefe neu erstellt werden, sofern vorhanden.
- **Direktes Real-ESRGAN NCNN**: sichtbarer Farbpfad wird unterstützt. Der technische Hochpräzisionspfad wird in der aktuellen Tranche nicht unterstützt, daher hat die Beibehaltung des Verhaltens Vorrang, wenn dieser Pfad ausgewählt wird.
- **chaiNNer**: In der aktuellen Tranche wird nur dem Pfad für sichtbare Farben vertraut. Technische Konservierungs-/Hochpräzisionspfade bleiben zuerst erhalten.

Verwenden Sie Planerpfad-Überschreibungen sorgfältig. Technische Texturen erzwingen `visible_color_png_path` wird absichtlich als Option mit höherem Risiko behandelt.

</details>

### Referenzen

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/texture_workflow/README.md)
- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/replace_assistant/README.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Textures) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Textures-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Textures-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Textures-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Textures-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Textures-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Textures-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Textures-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Textures-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Textures-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Textures-zh-Hant)
