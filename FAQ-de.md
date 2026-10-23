# Häufige Fragen

[⌂ Startseite](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [☰ Dokumentationsübersicht](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-de) · [🌐 Sprache](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<a id="faq"></a>

**Muss ich einen DDS-Konverter installieren?** Nein. CDMW-Pakete **cd-texture-dx.exe** und es für alle DDS-Vorschau- und Neuaufbau-Workflows verwenden.

**Soll ich jede Textur hochskalieren?** Nein. Beginnen Sie mit sichtbaren Farben, Benutzeroberflächen oder emittierenden Texturen. Normalen, gepackte Masken, Vektoren, Höhenkarten und Verschiebungskarten sollten normalerweise zuerst erhalten bleiben, es sei denn, Sie kennen die Familie.

**Wann sollte ich Texture Replacement verwenden?** Verwenden Sie es für einmalig bearbeitete PNG/DDS Ersatz. Verwenden Sie Texture Workflow für die Batch-Neuerstellung oder Batch-Hochskalierung eines losen DDS-Baums.

**Was ist das sicherste erste Backend?** Verwenden Sie **Deaktiviert** Zuerst, um Pfade und DDS-Neuaufbauverhalten zu beweisen. Dann testen Sie direkt **Real-ESRGAN NCNN** oder einem bekanntermaßen guten **chaiNNer** Kette auf einer kleinen Teilmenge.

**Warum haben sich die Ausgabehelligkeit oder -details geändert?** Upscale-Modelle und Korrekturmodi können Luminanz, Kontrast, Alpha oder Details verschieben. Vergleichen Sie mit dem Original, testen Sie ein anderes Modell, reduzieren Sie aggressive Einstellungen oder versuchen Sie es mit der Source Match-Korrektur für sichtbare Texturen.

**Kann die App Archive direkt patchen?** Nur für unterstützte Workflows. Normales Durchsuchen, Vorschau und Extrahieren sind schreibgeschützt; Patch-Aktionen erfordern eine explizite Bestätigung und nutzen die Sicherungs-/Wiederherstellungsunterstützung, sofern implementiert.

**Wo werden die Einstellungen gespeichert?** Die Konfigurationsdatei und der Cache werden neben der ausführbaren Datei oder dem Auschecken der lokalen Quelle gespeichert. Siehe [Einstellungen, Dateien und Abhaengigkeiten](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-de#profile_settings).

**Warum findet die Suche mein Thema nicht?** Versuchen Sie Funktionsnamen, Registerkartennamen, Dateitypen, Feldbeschriftungen oder Symptome wie `natives DDS`, `Helligkeit`, `Normal`, `Archiv`, `Profil`, oder `mod-ready`.

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/FAQ) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-zh-Hant)
