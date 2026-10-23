# Fehlerbehebung und Grenzen

[⌂ Startseite](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [☰ Dokumentationsübersicht](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-de) · [🌐 Sprache](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<a id="troubleshooting"></a>

- **Nativer DDS-Helfer fehlt**: DDS-Vorschau und Neuaufbau stoppen mit einem expliziter Native-Backend-Fehler. Überprüfen Sie Folgendes: `cd-texture-dx.exe` wurde neben der App gepackt.
- **Fehlende NCNN-Modelle**: direktes NCNN erfordert eine gültige ausführbare Datei und Übereinstimmung `.param` / `.bin` Modelle.
- **Keine passenden PNG-Ausgaben**: Wenn das ausgewählte Backend keine verwendbare PNG-Ausgabe erzeugt, muss bei der DDS-Neuerstellung nichts konvertiert werden.
- **Falsche Kettenpfade**: Hartcodierte Kettenpfade können dazu führen, dass die Kette aus dem falschen Verzeichnis liest oder in das falsche Verzeichnis schreibt.
- **Helligkeits- oder Detaildrift**: Ausgaben sorgfältig vergleichen, ein anderes Modell testen oder direkte NCNN-Nachkorrektur ändern.
- **Archivvorschau-Grenzwerte**: ungewöhnliche DDS-Layouts und sehr große Archivscans sind immer noch Best-Effort-Fälle.
- **Technisch Texturen**: Die Preserve-First-Behandlung ist immer noch die sicherere Standardeinstellung für Normalen, Masken, gepackte Kanäle, Vektoren und andere präzisionsempfindliche Karten Karten.

## Report a Problem

Report a Problem befindet sich unter Unterstützen Sie mich in der Seitenleiste und auch unter Hilfe. Nenne installierte Version, genaue Aktion, Schritte zur Wiederholung, erwartetes und tatsächliches Ergebnis sowie relevante Spiel- oder Managereinstellungen. Bereite Diagnoseentwurf und Screenshots vor und prüfe sie vor dem Senden. Berichte gehen in einen separaten privaten Posteingang; halte Beweislinks privat.

### Referenzen

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#privacy-and-support)
- [SECURITY.md](https://github.com/Ratty123/CDMW-Full/blob/main/SECURITY.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-zh-Hant)
