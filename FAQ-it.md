# Domande frequenti

[⌂ Casa](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [☰ Indice della documentazione](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-it) · [🌐 Lingua](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<a id="faq"></a>

**Devo installare un convertitore DDS?** No. Pacchetti CDMW **cd-texture-dx.exe** e utilizzarlo per tutte le anteprime DDS e ricostruire i flussi di lavoro.

**Devo eseguire l'upscaling di ogni texture?** No. Inizia con colori visibili, interfaccia utente o texture emissive. Normali, maschere compresse, vettori, mappe di altezza e mappe di spostamento dovrebbero in genere rimanere per prime a meno che tu non conosca la famiglia.

**Quando dovrei usare Texture replacer?** Utilizzalo per sostituzioni PNG/DDS modificate una tantum. Utilizza Texture Workflow per la ricostruzione in batch o l'upscaling in batch di un albero DDS sciolto.

**Qual è il primo backend più sicuro?** Usa **Disabilitato** prima per dimostrare i percorsi e il comportamento di ricostruzione DDS. Quindi prova prima direttamente **Real-ESRGAN NCNN** o un'estrazione nota **chaiNNer** catena su un piccolo sottoinsieme.

**Perché la luminosità o i dettagli dell'output sono cambiati?** I modelli di alto livello e le modalità di correzione possono modificare luma, contrasto, alfa o dettaglio. Confronta con l'originale, prova un modello diverso, riduci le impostazioni aggressive o prova la correzione della corrispondenza della fonte per le texture visibili.

**La patch dell'app può essere archiviata direttamente?** Solo per flussi di lavoro supportati. La navigazione ordinaria, l'anteprima e l'estrazione sono di sola lettura; le azioni della patch richiedono una conferma esplicita e utilizzano il supporto di backup/ripristino dove implementato.

**Dove sono archiviate le impostazioni?** Il file di configurazione e la cache sono archiviati accanto all'eseguibile o al checkout della sorgente locale. Vedi [Impostazioni, file e dipendenze](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-it#profile_settings).

**Perché la ricerca non trova il mio argomento?** Prova nomi di funzioni, nomi di schede, tipi di file, etichette di campo o sintomi come `nativo DDS`, `Luminosità`, `normale`, `archivio`, `profilo`, o `modelli predisposti per la modifica`.

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/FAQ) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-zh-Hant)
