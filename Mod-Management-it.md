# Gestione delle mod

[⌂ Casa](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [☰ Indice della documentazione](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-it) · [🌐 Lingua](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Indice della documentazione</summary>

- [Gestione delle mod](#mod_management)
- [Retrofit/Repackage](#mod_package_retrofit)
- [Confezione e output delle mod](#mod_packaging)

</details>

<a id="mod_management"></a>

## Gestione delle mod

Aperto **Utilità > Gestione Mod** senza creare un articolo o leggere prima gli archivi Crea nuovo articolo.

- **Panoramica** mostra lo stato delle installazioni, le cartelle di archivi mancanti e le scorciatoie. **Mod installate** elenca le installazioni CDMW con anteprime dei modelli. **Oggetti indipendenti** installa pacchetti sperimentali .cditem.
- **Riconfeziona** converte cartelle o ZIP di mod per un gestore supportato e mostra i risultati nella stessa pagina.
- **Unisci mod** combina cartelle mod compatibili in un pacchetto separato. **Controlla i mod dopo gli aggiornamenti del gioco** confronta i dati sorgente registrati con il gioco corrente.
- **Recupero** offre azioni per ricostruire, riapplicare e ricominciare, e controlla le modifiche agli archivi originali prima di spostarle in un overlay.
- La rimozione e il ripristino richiedono revisione e conferma, quindi preservare il flusso di lavoro di backup e rollback esistente. L'anteprima non scrive negli archivi del gioco.

<a id="mod_package_retrofit"></a>

## Retrofit/Repackage

Aperto **Utilità > Gestione mod > Riconfeziona** per controllare e convertire cartelle o ZIP di mod esistenti per un gestore supportato.

- Apri la mod esistente, rivedi i file e i metadati rilevati e scegli il layout di destinazione desiderato.
- Scrivi il risultato riconfezionato come output separato anziché modificare gli archivi di gioco distribuiti.
- Utilizzare i metadati del gestore e il report della cartella generati per esaminare il risultato prima dell'installazione.

<a id="mod_packaging"></a>

## Confezione e output delle mod

L'app mantiene separati l'output del flusso di lavoro normale e il pacchetto pronto per la modifica in modo da poter esaminare i risultati prima di inserirli in un gestore mod.

- **Radice di uscita** è la normale cartella dei risultati DDS per Texture Workflow.
- **Esportazione pronta per la modalità** scrive un albero sciolto con prefisso pacchetto con `manifest.json` e metadati del gestore opzionali quando la modalità di esportazione è abilitata.
- **Target Mod Manager**: seleziona un profilo supportato dallo strumento che produce il pacchetto. I pacchetti di mesh, texture e nuovi oggetti hanno strutture e limiti di compatibilità diversi. Mantieni intatti la struttura delle cartelle e i descrittori generati; non copiare le regole dei metadati da un altro flusso di lavoro.
- **Sostitutivo della trama** è solitamente il percorso più pulito per l'output di texture una tantum pronto per il mod perché inizia dal file modificato e dalla sua corrispondenza originale.
- **Esplora archivi** i flussi di lavoro delle patch sono operazioni esplicite e confermate con supporto di backup/ripristino dove implementato. Non fanno parte della normale navigazione.

Pratica consigliata: crea in una cartella di revisione, esamina in Confronta o in un visualizzatore esterno, quindi copia o indirizza il tuo mod manager alla cartella finale mod-ready.

### Riferimenti

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md#output-review-and-mod-management)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-zh-Hant)
