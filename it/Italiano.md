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
| Utilità | [Gestione delle mod](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#mod_management) (incluso [Riconfeziona](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#mod_package_retrofit)), [Esplora formato](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#format_explorer), [Traduzioni](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#translation_studio), [Ricerca](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#research), e [Ricerca di testo](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#text_search) |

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
| [Crea nuovo oggetto](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#guide-create-new-item) | Beni > **Crea** nuovo oggetto |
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
- Vedi [Impostazioni, file e dipendenze](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#profile_settings).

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

</details>

<a id="archive_browser"></a>

### Esplora archivi

- **Esplora archivi** è la superficie di ispezione in-app per i dati dei pacchetti Crimson Desert.
- Può sfogliare gli archivi in ​​visualizzazione piatta o ad albero, visualizzare in anteprima direttamente molti formati supportati, estrarre file e, per i flussi di lavoro supportati, applicare patch agli archivi del gioco o scrivere output in file separati pronti per la mod con supporto di conferma e backup.

> [!WARNING]
> - **Prima nota di scansione:** imposta **Impostazioni > Percorsi > Posizioni di archivio > Gioco/Pacchetto** .
> - L'indicizzazione globale facoltativa dei file associati può richiedere molto tempo poiché legge molti file associati dei materiali per creare connessioni di texture inverse.
> - Se la abiliti, lasciala completare; il conteggio dei lavoratori e il comportamento della cache sono configurati in **Impostazioni > Prestazioni**.

| Zona | A cosa serve | Azioni tipiche |
| --- | --- | --- |
| File di archivio | Indice sfogliabile delle voci dei pacchetti. | Filtra, ordina colonne, ridimensiona colonne, cambia formato semplice/cartelle/categorie, seleziona file o cartelle e leggere il **Stato** colonna per lo stato mod attiva/originale/duplicato shadowed. |
| Anteprima | Sguardo rapido alla risorsa selezionata. | **Visualizza** immagini, testo codificato a colori/riepiloghi XML/HKX, riepiloghi binari, audio/video, modelli 3D e contesto materiale derivato dal file associato. |
| Famiglia di asset | Mappa di connessione su richiesta per la risorsa selezionata. | Fare clic **Famiglia di asset** per caricare o nascondere l'elenco di relazioni di texture, file associati dei materiali, scheletri, animazioni, metadati, pacchetti, stato di risoluzione e conteggi di utilizzo senza ridurre la larghezza dell'anteprima iniziale. |
| Dettagli | Metadati strutturati e diagnostica. | Controlla dimensioni, compressione, etichette dei pacchetti, stringhe, riepiloghi di importazione, anteprima della diagnostica e avvisi. |
| Ricerca oggetto | Ricerca visiva degli oggetti supportata da informazioni sull'oggetto, localizzazione, icone e relazioni di archivio. | Cerca per nome/categoria dell'oggetto, sfoglia le icone, torna alle voci di archivio e scegli un'origine di posizionamento dalle risorse dell'oggetto risolte. |
| Azioni mesh | Ispezione, esportazione e creazione diretta di mesh. | Apri in Editor di mesh, esporta OBJ/FBX e le relative dipendenze, ispeziona i riferimenti e mantieni separati i flussi di lavoro di posizionamento/posizionamento HKX non correlati. |
| Posizionamento e animazioni | posizionamento dell'attrezzatura e revisione dell'animazione. | aprire l'area di lavoro dedicata da Authoring. Le azioni HKX sono temporaneamente assenti dai menu Strumenti e contestuali dei file; l'ispezione in sola lettura rimane disponibile. |

- Scansiona le radici dei pacchetti e memorizza nella cache locale l'indice dell'archivio scoperto.
- Filtra per percorso, pacchetto, cartella, probabile ruolo, dimensione e anteprima, quindi passa dalla navigazione semplice a quella ad albero secondo necessità.
- Usa l’ **Stato** colonna per comprendere i duplicati dai gestori mod come DMM: le righe mod attive sostituiscono quelle originali, le righe ombreggiate sono presenti ma non il payload attivo e le righe aggiunte mod non hanno controparti originali.
- Anteprima DDS/immagini supportati, file simili a testo, risorse strutturate come `.app_xml`, `.prefabdata_xml`, `.prefab`, `.levelinfo`, `.palevel`, `.roadsector`, `.road`, `.nav`, `.pabc`, `.pabv`, `.pabgb`, `.pabgh`, riepiloghi HKX/Havok, audio/video e risorse del modello come `.pam`, `.pamlod`, e `.pac`.
- Estrai i contenuti selezionati o filtrati in cartelle separate.
- Usa **Ricerca oggetto** quando un nome/categoria/icona è un punto di partenza migliore di un percorso grezzo; le categorie di armature ed equipaggiamenti per cavalli vengono dedotte dai nomi degli oggetti, dagli ID e dai metadati del gioco, ove possibile.
- Usa **Ricerca corpi e volti** per esplorare modelli e varianti, incluse creature e cavalcature, con miniature e un'anteprima interattiva indipendente.
- Ispeziona le texture del modello di riferimento, esporta le mesh supportate come OBJ/FBX con dipendenze oppure aprine una direttamente in Editor di mesh. Sostituzione/anteprima di importazione, scambio, modifica dei materiali e passaggi di strumenti per le texture non sono azioni mesh di Esplora archivi.
- Usa [Posizionamento e animazioni](https://github.com/Ratty123/CDMW-Full/wiki/Italiano#placement_studio) per rivedere il posizionamento delle apparecchiature supportate, i socket e le sostituzioni delle animazioni.
- Ispeziona ed estrai le voci DDS senza modificarle, applica patch alle voci audio supportate e ripristina i backup creati da operazioni di patch non relative alle texture supportate.
- Usa Texture per modificare, ricolorare, aumentare la risoluzione e verificare le sostituzioni.

- Non tutti i formati di archivio sono modificabili.
- Il supporto per la navigazione e l'anteprima è più ampio rispetto al supporto delle patch, quindi utilizza le azioni visibili accanto all'anteprima per vedere cosa è attualmente disponibile per la voce selezionata.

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

#### Estrai o trasferisci

- **Esporta selezionato** è il percorso più sicuro per un numero limitato di file.
- **Esporta tutto** o filtrata è utile dopo aver verificato che il filtro corrisponda esattamente a ciò che ti aspetti.
- Estrae le immagini DDS/supportate quando necessario, quindi apre direttamente lo strumento texture dedicato. Esplora archivi mantiene l'elaborazione delle texture al di fuori della sua normale superficie di azione.

- L'applicazione delle patch all'archivio è intenzionalmente separata dalla normale navigazione.
- Le azioni di patch vengono visualizzate solo per i formati supportati e utilizzano la conferma esplicita più backup/ripristino dove disponibile.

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
- [Modello e posizionamento](#new_item_studio-3)
- [Statistiche e prezzi](#new_item_studio-4)
- [Effetti e vantaggi](#new_item_studio-5)
- [Distribuzione](#new_item_studio-6)
- [Uscita](#new_item_studio-7)
- [Risoluzione dei problemi](#new_item_studio-8)

</details>

<a id="new_item_studio"></a>

**Crea nuovo oggetto** crea un nuovo equipaggiamento o oggetto utilizzabile da un modello di gioco supportato.

1. **Modello**: cerca nomi interni, chiavi oggetto, tipi di equipaggiamento o qualsiasi nome disponibile nella lingua del gioco. La tabella mostra i nomi inglesi quando disponibili.
1. **Identità**: mantieni gli ID assegnati o scegli Manuale. Sono richiesti nomi inglesi; le voci mancanti nella lingua degli oggetti ricadono nell'inglese.
1. **Modello e posizionamento**: mantieni il modello o importa glTF, GLB, OBJ, DAE, FBX o ZIP. FBX necessita del convertitore configurato. Controlla il posizionamento, i materiali, le varianti, i coloranti e l'icona.
1. **Statistiche e prezzi**: confronta i valori grezzi del gioco con il modello. Le modifiche avanzate alle statistiche rimangono sperimentali.
1. **Effetti e vantaggi**: scegli i vantaggi di gioco separatamente dagli effetti visivi. Quattro vantaggi è il limite predefinito; dalle cinque alle otto richiede la modalità sperimentale. Applicare il posizionamento dell'effetto scenico prima della pianificazione.
1. **Distribuzione**: controlla negozi, ricette di fabbricazione, fonti di ricompense supportate e gruppi di oggetti. I percorsi di distribuzione salvati sono inclusi nel piano finale.
1. **Uscita**: **Costruisci piano** è in sola lettura. Esporta un pacchetto mod oppure controlla e conferma un'installazione come overlay. **Crea** nuovo oggetto non installa negli archivi originali del gioco.

I punti di aggancio validi del modello vengono preservati.

> [!NOTE]
> Il trasferimento dei pesi dell'armatura richiede un modello compatibile o un corpo donatore verificato; disabilita la fisica del modello e controlla gli avvisi di **Crea** piano.

- Ogni sezione della mesh è limitata a 65,535 vertici.
- Le tinture dei modelli importati sono disattivate per impostazione predefinita.

Overlay installati rimuove un'installazione CDMW selezionata preservando le altre.

> [!NOTE]
> I conflitti nei file condivisi e le dipendenze delle ricette possono bloccare la rimozione.

- Unisci mod scrive un pacchetto DMM separato da cartelle mod compatibili.

> [!NOTE]
> I conflitti bloccano l'esportazione.

1. Usa il pacchetto unito al posto dei pacchetti di origine.

- Controlla le mod dopo gli aggiornamenti del gioco confronta gli originali registrati con il gioco attuale.

1. Esamina i conflitti prima di scrivere un pacchetto DMM aggiornato separato; le mod di origine e i file di gioco restano invariati.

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

### Modello e posizionamento

1. **Importa** il modello con le texture a cui fa riferimento.

- FBX usa l'eseguibile Blender configurato.

1. Controlla ogni parte e variante; le armature richiedono pesi di skinning compatibili e un modello o corpo donatore supportato.

> [!NOTE]
> Una sezione non può superare 65.535 vertici.

> [!WARNING]
> Un'anteprima funzionante da sola non dimostra la compatibilità dell'esportazione.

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

<a id="new_item_studio-4"></a>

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

- **Impostazioni** dell’oggetto aggiunge materiali di riparazione, regole degli oggetti, ricompense di estrazione, azioni d’uso, tempi di ricarica, cariche e importi a larghezza completa.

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

<a id="new_item_studio-5"></a>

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

<a id="new_item_studio-6"></a>

### Distribuzione

1. Scegli come il giocatore ottiene l'oggetto: negozio, ricetta, ricompensa o gruppo di oggetti supportato.
1. Controlla quantità, prezzi, ingredienti e dipendenze.

> [!WARNING]
> Le modifiche a ricette e ricompense restano sperimentali.

- Un record valido senza una distribuzione funzionante potrebbe non diventare mai disponibile durante il gioco normale.

<a id="new_item_studio-7"></a>

### Uscita

1. Scegli il tipo di output ed eventuale mod esistente usata come base, poi seleziona **Costruisci piano** sotto lo stato del piano in Destinazione.
1. Leggi aggiunte previste, dipendenze, avvisi ed errori bloccanti.

- Le modifiche all'oggetto, alla mod esistente usata come base o alla scelta del pacchetto oggetto annullano il piano, e lo stato ne indica il motivo.
- Cartella di output, gestore, nome della mod e numero della cartella overlay vengono applicati durante la scrittura e mantengono il piano.

> [!NOTE]
> **Costruisci piano** è in sola lettura; esportare una cartella, scrivere un pacchetto e installare un overlay sono azioni separate.

> [!WARNING]
> - **Cartella della mod** supporta CDUMM, JMM e, secondo la build, DMM, con ZIP facoltativo.
> - DMM è stato riattivato per prove con un gestore aggiornato; la conservazione di nuovi oggetti e texture deve ancora essere verificata nel gioco.
> - Le build precedenti disattivano questo percorso.
> - Controlla versioni installate e note di rilascio prima di sceglierlo.

1. **Aggiungi a una mod esistente** estende deliberatamente un pacchetto selezionato.

- **Includi oggetti montati in una nuova mod** copia gli oggetti supportati degli overlay installati in un pacchetto separato.

1. Controlla tutti gli oggetti e gli archivi inclusi e segui le istruzioni generate di sostituzione e ripristino, invece di attivare insieme i pacchetti originali e quello combinato.

Pacchetto oggetto indipendente scrive un pacchetto di creazione portatile .cditem, non un archivio del gioco.

> [!WARNING]
> Aggiungilo in Gestione delle mod, controlla **Applica modifiche** e usa il percorso di avvio sperimentale documentato.

L'installazione fisica è un'azione avanzata separata.

> [!NOTE]
> Conflitti di proprietà irrisolti, dipendenze mancanti e moduli non supportati restano bloccati.

> [!WARNING]
> In File condivisi, analizza gli oggetti indipendenti installati negli archivi, attiva JSON dei campi DMM V3 (sperimentale), quindi Esporta oggetti installati.

- Unisci mod offre la stessa opzione per le esportazioni semantiche conservate.
- L’opzione è inizialmente disattivata.

> [!NOTE]
> Sono supportati solo modelli e icone esistenti; le modifiche non supportate vengono rifiutate.

- Le nuove scorte vengono aggiunte in fondo.

1. **Importa** o riesporta cdmw-source/cdmw-semantic.cditem tramite CDMW per mantenere identità originali, ID assegnati e prove delle dipendenze.

Attiva il pacchetto DMM al posto dei contributi originali.

> [!NOTE]
> DMM non impone gli hash delle sorgenti al montaggio: riesporta dopo gli aggiornamenti del gioco e controlla il registro.

> [!WARNING]
> Il montaggio DMM, il comportamento nel gioco e la compatibilità dei salvataggi restano da verificare.

<a id="new_item_studio-8"></a>

### Risoluzione dei problemi

- La prima lettura degli archivi dopo che il gioco o una mod li hanno modificati verifica il catalogo degli archivi in cache rispetto ai file indice del gioco.
- Su un'unità lenta può richiedere fino a un minuto; le letture successive riutilizzano il risultato finché gli archivi non cambiano di nuovo.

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
- I modelli che richiedono un download o un'importazione vengono risolti prima che **Crea** nuovo oggetto apra il suo passaggio **Modello**.
- Posizionamento, revisione dei materiali, pianificazione dell'output e qualsiasi decisione di modifica dell'archivio rimangono in **Crea** nuovo oggetto.

#### Riferimenti

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/model_library/README.md)

[↑ Contenuto](#contents)

---

<a id="guide-item-icons"></a>

## Creatore di icone

<a id="icon_creator"></a>

**Creatore di icone** trasforma un'immagine sorgente in una risorsa icona oggetto utilizzando un target di archivio compatibile come autorità di formato e percorso.

- Scegli o invia un'immagine, verifica la sua compatibilità e utilizza le dimensioni dell'icona di destinazione e il contratto DDS.
- Genera un pacchetto sostitutivo per un'icona esistente oppure lascia che **Crea** nuovo oggetto utilizzi il risultato per una nuova identità dell'apparecchiatura.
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
> - **Posizione**, scala o animazione potrebbero essere errate nel gioco.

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

1. **Applica** prepara la modifica; **Ripristina** e Annulla/Ripeti recuperano le impostazioni precedenti.

- Termina, convalida e usa **Costruisci mod** per includere i file associati dei materiali.

- Le parti che condividono un contenitore di materiale richiedono impostazioni corrispondenti.
- **Ripristina** le modifiche incompatibili prima di scegliere un altro esperimento.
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

1. In **Modifica** profilo per la mod, scegli il gruppo di assegnazione condiviso e il profilo originale, poi seleziona i valori grezzi da sovrascrivere.

- **Applica** modifica profilo e **Ripristina** assegnazione profilo supportano Annulla/Ripeti.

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
- Con l’output **Modifica libera**, **Termina la modifica della mesh** salva direttamente il pacchetto.

- **Adatta** tutti gli indumenti attivi avvia le nuove configurazioni con aderenza al 100% e conserva le scelte esplicite per parti e isole della mesh.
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
- **Impostazioni**, regioni del corpo o maschere di protezione diverse mantengono le isole indipendenti.

- Gli adattamenti complessi e le modifiche ai cursori del corpo possono richiedere fino a 90 secondi.

1. Controlla polsini, ascelle, cinture e decorazioni sottili prima di **Bake**; le pieghe complesse possono ancora richiedere correzioni manuali.

- Annulla un'applicazione errata o ricarica le mesh originali prima di riprovare.

1. Per adattare e rimuovere parti, una sequenza affidabile è adattare, ispezionare, **Bake**, **Termina la modifica della mesh**, quindi **Avvia passaggio successivo**.

- Escludi le parti indesiderate in quel passaggio successivo e costruisci la mod.

> [!NOTE]
> La topologia non supportata resta tale dopo la riapertura.

- Corpo e indumenti mantengono separatamente i percorsi originali nell'archivio.

<a id="mesh_editor-10"></a>

### Termina la modifica della mesh

> [!IMPORTANT]
> - **Termina la modifica della mesh** accetta una revisione convalidata in CDMW.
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

- Quando apri un file di gioco che ha già delle bozze, CDMW ti chiede cosa fare prima di caricare qualsiasi cosa.

1. Scegli Riprendi per la bozza più recente, Ricomincia per modificare il file di gioco, oppure **Scegli una bozza...** per sceglierne un'altra.

- Le tue bozze vengono conservate in ogni caso.

- Se il gioco ha modificato il file dopo il salvataggio del lavoro, CDMW chiede conferma prima di continuare dalla sua copia salvata del file precedente.
- La cronologia di Annulla/Ripeti non viene salvata.
- Un salvataggio precedente recuperato potrebbe non includere la modifica più recente.

<a id="mesh_editor-12"></a>

### Esporta file mesh

1. Per modificare in un'altra applicazione, conserva il GLB, FBX o OBJ esportato insieme ai file associati CDMW.

- Il ritorno esatto richiede identità stabili di vertici e articolazioni; i modificatori che alterano la topologia possono invalidarlo.
- In Blender, conserva gli attributi _CDMW_VERTEX_ID per GLB o il livello UV CDMW_VERTEX_ID per FBX, esporta le mesh e l'armatura desiderate e includi tutte le influenze delle ossa.

1. Segui la guida di scambio modificabile per le impostazioni specifiche del formato.

<a id="mesh_editor-13"></a>

### Costruisci mod

**Costruisci mod** include i file associati generati necessari.

> [!NOTE]
> L'esportazione di una sola mesh può non essere disponibile se quei file non possono accompagnarla.

- Cartelle di output e ZIP esistenti non vengono sovrascritti.
- Se l'esito è incerto, ispeziona l'output finale prima di riprovare con una nuova destinazione.

- Dopo un Adattamento, **Costruisci mod** esclude il corpo su cui è stato adattato l'abbigliamento, anche in un passaggio di modifica successivo, così la mod cambia solo l'abbigliamento e le altre mod del corpo continuano a funzionare.
- Anche Installa come overlay lo esclude.
- Per includere anche le modifiche che hai fatto al corpo, attiva **Includi il corpo** nella finestra **Costruisci mod**.

1. Per verificare un'esportazione, riapri l'output effettivamente completato con le sue dipendenze e confronta una modifica nota.

> [!NOTE]
> Aprire la voce d'archivio originale o riprendere l'editor attivo non rilegge i byte esportati.

- Aspetto dell'anteprima e convalida del pacchetto restano distinti dalle prove nel gioco.

- **Esporta file mesh** scrive una risorsa ricostruita separata. **Costruisci mod** scrive un pacchetto di file separati per gestori mod o un pacchetto di gruppi di archivio DMM.
- l'installazione come overlay richiede revisione, conferma, un gioco chiuso e un ripristino verificato. **Ripristina** l'ultima installazione overlay utilizza la ricevuta salvata.

1. Usa Texture per modificare le texture; Aspetto capelli offre anche un passaggio dedicato alla modifica DDS.
1. Usa **Crea** nuovo oggetto per una nuova identità di equipaggiamento e Posizionamento & Animazioni per il posizionamento dell'equipaggiamento.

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

**Posizionamento e animazioni** è l'area di lavoro focalizzata per modificare la posizione di un'arma o di un pezzo di armatura e il comportamento del suo percorso di animazione di estrazione/riponimento.

- Rivedi la destinazione nella viewport, regola i valori di posizionamento supportati e instradala a un altro socket compatibile.
- Riassegna i riferimenti di animazione di disegno/archiviazione supportati senza presentare come sicura la creazione di animazioni complete non supportate.
- scegli Prepara anteprima, confronta Prima e Dopo e controlla i dettagli e i file esatti. I controlli distinguono Superato, Avviso, Non verificato e Bloccato; il comportamento di runtime non supportato rimane non verificato.
- Modifiche esaminate dal pacchetto per CDUMM, DMM o JMM; gli scambi di grafici non supportati o le modifiche binarie a lunghezza variabile rimangono al di fuori del flusso di lavoro consentito.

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

1. Aperto **Utilità > Gestione delle mod** senza creare un oggetto o leggere prima gli archivi **Crea** nuovo oggetto.

- **Panoramica** mostra lo stato delle installazioni, le cartelle di archivi mancanti e le scorciatoie. **Mod installate** elenca le installazioni CDMW con anteprime dei modelli. **Oggetti indipendenti** installa pacchetti sperimentali .cditem.
- **Riconfeziona** converte cartelle o ZIP di mod per un gestore supportato e mostra i risultati nella stessa pagina.
- **Unisci mod** combina cartelle mod compatibili in un pacchetto separato. **Controlla i mod dopo gli aggiornamenti del gioco** confronta i dati sorgente registrati con il gioco corrente.
- **Recupero** offre azioni per ricostruire, riapplicare e ricominciare, e controlla le modifiche agli archivi originali prima di spostarle in un overlay.
- La rimozione e il ripristino richiedono revisione e conferma, quindi preservare il flusso di lavoro di backup e rollback esistente. L'anteprima non scrive negli archivi del gioco.

<a id="mod_package_retrofit"></a>

### Retrofit/Repackage

1. Aperto **Utilità > Gestione delle mod > Riconfeziona** per controllare e convertire cartelle o ZIP di mod esistenti per un gestore supportato.

- Apri la mod esistente, rivedi i file e i metadati rilevati e scegli il layout di destinazione desiderato.
- Scrivi il risultato riconfezionato come output separato anziché modificare gli archivi di gioco distribuiti.
- Utilizzare i metadati del gestore e il report della cartella generati per esaminare il risultato prima dell'installazione.

<a id="mod_packaging"></a>

### Creazione pacchetti mod & output

L'app mantiene separati l'output del flusso di lavoro normale e il pacchetto pronto per la modifica in modo da poter esaminare i risultati prima di inserirli in un gestore mod.

- **Radice di uscita** è la normale cartella dei risultati DDS per Texture Workflow.
- **Esportazione pronta per le mod** scrive un albero di file separati con prefisso pacchetto con `manifest.json` e metadati del gestore opzionali quando la modalità di esportazione è abilitata.
- **Gestori mod di destinazione**: seleziona un profilo supportato dallo strumento che produce il pacchetto. I pacchetti di mesh, texture e nuovi oggetti hanno strutture e limiti di compatibilità diversi. Mantieni intatti la struttura delle cartelle e i descrittori generati; non copiare le regole dei metadati da un altro flusso di lavoro.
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

1. **Aggiungi a una mod esistente** estende deliberatamente un pacchetto selezionato.

- **Includi oggetti montati in una nuova mod** copia gli oggetti supportati degli overlay installati in un pacchetto separato.

1. Controlla tutti gli oggetti e gli archivi inclusi e segui le istruzioni generate di sostituzione e ripristino, invece di attivare insieme i pacchetti originali e quello combinato.

Pacchetto oggetto indipendente scrive un pacchetto di creazione portatile .cditem, non un archivio del gioco.

> [!WARNING]
> Aggiungilo in Gestione delle mod, controlla **Applica modifiche** e usa il percorso di avvio sperimentale documentato.

L'installazione fisica è un'azione avanzata separata.

> [!NOTE]
> Conflitti di proprietà irrisolti, dipendenze mancanti e moduli non supportati restano bloccati.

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

**Ricerca** è la superficie di analisi per famiglie di texture raggruppate e revisioni pesanti di metadati.

- Ispeziona le famiglie DDS raggruppate e i relativi ruoli semantici dedotti.
- Usa **Resolver sconosciuto** per rivedere e assegnare classificazioni incerte.
- Apri analisi DDS, report, riferimenti e note locali.
- Rivedi i riepiloghi del pianificatore/percorso/profilo e il contesto a livello di famiglia prima di impegnarti in rischiose modifiche al flusso di lavoro.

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

</details>

<a id="profile_settings"></a>

### Profilo e impostazioni

- **Profilo > Esporta profilo** scrive sia la configurazione del flusso di lavoro che uno snapshot completo delle impostazioni.
- I profili correnti includono percorsi, regole/profili del flusso di lavoro, metadati del pacchetto mod, controlli attuali di Esplora archivi, aspetto, lingua, ripristino all'avvio, prestazioni, cache di archivio/preferenze di indicizzazione, controlli grafici di anteprima 3D, opzioni di sostituzione texture, preferenze del pennello/strumento Texture Editor, istruzioni di sicurezza e geometria della finestra salvata.

- Un profilo dell'app è un'istantanea dell'intera app, non un profilo separato per scheda. **Include** le preferenze per strumento e il layout della finestra separata all'interno di quel file di profilo.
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

<a id="guide-contributing"></a>

## Contribuire

<a id="contributing"></a>

1. Consulta la guida ai contributi del repository per requisiti di sviluppo e regole di segnalazione.

- Descrivi attività, risultato atteso e un esempio riproducibile.

1. Mantieni le modifiche al codice circoscritte ed esegui i controlli del comportamento interessato.

- Distingui i controlli su sorgenti, pacchetto, anteprima e gioco.

- Aggiorna il Wiki GitHub e la documentazione della Guida quando cambiano flussi, comandi, output supportati o limiti.

1. Mantieni allineate le 14 lingue dell'interfaccia.

- La sorgente comune della documentazione e i cataloghi di traduzione alimentano entrambe le versioni; esporta e controlla il Wiki prima della pubblicazione.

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

CDMW `0.11.0-alpha.27` · `435a6497b614`
