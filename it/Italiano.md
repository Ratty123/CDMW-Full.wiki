# Crimson Desert Mod Workbench · Documentazione

**Italiano** · [🌐 Lingua](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<a id="contents"></a>

<details>
<summary>Contenuto</summary>

**Inizia qui**

- [Casa](#guide-home)
- [Lista di controllo per la prima esecuzione](#guide-getting-started)
- [Indice della documentazione](#guide-tools-and-navigation)
- [Domande frequenti](#guide-faq)

**Beni**

- [Esplora archivi](#guide-archive-browser)
- [Crea nuovo oggetto](#guide-create-new-item)
- [Libreria di modelli](#guide-model-library)
- [Creatore di icone](#guide-item-icons)

**Creazione**

- [Editor di mesh](#guide-mesh-editor)
- [Posizionamento e animazioni](#guide-placement-and-animations)
- [Texture](#guide-textures)

**Utilità**

- [Gestione delle mod](#guide-mod-management)
- [Oggetti indipendenti](#guide-independent-item-packages)
- [Traduzioni / Ricerca di testo](#guide-translations-and-text-search)
- [Esplora formato / Ricerca](#guide-formats-and-research)

**Aiuto**

- [Profilo e impostazioni](#guide-settings-and-profiles)
- [Risoluzione dei problemi e limiti](#guide-troubleshooting-and-reporting)
- [Biblioteca dei codici di errore](#guide-error-code-library)
- [Contribuire](#guide-contributing)

</details>

---

<a id="guide-home"></a>

## Casa

[⬇ Download](https://github.com/Ratty123/CDMW-Full/releases) · [Fonte](https://github.com/Ratty123/CDMW-Full) · [CHANGELOG.md](https://github.com/Ratty123/CDMW-Full/blob/main/CHANGELOG.md)

<a id="start-here"></a>

### Inizia qui

[Lista di controllo per la prima esecuzione](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-getting-started) · [Crea nuovo oggetto](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-create-new-item) · [Editor di mesh](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-mesh-editor)

<a id="overview"></a>

### Panoramica

| Zona | Strumenti |
| --- | --- |
| Beni | [Crea nuovo oggetto](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#new_item_studio), [Esplora archivi](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#archive_browser), [Libreria di modelli](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#model_library), e [Creatore di icone](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#icon_creator) |
| Creazione | [Editor di mesh](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#mesh_editor), [Posizionamento e animazioni](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#placement_studio), e [Texture](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#workflow_overview) |
| Utilità | [Gestione delle mod](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#mod_management), [Esplora formato](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#format_explorer), [Traduzioni](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#translation_studio), [Ricerca](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#research), e [Ricerca di testo](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#text_search) |

- Alla prima esecuzione, seguire le istruzioni [Lista di controllo per la prima esecuzione](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#first_run_checklist).
- L’Area di lavoro compatta è il layout del primo avvio; una scelta Compatta o Classica salvata resta prioritaria.

> [!NOTE]
> - La documentazione segue la build sorgente che descrive.
> - Versioni pubblicate e di sviluppo possono differire; consulta le note di rilascio se comandi o opzioni di output non corrispondono alla versione installata.

<a id="safety"></a>

### Modello di sicurezza

- L'app è conservativa perché molti file DDS sono texture di dati, non immagini ordinarie.
- Una texture che appare opaca, piatta, rumorosa o piena di canali potrebbe contenere normali, maschere, vettori, altezza o dati di risposta del materiale.

- **Politica sulle texture** e le regole automatiche cercano di tenere le mappe tecniche rischiose lontane dall'elaborazione PNG visibile/upscale generica.
- **Profili del planner** e **percorsi del pianificatore** sono controlli avanzati per modificare tali presupposti quando si conosce la famiglia di file.
- **Politica di anteprima** è la vista di preflight per file. Usalo prima di esecuzioni di grandi dimensioni.
- **Prova a secco** i filtri delle cartelle piccole sono utili per convalidare un piano senza impegnarsi a un passaggio di output completo.
- L'applicazione di patch all'archivio richiede un'azione esplicita e utilizza i backup dove supportato; l'estrazione e l'anteprima sono di sola lettura.

Se non sei sicuro di cosa sia un file, classificalo o esaminalo in Ricerca prima di assegnare un profilo di flusso di lavoro aggressivo.

### Indice della documentazione

- [Lista di controllo per la prima esecuzione](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-getting-started)
- [Indice della documentazione](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-tools-and-navigation)
- [Esplora archivi](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-archive-browser)
- [Crea nuovo oggetto](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-create-new-item)
- [Editor di mesh](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-mesh-editor)
- [Texture](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-textures)
- [Posizionamento e animazioni](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-placement-and-animations)
- [Libreria di modelli](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-model-library)
- [Creatore di icone](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-item-icons)
- [Gestione delle mod](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-mod-management)
- [Oggetti indipendenti](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-independent-item-packages)
- [Traduzioni / Ricerca di testo](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-translations-and-text-search)
- [Esplora formato / Ricerca](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-formats-and-research)
- [Profilo e impostazioni](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-settings-and-profiles)
- [Risoluzione dei problemi e limiti](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-troubleshooting-and-reporting)
- [Biblioteca dei codici di errore](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-error-code-library)
- [Domande frequenti](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-faq)
- [Contribuire](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-contributing)

[↑ Contenuto](#contents)

---

<a id="guide-getting-started"></a>

## Lista di controllo per la prima esecuzione

<a id="first_run_checklist"></a>

1. Nel **Impostazioni > Aspetto**, scegli la lingua, il tema condiviso e il layout Compatto o Classico che preferisci. Compatto è l’impostazione predefinita al primo avvio; una scelta salvata resta prioritaria.
1. Nel **Impostazioni > Configurazione**, esegui **Inizializza area di lavoro** se vuoi che l’app crei le consuete cartelle di lavoro, quindi controlla lo stato dei componenti ausiliari inclusi e facoltativi.
1. Nel **Impostazioni > Percorsi > Posizioni degli archivi**, imposta **Gioco / Pacchetto** sulla cartella Crimson Desert o sulla radice dei pacchetti prima della prima scansione di Esplora archivi.
1. Inizia da **Esplora archivi** con un’esplorazione in sola lettura: esegui la scansione, filtra, visualizza l’anteprima, controlla i collegamenti Famiglia risorse ed estrai un piccolo campione prima di aprire uno strumento di creazione.
1. Usa l’ [Indice della documentazione](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-tools-and-navigation) oppure cerca uno strumento.
1. In **Texture > Aumenta risoluzione**, imposta **Radice DDS originale**, **Radice PNG**, e **Radice di uscita**. Usa prima **Disabilitato** quindi un **Real-ESRGAN NCNN** o **chaiNNer** configurato.
1. Mantieni attive la politica texture che privilegia la conservazione e le regole automatiche, visualizza l’anteprima del piano e prova un piccolo batch filtrato prima di ampliarlo.
1. Considera le azioni di patch e installazione degli archivi come scritture deliberate: controlla destinazione, conferma, backup e modalità di output. Le normali operazioni di anteprima, estrazione e creazione di pacchetti di file separati non modificano gli archivi.
1. Quando la configurazione è stabile, esporta da **Impostazioni > Generale** un profilo dell’app, così da poter ripristinare insieme percorsi, preferenze, lingua e layout.

Se qualcosa fallisce, apri [Risoluzione dei problemi e limiti](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#troubleshooting) e controlla il registro in tempo reale prima di modificare molte impostazioni contemporaneamente.

#### Riferimenti

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#install)

[↑ Contenuto](#contents)

---

<a id="guide-tools-and-navigation"></a>

## Indice della documentazione

| Nome | Percorso |
|---|---|
| [Sfoglia archivi](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-archive-browser) | Beni > Sfoglia archivi |
| [Crea nuovo oggetto](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-create-new-item) | Beni > Crea nuovo oggetto |
| [Libreria di modelli](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-model-library) | Beni > Libreria di modelli |
| [Icone degli oggetti](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-item-icons) | Beni > Icone degli oggetti |
| [Editor di mesh](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-mesh-editor) | Creazione > Editor di mesh |
| [Bozze e mod](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-mesh-editor) | Creazione > **Bozze e mod** |
| [Posizionamento e animazioni](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-placement-and-animations) | Creazione > Posizionamento e animazioni |
| [Texture](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-textures) | Creazione > Texture |
| [Gestione delle mod](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-mod-management) | Utilità > Gestione delle mod |
| [Esamina formati di file](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-formats-and-research) | Utilità > Esamina formati di file |
| [Modifica traduzioni](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-translations-and-text-search) | Utilità > **Modifica** traduzioni |
| [Ricerca risorse](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-formats-and-research) | Utilità > Ricerca risorse |
| [Cerca nel testo dei file](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-translations-and-text-search) | Utilità > Cerca nel testo dei file |

### Indice della documentazione

- [Crimson Desert Mod Workbench · Documentazione](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-home)
- [Lista di controllo per la prima esecuzione](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-getting-started)
- [Esplora archivi](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-archive-browser)
- [Crea nuovo oggetto](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-create-new-item)
- [Editor di mesh](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-mesh-editor)
- [Texture](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-textures)
- [Posizionamento e animazioni](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-placement-and-animations)
- [Libreria di modelli](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-model-library)
- [Creatore di icone](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-item-icons)
- [Gestione delle mod](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-mod-management)
- [Oggetti indipendenti](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-independent-item-packages)
- [Traduzioni / Ricerca di testo](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-translations-and-text-search)
- [Esplora formato / Ricerca](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-formats-and-research)
- [Profilo e impostazioni](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-settings-and-profiles)
- [Risoluzione dei problemi e limiti](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-troubleshooting-and-reporting)
- [Biblioteca dei codici di errore](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-error-code-library)
- [Domande frequenti](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-faq)
- [Contribuire](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-contributing)

[↑ Contenuto](#contents)

---

<a id="guide-faq"></a>

## Domande frequenti

<a id="faq"></a>

##### Devo installare un convertitore DDS?

- No.
- Pacchetti CDMW **cd-texture-dx.exe** e utilizzarlo per tutte le anteprime DDS e ricostruire i flussi di lavoro.

##### Devo eseguire l'upscaling di ogni texture?

- No.

1. Inizia con colori visibili, interfaccia utente o texture emissive.

- **Normali**, maschere compresse, vettori, mappe di altezza e mappe di spostamento dovrebbero in genere rimanere per prime a meno che tu non conosca la famiglia.

##### Quando dovrei usare Texture replacer?

1. Utilizzalo per sostituzioni PNG/DDS modificate una tantum.
1. Utilizza Texture Workflow per la ricostruzione in batch o l'upscaling in batch di un albero di file DDS separati.

##### Qual è il primo backend più sicuro?

1. Usa **Disabilitato** prima per dimostrare i percorsi e il comportamento di ricostruzione DDS.

- Quindi prova prima direttamente **Real-ESRGAN NCNN** o un'estrazione nota **chaiNNer** catena su un piccolo sottoinsieme.

##### Perché la luminosità o i dettagli dell'output sono cambiati?

- I modelli di alto livello e le modalità di correzione possono modificare luma, contrasto, alfa o dettaglio.

1. Confronta con l'originale, prova un modello diverso, riduci le impostazioni aggressive o prova la correzione della corrispondenza della fonte per le texture visibili.

##### La patch dell'app può essere archiviata direttamente?

Solo per flussi di lavoro supportati.

> [!NOTE]
> La navigazione ordinaria, l'anteprima e l'estrazione sono di sola lettura; le azioni della patch richiedono una conferma esplicita e utilizzano il supporto di backup/ripristino dove implementato.

##### Dove sono archiviate le impostazioni?

- Il file di configurazione e la cache sono archiviati accanto all'eseguibile o al checkout della sorgente locale.
- Vedi [Impostazioni, file e dipendenze](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#settings_files).

##### Perché la ricerca non trova il mio argomento?

Prova nomi di funzioni, nomi di schede, tipi di file, etichette di campo o sintomi come `nativo DDS`, `Luminosità`, `normale`, `archivio`, `profilo`, o `pronto per le mod`.

[↑ Contenuto](#contents)

---

<a id="guide-archive-browser"></a>

## Esplora archivi

<details>
<summary>Indice della documentazione</summary>

- [Esplora archivi](#archive_browser)
- [Guide di Esplora archivi](#archive_guides)
- [Ispettore prefab](#prefab_inspector)
- [Editor della fisica HKX](#hkx_physics_editor)

</details>

<a id="archive_browser"></a>

### Esplora archivi

- **Esplora archivi** è la superficie di ispezione in-app per i dati dei pacchetti Crimson Desert.
- Può sfogliare gli archivi in ​​visualizzazione piatta o ad albero, visualizzare in anteprima direttamente molti formati supportati, estrarre file e, per i flussi di lavoro supportati, applicare patch agli archivi del gioco o scrivere output in file separati pronti per la mod con supporto di conferma e backup.

> [!WARNING]
> - **Prima nota di scansione:** imposta **Impostazioni > Percorsi > Posizioni di archivio > Gioco/Pacchetto** .
> - L'indicizzazione globale facoltativa dei file associati può richiedere molto tempo poiché legge molti file associati dei materiali per creare connessioni di texture inverse.
> - Se la abiliti, lasciala completare; il conteggio dei lavoratori e il comportamento della cache sono configurati in **Impostazioni > Prestazioni**.

- Le scansioni della cartella del gioco ignorano .CrimsonModsCache e bin64/.CrimsonModsCache per impostazione predefinita.
- Gli elenchi di esclusione personalizzati salvati restano invariati.
- Per escludere la cache manualmente, aggiungi bin64/.CrimsonModsCache in **Impostazioni** > Percorsi > Cartelle ignorate, quindi ricarica o aggiorna gli archivi.
- Nessun file viene eliminato.

- Se una scansione non riesce, la finestra di errore mostra il percorso dell’archivio interessato quando il processo in background lo fornisce.
- Per una cartella di mod o backup riconosciuta, Escludi cartella e aggiorna salva la cartella in Cartelle ignorate e avvia una nuova scansione.

> [!NOTE]
> - Nessun file viene eliminato.
> - Questa azione non è disponibile per gli archivi originali del gioco e le cartelle sconosciute; controlla Dettagli e verifica l’installazione se necessario.

| Zona | A cosa serve | Azioni tipiche |
| --- | --- | --- |
| File di archivio | Indice sfogliabile delle voci dei pacchetti. | Filtra, ordina colonne, ridimensiona colonne, cambia formato semplice/cartelle/categorie, seleziona file o cartelle e leggere il **Stato** colonna per lo stato mod attiva/originale/duplicato shadowed. |
| Anteprima | Sguardo rapido alla risorsa selezionata. | **Visualizza** immagini, testo codificato a colori/riepiloghi XML/HKX, riepiloghi binari, audio/video, modelli 3D e contesto materiale derivato dal file associato. |
| Famiglia di asset | Mappa di connessione su richiesta per la risorsa selezionata. | Fare clic **Famiglia di asset** per caricare o nascondere l'elenco di relazioni di texture, file associati dei materiali, scheletri, animazioni, metadati, pacchetti, stato di risoluzione e conteggi di utilizzo senza ridurre la larghezza dell'anteprima iniziale. |
| Dettagli | Metadati strutturati e diagnostica. | Controlla dimensioni, compressione, etichette dei pacchetti, stringhe, riepiloghi di importazione, anteprima della diagnostica e avvisi. |
| Ricerca oggetto | Ricerca visiva degli oggetti supportata da informazioni sull'oggetto, localizzazione, icone e relazioni di archivio. | Cerca per nome/categoria dell'oggetto, sfoglia le icone, torna alle voci di archivio e scegli un'origine di posizionamento dalle risorse dell'oggetto risolte. |
| Azioni mesh | Ispezione, esportazione e creazione diretta di mesh. | Apri in Editor di mesh, esporta OBJ/FBX e le relative dipendenze, ispeziona i riferimenti e mantieni separati i flussi di lavoro di posizionamento/posizionamento HKX non correlati. |
| Posizionamento e animazioni | posizionamento dell'attrezzatura e revisione dell'animazione. | Apri l'area di lavoro dedicata da Creazione. I file di fisica HKX si aprono nell'Editor della fisica HKX dal menu Strumenti o dal menu contestuale del file. |

- Scansiona le radici dei pacchetti e memorizza nella cache locale l'indice dell'archivio scoperto.
- Filtra per percorso, pacchetto, cartella, probabile ruolo, dimensione e anteprima, quindi passa dalla navigazione semplice a quella ad albero secondo necessità.
- Usa l’ **Stato** colonna per comprendere i duplicati dai gestori mod come DMM: le righe mod attive sostituiscono quelle originali, le righe ombreggiate sono presenti ma non il payload attivo e le righe aggiunte mod non hanno controparti originali.
- Anteprima DDS/immagini supportati, file simili a testo, risorse strutturate come `.app_xml`, `.prefabdata_xml`, `.prefab`, `.levelinfo`, `.palevel`, `.roadsector`, `.road`, `.nav`, `.pabc`, `.pabv`, `.pabgb`, `.pabgh`, riepiloghi HKX/Havok, audio/video e risorse del modello come `.pam`, `.pamlod`, e `.pac`.
- Estrai i contenuti selezionati o filtrati in cartelle separate.
- Usa **Ricerca oggetto** quando un nome/categoria/icona è un punto di partenza migliore di un percorso grezzo; le categorie di armature ed equipaggiamenti per cavalli vengono dedotte dai nomi degli oggetti, dagli ID e dai metadati del gioco, ove possibile.
- In Ricerca oggetto, seleziona Navi per sfogliare equipaggiamento, progetti e materiali navali. Seleziona Solo oggetti del DLC per mostrare i nuovi oggetti di qualsiasi categoria; gli oggetti del gioco base aggiornati dal DLC sono esclusi. I conteggi delle categorie seguono la casella e il filtro viene ricordato alla riapertura. Cancella lo reimposta.
- Gli ingranaggi dell’Abisso inseribili negli alloggiamenti si trovano in Progression / Reward, sotto Skill o Stat. Le indicazioni dello slot di equipaggiamento non collocano questi oggetti nelle categorie delle armature.
- Usa **Ricerca corpi e volti** per esplorare modelli e varianti, incluse creature e cavalcature, con miniature e un'anteprima interattiva indipendente.
- Ispeziona le texture del modello di riferimento, esporta le mesh supportate come OBJ/FBX con dipendenze oppure aprine una direttamente in Editor di mesh. Sostituzione/anteprima di importazione, scambio, modifica dei materiali e passaggi di strumenti per le texture non sono azioni mesh di Esplora archivi.
- Usa [Posizionamento e animazioni](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#placement_studio) per rivedere il posizionamento delle apparecchiature supportate, i socket e le sostituzioni delle animazioni.
- Usa [Ispettore prefab](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#prefab_inspector) per modificare ciò di cui è composto un prefab e salvarlo come mod.
- Ispeziona ed estrai le voci DDS senza modificarle e ripristina i backup creati da operazioni di patch non relative alle texture supportate.
- Sostituisci suoni e modifica banchi di suoni come mod DMM con file separati: **Importa WAV come mod con file separati** su un `.wem`, e **Sostituisci suono incorporato come mod con file separati** o **Modifica banco di suoni come mod con file separati** su un `.bnk`. Gli archivi del gioco installato non vengono modificati. Vedi [Guide di Esplora archivi](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#archive_guides).
- Usa Texture per modificare, ricolorare, aumentare la risoluzione e verificare le sostituzioni.

- DLC di ottobre 2026: esegui la scansione dell’intera cartella del gioco per includere dlc/dlc_01.
- Esplorazione, estrazione e Crea nuovo oggetto supportano le tabelle compatte del gioco base e del DLC.
- Le tabelle DLC vuote vengono ignorate; quelle incomplete con dati continuano a bloccare il caricamento.
- Crea nuovo oggetto esporta cartelle mod DMM e pacchetti oggetto .cdmw; gli altri gestori di mod non sono supportati dopo l’aggiornamento.
- La modifica diretta degli archivi e l’installazione tramite overlay restano indisponibili.

> [!NOTE]
> I controlli di esportazione non dimostrano la compatibilità nel gioco.

Una tabella delle estensioni PAMT compatta può omettere il byte zero finale se la dimensione dichiarata corrisponde esattamente.

> [!NOTE]
> Le tabelle non valide vengono comunque rifiutate; la scrittura negli archivi resta non supportata.

- Ricerca oggetto mostra le icone delle navi e i collegamenti ai modelli recuperati; se un’icona non è disponibile, mantiene il riquadro con una lettera.
- Ricerca corpi e volti legge i nomi dei personaggi sia dal gioco base sia dal DLC.

- Il DLC include copie proprie di circa 13.500 file di base, soprattutto texture, dati dei livelli e modelli.
- Il browser degli archivi, le anteprime e gli editor aprono la copia del DLC, che il gioco dovrebbe caricare al posto del file di base.
- La ricerca per nome dell'oggetto trova anche gli oggetti del DLC.
- I pacchetti di texture possono sostituire texture incluse solo nel DLC; un pacchetto del genere richiede il DLC installato.
- Le voci audio offrono **Importa** WAV come mod con file separati, che scrive una mod con file separati per DMM invece di modificare gli archivi del gioco.

Se l’anteprima di un DDS mostra byte grezzi, apri Dettagli e includi nella segnalazione il percorso del file e la riga che inizia con Decoded preview failed.

> [!NOTE]
> Le sole stringhe leggibili non permettono di identificare l’errore di decodifica.

- I file preparati dagli archivi e la cache delle anteprime DDS supportano percorsi Windows lunghi senza modificare le impostazioni di Windows.
- Se l’accesso continua a non riuscire, Dettagli mostra l’errore del sistema operativo e la lunghezza del percorso.

- Riapri la voce DDS o scegli Aggiorna per riprovare un’anteprima non riuscita.
- La visualizzazione dei byte grezzi non viene salvata come anteprima riuscita.

- Non tutti i formati di archivio sono modificabili.
- Il supporto per la navigazione e l'anteprima è più ampio rispetto al supporto delle patch, quindi utilizza le azioni visibili accanto all'anteprima per vedere cosa è attualmente disponibile per la voce selezionata.

- Se le texture a cui fa riferimento un modello non sono disponibili, l’anteprima ne mostra la geometria con l’avviso Texture non disponibili.
- Le texture predefinite di un altro materiale non vengono riutilizzate.

#### Esportazione GLB / FBX / OBJ

1. Scegli Esporta questo modello come GLB... per un modello PAC, PAM o PAMLOD.

- GLB è il primo formato per la modifica con rig; FBX e OBJ restano disponibili.
- GLB include metadati associati e texture individuate, oltre ai pesi quando scheletro e corrispondenza delle ossa sono risolti.

1. Mantieni insieme i file associati per la modifica di andata e ritorno.
1. Controlla gli avvisi: senza scheletro o corrispondenza risolta, l’esportazione non contiene pesi utilizzabili.

- OBJ contiene solo geometria.

L’esportazione OBJ supporta caratteri cinesi e altri caratteri non inglesi nei nomi delle cartelle e dei file di destinazione, indipendentemente dalla lingua dell’interfaccia.

1. Seleziona le righe dei file PAC, PAM o PAMLOD con Ctrl o Maiusc. Cartelle e altri tipi di file sono esclusi.
1. Per più modelli, scegli «Esporta in serie i modelli selezionati come GLB...» (oppure FBX o OBJ) in Esporta, poi una cartella di destinazione.
1. Ogni modello riceve una nuova cartella con i file di riferimento individuati. Le cartelle esistenti vengono conservate. OBJ mantiene le coordinate originali. L’esportazione PAC in GLB o FBX non riesce senza uno scheletro utilizzabile, a meno che Consenti esportazione senza scheletro sia attivo.
1. I modelli vengono esportati uno alla volta. Annulla conserva le esportazioni completate e interrompe il lavoro rimanente. Controlla i risultati finali per ogni modello e usa Copia rapporto per condividere errori o avvisi.

<a id="archive_guides"></a>

### Guide di Esplora archivi

#### Scansiona i pacchetti

1. Imposta la radice del pacchetto in **Impostazioni > Percorsi > Posizioni degli archivi**. Deve essere la cartella di Crimson Desert o la radice del pacchetto che contiene i file degli archivi di gioco.
1. Fare clic **Scansione**. Nelle scansioni ripetute usa il risultato memorizzato nella cache se i file del pacchetto non sono cambiati.
1. Utilizza la visualizzazione piatta durante la ricerca in modo ampio e la vista ad albero quando segui le cartelle.

> [!NOTE]
> - **Trovare rapidamente le cose:** la ricerca principale controlla percorsi, nomi di base e alias di localizzazione/oggetto collegati quando l'indice del nome dell'oggetto è disponibile.
> - **Nome dell'oggetto** mostra un nome hash ItemInfo/localizzazione al modello diretto quando disponibile, altrimenti mostra il nome della famiglia di modelli, dell'icona, della texture o del file associato più correlato.
> - Passa il mouse sulla cella per vedere se il nome è esatto o dedotto; un nome dedotto è una prova di navigazione, non una prova che il file selezionato sia quell'oggetto.

#### Trova file utili

- Filtra per frammenti di percorso, pacchetto, estensione file, ruolo, dimensione e anteprima.
- Utilizza i filtri di inclusione per ciò che desideri e i filtri di esclusione per le famiglie rumorose.
- Per mesh e file associati, fai clic su **Famiglia di asset** per caricare texture correlate, XML, file associati di materiali, scheletri e metadati solo quando necessario.
- Usa **Ricerca oggetto** per la ricerca basata su nome/icona/categoria quando il percorso dell'archivio è sconosciuto.

#### Ricerca inversa dei riferimenti

1. Seleziona una texture, un suono, una clip di animazione, uno spazio di fusione, un grafico delle azioni o una sequenza, apri Famiglia di asset e fai clic su Trova riferimenti per cercare nei file supportati degli archivi caricati.
1. Esamina Riferimenti confermati separatamente da Ipotesi basate sul nome. I file che fanno riferimento compaiono in Usato da e Famiglia di asset senza diventare automaticamente dipendenze di esportazione.

Riferimenti confermati identifica percorsi espliciti o ID multimediali Wwise.

> [!NOTE]
> Un ID non identifica la lingua o la sostituzione dell’archivio usata durante l’esecuzione.

Le catene complete di eventi, musica e attivatori di gioco non vengono ricostruite.

Le ricerche dei suoni controllano prima i banchi e i metadati testuali.

> [!NOTE]
> Gli ID dei banchi corrispondono ai nomi numerici dei file .wem; i suoni con un nome richiedono un riferimento al percorso o al nome del file.

- I grafici delle azioni, gli spazi di fusione e le sequenze memorizzano clip e sottografici rispetto alle cartelle da cui il gioco li legge.
- Questi percorsi contano come riferimenti confermati e la Famiglia di asset di un grafico delle azioni elenca le clip, gli spazi di fusione, i sottografici e i prefab che nomina.

#### Modificare un grafico delle azioni

1. In Esplora archivi, fai clic su **Grafici delle azioni** e scegli **Trova grafico delle azioni per personaggio...**, seleziona lo slot d'arma di un personaggio e fai clic su **Modifica grafico**. Puoi anche fare clic con il pulsante destro su un grafico delle azioni (.paac) e scegliere **Modifica grafico delle azioni...**.
1. Sotto ogni slot, la ricerca elenca i grafici inclusi dal grafico dello slot. Il grafico riprodotto dipende dalle armi equipaggiate, quindi controlla lo slot di quell'equipaggiamento e i suoi grafici inclusi: la posa di riposo di Kliff con due armi viene da dualweapon_upper, incluso dal suo grafico SubWeapon.
1. Nella scheda Animazioni, seleziona un'animazione. Cambia la sua clip o il suo spazio di fusione e fai clic su **Imposta per questa animazione**; le altre animazioni che riproducono la stessa clip mantengono la loro.
1. **Usa durata della clip** imposta la Fine clip dell'animazione sulla durata della clip nel campo Clip. **Mostra in Esplora archivi** trova quella clip per visualizzarne l'anteprima mentre l'editor resta aperto.
1. Fai clic su **Altri grafici che riproducono questa clip...** per vedere quali altri grafici riproducono la clip selezionata e quali personaggi li usano. Il gioco sceglie un grafico in base al personaggio e all'arma in mano, quindi seleziona ogni grafico che deve cambiare e fai clic su **Cambia nei grafici selezionati**; all'esportazione ricevono lo stesso cambio di clip nella stessa mod.
1. Digita nuovi valori di tempo nella colonna Nuovo sotto Temporizzazione. La velocità del grafico, sopra le schede, scala l'intero grafico.
1. Alcuni movimenti, come schivate e capriole, possono essere riprodotti dal grafico della parte inferiore del corpo del personaggio (per Kliff, basic_lower). Se una modifica dei tempi non si vede nel gioco, controlla anche quel grafico.
1. In Eventi del fotogramma, seleziona un evento per cambiare il suo socket, la parte dell'equipaggiamento, l'effetto, il prefab o il sequencer, oppure la modalità e il tempo di transizione di un evento socket. Scegli Solo questa animazione o Ogni animazione che usa questo evento, poi fai clic su **Imposta campi dell'evento**.
1. Nella scheda Nomi e percorsi, scegli una tabella, seleziona una voce e fai clic su **Sostituisci ovunque** per cambiarne ogni uso nel grafico.
1. Fai clic su **Applica e rileggi**. Le tabelle e l'elenco delle modifiche mostrano ora cosa contiene il grafico modificato.
1. Fai clic su **Esporta mod DMM...**, dai un nome alla mod e fai clic su **Invia a DMM**, poi attivala in DMM e fai clic su Mount. **Salva cartella mod...** scrive la stessa cartella della mod altrove.
1. Per distribuire più grafici come un'unica mod, esporta ogni grafico con lo stesso nome di mod con Mantieni gli altri grafici già presenti in una mod con questo nome selezionato. Per continuare una mod in seguito, fai clic su **Grafici delle azioni**, scegli **Apri mod di grafici delle azioni...** e seleziona la sua cartella.

Possono cambiare solo i campi elencati sopra.

> [!NOTE]
> - Rami, condizioni e il resto dei contenuti degli eventi del fotogramma restano quelli originali, e le tabelle condivise commonactioninfo non possono essere modificate.
> - CDMW avvisa quando una clip, uno spazio di fusione o un sequencer non è negli archivi del gioco, o quando un nome di socket, parte o effetto non è nel grafico; un socket o una parte che il personaggio non ha non fa nulla.

Se una nuova clip è più lunga o più corta, regola i tempi di inizio e fine dell'animazione.

> [!WARNING]
> I cambi di clip (dopo aver modificato ogni grafico che riproduce la clip), la velocità del grafico e le finestre di velocità hanno funzionato nel gioco; gli altri valori di tempo e le modifiche agli eventi non sono ancora stati provati nel gioco.

- Famiglia di asset elenca i metadati degli eventi di una clip, il suo LOD di distanza e le copie nelle altre lingue del doppiaggio come Struttura del percorso.
- Una clip di sincronizzazione labiale e la battuta vocale con lo stesso nome e la stessa lingua sono abbinate come Nome della battuta; nessuno dei due file nomina l'altro.
- I dettagli dei suoni Wwise mostrano codec, durata, punti di loop e marcatori.

> [!NOTE]
> La ricerca è di sola lettura e può essere annullata.

I file oltre 32 MiB vengono saltati; la ricerca continua in gruppi limitati senza un limite fisso al totale dei byte letti, fino a 2.000 risultati.

> [!NOTE]
> Controlla i conteggi dei file saltati, illeggibili e non supportati; nessuna corrispondenza non significa che la risorsa sia inutilizzata.

#### Modifica valori delle tabelle di gioco

1. In Esplora archivi, fai clic con il pulsante destro su una tabella dati di gioco (`.staticinfoheader` o `.staticinfobody`), come inventory o dropsetinfo, e scegli **Modifica valori delle tabelle di gioco...**.
1. Scegli una tabella e fai clic su **Carica tabella**, poi seleziona una riga. Digita parte di un nome o una chiave per filtrare le righe.
1. Seleziona un valore, digita il nuovo valore e fai clic su **Imposta valore**. L’elenco delle modifiche raccoglie tutte le modifiche di questa mod, in tutte le tabelle.
1. Dai un nome alla mod e fai clic su **Scrivi mod DMM…**, poi attivala in DMM e fai clic su Mount.

- I valori proposti sono le dimensioni delle borse, le probabilità di drop e le quantità nei set di drop, la probabilità che un PNG lasci cadere il proprio equipaggiamento, l’esperienza per ogni livello, i livelli e i tempi di ricarica delle abilità, gli aumenti della taglia, i limiti dei mercenari e le opzioni di gameplay.
- Le probabilità di drop sono espresse in milionesimi: 1.000.000 significa ogni volta.

> [!NOTE]
> - Le righe modificate dal DLC mantengono gli altri valori del DLC, e le righe presenti solo nel DLC non si possono modificare, perché DMM non accetta la copia di una tabella del DLC contenuta in una mod.
> - Per distribuire modifiche alle tabelle con un nuovo oggetto, usa **Modifiche alle tabelle di gioco…** nel passaggio Statistiche di Crea nuovo oggetto; i pacchetti di oggetti (.cdmw) non le contengono.

Nessuna di queste modifiche è stata provata in gioco.

#### Sostituire suoni e modificare banchi di suoni

1. Per sostituire un suono, fai clic destro su un `.wem` e scegli **Importa WAV come mod con file separati**, oppure fai clic destro su un `.bnk` e scegli **Sostituisci suono incorporato come mod con file separati** per scegliere uno dei suoni che contiene.
1. Scegli il nuovo audio. Un `.wem` creato con la tua installazione di Wwise viene usato così com'è; l'altro audio diventa PCM non compresso con i canali e la frequenza di campionamento dell'originale, che occupa diverse volte di più.
1. CDMW trova ogni banco di suoni che riproduce quel suono e li scrive insieme al nuovo file in un'unica mod, così i banchi descrivono la nuova dimensione e il nuovo formato. La prima scansione di tutti i banchi può richiedere un minuto.
1. Per cambiare i valori memorizzati in un banco, fai clic destro su un `.bnk` e scegli **Modifica banco di suoni come mod con file separati**. Modifica volume, intonazione, filtri, ritardi, numero di ripetizioni o pesi della playlist nella colonna **Nuovo** oppure aggiungi o rimuovi queste proprietà. Puoi anche aggiungere un suono a un contenitore casuale (una copia di uno dei suoi suoni che riproduce il tuo audio) o rimuoverne uno.
1. Scegli la cartella di esportazione, poi copia la mod nella cartella mod di DMM, attivala e fai clic su Mount.

- Su un bus, Volume influisce solo sui suoni instradati direttamente a quel bus; BusVolume è il volume proprio del bus.
- La musica mantiene la durata del clip del suono originale: una sostituzione più lunga viene tagliata e una più corta è seguita da silenzio. Il messaggio di completamento lo segnala.
- DMM tratta i file in una cartella di lingua (ad esempio `sound\windows\english(us)\`) come variante linguistica e li usa solo quando quella lingua è selezionata in DMM.

> [!WARNING]
> - **Limiti:** CDMW non può codificare Wwise Vorbis da solo.
> - Una battuta vocale con nome (un `.wem` con un nome invece di un numero) accetta solo un file Wwise Vorbis `.wem`, perché è il gioco a decidere come decodificarlo; la sostituzione di una battuta di questo tipo non è ancora stata provata nel gioco, e nemmeno la rimozione di un suono da un contenitore.
> - I suoni che un banco trasmette in streaming solo con un prefisso non riconosciuto, o che vengono riprodotti tramite le sorgenti esterne del gioco, vengono rifiutati.
> - Modifiche ai valori, proprietà aggiunte, suoni sostituiti, PCM e suoni aggiunti ai contenitori sono stati provati nel gioco tramite DMM.

#### Aggiungi ossa a uno scheletro

1. Fai clic destro su uno scheletro `.pab` e scegli **Aggiungi ossa...**.
1. Scegli l'osso a cui agganciare le nuove ossa, nell'albero o nelle viste frontale e laterale, poi fai clic su **Aggiungi osso figlio** o **Aggiungi catena...** e imposta l'offset di ogni nuovo osso.
1. Fare clic **Salva come mod...** per scrivere un pacchetto sciolto pronto per la mod, oppure **Salva bozza...** per continuare più tardi.
1. Per un nuovo oggetto, scegli invece **Aggiungi ossa...** nella riga Rig di Crea nuovo oggetto, così un modello importato può essere pesato sulle nuove ossa e l'oggetto le include.

> [!WARNING]
> - **Sperimentale:** uno scheletro con ossa aggiunte non è stato provato nel gioco.
> - Le nuove ossa non hanno animazione né fisica proprie, le ossa originali non si possono rinominare, rimuovere o riordinare, e un'altra mod che sostituisce lo stesso file di scheletro sovrascrive le ossa aggiunte.

#### Trova corpi e volti

- Dopo la scansione, apri **Ricerca corpi e volti**.

1. Scegli **Corpi** o **Facce**, quindi **Risorse uniche** o **Varianti di aspetto**.

- Cerca nomi, ID o percorsi e filtra i risultati per componente, famiglia e stato di risoluzione.

- **Usato da / Componenti** collega mesh condivise e aspetti.
- **Mostra file esatti** o **Mostra file correlati** riporta la selezione a Esplora archivi per estrarla o esportarla.
- Le miniature si caricano durante la navigazione.

- **Aspetto base** applica il contesto supportato; la personalizzazione completa non viene riprodotta.
- **Texture non disponibili** indica un'anteprima della sola geometria.
- I volti integrati usano il loro corpo e i modelli non risolti restano elencati con le fonti.

> [!NOTE]
> Riapri la ricerca dopo aver aggiornato gli archivi.

Le anteprime mantengono la forma del viso selezionata quando condividono uno scheletro, mentre i visi senza modifiche alla forma mantengono la geometria originale.

- **Esporta FBX…** esporta i modelli selezionati come file FBX, ciascuno con la forma del viso che gli dà l'aspetto selezionato.

1. Scegli una cartella di output; l'esportazione successiva parte da lì.

- **Aspetto di Kliff da Character Creator…** esporta l'aspetto che la mod Character Creator di Khione95 dà a Kliff come un FBX per parte (corpo, testa, capelli e barba), ciascuno con la forma del viso che gli dà il suo prefab di gioco.
- Legge i file della mod in `bin64\CharacterCreator` e non modifica nulla né lì né nei tuoi salvataggi.
- Il pulsante è disponibile quando la mod è installata; scegli una cartella di destinazione e il risultato elenca i file di ogni parte.

Altezza, scala della testa, colori e cursori vengono indicati ma non applicati ai file FBX.

> [!NOTE]
> - Viene letto solo l'aspetto di Kliff, perché i profili di Damiane e Oongka non raggiungono quei personaggi nel gioco.
> - CDMW legge Character Creator 9.1.16 e rifiuta le altre versioni.

| Obiettivo | Usa | Note |
| --- | --- | --- |
| Trova un modello di personaggio o oggetto | Cerca per radice del file, cartella o nome del gioco; usa il **Nome dell'oggetto** colonna quando disponibile. | La descrizione comando identifica i nomi diretti e le prove di navigazione dedotte senza spendere una seconda colonna della tabella per la confidenza. |
| Indica quale duplicato è attivo | Leggi l' **Stato** colonna. | **Mod attiva** è il payload sostitutivo che attualmente prevale su quello originale; **Originale ombreggiato** o **Mod mascherata** significa che un'altra riga con lo stesso percorso virtuale ha la priorità. |
| Trova texture utilizzate da un modello | Seleziona il modello e fai clic su **Famiglia di asset**. | Risolto significa che l'app ha trovato una voce di archivio; parziale significa che esistono metadati ma alcuni dati di decodifica o di archivio delle texture sono incompleti. |
| rivedere il posizionamento dell'attrezzatura | Aperto **Posizionamento e animazioni**. | Preparare la destinazione e la sostituzione, confrontare il posizionamento e l'animazione, quindi rivedere i file esatti prima dell'esportazione. |
| Trova valori materiali | Cerca `.pac_xml`, `.pam_xml`, `.pamlod_xml`, o `.pami` file associati. | Esamina il file associato e la relativa Famiglia di risorse come contesto di sola lettura. L'Editor di mesh offre esperimenti di **Bagliore**, Traslucenza e shader per le parti supportate con dipendenze dei materiali acquisite. |
| Comprendere un file selezionato | Aperto **Dettagli**. | I dettagli includono pacchetto, dimensioni raw/memorizzate, compressione, diagnostica di anteprima, stringhe leggibili e riepiloghi di importazione. |

#### Duplicati modificati e righe attive

- Quando i pacchetti originali e modificati contengono lo stesso percorso virtuale, il browser mantiene entrambe le righe visibili in modo da poter controllare esattamente cosa esiste.
- **Mod attiva** e **Originale attivo** contrassegna la riga che attualmente vince per quel percorso virtuale. **Oscurato** le righe hanno priorità inferiore. **Aggiunto dalla mod** significa che il file esiste solo in un pacchetto mod.
- Utilizza questo prima di estrarre o sostituire i file in modo da sapere se stai guardando i dati di gioco originali o una sostituzione DMM/mod-manager.

#### Esporta percorsi dei file

- Scegli Azioni > Esporta percorsi dei file... per salvare un riferimento TXT o CSV senza estrarre il contenuto dei file.
- Scegli Tutti i file, Risultati filtrati, File selezionati (fino a 4.096) o Cartella selezionata (incluse sottocartelle). Le esportazioni filtrate e delle cartelle usano l'ultima ricerca applicata e includono le righe corrispondenti oltre la pagina visibile.
- TXT scrive un percorso relativo all'archivio per riga. CSV aggiunge le colonne filename, package e source_pamt. I percorsi duplicati vengono mantenuti per distinguere le copie presenti negli archivi.
- Tutti i file include solo il catalogo caricato; le cartelle ignorate restano escluse. Annulla lascia invariato il file di destinazione esistente. L'elenco non aggiunge prefissi di installazione per i gestori di mod.

#### Estrai o trasferisci

- Seleziona file di qualsiasi tipo con Ctrl o Maiusc, fai clic destro su una riga selezionata e scegli Estrai i selezionati. È possibile combinare formati diversi.
- Scegli Estrai i filtrati da Azioni o dal menu contestuale di un file per estrarre tutti i risultati della ricerca applicata, comprese le pagine non caricate. **Applica** prima i filtri modificati con Cerca.
- Fai clic destro su una cartella e scegli Esporta cartella... per estrarne i contenuti corrispondenti e le sottocartelle.
- Imposta la cartella di Estratto in **Posizioni degli archivi**, quindi verifica la destinazione e le opzioni per i file esistenti. I file mantengono i formati e i percorsi originali; la conversione OBJ/FBX è separata.
- La selezione di singoli file è limitata a 4096 righe. Per insiemi più grandi usa Estrai i filtrati o Esporta cartella....
- Le esportazioni attendono che ogni file sia sul disco prima di segnalare il completamento. Disattiva **Impostazioni > Prestazioni > Sicurezza dell'esportazione** per esportazioni di molti file molto più veloci; un'interruzione di corrente o un arresto anomalo del sistema subito dopo un'esportazione di questo tipo può lasciare alcuni file esportati vuoti o incompleti.
- Estrae le immagini DDS/supportate quando necessario, quindi apre direttamente lo strumento texture dedicato. Esplora archivi mantiene l'elaborazione delle texture al di fuori della sua normale superficie di azione.

- L'applicazione delle patch all'archivio è intenzionalmente separata dalla normale navigazione.
- Le azioni di patch vengono visualizzate solo per i formati supportati e utilizzano la conferma esplicita più backup/ripristino dove disponibile.
- L'audio viene invece scritto come mod DMM con file separati.

<a id="prefab_inspector"></a>

### Ispettore prefab

- Un prefab elenca le parti di cui è composto un oggetto: la sua mesh e gli altri file, i socket, gli effetti e la posizione di ogni parte.
- L’ispettore prefab mostra questo elenco e ti permette di modificarlo.
- Gli archivi del gioco non vengono mai modificati; il risultato viene salvato come mod.

#### Aprire un prefab

1. In Esplora archivi, fai clic con il pulsante destro su un file .prefab e scegli **Apri l’ispettore prefab...** La barra di avanzamento mostra la lettura del file e l’indicizzazione degli archivi.
1. Seleziona **Solo le righe che posso modificare** per nascondere tutto ciò che non puoi modificare.

Ogni oggetto è un’intestazione con i suoi file, testi e valori sotto.

#### Modificarlo

- Fai doppio clic su un percorso di file per digitarne uno nuovo, oppure scegli **Scambia con un altro file...** per sceglierlo tra i file di quel tipo presenti nel gioco. Va bene qualsiasi lunghezza.
- Fai doppio clic su un testo, come il nome di un socket, un tag o un alias, per modificarlo. Lascia vuota una riga per cancellarla.
- Fai doppio clic su un posizionamento per spostarlo, ruotarlo o ridimensionarlo. Ogni voce di un elenco di posizionamenti ha la propria riga.
- Fai doppio clic su un numero, un interruttore o un vettore per modificarlo. I valori la cui struttura non è confermata, come i colori, vengono mostrati ma non possono essere modificati.
- Fai clic con il pulsante destro su un oggetto e scegli **Duplica questo oggetto** o **Rimuovi questo oggetto**. Queste azioni vengono applicate subito, quindi prima salva o annulla le modifiche alle righe.
- Fai clic con il pulsante destro su una riga e scegli **Annulla questa riga**, oppure fai clic su **Annulla tutte le modifiche** per ricominciare.

#### Salvarlo

1. Fai clic su **Salva modifiche...**, leggi l’elenco delle modifiche e gli eventuali avvisi, quindi conferma.
1. Chiudi la finestra e scegli come salvare: **Pacchetto oggetto (.cdmw)...** crea un nuovo pacchetto oggetto per la pagina Mod, **Aggiungi a pacchetto oggetto...** aggiunge la modifica a un pacchetto esistente come versione successiva e **Cartella di file separati...** crea una cartella mod per DMM.

Con **Aggiungi a pacchetto oggetto...**, il prefab può usare una mesh aggiunta dall’oggetto del pacchetto stesso.

Per riutilizzare le modifiche, **Esporta JSON di modifica del prefab...** le salva come file di testo e **Importa JSON di modifica del prefab...** ne applica uno al prefab selezionato e offre gli stessi tre modi per salvare.

> [!WARNING]
> - **Limitazioni:** Il caricamento in gioco dei prefab modificati non è stato testato.
> - Circa lo 0,5% dei prefab viene letto solo in parte; in questi, un percorso di file può essere sostituito solo da uno della stessa identica lunghezza e non si può modificare nient’altro.
> - Un pacchetto oggetto non si carica dopo un aggiornamento del gioco che modifica il prefab originale, se la modifica è stata fatta sulla versione di un altro mod o se un percorso punta a un file che né il gioco né il pacchetto forniscono.
> - I prefab salvati con **Duplica questo oggetto** o **Rimuovi questo oggetto** nella versione 0.11.0-alpha.31 o precedenti sono danneggiati; rifai quelle modifiche partendo dalla copia del gioco.

<a id="hkx_physics_editor"></a>

### Editor della fisica HKX

- L'Editor della fisica HKX mostra un file di fisica Havok in modo chiaro e salva le tue modifiche come mod DMM.

1. Seleziona un file HKX in Esplora archivi, poi scegli Strumenti > Fisica/HKX > Modifica fisica HKX, oppure usa il menu contestuale del file.

| Scheda | Cosa puoi cambiare |
| --- | --- |
| Panoramica | Che cos'è il file, quanti giunti e nomi contiene e i passaggi per creare una mod. |
| Giunti | Quanto ogni giunto del ragdoll o del sistema fisico si piega, si torce e oscilla, in gradi, e quanto è rigido. La rigidità di tutti i giunti si può scalare in una volta. |
| Nomi | Nomi di corpi, ossa e giunti, di qualsiasi lunghezza. |
| Collisione | Un oggetto può prendere l'intero file di collisione di un altro dello stesso tipo. |

#### Creare una mod per il ragdoll

1. Seleziona un file nella cartella character/bin__/havokphysics e apri l'editor.
1. Scegli un giunto nella scheda Giunti e cambiane i valori. Il valore originale è mostrato accanto a ciascuno.
1. Fai clic su Salva come mod DMM, scegli una cartella e un nome, poi attiva la mod in DMM e fai clic su Mount.
1. Provala nel gioco e cambia una sola cosa alla volta.

> [!WARNING]
> - **Limiti:** la fisica modificata non è stata provata nel gioco.
> - Le forme di collisione non si possono ridimensionare né modificare una per una, e non si possono aggiungere corpi, giunti o tessuti; nessun file HKX contiene tessuti.
> - Rinominare una sezione del file, uno scheletro o un osso può far smettere di funzionare un file.
> - Il salvataggio non modifica mai gli archivi del gioco.

#### Riferimenti

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/README.md)

[↑ Contenuto](#contents)

---

<a id="guide-create-new-item"></a>

## Crea nuovo oggetto

<details>
<summary>Indice della documentazione</summary>

- [Modello](#new_item_studio-1)
- [Identità](#new_item_studio-2)
- [Riprendi un pacchetto](#new_item_studio-3)
- [Modello e posizionamento](#new_item_studio-4)
- [Statistiche e prezzi](#new_item_studio-5)
- [Effetti e vantaggi](#new_item_studio-6)
- [Distribuzione](#new_item_studio-7)
- [Uscita](#new_item_studio-8)
- [Risoluzione dei problemi](#new_item_studio-9)

</details>

<a id="new_item_studio"></a>

**Crea nuovo oggetto** crea un nuovo equipaggiamento o oggetto utilizzabile da un modello di gioco supportato.

- DLC di ottobre 2026: esegui la scansione dell’intera cartella del gioco per includere dlc/dlc_01.
- Esplorazione, estrazione e Crea nuovo oggetto supportano le tabelle compatte del gioco base e del DLC.
- Le tabelle DLC vuote vengono ignorate; quelle incomplete con dati continuano a bloccare il caricamento.
- Crea nuovo oggetto esporta cartelle mod DMM e pacchetti oggetto .cdmw; gli altri gestori di mod non sono supportati dopo l’aggiornamento.
- La modifica diretta degli archivi e l’installazione tramite overlay restano indisponibili.

> [!NOTE]
> I controlli di esportazione non dimostrano la compatibilità nel gioco.

1. **Modello**: cerca nomi interni, chiavi oggetto, tipi di equipaggiamento o qualsiasi nome disponibile nella lingua del gioco. La tabella mostra i nomi inglesi quando disponibili.
1. **Identità**: mantieni gli ID assegnati o scegli Manuale. Sono richiesti nomi inglesi; le voci mancanti nella lingua degli oggetti ricadono nell'inglese.
1. **Modello e posizionamento**: mantieni il modello o importa glTF, GLB, OBJ, DAE, FBX o ZIP. FBX necessita del convertitore configurato. Controlla il posizionamento, i materiali, le varianti, i coloranti e l'icona.
1. **Statistiche e prezzi**: confronta i valori grezzi del gioco con il modello. Le modifiche avanzate alle statistiche rimangono sperimentali.
1. **Effetti e vantaggi**: scegli i vantaggi di gioco separatamente dagli effetti visivi. Quattro vantaggi è il limite predefinito; dalle cinque alle otto richiede la modalità sperimentale. Applicare il posizionamento dell'effetto scenico prima della pianificazione.
1. **Distribuzione**: controlla negozi, ricette di fabbricazione, fonti di ricompense supportate e gruppi di oggetti. I percorsi di distribuzione salvati sono inclusi nel piano finale.
1. **Uscita**: Crea piano è un’operazione di sola lettura. Esporta una cartella mod DMM o un pacchetto oggetto .cdmw.

I punti di aggancio validi del modello vengono preservati.

> [!NOTE]
> Il trasferimento dei pesi dell'armatura richiede un modello compatibile o un corpo donatore verificato; disabilita la fisica del modello e controlla gli avvisi di Crea piano.

- Ogni sezione della mesh è limitata a 65,535 vertici.
- Le tinture dei modelli importati sono disattivate per impostazione predefinita.

Gli overlay degli archivi sono disattivati perché incompatibili con l’aggiornamento DLC.

> [!NOTE]
> Gli effetti sono anteprime approssimative e non aggiungono danni elementali.

> [!WARNING]
> Creare la mod o avviare il gioco con successo non verifica che l’oggetto sia equipaggiabile, né il suo aspetto, le statistiche o il comportamento in una partita salvata.

<a id="new_item_studio-1"></a>

### Modello

1. Inizia con un modello della stessa famiglia di equipaggiamento.
1. Conserva il suo modello originale per una prima prova, assegna un nome, scegli un negozio supportato e costruisci un pacchetto separato.

- Così controlli identità e distribuzione prima di aggiungere geometria importata, materiali o effetti.

<a id="new_item_studio-2"></a>

### Identità

1. Usa nome e descrizione visibili per ciò che vede il giocatore.

- Gli identificatori tecnici automatici evitano collisioni note; Manuale è un'opzione avanzata.
- Cambiare il nome della cartella mod modifica i metadati del pacchetto, non l'identità dell'oggetto.
- Aggiornare un pacchetto indipendente esistente richiede di conservare esplicitamente l'identità del pacchetto selezionato.

<a id="new_item_studio-3"></a>

### Riprendi un pacchetto

- **Bozze e mod** elenca ogni pacchetto oggetto .cdmw che scrivi qui.

1. Scegli lì **Continua a modificare** per riaprire l'oggetto con le impostazioni con cui è stato scritto.

- Costruisci il piano, poi scegli Aggiorna il pacchetto ripreso nel passaggio **Uscita** per riscriverlo con la stessa identità.

- Un oggetto ripreso mantiene il modello finito del pacchetto, con posizionamento e materiali così come sono stati scritti.
- Per cambiarne posizionamento, trasparenza, superficie o impostazioni dello shader, importa di nuovo il modello sorgente.
- Un'icona personalizzata la cui immagine è stata spostata mantiene l'icona del pacchetto finché non scegli un'altra immagine.

<a id="new_item_studio-4"></a>

### Modello e posizionamento

1. **Importa** il modello con le texture a cui fa riferimento.

- FBX usa l'eseguibile Blender configurato.

1. Controlla ogni parte e variante; le armature richiedono pesi di skinning compatibili e un modello o corpo donatore supportato.

> [!NOTE]
> Una sezione non può superare 65.535 vertici.

> [!WARNING]
> Un'anteprima funzionante da sola non dimostra la compatibilità dell'esportazione.

- Per un oggetto 3D con rig, scegli **Pesi alla prossima importazione** prima di importare.
- **Trasferisci dal modello** sostituisce i suoi pesi con quelli del modello; usalo per un oggetto non pesato sullo scheletro di questo gioco.

> [!NOTE]
> - Se la sua armatura non corrisponde allo scheletro del modello, l'oggetto viene usato così com'è; controlla quindi il posizionamento.
> - **Mantieni pesi importati** conserva i tuoi pesi, ma solo sullo scheletro del modello stesso: scegli **Esporta rig GLB…** nella riga Rig, pesa l'oggetto su quel rig in Blender e non spostare, ruotare o ridimensionare le sue ossa né applicare una posa come posa di riposo.

Un rig diverso viene rifiutato e il messaggio indica l'osso più spostato.

- Armature e vestiti vengono posizionati come sono stati esportati, senza rotazione o scala automatiche, quindi esportali in piedi nel sistema di riferimento del corpo del gioco.
- **Adatta al modello di riferimento** scala, ruota e sposta l'oggetto sul modello; il risultato compare nei valori di posizionamento e **Reimposta rotazione** annulla la rotazione.

1. **Sposta**, **Ruota** e **Scala** selezionano i manipolatori dell'anteprima.

- I campi numerici consentono valori esatti; **Scala uniforme** mantiene le proporzioni modificando un asse.

1. Controlla personaggio di riferimento, dimensioni e aggancio da più angolazioni.
1. Scegli **Applica posizionamento** prima di **Costruisci piano** e ripeti dopo aver modificato modello importato o posizionamento.

- L'aspetto appartiene alla variante di modello selezionata.

1. Controlla separatamente materiali, texture, bagliore, trasparenza e icona.

- Le tinture dei modelli importati sono inizialmente disattivate.

> [!NOTE]
> - Trasparenza sfumata e ritagli dipinti richiedono shader diversi; superfici trasparenti sovrapposte e trasmissione non supportata possono apparire diverse nel gioco.
> - Il gioco non mostra il bagliore sulle parti traslucide.

1. Leggi gli avvisi sui materiali del piano.

<a id="new_item_studio-5"></a>

### Statistiche e prezzi

1. Confronta i valori grezzi con il modello prima di modificarli.

- Prezzi e dati di potenziamento sono separati dall'aspetto.

> [!WARNING]
> Statistiche avanzate, livelli aggiuntivi e bonus sono sperimentali; un numero accettato dall'editor non dimostra che il gioco lo interpreti come previsto.

- Fascia, Livello richiesto e Durabilità massima ereditano il modello finché non vengono modificati.
- Reimposta ripristina l’eredità.

> [!WARNING]
> Sono valori interni del gioco; le strutture non disponibili sono disabilitate e gli effetti nel gioco non sono verificati.

> [!NOTE]
> Le ricette di equipaggiamento senza modifiche mantengono la compatibilità v1; le impostazioni estese richiedono il lettore v2 corrispondente.

- Impostazioni dell’oggetto aggiunge materiali di riparazione, regole degli oggetti, ricompense di estrazione, azioni d’uso, tempi di ricarica, cariche e importi a larghezza completa.

1. Carica i riferimenti degli oggetti prima di scegliere le risorse.

- I valori vuoti ereditano il modello; gli elenchi vuoti cancellano il contenuto.

1. Scegli Oggetti utilizzabili in **Modello** per i modelli d’uso dall’inventario supportati; mantengono l’aspetto originale.

> [!NOTE]
> Le impostazioni estese richiedono item.properties versione 2.

> [!WARNING]
> Le dipendenze mancanti e le strutture sconosciute vengono rifiutate; il comportamento nel gioco e nei salvataggi non è verificato.

- Statistiche e abilità passive consente di modificare contatori di rigenerazione e parametri grezzi dipendenti dal livello nei livelli di potenziamento esistenti.

1. Carica i riferimenti degli oggetti, aggiungi o rimuovi voci statistiche e modifica le abilità passive dell’equipaggiamento e i loro livelli.

- I valori vuoti ereditano il modello; Reimposta ripristina l’eredità.
- Gli elenchi di abilità passive possono essere ereditati o svuotati esplicitamente.

> [!NOTE]
> - Queste impostazioni richiedono item.stats versione 1.
> - I riferimenti a stati o abilità mancanti vengono rifiutati.

> [!WARNING]
> I parametri dipendenti dal livello sono byte grezzi, non bonus fissi; il loro significato nel gioco non è verificato.

- Inventario e consumabili modifica opzioni di consumo, ID grezzi di tipi e tag, spazi di riserva e idoneità dei materiali.
- Seleziona Sostituisci per rimpiazzare un elenco; un elenco selezionato vuoto lo cancella.
- Separa le voci con punto e virgola.
- Riserve: spazio:condizione; gruppi: gruppo:valore grezzo.
- Pila massima accetta interi esatti fino a 18.446.744.073.709.551.615; vuoto eredita.

> [!NOTE]
> - Pile maggiori e modifiche inventario richiedono item.inventory versione 1.
> - I riferimenti mancanti a materiali o riserve vengono rifiutati.

> [!WARNING]
> ID, enumerazioni, parametri di gruppo ed effetti sul gioco e sui salvataggi restano non verificati.

- Definizione estesa oggetto raggruppa testo e conoscenza, oggetti collegati e pacchetti, indicatori, equipaggiamento e affilatura, presentazione e campi di mondo ed economia.

1. Carica i riferimenti definizione, seleziona un campo e attiva Sovrascrivi campo selezionato.

- **Modifica** Valore; seleziona elenchi per aggiungere voci o righe per rimuoverle.
- Deseleziona per ereditare; un elenco sostituito vuoto cancella il contenuto.

> [!NOTE]
> - Le descrizioni secondarie richiedono un oggetto sorgente con una descrizione secondaria esistente; le lingue senza sostituzione usano inglese o testo sorgente.
> - Queste impostazioni richiedono item.definition versione 1 e preservano i pacchetti precedenti.
> - I riferimenti mancanti o ambigui vengono rifiutati.

> [!WARNING]
> Selettori grezzi, identificatori monetari, instradamento, unità di ricomparsa ed effetti nel gioco e sui salvataggi restano non verificati.

- Comportamento aggiuntivo dell’oggetto comprende classificazione, collegamenti, metadati, valori del bottino, pagine e ispezioni, eventi d’inventario, aggancio, valuta, icone e prefab condizionali.

1. Carica i riferimenti del comportamento, seleziona un campo e attiva Sovrascrivi campo selezionato.

- **Modifica** Valore; aggiungi o rimuovi voci dagli elenchi.
- Abilita sezione crea i dati facoltativi; rimuoverne la radice li cancella.
- Deseleziona per ereditare.

> [!NOTE]
> Queste impostazioni richiedono item.behavior versione 1.

- I riferimenti annidati a oggetti e risorse vengono verificati.

> [!WARNING]
> Significato dei selettori, hash, bit dell’offset di scarto, unità monetarie ed effetti su gioco e salvataggi restano non verificati.

- Scrivi pacchetto per oggetto esistente esporta le impostazioni attuali di combattimento e oggetto per il modello selezionato senza costruire un piano per un nuovo oggetto.
- Conserva l’identità esistente e non assegna nuovi ID oggetto.
- Aspetto, nomi di nuovi oggetti e collocazione nei negozi usano l’esportazione normale.

> [!NOTE]
> - Le modifiche agli oggetti esistenti richiedono item.overrides versione 1 e sorgenti corrispondenti.
> - I campi compatibili si combinano; sostituzioni in conflitto e modifiche a record presi in prestito vengono rifiutate.
> - Seleziona riferimenti di traduzione esistenti; nuovi testi tradotti richiedono un nuovo oggetto.

Dati ausiliari opachi e ricerche a runtime restano dipendenze dalle sorgenti.

<a id="new_item_studio-6"></a>

### Effetti e vantaggi

1. Sfoglia gli effetti, filtra per categoria o comportamento temporale e ispeziona l'effetto selezionato nell'anteprima posizionata.
1. Controlla livelli, emettitori e punti di aggancio, quindi applica le modifiche in sospeso prima di pianificare.

- Gli effetti visivi e i vantaggi di gioco sono separati.

> [!WARNING]
> Mantieni il limite predefinito di quattro vantaggi salvo prove intenzionali del limite superiore sperimentale.

> [!NOTE]
> Le particelle sprite ignorano i riferimenti a mesh inutilizzate, così i file mesh mancanti non le nascondono.

- Le particelle mesh mantengono la propria geometria.
- Le scie a nastro e i percorsi degli emettitori in movimento non sono simulati completamente.
- Le particelle dipendenti da un emettitore principale restano disattivate se il suo numero di particelle da generare è zero.
- Le particelle a durata infinita, come la fiamma di Torch 4, restano nell’anteprima dove termina la loro durata definita e continuano a riprodurre la loro animazione; il modo in cui il gioco le muove in seguito non è decodificato.
- Ciclo, attivo per impostazione predefinita, riproduce di nuovo gli effetti che si riproducono una sola volta.

<a id="new_item_studio-7"></a>

### Distribuzione

1. Scegli come il giocatore ottiene l'oggetto: negozio, ricetta, ricompensa o gruppo di oggetti supportato.
1. Controlla quantità, prezzi, ingredienti e dipendenze.

> [!WARNING]
> Le modifiche a ricette e ricompense restano sperimentali.

- Un record valido senza una distribuzione funzionante potrebbe non diventare mai disponibile durante il gioco normale.

<a id="new_item_studio-8"></a>

### Uscita

> [!NOTE]
> Crea piano è un’operazione di sola lettura.

1. Controlla i file previsti, gli avvisi e gli errori prima di esportare.

> [!WARNING]
> - Cartella della mod · DMM scrive una cartella mod per DMM (Definitive Mod Manager), con uno ZIP facoltativo.
> - Aggiungi la cartella in DMM e montala lì.

- Le esportazioni per DMM includono i file delle texture nell’archivio della mod.
- Omettono meta/0.pathc perché DMM registra le texture durante il montaggio.

**Invia a DMM** scrive la stessa mod direttamente nella cartella mod di DMM.

> [!NOTE]
> La prima volta, scegli la cartella di DMM, quella che contiene DMM.exe, se CDMW non la trova.

Poi attiva la mod in DMM e fai clic su Mount.

1. **Aggiungi a una mod esistente** estende il pacchetto selezionato.
1. Controlla gli oggetti e i file inclusi prima di esportare.

- Pacchetto oggetto · .cdmw scrive un pacchetto portabile che conserva l’identità dell’oggetto.

1. Aggiungilo nella pagina Mod di Gestione delle mod e scegli **Invia a DMM**; DMM lo carica nel gioco.

<a id="new_item_studio-9"></a>

### Risoluzione dei problemi

- La prima lettura degli archivi dopo che il gioco o una mod li hanno modificati verifica il catalogo degli archivi in cache rispetto ai file indice del gioco.
- Su un'unità lenta può richiedere fino a un minuto; le letture successive riutilizzano il risultato finché gli archivi non cambiano di nuovo.

> [!NOTE]
> Un errore nella struttura ItemInfo può comparire dopo una patch del gioco che modifica i record degli oggetti; le piccole patch non richiedono sempre un aggiornamento di CDMW.

- Cerca aggiornamenti di CDMW e delle mod degli oggetti.
- Copia rapporto di errore include la tabella di origine e i dettagli di lettura.
- Una struttura sconosciuta può anche indicare una mod obsoleta o dati danneggiati.

> [!NOTE]
> Se un'importazione segnala che le posizioni delle articolazioni a riposo non corrispondono al rig del gioco, l'armatura dell'oggetto non è lo scheletro del modello.

1. Scegli **Trasferisci dal modello** in **Pesi alla prossima importazione**, oppure pesa l'oggetto sul rig ottenuto con **Esporta rig GLB…** e importalo di nuovo.

- Le versioni precedenti alla 0.11.0-alpha.25 ignoravano l'armatura, quindi un oggetto importato allora può essere rifiutato ora.

- Se **Costruisci piano** segnala modifiche non applicate, torna al passaggio del modello o dell'effetto e applicale.
- Per texture mancanti, controlla le dipendenze di importazione.
- Per output non disponibili, leggi i requisiti del gestore scelto.

> [!NOTE]
> Distingui modello originale, file di lavoro, pacchetto esportato e ricevuta d'installazione, affinché il recupero non dipenda dalla sessione di anteprima.

#### Riferimenti

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md)

[↑ Contenuto](#contents)

---

<a id="guide-model-library"></a>

## Libreria di modelli

<a id="model_library"></a>

- **Libreria di modelli** mantiene separata la scoperta di modelli riutilizzabili dall'ispezione dell'archivio.
- Scansiona le posizioni configurate, ispeziona l'anteprima e i metadati disponibili, quindi scegli **Usa in Crea nuovo oggetto** per portare il modello risolto nel flusso di lavoro di authoring guidato.

- **Specchia** e **Locale** passano dal catalogo mirror alle tue cartelle di modelli e viceversa. **Fonti** mostra le impostazioni del catalogo o le cartelle della vista corrente, e **Filtri** aggiunge filtri per licenza, autore, formato e per colonna. Entrambi i pannelli possono essere nascosti.
- Utilizzare filtri e anteprima prima di selezionare una sorgente; la libreria non sovrascrive automaticamente una risorsa distribuita.
- I modelli che richiedono un download o un'importazione vengono risolti prima che Crea nuovo oggetto apra il suo passaggio Modello.
- Posizionamento, revisione dei materiali, pianificazione dell'output e qualsiasi decisione di modifica dell'archivio rimangono in Crea nuovo oggetto.

#### Riferimenti

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/model_library/README.md)

[↑ Contenuto](#contents)

---

<a id="guide-item-icons"></a>

## Creatore di icone

<a id="icon_creator"></a>

**Creatore di icone** trasforma un'immagine sorgente in una risorsa icona oggetto utilizzando un target di archivio compatibile come autorità di formato e percorso.

- Scegli o invia un'immagine, verifica la sua compatibilità e utilizza le dimensioni dell'icona di destinazione e il contratto DDS.
- Genera un pacchetto sostitutivo per un'icona esistente oppure lascia che Crea nuovo oggetto utilizzi il risultato per una nuova identità dell'apparecchiatura.
- Editor di texture può inviare un risultato appiattito direttamente a Creatore di icone dal suo **Invia a** menu.

#### Riferimenti

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/item_icons/README.md)

[↑ Contenuto](#contents)

---

<a id="guide-mesh-editor"></a>

## Editor di mesh

<details>
<summary>Indice della documentazione</summary>

- [Apri e modifica una mesh](#mesh_editor-1)
- [Parti](#mesh_editor-2)
- [Importare modelli sostitutivi](#mesh_editor-3)
- [Esperimenti sui materiali](#mesh_editor-4)
- [Parametri dei vertici](#mesh_editor-5)
- [Profili tessuto creati](#mesh_editor-6)
- [Strumenti per capelli (sperimentali)](#mesh_editor-7)
- [Rig & pesi](#mesh_editor-8)
- [Modellazione e adattamento](#mesh_editor-9)
- [Termina la modifica della mesh](#mesh_editor-10)
- [Bozze salvate e mod costruite](#mesh_editor-11)
- [Esporta file mesh](#mesh_editor-12)
- [Costruisci mod](#mesh_editor-13)
- [Scorciatoie da tastiera](#mesh_editor-14)

</details>

<a id="mesh_editor"></a>

**Editor di mesh** apre l'archivio supportato o le mesh locali nell'editor Rust/D3D12 integrato.

> [!NOTE]
> Un helper mancante o incompatibile blocca la modifica e offre Riprova.

<a id="mesh_editor-1"></a>

### Apri e modifica una mesh

- scegliere **Apri nell'Editor di mesh** per un PAC, PAM o PAMLOD supportato. La geometria importata utilizza il percorso **Modifica libera** disponibile.
- Usa selezione, trasformazioni, pennelli, topologia, pulizia, normali, UV, livelli e Modellazione e adattamento dove abilitati. Ogni controllo disabilitato spiega il proprio limite.
- **Exact Game Asset** conserva i record di origine protetti. **Free Edit** consente modifiche alla geometria supportata per un nuovo output convalidato.
- I Livelli di geometria funzionano anche in Esatto per i file PAC: Selezione Copia e Incolla nuovo livello; al termine ogni copia viene scritta nella Parte del gioco da cui proviene, solo al massimo livello di dettaglio. Una copia deve restare entro i limiti di quella Parte; PAM, PAMLOD e Archive Refit richiedono **Modifica libera** per la nuova geometria.
- **Uscita**, accanto a **Termina la modifica della mesh** e in cima a Strumenti, mostra il percorso seguito al termine. Aprila per passare tra Exact e **Free Edit**, scegliere una cartella del pacchetto **Free Edit** o aprire un pacchetto in CDMW.
- Le modifiche e le operazioni Annulla/Ripeti rimangono in una sessione isolata finché **Finish Edit Mesh** non convalida e pubblica il risultato. Eseguire nuovamente la convalida prima di esportare la revisione modificata.

1. Usa **Orbit** per navigare senza modificare: trascina con il pulsante destro per orbitare, con quello centrale per spostare la vista e usa la rotella per lo zoom.

- **Fit** inquadra tutta la mesh; **Frame Selected** inquadra la selezione.
- **Solid (Textured)** richiede materiali risolti.
- **Solid + Wire**, **X-Ray**, **Normals**, **Bounds** e **Ossa** offrono viste di ispezione.

- I modelli molto grandi con molti materiali compongono i materiali solo finché rientrano nel limite di texture di 768 MiB.
- Le parti rimanenti mostrano le texture di gioco semplici e la riga di stato indica quante parti usano materiali semplificati.

<a id="mesh_editor-2"></a>

### Parti

1. Apri **Parti** per trovare **Colori per parte** e **Colori per isola** sopra entrambe le liste.

- Queste opzioni si trovano anche in Finestra > Visualizzazione e funzionano al di fuori di Modellazione e adattamento.
- I campioni di colore identificano parti e isole; disattiva l’opzione di colore attiva per tornare alla vista normale.

- **Colori per isola** si applica nella vista di modifica e lascia invariati selezione, modifiche di adattamento in sospeso, texture ed esportazioni.
- La nuova geometria locale resta grigia finché i dati delle isole non vengono aggiornati.

- **Apri Parti al passaggio del mouse** si trova sotto le opzioni di colore in **Parti** ed è disattivato per impostazione predefinita.
- Attivalo per aprire la lista passando su una superficie visibile; le preferenze salvate vengono mantenute.

1. Le liste aperte continuano a evidenziare e mostrare i nomi corrispondenti, mantenendo la scheda **Parti** o **Isole della mesh** scelta.

- La selezione e le modifiche in sospeso restano invariate.

- Passa sul nome di un’isola in **Isole della mesh** o Modellazione e adattamento > Scegli isole della mesh per evidenziare solo quell’isola nella vista.
- Passa su un’isola visibile nella vista per evidenziarne e mostrarne il nome nelle liste aperte.

1. Allontana il puntatore per rimuovere l’evidenziazione.

- La selezione e le modifiche in sospeso restano invariate; la geometria nascosta resta nascosta.

- **Visualizza** nasconde la geometria soltanto nell'anteprima; **Mod** o **Includi** controllano l'inclusione nell'output.

1. Usa **Anteprima di uscita** per ispezionare il risultato preparato.

- **Isole della mesh** gestisce elementi scollegati all'interno di una parte.

> [!NOTE]
> Le corrispondenze LOD inferiori non supportate bloccano l'esclusione invece di indovinare quali triangoli eliminare.

<a id="mesh_editor-3"></a>

### Importare modelli sostitutivi

1. Usa **Import Replacement...** per un’intera mesh dell’archivio o per le parti selezionate.

- Associa ogni parte importata, quindi scegli i materiali originali oppure materiali e texture importati.

- I modelli mantengono dimensioni e posizione decodificate.
- **Fit** to Original è facoltativo; **Reset** Placement ripristina il posizionamento importato.
- **Mod** controlla le parti esportate, indipendentemente dalla loro visibilità.

> [!WARNING]
> - Le mesh dall’aspetto neutro mostrano un avviso Sperimentale; le importazioni e l’inclusione nella mod sono disponibili senza un pulsante aggiuntivo di attivazione.
> - Posizione, scala o animazione potrebbero essere errate nel gioco.

Le importazioni mantengono il posizionamento; l’esportazione inverte la trasformazione della visualizzazione neutra usando i pesi di skinning trasferiti.

> [!NOTE]
> Geometria non valida e dipendenze mancanti continuano a bloccare l’output.

- **Anteprima di uscita** mostra il risultato preparato.
- Termina, convalida e usa **Costruisci mod** per includere i file associati necessari.
- Le bozze conservano geometria, parti incluse, materiali e posizionamento.

La sostituzione supporta un file PAC, PAM o PAMLOD compatibile alla volta.

> [!NOTE]
> Rimuovi prima i collegamenti di Modellazione e adattamento attivi; strutture non supportate o dipendenze mancanti impediscono **Applica**.

<a id="mesh_editor-4"></a>

<details>
<summary><strong>Esperimenti sui materiali</strong></summary>

1. Apri **Parti** in cima all’ispettore e seleziona lì le parti.
1. Scegli **Torna all’ispettore**, poi apri **Bagliore**, Traslucenza o **Esperimenti sugli shader** sotto le rispettive intestazioni dell'ispettore.

- La pagina **Parti** sostituisce l’ispettore, quindi queste sezioni restano nascoste finché è aperta.
- **Isole della mesh** è una scheda separata della pagina **Parti**.
- Le scelte supportate dipendono dallo shader di origine acquisito e dalle dipendenze dei materiali.

> **ℹ️ Informazioni**
>
> Il gioco non mostra il bagliore sulle parti traslucide.

1. **Applica** prepara la modifica; Ripristina e Annulla/Ripeti recuperano le impostazioni precedenti.

- Termina, convalida e usa **Costruisci mod** per includere i file associati dei materiali.

- Le parti che condividono un contenitore di materiale richiedono impostazioni corrispondenti.
- Ripristina le modifiche incompatibili prima di scegliere un altro esperimento.
- Le anteprime approssimano gli shader del gioco; rifrazione, illuminazione e animazione possono differire nel gioco.

</details>

<a id="mesh_editor-5"></a>

<details>
<summary><strong>Parametri dei vertici</strong></summary>

1. Apri **Dati mesh** > **Parametri dei vertici** e seleziona vertici, bordi, facce o parti.
1. Esamina **Posizione**, **Coordinate UV**, **Normali** e **Pesi di skinning**, inserisci le modifiche supportate, quindi scegli **Applica** per registrarle come un unico passaggio di Annulla.

- Scarta cancella gli input in sospeso.

> **ℹ️ Informazioni**
>
> - La modifica dipende dal formato, dal LOD, dalla mappatura di origine e dal supporto dell'output.
> - I canali non supportati restano di sola lettura; un gruppo di modifiche rifiutato non cambia alcun vertice.
> - UV1 e colori dei vertici non sono modificabili.
> - La modifica dei pesi di skinning richiede una struttura PAC LOD0 Esatta supportata e una palette delle ossa risolta; lo strumento separato Rig & Weights resta nascosto.

</details>

<a id="mesh_editor-6"></a>

<details>
<summary><strong>Profili tessuto creati</strong></summary>

**Anteprima**

1. Apri **Dati mesh** > Tessuto > Profilo tessuto creato e scegli una variante acquisita.

> **ℹ️ Informazioni**
>
> Usa profilo nell'anteprima carica i valori iniziali supportati; i cursori di anteprima non modificano la mod.

**Modifica**

1. In Modifica profilo per la mod, scegli il gruppo di assegnazione condiviso e il profilo originale, poi seleziona i valori grezzi da sovrascrivere.

- Applica modifica profilo e Ripristina assegnazione profilo supportano Annulla/Ripeti.

> **ℹ️ Informazioni**
>
> Termina e **Costruisci mod** includono il profilo clonato, il catalogo e l'assegnazione nel file associato; l'esportazione di un singolo PAC non può contenere questi file associati.

> **ℹ️ Informazioni**
>
> La variante attiva nel gioco non viene dedotta.

> **⚠️ Avviso**
>
> Le modifiche ai profili non creano guide del tessuto o collegamenti alle ossa e il movimento in anteprima non dimostra il comportamento nel gioco.

</details>

<a id="mesh_editor-7"></a>

<details>
<summary><strong>Strumenti per capelli (sperimentali)</strong></summary>

> **⚠️ Avviso**
>
> Gli Strumenti per capelli di Kliff, Damiane e Oongka sono sperimentali.

**Crea** parte da un cuoio capelluto di riferimento vuoto; **Modifica** carica un'acconciatura esistente.

> **⚠️ Avviso**
>
> Capelli e movimento non sono stati testati nel gioco e potrebbero non funzionare correttamente.

- **Draw** offre **Freehand**, **Straight**, **Arc** e **Circle**.

1. Usa **Stroke smoothing**, **Bend**, **Follow scalp** e **Move reach** per controllare la forma.

- Ctrl permette di disegnare temporaneamente lontano dal cuoio capelluto, mantenendo attive le collisioni.

</details>

<a id="mesh_editor-8"></a>

<details>
<summary><strong>Rig &amp; pesi</strong></summary>

> **ℹ️ Informazioni**
>
> Rig & Weights è temporaneamente nascosto nella barra degli strumenti.

L'implementazione è conservata.

</details>

<a id="mesh_editor-9"></a>

### Modellazione e adattamento

1. Per un oggetto esistente, inizia con **Apri nell'Editor di mesh**.
1. Carica o assegna il corpo guida, carica gli indumenti, seleziona le loro parti e collegale.
1. Controlla la vestibilità su polsini, ascelle, cinture e dettagli sottili.
1. **Ripristina** scarta l'anteprima; **Bake** la conserva.

- Refit modifica la geometria, non lo scheletro o l'animazione.

- **Bake** è l’ultimo passaggio di Modellazione e adattamento, non l’esportazione.
- Dopo **Bake**, il pannello indica i passaggi successivi: scegli **Termina la modifica della mesh** in alto a destra, poi **Costruisci mod** nella pagina che si apre.
- Con l’output **Modifica libera**, Termina la modifica della mesh salva direttamente il pacchetto.

- Adatta tutti gli indumenti attivi avvia le nuove configurazioni con aderenza al 100% e conserva le scelte esplicite per parti e isole della mesh.
- Gli strati di tessuto restano separati; gli accessori solidi riconosciuti e i fiocchi collegati mantengono la forma.

1. Usa Componente rigido per i dettagli rigidi non riconosciuti.

> [!NOTE]
> - I nomi dei materiali da soli non determinano la rigidità.
> - Le superfici escluse non influenzano l’adattamento.

1. **Ripristina** annulla l’anteprima; **Bake** la mantiene.

- Per gli indumenti caricati dall’archivio del gioco, l’adattamento usa anche il corpo per cui sono stati creati, trovato tramite il loro scheletro.
- Porta quel corpo su quello attuale e applica la differenza a tutti gli strati insieme, così drappeggi morbidi, ordine degli strati e parti rigide restano invariati.
- Il pannello indica il corpo usato.

1. Disattiva «**Usa il corpo originale**» per adattare solo al corpo attuale.

> [!NOTE]
> Mentre si usa il corpo originale, l’aderenza non cambia quanto il tessuto segue il corpo.

- Molti abiti lasciano spazio per indumenti indossati sotto.
- Avvicina alla pelle chiude quella quota dello spazio proprio dell’abbigliamento fino al corpo, fino alla distanza impostata, quando si usa il corpo originale.
- Gli strati sopra si avvicinano insieme e il tessuto che pende ben staccato dal corpo mantiene il suo drappeggio.
- Con 0%, il valore predefinito, l’abbigliamento resta com’è stato creato.

> [!NOTE]
> Se l’adattamento non può usare il corpo originale, una riga sotto **Adatta tutti gli indumenti abilitati** ne indica il motivo; quell’adattamento ha usato solo il corpo attuale.

- Quell’adattamento dà anche al tessuto vicino alla pelle i pesi di skinning del corpo attuale, così si muove con questo corpo invece che con quello per cui è stato creato.

> [!NOTE]
> - Il tessuto pensato per pendere libero, come un mantello accanto al braccio, mantiene i propri pesi, e ogni parte rigida o piccola parte chiusa riceve un solo insieme di pesi, quindi non si piega.
> - Le parti il cui file di gioco non può memorizzare nuovi pesi mantengono i propri, e l’adattamento indica quali.

1. Disattiva «**Usa i pesi del corpo**» per mantenere i pesi dell’abbigliamento.

- Con aderenza al massimo, il tessuto in vita segue il profilo del corpo e le cinture flessibili si adattano sopra di esso.
- Imposta pugnali e altre parti rigide su Componente rigido, così seguiranno il supporto adattato senza piegarsi.

- I bordi ripiegati mantengono la larghezza originale mentre il tessuto si adatta al corpo e agli altri strati.
- Le cuciture corrispondenti tra materiali restano unite.
- Controlla tutti i lati prima di **Bake**; fissaggi incompatibili possono impedire un adattamento sicuro.

Il riadattamento mantiene una sfumatura uniforme lungo le giunzioni di texture e materiali senza arrotondare gli spigoli volutamente netti.

> [!NOTE]
> Non aggiunge poligoni: i contorni poco dettagliati e le pieghe originali possono restare spigolosi.

Le forme incompatibili possono ancora richiedere modifiche manuali alla mesh.

- Le piccole estremità possono restare unite a un accessorio rigido più grande nella stessa parte quando le impostazioni delle isole coincidono.
- Impostazioni, regioni del corpo o maschere di protezione diverse mantengono le isole indipendenti.

- Gli adattamenti complessi e le modifiche ai cursori del corpo possono richiedere fino a 90 secondi.

1. Controlla polsini, ascelle, cinture e decorazioni sottili prima di Bake; le pieghe complesse possono ancora richiedere correzioni manuali.

- Annulla un'applicazione errata o ricarica le mesh originali prima di riprovare.

1. Per adattare e rimuovere parti, una sequenza affidabile è adattare, ispezionare, **Bake**, **Termina la modifica della mesh**, quindi **Avvia passaggio successivo**.

- Escludi le parti indesiderate in quel passaggio successivo e costruisci la mod.

> [!NOTE]
> La topologia non supportata resta tale dopo la riapertura.

- Corpo e indumenti mantengono separatamente i percorsi originali nell'archivio.

<a id="mesh_editor-10"></a>

### Termina la modifica della mesh

> [!IMPORTANT]
> - Termina la modifica della mesh accetta una revisione convalidata in CDMW.
> - Non scrive una cartella mod e non installa un overlay.
> - Per una mesh aperta da Esplora archivi, salva anche una bozza che puoi continuare dopo aver riavviato CDMW.
> - **Costruisci mod** può riutilizzare la convalida finché un'altra modifica non cambia la revisione.
> - **Modifica libera** usa il proprio percorso di esportazione dei pacchetti.

- **Riprendi modifica corrente** continua la sessione accettata mantenendo l'origine originale come riferimento.

1. **Avvia passaggio successivo** ricostruisce i dati di gioco accettati come nuova base.

> [!NOTE]
> **Aggiungi a Esplora archivi** prepara **Risultati modificati** per la sessione corrente; queste voci non persistono dopo il riavvio di CDMW.

<a id="mesh_editor-11"></a>

### Bozze salvate e mod costruite

- Una mesh aperta da Esplora archivi salva una bozza ogni volta che scegli **Termina la modifica della mesh**, così puoi chiudere CDMW e continuare più tardi.
- Le modifiche ancora aperte nell'editor vengono salvate quando le termini.
- **Costruisci mod** conserva anche lo stato di modifica insieme alla mod.

- Apri **Bozze e mod** dall'elenco degli strumenti. Si apre anche con **Continua un lavoro precedente...**, nell'Editor di mesh o nel menu del tasto destro di una mesh in Esplora archivi.
- Ogni riga mostra quando è stata salvata, il nome, il file di gioco, se si tratta di una bozza o di una mod costruita, il passaggio di modifica e se corrisponde ai file di gioco attuali.
- Seleziona una riga e scegli **Continua a modificare**. CDMW seleziona il file di gioco in Esplora archivi, poi ripristina le parti rimosse, la configurazione di Modellazione e adattamento e la forma adattata.
- Scegli **Dai un nome alla bozza...** nell'Editor di mesh per dare un nome alla bozza aperta e sceglierne il progetto. In **Bozze e mod**, cambia un nome, un progetto o le tue note in Dettagli, poi scegli **Salva modifiche**.
- Scegli **Nuovo progetto...** per raggruppare lavori correlati, poi **Sposta in un progetto...** per inserirvi le bozze e le mod selezionate. Se elimini un progetto, le sue bozze e mod vengono conservate.
- Scegli **Duplica...** per copiare una bozza e provare una variante senza modificare l'originale.
- Scegli **Elimina...** per rimuovere una bozza. Per una mod costruita, **Rimuovi dall'elenco...** mantiene la cartella della mod; usa **Apri cartella** per eliminare tu stesso i suoi file.
- Scegli **Aggiungi cartella della mod...** per una mod costruita con una versione precedente o da qualcun altro. **Continua a modificare** apre la sua mesh finita come nuovo passaggio di modifica, con i materiali, lo scheletro e le texture del gioco.
- Crea nuovo oggetto elenca ogni pacchetto oggetto .cdmw che scrive, con le impostazioni con cui è stato scritto. Seleziona il pacchetto e scegli **Continua a modificare** per aprirlo in Crea nuovo oggetto.
- Scegli Aggiungi pacchetto oggetto... per un .cdmw scritto con una versione precedente o da qualcun altro. **Continua a modificare** ricostruisce poi le sue impostazioni dal pacchetto. I pacchetti creati da altri strumenti, come i pacchetti di prefab o di texture, sono elencati ma non possono essere ripresi.
- Per un pacchetto oggetto, **Rimuovi dall'elenco...** mantiene il file .cdmw e rimuove solo le sue impostazioni salvate.

- Quando apri un file di gioco che ha già delle bozze, CDMW ti chiede cosa fare prima di caricare qualsiasi cosa.

1. Scegli Riprendi per la bozza più recente, Ricomincia per modificare il file di gioco, oppure **Scegli una bozza...** per sceglierne un'altra.

- Le tue bozze vengono conservate in ogni caso.

- Se il gioco ha modificato il file dopo il salvataggio del lavoro, CDMW chiede conferma prima di continuare dalla sua copia salvata del file precedente.
- La cronologia di Annulla/Ripeti non viene salvata.
- Un salvataggio precedente recuperato potrebbe non includere la modifica più recente.

<a id="mesh_editor-12"></a>

### Esporta file mesh

1. Apri **Output** e scegli Esporta….
1. Seleziona GLB (.glb), FBX (.fbx) oppure OBJ (.obj), quindi scegli un nome file.

- GLB è elencato per primo per modificare modelli con scheletro; OBJ non contiene armatura né pesi.

1. L’esportazione salva le modifiche attuali e i relativi file di accompagnamento CDMW senza terminare la modifica.
1. Mantieni i file insieme.

- Per reimportare un file modificato con il suo file di accompagnamento, scegli Apri pacchetto in CDMW... e seleziona la cartella.
- L’esportazione separata in .gltf non è disponibile.

1. Per modificare in un'altra applicazione, conserva il GLB, FBX o OBJ esportato insieme ai file associati CDMW.

- Il ritorno esatto richiede identità stabili di vertici e articolazioni; i modificatori che alterano la topologia possono invalidarlo.
- In Blender, conserva gli attributi _CDMW_VERTEX_ID per GLB o il livello UV CDMW_VERTEX_ID per FBX, esporta le mesh e l'armatura desiderate e includi tutte le influenze delle ossa.

1. Segui la guida di scambio modificabile per le impostazioni specifiche del formato.

<a id="mesh_editor-13"></a>

### Costruisci mod

- **Costruisci mod** scrive pacchetti di file sciolti per DMM (Definitive Mod Manager).
- Gli altri gestori di mod non sono supportati dopo l’aggiornamento del DLC di ottobre 2026.

**Costruisci mod** include i file associati generati necessari.

> [!NOTE]
> L'esportazione di una sola mesh può non essere disponibile se quei file non possono accompagnarla.

- Cartelle di output e ZIP esistenti non vengono sovrascritti.
- Se l'esito è incerto, ispeziona l'output finale prima di riprovare con una nuova destinazione.

- Dopo un Adattamento, **Costruisci mod** esclude il corpo su cui è stato adattato l'abbigliamento, anche in un passaggio di modifica successivo, così la mod cambia solo l'abbigliamento e le altre mod del corpo continuano a funzionare.
- Per includere anche le modifiche che hai fatto al corpo, attiva **Includi il corpo** nella finestra **Costruisci mod**.

1. Per verificare un'esportazione, riapri l'output effettivamente completato con le sue dipendenze e confronta una modifica nota.

> [!NOTE]
> Aprire la voce d'archivio originale o riprendere l'editor attivo non rilegge i byte esportati.

- Aspetto dell'anteprima e convalida del pacchetto restano distinti dalle prove nel gioco.

- **Esporta file mesh** scrive una risorsa ricostruita separata.
- Gli overlay degli archivi sono disattivati perché incompatibili con l’aggiornamento DLC.
- Gruppo archivio DMM scrive la mesh come gruppo di archivi in una cartella di pacchetto che DMM fornisce per percorso; nel gioco non viene installato nulla. Le acconciature vengono sempre create in questo modo, insieme alla loro scelta dal barbiere.

1. Usa Texture per modificare le texture; Aspetto capelli offre anche un passaggio dedicato alla modifica DDS.
1. Usa Crea nuovo oggetto per una nuova identità di equipaggiamento e Posizionamento & Animazioni per il posizionamento dell'equipaggiamento.

Editor di mesh segue la lingua selezionata per l'interfaccia.

> [!NOTE]
> La disponibilità degli strumenti dipende comunque dal formato di origine, dal LOD selezionato e dal percorso di output.

<a id="mesh_editor-14"></a>

### Scorciatoie da tastiera

- Fai prima clic nella finestra perché l’editor riceva i tasti.
- Le scorciatoie attendono mentre scrivi in un campo di testo e un tasto non fa nulla dove il suo pulsante non è disponibile.

- Strumenti: Q Seleziona, G **Sposta**, R **Ruota**, S **Scala**, Shift+G Afferra, Shift+S Leviga, I Gonfia, P Pizzica, Shift+W Piegare.
- Selezione: 1, 2 e 3 scelgono Vertice, Bordo e Faccia. B sceglie Rettangolo e C sceglie Pennello. A seleziona tutto, Alt+A cancella la selezione, Ctrl+I la inverte e L seleziona gli elementi collegati. Ctrl con più o meno del tastierino numerico espande o riduce la selezione. Shift+Z alterna tra Visibile e **Raggi X**.
- Tieni premuto Shift durante la selezione per aggiungere; uno Shift-clic alterna un elemento. Tieni premuto Ctrl per sottrarre. L’impostazione Operazione non cambia.
- Vista: F o il punto del tastierino numerico inquadra la selezione e Home adatta la mesh. I tasti 1, 3 e 7 del tastierino numerico mostrano fronte, destra e alto; aggiungi Ctrl per retro, sinistra e basso.
- Cronologia: Ctrl+Z annulla; Ctrl+Shift+Z o Ctrl+Y ripete. Delete rimuove la selezione, o i capelli selezionati negli Strumenti per capelli.
- Esc annulla un gesto, poi chiude il pannello mobile in primo piano, poi torna a **Orbita**.

- Per cambiare un tasto, scegli Scorciatoie da tastiera... in Finestra o negli Strumenti per capelli.
- Fai clic su una scorciatoia e premi i nuovi tasti; Esc annulla e Backspace la rimuove.
- Un tasto già in uso passa al nuovo comando.
- Reimposta tutto ripristina i valori predefiniti.
- Le pagine, le altre forme di selezione, le scelte di Operazione e gli strumenti per capelli iniziano senza tasti.
- Le modifiche restano per le sessioni successive.

#### Riferimenti

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/README.md)
- [SHADER_CONTROLS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/SHADER_CONTROLS.md)

[↑ Contenuto](#contents)

---

<a id="guide-placement-and-animations"></a>

## Posizionamento e animazioni

<a id="placement_studio"></a>

- **Posizionamento e animazioni** cambia dove un personaggio porta un’arma e le relative animazioni, poi salva il risultato come mod per DMM.
- La vista 3D è a sinistra; le schede a destra sono **Posizione**, **Animazioni**, **Modifica animazione**, **Armatura**, **Il tuo mod**, **Avanzate** e **Aiuto**.

**Sposta un’arma altrove sul corpo**

1. Scegli **Carattere** e **Arma** in alto. Lo slot corrispondente viene selezionato per te.
1. Su **Posizione**, scegli un punto in **Portata su**. L’arma si sposta lì quando viene riposta e riceve un punto di attacco proprio, così nient’altro si muove con lei.
1. Imposta **Mostra arma** a **Metti via**, prova le armature nella scheda **Armatura** e premi **Controlla compenetrazioni**.
1. Facoltativo: in **Animazioni**, scegli **Usa le animazioni di un’altra arma…** per assegnarle un’estrazione che raggiunga il nuovo punto. Vedi ogni file che cambierebbe e puoi guardare il risultato prima di modificare qualcosa.

**Perfeziona posizione o angolo**

- **Posizione > Regolazione fine** mostra già il punto di attacco che mantiene l’oggetto come appare sullo schermo. Usa i pulsanti **Sposta** e **Passaggio**, inserisci un **Angolo**, oppure scegli **Sposta**, **Ruota** o **Inclinazione** e trascina nella vista.
- La nota sotto il nome del punto indica cos’altro si muove con esso. Un punto di attacco condiviso da più slot non può essere salvato dopo una modifica, perché li sposterebbe tutti; sposta l’oggetto con **Portata su** invece.

**Modifica un’animazione o creane una nuova**

1. Riproduci l’animazione in **Animazioni**, apri **Modifica animazione** e scegli **Modifica l’animazione in riproduzione**. **Crea una nuova animazione da questa posa** crea invece una nuova animazione dalla posa sullo schermo.
1. Scegli un **Osso**, oppure fai clic sulla sua articolazione nella vista, sposta la testina di riproduzione sulla linea temporale in cima alla scheda e **Girare** o **Sposta** l’osso. Ogni modifica inserisce un fotogramma chiave per quell’osso in quell’istante, in aggiunta all’animazione; tra i fotogrammi chiave l’osso passa gradualmente dall’uno al successivo. Trascina un fotogramma chiave sulla linea temporale per spostarlo a un altro istante, oppure fai clic destro per rimuoverlo.
1. Per posizionare una mano o un piede, usa **Raggiungi un punto con una mano o un piede**: **Sposta** la mano o il piede e il braccio o la gamba si piega per raggiungere quel punto. **Fissa qui** mantiene la mano o il piede fermo, come un piede a terra o una mano su un’impugnatura, finché non usi **Rilascia qui**. Se il corpo si allontana oltre la portata del braccio o della gamba, l’arto si distende verso quel punto.
1. Modifica **Velocità** o il tratto di animazione usato, riproducila al contrario, mantieni la posa finale, cambia la **Distanza percorsa**, **Specchia sinistra e destra**, oppure riprendi una parte del corpo, ad esempio le braccia, dall’animazione selezionata in **Animazioni**. Il personaggio mostra ogni modifica mentre la fai.
1. **Accoda un’altra animazione a questa** riproduce l’animazione selezionata in **Animazioni** subito dopo. Le due si mescolano durante la **Dissolvenza**, e il personaggio prosegue dal punto in cui termina la prima, rivolto nella stessa direzione.
1. Per animare in Blender, scegli **Esporta per Blender…**, importa il .glb in Blender, anima le articolazioni, esporta in glTF 2.0 con l’animazione e scegli **Importa da Blender…**. Le ossa vengono abbinate per nome.
1. Controlla **Sostituisce**, che indica l’animazione del gioco da sostituire, poi scegli **Aggiungi a «Il tuo mod»**. Il gioco continua a richiedere quel file e riceve il nuovo movimento; le copie per la distanza (LOD) non vengono modificate.

**Salva il mod**

1. Aperto **Il tuo mod**. Ogni modifica è descritta con parole semplici; deseleziona ciò che vuoi escludere oppure rimuovilo.
1. Dai un nome al mod e scegli **Direttamente nella cartella mod di DMM** o **Una cartella a mia scelta**, poi premi **Salva come mod**.
1. In DMM, seleziona il mod e premi Mount. Il README.txt del mod elenca cosa controllare nel gioco.

> [!WARNING]
> **Avanzate** contiene l’elenco completo dei punti di attacco con i relativi effetti, la creazione di nuovi punti, Ossa guidate (sperimentale: il gioco potrebbe non leggere questi file), Comportamento del rig, reindirizzamento dei grafici delle azioni e file modificati esatti.

> [!WARNING]
> - **Sperimentale:** le animazioni modificate e nuove, Raggiungi, Fissa, le unioni e la regolazione dei tempi, e i mod salvati da **Il tuo mod** non sono ancora stati provati nel gioco.
> - Controlla il risultato nel gioco prima di farci affidamento.

A ogni apertura la scheda confronta le proprie copie dei file con il gioco installato e le rinnova dopo un aggiornamento.

> [!NOTE]
> - Le modifiche precedenti a un aggiornamento non possono essere salvate.
> - Anteprime e controlli in questo strumento non dimostrano il comportamento nel gioco; prova il mod nel gioco.

#### Riferimenti

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#placement--animations)

[↑ Contenuto](#contents)

---

<a id="guide-textures"></a>

## Texture

<details>
<summary>Indice della documentazione</summary>

- [Texture](#workflow_overview)
- [Guide Texture Workflow](#texture_workflow_guides)
- [Texture: Modifica](#texture_editor)
- [Texture: Sostituisci](#replace_assistant)
- [Texture: Ricolorare](#texture_recolor)
- [Verifica ed esporta](#compare_review)
- [Profili del flusso di lavoro](#workflow_profiles)
- [Regole ordinate](#workflow_rules)
- [File corrispondenti](#workflow_matched_files)
- [Uscita DDS & gestione temporanea](#dds_output)
- [Upscaling e backend](#upscaling_backends)
- [Profili del pianificatore](#workflow_planner_profiles)
- [Percorsi del pianificatore](#workflow_planner_paths)

</details>

<a id="workflow_overview"></a>

### Texture

**Texture** conserva gli stessi documenti, livelli, cronologia, selezione e collegamenti ai DDS originali in **Modifica**, Sostituisci, Ricolorare e Aumenta risoluzione.

- **Modifica**: aggiungi immagini o apri un progetto esistente, quindi usa l’editor a livelli.
- **Sostituisci**: apri una cartella di file PNG/DDS modificati esternamente, abbina automaticamente gli originali e costruisci una mod. **Ricarica cartella** aggiorna il gruppo; Rimuovi selezionato e Cancella tutto lo gestiscono senza modificare ogni file.
- **Ricolorare**: aggiungi una cartella mod o ZIP, seleziona le texture o i colori dei materiali supportati e verifica un modello.
- **Aumenta risoluzione**: analizza la radice DDS originale configurata o usa le risorse attuali, configura percorsi di output, profili, regole e motore, quindi visualizza l’anteprima dei criteri.
- **Verifica ed esporta**: scegli l’esportazione delle immagini modificate, le corrispondenze di sostituzione, i pacchetti ricolorati o l’output ad alta risoluzione. Gli originali ambigui richiedono un’associazione esplicita.

- I processi batch preparano l’output e lo pubblicano solo dopo il successo.
- Annullamenti o errori mantengono l’output precedente.
- Queste esportazioni non modificano i mod di origine né gli archivi del gioco.

<a id="texture_workflow_guides"></a>

### Guide Texture Workflow

#### Ricostruisci DDS senza upscaling

1. Imposta **Radice DDS originale**, **Radice PNG**, e **Radice di uscita**. L’assistente DDS nativo incluso viene selezionato automaticamente.
1. Imposta backend su **Disabilitato**.
1. Posiziona i file PNG modificati in **Radice PNG** utilizzando percorsi relativi corrispondenti.
1. Usa **Scansione**, quindi **Politica di anteprima**, quindi **Inizia**.

#### Test di upscale NCNN diretto

1. Configura l'eseguibile NCNN e la cartella del modello.
1. Inizia solo con contenuto a colori/interfaccia utente/emissivo oppure assegna regole di percorso esatto per i file che desideri testare.
1. Utilizza un valore di riquadro modesto se la VRAM è limitata. Se il backend non funziona, riduci le dimensioni dei riquadri prima di cambiare modello.
1. Rivedi in Confronta e solo dopo espandi il filtro.

#### Utilizza i profili per una cartella mista

1. **Crea** o duplica profili di flusso di lavoro per colori visibili, conserva solo mappe tecniche ed eventuali esigenze speciali di output DDS.
1. Aggiungi regole globali per le famiglie di suffissi comuni nella parte superiore.
1. Usa **File corrispondenti** per creare regole del percorso esatto per le eccezioni nella parte inferiore.
1. Aperto **Politica di anteprima** e conferma la colonna dell'azione finale prima dell'esecuzione.

<a id="texture_editor"></a>

### Texture: Modifica

**Texture > Modifica** offre livelli, maschere, selezioni, blocchi dei canali, pennelli, clonazione/correzione, sfumatura, nitidezza e ammorbidimento.

- Il passaggio a Ricolora o Aumenta risoluzione mantiene sessioni, cronologia, DDS originali e collegamenti alle destinazioni.

1. Usa **Verifica ed esporta** per l’output DDS, PNG, progetto o pacchetto di sostituzione.

- Restano disponibili i passaggi al Creatore di icone.
- I vincoli delle mappe tecniche continuano ad applicarsi.

<a id="replace_assistant"></a>

### Texture: Sostituisci

1. Aperto **Texture > Sostituisci**.

- **Apri cartella** sostituisce il lavoro condiviso di texture con i file PNG/DDS di una cartella e delle sue sottocartelle.
- **Ricarica cartella** rilegge la cartella dopo modifiche esterne; **Aggiungi file** aggiunge file.
- I caricamenti di cartelle annullati, non riusciti o vuoti conservano il gruppo corrente.

1. Seleziona le righe per **Rimuovi selezionato**, oppure usa **Cancella tutto**.

- Le caselle controllano quali elementi esportare.
- La chiusura dei documenti dell’editor richiede una sola conferma; i file sorgente e i pacchetti precedenti vengono conservati.

1. In **Associa automaticamente gli originali**, scegli **Archivi del gioco** per cercare nell’archivio caricato, oppure **Cartella DDS locale** e **Scegli cartella...** per cercare in una cartella e nelle sottocartelle.

- Fai clic su **Abbinamento automatico** di nuovo dopo aver aggiunto gli originali.
- La **File selezionato** riga offre **Scegli DDS locale...** e **Scegli DDS dall’archivio...** per assegnare un originale a una sostituzione.

Risolvi gli originali mancanti o ambigui, scegli un profilo del pacchetto e costruisci un pacchetto di sostituzione con file separati.

> [!NOTE]
> I file importati non si aprono nell’editor.

**Apri nell’editor** apre intenzionalmente una texture e le sue modifiche correnti restano disponibili per creare pacchetti.

<a id="texture_recolor"></a>

### Texture: Ricolorare

- **Texture > Ricolorare** accetta una cartella mod con file separati o un ZIP.
- Le destinazioni appaiono nell’elenco di risorse condiviso.

1. Scegli un modello e le destinazioni, visualizza l’anteprima del colore sulla tela condivisa e apri le texture modificabili in **Modifica** quando necessario.

- Le modifiche attuali del documento alimentano anteprime ed esportazioni di ricolorazione.
- Le destinazioni dei colori dei materiali mantengono l’identità del file associato.

1. Usa **Verifica ed esporta > Pacchetto di ricolorazione** per scegliere i profili del gestore e l’output.

- Le origini rimangono invariate; le operazioni non riuscite mantengono l’output precedente.

<a id="compare_review"></a>

### Verifica ed esporta

**Verifica ed esporta** usa le risorse selezionate e lo stato attuale del documento.

- **Texture modificata**: esporta DDS o PNG, oppure salva il progetto con i livelli.
- **Corrispondenze di sostituzione**: apre la scheda Sostituisci per importare cartelle, abbinare gli originali e costruire pacchetti. Scegli esplicitamente gli abbinamenti ambigui.
- **Pacchetto di ricolorazione**: scegli un profilo del gestore e una posizione di output per il modello di ricolorazione attuale.
- **Pacchetto ad alta risoluzione**: verifica l’avanzamento del batch e le impostazioni di output.

- La tela condivisa offre viste dell’originale e divise.

1. I risultati esportati restano disponibili cambiando modalità; i batch falliti o annullati mantengono l’output utilizzabile precedente.

<a id="workflow_profiles"></a>

### Profili del flusso di lavoro

<details>
<summary>Profili del flusso di lavoro</summary>

- **Profili del flusso di lavoro** sono set di override denominati riutilizzabili.
- Vengono assegnati in base a regole ordinate e sovrascrivono solo i campi compilati.
- I campi vuoti ereditano le impostazioni globali correnti del flusso di lavoro.

#### Campi profilo selezionati

- **Nome**: nome visualizzato utilizzato nella tabella delle regole e tabella dei file corrispondenti.
- **Azione**: forza una modalità di azione per i file corrispondenti. `Eredita pianificatore` consente al pianificatore di decidere; `Migliora e poi ricostruisci`, `Ricostruisci da PNG`, `Conserva originale`, e `Salta` forza questo risultato.
- **Formato DDS/dimensione DDS/Mipmap**: sovrascritture dell'output DDS opzionali applicate dopo che il file è stato abbinato.
- **Modello NCNN diretto/scala/piastrella/argomenti extra/post correzione**: sostituzioni facoltative dell'NCNN diretto per file. Questi contano solo quando il backend selezionato è diretto **Real-ESRGAN NCNN**.

#### Profili iniziali

- **Colore iniziale/Albedo**: linea di base batch-upscale per texture visibili in stile colore.
- **Normale iniziale**: preserva-first baseline per mappe delle normali.
- **Altezza / Spostamento iniziale**: preserva-first baseline per mappe scalari di altezza/spostamento.
- **Speculare iniziale**: preserva-first baseline per maschere scalari di tipo speculare.

- Gli antipasti sono pensati per essere valori predefiniti sensati, non risposte universali "migliori".
- Se una famiglia di file deve davvero essere sottoposta a ricostruzione o NCNN diretto, duplica lo starter e crea una variante più aggressiva.

</details>

<a id="workflow_rules"></a>

### Regole ordinate

<details>
<summary>Regole ordinate</summary>

- **Regole ordinate** vengono valutati dall'alto verso il basso con **prevale l'ultima corrispondenza**.
- Le regole con percorso esatto e quelle glob condividono un unico elenco.

#### Campi regola selezionati

- **Abilitato**: le regole disabilitate rimangono nell'elenco ma vengono ignorate.
- **Corrispondenza**: `Pattern glob` corrisponde al nome base o ai modelli di percorso relativo; `Percorso esatto` prende di mira un percorso relativo esatto.
- **Modello**: il glob o il percorso relativo esatto da abbinare.
- **Profilo del flusso di lavoro**: assegna uno dei profili di flusso di lavoro riutilizzabili sopra.
- **Semantico**: sovrascrittura semantica manuale opzionale come as `normal:normal` o `height:displacement`.
- **Profilo del pianificatore**: override facoltativo del profilo di elaborazione che modifica i presupposti del pianificatore come compressione preferita, spazio colore e comportamento di conservazione. Vedi [Profili del pianificatore](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#workflow_planner_profiles).
- **Spazio colore**: override opzionale dello spazio colore a livello di regola.
- **Politica alfa**: override opzionale della gestione alfa a livello di regola.
- **Percorso del pianificatore**: override opzionale del percorso che indica al pianificatore quale percorso intermedio preferire. Vedi [Percorsi del pianificatore](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#workflow_planner_paths).

#### Note sull'autore

- Inserisci regole generali della famiglia nella parte superiore e correzioni una tantum del percorso esatto nella parte inferiore.
- Usa l’ [File corrispondenti](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#workflow_matched_files) tabella quando desideri trasformare rapidamente le righe selezionate in regole di assegnazione del percorso esatto.
- Se non sei sicuro, esamina il risultato in **Politica di anteprima** prima di eseguirlo **Inizia**.

</details>

<a id="workflow_matched_files"></a>

### File corrispondenti

<details>
<summary>File corrispondenti</summary>

**File corrispondenti** è una tabella attiva per il set di corrispondenze del flusso di lavoro corrente: file DDS in **Radice DDS originale** che corrispondono anche alla cartella/filtro file corrente.

#### Colonne

- **Percorso**: percorso relativo all'interno della radice DDS originale corrente.
- **Semantico**: tipo/sottotipo semantico corrente dedotto o sovrascritto.
- **Regola**: l'ultima regola ordinata corrispondente.
- **Flusso di lavoro**: il profilo di flusso di lavoro assegnato, se presente.
- **Uscita DDS**: riepilogo effettivo dell'override dell'output DDS.
- **NCNN**: riepilogo effettivo dell'NCNN diretto per quel file.
- **Azione**: azione pianificata finale dopo che pianificatore, regola, profilo, backend e logica di sicurezza sono stati combinati.

- **Assegna profilo** crea nuove regole del percorso esatto per le righe selezionate.
- Poiché le regole ordinate sono vincenti per ultima, queste regole di assegnazione una tantum vengono aggiunte alla fine dell'elenco di regole corrente.

</details>

<a id="dds_output"></a>

### Uscita DDS & gestione temporanea

<details>
<summary>Uscita DDS &amp; gestione temporanea</summary>

> **ℹ️ Informazioni**
>
> **Uscita DDS** definisce le impostazioni predefinite di ricostruzione globale per i file che non ricevono un profilo di flusso di lavoro sovrascrivi.

- **Formato**: corrisponde al DDS originale o forza un formato DDS nativo supportato.
- **Dimensioni**: ricostruisce nella dimensione PNG, nella dimensione DDS originale o in una dimensione personalizzata.
- **Mipmap**: mantiene il conteggio originale, genera una catena completa, utilizza un singolo mip o forza un conteggio personalizzato.
- **Staging DDS**: se abilitata con un backend di upscaling, l'app converte innanzitutto i file DDS corrispondenti in una radice PNG di staging prima dell'esecuzione del backend.

- I profili flusso di lavoro possono sovrascriverli per file.
- Questo è il motivo per cui l'output DDS dovrebbe essere considerato come il livello predefinito globale, non sempre il risultato finale.

</details>

<a id="upscaling_backends"></a>

### Upscaling e backend

<details>
<summary>Upscaling e backend</summary>

L'app supporta tre modalità di alto livello in **Incrementamento**.

- **Disabilitato**: nessun backend di alto livello. Il flusso di lavoro può comunque ricostruire DDS dagli input PNG esistenti.
- **Real-ESRGAN NCNN**: backend in-app diretto con modello globale, scala, riquadro, argomenti aggiuntivi, comportamento di ripetizione/fallback e correzione post opzionale.
- **chaiNNer**: backend esterno basato su catena. La catena rimane la fonte della verità per ciò che realmente accade.

#### Note importanti

- Le sostituzioni NCNN dirette per file si applicano solo quando il backend selezionato è diretto **Real-ESRGAN NCNN**.
- Le regole automatiche delle texture e il comportamento del pianificatore continuano ad avere importanza anche quando è abilitato un backend di alto livello.
- **Riepilogo esecuzione** è la visualizzazione di preflight di sola lettura per le origini correnti, il backend, le preimpostazioni delle texture e il comportamento di esportazione.
- **Politica di anteprima** è la vista in pianta per file per il set di corrispondenze del flusso di lavoro corrente.

</details>

<a id="workflow_planner_profiles"></a>

### Profili del pianificatore

<details>
<summary>Profili del pianificatore</summary>

- **Profilo del pianificatore** è un profilo di elaborazione di basso livello utilizzato dal pianificatore.
- Influisce sul formato di texture preferito, sullo spazio colore, sulla policy alpha, sul suggerimento mip, sui tipi di percorso consentiti e sul comportamento preserva-prima.

- `color_default`: texture di colore visibili. Preferisce la gestione del colore compatibile con sRGB e il trattamento MIP dello stile colore.
- `color_cutout_alpha`: texture visibili con alfa ritagliato dove la copertura alfa dovrebbe essere preservata con maggiore attenzione.
- `ui_alpha`: texture visibili in stile interfaccia utente con alfa.
- `normal_bc5`: mappe delle normali. Lineare, orientato al BC5, preserva-first.
- `scalar_bc4`: dati scalari/maschera generici a canale singolo. Lineare, orientato a BC4, preserva-first.
- `scalar_high_precision_bc4`: mappe tecniche scalari idonee che possono utilizzare il percorso tecnico ad alta precisione anziché il percorso PNG visibile generico.
- `packed_mask_preserve_layout`: maschere di canali compressi e mappe di risposta. Preserva prima per evitare deviazioni del canale.
- `premultiplied_alpha_review_required`: contenuto alpha premoltiplicato che deve essere rivisto manualmente.
- `float_or_vector_preserve_only`: dati float, vettoriali o altri dati tecnici sensibili alla precisione che dovrebbero rimanere di sola conservazione.

In pratica, utilizza i profili del flusso di lavoro per il comportamento batch rivolto all'utente e utilizza i profili del pianificatore solo quando hai specificamente bisogno di modificare i presupposti tecnici del pianificatore per un file o una famiglia di file corrispondenti.

</details>

<a id="workflow_planner_paths"></a>

### Percorsi del pianificatore

<details>
<summary>Percorsi del pianificatore</summary>

**Percorso del pianificatore** sceglie il percorso intermedio che il pianificatore dovrebbe preferire per un file abbinato.

- `visible_color_png_path`: Percorso PNG per colore visibile: immagini intermedie generiche a 8 bit per texture di colore.
- `technical_preserve_path`: Percorso tecnico di conservazione: mantiene il DDS originale invariato perché il flusso attuale non è considerato affidabile per questa texture.
- `technical_high_precision_path`: Percorso tecnico ad alta precisione: usa PNG intermedi ad alta profondità di bit per le texture tecniche scalari idonee, invece del percorso generico per colore visibile.

#### Comportamento del back-end

- **Backend disabilitato**: il percorso a colori visibili viene ricostruito dagli input PNG correnti. Il percorso ad alta precisione può essere ricostruito da dati PNG validi con profondità di bit elevata, se presenti.
- **Diretto Real-ESRGAN NCNN**: il percorso del colore visibile è supportato. Il percorso tecnico ad alta precisione non è supportato nella tranche corrente, quindi il comportamento di conservazione vince quando viene scelto quel percorso.
- **chaiNNer**: solo il percorso del colore visibile è attendibile nella tranche corrente. I percorsi di conservazione tecnica/ad alta precisione rimangono prioritari.

1. Utilizza attentamente le sostituzioni del percorso del pianificatore.

- Forzare le texture tecniche su `visible_color_png_path` è intenzionalmente trattata come una scelta ad alto rischio.

</details>

#### Riferimenti

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/texture_workflow/README.md)
- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/replace_assistant/README.md)

[↑ Contenuto](#contents)

---

<a id="guide-mod-management"></a>

## Gestione delle mod

<details>
<summary>Indice della documentazione</summary>

- [Gestione delle mod](#mod_management)
- [Retrofit/Repackage](#mod_package_retrofit)
- [Creazione pacchetti mod & output](#mod_packaging)

</details>

<a id="mod_management"></a>

### Gestione delle mod

- DMM (Definitive Mod Manager) carica gli oggetti di CDMW nel gioco.
- Gestione delle mod tiene un elenco di pacchetti di oggetti .cdmw e li invia a DMM come un’unica mod.

1. In Mod, scegli Aggiungi pacchetti di oggetti e seleziona i file .cdmw.
1. Seleziona i pacchetti da inviare, oppure non selezionarne nessuno per inviarli tutti, e scegli **Invia a DMM**. La prima volta, scegli la cartella di DMM, quella che contiene DMM.exe, se CDMW non la trova.
1. In DMM, attiva la mod chiamata CDMW items, fai clic su Mount e avvia il gioco da DMM.

- I pacchetti salvati prima dell’introduzione dell’estensione .cdmw terminano con .cditem.
- Vengono comunque caricati e non richiedono alcuna conversione.

- Un nuovo invio sostituisce CDMW items.

1. Tieni tutti i tuoi oggetti CDMW in quell’unica mod: una mod DMM contiene tabelle complete di oggetti e negozi, quindi due mod di questo tipo sostituiscono gli oggetti l’una dell’altra.

- Ogni oggetto mantiene il suo ID da un invio all’altro, così i salvataggi ritrovano i propri oggetti; CDMW registra gli ID nella cartella .cdmw dentro la cartella del gioco.

Dopo un aggiornamento del gioco, invia di nuovo gli oggetti.

> [!NOTE]
> Un pacchetto rifiutato per una dipendenza di gioco incompatibile va prima aggiornato in Crea nuovo oggetto.

Una mod DMM che sostituisce le tabelle degli oggetti o dei negozi può nascondere gli oggetti di CDMW.

<a id="mod_package_retrofit"></a>

### Retrofit/Repackage

- La conversione delle mod tra gestori di mod non è più disponibile.
- Dall’aggiornamento del DLC di ottobre 2026 CDMW scrive mod solo per DMM (Definitive Mod Manager) e i nuovi oggetti anche come pacchetti .cdmw.

<a id="mod_packaging"></a>

### Creazione pacchetti mod & output

- **Costruisci mod** scrive pacchetti di file sciolti per DMM (Definitive Mod Manager).
- Gli altri gestori di mod non sono supportati dopo l’aggiornamento del DLC di ottobre 2026.

L'app mantiene separati l'output del flusso di lavoro normale e il pacchetto pronto per la modifica in modo da poter esaminare i risultati prima di inserirli in un gestore mod.

- **Radice di uscita** è la normale cartella dei risultati DDS per Texture Workflow.
- **Esportazione pronta per le mod** scrive un albero di file separati con prefisso pacchetto con `manifest.json` e metadati del gestore opzionali quando la modalità di esportazione è abilitata.
- **Gestori mod di destinazione**: i pacchetti vengono scritti per DMM. I pacchetti di mesh, texture e nuovi oggetti hanno strutture e limiti di compatibilità diversi. Mantieni intatti la struttura delle cartelle e i descrittori generati; non copiare le regole dei metadati da un altro flusso di lavoro.
- **Sostitutivo della texture** è solitamente il percorso più pulito per l'output di texture una tantum pronto per il mod perché inizia dal file modificato e dalla sua corrispondenza originale.
- **Esplora archivi** i flussi di lavoro delle patch sono operazioni esplicite e confermate con supporto di backup/ripristino dove implementato. Non fanno parte della normale navigazione.

Pratica consigliata: costruisci in una cartella di revisione, esamina in Confronta o in un visualizzatore esterno, quindi copia o indirizza il tuo gestore mod alla cartella finale mod-ready.

#### Riferimenti

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md#output-review-and-mod-management)

[↑ Contenuto](#contents)

---

<a id="guide-independent-item-packages"></a>

## Oggetti indipendenti

1. Usa nome e descrizione visibili per ciò che vede il giocatore.

- Gli identificatori tecnici automatici evitano collisioni note; Manuale è un'opzione avanzata.
- Cambiare il nome della cartella mod modifica i metadati del pacchetto, non l'identità dell'oggetto.
- Aggiornare un pacchetto indipendente esistente richiede di conservare esplicitamente l'identità del pacchetto selezionato.

1. **Aggiungi a una mod esistente** estende il pacchetto selezionato.
1. Controlla gli oggetti e i file inclusi prima di esportare.

- Pacchetto oggetto · .cdmw scrive un pacchetto portabile che conserva l’identità dell’oggetto.

1. Aggiungilo nella pagina Mod di Gestione delle mod e scegli **Invia a DMM**; DMM lo carica nel gioco.

#### Riferimenti

- [INDEPENDENT_ITEMS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/INDEPENDENT_ITEMS.md)
- [VIRTUAL_LOADER.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/VIRTUAL_LOADER.md)
- [INDEPENDENT_TEXTURES.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/INDEPENDENT_TEXTURES.md)

[↑ Contenuto](#contents)

---

<a id="guide-translations-and-text-search"></a>

## Traduzioni / Ricerca di testo

<details>
<summary>Indice della documentazione</summary>

- [Traduzioni](#translation_studio)
- [Ricerca di testo](#text_search)

</details>

<a id="translation_studio"></a>

### Traduzioni

- **Traduzioni** è l'area di lavoro del testo di gioco per `.paloc` tabelle.
- Mantiene in vista una lingua di lavoro e una lingua di riferimento opzionale, mentre le modifiche rimangono separate fino all'esportazione.

1. Apri file .paloc esistenti senza installare il gioco, oppure usa la cartella del gioco configurata per caricare le tabelle linguistiche attuali.

- L'esportazione conserva il percorso originale di ogni tabella nell'archivio e mantiene il pacchetto esistente in caso di errore.

- Scegli una lingua e un riferimento facoltativo, caricali, quindi cerca parole chiave e testo o filtra per gruppo.
- Fare doppio clic sulla colonna Testo per modificare. Evidenziazione, tooltip del testo originale, **Ripristina riga**, **Solo modificato**, e **Reimposta tutto** per mantenere esplicito l’insieme delle modifiche.
- La traduzione AI opzionale con chiave propria è disponibile nelle impostazioni dedicate; la normale modifica manuale non la richiede.
- L'esportazione scrive il linguaggio modificato come mod per il gestore supportato selezionato. La tabella di archivio spedita non viene modificata dalla normale modifica.

<a id="text_search"></a>

### Ricerca di testo

**Ricerca di testo** è per la ricerca di archivi o file separati in risorse simili a testo come `.xml`, `.json`, `.cfg`, `.lua`e formati simili.

- Cerca con anteprima e contesto di corrispondenza colorato per sintassi.
- Lavora con dati di archivio o cartelle di file separati.
- In Filtro del percorso, il testo semplice corrisponde in qualsiasi punto del percorso. Con \* o ? come caratteri jolly, \*.xml corrisponde ai nomi dei file e object/\* corrisponde a quella cartella a qualsiasi profondità.
- Con Regex attivato, ^ e $ indicano l'inizio e la fine di ogni riga.
- Esporta i risultati corrispondenti preservando la struttura delle cartelle.

#### Riferimenti

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/text_search/README.md)

[↑ Contenuto](#contents)

---

<a id="guide-formats-and-research"></a>

## Esplora formato / Ricerca

<details>
<summary>Indice della documentazione</summary>

- [Esplora formato](#format_explorer)
- [Ricerca](#research)

</details>

<a id="format_explorer"></a>

### Esplora formato

**Esplora formato** risponde alla domanda su quale sia il formato di gioco, fino a che punto la build corrente possa leggerlo o scriverlo e quale strumento di Workbench possieda il percorso di modifica supportato.

- Cerca o filtra per estensione e area, oppure mostra solo i formati attualmente modificabili.
- Seleziona una riga per leggere le prove e le limitazioni rimanenti, invece di considerare un colore di stato come prova.
- Lo strumento collega il percorso direttamente all'area di lavoro proprietaria. I dati provengono dallo stesso manifesto delle funzionalità del report di decodifica del progetto, quindi le due superfici condividono un'unica fonte di verità.

<a id="research"></a>

### Ricerca

Ricerca risorse studia le texture nella vista attuale di Esplora archivi: come si raggruppano in set, di che tipo è ogni texture, cosa vi fa riferimento e come le tue texture ricostruite si confrontano con gli originali.

> [!NOTE]
> Legge soltanto gli archivi e non modifica i file del gioco.

1. Carica gli archivi in Esplora archivi e filtralo sui file che vuoi studiare.
1. Apri Ricerca risorse in Utilità e fai clic su **Aggiorna la ricerca**. Set di texture, Revisione della classificazione, Mappa termica e Analisi della texture mostrano questa istantanea finché non aggiorni di nuovo; Riferimenti cerca nell'archivio corrente e Vincoli dell'interfaccia utente ha una propria scansione.
1. Scegli una pagina nella riga delle schede. Nella maggior parte delle pagine il pannello File di archivio a destra elenca gli stessi file; selezionane uno per vederne l'anteprima. Revisione della classificazione e Analisi della texture mostrano invece lì i propri dettagli.

| Pagina | Cosa mostra | Cosa fare |
| --- | --- | --- |
| Set di texture | Texture correlate raggruppate in set e il tipo assegnato a ciascuna texture. | Seleziona un set e fai clic su **Estrai insieme selezionato** per estrarre insieme le sue texture e i file sidecar. |
| Revisione della classificazione | Texture che non è stato possibile classificare con sicurezza, con anteprima e i motivi di ogni suggerimento. | Scegli un'etichetta. In Salva per, scegli questo file, i file sconosciuti di questa famiglia o i file sconosciuti delle famiglie selezionate. Rimuovi da elimina di nuovo le etichette salvate. |
| Riferimenti | Materiali, sidecar e file XML che puntano a una texture, oppure le texture usate da un materiale. | Fai clic su **Trova riferimenti** in File di archivio o fai doppio clic su un file. Puoi anche digitare un percorso nell'archivio e fare clic su Risolvi. |
| Vincoli dell'interfaccia utente | Texture dell'interfaccia la cui dimensione a schermo è fissata da un riquadro GetRect nell'XML dell'interfaccia del gioco. | Fai clic su **Scansione riferimenti UI Rect**. Ingrandire solo una texture del genere non la rende più grande nel gioco. |
| Mappa termica | Dove si concentrano le texture, ordinate per area di sistema, cartella e pacchetto. | Passa il mouse su una riga per vedere percorsi di esempio. |
| Analisi della texture | Catene di mip, normal map e budget di memoria delle tue texture ricostruite confrontate con gli originali. | In Texture, imposta entrambe le cartelle DDS, quella degli originali e quella delle tue texture ricostruite, poi aggiorna. Seleziona una riga per i dettagli o esporta il report in CSV o JSON. |
| Note | Le tue note e i tuoi tag su file di archivio, risultati di Ricerca di testo o file confrontati. | Scegli una destinazione, scrivi la nota e fai clic su **Salva nota**. Le note vengono salvate accanto all'EXE. |

- Le etichette salvate restano su questo PC.
- Le scansioni successive e le policy delle texture usate durante la build le riutilizzano.

> [!WARNING]
> - I tipi di texture e i riferimenti derivano da nomi di file, percorsi e file sidecar.
> - Considerali indizi da verificare, non la prova di come il gioco usa una texture.

#### Riferimenti

- [crimson-desert-research.md](https://github.com/Ratty123/CDMW-Full/blob/main/docs/crimson-desert-research.md)
- [archive_content_capabilities.v1.json](https://github.com/Ratty123/CDMW-Full/blob/main/schemas/archive_content_capabilities.v1.json)

[↑ Contenuto](#contents)

---

<a id="guide-settings-and-profiles"></a>

## Profilo e impostazioni

<details>
<summary>Indice della documentazione</summary>

- [Profilo e impostazioni](#profile_settings)
- [Finestra & layout](#window_layout)
- [Impostazioni, file e dipendenze](#settings_files)

</details>

<a id="profile_settings"></a>

### Profilo e impostazioni

- **Profilo > Esporta profilo** scrive sia la configurazione del flusso di lavoro che uno snapshot completo delle impostazioni.
- I profili correnti includono percorsi, regole/profili del flusso di lavoro, metadati del pacchetto mod, controlli attuali di Esplora archivi, aspetto, lingua, ripristino all'avvio, prestazioni, cache di archivio/preferenze di indicizzazione, controlli grafici di anteprima 3D, opzioni di sostituzione texture, preferenze del pennello/strumento Texture Editor, istruzioni di sicurezza e geometria della finestra salvata.

- Un profilo dell'app è un'istantanea dell'intera app, non un profilo separato per scheda. Include le preferenze per strumento e il layout della finestra separata all'interno di quel file di profilo.
- **Importa profilo** ripristina prima la configurazione del flusso di lavoro, quindi ricarica le impostazioni dell'app salvate nei controlli **Impostazioni** live, Sostituzione texture ed Editor texture.
- L'importazione rifiuta un file che non contiene né campi di configurazione né un'istantanea delle impostazioni, anziché accettarlo e ripristinando silenziosamente la configurazione ai valori predefiniti. Un profilo la cui istantanea delle impostazioni è vuota lascia inalterate le impostazioni memorizzate invece di cancellarle.
- I profili non salvano archivi aperti, documenti attivi o sessioni di progetto per scheda.
- **Esporta diagnostica** include lo stesso payload del profilo più log, riepiloghi della cache, analisi della catena, contesto di arresto anomalo quando disponibile, un riepilogo del problema pronto per essere incollato, README, licenza e avvisi di terze parti. I report rimangono locali finché non li esporti e li condividi.

**Impostazioni** contiene cinque pagine nell’elenco a sinistra: **Configurazione**, **Generale**, **Percorsi**, **Prestazioni**, e **Aspetto**.

- **Impostazioni / Configurazione** contiene l’inizializzazione dell’area di lavoro, il rilevamento degli strumenti esterni e lo stato degli assistenti per la creazione di risorse.
- **Impostazioni / Generali** riunisce il caricamento automatico degli archivi, la preferenza della cache, il ripristino dell’ultima scheda, le conferme di pulizia, il contesto diagnostico, la registrazione dettagliata di Esplora archivi e l’importazione o esportazione diretta dei profili. I filtri dell’archivio partono senza restrizioni dopo l’avvio.
- **Impostazioni / Percorsi** contiene le cartelle radice dei flussi di lavoro, le posizioni degli archivi, le cartelle radice del gioco o dei pacchetti e le cartelle di estrazione.
- **Impostazioni / Prestazioni** controlla le preimpostazioni del carico di lavoro, l'utilizzo del batch di elenchi di archivi/dell'helper nativo, l'indicizzazione opzionale dei file correlati DDS, le cache di anteprima e la memorizzazione nella cache dei pacchetti di anteprima.
- **Impostazioni / Aspetto** controlla il layout, il tema condiviso, la memoria delle dimensioni dei pannelli, tutte le 14 lingue integrate dell’app e i file di lingua personalizzati importati, i caratteri, la densità, i colori del registro e dell’anteprima e le impostazioni grafiche 3D predefinite. **Impostazioni di anteprima...** apre la finestra completa esistente delle impostazioni di anteprima e riutilizza gli stessi controlli attivi e valori memorizzati.

- L'esportazione della lingua scrive un file JSON con chiavi inglesi e valori tradotti.

1. Mantieni le chiavi invariate, modifica solo i valori, quindi importa il file da **Impostazioni**/Aspetto.

<a id="window_layout"></a>

### Finestra & layout

1. Scegli Compatto o Classico in **Impostazioni** > Aspetto > Layout, quindi riavvia.

Compatto è il valore predefinito; il layout salvato viene mantenuto.

Nel layout «Compatto», seleziona Discord sopra «Aiuto» nella barra laterale per aprire l’invito alla community nel browser predefinito.

<a id="settings_files"></a>

### Impostazioni, file e dipendenze

L'app memorizza le impostazioni locali e la cache di archivio accanto all'eseguibile o al checkout dell'origine locale.

- L’eseguibile portatile per Windows si chiama CDMW.exe.
- La versione è indicata in Informazioni o nelle proprietà del file di Windows; il file delle impostazioni mantiene il nome CrimsonDesertModWorkbench.cfg.

- **File di configurazione**: `CrimsonDesertModWorkbench.cfg`
- **Cache di archivio**: `workspace/cache`
- **README**: `README.md`
- **Licenza**: `LICENSE`
- **Di terze parti avvisi**: `THIRD_PARTY_NOTICES.md`

#### Requisiti esterni

- **cd-texture-dx.exe** è fornito in bundle e richiesto per l'anteprima DDS, la conversione da DDS a PNG, l'anteprima di confronto e la ricostruzione DDS.
- **Real-ESRGAN NCNN** e **chaiNNer** sono backend opzionali.

#### Riferimenti

- [Progetto Microsoft DirectXTex](https://github.com/microsoft/DirectXTex)
- [pagina di download di chaiNNer](https://chainner.app/download/)
- [Real-ESRGAN NCNN Vulcano](https://github.com/xinntao/Real-ESRGAN-ncnn-vulkan)
- [Crimson Desert Disimballatore](https://www.nexusmods.com/crimsondesert/mods/62)

[↑ Contenuto](#contents)

---

<a id="guide-troubleshooting-and-reporting"></a>

## Risoluzione dei problemi e limiti

<a id="troubleshooting"></a>

- **Mancante helper DDS nativo**: anteprima DDS e ricostruzione interrotta con un errore esplicito del backend nativo. Controlla che `cd-texture-dx.exe` è stato inserito nel pacchetto accanto all'app.
- **Modelli NCNN mancanti**: l'NCNN diretto richiede un eseguibile valido e una corrispondenza `.param` / `.bin` .
- **Nessun output PNG corrispondente**: se il backend selezionato non produce output PNG utilizzabile, la ricostruzione DDS non ha nulla da convertire.
- **Percorsi chaiNNer errati**: i percorsi della catena codificati possono far sì che la catena legga o scriva nella directory sbagliata.
- **Deriva della luminosità o dei dettagli**: confronta attentamente gli output, testa un altro modello o modifica la correzione post diretta-NCNN.
- **Limiti anteprima archivio**: layout DDS insoliti e scansioni di archivi molto grandi sono ancora i casi migliori.
- **Tecnico texture**: la gestione preserve-first è ancora l'impostazione predefinita più sicura per normali, maschere, canali compressi, vettori e altre mappe sensibili alla precisione.

<a id="dds-raw-preview"></a>

### Byte grezzi al posto dell’anteprima DDS

`Showing raw stored bytes because the decoded preview path failed.`

- Questo avviso può comparire per le voci DDS in Esplora archivi quando la normale decodifica dell’anteprima non riesce.
- CDMW mostra i byte memorizzati nell’archivio al posto dell’immagine decodificata.

> [!NOTE]
> È un avviso relativo alla visualizzazione alternativa, non un codice di errore numerato, e da solo non dimostra che il DDS sia danneggiato.

1. Apri Dettagli per la voce selezionata.
1. Copia l’intera riga dell’errore, compreso il testo dopo i due punti. `Decoded preview failed: ...`
1. **Includi** nella segnalazione il percorso completo della voce nell’archivio, il pacchetto, la versione di CDMW e l’azione che ha generato l’avviso.

L’errore sottostante può riguardare la decompressione dell’archivio, la ricostruzione di un DDS parziale o l’utilità DDS nativa.

> [!NOTE]
> Usa quell’errore per scegliere il passo successivo; questo avviso di visualizzazione alternativa non indica una soluzione universale.

`Readable strings from the first 128.0 KB of binary data:`

Sono frammenti stampabili trovati nei dati binari, non l’errore di decodifica.

> [!NOTE]
> Le stringhe illeggibili non identificano la causa.

`String scan truncated to keep the preview responsive.`

La ricerca si ferma dopo i primi 128 KB per mantenere reattiva l’anteprima.

> [!NOTE]
> Questo non significa che il file DDS stesso sia troncato.

Consulta gli errori e gli avvisi con nome nella [Biblioteca dei codici di errore](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#error_code_library).

### Segnala un problema

- **Segnala un problema** si trova sotto Sostienimi nella barra laterale e anche in Aiuto.
- **Includi** versione installata, azione esatta, passaggi di riproduzione, risultato previsto ed effettivo e configurazione pertinente del gioco o del gestore.
- Prepara e controlla bozza diagnostica e schermate prima di inviare.
- I rapporti vanno in una casella privata separata; mantieni privati i collegamenti alle prove.

#### Riferimenti

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#privacy-and-support)
- [SECURITY.md](https://github.com/Ratty123/CDMW-Full/blob/main/SECURITY.md)

[↑ Contenuto](#contents)

---

<a id="guide-error-code-library"></a>

## Biblioteca dei codici di errore

<details>
<summary>Indice della documentazione</summary>

- [Biblioteca dei codici di errore](#error_code_library)
- [Messaggi di errore degli archivi](#error_messages_archive)
- [Messaggi di errore dei formati di file](#error_messages_formats)
- [Messaggi di errore della mesh e della modifica](#error_messages_mesh)
- [Messaggi di errore dei materiali](#error_messages_materials)
- [Messaggi di errore delle texture](#error_messages_textures)
- [Messaggi di errore di creazione degli oggetti](#error_messages_items)
- [Messaggi di errore di posizionamento e animazione](#error_messages_placement)
- [Messaggi di errore dei pacchetti e del ripristino](#error_messages_packages)
- [Messaggi di errore degli oggetti indipendenti e del caricatore](#error_messages_independent)
- [Messaggi di errore di traduzione e dei fornitori](#error_messages_translations)
- [Messaggi di errore delle impostazioni e dell'avvio](#error_messages_settings)
- [Messaggi di errore di acquisizione e ricerca](#error_messages_capture)
- [Altri messaggi di errore dell'applicazione](#error_messages_other)
- [Errori di Windows e degli strumenti esterni](#external_errors)

</details>

<a id="error_code_library"></a>

### Biblioteca dei codici di errore

L'indice completo dei messaggi è conservato con questo Wiki nei file seguenti, perché GitHub limita il testo visualizzabile in una pagina. I file includono ogni messaggio indicizzato, la sua origine e il gruppo di rimedi. Il file JSON è destinato agli strumenti di ricerca e agli assistenti IA.

[Indice completo dei messaggi (JSON)](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/index.json#sha256=a80f21c72fdb818c660546f409ad91ef94833ac25044e238978e9c4445930cef)

Cerca il codice esatto del messaggio, del registro in tempo reale o del rapporto diagnostico. Maiuscole e minuscole sono distinte. Lo stesso codice può avere dettagli diversi; conserva il messaggio completo e l'azione che lo ha provocato.

La biblioteca comprende errori con nome, risultati di convalida e famiglie di codici diagnostici CDMW nel sorgente documentato. Alcuni codici registrati sono riservati e possono non comparire in tutte le versioni. Non attribuisce significati CDMW a errori Windows arbitrari, numeri d'uscita dei processi o errori di altri gestori.

I messaggi diagnostici sono citati senza modifiche per facilitarne la ricerca, compresi quelli inglesi. Le parentesi graffe indicano valori inseriti durante l'esecuzione o una famiglia di codici. Le indicazioni circostanti sono tradotte. I collegamenti al sorgente identificano il componente responsabile; la versione installata può differire dal sorgente attualmente online.

Leggi la gravità nel rapporto effettivo: error, fatal e blocker normalmente fermano l'operazione; warning richiede una verifica; info e le acquisizioni riuscite non sono errori. Un risultato obsoleto viene di norma scartato per proteggere il lavoro più recente. Un controllo riuscito non dimostra aspetto, comportamento nel gioco o compatibilità dei salvataggi.

Prima di ritentare una scrittura, esamina destinazione e rapporto di ripristino. Conserva input originale e backup. Non aggirare i blocchi di sicurezza, eliminare file di ripristino o reinstallare ripetutamente le mod per cancellare un codice. Se la causa resta incerta, usa Segnala un problema includendo codice, dettagli completi, versione di CDMW, gestore scelto e passaggi per riprodurlo.

L'indice include errori senza codice, rifiuti di convalida, avvisi e diagnostica nativa o dei programmi ausiliari. Cerca una parte distintiva del messaggio oltre al codice. Parentesi graffe e segnaposto percentuali rappresentano valori di esecuzione come percorsi, numeri o errori precedenti; non sono testo da digitare.

Ogni gruppo presenta cause possibili e rimedi, seguiti dai messaggi e dai file sorgente responsabili. Una causa è un indizio, non una diagnosi dimostrata dal solo testo. Segui eventuali istruzioni più specifiche dell'errore effettivo. Lo stesso messaggio può provenire da strumenti diversi.

L'analisi copre il Python dell'applicazione, gli strumenti delle funzionalità e gli ausiliari Rust, C++ e .NET del progetto. Sono esclusi test unitari, ambienti di prova di sviluppo, file generati e librerie esterne incorporate. Una voce può appartenere a un ausiliario facoltativo o a un percorso protetto non usato dalla versione installata.

Alcuni errori contengono solo un'eccezione, un messaggio del sistema, una risposta del fornitore o l'output di un sottoprocesso fornito durante l'esecuzione. I testi possibili non formano un elenco CDMW finito. La guida agli errori esterni spiega come identificarne l'origine e conservare i dettagli diagnostici necessari.

- [Messaggi di errore degli archivi](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#error_messages_archive)
- [Messaggi di errore dei formati di file](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#error_messages_formats)
- [Messaggi di errore della mesh e della modifica](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#error_messages_mesh)
- [Messaggi di errore dei materiali](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#error_messages_materials)
- [Messaggi di errore delle texture](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#error_messages_textures)
- [Messaggi di errore di creazione degli oggetti](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#error_messages_items)
- [Messaggi di errore di posizionamento e animazione](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#error_messages_placement)
- [Messaggi di errore dei pacchetti e del ripristino](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#error_messages_packages)
- [Messaggi di errore degli oggetti indipendenti e del caricatore](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#error_messages_independent)
- [Messaggi di errore di traduzione e dei fornitori](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#error_messages_translations)
- [Messaggi di errore delle impostazioni e dell'avvio](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#error_messages_settings)
- [Messaggi di errore di acquisizione e ricerca](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#error_messages_capture)
- [Altri messaggi di errore dell'applicazione](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#error_messages_other)
- [Errori di Windows e degli strumenti esterni](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#external_errors)

<a id="errors-native_tools"></a>

<details>
<summary><strong>Identificatori dei programmi nativi e degli strumenti delle funzionalità</strong></summary>

Questi identificatori provengono da ausiliari nativi, attività sulle texture e convalide degli strumenti. Un nome di enumerazione o stato nativo numerico identifica il componente che segnala l'errore; non è un numero di errore Windows. Consulta il messaggio e la sezione corrispondente per cause e rimedi. Se mancano rapporti o la pubblicazione fallisce, controlla output dell'ausiliario e destinazione finale prima di riprovare.

**`ArchiveError::Cancelled`**

- [Operazioni annullate](#errors-recovery-cancelled)
- `operation cancelled`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::CountOverflow`**

- [Limiti di risorse e formati](#errors-recovery-limits)
- `archive table count is not representable`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::DecodedSize`**

- [Dati del file non validi o incompleti](#errors-recovery-format)
- `decoded entry size mismatch: expected {expected}, actual {actual}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::EmptyPath`**

- [Nessun elemento da elaborare](#errors-recovery-empty)
- `virtual path is empty for entry {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::EntryTooLarge`**

- [Limiti di risorse e formati](#errors-recovery-limits)
- `archive entry exceeds configured limit ({actual} > {limit} bytes)`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::IndexTooLarge`**

- [Limiti di risorse e formati](#errors-recovery-limits)
- `archive index exceeds configured limit ({actual} > {limit} bytes)`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::InvalidArchiveRoot`**

- [Valori o selezioni non validi](#errors-recovery-input)
- `invalid archive root: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::InvalidPathOffset`**

- [Valori o selezioni non validi](#errors-recovery-input)
- `invalid virtual path record at offset {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::InvalidPayloadIndex`**

- [Dati del file non validi o incompleti](#errors-recovery-format)
- `payload index {payload_index} is outside the PAZ table`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::Io`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)
- `I/O error: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::Lz4`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)
- `LZ4 block failed: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::PartialDds`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)
- `Partial DDS reconstruction failed: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::PathCycle`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)
- `virtual path parent cycle at offset {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::PathLimit`**

- [Limiti di risorse e formati](#errors-recovery-limits)
- `virtual path exceeds configured depth or byte limit`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::PayloadRange`**

- [Dati del file non validi o incompleti](#errors-recovery-format)
- `payload range is outside {path}: offset={offset}, size={size}, file={file_size}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::SourceChanged`**

- [Stato modificato o non aggiornato](#errors-recovery-stale)
- `source file changed during read: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::SparseDds`**

- [Dati del file non validi o incompleti](#errors-recovery-format)
- `Sparse DDS reconstruction failed: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::TooManyEntries`**

- [Limiti di risorse e formati](#errors-recovery-limits)
- `archive contains {actual} entries, exceeding configured limit {limit}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::Truncated`**

- [Dati del file non validi o incompleti](#errors-recovery-format)
- `archive index is truncated while reading {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::UnsupportedCompression`**

- [Operazioni non supportate](#errors-recovery-unsupported)
- `unsupported archive compression type {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::UnsupportedEncryption`**

- [Operazioni non supportate](#errors-recovery-unsupported)
- `unsupported archive encryption type {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`CDMW_ARCHIVE_BUFFER_TOO_SMALL`**

- [Limiti di risorse e formati](#errors-recovery-limits)
- `CDMW_ARCHIVE_BUFFER_TOO_SMALL = 5`

**Fonte**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_ARCHIVE_FORMAT_ERROR`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)
- `CDMW_ARCHIVE_FORMAT_ERROR = 3`

**Fonte**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_ARCHIVE_INVALID_ARGUMENT`**

- [Valori o selezioni non validi](#errors-recovery-input)
- `CDMW_ARCHIVE_INVALID_ARGUMENT = 1`

**Fonte**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_ARCHIVE_IO_ERROR`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)
- `CDMW_ARCHIVE_IO_ERROR = 2`

**Fonte**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_ARCHIVE_UNSUPPORTED`**

- [Operazioni non supportate](#errors-recovery-unsupported)
- `CDMW_ARCHIVE_UNSUPPORTED = 4`

**Fonte**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_FULL_ARCHIVE_BUFFER_TOO_SMALL`**

- [Limiti di risorse e formati](#errors-recovery-limits)
- `CDMW_FULL_ARCHIVE_BUFFER_TOO_SMALL = 5`

**Fonte**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_FULL_ARCHIVE_FORMAT_ERROR`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)
- `CDMW_FULL_ARCHIVE_FORMAT_ERROR = 3`

**Fonte**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_FULL_ARCHIVE_INVALID_ARGUMENT`**

- [Valori o selezioni non validi](#errors-recovery-input)
- `CDMW_FULL_ARCHIVE_INVALID_ARGUMENT = 1`

**Fonte**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_FULL_ARCHIVE_IO_ERROR`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)
- `CDMW_FULL_ARCHIVE_IO_ERROR = 2`

**Fonte**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_FULL_ARCHIVE_UNSUPPORTED`**

- [Operazioni non supportate](#errors-recovery-unsupported)
- `CDMW_FULL_ARCHIVE_UNSUPPORTED = 4`

**Fonte**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_MESH_AUTHORITY_REJECTED`**

- [Valori o selezioni non validi](#errors-recovery-input)
- `CDMW_MESH_AUTHORITY_REJECTED = 2`

**Fonte**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_BUFFER_TOO_SMALL`**

- [Limiti di risorse e formati](#errors-recovery-limits)
- `CDMW_MESH_INTERACTION_BUFFER_TOO_SMALL = 9`

**Fonte**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_BUSY`**

- [File in uso](#errors-recovery-locked)
- `CDMW_MESH_INTERACTION_BUSY = 7`

**Fonte**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_INTERNAL_ERROR`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)
- `CDMW_MESH_INTERACTION_INTERNAL_ERROR = 11`

**Fonte**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_INVALID_ARGUMENT`**

- [Valori o selezioni non validi](#errors-recovery-input)
- `CDMW_MESH_INTERACTION_INVALID_ARGUMENT = 1`

**Fonte**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_INVALID_SIZE`**

- [Valori o selezioni non validi](#errors-recovery-input)
- `CDMW_MESH_INTERACTION_INVALID_SIZE = 2`

**Fonte**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_INVALID_STATE`**

- [Valori o selezioni non validi](#errors-recovery-input)
- `CDMW_MESH_INTERACTION_INVALID_STATE = 8`

**Fonte**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_REJECTED`**

- [Valori o selezioni non validi](#errors-recovery-input)
- `CDMW_MESH_INTERACTION_REJECTED = 10`

**Fonte**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_REVISION_MISMATCH`**

- [Stato modificato o non aggiornato](#errors-recovery-stale)
- `CDMW_MESH_INTERACTION_REVISION_MISMATCH = 6`

**Fonte**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_SESSION_EXISTS`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)
- `CDMW_MESH_INTERACTION_SESSION_EXISTS = 5`

**Fonte**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_SESSION_NOT_FOUND`**

- [File o risorse mancanti](#errors-recovery-missing)
- `CDMW_MESH_INTERACTION_SESSION_NOT_FOUND = 4`

**Fonte**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_UNSUPPORTED_VERSION`**

- [Impostazioni, schemi e versioni](#errors-recovery-configuration)
- `CDMW_MESH_INTERACTION_UNSUPPORTED_VERSION = 3`

**Fonte**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`EmbeddedWindowError::InvalidParentHandle`**

- [Valori o selezioni non validi](#errors-recovery-input)
- `embedded parent HWND is invalid`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_win32_embed/src/lib.rs)

**`EmbeddedWindowError::UnexpectedWindowHandle`**

- [Valori o selezioni non validi](#errors-recovery-input)
- `the created window is not a Win32 window`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_win32_embed/src/lib.rs)

**`EmbeddedWindowError::UnsupportedPlatform`**

- [Operazioni non supportate](#errors-recovery-unsupported)
- `embedded child windows are supported on Windows only`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_win32_embed/src/lib.rs)

**`EmbeddedWindowError::WindowHandleUnavailable`**

- [File o risorse mancanti](#errors-recovery-missing)
- `the created window has no native HWND`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_win32_embed/src/lib.rs)

**`EvidenceError::DestinationExists`**

- [Output esistente o in conflitto](#errors-recovery-conflict)
- `destination already exists; refusing non-atomic replacement: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_evidence/src/lib.rs)

**`EvidenceError::InvalidDestination`**

- [Nessun elemento da elaborare](#errors-recovery-empty)
- `destination has no usable file name: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_evidence/src/lib.rs)

**`EvidenceError::Io`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)
- `I/O error: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_evidence/src/lib.rs)

**`EvidenceError::Json`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)
- `JSON error: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_evidence/src/lib.rs)

**`FormatError::EmptyGeometry`**

- [Nessun elemento da elaborare](#errors-recovery-empty)
- `no validated renderable geometry was found`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::InvalidHeader`**

- [Dati del file non validi o incompleti](#errors-recovery-format)
- `mesh header is invalid`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::InvalidIndex`**

- [Limiti di risorse e formati](#errors-recovery-limits)
- `mesh contains an out-of-range triangle index`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::InvalidMagic`**

- [Operazioni non supportate](#errors-recovery-unsupported)
- `mesh container magic is unsupported`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::InvalidSkeleton`**

- [Valori o selezioni non validi](#errors-recovery-input)
- `PAB skeleton hierarchy is invalid: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::NonFiniteGeometry`**

- [Dati del file non validi o incompleti](#errors-recovery-format)
- `mesh contains non-finite decoded geometry`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::ParDecompression`**

- [Dati del file non validi o incompleti](#errors-recovery-format)
- `compressed PAR section failed to decompress: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::ResourceLimit`**

- [Limiti di risorse e formati](#errors-recovery-limits)
- `mesh table exceeds configured resource limits`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::Truncated`**

- [Limiti di risorse e formati](#errors-recovery-limits)
- `{0} input is too small or truncated`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::UnsupportedExtension`**

- [Operazioni non supportate](#errors-recovery-unsupported)
- `unsupported mesh extension`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::UnsupportedLayout`**

- [Operazioni non supportate](#errors-recovery-unsupported)
- `unsupported or ambiguous mesh layout: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`HairError::Cancelled`**

- [Operazioni annullate](#errors-recovery-cancelled)
- `Hair preparation cancelled`

**Fonte**: [`hair.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/hair.rs)

**`HairError::Invalid`**

- [Valori o selezioni non validi](#errors-recovery-input)
- `Invalid hair authoring state: {0}`

**Fonte**: [`hair.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/hair.rs)

**`InteractionError::Busy`**

- [File in uso](#errors-recovery-locked)
- `another modal operator already owns pointer input`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::InvalidShape`**

- [Valori o selezioni non validi](#errors-recovery-input)
- `selection shape contains invalid coordinates`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::InvalidTransition`**

- [Valori o selezioni non validi](#errors-recovery-input)
- `operator transition is invalid`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::Mesh`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)
- `mesh operation failed: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::ShapeLimit`**

- [Limiti di risorse e formati](#errors-recovery-limits)
- `selection shape exceeds the retained-point limit`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::StaleSnapshot`**

- [Stato modificato o non aggiornato](#errors-recovery-stale)
- `interaction snapshot is stale`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`LoaderError::Busy`**

- [File in uso](#errors-recovery-locked)
- `the bounded loader queue is busy`

**Fonte**: [`loader.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/loader.rs)

**`LoaderError::Disconnected`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)
- `the loader worker is no longer available`

**Fonte**: [`loader.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/loader.rs)

**`MaterialSidecarError::InvalidEncoding`**

- [Dati del file non validi o incompleti](#errors-recovery-format)
- `material sidecar is not valid UTF-8`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`MaterialSidecarError::ResourceLimit`**

- [Limiti di risorse e formati](#errors-recovery-limits)
- `material sidecar exceeds the {MATERIAL_SIDECAR_MAX_BYTES}-byte resource limit`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`MeshError::EmptyOperation`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)
- `operation has no eligible elements`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::InvalidSource`**

- [Valori o selezioni non validi](#errors-recovery-input)
- `source document contains an invalid vertex or face`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::Invariant`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)
- `topology invariant failed: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::MissingLod`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)
- `source document has no editable LOD`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::ResourceLimit`**

- [Limiti di risorse e formati](#errors-recovery-limits)
- `resource limit exceeded`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::StaleHandle`**

- [Stato modificato o non aggiornato](#errors-recovery-stale)
- `stale or missing element handle`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`OracleError::Cancelled`**

- [Operazioni annullate](#errors-recovery-cancelled)
- `export cancelled`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::CountOverflow`**

- [Limiti di risorse e formati](#errors-recovery-limits)
- `resource count is not representable`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::DestinationExists`**

- [Output esistente o in conflitto](#errors-recovery-conflict)
- `output already exists: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::Evidence`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)
- `evidence error: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::Io`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)
- `I/O error: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::Json`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)
- `JSON error: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`RenderError::Device`**

- [Errori grafici e di rendering](#errors-recovery-gpu)
- `wgpu device request failed: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::GpuFault`**

- [Errori grafici e di rendering](#errors-recovery-gpu)
- `GPU rendering stopped: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::InvalidOverlay`**

- [Valori o selezioni non validi](#errors-recovery-input)
- `overlay line geometry is invalid: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::InvalidSnapshot`**

- [Valori o selezioni non validi](#errors-recovery-input)
- `draw snapshot material ownership is invalid: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::NoAdapter`**

- [Errori grafici e di rendering](#errors-recovery-gpu)
- `no Direct3D 12 adapter is available`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::ResourceLimit`**

- [Errori grafici e di rendering](#errors-recovery-gpu)
- `draw snapshot exceeds GPU index limits`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::Surface`**

- [Errori grafici e di rendering](#errors-recovery-gpu)
- `window surface creation failed: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::SurfaceFormat`**

- [Nessun elemento da elaborare](#errors-recovery-empty)
- `window surface has no supported format`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::SurfaceFrame`**

- [Errori grafici e di rendering](#errors-recovery-gpu)
- `surface frame failed: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::Texture`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)
- `DDS texture upload failed: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`ReplayError::Interaction`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)
- `interaction failed: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_replay/src/lib.rs)

**`ReplayError::InvalidOrdinal`**

- [File o risorse mancanti](#errors-recovery-missing)
- `replay references an element ordinal that does not exist`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_replay/src/lib.rs)

**`ReplayError::Mesh`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)
- `mesh operation failed: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_replay/src/lib.rs)

**`SessionError::InvalidManifest`**

- [Valori o selezioni non validi](#errors-recovery-input)
- `CDMW session manifest is invalid: {0}`

**Fonte**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`SessionError::InvalidPayload`**

- [Dati del file non validi o incompleti](#errors-recovery-format)
- `CDMW session payload is invalid: {0}`

**Fonte**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`SessionError::Io`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)
- `CDMW session IO failed: {0}`

**Fonte**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`SessionError::Json`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)
- `CDMW session JSON failed: {0}`

**Fonte**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`SessionError::Protocol`**

- [Impostazioni, schemi e versioni](#errors-recovery-configuration)
- `CDMW session protocol failed: {0}`

**Fonte**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`TextureError::InvalidDimensions`**

- [Valori o selezioni non validi](#errors-recovery-input)
- `DDS dimensions or mip count are invalid`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::InvalidHeader`**

- [Dati del file non validi o incompleti](#errors-recovery-format)
- `DDS magic or header size is invalid`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::InvalidPixelPayload`**

- [Dati del file non validi o incompleti](#errors-recovery-format)
- `RGBA8 pixel payload length does not match the requested DDS dimensions`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::ResourceLimit`**

- [Limiti di risorse e formati](#errors-recovery-limits)
- `DDS payload exceeds the {DDS_MAX_PAYLOAD_BYTES}-byte resource limit`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::Truncated`**

- [File o risorse mancanti](#errors-recovery-missing)
- `DDS header is missing or truncated`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::TruncatedPayload`**

- [Dati del file non validi o incompleti](#errors-recovery-format)
- `DDS mip payload is truncated`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::UnsupportedDecode`**

- [Operazioni non supportate](#errors-recovery-unsupported)
- `DDS format is not supported for CPU material composition`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::UnsupportedUpload`**

- [Errori grafici e di rendering](#errors-recovery-gpu)
- `DDS format or resource kind is not supported for direct 2D GPU upload`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`accepted`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`access_denied`**

- [Accesso negato](#errors-recovery-permission)

**Fonte**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`animation_family_mismatch`**

- [Errori di output e pubblicazione](#errors-recovery-write)
- `{operation.operation_id} would write {command.game_path}, which is in the {family} family — not one of this equipment unit's target families ({', '.join(scope.allowed_animation_families)})`
- `{path} belongs to the {family} family, which is not one of the selected equipment unit's target families ({', '.join(sorted(allowed_families))})`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`animation_out_of_scope`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)
- `{operation.operation_id} would replace {command.game_path}, which its own animation target allowlist does not name`
- `{path} would be replaced but is not in the operation's animation target allowlist`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`atomic_publication_failed`**

- [Errori di output e pubblicazione](#errors-recovery-write)

**Fonte**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`case_left_behind`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)
- `{link.part_name} ({link.role}) stays on its old socket while {unit.primary_part} moves; the two may separate or snap`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`case_not_handled`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)
- `{unit.primary_part} moves but its {link.role} {link.part_name} was not, and no exception was confirmed`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`descriptor_file_out_of_scope`**

- [Errori di output e pubblicazione](#errors-recovery-write)
- `{path} changed but is not a descriptor file the selected operation may write`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`descriptor_out_of_scope`**

- [Valori o selezioni non validi](#errors-recovery-input)
- `{operation.operation_id} changed {command.target}, which its own allowlist does not name ({', '.join(scope.allowed_descriptor_parts) or 'nothing'})`
- `{part} changed but is not part of the selected operation (allowed: {', '.join(sorted(allowed_parts)) or 'none'})`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`destination_unrecorded`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)
- `This placement operation did not record its destination socket, so the orientation zone check could not run`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`donor_risk`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`foreign_command`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)
- `{operation.operation_id} carries commands from {', '.join(sorted(stray))}`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`invalid_decode_request`**

- [Operazioni non supportate](#errors-recovery-unsupported)
- `unsupported output pixel type: {output_pixel_type}`

**Fonte**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`invalid_encode_request`**

- [Valori o selezioni non validi](#errors-recovery-input)

**Fonte**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`invalid_path`**

- [Valori o selezioni non validi](#errors-recovery-input)

**Fonte**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`invalid_png_input`**

- [Valori o selezioni non validi](#errors-recovery-input)

**Fonte**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`invalid_report_json`**

- [Valori o selezioni non validi](#errors-recovery-input)

**Fonte**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`io_error`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)

**Fonte**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`large_replacement`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)
- `{len(changed.animation_paths)} animation files would be replaced`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`locked`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)

**Fonte**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`missing`**

- [File o risorse mancanti](#errors-recovery-missing)

**Fonte**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`missing_input`**

- [File o risorse mancanti](#errors-recovery-missing)
- `PNG input does not exist: {request.input_path}`

**Fonte**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`missing_job_results`**

- [File o risorse mancanti](#errors-recovery-missing)
- `native report omitted {len(missing_jobs)} requested job(s)`

**Fonte**: [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`missing_report`**

- [File o risorse mancanti](#errors-recovery-missing)

**Fonte**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`missing_report_items`**

- [File o risorse mancanti](#errors-recovery-missing)

**Fonte**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`model_mismatch`**

- [Valori o selezioni non validi](#errors-recovery-input)
- `The selected operations belong to different characters: {', '.join(sorted(models))}`
- `{operation.operation_id} is scoped to {operation.scope.model} but its equipment unit belongs to {unit.model}`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`native_decode_failed`**

- [Dati del file non validi o incompleti](#errors-recovery-format)
- `native texture decode item failed`

**Fonte**: [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`native_helper_missing`**

- [Programmi ausiliari mancanti o incompatibili](#errors-recovery-helper)

**Fonte**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`native_item_failed`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)

**Fonte**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`nonzero_returncode`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)

**Fonte**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`operation_conflict`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`orientation_unreviewed`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)
- `The aim for {', '.join(sorted(borrowed_aims))} was borrowed or authored by hand and has not been marked reviewed`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`orientation_zone_mismatch`**

- [Valori o selezioni non validi](#errors-recovery-input)
- `{command.target} hangs on {destination} ({want_zone}) but is aimed by {child}, which belongs to the {have_zone}`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`overwrite_rejected`**

- [Output esistente o in conflitto](#errors-recovery-conflict)
- `output exists and overwrite=false: {request.output_path}`

**Fonte**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`path_too_long`**

- [Limiti di risorse e formati](#errors-recovery-limits)

**Fonte**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`placement_missing`**

- [File o risorse mancanti](#errors-recovery-missing)
- `{operation.operation_id} is a placement operation but records no route change, so nothing would move`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preparation_blocked`**

- [Valori o selezioni non validi](#errors-recovery-input)
- `The operation contains blocked preparation checks`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preparation_invalid`**

- [Valori o selezioni non validi](#errors-recovery-input)
- `The operation preparation record is invalid`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preparation_mismatch`**

- [Dati del file non validi o incompleti](#errors-recovery-format)
- `The operation payload differs from its reviewed preparation`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preparation_source_changed`**

- [Stato modificato o non aggiornato](#errors-recovery-stale)
- `Preparation source changed; refresh and prepare the operation again: {path}`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preview_deferred_by_environment`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)

**Fonte**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`shared_socket_modified`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)
- `{socket_name} is used by {', '.join(users)} and was changed in place; clone it and reroute only this operation's rows`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`socket_file_out_of_scope`**

- [Errori di output e pubblicazione](#errors-recovery-write)
- `{operation.operation_id} changed {command.game_path}, which its own allowlist does not name`
- `{path} changed but is not a socket file the selected operation may write`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`undefined_socket`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)
- `{command.target}.{command.field_name} points at {command.text}, which no packaged file defines`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`unknown_operation`**

- [Valori o selezioni non validi](#errors-recovery-input)
- `Operation {oid} is not in the session history, so it cannot be packaged`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`unsafe_dds_input`**

- [Errori inattesi o inoltrati](#errors-recovery-internal)

**Fonte**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

</details>

<a id="errors-archive"></a>

<details>
<summary><strong>Operazioni sugli archivi</strong></summary>

Questi codici provengono dal processo degli archivi, dal collegamento con CDMW o dal ripristino del catalogo. La lettura, ricerca o esportazione interessata si ferma; l'errore da solo non indica un archivio corrotto. Verifica percorso e fase segnalati. Chiudi operazioni concorrenti, controlla accesso e spazio libero e riprova. Dopo aggiornamenti del gioco o delle mod, riesamina le fonti attuali. Per ausiliari mancanti o incompatibili usa una distribuzione CDMW completa e coerente. Arresti, errori di protocollo o timeout ripetuti richiedono il rapporto copiato.

**`backend_incompatible`**

- L'ausiliario o la libreria degli archivi non funziona con questa versione o architettura. Usa componenti corrispondenti.

**Fonte**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`backend_unavailable`**

- `The standalone archive backend is unavailable.`

**Fonte**: [`controller.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/controller.py), [`filter_workers.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/filter_workers.py), [`scan_lifecycle.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/scan_lifecycle.py)

**`client_shutdown`**

- `Archive backend request stopped during application shutdown.`

**Fonte**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`dispatch_failed`**

- CDMW non ha potuto inviare la richiesta all'archivio. Esamina l'eccezione e riprova dopo aver ripristinato la connessione.

**Fonte**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`duplicate_request`**

- `The request id is already active.`

**Fonte**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`file_sharing`**

- [File in uso](#errors-recovery-locked)

**Fonte**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`invalid_archive`**

- Il lettore nativo ha rifiutato il formato dell'archivio. Verifica che indice e dati corrispondano; questo codice da solo non dimostra un danneggiamento.

**Fonte**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`invalid_data`**

- Il processo ausiliario ha trovato dati con una struttura inattesa. Conserva l'input e includi i dettagli nel rapporto.

**Fonte**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`invalid_result`**

- `Archive backend returned an invalid result.`

**Fonte**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`invalid_stream_payload`**

- `Archive backend returned an invalid {kind} payload.`

**Fonte**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`item_names_unavailable`**

- Non è stato possibile preparare il catalogo dei nomi degli oggetti. Controlla l'origine o l'avviso di indicizzazione e ripeti la scansione.
- `Item-name indexing did not produce an available catalogue.`

**Fonte**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py), [`remote_finder_warmup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/remote_finder_warmup.py)

**`operation_timeout`**

- [Timeout](#errors-recovery-timeout)

**Fonte**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`permission_denied`**

- [Accesso negato](#errors-recovery-permission)

**Fonte**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`process_start_failed`**

- `Archive backend process failed to start: {detail}`

**Fonte**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`protocol_failure`**

- La comunicazione con il processo degli archivi era non valida o incompleta. Riavvia con componenti corrispondenti e segnala i guasti ripetuti.

**Fonte**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py), [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`protocol_mismatch`**

- `Unsupported worker protocol version.`

**Fonte**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`query_recovery_failed`**

- `Archive query could not be retried after worker restart.`
- `Recovered query could not be dispatched.`
- `Recovered query target has an unsupported payload.`

**Fonte**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`recovery_fingerprint_changed`**

- `Archive sources changed while the worker was restarting; stale queries were not retried.`

**Fonte**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`recovery_open_failed`**

- `Archive session reopen could not be dispatched.`

**Fonte**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`recovery_session_missing`**

- `Archive session could not be reopened after worker restart.`

**Fonte**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`request_stalled`**

- `Archive operation stopped making progress for five minutes.`

**Fonte**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`source_missing`**

- [File o risorse mancanti](#errors-recovery-missing)

**Fonte**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`stale_generation`**

- `Archive backend request was superseded before dispatch.`
- `Archive backend response was invalidated by a newer UI generation.`

**Fonte**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`stale_response`**

- `Archive backend response correlation failed.`

**Fonte**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`startup_timeout`**

- L'ausiliario degli archivi non era pronto entro il limite di avvio. Controlla file mancanti, blocchi di sicurezza e parte finale del registro diagnostico.
- `Archive backend did not become ready within 10 seconds.`

**Fonte**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`unknown_error`**

- Il componente in errore non ha fornito un codice riconosciuto. Conserva messaggio completo e rapporto diagnostico.

**Fonte**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`unsupported_ignored_folders`**

- `The archive backend does not support custom ignored folders. Update or rebuild CDMW before scanning with these exclusions.`

**Fonte**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`unsupported_operation`**

- [Operazioni non supportate](#errors-recovery-unsupported)
- `Unsupported worker operation '{request.Operation}'.`

**Fonte**: [`WorkerRuntime.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerRuntime.cs), [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`worker_crashed`**

- `Archive backend stopped unexpectedly.`
- `The archive worker exited before this operation could start.`
- `Unresponsive archive worker is being stopped.`

**Fonte**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py), [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`worker_failure`**

- Il processo ausiliario ha generato un'eccezione non classificata. Per la diagnosi serve il dettaglio completo.
- `Archive backend request failed.`

**Fonte**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py), [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`worker_missing`**

- Manca l'eseguibile degli archivi o una libreria necessaria. Ripristina un'installazione CDMW completa con componenti corrispondenti.

**Fonte**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py), [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`write_failed`**

- `Archive backend request could not be written.`

**Fonte**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

</details>

<a id="errors-mesh_runtime"></a>

<details>
<summary><strong>Esecuzione dell&#x27;Editor mesh</strong></summary>

Questi codici stabili identificano consegna dei materiali, modifiche della vista, sessioni di editing, riscrittura e pubblicazione dei pacchetti. Per texture mancanti risolvi le dipendenze importate. Se il renderer fallisce, conserva una bozza completata e riapri l'editor. Attendi le modifiche pendenti; annulla una modifica rifiutata o torna all'ultima mesh accettata. Controlla l'uscita prima di ritentare una generazione fallita. I codici di generazione obsoleta normalmente scartano una vecchia risposta senza richiedere azioni, salvo che anche l'operazione corrente sia bloccata.

**`EDIT_FINISH_PENDING_COMMANDS`**

- La finalizzazione attende comandi di modifica pendenti. Lasciali terminare prima di concludere.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`EDIT_REQUEST_STALE`**

- La risposta di modifica appartiene a una richiesta precedente e non può cambiare la mesh attuale.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`EDIT_SELECTION_GENERATION_MISMATCH`**

- La selezione appartiene a un'altra generazione della mesh. Seleziona nuovamente la geometria desiderata.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`EDIT_SESSION_RECOVERY_REQUIRED`**

- La sessione di modifica non può proseguire in sicurezza. Torna all'ultima mesh accettata o alla bozza salvata.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_COMPILE_FAILED`**

- La compilazione del materiale è fallita. Esamina il dettaglio del compilatore e riprova con il materiale interessato.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_IMPORT_MANIFEST_MISSING`**

- Mancano i metadati delle texture importate. Risolvi le texture o reimportale insieme al manifesto.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_NO_TEXTURE_RESOURCES`**

- Non sono state risolte risorse texture utilizzabili. Controlla importazione e percorsi delle texture.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_PUBLICATION_SEND_FAILED`**

- L'aggiornamento del materiale non ha raggiunto il renderer. Riapri l'editor e riprova.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_PUBLICATION_STALE`**

- Un risultato del materiale più recente ha sostituito questo; il risultato obsoleto viene ignorato.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_REQUIRED_TEXTURE_MISSING`**

- Manca una texture necessaria. Ripristina il file o risolvi nuovamente la dipendenza.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_ROLE_ACK_TIMEOUT`**

- Il renderer non ha confermato in tempo l'aggiornamento del materiale. Riprova per quel materiale e segnala i timeout ripetuti.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_ROLE_UPDATE_REJECTED`**

- Il renderer ha rifiutato un aggiornamento del materiale. Controlla il motivo prima di riprovare.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`PACKAGE_ATOMIC_COMMIT_FAILED`**

- Non è stato possibile pubblicare il pacchetto preparato. Prima di riprovare controlla destinazione, autorizzazioni ed errore completo.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`PACKAGE_RESOURCE_REFERENCE_MISSING`**

- Il pacchetto fa riferimento a una risorsa assente. Ripristina la dipendenza prima di ricrearlo.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`RENDERER_GENERATION_RETIRED`**

- La risposta proviene da un'istanza del renderer dismessa e viene ignorata.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`RENDERER_PROCESS_UNAVAILABLE`**

- Il renderer non è in esecuzione o non è raggiungibile. Conserva il lavoro accettato e riapri l'editor.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`VIEW_MODE_SEND_FAILED`**

- La richiesta della modalità di visualizzazione non ha raggiunto il renderer. Riapri l'editor.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`VIEW_MODE_STALE_UPDATE`**

- La risposta della modalità di visualizzazione appartiene a uno stato precedente e viene ignorata.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`WRITEBACK_EXACT_WRITER_REQUIRED`**

- Il sistema di scrittura esatta richiesto non è disponibile. Usa un'uscita supportata; non forzare la riscrittura.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`WRITEBACK_OUTPUT_SIGNATURE_MISMATCH`**

- L'uscita ricostruita non corrisponde alla firma di formato prevista. Fermati e segnala il controllo fallito.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`WRITEBACK_PROVENANCE_MISSING`**

- La riscrittura non può dimostrare l'origine della geometria modificata. Torna alla mesh accettata e al pacchetto modificabile corrispondente.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`WRITEBACK_TOPOLOGY_UNSUPPORTED`**

- La modifica di topologia non è scrivibile in sicurezza con questa uscita. Annullala o usa Free Edit.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

</details>

<a id="errors-topology"></a>

<details>
<summary><strong>Topologia e provenienza</strong></summary>

La ricostruzione esatta richiede una relazione dimostrata tra geometria modificata e mesh originale. Questi blocchi rifiutano l'uscita se falliscono tale relazione, la struttura supportata o la conservazione dei byte. Annulla la modifica non supportata o torna al pacchetto modificabile originale; usa Free Edit per un pacchetto di modifica esterno quando l'uscita esatta per il gioco non è disponibile. Non inventare identità dei vertici né rimuovere i controlli di provenienza. Ogni sezione PAC ammette fino a 65.535 vertici e ogni riga di skinning supportata fino a sei influenze positive.

**`TOPOLOGY_BOUNDS_EXCEED_SOURCE`**

- La geometria ricostruita supera i limiti supportati dalla struttura originale.

**Fonte**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_CONTRACT_UNSUPPORTED`**

- La versione o struttura del contratto di topologia non è supportata.
- `Topology {label} {parsed} is negative.`

**Fonte**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_EMPTY_SUBMESH_UNSUPPORTED`**

- La modifica lascerebbe una sottomesh vuota, non scrivibile con questo percorso di ricostruzione.
- `A topology result must keep at least one triangle.`
- `An empty topology result cannot retain triangles.`

**Fonte**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_FACE_ORIGIN_INVALID`**

- Una faccia di uscita non ha una corrispondenza valida con la faccia originale.
- `Output triangle {position} names pre-operation face {face_index} outside [0, {previous.output_face_count}).`

**Fonte**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_OPERATION_NOT_REBUILDABLE`**

- Questa operazione di topologia non rientra fra quelle supportate dalla scrittura esatta.
- `Topology provenance was submitted without an authorized topology change.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py), [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_PAC_INDEX_LIMIT_EXCEEDED`**

- La sezione supera la capacità PAC di vertici o indici.

**Fonte**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_PROTECTED_BYTES_DIVERGE`**

- Sono cambiati inaspettatamente byte che la scrittura esatta deve preservare.

**Fonte**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_PROVENANCE_REQUIRED`**

- La modifica non ha una provenienza utilizzabile rispetto alla geometria originale.

**Fonte**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_REVISION_DISCONTINUOUS`**

- Le modifiche di topologia concatenate non formano una cronologia continua di revisioni.

**Fonte**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_SKIN_INFLUENCE_CAPACITY_EXCEEDED`**

- Un vertice derivato richiede più influenze ossee di quante la riga supportata possa contenere.

**Fonte**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_VERTEX_ORIGIN_INVALID`**

- Un vertice di uscita ha indici di origine o pesi di miscelazione non validi.
- `Output vertex {index} has more than one blend derivation.`
- `Output vertex {output_index} copies pre-operation vertex {copy_index} outside [0, {previous_count}).`
- `Output vertex {output_index} has neither a copy source nor a blend derivation.`
- `Output vertex {output_index} is both a copy and a blend derivation.`
- `Topology weight {value} is not a real number.`
- `Topology weight {value} must be finite and strictly positive.`
- `Vertex blend factor {parsed_factor} must lie strictly between 0 and 1.`
- `Vertex blend for output vertex {index} references a pre-operation vertex outside [0, {previous_count}).`
- `Vertex blend must carry index, left, right, and factor; got {len(values)} value(s).`
- `Vertex blend names output vertex {index} outside [0, {output_vertex_count}).`
- `Vertex blend(s) {missing} do not correspond to a derived output vertex.`
- `Vertex origin has no parents.`
- `Vertex origin has {len(raw_parents)} parent(s) but {len(raw_weights)} weight(s).`
- `Vertex origin merged to a non-positive parent weight.`
- `Vertex origin normalization produced a non-positive weight.`
- `Vertex origin parent {parent} is outside the original vertex range [0, {original_vertex_count}).`
- `Vertex origin weights do not sum to a positive total.`
- `Vertex origin weights sum to {math.fsum(normalized)} after normalization.`

**Fonte**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

</details>

<a id="errors-mesh_validation"></a>

<details>
<summary><strong>Convalida e importazione delle mesh</strong></summary>

Questi risultati provengono da analisi delle mesh, revisione dell'importazione, convalida delle operazioni e controlli d'esportazione. Un blocco impedisce la ricostruzione interessata; avvisi e differenze richiedono esame. Correggi parte, faccia, vertice, materiale o file accessorio indicato e riconvalida. Conserva originali e identità corrispondenti. Ripristina gli accessori rimossi o usa una modifica supportata invece di forzare una sostituzione incompatibile. Segnala anche se fallisce un input valido non modificato.

**`BONE_DATA_CHANGED`**

- `A direct topology vertex did not preserve its original bone indices or weights.`
- `Bone indices or weights changed.`
- `Topology output does not carry one skin row per output vertex.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`EMPTY_MESH_ASSET`**

- `MeshAsset has no LODs.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`FALLBACK_SCAN_REBUILD_BLOCKED`**

- `Fallback-scan mesh layouts are preview-only until explicitly overridden.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`INVALID_INDEX_RANGE`**

- `Index buffer references a missing vertex.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`INVALID_VERTEX_POSITION`**

- `Vertex position is NaN, infinite, or malformed.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`LOD_COUNT_CHANGED`**

- `LOD count changed.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`MATERIAL_SLOT_COUNT_CHANGED`**

- `Material slot count changed.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`NORMAL_DATA_MISSING`**

- `Original normals are not preserved.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`RAW_VERTEX_RECORDS_CHANGED`**

- `A derived topology vertex must not carry a synthesized raw record.`
- `A direct topology vertex did not preserve its original raw record.`
- `Original raw vertex records were not preserved.`
- `Topology output does not carry one raw vertex record entry per output vertex.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SOURCE_INDEX_COUNT_CHANGED`**

- `A topology-changed submesh must retain the original source index count.`
- `Submesh source index count changed.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SOURCE_INDEX_MAP_MISSING`**

- `A topology-changed submesh must leave the same-count source index map empty.`
- `Each edited index must map back to an original source index.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SOURCE_VERTEX_MAP_MISSING`**

- `Each edited vertex must map back to an original source vertex.`
- `Topology source vertex map does not match the validated vertex origins.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SOURCE_VERTEX_OFFSET_CHANGED`**

- `A derived topology vertex must report no original record offset.`
- `A direct topology vertex did not preserve its original record offset.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SUBMESH_COUNT_CHANGED`**

- `Submesh count changed.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SUBMESH_INDEX_COUNT_CHANGED`**

- `Submesh index count changed.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SUBMESH_VERTEX_COUNT_CHANGED`**

- `Submesh vertex count changed.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`TANGENT_DATA_MISSING`**

- `Original tangent data is not preserved.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`UNKNOWN_FIELDS_CHANGED`**

- `Unknown submesh fields were not preserved.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`UNKNOWN_SECTIONS_CHANGED`**

- `Unknown binary sections were not preserved.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`UV_DATA_MISSING`**

- `Original UV channel is not preserved.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`VERTEX_STRIDE_CHANGED`**

- `Original vertex stride changed.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`blocked_edit_operation`**

- `Edit operation is blocked by default: {name}.`

**Fonte**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`bone_weight_row_mismatch`**

- `Bone index and weight row lengths differ.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`bounds_mismatch`**

- `Geometry extends outside stored mesh bounds; update bounds before export.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`capture_file_collected`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`capture_file_timeout`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`degenerate_face`**

- `Face uses the same vertex more than once.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`disallowed_edit_operation`**

- `Edit operation is not allowed by sidecar rules: {name}.`

**Fonte**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`duplicate_face`**

- `Duplicate triangle found.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`empty_mesh`**

- `Mesh has no parts to export.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`empty_part`**

- `Mesh part has no vertices.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`existing_game_window_running`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`calibrate_crimson_startup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/calibrate_crimson_startup.py)

**`hair_output`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`mesh_service_rebuild.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_rebuild.py)

**`import_failed`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`mesh_pipeline.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/mesh_pipeline.py)

**`inferred_parse_confidence`**

- `Parser confidence is inferred; verify the no-op round-trip before final rebuild.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_bone_index`**

- `Vertex references an invalid or missing bone.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_bone_weight`**

- `Vertex has an invalid bone weight.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_face`**

- `Face is not a valid triangle.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_face_index`**

- `Face references a missing vertex.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_operation_submesh`**

- `Edit operation targets a missing submesh.`

**Fonte**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`invalid_safe_skin_weight_row`**

- `Safe PAC skin-weight rows must contain one to six unique slots from the original palette and finite, nonnegative normalized weights.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_vertex_position`**

- `Vertex position is missing or non-finite.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`large_scale_bounds`**

- `Mesh bounds are very large; verify scale before export.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`lod_count_changed`**

- `LOD count changed; LOD replacement is blocked by default.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`lod_identity_changed`**

- `LOD identity metadata was not preserved.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`lod_submesh_count_changed`**

- `LOD submesh count changed; topology replacement is blocked by default.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`material_slot_changed`**

- `Material slot changes are blocked by default; preserve the original material unless an explicit safe material operation exists.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`material_slot_count_changed`**

- `Material slot count changed; material replacement is blocked by default.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`material_slot_count_mismatch`**

- `Edited part count differs from original material slot count.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`mesh_edit_dotnet_save_failed`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`tab_dotnet_launch.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_dotnet_launch.py)

**`missing-sidecars`**

- `Material sidecars were not resolved. Import can continue, but texture bindings may be incomplete.`

**Fonte**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`missing-uvs`**

- `Missing UVs can make textures invisible or incorrect in-game.`

**Fonte**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`missing_edit_operation`**

- `Edit operation is missing.`

**Fonte**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`missing_edit_operations`**

- `Imported OBJ sidecar rebuild requires explicit Mesh Editor v2 edit operations.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_material_slot`**

- `Mesh part has no material slot.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_normals`**

- `Normal count does not match vertex count.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_referenced_texture`**

- `Referenced texture is not available: {texture}.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_skeleton_metadata`**

- `Skinned mesh export needs linked skeleton metadata before export.{detail}`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_tangents`**

- `Tangents/bitangents are missing; generate them before final export if the target shader needs them.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_texture_reference`**

- `Mesh part has no referenced texture.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`no_op_roundtrip_not_passed`**

- `No-op round-trip status is {status}; rebuild is blocked.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`no_op_roundtrip_tolerant_differences`**

- `No-op round-trip passed with documented non-identical bytes.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`no_op_roundtrip_unexpected_differences`**

- `No-op round-trip has unexpected byte differences.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`operation_source_map_invalid`**

- `Same-count edit operation source vertex map contains invalid entries.`
- `Topology edit operation source vertex map contains invalid entries.`

**Fonte**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`operation_source_map_missing`**

- `Safe edit operation requires a source vertex map for every edited vertex.`
- `Topology edit operation requires one source vertex map entry per output vertex.`

**Fonte**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`operation_vertex_count_mismatch`**

- `Edit operation expected {operation.vertex_count} vertices but {target_description}.`
- `Topology edit operation expected {operation.vertex_count} vertices but submesh has {actual}.`

**Fonte**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`original-sidecar-baseline-missing`**

- `The tool could not recover the original archive sidecar bindings for one or more selected targets, so binding-level compatibility checks are incomplete.`

**Fonte**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`paired-pamlod-restored`**

- `Paired PAMLOD rebuild is prepared for {paired_lod_path}.`

**Fonte**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`part_has_no_faces`**

- `Mesh part has no faces and will not render.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`pasted_copy_not_exact`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`mesh_pac_paste_fold.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/modding/mesh_pac_paste_fold.py)

**`pose_completed`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`pose_failed`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`pose_skipped`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`pose_unknown`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`preserved_unnormalized_bone_weights`**

- `Bone weights are not normalized, but they match the original asset and will be preserved.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`renderdoc_capture_launch_requested`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`replacement_mapping`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`mesh_replacement_output.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_replacement_output.py)

**`replacement_writer`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`mesh_service_rebuild.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_rebuild.py)

**`selected-sidecar-no-bindings`**

- `The selected material sidecar file(s) were loaded, but no supported material/texture bindings were detected. Import can continue, but compatibility checks are limited.`

**Fonte**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`shutdown_failed`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`calibrate_crimson_startup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/calibrate_crimson_startup.py)

**`shutdown_requested`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`calibrate_crimson_startup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/calibrate_crimson_startup.py)

**`shutdown_skipped`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`calibrate_crimson_startup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/calibrate_crimson_startup.py)

**`sidecar-binding-targets-changed`**

- `{len(changed)} sidecar binding locator(s) now point to different texture target(s). This can change how the model shades or make parts render incorrectly.`

**Fonte**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`sidecar-bindings-added`**

- `{len(added)} extra sidecar binding locator(s) were added compared with the original archive sidecar. This is allowed, but it should be reviewed if the model is expected to remain game-compatible.`

**Fonte**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`sidecar-bindings-missing`**

- `{len(missing)} original sidecar binding locator(s) are missing from the selected local sidecar set. Missing bindings can leave textures, masks, or support maps unassigned.`

**Fonte**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`sidecar_material_name_changed`**

- `OBJ sidecar material changed for submesh {submesh_index}: expected {expected_material}, got {actual_material}.`

**Fonte**: [`mesh_obj_importer.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/modding/mesh_obj_importer.py)

**`sidecar_texture_path_changed`**

- `OBJ sidecar texture changed for submesh {submesh_index}: expected {expected_texture}, got {actual_texture}.`

**Fonte**: [`mesh_obj_importer.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/modding/mesh_obj_importer.py)

**`sidecar_warning`**

- `Sidecar import warning.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_layout_unproven`**

- `Safe skin-weight replacement requires the proven 40-byte pac_slot_u10x6 layout.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_operation_requires_exact_pac`**

- `Bone indices and weights must match the original asset unless an explicit safe skinning operation exists.`
- `Safe skin-weight replacement is available only for exact PAC LOD 0 output.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_palette_changed`**

- `Safe PAC skin-weight replacement requires the original submesh palette metadata.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_protected_influences_present`**

- `This PAC uses protected extra influence lanes, so its skin weights cannot be edited safely.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_source_map_changed`**

- `Safe PAC skin-weight replacement requires the original one-to-one LOD 0 source map.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_source_offsets_changed`**

- `Safe PAC skin-weight replacement requires every original vertex-record offset.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_topology_changed`**

- `Safe PAC skin-weight replacement requires unchanged vertex and face topology.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skinning_count_mismatch`**

- `An explicit skin-weight edit must retain complete bone index/weight rows.`
- `Bone index/weight rows must match vertex count.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skinning_data_changed`**

- `Bone indices and weights must match the original asset unless an explicit safe skinning operation exists.`
- `Safe skin-weight replacement is available only for exact PAC LOD 0 output.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`source_index_count_changed`**

- `Source index count was not preserved.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`source_vertex_map_invalid`**

- `Changed geometry source vertex map contains invalid entries.`
- `Changed geometry source vertex map disagrees with the validated topology origins.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`source_vertex_map_missing`**

- `Changed geometry requires a source vertex map for every edited vertex.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`source_vertex_offsets_changed`**

- `Source vertex offsets were not preserved.`
- `Topology source vertex offsets disagree with the validated vertex origins.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`submesh-count-drift`**

- `Static replacement changed the parsed output submesh count after mapped or empty draw sections were rebuilt. This is expected when replacing a mesh with a different part layout; review the static mapping summary if parts are missing.`
- `Submesh count changed compared with the original mesh. This can break bindings or make parts invisible.`

**Fonte**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`submesh_index_count_changed`**

- `Submesh index count changed; topology replacement is blocked by default.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`submesh_vertex_count_changed`**

- `Submesh vertex count changed; topology replacement is blocked by default.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`supplemental-targets-restored`**

- `Recovered {len(mapped)} selected supplemental target path(s).`

**Fonte**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`tangent_count_mismatch`**

- `Tangent count does not match vertex count.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`texture_reference_changed`**

- `Texture reference changes are blocked by default; preserve the original texture unless an explicit safe material operation exists.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`too_many_bone_influences`**

- `Vertex has more than {influence_limit} bone influences.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`topology_operation_contract_unsupported`**

- `Topology edit operation names an unsupported provenance contract.`

**Fonte**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`topology_operation_metadata_missing`**

- `Topology edit operation is missing metadata: {', '.join(missing)}.`

**Fonte**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`topology_operation_provenance_missing`**

- `Topology edit operation requires validated topology provenance on its submesh.`

**Fonte**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`unknown_fields_changed`**

- `Unknown submesh fields were not preserved.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unknown_parse_confidence`**

- `Parser confidence is unknown: {confidence}.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unknown_sections_changed`**

- `Unknown binary sections were not preserved.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unmapped-sidecar-targets`**

- `{len(unmapped)} selected sidecar file(s) could not be mapped back to archive targets. Examples: {_summarize_import_values(names)}.`

**Fonte**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`unnormalized_bone_weights`**

- `Vertex bone weights are not normalized.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unsafe_parse_confidence`**

- `Parser confidence is {confidence}; rebuild is blocked until the layout is exact or inferred.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unsupported_edit_operation`**

- `Edit operation is not supported for safe rebuild: {name}.`

**Fonte**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`unsupported_mesh_format`**

- `Unsupported game mesh format for export: {mesh_format or 'unknown'}.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unsupported_operation_lod`**

- `Only LOD 0 edit operations are supported by the current rebuild path.`

**Fonte**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`unsupported_pose_action`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`unsupported_{mesh_format}_topology_change`**

- `{mesh_format.upper()} export cannot use this topology change safely yet.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`untracked_edit_channel`**

- `Mesh channel changed without a matching safe edit operation: {channel}.`
- `Mesh submesh count changed without a matching safe edit operation.`

**Fonte**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`uv_count_mismatch`**

- `UV count does not match vertex count.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`vertex_stride_changed`**

- `Original vertex stride was not preserved.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`zero_scale_bounds`**

- `Mesh bounds are effectively zero-sized.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`{code}_blocks_rebuild`**

- `{message} Rebuild is blocked until the sidecar metadata is restored or an explicit safe material operation exists.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

</details>

<a id="errors-panels"></a>

<details>
<summary><strong>Riepiloghi della mesh e ripristino</strong></summary>

Questi codici indicano che un pannello non può fornire un riepilogo o una convalida aggiornati. Non deve presentare una vecchia istantanea Python come mesh nativa attuale. Attendi la fine della modifica, riseleziona la mesh e aggiorna il rapporto. Se persiste, riapri l'ultima bozza accettata e segnala il problema. L'assenza di riepilogo non è una convalida riuscita.

**`mesh_editor_ui_state_invariant_failed`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`ui_state_reducer.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/ui_state_reducer.py)

**`native_compare_snapshot_unavailable`**

- `native mesh editor compare summary unavailable; Python mesh state is stale`

**Fonte**: [`mesh_service_uv.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_uv.py)

**`native_skeleton_snapshot_unavailable`**

- `native mesh editor skeleton summary unavailable; Python mesh state is stale`

**Fonte**: [`mesh_service_rigging.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_rigging.py)

**`native_uv_snapshot_unavailable`**

- `native mesh editor UV summary unavailable; Python mesh state is stale`

**Fonte**: [`mesh_service_uv.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_uv.py)

**`native_workspace_snapshot_unavailable`**

- `native mesh editor workspace summary failed; Python mesh state is stale`

**Fonte**: [`mesh_service_uv.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_uv.py)

**`rebuild_cancelled`**

- `Rebuild report cancelled.`

**Fonte**: [`tab_reports.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_reports.py)

**`rebuild_worker_failed`**

- `Rebuild report failed.`

**Fonte**: [`tab_reports.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_reports.py)

**`unexpected_{panel_name.value}_summary_failure`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`tab_panel_state.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_panel_state.py)

**`validation_worker_failed`**

- `Validation failed: {message}`

**Fonte**: [`tab_reports.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_reports.py)

**`{panel_name.value}_provider_unavailable`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`tab_panel_state.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_panel_state.py)

</details>

<a id="errors-new_item"></a>

<details>
<summary><strong>Convalida di Crea nuovo oggetto</strong></summary>

Questi codici provengono dalla specifica dell'oggetto e dalle regole di modifica. Il campo o passaggio indica cosa correggere; gli errori bloccano piano o uscita, gli avvisi descrivono scelte sperimentali o insolite. Correggi intervalli, identificatori e nomi obbligatori, carica i riferimenti, scegli record compatibili e applica posizionamenti o effetti in sospeso prima di ricreare il piano. Un riferimento mancante può indicare cambiamenti al modello o ai dati del gioco. Non usare ID grezzi indovinati.

**`authoring.invalid`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`controller.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/controller.py)

**`body_visibility.invalid`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`bonuses.levels`**

- `Choose each enhancement level at most once.`

**Fonte**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`bonuses.range`**

- `Bonuses require a valid BuffInfo key and signed parameter level.`

**Fonte**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`buy_price.duplicate`**

- `Level {edit.level} prices item {edit.item_key} twice.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`buy_price.level`**

- `Enchant level {edit.level} is negative.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`buy_price.not_in_template`**

- `Level {edit.level} of {template.internal_name} has no buy price in item {edit.item_key}.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`buy_price.range`**

- `Prices are unsigned 32-bit; {edit.price} is not.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`desc_key.needed`**

- `The template has a description; the clone needs a description key too (leave both keys unset to allocate them together).`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`desc_key.same_as_name`**

- `The description key must differ from the name key.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.emitters.invalid`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.layer.invalid`**

- `Invalid layer name or visibility.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.layers.limit`**

- `An item supports at most 16 effect layers.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.look.color`**

- `The effect look's colour is three components between 0 and 1.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.look.unproven`**

- `A look edits the cloned effect's named colours, brightness, particle scale, spawn counts and lifetimes in place; which of them the game honours is unproven until the first in-game look.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.look.{name}`**

- `The effect look's {name} is a factor between 0.05 and 20 (1 = as shipped).`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.offset`**

- `The effect position is three metre-scale numbers within 5 of the item's origin.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.rotation`**

- `The effect rotation is three Euler degrees about the item's axes (x, then y, then z), each within 180.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.scale`**

- `The effect scale is a factor between 0.01 and 10.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.shape`**

- ``An effect is named `<stem>.<kind>.effect`, with a shipped level, action, gimmick, system or sequencer reference.``

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.unknown`**

- `No shipped effect is named {stem}.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.unproven`**

- `The visual effect is grafted into every compatible prefab the item owns as an EffectComponent. Compatibility is checked structurally; verify the final placement and fit in game.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`enhancement.own_unproven`**

- `Cloned enhancement rows are unproven in game; sharing the template's rows is the verified form.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`enhancement.shared`**

- `The item enhances through the template's own transition rows, which name the template.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`glow.invalid`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`icon.generated_for_template_model`**

- `A generated icon on the template's model will look like the template's icon; that is allowed, but check it is what you want.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`internal_name.empty`**

- `Give the item an internal name.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`internal_name.same_as_template`**

- `The clone needs its own internal name.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`internal_name.shape`**

- `Internal names are ASCII letters, digits and underscores, starting with a letter, at most 64 characters.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`internal_name.taken`**

- `An item named {name} already exists.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_behavior.invalid`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_definition.invalid`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_groups.ignored`**

- `The listed item groups are ignored while the template's groups are selected.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_groups.unknown`**

- `Unknown item group key(s): {', '.join((str(k) for k in unknown))}.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_inventory.invalid`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_key.range`**

- `Item keys are positive 32-bit integers.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_key.taken`**

- `Item key {spec.item_key} is already used.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_property.range`**

- `{name} must be an integer in 0..{maximum}.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_settings.invalid`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_settings.use_model`**

- `Inventory-use templates keep their source appearance; equipment model and effect authoring require an equipment template.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_stats.invalid`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`max_stack.range`**

- `Max stack count is a positive 32-bit integer.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`model_placement_not_applied`**

- `{self.model_import.label} is imported but its placement is not applied yet: step 3, Apply the placement.`

**Fonte**: [`controller.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/controller.py)

**`names.empty`**

- `The {code} display name is empty; leave the language out to fall back to English.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`names.english_missing`**

- `An English display name is required; other languages default to it.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`names.language_unknown`**

- `{code} is not one of the shipped language tables.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.insert_unsupported`**

- `Adding a stock entry is not available in this build; swap an existing entry instead.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.none`**

- `No shop placement: the item will exist but nothing in the game hands it out.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.old_item_missing`**

- `Choose which stock entry the new item replaces.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.old_item_not_in_store`**

- `{store} does not stock {placement.old_item_name}.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.price`**

- `A placement price is a non-negative 32-bit integer.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.price_ignored`**

- `StoreInfo entries carry no price of their own; the shop prices the item from its buy-price list, so this price is not written.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.price_missing`**

- `No shop price is set. Add one before placing the item in a shop.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.stock_count`**

- `A stock count is 1 or more (0xFFFFFFFF for unlimited).`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.store_missing`**

- `Choose a store.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.store_unknown`**

- `There is no store named {store}.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.swap_not_for_dmm`**

- `DMM can only add stock lines, so a Swap placement cannot be sent to DMM or written as a DMM mod folder. Choose Add to shop for an item that goes to DMM.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`price.duplicate`**

- `Item {edit.item_key} is priced twice.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`price.not_in_template`**

- `{template.internal_name} has no price in item {edit.item_key}.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`price.range`**

- `Prices are unsigned 32-bit; {edit.price} is not.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`recipes.inputs`**

- `Recipe inputs need a supported item or group and a positive quantity.`

**Fonte**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`recipes.keys`**

- `Choose each valid source recipe once.`

**Fonte**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`recipes.outputs`**

- `Recipe outputs require valid quantities and enhancement levels.`

**Fonte**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`rewards.route`**

- `Choose a supported reward consumer, entry and quantity range.`

**Fonte**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`shader_controls.invalid`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`slots.capacity`**

- `The selected perks need more slots. Increase capacity or explicitly remove perks.`

**Fonte**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py), [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`slots.experimental`**

- `More than five slots is experimental.`

**Fonte**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`slots.no_stat_block`**

- `The template's socket boundary has not been decoded.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`slots.range`**

- `Each slot needs an item key and positive unlock amount; values must fit u32.`

**Fonte**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`slots.too_many`**

- `At most eight socket slots fit the supported row.`

**Fonte**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`slots.unknown_material`**

- `A socket unlock material is missing from the active item table.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.no_stat_block`**

- `{template.internal_name}'s stat block did not decode, so its socket items cannot be replaced.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.not_gear`**

- `Not Abyss Gear socket items (nothing shipped embeds them): {', '.join((str(k) for k in odd))}.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.range`**

- `Socket items are positive 32-bit item keys.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.too_many`**

- `At most {MAX_SOCKET_ITEMS} socket items fit the row.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.unknown_item`**

- `Not item keys: {', '.join((str(k) for k in unknown))}.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.unproven`**

- `No shipped item carries more than {MAX_SHIPPED_SOCKET_ITEMS} socket items; more is unproven in game.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.duplicate`**

- `Level {edit.level} sets stat {edit.status_key} twice.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.level`**

- `Enchant level {edit.level} is negative.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.not_in_template`**

- `Level {edit.level} of {template.internal_name} has no {edit.status_key} entry; adding stats needs the stat-block rebuild, which this build does not have.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.range`**

- `Stat values are signed 32-bit; {edit.value} is not.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.unknown_status`**

- `{edit.status_key} is not a StatusInfo key.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stem.same_as_template`**

- `The new model family needs its own stem.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stem.shape`**

- `Model stems are lowercase letters, digits and underscores, at most 64 characters, no path separators.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stem.taken`**

- `Stem {stem} cannot be used: {reason}.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stem.unused`**

- `A stem was given but the item keeps the template's model and icon, so it is not used.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`surface_settings.invalid`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.mismatch`**

- `The snapshot describes a different template than the spec names.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.missing`**

- `Choose a template item.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.no_owned_stems`**

- `{template.internal_name} owns no prefab stems to clone (all of its parts are borrowed).`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.no_stat_block`**

- `{template.internal_name}'s stat block did not decode; stats and prices cannot be edited on this template.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.not_equipment`**

- `{template.internal_name} has no equip type; only equipment can be cloned into a new item.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.placement`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`template.unknown`**

- `Item {template.key} is not in the table.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`translucency.invalid`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`variant.dye`**

- `Dye assignments need exact names and three supported slot indices.`

**Fonte**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant.glow`**

- `Variant glow needs three color components and a supported intensity.`

**Fonte**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant.material`**

- `Choose a supported variant material route.`

**Fonte**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant.placement`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant.translucency`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant_placement_not_applied`**

- `Apply the imported placement for {state.appearance.model_path} in step 3.`

**Fonte**: [`controller.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/controller.py)

**`{field_name}.shape`**

- `Localisation keys are short ASCII identifiers.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`{field_name}.taken`**

- `Localisation key {value} already exists.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`{field_name}.unconventional`**

- `The game derives this key from the item key; a different key is carried in the row but the name stays blank in game. Leave it unset to allocate the derived one.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

</details>

<a id="errors-dds"></a>

<details>
<summary><strong>Ispezione delle texture DDS</strong></summary>

Questi controlli esaminano intestazione DDS, formato, dimensioni, mipmap e dati prima dell'uso o esportazione. Gli esiti fatali rifiutano dati non sicuri. Riesporta dalla texture originale con un formato supportato e una catena mipmap completa; controlla file troncati e spazio libero. Preserva le mappe tecniche. Informazioni come dati validi o registrazione PATHC richiesta descrivono il formato, non una corruzione.

**`bad_dimensions`**

- `DDS dimensions are invalid: {width}x{height}.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`bad_header_size`**

- `DDS header size is {header_size}, expected 124.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`bad_magic`**

- `DDS magic is missing.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`bad_pixel_format_size`**

- `DDS pixel format size is {pf_size}, expected 32.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`depth_zero`**

- `DDS depth field is 0; preserve the target template/PATHC context for Crimson replacements.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`dx10_header_too_short`**

- `DDS declares a DX10 header, but the 20-byte DX10 payload is missing.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`effective_last4`**

- `Effective Crimson last4 class is 0x{effective_last4}.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`header_too_short`**

- `DDS header is too short: {len(blob)} bytes.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`last4_mismatch`**

- `DDS header last4 is 0x{crimson_last4_header}; expected 0x{effective_last4} for this path/format.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`mip_count_zero`**

- `DDS mip count field is 0; treating it as 1.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`missing_mips`**

- `DDS mip chain has {mip_count} level(s); {expected_mips} would be a full chain for {width}x{height}.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`non_power_of_two_dims`**

- `DDS dimensions are not powers of two: {width}x{height}.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`overlay_patched`**

- `DDS header last4 already matches 0x{effective_last4}.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`payload_size_valid`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`payload_truncated`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`requires_pathc`**

- `DDS format {dds_format or dxgi_format} uses DX10 metadata and should be registered through PATHC/manifest metadata.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_alpha_layout`**

- `DDS uses an unsupported alpha-only layout: bits={rgb_bit_count}.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_dxgi_format`**

- `DDS uses an unknown DXGI format id: {dxgi_format}.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_fourcc`**

- `DDS uses an unknown legacy FOURCC: {pretty_fourcc}.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_luminance_layout`**

- `DDS uses an unsupported luminance layout: bits={rgb_bit_count}.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_pixel_format_flags`**

- `DDS uses unsupported pixel format flags: 0x{pf_flags}.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_rgb_layout`**

- `DDS uses an unsupported RGB layout: bits={rgb_bit_count}.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

</details>

<a id="errors-materials"></a>

<details>
<summary><strong>Materiali e associazioni delle texture</strong></summary>

Questi diagnostici provengono da ispezione dei materiali importati, sintesi dell'anteprima e controlli dei materiali del pacchetto. Possono dipendere da file mancanti, ruoli delle texture errati, funzioni shader non supportate o file accessori cambiati. Ricollega le texture corrette e verifica alfa, spazio colore, mappe normali e canali impacchettati. Le informazioni su sintesi o ripiego descrivono scelte dell'anteprima, non dimostrano che la mod sia guasta. Esamina materiale e dipendenze esportate; un'anteprima riuscita non prova la compatibilità col gioco.

**`base_texture_used_as_emissive`**

- `Same DDS is bound to both base/color and emissive parameters; source emissive authority is ambiguous.`

**Fonte**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`compiler_failed`**

- `{type(exc).__name__}: {exc}`

**Fonte**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`compiler_fallback`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`compiler_manifest_invalid`**

- `canonical material compiler exceeded the generated-channel limit`
- `canonical material compiler returned an invalid generated-channel list`
- `canonical material compiler returned an invalid submesh list`
- `canonical material compiler returned an invalid submesh row`
- `canonical material compiler returned invalid channel metadata`

**Fonte**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`compiler_owner_conservation_failed`**

- `generated PAC channels were rejected because their exact material owner was not conserved`

**Fonte**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`generated_base_luminance_capped`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`generated_channel_encode_failed`**

- `{encode_channel}: {type(exc).__name__}: {exc}`

**Fonte**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`generated_channel_missing`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`generated_channel_outside_owned_root`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`inspection_failed`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`material_synthesis_budget_exceeded`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`material_synthesis_fallback`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`missing_payload`**

- `DDS payload bytes and source file are unavailable.`

**Fonte**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`multi_role_texture_binding`**

- `DDS has multiple material binding roles; verify routing is intentional.`

**Fonte**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`neutral_metal_base_synthesized`**

- `weapon/armor metal had no reliable full base albedo; neutral base seeded from vertex/material/category hints`

**Fonte**: [`native_preview_material_contract.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/native_preview_material_contract.py)

**`no_reliable_full_base_albedo`**

- `Crimson texturelayer diffuse inputs were retained as masked layer contribution, not whole-surface albedo`

**Fonte**: [`native_preview_material_contract.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/native_preview_material_contract.py)

**`normal_format_not_bc5`**

- `Normal texture is not BC5; verify tangent-space XY packing and normal Y policy.`

**Fonte**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`normal_srgb_format`**

- `Normal texture uses an sRGB format; normals should be linear.`

**Fonte**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`normal_y_policy`**

- `Normal Y policy is recorded for preview/export review.`

**Fonte**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`normal_y_policy_unconfirmed`**

- `Normal source filename did not declare green_up/directx; verify Y was not flipped incorrectly.`

**Fonte**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_alpha_from_texture_channel`**

- `Source packed material texture alpha channel carries technical data, not visible opacity.`
- `Source texture alpha channel carries visible opacity evidence.`

**Fonte**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_alpha_intent_without_opacity_evidence`**

- `Material name/class implies glass or translucent response, but no alpha/opacity source channel was found.`

**Fonte**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_alpha_without_opacity_texture`**

- `Source material declares alpha but no opacity/alpha texture slot is present.`

**Fonte**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_base_texture_bound_as_emissive`**

- `Texture name/path looks like a base color texture but is routed through an emissive slot.`

**Fonte**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_base_texture_bound_as_normal`**

- `Texture name/path looks like a base color texture but is routed through a normal slot.`

**Fonte**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_emissive_scalar_no_texture`**

- `Source material has emissive scalar/color data but no emissive texture.`

**Fonte**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_legacy_fixed_function_workflow`**

- `Source material uses legacy fixed-function/scalar channels rather than glTF PBR workflow.`

**Fonte**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_material_response_texture_bound_as_base`**

- `Texture name/path looks like packed material response data but is routed through a base color slot.`

**Fonte**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_missing_base_color`**

- `Source material has no base-color texture in the package preview model.`

**Fonte**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_missing_emissive`**

- `Source material has no emissive texture or scalar hint.`

**Fonte**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_missing_metalness`**

- `Source material has no metalness texture or scalar hint; preview/export must use defaults or target response.`

**Fonte**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_missing_roughness`**

- `Source material has no roughness texture or scalar hint; preview/export must use defaults or target response.`

**Fonte**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_missing_roughness_metalness`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_missing_{channel}`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_packed_a_channel_technical`**

- `Source packed material texture alpha channel carries technical data, not visible opacity.`
- `Source texture alpha channel carries visible opacity evidence.`

**Fonte**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_spec_gloss_derived_material_channels`**

- `Specular/glossiness source channels will derive roughness/metalness for Crimson material masks.`

**Fonte**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_spec_gloss_texture_as_base_color`**

- `Specular/gloss texture appears to be used as base color; verify source workflow routing.`

**Fonte**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_spec_gloss_texture_bound_as_base`**

- `Texture name/path looks like specular-glossiness data but is routed through a base color slot.`

**Fonte**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_vertex_alpha_opacity`**

- `Source material has vertex alpha opacity data.`

**Fonte**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_vertex_color_present`**

- `Source material has vertex color data that can tint or replace base color.`

**Fonte**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`technical_slot_srgb_format`**

- `Technical/material slot uses sRGB format; packed scalar channels should be linear.`

**Fonte**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`texture_bound_to_visible_and_technical_roles`**

- `Same DDS is bound to visible color/emissive and technical material roles.`

**Fonte**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`texturelayer_kept_masked`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`native_preview_material_contract.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/native_preview_material_contract.py)

**`uncompressed_channel_order`**

- `Uncompressed DDS channel order detected: {channel_order.upper()}. Verify RGBA/BGRA expectations.`

**Fonte**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`visible_color_linear_format_review`**

- `Visible color DDS is not marked sRGB; verify intended color space.`

**Fonte**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`visible_color_technical_format`**

- `Visible color slot uses a scalar/vector technical DDS format.`

**Fonte**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

</details>

<a id="errors-independent"></a>

<details>
<summary><strong>Oggetti indipendenti e prove sui salvataggi</strong></summary>

Questi sono diagnostici di isolamento e prova per oggetti indipendenti sperimentali. Descrivono file condivisi, dipendenze o prove di sessione cambiate o incomplete; non dimostrano la sicurezza dei salvataggi. Ripristina una selezione coerente di pacchetti e la ricevuta corrispondente, conserva backup verificati e segui il ripristino documentato. Non alterare una ricevuta per nascondere discrepanze né rimuovere un oggetto da un salvataggio basandoti solo su un codice informativo.

**`:bindings`**

- `Retained provider bindings have not changed.`

**Fonte**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:environment`**

- `Executable, recorded runtime files, compiler and physical underlay remain the same.`

**Fonte**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:other-packages`**

- `Other selected package content and bindings remain the same.`

**Fonte**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:provider`**

- `Provider presence follows the intended experiment stage.`

**Fonte**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:restored-context`**

- `Restored package content, bindings, source contracts and prepared output match the baseline.`

**Fonte**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:same-absent-context`**

- `The prepared absent-provider context stayed the same.`

**Fonte**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:selected-files`**

- `Every explicitly selected save file exists in this copy.`

**Fonte**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`absent-load-input`**

- `The absent-provider load starts with the original selected save bytes.`

**Fonte**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`absent-load-no-save`**

- `The selected save bytes did not change during the reported load-only case.`

**Fonte**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`added-proposed-provider`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`baseline-provider`**

- `The baseline selects the provider virtually.`

**Fonte**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`borrowed-contribution-resources`**

- `Decoded contribution references still reach borrowed source resources.`

**Fonte**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`changed-proposed-context`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`changed-proposed-provider`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`existing-content-edits`**

- `The package intentionally owns assignments to existing game content.`

**Fonte**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`missing-proposed-provider`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`new-absent-save`**

- `The reported absent-provider save has different selected bytes; this alone does not prove a game write.`

**Fonte**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`no-new-item`**

- `The package does not define a new inventory item.`

**Fonte**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`package-dependency`**

- `The contribution depends on other packages with exact installation pins.`

**Fonte**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`restore-new-save-input`**

- `The restored-provider load starts with the newly written copy, not the original recovery save.`

**Fonte**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`restore-save-attempt-input`**

- `The restored-provider case retains the attempted-save bytes. A failed or unknown attempt does not establish a committed save.`

**Fonte**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`restored-load-no-save`**

- `The selected save bytes stayed unchanged during the restored-provider load-only case. Different bytes, including possible autosaves, leave this sequence inconsistent and unverified.`

**Fonte**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`shared-file-composition`**

- `This backend composes shared game files. Native independent registration and resource discovery are not proven.`

**Fonte**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`shared-integration`**

- `Acquisition changes add membership to existing shop or item-group records.`

**Fonte**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`unknown-proposed-context`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`unverified-resource-assessment`**

- `No final resource ownership assessment was captured.`

**Fonte**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`unverified-resource-boundaries`**

- `The resource graph lists unverified boundaries or a partial edge inventory.`

**Fonte**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

</details>

<a id="errors-capture"></a>

<details>
<summary><strong>Diagnostica di acquisizione e confronto</strong></summary>

Questi identificatori provengono dagli strumenti di acquisizione e confronto. Alcuni segnalano azioni riuscite; altri finestre, immagini o confronti indisponibili o diversi dal riferimento. Controlla finestra, messa a fuoco, permessi di acquisizione e condizioni di riferimento equivalenti. Differenze di colore e luminosità sono suggerimenti di verifica, non correzioni automatiche o prove di fedeltà al gioco. Conserva immagine originale e dettagli.

**`capture_blocked`**

- `Start/load the game, then rerun capture or pass --launch-game when launch is intended.`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`client_to_screen_failed`**

- `Could not map game client point to screen.`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`comparison_unavailable`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`focus_failed`**

- `Game window did not have focus after prompt interaction.`
- `Game window did not have focus; skipped key {key_label}.`
- `Game window did not have focus; skipped window capture.`
- `Game window did not have focus; skipped {button_key} mouse click.`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`game_exe_missing`**

- `Crimson Desert executable is missing: {exe}`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`game_launch_failed`**

- `Could not launch Crimson Desert: {exc}`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`game_launch_requested`**

- `Launched Crimson Desert process.`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`game_window_not_found`**

- `No running Crimson Desert game window was found.`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`increase_masked_detail_contrast`**

- `Preview has weaker masked detail contrast than the reference; increase masked detail contrast before brightness hacks.`

**Fonte**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_masked_gold_strength`**

- `Reference contains gold that preview under-represents; raise masked gold strength or mask contrast.`

**Fonte**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_masked_green_strength`**

- `Reference contains green that preview under-represents; raise masked green strength or mask visibility.`

**Fonte**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_masked_silver_strength`**

- `Reference contains silver that preview under-represents; raise masked silver strength or neutral metal base visibility.`

**Fonte**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_preview_luma_or_source_brightness`**

- `Preview is darker than the reference; raise source brightness slightly or lift the neutral metal base/tone response.`

**Fonte**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_red_gem_or_emissive_strength`**

- `Reference contains red that preview under-represents; check gem base/emissive color and red channel handling.`

**Fonte**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_tint_or_mask_saturation`**

- `Preview is less saturated than the reference; increase tint strength or masked green/gold/silver layer visibility.`

**Fonte**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`key_send_failed`**

- `Could not send key {key_label} to game window.`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`key_sent`**

- `Sent key {key_label} to game window.`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`lower_roughness_or_raise_reflection`**

- `Preview lacks highlights; lower roughness or raise specular/environment reflection.`

**Fonte**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`missing_masked_details`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`mouse_click_sent`**

- `Sent {button_key} mouse click to game window.`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`mouse_move_failed`**

- `Could not move cursor inside game window.`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`raise_roughness_or_reduce_reflection`**

- `Preview has too many highlights; raise roughness or reduce specular/environment reflection.`

**Fonte**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`reduce_blue_gem_or_check_channel_swizzle`**

- `Preview has more blue than the reference; check gem base/emissive color and possible red/blue channel swizzle.`

**Fonte**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`reduce_preview_luma_or_source_brightness`**

- `Preview is brighter than the reference; lower source brightness or compress the metal base tone response.`

**Fonte**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`reduce_tint_or_mask_saturation`**

- `Preview is more saturated than the reference; reduce tint strength or masked layer saturation.`

**Fonte**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`source_missing`**

- [File o risorse mancanti](#errors-recovery-missing)
- `Source mod directory is missing: {source}`

**Fonte**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`too_bright`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_dark`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_dull`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_glossy`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_matte`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_saturated`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`unexpected_blue`**

- Il dettaglio allegato identifica il valore o la dipendenza in errore. Segui le indicazioni di ripristino di questa sezione.

**Fonte**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`unexpected_mod_name`**

- `Refusing to sync anything except TestRunSword.`

**Fonte**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`unsupported_mouse_button`**

- `Unsupported mouse button: {button}`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`unsupported_platform`**

- `In-game window capture is only available on Windows.`
- `Key send is only available on Windows.`
- `Mouse input is only available on Windows.`
- `Window capture is only available on Windows.`
- `Window interaction is only available on Windows.`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_capture_failed`**

- `Could not capture game window: {exc}`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_captured`**

- `Captured game client area.`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_interacted_for_keyboard_prompts`**

- `Focused game window and clicked inside client area.`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_rect_empty`**

- `Game client bounds were empty.`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_rect_failed`**

- `Could not read game client bounds.`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

</details>

<a id="error_messages_archive"></a>

### Messaggi di errore degli archivi

[Apri l'elenco completo dei messaggi](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/archive.txt)

<a id="error_messages_formats"></a>

### Messaggi di errore dei formati di file

[Apri l'elenco completo dei messaggi](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/formats.txt)

<a id="error_messages_mesh"></a>

### Messaggi di errore della mesh e della modifica

[Apri l'elenco completo dei messaggi](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/mesh.txt)

<a id="error_messages_materials"></a>

### Messaggi di errore dei materiali

[Apri l'elenco completo dei messaggi](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/materials.txt)

<a id="error_messages_textures"></a>

### Messaggi di errore delle texture

[Apri l'elenco completo dei messaggi](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/textures.txt)

<a id="error_messages_items"></a>

### Messaggi di errore di creazione degli oggetti

[Apri l'elenco completo dei messaggi](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/items.txt)

<a id="error_messages_placement"></a>

### Messaggi di errore di posizionamento e animazione

[Apri l'elenco completo dei messaggi](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/placement.txt)

<a id="error_messages_packages"></a>

### Messaggi di errore dei pacchetti e del ripristino

[Apri l'elenco completo dei messaggi](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/packages.txt)

<a id="error_messages_independent"></a>

### Messaggi di errore degli oggetti indipendenti e del caricatore

[Apri l'elenco completo dei messaggi](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/independent.txt)

<a id="error_messages_translations"></a>

### Messaggi di errore di traduzione e dei fornitori

[Apri l'elenco completo dei messaggi](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/translations.txt)

<a id="error_messages_settings"></a>

### Messaggi di errore delle impostazioni e dell'avvio

[Apri l'elenco completo dei messaggi](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/settings.txt)

<a id="error_messages_capture"></a>

### Messaggi di errore di acquisizione e ricerca

[Apri l'elenco completo dei messaggi](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/capture.txt)

<a id="error_messages_other"></a>

### Altri messaggi di errore dell'applicazione

[Apri l'elenco completo dei messaggi](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/other.txt)

<a id="external_errors"></a>

### Errori di Windows e degli strumenti esterni

Conserva messaggio completo, nome dello strumento, operazione e sistema di identificazione dell'errore. Errore Windows, stato HTTP, HRESULT, stato nativo e codice di uscita di un processo sono sistemi distinti. Lo stesso numero decimale può avere significati diversi; il codice di uscita 1 o 2 da solo non identifica un errore CDMW.

Per gli errori dei file Windows, 2 o 3 indica generalmente un file o percorso mancante; 5 accesso negato; 32 o 33 un conflitto di condivisione o blocco; 112 disco pieno; 123 o 206 un nome non valido o troppo lungo. Controlla percorso e azione segnalati. Questi significati riguardano i numeri Win32, non codici di uscita arbitrari dei processi.

Gli errori di caricamento Windows 126, 127 o 193 possono indicare una dipendenza mancante, un punto d'ingresso assente o un eseguibile incompatibile. Il programma indicato può esistere anche quando manca una dipendenza. Ripristina la distribuzione completa corrispondente e controlla i dettagli di avvio dell'ausiliario.

NTSTATUS 0xC0000005 indica una violazione di accesso; 0xC000007B un formato binario non valido; 0xC0000135 una DLL mancante; 0xC0000142 un errore di inizializzazione della DLL. Il registro può mostrare lo stesso valore a 32 bit come decimale con segno. Conserva registro dell'arresto e versione: questi valori identificano una classe di errore, non il file responsabile né una soluzione garantita.

Per NCNN, chaiNNer, Blender, OpenImageIO, convertitori audio e altri strumenti esterni, conserva versione dell'eseguibile, fase del comando, stato di uscita e standard error. Controlla modello scelto, formato di ingresso, percorso di uscita e requisiti specifici. CDMW non può attribuire un significato universale a ogni messaggio di un altro programma.

Per errori HTTP o di fornitori IA, conserva stato e tipo di errore del fornitore. Problemi di autenticazione, limiti di richieste, modelli non disponibili, richieste malformate e guasti del server richiedono rimedi diversi. Segui la documentazione aggiornata e le istruzioni sui nuovi tentativi. Non pubblicare credenziali e non presumere che ripetere una richiesta non valida la corregga.

Se non compare un codice o dettaglio utile, usa Segnala un problema e allega il rapporto diagnostico controllato. Indica cosa hai selezionato, il tipo di ingresso, il risultato atteso e se fallisce anche un originale invariato. L'assenza di codice non significa che l'operazione sia riuscita.

[Riferimento degli errori di sistema Windows](https://learn.microsoft.com/en-us/windows/win32/debug/system-error-codes--0-499-) · [Riferimento NTSTATUS di Windows](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-erref/596a1078-e883-4972-9bbc-49e60bebca55)

<a id="errors-recovery"></a>

<details>
<summary><strong>Guida alla risoluzione dei messaggi</strong></summary>

<a id="errors-recovery-preview"></a>

#### Anteprima alternativa con byte grezzi

Apri Dettagli e copia l’intera riga Decoded preview failed, il percorso dell’archivio selezionato e il pacchetto. Includi nella segnalazione la versione di CDMW e l’azione eseguita. Le stringhe ricavate dai byte memorizzati non identificano la causa né dimostrano che il file sia danneggiato. Il limite di 128 KB riguarda la ricerca di testo, non il file. Consulta l’errore sottostante prima di scegliere una soluzione.

</details>

<a id="errors-recovery-missing"></a>

<details>
<summary><strong>File o risorse mancanti</strong></summary>

Un file o una cartella di origine non esiste più. Controlla il percorso configurato e ripeti la scansione.

</details>

<a id="errors-recovery-helper"></a>

<details>
<summary><strong>Programmi ausiliari mancanti o incompatibili</strong></summary>

Un programma ausiliario, una libreria o un ambiente necessario manca, è bloccato o appartiene a un'altra compilazione. Usa una distribuzione CDMW completa e corrispondente e controlla il percorso dell'eseguibile indicato. Conserva l'output di errore; non scaricare singole DLL da siti estranei.

</details>

<a id="errors-recovery-permission"></a>

<details>
<summary><strong>Accesso negato</strong></summary>

Il sistema operativo ha negato l'accesso al file. Controlla autorizzazioni della cartella e protezione del file.

</details>

<a id="errors-recovery-locked"></a>

<details>
<summary><strong>File in uso</strong></summary>

Un altro processo blocca il file in modo incompatibile. Chiudi l'operazione concorrente e riprova.

</details>

<a id="errors-recovery-space"></a>

<details>
<summary><strong>Spazio su disco e memoria</strong></summary>

L'operazione non ha ottenuto spazio su disco o memoria sufficienti. Controlla unità di uscita e temporanee, chiudi attività non necessarie e riduci l'ingresso. Conserva i file di ripristino; aumentare un limite di sicurezza non risolve la causa.

</details>

<a id="errors-recovery-timeout"></a>

<details>
<summary><strong>Timeout</strong></summary>

L'operazione del motore ha superato il limite di tempo. Esamina l'ultima fase e riprova dopo aver risolto la causa.

</details>

<a id="errors-recovery-cancelled"></a>

<details>
<summary><strong>Operazioni annullate</strong></summary>

L'operazione è stata annullata o il suo proprietario è stato chiuso. L'annullamento non dimostra che l'ingresso sia corrotto. Conserva l'ultimo lavoro accettato e controlla qualsiasi output o rapporto di ripristino prima di riprovare.

</details>

<a id="errors-recovery-unsupported"></a>

<details>
<summary><strong>Operazioni non supportate</strong></summary>

Il motore non supporta l'operazione o l'input richiesto. Usa un percorso supportato.

</details>

<a id="errors-recovery-format"></a>

<details>
<summary><strong>Dati del file non validi o incompleti</strong></summary>

Il lettore ha trovato intestazione, codifica o struttura inattese, oppure dati incompleti. Conferma tipo di file e file associati corrispondenti, poi prova un originale invariato o riesporta con impostazioni supportate. Un errore di analisi non dimostra da solo che l'installazione del gioco sia corrotta.

</details>

<a id="errors-recovery-input"></a>

<details>
<summary><strong>Valori o selezioni non validi</strong></summary>

Un valore, una selezione o una relazione richiesta non rispetta le regole dello strumento. Correggi campo, intervallo, oggetto o dipendenza indicati e rigenera il piano o il rapporto di convalida. Usa gli identificatori dei dati sorgente corrispondenti senza inventarne altri.

</details>

<a id="errors-recovery-limits"></a>

<details>
<summary><strong>Limiti di risorse e formati</strong></summary>

L'ingresso supera un limite di dimensione, quantità, indici o risorse. Riduci la selezione interessata o esporta in parti supportate. Un limite del formato può richiedere un altro flusso di lavoro; non rimuovere la protezione né forzare un risultato troncato.

</details>

<a id="errors-recovery-empty"></a>

<details>
<summary><strong>Nessun elemento da elaborare</strong></summary>

L'operazione non dispone di ingressi, selezioni, risultati corrispondenti o modifiche in attesa utilizzabili. Controlla filtri e percorsi, carica i dati richiesti e seleziona il contenuto voluto. Un output vuoto non dimostra che esportazione o installazione siano riuscite.

</details>

<a id="errors-recovery-conflict"></a>

<details>
<summary><strong>Output esistente o in conflitto</strong></summary>

La destinazione esiste già o è in conflitto con un altro pacchetto o un'altra operazione. Esaminala e scegli un nome di uscita separato o il percorso esplicito di sostituzione dello strumento. Non eliminare file sconosciuti né combinare mod sovrapposte per nascondere l'avviso.

</details>

<a id="errors-recovery-stale"></a>

<details>
<summary><strong>Stato modificato o non aggiornato</strong></summary>

Sorgente, selezione, revisione o risultato non corrispondono più all'operazione attiva. Aggiorna dalla sorgente corrente e ripeti selezione o convalida. Conserva il lavoro accettato; una risposta vecchia può essere ignorata intenzionalmente per proteggere modifiche più recenti.

</details>

<a id="errors-recovery-integrity"></a>

<details>
<summary><strong>Controlli di integrità e identità</strong></summary>

Byte, hash, firma o identità della sorgente non corrispondono all'ingresso o all'uscita attesi. Conserva originali e rapporto dell'errore, ripristina i file associati corrispondenti e interrompi le scritture ripetute. Non modificare manifesti o ricevute per nascondere la discrepanza.

</details>

<a id="errors-recovery-recovery"></a>

<details>
<summary><strong>Rifiuti di sicurezza e ripristino</strong></summary>

L'operazione non può dimostrare la sicurezza di una scrittura, annullamento o ripristino. Conserva backup e ricevute, esamina il rapporto di recupero e segui la procedura documentata per quella destinazione esatta. Non aggirare la conferma né rimuovere i dati di ripristino.

</details>

<a id="errors-recovery-gpu"></a>

<details>
<summary><strong>Errori grafici e di rendering</strong></summary>

Il renderer non ha potuto creare o usare un dispositivo, superficie, shader o texture. Conserva il lavoro accettato, verifica il motore grafico indicato e il driver supportato, poi riapri l'anteprima. Segnala perdite del dispositivo o arresti ripetuti con il registro nativo; un'anteprima vuota non dimostra che la risorsa sia vuota.

</details>

<a id="errors-recovery-network"></a>

<details>
<summary><strong>Errori di rete e dei fornitori</strong></summary>

Un servizio remoto non è raggiungibile o ha risposto con un errore. Verifica connessione, servizio configurato e relativo stato, poi rispetta l'eventuale attesa indicata prima di riprovare. Conserva stato HTTP e dettagli della risposta, rimuovendo le credenziali prima di condividerli.

</details>

<a id="errors-recovery-authentication"></a>

<details>
<summary><strong>Credenziali, autorizzazioni e quote</strong></summary>

Il servizio esterno ha rifiutato credenziali, accesso o limiti di utilizzo. Controlla fornitore scelto, autorizzazioni dell'account e quota disponibile. Non includere mai chiavi API, intestazioni di autorizzazione o token privati nei rapporti.

</details>

<a id="errors-recovery-configuration"></a>

<details>
<summary><strong>Impostazioni, schemi e versioni</strong></summary>

Impostazioni, schema del documento o protocollo non corrispondono a questa compilazione. Usa versioni corrispondenti di applicazione e ausiliari, controlla l'impostazione indicata e riapri o riesporta nel formato supportato. Conserva la configurazione originale prima di modificarla.

</details>

<a id="errors-recovery-write"></a>

<details>
<summary><strong>Errori di output e pubblicazione</strong></summary>

Scrittura, convalida o pubblicazione dell'output non riuscita. Controlla destinazione, spazio libero, autorizzazioni e rapporto completo. Un file preparato non è necessariamente un risultato completo; verifica il percorso finale prima di riprovare, sostituire o installare.

</details>

<a id="errors-recovery-internal"></a>

<details>
<summary><strong>Errori inattesi o inoltrati</strong></summary>

Il componente si è fermato o ha inoltrato un errore la cui causa esatta è nei dettagli allegati. Registra azione, messaggio completo, versione dell'applicazione/ausiliario e ingresso riproducibile. Riapri l'ultimo lavoro accettato; segnala errori ripetuti invece di forzare l'operazione.

</details>

[↑ Contenuto](#contents)

---

<a id="guide-contributing"></a>

## Contribuire

<a id="contributing"></a>

1. Consulta la guida ai contributi del repository per requisiti di sviluppo e regole di segnalazione.

- Descrivi attività, risultato atteso e un esempio riproducibile.

1. Mantieni le modifiche al codice circoscritte ed esegui i controlli del comportamento interessato.

- Distingui i controlli su sorgenti, pacchetto, anteprima e gioco.

1. Mantieni la Guida e il Wiki di GitHub allineati in tutte le 14 lingue ogni volta che viene modificato uno dei due.

- Prima di esportare, confronta l’ultima versione pubblicata del Wiki con la fonte condivisa della documentazione e riporta nella Guida e nelle sue traduzioni le correzioni presenti solo su GitHub.
- Rigenera e verifica ogni guida e riferimento diagnostico, quindi controlla il Wiki pubblicato dopo un aggiornamento autorizzato.
- Gli eseguibili esistenti mantengono la Guida inclusa al momento della compilazione finché non vengono ricompilati.

1. Conserva i risultati dettagliati sui formati nel riferimento pubblico di ricerca e i contratti esatti nella documentazione della funzionalità responsabile.

> [!NOTE]
> Non includere risorse del gioco, archivi estratti, diagnostica privata o output di compilazione nei contributi.

- Le segnalazioni sensibili seguono la politica di sicurezza.

- [Contribuire](https://github.com/Ratty123/CDMW-Full/blob/main/CONTRIBUTING.md)
- [Compilare dai sorgenti](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#build-from-source)
- [Test](https://github.com/Ratty123/CDMW-Full/blob/main/tests/README.md)
- [Sicurezza](https://github.com/Ratty123/CDMW-Full/blob/main/SECURITY.md)

[↑ Contenuto](#contents)

---

CDMW `0.12.0-alpha.2` · `611e4beabf02`
