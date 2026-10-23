# Risoluzione dei problemi e limiti

[⌂ Casa](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [☰ Indice della documentazione](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-it) · [🌐 Lingua](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<a id="troubleshooting"></a>

- **Mancante helper DDS nativo**: anteprima DDS e ricostruzione interrotta con un errore esplicito del backend nativo. Controlla che `cd-texture-dx.exe` è stato inserito nel pacchetto accanto all'app.
- **Modelli NCNN mancanti**: l'NCNN diretto richiede un eseguibile valido e una corrispondenza `.param` / `.bin` .
- **Nessun output PNG corrispondente**: se il backend selezionato non produce output PNG utilizzabile, la ricostruzione DDS non ha nulla da convertire.
- **Percorsi chaiNNer errati**: i percorsi della catena codificati possono far sì che la catena legga o scriva nella directory sbagliata.
- **Deriva della luminosità o dei dettagli**: confronta attentamente gli output, testa un altro modello o modifica la correzione post diretta-NCNN.
- **Limiti anteprima archivio**: layout DDS insoliti e scansioni di archivi molto grandi sono ancora i casi migliori.
- **Tecnico texture**: la gestione preserve-first è ancora l'impostazione predefinita più sicura per normali, maschere, canali compressi, vettori e altre mappe sensibili alla precisione.

## Report a Problem

Report a Problem si trova sotto Sostienimi nella barra laterale e anche in Aiuto. Includi versione installata, azione esatta, passaggi di riproduzione, risultato previsto ed effettivo e configurazione pertinente del gioco o del gestore. Prepara e controlla bozza diagnostica e schermate prima di inviare. I rapporti vanno in una casella privata separata; mantieni privati i collegamenti alle prove.

### Riferimenti

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#privacy-and-support)
- [SECURITY.md](https://github.com/Ratty123/CDMW-Full/blob/main/SECURITY.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-zh-Hant)
