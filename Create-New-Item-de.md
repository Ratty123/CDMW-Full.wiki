# Neuen Gegenstand erstellen

[⌂ Startseite](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [☰ Dokumentationsübersicht](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-de) · [🌐 Sprache](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Dokumentationsübersicht</summary>

- [Vorlage](#new_item_studio-1)
- [Identität](#new_item_studio-2)
- [Modell und Platzierung](#new_item_studio-3)
- [Statistiken und Preise](#new_item_studio-4)
- [Effekte & Vorteile](#new_item_studio-5)
- [Verteilung](#new_item_studio-6)
- [Ausgabe](#new_item_studio-7)
- [Fehlerbehebung](#new_item_studio-8)

</details>

<a id="new_item_studio"></a>

**Neuen Gegenstand erstellen** Erstellt eine separate Geräteidentität aus einer gelieferten Vorlage.

1. **Vorlage**: Suche nach internen Namen, Gegenstandsschlüsseln, Ausrüstungstypen oder einem beliebigen verfügbaren Namen in der Spielsprache. In der Tabelle werden englische Namen angezeigt, sofern verfügbar.
1. **Identität**Behalten Sie die zugewiesenen IDs bei oder wählen Sie „Manuell“. Englische Namen sind erforderlich; Bei fehlenden Einträgen in der Elementsprache wird auf Englisch zurückgegriffen.
1. **Modell und Platzierung**: Behalten Sie die Vorlage bei oder importieren Sie glTF, GLB, OBJ, DAE, FBX oder einen ZIP. FBX benötigt den konfigurierten Konverter. Überprüfen Sie Platzierung, Materialien, Varianten, Farbstoffe und das Symbol.
1. **Statistiken und Preise**: Rohspielwerte mit der Vorlage vergleichen. Erweiterte Statistikänderungen bleiben experimentell.
1. **Effekte & Vorteile**: Wählen Sie spielrelevante Perks getrennt von visuellen Effekten. Standardmäßig sind höchstens vier Perks erlaubt; fünf bis acht erfordern den experimentellen Modus. Übernehmen Sie die vorbereitete Effektplatzierung, bevor Sie den Plan erstellen.
1. **Verteilung**: Prüfen Sie Händler, Herstellungsrezepte, unterstützte Belohnungsquellen und Gegenstandsgruppen. Gespeicherte Verteilungswege fließen in den endgültigen Plan ein.
1. **Ausgabe**: Plan erstellen liest nur Daten. Exportieren Sie ein Mod-Paket oder prüfen und bestätigen Sie eine Overlay-Installation. Neues Item erstellen installiert nicht in die mitgelieferten Archive.

Gültige Vorlagen-Sockets bleiben erhalten. Die Übertragung von Rüstungsgewichten benötigt eine kompatible Vorlage oder einen verifizierten Körper als Quelle; deaktivieren Sie die Vorlagenphysik und prüfen Sie die Warnungen unter Plan erstellen. Jeder Mesh-Abschnitt ist auf 65,535 Vertices begrenzt. Färbungen importierter Modelle sind standardmäßig ausgeschaltet.

Installierte Overlays entfernt eine ausgewählte CDMW-Installation und erhält die übrigen. Konflikte in gemeinsam genutzten Dateien und Rezeptabhängigkeiten können das Entfernen verhindern.

Mods zusammenführen schreibt ein separates DMM-Paket aus kompatiblen Mod-Ordnern. Konflikte verhindern den Export. Verwenden Sie das zusammengeführte Paket anstelle seiner Quellpakete.

Mods auf Spielupdates prüfen vergleicht gespeicherte Originaldateien mit dem aktuellen Spiel. Prüfen Sie Konflikte, bevor Sie ein separates aktualisiertes DMM-Paket schreiben; Quell-Mods und Spieldateien bleiben unverändert.

Effekte dienen als angenäherte Vorschau und fügen keinen Elementarschaden hinzu. Ein erfolgreicher Build oder Spielstart bestätigt weder das Ausrüsten noch Aussehen, Werte oder Verhalten in einem Spielstand.

<a id="new_item_studio-1"></a>

## Vorlage

Beginne mit einer Vorlage derselben Ausrüstungsfamilie. Behalte für einen ersten Test deren Originalmodell, vergib einen Namen, wähle einen unterstützten Händlerweg und baue ein separates Paket. So prüfst du Identität und Verteilung, bevor du importierte Geometrie, Materialien oder Effekte hinzufügst.

<a id="new_item_studio-2"></a>

## Identität

Name und Beschreibung bestimmen, was Spieler sehen. Automatische technische Kennungen vermeiden bekannte Kollisionen; Manuell ist eine erweiterte Wahl. Ein anderer Mod-Ordnername ändert Paketmetadaten, nicht die Gegenstandsidentität. Beim Aktualisieren eines vorhandenen unabhängigen Pakets muss dessen gewählte Paketidentität ausdrücklich erhalten bleiben.

<a id="new_item_studio-3"></a>

## Modell und Platzierung

Importiere das Modell zusammen mit seinen referenzierten Texturen. FBX verwendet die konfigurierte Blender-Programmdatei. Prüfe jedes Teil und jede Variante; Rüstungen benötigen kompatible Skin-Gewichte und eine unterstützte Vorlage oder einen Körperspender. Ein Abschnitt darf höchstens 65.535 Vertices enthalten. Eine funktionierende Vorschau allein belegt keine Exportkompatibilität.

Verschieben, Drehen und Skalierung wählen die Vorschaugriffe. Platzierungszahlen erlauben genaue Werte; Einheitlich skalieren erhält beim Ändern einer Achse die Proportionen. Prüfe Charakterreferenz, Größe und Anbringung aus mehreren Blickwinkeln. Wähle Platzierung anwenden vor Plan erstellen und erneut nach Änderungen am importierten Modell oder seiner Platzierung.

Das Aussehen gehört zur ausgewählten Modellvariante. Prüfe Materialien, Texturen, Leuchten, Transparenz und Symbol getrennt. Farbstoffe für importierte Modelle sind anfangs deaktiviert. Weiche Transparenz und gemalte Ausschnitte benötigen unterschiedliche Shader; überlappende transparente Flächen und nicht unterstützte Transmission können im Spiel anders aussehen. Beachte die Materialwarnungen im Plan.

<a id="new_item_studio-4"></a>

## Statistiken und Preise

Vergleiche Rohwerte vor einer Änderung mit der Vorlage. Preis- und Aufwertungsdaten sind vom Aussehen getrennt. Erweiterte Werte, zusätzliche Stufen und Boni sind experimentell; ein vom Editor akzeptierter Wert beweist nicht, dass das Spiel ihn wie beabsichtigt auswertet.

Stufe, Erforderliches Level und Max. Haltbarkeit übernehmen die Vorlage, bis sie geändert werden. Zurücksetzen stellt die Übernahme wieder her. Dies sind rohe Spielwerte; unbekannte Feldaufbauten sind deaktiviert und Auswirkungen im Spiel bleiben ungeprüft. Explizite Änderungen verwenden .cditem v2 und benötigen einen Leser mit Unterstützung für item.properties; Rezepte ohne diese Änderungen bleiben mit v1 kompatibel.

<a id="new_item_studio-5"></a>

## Effekte & Vorteile

Durchsuche die Effekte, filtere nach Kategorie oder zeitlichem Verhalten und prüfe den gewählten Effekt in der platzierten Vorschau. Prüfe Ebenen, Emitter und Anbringung und übernimm vorgemerkte Änderungen vor der Planung. Visuelle Effekte und spielerische Vorteile sind getrennt. Behalte die Standardgrenze von vier Vorteilen bei, sofern du nicht ausdrücklich die experimentelle höhere Grenze testest.

<a id="new_item_studio-6"></a>

## Verteilung

Lege fest, wie Spieler den Gegenstand erhalten: über einen unterstützten Händler, ein Rezept, eine Belohnung oder eine Gegenstandsgruppe. Prüfe Mengen, Preise, Zutaten und Abhängigkeiten. Rezept- und Belohnungsänderungen bleiben experimentell. Ein gültiger Gegenstandsdatensatz ohne funktionierenden Vergabeweg wird im normalen Spiel möglicherweise nie verfügbar.

<a id="new_item_studio-7"></a>

## Ausgabe

Wähle vor Plan erstellen den Manager, das Ziel und gegebenenfalls die Basis einer vorhandenen Mod. Lies die geplanten Ergänzungen, Abhängigkeiten, Warnungen und blockierenden Fehler. Änderungen an diesen Eingaben machen den Plan ungültig. Plan erstellen liest nur; Ordnerexport, Paketerstellung und Overlay-Installation sind getrennte Aktionen.

> [!WARNING]
> Mod-Ordner unterstützt CDUMM, JMM und je nach Build DMM sowie eine optionale ZIP. DMM wurde zum Testen mit einem aktualisierten Manager wieder aktiviert; die Erhaltung neuer Gegenstände und Texturen muss noch im Spiel geprüft werden. Ältere Builds sperren diesen Weg. Prüfe vor der Auswahl die installierten Versionen und Versionshinweise.

Zu vorhandenem Mod hinzufügen erweitert gezielt ein ausgewähltes Paket. Eingebundene Gegenstände in neue Mod aufnehmen kopiert unterstützte Gegenstände aus installierten Overlays in ein separates Paket. Prüfe alle enthaltenen Gegenstände und Archive und befolge die erzeugten Hinweise zum Ersetzen und Wiederherstellen, statt Quellpakete und kombiniertes Paket gleichzeitig zu aktivieren.

Independent item package schreibt ein portables .cditem-Autorenpaket, kein Spielarchiv. Füge es in Mod-Verwaltung hinzu, prüfe Änderungen anwenden und verwende den dokumentierten experimentellen Startweg. Die physische Installation ist eine getrennte erweiterte Aktion. Ungeklärte Besitzkonflikte, fehlende Abhängigkeiten und nicht unterstützte Module bleiben gesperrt.

<a id="new_item_studio-8"></a>

## Fehlerbehebung

Meldet Plan erstellen nicht übernommene Änderungen, kehre zum Modell- oder Effektschritt zurück und übernimm sie. Prüfe bei fehlenden Texturen die Importabhängigkeiten. Lies bei fehlenden Ausgabeoptionen die Anforderungen des gewählten Managers. Halte Originalmodell, Arbeitsdateien, exportiertes Paket und Installationsbeleg getrennt, damit die Wiederherstellung nicht von der Vorschau abhängt.

### Referenzen

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-zh-Hant)
