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
- [Movimento e combattimento](#guide-placement-and-animations)
- [Velocità e prefab (spostato)](#guide-speed-and-prefabs)
- [Audio & Doppiaggio](#guide-audio-and-voiceover)
- [Modellazione e adattamento](#guide-morph-and-refit)
- [Blender Bridge](#guide-blender-bridge)
- [Texture](#guide-textures)

**Utilità**

- [Gestione delle mod](#guide-mod-management)
- [Progetti e conflitti](#guide-projects-and-conflicts)
- [Oggetti indipendenti](#guide-independent-item-packages)
- [Traduzioni / Ricerca di testo](#guide-translations-and-text-search)
- [Esplora formato / Ricerca](#guide-formats-and-research)

**Aiuto**

- [Profilo e impostazioni](#guide-settings-and-profiles)
- [Connessioni IA (MCP)](#guide-ai-connections)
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

[Lista di controllo per la prima esecuzione](#guide-getting-started) · [Crea nuovo oggetto](#guide-create-new-item) · [Editor di mesh](#guide-mesh-editor)

<a id="overview"></a>

### Panoramica

| Zona | Strumenti |
| --- | --- |
| Beni | [Crea nuovo oggetto](#new_item_studio), [Esplora archivi](#archive_browser), [Libreria di modelli](#model_library), e [Creatore di icone](#icon_creator) |
| Creazione | [Editor di mesh](#mesh_editor), [Movimento e combattimento](#placement_studio), [Audio & Doppiaggio](#audio_studio), [Modellazione e adattamento](#morph_refit), [Blender Bridge](#blender_bridge), e [Texture](#workflow_overview) |
| Utilità | [Gestione delle mod](#mod_management), [Progetti e conflitti](#projects_conflicts), [Esplora formato](#format_explorer), [Traduzioni](#translation_studio), [Ricerca](#research), e [Ricerca di testo](#text_search) |

- Alla prima esecuzione, seguire le istruzioni [Lista di controllo per la prima esecuzione](#first_run_checklist).
- L’app si apre nello Spazio di lavoro compatto.

**Aiuto > Documentazione** apre il manuale della wiki di GitHub nella lingua dell’interfaccia.

> [!NOTE]
> Se CDMW non riesce ad aprire un browser, apre il manuale integrato.

- **Tavolozza dei comandi** si apre con Ctrl+Maiusc+P dall’app o dalla vista 3D dell’Editor di mesh.
- Cerca comandi dello strumento corrente o dell’app.
- I comandi recenti sono in cima con le scorciatoie.
- I comandi non disponibili spiegano il motivo.
- Nell’Editor di mesh agiscono sulla scheda visibile.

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
- CDMW non scrive mai negli archivi del gioco: l'estrazione e l'anteprima li leggono soltanto, e ciò che crei viene scritto come mod.

- CDMW non scrive mai nella cartella del gioco.
- Una cartella di output, di build o di mod scelta al suo interno, dentro una cartella DLC del gioco o dentro qualsiasi altra installazione di Crimson Desert viene rifiutata prima di scrivere qualcosa, e il messaggio indica la cartella.

1. Scegli una cartella fuori dal gioco; un gestore di mod installa la mod.

- Solo Ripristina backup... e Rimuovi ciò che ha installato un CDMW precedente... in Sfoglia archivi scrivono lì, per rimettere o togliere ciò che un CDMW precedente ha cambiato.
- Se cambi la cartella del gioco mentre CDMW è aperto, quella precedente resta protetta finché CDMW non si chiude.

> [!NOTE]
> **Svuota radice** e **Cancella le radici del flusso di lavoro** rifiutano anche le cartelle che contengono un’installazione del gioco.

Se non sei sicuro di cosa sia un file, classificalo o esaminalo in Ricerca prima di assegnare un profilo di flusso di lavoro aggressivo.

[↑ Contenuto](#contents)

---

<a id="guide-getting-started"></a>

## Lista di controllo per la prima esecuzione

<a id="first_run_checklist"></a>

1. Nel **Impostazioni > Aspetto**, scegli la lingua e il tema condiviso che preferisci.
1. Nel **Impostazioni > Configurazione**, esegui **Inizializza area di lavoro** se vuoi che l’app crei le consuete cartelle di lavoro, quindi controlla lo stato dei componenti ausiliari inclusi e facoltativi.
1. Nel **Impostazioni > Percorsi > Posizioni degli archivi**, imposta **Gioco / Pacchetto** sulla cartella Crimson Desert o sulla radice dei pacchetti prima della prima scansione di Esplora archivi.
1. Inizia da **Esplora archivi** con un’esplorazione in sola lettura: esegui la scansione, filtra, visualizza l’anteprima, controlla i collegamenti Famiglia risorse ed estrai un piccolo campione prima di aprire uno strumento di creazione.
1. Usa l’ [Indice della documentazione](#guide-tools-and-navigation) oppure cerca uno strumento.
1. In **Texture > Aumenta risoluzione**, imposta **Radice DDS originale**, **Radice PNG**, e **Radice di uscita**. Usa prima **Disabilitato** quindi un **Real-ESRGAN NCNN** o **chaiNNer** configurato.
1. Mantieni attive la politica texture che privilegia la conservazione e le regole automatiche, visualizza l’anteprima del piano e prova un piccolo batch filtrato prima di ampliarlo.
1. Scegli cartelle di output esterne alla cartella del gioco. Abilita e monta le mod finite in DMM.
1. Quando la configurazione è stabile, esporta da **Impostazioni > Generale** un profilo dell’app, così da poter ripristinare insieme percorsi, preferenze, lingua e layout.

Se qualcosa fallisce, apri [Risoluzione dei problemi e limiti](#troubleshooting) e controlla il registro in tempo reale prima di modificare molte impostazioni contemporaneamente.

#### Riferimenti

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#install)

[↑ Contenuto](#contents)

---

<a id="guide-tools-and-navigation"></a>

## Indice della documentazione

| Nome | Percorso |
|---|---|
| [Sfoglia archivi](#guide-archive-browser) | Beni > Sfoglia archivi |
| [Crea nuovo oggetto](#guide-create-new-item) | Beni > Crea nuovo oggetto |
| [Libreria di modelli](#guide-model-library) | Beni > Libreria di modelli |
| [Icone degli oggetti](#guide-item-icons) | Beni > Icone degli oggetti |
| [Editor di mesh](#guide-mesh-editor) | Creazione > Editor di mesh |
| [Bozze e mod](#guide-mesh-editor) | Creazione > **Bozze e mod** |
| [Movimento e combattimento](#guide-placement-and-animations) | Creazione > Movimento e combattimento |
| [Audio & Doppiaggio](#guide-audio-and-voiceover) | Creazione > Audio & Doppiaggio |
| [Texture](#guide-textures) | Creazione > Texture |
| [Gestione delle mod](#guide-mod-management) | Utilità > Gestione delle mod |
| [Esamina formati di file](#guide-formats-and-research) | Utilità > Esamina formati di file |
| [Modifica traduzioni](#guide-translations-and-text-search) | Utilità > **Modifica** traduzioni |
| [Ricerca risorse](#guide-formats-and-research) | Utilità > Ricerca risorse |
| [Cerca nel testo dei file](#guide-translations-and-text-search) | Utilità > Cerca nel testo dei file |

[↑ Contenuto](#contents)

---

<a id="guide-faq"></a>

## Domande frequenti

<a id="faq"></a>

##### Devo usare Editor di mesh o Crea nuovo oggetto?

Usa Editor di mesh per modificare un modello esistente del gioco. Usa Crea nuovo oggetto per creare un oggetto separato con identità, aspetto e modalità di ottenimento propri; puoi aprire il suo modello importato in Editor di mesh.

### [Editor di mesh](#mesh_editor)

##### Termina la modifica della mesh installa le mie modifiche?

Per un modello aperto da Esplora archivi, **Termina la modifica della mesh** accetta la modifica e salva una bozza. Usa **Costruisci mod** per scrivere la mod, poi attivala e montala in DMM. **Modifica libera** usa la propria esportazione del pacchetto.

##### Perché una parte nascosta compare comunque nell'esportazione?

**Visualizza** nasconde una parte solo nell'anteprima. Per un modello di gioco compatibile, escludila dall'esportazione con **Mod** o **Includi**, poi controlla **Anteprima di uscita**. In Crea nuovo oggetto, deseleziona l'intero componente o elimina le facce indesiderate.

##### Come riprendo una modifica della mesh salvata?

Apri **Bozze e mod** e scegli **Continua a modificare** sulla bozza o sulla mod creata. Le modifiche ancora aperte nell'editor restano finché non le termini o le scarti, e la bozza conserva la cronologia di Annulla.

##### Posso modificare un modello in Blender e riportarlo in CDMW?

Usa Esporta… per salvare GLB, FBX o OBJ con i file di accompagnamento, poi **Apri pacchetto in CDMW...** per riportarlo in CDMW. Tieni insieme i file di accompagnamento. Il rientro esatto richiede identità stabili di vertici e articolazioni; modificare la topologia può impedirlo.

##### Quale opzione dei pesi devo scegliere importando in Editor di mesh?

**Mantieni i pesi importati** richiede il rig di gioco corrispondente al modello. **Riduci a sei influenze** riduce i pesi compatibili al limite del gioco. **Sposta sulle ossa genitore** mantiene i pesi delle ossa che il modello originale non usa spostandoli su un osso genitore. **Trasferimento da originale** copia i pesi dalla superficie originale; controlla il risultato in **Rig & pesi**.

##### Quali impostazioni di esportazione di Blender riportano indietro una mesh?

Esporta glTF 2.0 limitato a Selected Objects, con Data > Mesh > Attributes spuntato, Use Vertex Color su Active e Include All Bone Influences spuntato. Salva sopra il GLB esportato accanto al suo file associato .meta.json, poi scegli **Apri pacchetto in CDMW...**. Tutti i passaggi sono in Andata e ritorno con Blender, nell'Editor di mesh.

##### Perché CDMW rifiuta la mia mesh da Blender?

I suoi vertici non corrispondono più all'esportazione: sono stati aggiunti o eliminati vertici, un modificatore ha cambiato la topologia, gli ID dei vertici non sono stati esportati, oppure il file è tornato in un altro formato. Il messaggio indica la parte. Annulla quella modifica, oppure usa Importa sostituzione… per una nuova forma.

##### Perché il mio modello importato brilla come uno specchio?

Con **Materiali e texture importati**, la superficie viene dalla mappa o dal valore di rugosità del modello, altrimenti dalla parte del gioco che sostituisce. Una rugosità vicina allo 0% riflette come uno specchio; aumenta la Rugosità per una finitura più opaca.

### [Crea nuovo oggetto](#new_item_studio)

##### Come scelgo un modello di base per un nuovo oggetto?

Parti dalla stessa famiglia di equipaggiamento e prova prima il modello originale con un solo negozio. Il modello di base fornisce comportamento di gioco e dipendenze, senza adattare automaticamente qualsiasi forma importata.

##### Perché i pesi di skinning importati vengono rifiutati?

**Mantieni pesi importati** richiede lo scheletro del modello di base, con le ossa a riposo inalterate. Ottieni quel rig con **Esporta rig GLB…**, oppure importa con **Trasferisci dal modello** per copiarne i pesi. Controlla poi l'adattamento.

##### Come riporto le modifiche di Editor di mesh nel mio nuovo oggetto?

Scegli **Termina e torna a Crea nuovo oggetto**. CDMW accetta la modifica e riapplica il posizionamento se era già stato applicato. Se la modifica resta aperta, completala, poi scegli **Usa modifiche dell’Editor di mesh** in Crea nuovo oggetto.

##### Perché Costruisci piano segnala modifiche non applicate?

Scegli **Applica posizionamento** dopo aver cambiato il modello importato o il suo posizionamento, poi ricrea il piano. **Applica** anche le modifiche agli effetti in attesa. Seleziona ogni componente modificato per verificarne lo stato; **Costruisci piano** non applica queste modifiche al posto tuo.

##### Come esporto un nuovo oggetto e lo trovo nel gioco?

Scegli un negozio, una ricetta o una ricompensa in **Distribuzione**. Esporta una cartella mod DMM, oppure invia un pacchetto .cdmw tramite **Invia a DMM** in Gestione delle mod. Attiva la mod e l'eventuale voce di registrazione degli oggetti, poi montala in DMM; l'oggetto non viene aggiunto direttamente all'inventario.

##### Indossabile da e i riferimenti di adattamento adattano automaticamente il modello?

No. Indossabile da cambia chi può equipaggiare l'oggetto. Un riferimento di adattamento è soltanto una guida visiva e non viene incluso nell'esportazione. **Adatta** il tuo modello e provalo nel gioco; adattamento automatico e compatibilità non sono verificati.

##### Perché manca della pelle dopo aver accorciato un indumento?

In **Corpo sotto**, mantieni il corpo o gli strati di abbigliamento che il componente selezionato non deve più tagliare. Usa una cartella mod DMM; i pacchetti .cdmw non possono contenere queste modifiche. Altri oggetti equipaggiati possono ancora nascondere questi strati, quindi controlla nel gioco.

##### Perché il tessuto dipinto non si muove nell'anteprima?

Crea nuovo oggetto non simula il movimento del tessuto. Mantieni **Tessuto / fisica di riferimento** attivo per un modello importato con pittura del tessuto, applica il posizionamento e controlla gli avvisi. Il tessuto dipinto e le guide generate sono sperimentali e non sono stati verificati nel gioco.

##### Perché il mio oggetto importato è minuscolo, enorme o girato male?

Armature e abiti vengono posizionati esattamente come esportati, quindi esportali in piedi e dritti nel sistema di riferimento del corpo del gioco, meglio se sul rig ottenuto con **Esporta rig GLB…**. **Adatta al modello di riferimento** scala, ruota e sposta il modello sul modello di base, e **Reimposta rotazione** annulla la rotazione. Per le armi, usa **Rotazione rapida** e i valori di posizionamento. Poi scegli **Applica posizionamento**.

##### Posso importare FBX?

Sì. CDMW converte FBX con Blender, quindi la prima volta chiede blender.exe. GLB è la scelta migliore per i modelli con rig.

##### Cosa faccio se il mio modello ha troppi vertici?

Ogni sezione della mesh è limitata a 65.535 vertici. Riduci il modello in Blender prima di importarlo, per esempio con Decimate.

### [Texture](#workflow_overview)

##### Devo installare un convertitore DDS?

No. Il programma cd-texture-dx.exe incluso converte e ricostruisce i DDS. Le anteprime GPU supportate leggono direttamente i DDS; le altre usano ancora il convertitore.

##### Devo eseguire l'upscaling di ogni texture?

No. Inizia con colori visibili, interfaccia utente o texture emissive. **Normali**, maschere compresse, vettori, mappe di altezza e mappe di spostamento dovrebbero in genere rimanere per prime a meno che tu non conosca la famiglia.

##### Quando dovrei usare Texture replacer?

Utilizzalo per sostituzioni PNG/DDS modificate una tantum. Utilizza Texture Workflow per la ricostruzione in batch o l'upscaling in batch di un albero di file DDS separati.

##### Qual è il primo backend più sicuro?

Usa **Disabilitato** prima per dimostrare i percorsi e il comportamento di ricostruzione DDS. Quindi prova prima direttamente **Real-ESRGAN NCNN** o un'estrazione nota **chaiNNer** catena su un piccolo sottoinsieme.

##### Perché la luminosità o i dettagli dell'output sono cambiati?

I modelli di alto livello e le modalità di correzione possono modificare luma, contrasto, alfa o dettaglio. Confronta con l'originale, prova un modello diverso, riduci le impostazioni aggressive o prova la correzione della corrispondenza della fonte per le texture visibili.

### Generale

##### Un’app IA può creare mod per me?

Un’app IA può lavorare negli strumenti di CDMW mentre guardi, ma è un aiuto, non un creatore di mod: controlla ogni modifica prima di creare la mod e provala tu stesso nel gioco. Vedi [Connessioni IA (MCP)](#ai_connections).

##### La patch dell'app può essere archiviata direttamente?

CDMW crea mod per DMM. Sfogliare, visualizzare in anteprima ed estrarre comporta solo la lettura degli archivi del gioco.

##### Dove sono archiviate le impostazioni?

Il file di configurazione e la cache sono archiviati accanto all'eseguibile o al checkout della sorgente locale. Vedi [Impostazioni, file e dipendenze](#settings_files).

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

- **Esplora archivi** scansiona ed esplora gli archivi di Crimson Desert in vista piatta o ad albero.

1. Usalo per vedere in anteprima ed estrarre file o salvare le modifiche supportate come mod DMM non compresse.

> [!WARNING]
> - **Prima nota di scansione:** imposta **Impostazioni > Percorsi > Posizioni di archivio > Gioco/Pacchetto** .
> - L'indicizzazione globale facoltativa dei file associati può richiedere molto tempo poiché legge molti file associati dei materiali per creare connessioni di texture inverse.
> - Se la abiliti, lasciala completare; il conteggio dei lavoratori e il comportamento della cache sono configurati in **Impostazioni > Prestazioni**.

- Le scansioni della cartella del gioco ignorano bin64 (inclusi BSX, CDAL, dmm, CrimsonFastLoad e .CrimsonModsCache) e le cartelle principali BSX, CDAL, CrimsonFastLoad, dmm e .CrimsonModsCache per impostazione predefinita.
- Gli elenchi di esclusione personalizzati salvati restano invariati.
- Per escludere manualmente un caricatore di mod o una cartella di dump, aggiungi bin64 o quella cartella in **Impostazioni** > Percorsi > Cartelle ignorate, quindi ricarica o aggiorna gli archivi.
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
| Movimento e combattimento | Posizionamento dell'equipaggiamento, animazione e revisione del combattimento. | Apri l'area di lavoro dedicata da Creazione. I file di fisica HKX si aprono nell'Editor della fisica HKX dal menu Strumenti o dal menu contestuale del file. |

- Scansiona le radici dei pacchetti e memorizza nella cache locale l'indice dell'archivio scoperto.
- Filtra per percorso, pacchetto, cartella, probabile ruolo, dimensione e anteprima, quindi passa dalla navigazione semplice a quella ad albero secondo necessità.
- Usa l’ **Stato** colonna per comprendere i duplicati dai gestori mod come DMM: le righe mod attive sostituiscono quelle originali, le righe ombreggiate sono presenti ma non il payload attivo e le righe aggiunte mod non hanno controparti originali.
- Anteprima DDS/immagini supportati, file simili a testo, risorse strutturate come `.app_xml`, `.prefabdata_xml`, `.prefab`, `.levelinfo`, `.palevel`, `.roadsector`, `.road`, `.nav`, `.pabc`, `.pabv`, `.pabgb`, `.pabgh`, riepiloghi HKX/Havok, audio/video e risorse del modello come `.pam`, `.pamlod`, e `.pac`.
- Estrai i contenuti selezionati o filtrati in cartelle separate.
- Usa **Ricerca oggetto** quando un nome/categoria/icona è un punto di partenza migliore di un percorso grezzo; le categorie di armature ed equipaggiamenti per cavalli vengono dedotte dai nomi degli oggetti, dagli ID e dai metadati del gioco, ove possibile.
- In Ricerca oggetto, seleziona Navi per sfogliare equipaggiamento, progetti e materiali navali. Seleziona Solo oggetti del DLC per mostrare i nuovi oggetti di qualsiasi categoria; gli oggetti del gioco base aggiornati dal DLC sono esclusi. I conteggi delle categorie seguono la casella e il filtro viene ricordato alla riapertura. Cancella lo reimposta.
- «Nascondi oggetti non equipaggiabili» controlla gli avvisi, l’equipaggiamento nascosto o di prova e i modelli del giocatore. Seleziona «Armature maschili» o «Armature femminili» per filtrare per modello. I pezzi condivisi compaiono in entrambi gli elenchi. «Tutte le armature» include i casi incerti. L’uso in gioco resta da verificare. «Cancella» azzera i filtri.
- Gli ingranaggi dell’Abisso inseribili negli alloggiamenti si trovano in Progression / Reward, sotto Skill o Stat. Le indicazioni dello slot di equipaggiamento non collocano questi oggetti nelle categorie delle armature.
- Usa **Ricerca corpi e volti** per esplorare modelli e varianti, incluse creature e cavalcature, con miniature e un'anteprima interattiva indipendente.
- Usa **Ricerca PNG** per trovare un PNG per nome o ID ed elencare ogni pezzo indicato dal suo file di aspetto: armatura, corpo, testa e capelli, ciascuno con il suo file `.pac` .
- Ispeziona le texture del modello di riferimento, esporta le mesh supportate come OBJ/FBX con dipendenze oppure aprine una direttamente in Editor di mesh. Sostituzione/anteprima di importazione, scambio, modifica dei materiali e passaggi di strumenti per le texture non sono azioni mesh di Esplora archivi.
- Usa [Movimento e combattimento](#placement_studio) per rivedere il posizionamento dell'equipaggiamento supportato, i socket, le sostituzioni di animazioni e gli eventi di combattimento di un movimento.
- Usa [Ispettore prefab](#prefab_inspector) per modificare ciò di cui è composto un prefab e salvarlo come mod.
- Ispeziona ed estrai le voci DDS senza modificarle qui.
- Ripristina backup... rimette i file di archivio che una versione precedente di CDMW ha modificato nel gioco, dal backup creato allora. Chiede conferma prima di scrivere e ripristina solo i file contenuti in quel backup. CDMW non modifica più gli archivi del gioco; tutto ciò che crea è una mod. Riscrive un file solo all'interno della cartella del gioco impostata in CDMW; un backup creato per un'altra cartella del gioco viene rifiutato prima di scrivere qualcosa, e il messaggio indica il file.
- Rimuovi ciò che ha installato un CDMW precedente... toglie gli overlay e il loader di gioco che CDMW fino alla 0.11.0-alpha.31 poteva installare nella cartella del gioco. Prima controlla ed elenca ogni cartella, file e voce che rimuoverà; rimuove solo ciò che può dimostrare essere stato messo da CDMW ed elenca tutto il resto come non di CDMW. Il tuo loader ASI e i backup dei salvataggi vengono mantenuti, e i numeri degli oggetti usati da **Invia a DMM** vengono prima spostati nella cartella di CDMW. Chiede conferma prima di rimuovere qualcosa, si rifiuta finché il gioco o DMM sono aperti e salva ogni file che modifica, quindi Ripristina backup... rimette tutto com'era. Se il controllo indica che l'elenco di montaggio della versione attuale del gioco nomina ancora cartelle di CDMW, usa prima Verifica integrità dei file di gioco in Steam, poi controlla di nuovo.
- Sostituisci suoni e modifica banchi di suoni come mod DMM con file separati: **Importa WAV come mod con file separati** su un `.wem`, e **Sostituisci suono incorporato come mod con file separati** o **Modifica banco di suoni come mod con file separati** su un `.bnk`. Gli archivi del gioco installato non vengono modificati. Vedi [Guide di Esplora archivi](#archive_guides).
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

- **Ricerca oggetto** apre insieme le parti indossate di un oggetto in Sfoglia archivi, con le sue varianti di materiale e senza il modello a terra.
- **Componenti del set** raggruppa il set per file.
- Selezionare un file evidenzia le sue parti e tiene visibile il set.

- **Scena** è un elenco ridimensionabile di file e parti accanto all’anteprima 3D.

1. Spunta un file o una parte per mostrarla, anche per i componenti di un prefab non caricati, come un fodero.

- Passa con il puntatore per evidenziare, fai clic per selezionare, poi fai clic sullo spazio vuoto o premi Esc per deselezionare.

- Usa **Mostra tutto** o **Isolare** nel pannello o nel suo menu contestuale.
- Il menu offre anche **Nasconditi** e **Anteprima solo di questo file**.
- Scegli **Apri le parti spuntate nell'Editor di mesh** per aprire in una sola sessione tutti i file con una parte spuntata.
- Le parti non spuntate restano nascoste.

- **Aggiungi alla scena** raccoglie modelli di oggetti o cartelle diversi in un'unica anteprima.
- Fai clic destro su un modello nell'elenco dei file e scegli la voce: il modello viene mostrato con i modelli già presenti nell'anteprima.
- Scelta sul modello mostrato, la voce inizia una scena con quel modello.
- Cerca il modello successivo e aggiungi anche quello; la scena resta mentre cerchi, e Cancella ambito la chiude.

- **Rimuovi dalla scena** nel menu contestuale del pannello Scena toglie un file dalla scena.
- Quando resta un solo modello, l'anteprima lo mostra da solo.
- **Apri le parti spuntate nell'Editor di mesh** apre i modelli della scena come un'unica sessione, e **Costruisci mod** scrive ogni file modificato in un'unica mod.

- Una scena contiene fino a 33 modelli, e si possono aggiungere solo modelli .pac.
- Ogni modello viene disegnato nel proprio spazio modello: l'armatura si allinea sul corpo, mentre un'arma o un oggetto di scena resta nella propria origine.

> [!NOTE]
> Aggiungi alla scena non sposta nulla al suo posto.

- Un modello che aggiungi viene disegnato nella sua variante di materiale predefinita; i pezzi del set di un oggetto mantengono i colori dell'oggetto.
- Scegli Anteprima solo di questo file su un modello della scena per iniziarne una nuova.

- Sfoglia archivi mostra il pannello per tutti i modelli.
- Libreria di modelli, Crea nuovo oggetto, la ricerca personaggi e l’anteprima di riferimento lo mostrano per i modelli con più parti.

- Ricerca oggetto mostra le icone delle navi e i collegamenti ai modelli recuperati; se un’icona non è disponibile, mantiene il riquadro con una lettera.
- Ricerca corpi e volti legge i nomi dei personaggi sia dal gioco base sia dal DLC.

- Il DLC include copie proprie di circa 13.500 file di base, soprattutto texture, dati dei livelli e modelli.
- Il browser degli archivi, le anteprime e gli editor aprono la copia del DLC, che il gioco dovrebbe caricare al posto del file di base.
- La ricerca per nome dell'oggetto trova anche gli oggetti del DLC.
- I pacchetti di texture possono sostituire texture incluse solo nel DLC; un pacchetto del genere richiede il DLC installato.
- Le voci audio offrono **Importa** WAV come mod con file separati, che scrive una mod con file separati per DMM invece di modificare gli archivi del gioco.

1. Sfoglia archivi e l’anteprima di sostituzione delle texture mostrano le DDS supportate sulla GPU.
1. Scegli RGB, R, G, B o A, un livello mip e la ricostruzione opzionale della Z delle normali; usa **Adatta**, 100%, zoom e spostamento.

- I canali con segno vanno dal nero a -1 al bianco a +1.

> [!NOTE]
> Gli input non supportati usano anteprime immagine.

- La tela di modifica resta invariata.

Se l’anteprima di un DDS mostra byte grezzi, apri Dettagli e includi nella segnalazione il percorso del file e la riga che inizia con Decoded preview failed.

> [!NOTE]
> Le sole stringhe leggibili non permettono di identificare l’errore di decodifica.

- I file preparati dagli archivi e la cache delle anteprime DDS supportano percorsi Windows lunghi senza modificare le impostazioni di Windows.
- Se l’accesso continua a non riuscire, Dettagli mostra l’errore del sistema operativo e la lunghezza del percorso.

- Riapri la voce DDS o scegli Aggiorna per riprovare un’anteprima non riuscita.
- La visualizzazione dei byte grezzi non viene salvata come anteprima riuscita.

1. Le azioni accanto all’anteprima mostrano quali modifiche o esportazioni sono disponibili per la voce selezionata.

- Se le texture a cui fa riferimento un modello non sono disponibili, l’anteprima ne mostra la geometria con l’avviso Texture non disponibili.
- Le texture predefinite di un altro materiale non vengono riutilizzate.

**Azioni > Risultati modificati...** elenca le mesh aggiunte da Editor di mesh durante la sessione corrente dell'app così puoi aprirne una per un altro passaggio.

#### Mod montate in DMM (sperimentale)

- Quando DMM 5 monta le mod tramite `bin64\dmm\manifest.tsv`, Sfoglia archivi, le anteprime, l'Editor di mesh, l'Editor di texture ed Estrai aprono i file montati da DMM al posto di quelli del gioco mantenendo originali le tabelle di gioco.
- Le anteprime mostrano un badge della mod DMM e Dettagli indica la mod attiva; CDMW non modifica mai i file di DMM.

Fare clic **Mod DMM** nella barra degli strumenti di Sfoglia archivi per passare a **Gestione delle mod > Montate in DMM**, ispeziona ogni file montato ed eventuali sovrapposizioni tra mod attive, passa tra DMM e file originali con aggiornamento immediato dell'anteprima, filtra Sfoglia archivi o apri direttamente mesh e texture DDS montate o sovrascritte.

#### Sequenze di decal legate allo scheletro

- Fai clic destro su un PASEQ nel browser degli archivi e scegli **Modifica** decal legata allo scheletro... per cambiare i percorsi delle texture e le impostazioni esistenti, quindi salvare una copia separata.
- Sono mostrate solo le impostazioni memorizzate; quelle assenti mantengono i valori predefiniti del gioco.
- La lunghezza dei percorsi delle texture può cambiare.
- Un salvataggio senza modifiche conserva i byte originali; le copie modificate vengono riaperte e controllate per individuare cambiamenti non richiesti.

> [!WARNING]
> Questo editor sperimentale supporta sequenze di decal legate allo scheletro con metadati 3 e serializzazione 13/14.

> [!NOTE]
> Non aggiunge eventi o impostazioni, non installa l’effetto e non verifica fusione, collegamento o rimozione nel gioco.

#### Esportazione GLB / FBX / OBJ

- **Impostazioni** > Prestazioni > Limite texture per l’esportazione delle mesh limita il lato più lungo a 512, 1K, 2K, 4K o 8K.
- Automatico mantiene le dimensioni di esportazione abituali.
- Prova 2K per le mesh grandi.
- Le immagini più piccole e i file originali restano invariati.

1. Scegli Esporta questo modello come GLB... per un modello PAC, PAM o PAMLOD.

- GLB è il primo formato per la modifica con rig; FBX e OBJ restano disponibili.
- GLB include metadati associati e texture individuate, oltre ai pesi quando scheletro e corrispondenza delle ossa sono risolti.

1. Mantieni insieme i file associati per la modifica di andata e ritorno.
1. Controlla gli avvisi: senza scheletro o corrispondenza risolta, l’esportazione non contiene pesi utilizzabili.

- OBJ contiene solo geometria.

- Per armature e vestiario dei PNG in `character/model/3_npc/`, **GLB** e **FBX** le esportazioni usano lo scheletro del giocatore della razza e del corpo del PNG.
- Alcune parti non hanno un rig: nessuno scheletro del gioco contiene tutte le loro ossa, quindi si possono esportare solo senza scheletro né pesi.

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
1. Usa **Aggiorna** dopo un aggiornamento del gioco. Il pulsante diventa **Annulla** dal primo controllo della versione. Scansione e il campo della cartella di gioco restano disabilitati fino alla fine dell’aggiornamento.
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
- Trovi le frecce in **Arma > Frecce / Munizioni** in Ricerca oggetto.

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

1. In Esplora archivi, fai clic su **Grafici delle azioni** e scegli **Trova grafico delle azioni per personaggio...**, seleziona lo slot d'arma di un personaggio e fai clic su **Modifica grafico**. Puoi anche fare clic con il pulsante destro su un grafico delle azioni (.paac) e scegliere **Modifica grafico delle azioni (Sperimentale)...**.
1. Premi Ctrl+F per cercare insieme per personaggio, slot e grafico, oppure incolla un percorso .paac.
1. Sotto ogni slot, la ricerca elenca i grafici inclusi dal grafico dello slot. Il grafico riprodotto dipende dalle armi equipaggiate, quindi controlla lo slot di quell'equipaggiamento e i suoi grafici inclusi: la posa di riposo di Kliff con due armi viene da dualweapon_upper, incluso dal suo grafico SubWeapon.
1. Nella scheda Animazioni, seleziona un'animazione. Cambia la sua clip, il suo spazio di fusione, Maschera corpo (MaskPart) o Clip inferiore abbinata e fai clic su **Imposta per questa animazione**; le altre animazioni che riproducono la stessa clip mantengono la loro. La modifica di Clip inferiore abbinata aggiorna automaticamente il relativo hash.
1. **Usa durata della clip** imposta la Fine clip dell'animazione sulla durata della clip nel campo Clip. **Mostra in Esplora archivi** trova quella clip per visualizzarne l'anteprima mentre l'editor resta aperto.
1. Fai clic su **Altri grafici che riproducono questa clip...** per vedere quali altri grafici riproducono la clip selezionata e quali personaggi li usano. Il gioco sceglie un grafico in base al personaggio e all'arma in mano, quindi seleziona ogni grafico che deve cambiare e fai clic su **Cambia nei grafici selezionati**; all'esportazione ricevono lo stesso cambio di clip nella stessa mod.
1. Digita nuovi valori di tempo nella colonna Nuovo sotto Temporizzazione. La velocità del grafico, sopra le schede, scala l'intero grafico.
1. Alcuni movimenti, come schivate e capriole, possono essere riprodotti dal grafico della parte inferiore del corpo del personaggio (per Kliff, basic_lower). Se una modifica dei tempi non si vede nel gioco, controlla anche quel grafico.
1. In Eventi del fotogramma, seleziona un evento per cambiarne il socket, la parte dell'equipaggiamento, l'effetto, il prefab o il sequencer, oppure la modalità e il tempo di fusione di un evento socket. Scegli Solo questa animazione o Ogni animazione che usa questo evento, poi fai clic su **Imposta campi dell'evento**. Gli eventi di combattimento (attacco, proiettile, suono, voce, scala del tempo, scuotimento della camera, rotazione e illusione) elencano anche numeri tipizzati, e gli eventi sonori mostrano i loro nomi Wwise; ciò che un numero fa nel gioco non è dimostrato.
1. Nella scheda Nomi e percorsi, scegli una tabella, seleziona una voce e fai clic su **Sostituisci ovunque** per cambiarne ogni uso nel grafico.
1. Fai clic su **Applica e rileggi**. Le tabelle e l'elenco delle modifiche mostrano ora cosa contiene il grafico modificato.
1. Fai clic su **Esporta mod DMM...**, dai un nome alla mod e fai clic su **Invia a DMM**, poi attivala in DMM e fai clic su Mount. **Salva cartella mod...** scrive la stessa cartella della mod altrove.
1. Per distribuire più grafici come un'unica mod, esporta ogni grafico con lo stesso nome di mod con Mantieni gli altri grafici già presenti in una mod con questo nome selezionato. Per continuare una mod in seguito, fai clic su **Grafici delle azioni**, scegli **Apri mod di grafici delle azioni...** e seleziona la sua cartella.
1. Filtra i grafici per nome o cartella. Solo il grafico selezionato e le modifiche collegate vengono esportati in una nuova mod. Le mod con file separati rimangono invariate.

Qui si possono modificare solo i campi elencati sopra.

> [!NOTE]
> - Diramazioni, condizioni e altri contenuti degli eventi dei fotogrammi restano come forniti, e le tabelle condivise commonactioninfo non si possono modificare; Movimento e combattimento modifica le finestre di combattimento e i valori delle finestre di diramazione, e aggiunge o rimuove eventi dei fotogrammi e finestre.
> - CDMW avvisa quando una clip, uno spazio di fusione o un sequencer non è negli archivi del gioco, o quando il nome di un socket, di una parte o di un effetto non è nel grafico; un socket o una parte che il personaggio non ha non produce alcun effetto.

- Se una nuova clip è più lunga o più corta, regola i tempi di inizio e fine dell'animazione.
- Le modifiche alle clip (dopo aver modificato ogni grafico che riproduce la clip), la velocità del grafico e le finestre di velocità hanno funzionato nel gioco; è stato inoltre segnalato esternamente che impostare Maschera corpo su FullBody nelle righe di inattività di fist_upper ha funzionato nel gioco.

> [!WARNING]
> Gli altri valori di temporizzazione, modifiche agli eventi, altre maschere e clip inferiori abbinate non sono ancora stati provati nel gioco.

- Famiglia di asset elenca i metadati degli eventi di una clip, il suo LOD di distanza e le copie nelle altre lingue del doppiaggio come Struttura del percorso.
- Una clip di sincronizzazione labiale e la battuta vocale con lo stesso nome e la stessa lingua sono abbinate come Nome della battuta; nessuno dei due file nomina l'altro.
- I dettagli dei suoni Wwise mostrano codec, durata, punti di loop e marcatori.

> [!NOTE]
> La ricerca è di sola lettura e può essere annullata.

I file oltre 32 MiB vengono saltati; la ricerca continua in gruppi limitati senza un limite fisso al totale dei byte letti, fino a 2.000 risultati.

> [!NOTE]
> Controlla i conteggi dei file saltati, illeggibili e non supportati; nessuna corrispondenza non significa che la risorsa sia inutilizzata.

Per cambiare la velocità di riproduzione dei movimenti, usa [Movimento e combattimento](#placement_studio) sotto Creazione.

> [!WARNING]
> Fai clic su Grafici d’azione e scegli Velocità animazione in Movimento e combattimento (sperimentale)..., oppure fai clic destro su un grafico d’azione (.paac), per aprire Movimenti e animazione > Imposta velocità sul set di quel grafico.

Apri in Movimento e combattimento mostra gli eventi di combattimento e le combo del grafico.

> [!WARNING]
> **Modifica** valori delle tabelle di gioco offre anche le velocità di movimento dell'IA e la velocità degli oggetti spinti (sperimentale, non provato in gioco).

#### Ispeziona e applica patch ai byte grezzi (Avanzato)

1. Fai clic destro su qualsiasi file di archivio in Esplora archivi e scegli Ispeziona / applica patch hex (Avanzato)..., oppure fai clic su Ispeziona byte grezzi (Avanzato)... nell'Editor dei grafici delle azioni per andare direttamente all'intestazione dell'animazione selezionata.
1. Esplora prima in sola lettura: usa Vai all'offset (esadecimale predefinito, oppure d: per decimale), Sezione o Trova (byte esadecimali o testo ASCII) per spostarti nel file. Per i file .paac e .paacdesc, CDMW evidenzia le sezioni decodificate e spiega i campi noti delle intestazioni di animazione e nodo.
1. Per modificare i byte, seleziona Abilita modifica dei byte sul posto (Avanzato), scegli Byte esadecimali o un tipo numerico little-endian (u8, i8, u16, i16, u32, i32, f32), inserisci il valore e fai clic su **Applica** patch. Controlla Byte modificati (Diff) e gli eventuali avvisi strutturali, quindi fai clic su **Esporta mod DMM...** o Salva file patchato....

Le modifiche sul posto mantengono la lunghezza originale del file (senza inserire o eliminare byte) e non modificano mai gli archivi originali del gioco.

> [!WARNING]
> Le patch di byte grezzi sono sperimentali, legate alla build esatta del gioco e non sono state provate nel gioco.

#### Modifica valori delle tabelle di gioco

1. In Esplora archivi, seleziona una tabella dati di gioco decodificata (`.staticinfoheader` o `.staticinfobody`) e fai clic su **Modifica tabella...**, oppure fai clic destro su di essa e scegli **Modifica valori delle tabelle di gioco...**.
1. Scegli una tabella supportata e fai clic su **Carica tabella**. Le tabelle di gioco comuni si aprono con etichette curate; seleziona **Tutti i valori sicuri (Sperimentale)** (attivo automaticamente sulle altre tabelle decodificate) per modificare ogni numero a larghezza fissa o interruttore verificato mentre chiavi, conteggi e ID di riferimento restano di sola lettura.
1. Filtra le righe per nome localizzato, nome interno o chiave (usa Mostra altri se necessario), filtra i campi o seleziona **Mostra campi di sola lettura** per contesto. Per i campi grezzi non tipizzati, passa tra Intero senza segno, Intero con segno e Float per visualizzare o inserire numeri leggibili.
1. Seleziona un valore, digita il nuovo valore e fai clic su **Imposta valore**, oppure usa Modifica in blocco (Imposta, Moltiplica o Aggiungi con Min e Max opzionali) e fai clic su **Aggiungi alla mod** per accodare tutte le righe corrispondenti.
1. Assegna un nome alla mod e fai clic su **Scrivi mod DMM…**, attivala in DMM e fai clic su Mount. Usa **Apri mod esistente…** per ricaricare una mod di tabella scritta in precedenza, o **Esporta file sfusi…** per salvare i file modificati in una cartella.

- **Scrivi mod DMM…** incorpora ricette .cdpatch nel manifest della mod così **Conflict Inspector** e **Patch Health** possono unire e ribasare mod compatibili.
- Le probabilità di drop sono in milionesimi: 1.000.000 equivale a sempre.

> [!NOTE]
> Solo i valori a larghezza fissa possono cambiare (niente modifiche al testo o righe aggiunte); le righe presenti solo nel DLC non possono cambiare per compatibilità con DMM e nessuna di queste modifiche è stata testata nel gioco.

Per includere modifiche alle tabelle con un nuovo oggetto, usa **Modifiche alle tabelle di gioco…** nel passaggio Statistiche di Crea nuovo oggetto.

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

- **Usato da / Componenti** collega mesh e aspetti condivisi.
- Fai doppio clic su un risultato o scegli **Mostra file esatti** per aprire i file esatti in Sfoglia archivi.

1. Usa **Mostra file correlati** per le dipendenze.

- Le miniature si caricano mentre sfogli.

- L’anteprima del volto e **Esporta FBX…** includono occhi, sopracciglia e altre parti del volto di quell’aspetto.
- **Mostra file esatti** continua a elencare il solo file della testa per un risultato di tipo volto.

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

#### Trovare i pezzi di un PNG

- Dopo la scansione, apri **Ricerca PNG** da Sfoglia archivi, oppure scegli **Apri in Ricerca PNG** in Ricerca corpi e volti.
- Cerca un nome come *Ross*, un nome interno, un file di aspetto o un ID personaggio; un ID esatto mostra solo quel personaggio.
- **Tipo** limita l'elenco a PNG, creature, cavalcature o al giocatore, e **Con armatura** nasconde gli aspetti senza armatura.

- Selezionando un PNG vengono elencati i pezzi del suo file di aspetto: prima l'armatura di ogni prefabbricato `<Armor>` , con il suo slot (Upperbody, Lowerbody, Cloak, Foot, Hand, Helm), poi corpo, testa e capelli.
- Un PNG con più varianti di aspetto ha un elenco di varianti.
- La prima scansione di una sessione legge ogni file di aspetto e prefabbricato; le aperture successive usano una cache.

- **Mostra l'outfit in Sfoglia archivi** mostra ogni pezzo dell'outfit come set indossato, **Mostra in Sfoglia archivi** mostra il pezzo selezionato, e **Apri nell'Editor di mesh** apre il pezzo selezionato.
- **Usa in Crea nuovo oggetto** parte da un oggetto che usa il pezzo, quando ne è noto uno.
- **Indossato da** elenca ogni aspetto che usa lo stesso modello o prefabbricato.
- **Esporta elenco…** salva l'outfit come CSV o testo.

- Un pezzo il cui prefabbricato o modello non è negli archivi resta in elenco con il motivo.
- Qui CDMW legge soltanto i file; non cambia nulla.

| Obiettivo | Usa | Note |
| --- | --- | --- |
| Trova un modello di personaggio o oggetto | Cerca per radice del file, cartella o nome del gioco; usa il **Nome dell'oggetto** colonna quando disponibile. | La descrizione comando identifica i nomi diretti e le prove di navigazione dedotte senza spendere una seconda colonna della tabella per la confidenza. |
| Indica quale duplicato è attivo | Leggi l' **Stato** colonna. | **Mod attiva** è il payload sostitutivo che attualmente prevale su quello originale; **Originale ombreggiato** o **Mod mascherata** significa che un'altra riga con lo stesso percorso virtuale ha la priorità. |
| Trova texture utilizzate da un modello | Seleziona il modello e fai clic su **Famiglia di asset**. | Risolto significa che l'app ha trovato una voce di archivio; parziale significa che esistono metadati ma alcuni dati di decodifica o di archivio delle texture sono incompleti. |
| rivedere il posizionamento dell'attrezzatura | Apri **Movimento e combattimento**. | Preparare la destinazione e la sostituzione, confrontare il posizionamento e l'animazione, quindi rivedere i file esatti prima dell'esportazione. |
| Trova valori materiali | Cerca `.pac_xml`, `.pam_xml`, `.pamlod_xml`, o `.pami` file associati. | Esamina il file associato e la relativa Famiglia di risorse come contesto di sola lettura. L'Editor di mesh offre esperimenti di **Bagliore**, Traslucenza e shader per le parti supportate con dipendenze dei materiali acquisite. |
| Comprendere un file selezionato | Apri **Dettagli**. | I dettagli includono pacchetto, dimensioni raw/memorizzate, compressione, diagnostica di anteprima, stringhe leggibili e riepiloghi di importazione. |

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
- [Dipinti](#new_item_studio-2)
- [Identità](#new_item_studio-3)
- [Riprendi un pacchetto](#new_item_studio-4)
- [Modello e posizionamento](#new_item_studio-5)
- [Statistiche, vantaggi e prezzi](#new_item_studio-6)
- [Effetti visivi](#new_item_studio-7)
- [Distribuzione](#new_item_studio-8)
- [Uscita](#new_item_studio-9)
- [Risoluzione dei problemi](#new_item_studio-10)
- [Esempi pratici](#new_item_studio-11)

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
1. **Statistiche, vantaggi e prezzi**: confronta i valori grezzi del gioco con il modello di base, scegli vantaggi di gioco, socket e bonus, e controlla riparazioni, regole dell'oggetto e modifiche alle tabelle di gioco in schede accanto a una scheda riepilogativa. Le modifiche avanzate alle statistiche restano sperimentali.
1. **Effetti visivi**: scegli un effetto visivo separatamente dai vantaggi di gioco, posizionalo e valutalo nella scheda Palco. **Applica** il posizionamento dell'effetto preparato prima di pianificare.
1. **Distribuzione**: controlla negozi, ricette di fabbricazione, fonti di ricompense supportate e gruppi di oggetti. I percorsi di distribuzione salvati sono inclusi nel piano finale.
1. **Uscita**: Crea piano è un’operazione di sola lettura. Esporta una cartella mod DMM o un pacchetto oggetto .cdmw.

I punti di aggancio validi del modello vengono preservati.

> [!NOTE]
> Il trasferimento dei pesi dell'armatura richiede un modello compatibile o un corpo donatore verificato; disabilita la fisica del modello e controlla gli avvisi di Crea piano.

- Ogni sezione della mesh è limitata a 65,535 vertici.
- Le tinture dei modelli importati sono disattivate per impostazione predefinita.

> [!NOTE]
> Gli effetti sono anteprime approssimative e non aggiungono danni elementali.

> [!WARNING]
> Creare la mod o avviare il gioco con successo non verifica che l’oggetto sia equipaggiabile, né il suo aspetto, le statistiche o il comportamento in una partita salvata.

<a id="new_item_studio-1"></a>

### Modello

1. Inizia con un modello della stessa famiglia di equipaggiamento.
1. Conserva il suo modello originale per una prima prova, assegna un nome, scegli un negozio supportato e costruisci un pacchetto separato.

- Così controlli identità e distribuzione prima di aggiungere geometria importata, materiali o effetti.

- Indossabile da, sotto l’anteprima di **Modello**, aggiunge Kliff, Damiane o Oongka senza cambiare i personaggi ereditati o la vestibilità del modello.
- Per un Kliff femminile, scegli Kliff.
- Le esportazioni DMM e i pacchetti .cdmw conservano la scelta; cambiare modello di base la reimposta.

> [!NOTE]
> L’equipaggiamento va ancora verificato in gioco.

> [!NOTE]
> I modelli comprendono anche equipaggiamento che nessun personaggio giocabile indossa: equipaggiamento per cavalli, per animali da compagnia, armature per cavalcature e per il drago, parti di nave, parti di carro e parti della macchina da guerra.

- Per questi, Indossabile da mostra chi indossa il modello al posto delle scelte di personaggio: il tipo, le razze di cavalli, gli animali da compagnia, gli scafi o i carri per cui sono fatti i suoi modelli e quanti modelli indossati ha.
- Li mostra soltanto.
- Indossato da, accanto alla categoria, elenca i modelli di un tipo alla volta, con quanti ne ha ogni tipo; Tutto elenca ogni modello.
- I nuovi oggetti creati da questi modelli non sono testati in gioco.

- Per armature e abiti, «Modello e posizionamento» può mostrare un modello installato tramite DMM come riferimento per l’adattamento: sotto l’anteprima, scegli «Sfoglia modelli installati…» in «Riferimento per l’adattamento — solo anteprima».

1. Scegli una modifica installata, una parte dell’equipaggiamento e un modello, poi «**Mostra riferimento per l’adattamento**».
1. Confrontalo accanto al tuo oggetto oppure usa la vista sovrapposta.
1. **Importa** il tuo modello e scegli «**Applica posizionamento**» per modificare l’oggetto.

- Il riferimento installato e le sue texture non vengono mai inclusi nelle esportazioni DMM o nei pacchetti .cdmw.

1. «Rimuovi riferimento» lo rimuove dall’anteprima.

- Riapri la selezione o usa Aggiorna DMM per leggere gli aggiornamenti installati; un riferimento aggiornato va selezionato di nuovo.
- Le mod restano installate separatamente.

> [!NOTE]
> CDMW non legge i profili privati di CC né applica le sue regole di adattamento automatico.

- I nuovi oggetti che conservano le parti originali del gioco possono sfruttare queste regole nel gioco; le parti personalizzate richiedono un adattamento proprio.
- Indossabile da scrive l’idoneità nel nuovo oggetto, indipendentemente da Equip All Armor.
- Un modello senza restrizioni consente già tutti i personaggi.

- Le nuove parti vengono esportate come registrazioni aggiuntive per DMM 4.4.0 o successivo, preservando la tabella condivisa.
- In DMM abilita anche la voce di registrazione degli oggetti insieme all’archivio.

> [!NOTE]
> CDMW non aggiunge regole duplicate per le parti CC/FAF/FAM.

Le tinture dei nuovi modelli richiedono righe dedicate al percorso del modello e associazioni di materiali supportate.

> [!NOTE]
> I controlli di anteprima ed esportazione non dimostrano l’adattamento né la possibilità di equipaggiarli nel gioco.

<a id="new_item_studio-2"></a>

### Dipinti

> [!WARNING]
> **Nuovo dipinto (Sperimentale)...**, accanto a Cerca nella pagina **Modello**, aggiunge le tue immagini come nuovi dipinti.

1. Scegli una cornice (le cornici usate dai dipinti del gioco, elencate per dimensione), un'immagine PNG o JPG e se l'immagine riempie la tela o viene mostrata intera.

- Scrivi un nome e una descrizione; l'inglese è obbligatorio e le altre lingue ricorrono a esso.
- **Aggiungi dipinto** riunisce più dipinti in un'unica costruzione.

- Il centro della finestra mostra il risultato.
- **Vista frontale** disegna la cornice scelta in scala con la tua immagine sulla tela, morbida quanto la texture che la compilazione scrive.
- **Vista 3D** mostra la mesh della cornice presa dal gioco con la tua immagine sulla tela, nell'anteprima 3D di Crea nuovo oggetto; trascina per ruotarla e scorri per lo zoom.
- Nessuna delle due è il gioco stesso.
- **Registro di compilazione**, accanto alla riga di stato, mostra ciò che ha scritto l'ultima compilazione.

- **Costruisci mod** scrive una cartella mod DMM.
- Ogni dipinto riceve il proprio oggetto, gimmick e oggetto abitativo con nuove chiavi ed entra nel gruppo abitativo dei dipinti.
- La mesh della cornice è condivisa e l'immagine diventa una texture propria, quindi nessun dipinto del gioco viene sostituito.
- Per aggiungere altri dipinti in seguito, costruiscili nella stessa cartella; i dipinti già presenti vengono mantenuti.
- Una cartella che contiene un'altra mod viene rifiutata.

- Un nuovo dipinto mantiene il prezzo e la voce di conoscenza di un dipinto del gioco con la stessa cornice e non viene aggiunto a nessun negozio né gruppo di oggetti.
- I dipinti personalizzati non sono stati provati nel gioco: non è stabilito se compaiono nel menu dell'abitazione né come un giocatore ne ottiene uno.

<a id="new_item_studio-3"></a>

### Identità

1. Usa nome e descrizione visibili per ciò che vede il giocatore.

- Gli identificatori tecnici automatici evitano collisioni note; Manuale è un'opzione avanzata.
- Cambiare il nome della cartella mod modifica i metadati del pacchetto, non l'identità dell'oggetto.
- Aggiornare un pacchetto indipendente esistente richiede di conservare esplicitamente l'identità del pacchetto selezionato.

<a id="new_item_studio-4"></a>

### Riprendi un pacchetto

- **Bozze e mod** elenca ogni pacchetto oggetto .cdmw che scrivi qui.

1. Scegli lì **Continua a modificare** per riaprire l'oggetto con le impostazioni con cui è stato scritto.

- Costruisci il piano, poi scegli Aggiorna il pacchetto ripreso nel passaggio **Uscita** per riscriverlo con la stessa identità.

- Un oggetto ripreso mantiene il modello finito del pacchetto, con posizionamento e materiali così come sono stati scritti.
- Per cambiarne posizionamento, trasparenza, superficie o impostazioni dello shader, importa di nuovo il modello sorgente.
- Un'icona personalizzata la cui immagine è stata spostata mantiene l'icona del pacchetto finché non scegli un'altra immagine.

<a id="new_item_studio-5"></a>

### Modello e posizionamento

1. **Importa** il modello con le texture a cui fa riferimento.

- FBX usa l'eseguibile Blender configurato.

1. Controlla ogni parte e variante; le armature richiedono pesi di skinning compatibili e un modello o corpo donatore supportato.

> [!NOTE]
> Una sezione non può superare 65.535 vertici.

> [!WARNING]
> Un'anteprima funzionante da sola non dimostra la compatibilità dell'esportazione.

- «**Componenti**», a sinistra dell’anteprima, sceglie la parte che stai modificando.
- A destra ci sono le impostazioni di quella parte in sezioni: «Modello» (file, origine, pesi, rig e note di importazione), «**Editor di mesh e tessuto**», poi «Posizionamento», «Aspetto», «Tinture» e «Icona», e «**Corpo sotto**» per armature e abiti.
- «**Applica posizionamento**» resta in basso; le opzioni di visualizzazione e il riferimento di adattamento sono sotto l’anteprima.

1. Scegli «**Apri nell'Editor di mesh**» per dividere il modello importato in parti o dipingere il tessuto.
1. Seleziona le facce e scegli «**Crea Parte**», oppure dipingi il tessuto nella pagina «Tessuto».
1. Quando hai finito, scegli «**Termina e torna a Crea nuovo oggetto**».

- CDMW torna indietro, usa la modifica e applica di nuovo il posizionamento se era già stato applicato.
- Se la modifica resta nell’Editor di mesh, scegli «**Usa modifiche dell’Editor di mesh**».
- Nascondere una parte nell’Editor di mesh la nasconde solo lì; elimina le sue facce per escluderla dall’oggetto.

- La pittura del tessuto (sperimentale) permette di scegliere quali zone di un indumento importato oscillano.
- Attiva «**Tessuto / fisica di riferimento**», poi nella pagina «Tessuto» dell’Editor di mesh scegli «**Pennello**» e trascina sulle parti che devono ondeggiare, oppure scegli «**Dipingi tutto il modello**» per un abito o un mantello.
- «Gomma» riporta le aree dipinte alle ossa.
- Con 0 seguono le ossa e con 1 oscillano completamente.
- «**Applica posizionamento**» collega le aree dipinte al tessuto del modello di base, quindi scegli un modello di base con un tessuto che corrisponda all’incirca al tuo indumento.
- L’anteprima non mostra il movimento del tessuto e la pittura del tessuto non è ancora stata verificata nel gioco.

- **Tessuto dipinto** stabilisce che cosa seguono le aree dipinte.
- **Segue il tessuto del modello di base** è l’impostazione predefinita.

> [!WARNING]
> **Riceve guide del tessuto proprie (sperimentale)** rimuove le guide del tessuto del modello di base e ne costruisce di nuove dall’area dipinta, così l’indumento non ha bisogno di un modello di base con un tessuto corrispondente.

- Il nuovo tessuto pende dai punti in cui la pittura incontra le aree non dipinte e dai fissaggi: nella pagina Tessuto dell’Editor di mesh scegli **Pennello di fissaggio** e trascina sui punti che restano attaccati.
- Una pittura su tutto il modello non ha bordi non dipinti, quindi ha bisogno di fissaggi.
- Un pezzo dipinto separato che nulla trattiene, come un bottone, segue il tessuto trattenuto più vicino.

- Un’area dipinta ampia viene sfoltita fino al limite di 1.024 guide del tessuto; se **Applica posizionamento** segnala che non è stato possibile ridurre l’area, dipingi un’area più piccola.
- **Profilo del tessuto** definisce come si muove il nuovo tessuto (rigidità, peso, smorzamento): il profilo del modello di base viene mantenuto, a meno che tu non ne scelga un altro dal catalogo del gioco.
- Le guide del tessuto proprie non vengono mostrate nell’anteprima e non sono verificate nel gioco.

Per un modello con rig, scegli «Pesi» nella sezione «Modello» prima di importare.

> [!NOTE]
> Se «**Mantieni pesi importati**» rifiuta il modello, la sezione «Modello» ne indica il motivo e offre «**Importa di nuovo con «Trasferisci dal modello»**».

**Trasferisci dal modello** sostituisce i suoi pesi con quelli del modello; usalo per un oggetto non pesato sullo scheletro di questo gioco.

> [!NOTE]
> - Se la sua armatura non corrisponde allo scheletro del modello, l'oggetto viene usato così com'è; controlla quindi il posizionamento.
> - **Mantieni pesi importati** conserva i tuoi pesi, ma solo sullo scheletro del modello stesso: scegli **Esporta rig GLB…** nella riga Rig, pesa l'oggetto su quel rig in Blender e non spostare, ruotare o ridimensionare le sue ossa né applicare una posa come posa di riposo.

Un rig diverso viene rifiutato e il messaggio indica l'osso più spostato.

- Per riassegnare i pesi a una creatura, una cavalcatura o qualsiasi altro modello che non sia un oggetto, apri invece il suo PAC da «Esplora archivi» in «Editor di mesh».
- La sua funzione «**Importa sostituzione**» offre le stesse scelte per i pesi e una propria funzione «Esporta rig GLB».

- Armature e vestiti vengono posizionati come sono stati esportati, senza rotazione o scala automatiche, quindi esportali in piedi nel sistema di riferimento del corpo del gioco.
- **Adatta al modello di riferimento** scala, ruota e sposta l'oggetto sul modello; il risultato compare nei valori di posizionamento e **Reimposta rotazione** annulla la rotazione.

1. **Sposta**, **Ruota** e **Scala** selezionano i manipolatori dell'anteprima.

- I campi numerici consentono valori esatti; **Scala uniforme** mantiene le proporzioni modificando un asse.

1. Controlla personaggio di riferimento, dimensioni e aggancio da più angolazioni.
1. Scegli **Applica posizionamento** prima di **Costruisci piano** e ripeti dopo aver modificato modello importato o posizionamento.

- L'aspetto e **Corpo sotto** appartengono al componente scelto in **Componenti**; un componente deselezionato perde anche la sua regola di taglio del corpo.

1. Controlla separatamente materiali, texture, bagliore, trasparenza e icona.

- Le tinture dei modelli importati sono inizialmente disattivate.

> [!NOTE]
> - Trasparenza sfumata e ritagli dipinti richiedono shader diversi; superfici trasparenti sovrapposte e trasmissione non supportata possono apparire diverse nel gioco.
> - Il gioco non mostra il bagliore sulle parti traslucide.

1. Leggi gli avvisi sui materiali del piano.

> [!WARNING]
> Parti sottostanti (sperimentali) mantiene ciò che l'equipaggiamento nasconderebbe sotto di sé: pelle, capelli o strati di abbigliamento come Lowerbody per i pantaloni, che **Trova strati** elenca per la variante.

> [!NOTE]
> Modifica regole di restringimento condivise, quindi crea un output DMM invece di un pacchetto oggetto e prova nel gioco; l'anteprima non lo mostra.

- Aspetto raccoglie in schede **Bagliore**, Traslucenza, Superficie e gli esperimenti sugli shader.
- Finitura e mappe del materiale offre sei preimpostazioni di finitura; **Applica alla parte selezionata** imposta colore della superficie, ruvidità e metallicità della parte scelta come punto di partenza.
- Elenca anche le mappe di texture del modello di base con le miniature.
- **Sostituisci…** sostituisce una mappa solo per l'esportazione DMM e **Ripristina** ripristina l'originale; l'anteprima continua a mostrare la texture originale.

> [!NOTE]
> Le mappe colore accettano un'immagine, le altre mappe richiedono un DDS.

**Costruisci piano** si ferma e ne spiega il motivo per un pacchetto oggetto, un oggetto con varianti, o una sostituzione non più memorizzata su questo PC.

- **Dipingi PBR / maschere in 3D…** apre il modello nell'Editor di mesh, dove scegli 3D PBR Paint.
- **Modifica in Blender…** invia subito il modello a Blender quando è già aperto nell'Editor di mesh, altrimenti lo apre prima lì.

Tinture ha le tinture di prova (solo nella vista).

> [!NOTE]
> Spunta **Mostra in anteprima le tinture di prova sul modello**, scegli uno slot in **Applica a:** e un campione da **Tavolozza:**, che elenca i gruppi di colori delle tinture del gioco oppure, se la cartella del gioco non può essere letta, un insieme selezionato e indicato come tale.

- **Colore personalizzato…** sceglie un colore qualsiasi.
- **Canali maschera** evidenzia le regioni R, G e B e porta l'anteprima alla visualizzazione Maschera di livello.
- **Dipingi la maschera della tintura in 3D…** apre l'Editor di mesh.
- Le tinture di prova non entrano mai nella bozza né in un'esportazione, e nessuna tintura è stata confrontata con i colori della palette nel gioco.

<a id="new_item_studio-6"></a>

### Statistiche, vantaggi e prezzi

1. Confronta i valori grezzi con il modello prima di modificarli.

- Prezzi e dati di potenziamento sono separati dall'aspetto.

> [!WARNING]
> Statistiche avanzate, livelli aggiuntivi e bonus sono sperimentali; un numero accettato dall'editor non dimostra che il gioco lo interpreti come previsto.

> [!NOTE]
> Cinque schede affiancano un riepilogo in tempo reale dei valori grezzi dell'oggetto; non giudica il bilanciamento.

- **Statistiche di combattimento e prezzi**: modifica la scala di potenziamento e i prezzi. Seleziona una colonna di statistica, scegli una **Curva della scala** (Lineare, Morbida, Esponenziale o × Fattore) e scegli **Applica alla colonna di statistica selezionata** per riscriverne i livelli.
- **Vantaggi, socket e bonus**: scegli i vantaggi da elenchi con ricerca, filtrati dai chip **Tutto**, **Gemme statistica** e **Abilità dell'Abisso** chip. Quattro vantaggi sono il limite predefinito; da cinque a otto richiedono la modalità sperimentale. I costi di sblocco dei socket hanno un selettore del materiale, e i bonus intrinseci possono essere scalati sui livelli di potenziamento entro l'intervallo originale.
- **Fabbricazione, riparazioni ed estrazione** e **Regole oggetto e avanzate**: le pagine Impostazioni dell'oggetto qui sotto. Le ricette di potenziamento e di fabbricazione restano in **Distribuzione**.
- **Tabelle di gioco / .cdpatch**: modifica i valori di altre tabelle di gioco, oppure scegli **Allega ricetta .cdpatch…** per aggiungere regole complementari alle tabelle. Entrambi raggiungono solo le cartelle mod DMM. **Costruisci piano** si ferma e ne spiega il motivo per un pacchetto oggetto, una tabella che Crea nuovo oggetto non scrive, una tabella che il gioco non ha, o una ricetta rifiutata o in conflitto.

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

<a id="new_item_studio-7"></a>

### Effetti visivi

1. Sfoglia gli effetti, filtra per categoria o per tempistica e ispeziona l'effetto selezionato nell'anteprima posizionata.
1. Controlla livelli, emettitori e posizionamento degli attacchi, poi applica le modifiche preparate prima di pianificare.

- Gli effetti visivi e i vantaggi di gioco sono separati; scegli i vantaggi in Statistiche, vantaggi e prezzi.

- La scheda Palco cambia solo l'aspetto dell'anteprima e mai ciò che viene esportato.
- **Sfondo** offre Studio, Arena scura, Crepuscolo e Torcia notturna (attenuando di conseguenza la luce ambientale).
- **Illumina l'oggetto con l'effetto** aggiunge fino a quattro luci puntiformi raggruppate da particelle luminose e fulmini su oggetto e pavimento.
- **Movimento** (Statico, Oscillazione lieve, Fendente d'arma, **Orbita** circolare) muove l'oggetto così che particelle non locali e nastri lascino scie nello spazio mondo, e **Mostra pavimento di scena** attiva o nasconde il piano del pavimento.
- Deseleziona un emettitore per silenziarlo, scegli **Isola selezionato** per isolarne uno, o scegli **Mostra tutto** per ripristinarli tutti.

- Il passaggio HDR accumula il bagliore additivo senza clipping per particella ed elabora rifrazione da copia scena, distorsione RG 2D, texture dedicate maschera/base/normali, bordi Fresnel con segno, fumo alpha illuminato, mesh istanziate su GPU, nastri B-spline cubici continui, fasci incrociati, campi vettoriali 3D, tracciati spline a 128 campioni e vettori sub-emettitori padre-figlio.
- Sono stime offline calibrate su disassemblaggio shader e file originali, non prove dal vivo; verifica gli effetti esportati in gioco.

<a id="new_item_studio-8"></a>

### Distribuzione

1. Scegli come il giocatore ottiene l'oggetto: negozio, ricetta, ricompensa o gruppo di oggetti supportato.
1. Controlla quantità, prezzi, ingredienti e dipendenze.

> [!WARNING]
> Le modifiche a ricette e ricompense restano sperimentali.

- Un record valido senza una distribuzione funzionante potrebbe non diventare mai disponibile durante il gioco normale.

<a id="new_item_studio-9"></a>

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

- Dopo aver selezionato «**Aggiungi a una mod esistente**», scegli la cartella della singola mod.
- CDMW memorizza separatamente la cartella principale di output.

1. Controlla gli oggetti e i file inclusi prima di esportare.

- Conferma separatamente la sostituzione di un file ZIP esistente.

- Pacchetto oggetto · .cdmw scrive un pacchetto portabile che conserva l’identità dell’oggetto.

1. Aggiungilo nella pagina Mod di Gestione delle mod e scegli **Invia a DMM**; DMM lo carica nel gioco.

<a id="new_item_studio-10"></a>

### Risoluzione dei problemi

- Sono supportati i dati dei negozi aggiornati nella versione 1.0.0.3663 del gioco.
- I vecchi formati compatti restano leggibili e le esportazioni conservano i nuovi campi dei negozi e delle ricompense.

1. Usa una versione di DMM compatibile con questo aggiornamento del gioco.

- Le mod con nuovi oggetti devono ancora essere provate nel gioco.

- La prima lettura degli archivi dopo che il gioco o una mod li hanno modificati verifica il catalogo degli archivi in cache rispetto ai file indice del gioco.
- Su un'unità lenta può richiedere fino a un minuto; le letture successive riutilizzano il risultato finché gli archivi non cambiano di nuovo.

> [!NOTE]
> Un errore nella struttura ItemInfo può comparire dopo una patch del gioco che modifica i record degli oggetti; le piccole patch non richiedono sempre un aggiornamento di CDMW.

- Cerca aggiornamenti di CDMW e delle mod degli oggetti.
- Copia rapporto di errore include la tabella di origine e i dettagli di lettura.
- Una struttura sconosciuta può anche indicare una mod obsoleta o dati danneggiati.

> [!NOTE]
> Se un'importazione segnala che le posizioni delle articolazioni a riposo non corrispondono al rig del gioco, l'armatura dell'oggetto non è lo scheletro del modello.

1. Scegli **Trasferisci dal modello** in Pesi alla prossima importazione, oppure pesa l'oggetto sul rig ottenuto con **Esporta rig GLB…** e importalo di nuovo.

- Le versioni precedenti alla 0.11.0-alpha.25 ignoravano l'armatura, quindi un oggetto importato allora può essere rifiutato ora.

- Se **Costruisci piano** segnala modifiche non applicate, torna al passaggio del modello o dell'effetto e applicale.
- Per texture mancanti, controlla le dipendenze di importazione.
- Per output non disponibili, leggi i requisiti del gestore scelto.

> [!NOTE]
> Distingui modello originale, file di lavoro, pacchetto esportato e ricevuta d'installazione, affinché il recupero non dipenda dalla sessione di anteprima.

<a id="new_item_studio-11"></a>

### Esempi pratici

**Primo test: una copia rinominata di una spada del gioco**

1. In **Modello**, cerca la spada e selezionala.
1. In **Identità**, mantieni gli ID assegnati e inserisci un nome e una descrizione in inglese.
1. In Modello e posizionamento, mantieni il modello originale del modello di base per questo primo test.
1. In **Distribuzione**, scegli un negozio supportato e imposta un prezzo.
1. In **Uscita**, scegli **Costruisci piano** e leggi gli avvisi. Poi esporta una cartella mod DMM, oppure scegli **Invia a DMM**.
1. In DMM, attiva la mod e la sua voce di registrazione degli oggetti, poi monta. Compra la spada in quel negozio nel gioco.

Quando funziona, crea un nuovo pacchetto con il tuo modello, così un problema successivo sarà nel modello e non nella configurazione dell'oggetto.

**La tua spada o il tuo scudo da Blender**

1. In Blender, esporta il modello come GLB con le sue texture. Anche FBX funziona, ma richiede Blender scelto nel passaggio del modello. Mantieni ogni sezione della mesh sotto i 65.535 vertici.
1. In **Modello**, scegli un oggetto del gioco dello stesso tipo di arma.
1. In Modello e posizionamento, importa il tuo file. Le armi vengono adattate all'impugnatura e all'estremità pesante del modello di base.
1. Usa **Rotazione rapida**, **Sposta**, **Ruota** e **Scala**, o i valori di posizionamento, finché l'arma non appare corretta rispetto al riferimento del personaggio da più angolazioni.
1. Scegli **Applica posizionamento**, poi controlla Aspetto e l'icona.
1. Scegli un negozio in **Distribuzione**, poi **Costruisci piano**, ed esporta come nel primo esempio.

**Armatura o abiti da Blender**

1. In **Modello**, scegli un oggetto del gioco per lo stesso slot del corpo. Per un indumento che deve ondeggiare, scegline uno con un tessuto simile al tuo.
1. In Modello e posizionamento, scegli **Esporta rig GLB…** nella riga Rig. Salva la mesh del modello di base sul rig della variante corrente.
1. In Blender, importa quel GLB. Modella l'indumento in piedi e dritto su quel corpo e assegnane i pesi a quell'armatura. Non spostare, ruotare o scalare le ossa e non applicare una posa come posa di riposo.
1. Esporta l'indumento da Blender come GLB, con l'armatura.
1. In Pesi, scegli **Mantieni pesi importati**, poi importa il tuo file. Se viene rifiutato, il messaggio indica l'osso più distante. Correggilo in Blender, oppure scegli **Importa di nuovo con «Trasferisci dal modello»**.
1. In **Corpo sotto**, mantieni gli strati del corpo o degli abiti che l'indumento non deve più tagliare. Serve una cartella mod DMM.
1. Scegli **Applica posizionamento**, poi **Costruisci piano**, ed esporta una cartella mod DMM. Provala nel gioco con ogni personaggio che può indossare l'indumento.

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
- [Guide del tessuto, fissaggi e forme di collisione (sperimentale)](#mesh_editor-7)
- [Strumenti per capelli (sperimentali)](#mesh_editor-8)
- [Tatuaggi (sperimentale)](#mesh_editor-9)
- [Rig & pesi](#mesh_editor-10)
- [Modellazione e adattamento](#mesh_editor-11)
- [Termina la modifica della mesh](#mesh_editor-12)
- [Più mesh contemporaneamente](#mesh_editor-13)
- [Modificare le texture](#mesh_editor-14)
- [3D PBR Paint (sperimentale)](#mesh_editor-15)
- [Colori del materiale](#mesh_editor-16)
- [Bozze salvate e mod costruite](#mesh_editor-17)
- [Esporta file mesh](#mesh_editor-18)
- [Esporta PAC come…](#mesh_editor-19)
- [Costruisci mod](#mesh_editor-20)
- [Scorciatoie da tastiera](#mesh_editor-21)
- [Andata e ritorno con Blender](#mesh_editor-22)
- [Esempi pratici](#mesh_editor-23)

</details>

<a id="mesh_editor"></a>

**Editor di mesh** apre l'archivio supportato o le mesh locali nell'editor Rust/D3D12 integrato.

> [!NOTE]
> Un helper mancante o incompatibile blocca la modifica e offre Riprova.

1. Apri in Mesh Editor modifica una parte con le altre come riferimenti.

- Cambia parte modificabile chiede di risolvere le modifiche non salvate prima di cambiare file.

<a id="mesh_editor-1"></a>

### Apri e modifica una mesh

- Scegli Apri nell'Editor Mesh per un file PAC, PAM o PAMLOD supportato nel Browser Archivi, oppure fai clic su **Apri mesh locale...** (o premi `Ctrl+Shift+P`) per aprire un file PAC, PAM o PAMLOD sciolto o non originale direttamente dal disco senza impacchettarlo in un archivio o caricare gli archivi del gioco.
- Puoi anche trascinare i file supportati nell'Editor Mesh (inclusa la vista 3D): `.pac`, `.pam`, `.pamlod`, cartelle mod, pacchetti modificabili round-trip o `.glb`/`.gltf`/`.fbx`/`.obj`/`.dae` sostituzioni, `.paa` clip di posa o texture immagine/DDS (aperte in Texture > **Modifica**).
- Per una mesh locale, CDMW carica i file secondari dei materiali vicini, `.dds` texture e `.pab` scheletri dalla cartella del file e usa gli archivi di gioco caricati per i riferimenti originali rimanenti. Un file singolo senza percorso relativo del gioco può essere esportato in GLB/FBX/OBJ o salvato con **Esporta PAC come…** (che rifiuta di sovrascrivere il file sorgente), mentre **Costruisci mod** richiede un percorso di cartella relativo al gioco.
- La barra superiore contiene i menu Seleziona, Mesh, UV, **Visualizza**, Blender e **Uscita**. Ogni sezione di un menu è una scheda e i suoi comandi sono pulsanti con icone. Fai clic fuori da un menu o premi Esc per chiuderlo, oppure fai clic sulla puntina per tenerlo aperto. L'elenco delle parti è sempre visibile a destra, con le schede Materiale, Vertice, Livelli, Cronologia e Dipingi sotto di esso.
- Usa selezione, trasformazioni, pennelli, topologia, pulizia, normali, UV, livelli e Modellazione e adattamento dove abilitati. Ogni controllo disabilitato spiega il proprio limite.
- **Exact Game Asset** conserva i record di origine protetti. **Free Edit** consente modifiche alla geometria supportata per un nuovo output convalidato.
- I Livelli di geometria funzionano anche in Esatto per i file PAC: Selezione Copia e Incolla nuovo livello; al termine ogni copia viene scritta nella Parte del gioco da cui proviene, solo al massimo livello di dettaglio. Una copia deve restare entro i limiti di quella Parte; PAM, PAMLOD e Archive Refit richiedono **Modifica libera** per la nuova geometria.
- **Uscita**, accanto a **Termina la modifica della mesh**, mostra il percorso seguito al termine. Aprila per passare tra Exact e **Free Edit**, scegliere una cartella del pacchetto **Free Edit** o aprire un pacchetto in CDMW.
- Le modifiche e le operazioni Annulla/Ripeti rimangono in una sessione isolata finché **Finish Edit Mesh** non convalida e pubblica il risultato. Eseguire nuovamente la convalida prima di esportare la revisione modificata.

1. Usa **Orbit** per navigare senza modificare: trascina con il pulsante destro per orbitare, con quello centrale per spostare la vista e usa la rotella per lo zoom.

- **Fit** inquadra tutta la mesh; **Frame Selected** inquadra la selezione.
- **Solid (Textured)** richiede materiali risolti.
- Anche **Base Color** li richiede e mostra la texture del colore base di ogni materiale senza illuminazione né riflessi, così i modelli scuri o molto riflettenti si leggono meglio.
- **Solid + Wire**, **X-Ray**, **Normals**, **Bounds** e **Ossa** offrono viste di ispezione.

- **Pavimento** mostra il suolo e l’ombra che vi cade.
- **Griglia del pavimento** mostra la griglia e gli assi X in rosso e Z in blu.
- **Ombre** e **Occlusione ambientale** sono attivi all’inizio nelle viste con texture e in quella da esterno del gioco.
- Icone e miniature omettono il suolo.
- Le icone mantengono le ombre proprie su sfondo trasparente.

- **Studio (luci fisse)** è la scelta predefinita di **Preimpostazione luce**.
- Le luci restano ferme quando ruoti la vista e sono tarate sulle icone degli oggetti del gioco.
- L’anteprima ha illuminazione e post-elaborazione proprie.

1. Con Studio (luci fisse), la barra e il menu a comparsa Ombreggiatura vista in alto a destra nella vista 3D (e il pannello **Visualizza** nell'Editor di mesh) offrono sei ambienti di illuminazione integrati (Studio, Luce diurna di Pywel, Tramonto di Pywel, Foresta nuvolosa, Notte al chiaro di luna e Interno a torce), il caricamento opzionale di HDRI .hdr personalizzati e i cursori Rotazione della luce, Esposizione, Opacità mondo, Sfocatura e Bagnato.

- Cambiano solo l'aspetto della vista 3D, non la mesh né i suoi file; **Ripristina** li riporta ai valori iniziali.

- Modalità di vista, colore di sfondo, illuminazione e suolo sono condivisi tra l’Editor di mesh e le anteprime 3D.
- Crea nuovo oggetto può usare la propria **Modalità scura** o **Usa le impostazioni globali**.

1. Disattiva **Carica automaticamente le texture dopo la geometria** per partire dalla sola geometria.

- Quando sono dichiarati dalla risorsa, le anteprime della testa caricano occhi e denti insieme al viso e ne applicano la forma definita.
- Le texture di iride e pupilla mantengono i propri colori.

- I modelli molto grandi con molti materiali compongono i materiali solo finché rientrano nel limite di texture di 768 MiB.
- Le parti rimanenti mostrano le texture di gioco semplici e la riga di stato indica quante parti usano materiali semplificati.

- **Apri set in Mesh Editor** modifica insieme le parti.
- **Visualizza** regola la visibilità.
- **Includi** decide l’output.
- La compilazione scrive PAC distinti per i file modificati e inclusi.
- Nell'elenco delle parti ogni file .pac ha una propria riga a sfondo pieno, con le sue parti sotto.
- Fai clic sul nome del file per selezionare tutte le sue parti.
- Tutti i comandi del menu Mesh e Sviluppo UV automatico funzionano in un set finché la selezione resta in un solo file .pac.
- Se una parte modificata deve essere ricostruita, usa la mesh modificata a ogni livello di dettaglio.
- I rig incompatibili e gli output vuoti vengono rifiutati.
- Prima di aprire un set troppo grande, CDMW elenca i riferimenti a dettaglio ridotto e spiega il motivo.
- Salva una bozza del set per riprenderla.

1. L’output del set non è ancora stato provato nel gioco.

- Le anteprime con texture usano le regole dei materiali del gioco per tinture, colori e simboli dei livelli, usura, occhi, pelle, capelli e vegetazione.
- L’apertura da Ricerca oggetto usa le varianti dell’oggetto.
- Le anteprime in cache delle versioni precedenti sono ricostruite alla prima apertura.

<a id="mesh_editor-2"></a>

### Parti

- **Parti** offre gli stessi comandi del menu contestuale del [Pannello Scena](#archive_browser)anche sulle parti nascoste.
- Per deselezionare, fai clic sullo spazio vuoto o premi Esc quando non c’è altro da chiudere o annullare.

- **Colori per parte** e **Colori per isola** si trovano nel menu ⋯ sopra l'elenco delle parti e in **Visualizza** > Visualizzazione.
- Funzionano anche al di fuori di Modellazione e adattamento.
- I campioni di colore identificano parti e isole; disattiva l’opzione di colore attiva per tornare alla vista normale.

- **Colori per isola** si applica nella vista di modifica e lascia invariati selezione, modifiche di adattamento in sospeso, texture ed esportazioni.
- La nuova geometria locale resta grigia finché i dati delle isole non vengono aggiornati.

- **Apri Parti al passaggio del mouse** si trova nello stesso menu ⋯ ed è disattivato per impostazione predefinita.
- Attivalo per aprire un ispettore compresso passando su una superficie visibile; le preferenze salvate vengono mantenute.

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

1. Usa Importa sostituzione... per un'intera mesh d'archivio o per parti selezionate.

- Mappa ogni parte importata, quindi scegli **Mantieni materiali originali**, Materiali esistenti del gioco o **Materiali e texture importati**.

> [!NOTE]
> Con Materiali esistenti del gioco, CDMW trapianta blocchi di materiali .pac_xml nativi e riferimenti a texture di gioco da un altro elemento del gioco nel file associato di sostituzione senza duplicare i file DDS dell'archivio.

- Quando importi un GLB esportato da CDMW o **Blender Bridge**, CDMW legge automaticamente la provenienza del materiale di gioco incorporata e seleziona in modo predefinito Materiali esistenti del gioco per importazioni kitbash o armature a strati.

1. Usa Seleziona materiale esistente... (o per parte Seleziona materiale... o **Ripristina**) per scegliere qualsiasi shader donatore dagli archivi caricati e verificare il relativo badge di tintura Ver2.

- Ogni parte di destinazione del gioco supporta un solo wrapper shader: se più parti importate con shader donatori diversi puntano alla stessa parte di destinazione, separale su parti diverse o scegli un materiale condiviso.
- L'aspetto degli strati e il comportamento della tintura in gioco dipendono dall'elemento e dallo slot di destinazione; verifica in gioco i kitbash esportati.

Se un'importazione include texture di anteprima precalcolate di Blender da un'armatura Ver2 a strati e scegli **Materiali e texture importati**, CDMW avvisa che i pixel precalcolati sovrascrivono gli shader a strati e le maschere di tintura del gioco con texture albedo piatte.

- Con «**Materiali e texture importati**», la superficie importata usa le mappe o i valori di rugosità e metallico del modello quando il suo MTL o glTF li contiene, altrimenti la superficie media della parte del gioco che sostituisce, quindi non riflette più come uno specchio.
- «Rugosità» e «Metallico» partono da quella superficie; spostandone uno si imposta invece un unico valore per tutta l'importazione, che sostituisce le mappe del modello.
- Funzionano con i materiali di equipaggiamento Ver2 usati dalle armature e con i materiali standard usati dalla maggior parte delle creature; passa il cursore sopra per vedere perché non sono disponibili su altri oggetti.

- I materiali PBR semplici mantengono i dettagli di rugosità e metallicità sulle parti Standard e Ver2 compatibili.
- Deseleziona questa opzione per conservare gli shader originali.

- Le parti ausiliarie, come la parte interna di un elmo denominata `_inside` mantengono il materiale del gioco.
- Se la mappatura segnala una di queste parti, associa l’importazione a una parte principale o conserva i materiali originali.

- «**Importa sostituzione**» legge OBJ, DAE, glTF, GLB e FBX.
- FBX viene convertito con il Blender scelto per «Crea nuovo oggetto»; il primo FBX richiede blender.exe.

Un modello con rig mostra una scelta per «Pesi» prima di «**Applica sostituzione**»:

- **Mantieni i pesi importati** usa i pesi del modello stesso. Il suo rig deve essere lo scheletro di gioco di questo modello: scegli «Esporta rig GLB...» in «**Parti**», assegna i pesi del tuo modello a quel rig in Blender e non spostare, ruotare o ridimensionare le ossa.
- **Riduci a sei influenze** mantiene le sei ossa con i pesi maggiori per ogni vertice e riequilibra i pesi. Un vertice di gioco può averne sei.
- **Sposta sulle ossa genitore** mantiene i pesi del modello, ma sposta il peso di un osso che il modello originale non usa sul suo osso genitore più vicino che invece usa. Quei vertici seguono quindi rigidamente quell'osso genitore. Usalo per un modello unito da due parti del gioco, come due acconciature.
- **Aggiungi ossa al modello (sperimentale)** mantiene esattamente i pesi e aggiunge le ossa di gioco usate dal modello all'elenco delle ossa di questo modello. Un modello con ossa aggiunte non è ancora stato provato nel gioco, quindi provalo prima di condividere la mod.
- **Trasferimento da originale** sostituisce i pesi del modello con quelli del modello originale sulla superficie più vicina. Funziona con qualsiasi rig, anche senza.

- Passa il puntatore su un'opzione non disponibile per scoprirne il motivo, ad esempio l'osso più lontano dallo scheletro di gioco.
- Le parti senza pesi usano sempre i pesi della parte originale.
- Dopo «**Applica**», «**Pesi dell'ultima importazione**» elenca le operazioni eseguite.

- I pesi trasferiti seguono la superficie più vicina, quindi le parti rigide come le corna possono piegarsi insieme a ciò che toccano.
- Controllale in «**Rig & pesi**» e fissale all'osso giusto da lì.

- I modelli mantengono dimensioni e posizione decodificate.
- **Fit to Original** è facoltativo; **Reset Placement** ripristina il posizionamento importato.
- **Mod** controlla le parti esportate, indipendentemente dalla loro visibilità.

> [!WARNING]
> - Le mesh dall’aspetto neutro mostrano un avviso Sperimentale; le importazioni e l’inclusione nella mod sono disponibili senza un pulsante aggiuntivo di attivazione.
> - Posizione, scala o animazione potrebbero essere errate nel gioco.

Le importazioni mantengono il posizionamento; l’esportazione inverte la trasformazione della visualizzazione neutra usando i pesi di skinning trasferiti.

> [!NOTE]
> Geometria non valida e dipendenze mancanti continuano a bloccare l’output.

- **Anteprima di uscita** mostra il risultato preparato.
- **Termina**, convalida e usa **Costruisci mod** per includere i file associati necessari.
- Le bozze conservano geometria, parti incluse, materiali e posizionamento.

La sostituzione supporta un file PAC, PAM o PAMLOD compatibile alla volta.

> [!NOTE]
> Rimuovi prima i collegamenti di Modellazione e adattamento attivi; strutture non supportate o dipendenze mancanti impediscono **Applica**.

<a id="mesh_editor-4"></a>

<details>
<summary><strong>Esperimenti sui materiali</strong></summary>

1. Scegli le parti nell'elenco delle parti, poi apri la scheda Materiale sotto di esso ed espandi **Bagliore**, Traslucenza o **Esperimenti sugli shader**.

- **Isole della mesh** è un elenco separato accanto a **Parti**.
- Le scelte supportate dipendono dallo shader di origine acquisito e dalle dipendenze dei materiali.

> **ℹ️ Informazioni**
>
> Il gioco non mostra il bagliore sulle parti traslucide.

1. **Applica** prepara la modifica; Ripristina e Annulla/Ripeti recuperano le impostazioni precedenti.

- **Termina**, convalida e usa **Costruisci mod** per includere i file associati dei materiali.

- Le parti che condividono un contenitore di materiale richiedono impostazioni corrispondenti.
- Ripristina le modifiche incompatibili prima di scegliere un altro esperimento.
- Le anteprime approssimano gli shader del gioco; rifrazione, illuminazione e animazione possono differire nel gioco.

- Nel **Esperimenti sugli shader**i cursori partono dai valori originali e mostrano le modifiche mentre li trascini.
- **Ripristina** un campo, scegli un preset integrato o salvato, oppure usa **Indice** per scegliere la variante del materiale.
- Usa **Copia righe** per i valori sorgente e **Mostra materiale originale** per confrontare.
- **Sostituisci...** accetta DDS o converte PNG, TGA, JPG o BMP in DDS.
- Ricarica la texture sostitutiva quando viene salvata di nuovo.

- Per passare al velo a rete o al vetro a strati, usa **Riscrivi con il set di parametri proprio di questo shader**.
- I livelli Ver2 vengono precalcolati per primi.
- **Sostituisci il materiale per intero (forza)** può riscrivere altri materiali dell’equipaggiamento conservando le texture scelte.
- Le tinture e i colori dei livelli vanno persi.
- Queste conversioni non sono ancora state provate nel gioco.

- Sul velo da sposa, usa **Scala dello spessore del filo**, **Intensità del pizzo** e la ripetizione, lo spostamento e la rotazione del pizzo.
- **Dimensione schermo del gioco** regola la distanza della trama di rete nell’anteprima.
- Le modifiche del pizzo non sono ancora state provate nel gioco.

1. Usa **Nascondi l'evidenziazione della selezione** (Maiusc+H) per valutare il materiale senza il colore della selezione.

</details>

<a id="mesh_editor-5"></a>

<details>
<summary><strong>Parametri dei vertici</strong></summary>

1. Apri la scheda Vertice sotto l'elenco delle parti e seleziona vertici, bordi, facce o parti.
1. Esamina **Posizione**, **Coordinate UV**, **Normali** e **Pesi di skinning**, inserisci le modifiche supportate, quindi scegli **Applica** per registrarle come un unico passaggio di Annulla.

- Scarta cancella gli input in sospeso.

> **ℹ️ Informazioni**
>
> - La modifica dipende dal formato, dal LOD, dalla corrispondenza con la sorgente e dal supporto in uscita.
> - I canali non supportati restano di sola lettura; un'operazione in blocco rifiutata non modifica alcun vertice.
> - UV1 e i colori dei vertici non sono modificabili.
> - La modifica dei pesi di skinning richiede una struttura PAC LOD0 supportata in modalità «Esatto» e una palette delle ossa risolta; modifica in «**Rig & pesi**» i pesi delle parti aggiunte tramite «**Importa sostituzione**».

</details>

<a id="mesh_editor-6"></a>

<details>
<summary><strong>Profili tessuto creati</strong></summary>

**Anteprima**

1. Scegli lo strumento Tessuto, apri «**Profilo fisico**» e scegli una variante acquisita.

> **ℹ️ Informazioni**
>
> Usa profilo nell'anteprima carica i valori iniziali supportati; i cursori di anteprima non modificano la mod.

**Modifica**

1. In Modifica profilo per la mod, scegli il gruppo di assegnazione condiviso e il profilo originale, poi seleziona i valori grezzi da sovrascrivere.

- Applica modifica profilo e Ripristina assegnazione profilo supportano Annulla/Ripeti.

> **ℹ️ Informazioni**
>
> **Termina** e **Costruisci mod** includono il profilo clonato, il catalogo e l'assegnazione nel file associato; l'esportazione di un singolo PAC non può contenere questi file associati.

> **ℹ️ Informazioni**
>
> La variante attiva nel gioco non viene dedotta.

> **⚠️ Avviso**
>
> Le modifiche ai profili non creano guide del tessuto o collegamenti alle ossa e il movimento in anteprima non dimostra il comportamento nel gioco.

</details>

<a id="mesh_editor-7"></a>

<details>
<summary><strong>Guide del tessuto, fissaggi e forme di collisione (sperimentale)</strong></summary>

Questi strumenti funzionano su un PAC originale del gioco.

> **⚠️ Avviso**
>
> - Si trovano nello strumento Tessuto, sotto «**Funzionalità sperimentali**».
> - Nessuno di essi è stato verificato nel gioco, e il movimento in anteprima non dimostra il comportamento nel gioco.

- **Creare guide per tessuti** costruisce una nuova mesh guida per le parti di tessuto incluse a partire dal LOD sorgente che scegli, fino a 1.024 guide.
- Le guide hanno bisogno di qualcosa che le trattenga.

1. Seleziona **Fissa le guide a Y o al di sopra**, oppure dipingi dei fissaggi: in **Fissaggi del tessuto** scegli **Pennello di fissaggio** e trascina sui punti in cui il tessuto è attaccato.

- **Pennello di sblocco** rimuove i fissaggi e **Fissa selezione** fissa i vertici selezionati.
- Poi seleziona Usa i fissaggi dipinti e scegli **Creare/aggiornare guide**.
- Le guide fissate seguono le ossa e il resto oscilla a partire da esse.

> **ℹ️ Informazioni**
>
> Ogni pezzo separato ha bisogno di un fissaggio o di un vertice sopra l’altezza.

- Dopo aver modificato i fissaggi, scegli di nuovo **Creare/aggiornare guide** per usarli; il pannello te lo ricorda.
- Un triangolo che collassa quando si salda una cucitura, o che è troppo sottile da salvare, viene escluso dalle guide; il pannello indica quanti ne sono stati saltati su ogni parte e il modello stesso resta invariato.
- Le guide create così non sono verificate nel gioco.

- Forme di collisione elenca le forme con cui il tessuto entra in collisione.

1. Scegli una forma e inserisci nuove dimensioni o una nuova posizione, scegli **Copia forma** per aggiungerne un’altra sullo stesso osso, oppure scegli **Rimuovi forma**.

- **Scala tutte le dimensioni** ridimensiona tutte le forme in una volta.

1. **Applica modifiche alle forme** prepara la modifica e l’anteprima del tessuto la usa; Annulla/Ripeti e **Ripristina le forme sorgente** riportano l’originale.

- **Termina**, convalida, poi usa **Costruisci mod** per includere il file modificato.

- Le forme proprie di un modello sono memorizzate nel suo PAC e modificano solo quel modello.
- Le forme di corpo e testa, caricate in **Sorgenti di collisione**, si trovano in un file usato da tutti i modelli su quel corpo: **Costruisci mod** include il file modificato, che le cambia per tutti ed entra in conflitto con le altre mod che lo includono.

> **ℹ️ Informazioni**
>
> Limiti: una nuova forma può essere solo la copia di una esistente e il suo tipo non può cambiare.

- Le forme mesh possono essere spostate, copiate o rimosse, ma non ridimensionate.
- Ogni set mantiene almeno una forma, e un set di corpo o testa con forme della testa ne mantiene almeno una.

> **ℹ️ Informazioni**
>
> Un set di corpo o testa che contiene una scatola o una forma mesh non può essere caricato, e i file del corpo con una struttura che CDMW non legge vengono rifiutati.

</details>

<a id="mesh_editor-8"></a>

<details>
<summary><strong>Strumenti per capelli (sperimentali)</strong></summary>

> **⚠️ Avviso**
>
> Strumenti per capelli è sperimentale per Kliff, Damiane e Oongka.

**Crea** parte da un cuoio capelluto vuoto per l'adattamento; **Modifica** carica un'acconciatura esistente.

> **⚠️ Avviso**
>
> Capelli, tabelle additive, icone personalizzate e movimento non sono stati testati in gioco e potrebbero non funzionare correttamente.

- **Modifica** elenca tutte le acconciature della tabella di gioco del personaggio.
- Una contrassegnata con "not offered by the barber" è presente nel gioco ma non viene proposta dal barbiere; una mod creata a partire da essa viene proposta, con un'icona presa in prestito.

> **ℹ️ Informazioni**
>
> - Un'acconciatura composta da più mesh è indicata come non disponibile, mentre una la cui mesh non è inclusa nel gioco viene omessa.
> - Se la tabella non può essere letta, la finestra di configurazione indica il file e l'acconciatura che causa il problema.

Ricarica le scelte interroga di nuovo il catalogo degli archivi.

- In **Crea**, attiva Scegli materiale e texture donatori... per selezionare quale donatore fornisce materiale, texture e strisce di ciocche, e Mantieni calotta cuoio capelluto donatore per mantenere come livello rigido la base del cuoio capelluto adattata del donatore.

1. Usa «**Disegna** capelli» per aggiungere ciocche a mano.

- Per usare una mesh creata in un altro programma, apri «Configurazione» e seleziona «Importa mesh capelli personalizzata…» per i file GLB, FBX o OBJ.

- «**Disegna** capelli» funziona sia in **Crea** sia in **Modifica** acconciatura e offre **A mano libera**, **Dritto**, **Arco** e **Cerchio**.

1. Usa **Levigatura del tratto**, **Piega**, **Seguire il cuoio capelluto**, **Portata di spostamento**, Sezione di destinazione e Scheda ciocca per controllare forma e striscia UV; Ctrl disegna temporaneamente staccandosi dal cuoio capelluto mantenendo attiva la collisione.

- In Aspetto, **Applica colore dei capelli** aggiorna sia l'anteprima sia le texture DDS esportate, mentre Scheda ciocca selezionata cambia la striscia UV delle ciocche disegnate selezionate.

- Dopo **Preparare sezioni di capelli esistenti**l’anteprima del movimento si avvia anche se alcune sezioni sono senza guide.
- Queste seguono la testa.
- Imposta la loro radice per farle oscillare.

Una parte di materiale PAC contiene al massimo 65.535 vertici, e il pannello Strumenti per capelli mostra quanti ne usa la parte.

> **ℹ️ Informazioni**
>
> I capelli densi usano meno sezioni di card per ciocca vicino al limite, le ciocche disegnate corte usano meno punti guida e i capelli che non entrano vengono rifiutati con il motivo.

- Importa mesh capelli personalizzata… converte l'acconciatura solo quando applichi l'importazione, in un unico passo di Annulla; annullare lascia gli Strumenti per capelli com'erano.
- I capelli convertiti mantengono Colore dei capelli e la modifica delle texture nel pannello Strumenti per capelli, e Pezzi di riferimento mostra o nasconde il busto del personaggio mentre adatti i capelli importati alla testa.

> **ℹ️ Informazioni**
>
> I capelli disegnati, generati e importati vengono esportati come capelli statici, perché CDMW non crea guide di tessuto per i capelli nuovi.

I capelli originali del donatore mantengono la sua fisica, a meno che tu non li dipinga come Statico.

- Applica DDS modificato… accetta un file PNG, JPG, WEBP, BMP o DDS e lo converte nella dimensione, nel formato e nel numero di mip della texture originale.
- **Applica colore dei capelli** ricolora la texture; nel gioco le tinte del barbiere vengono applicate sopra.

- Dopo **Termina la modifica della mesh**, **Costruisci mod** offre Add New Barber Hairstyle (DMM Additive), Replace Existing Hairstyle (DMM Loose **Mod**) e Add New Barber Hairstyle (Full Tables Archive).
- Puoi anche personalizzare il prefisso dell'asset, scegliere un'icona da barbiere PNG, JPG, WEBP, BMP o DDS e attivare Invia direttamente alla cartella mod di DMM.

- DMM mostra un mod Add New Barber Hairstyle (DMM Additive) come due voci, l'acconciatura e le sue registrazioni degli oggetti; attivale entrambe in DMM 4.4.0 o successivo.
- Due mod che aggiungono un'acconciatura allo stesso personaggio possono usare lo stesso slot del barbiere.
- Come il gioco gestisce questo caso non è ancora verificato, perciò **Costruisci mod** avvisa quando ne trova uno.

> **ℹ️ Informazioni**
>
> Un'acconciatura che Add New Barber Hairstyle non può copiare, ad esempio aggiunta da un altro mod DMM o senza file di fisica dei capelli, viene segnalata nel pannello Strumenti per capelli all'apertura.

Replace Existing Hairstyle può comunque esportarla.

</details>

<a id="mesh_editor-9"></a>

<details>
<summary><strong>Tatuaggi (sperimentale)</strong></summary>

Tatuaggi posiziona le tue immagini sulla pelle di Kliff, Damiane o Oongka.

> **⚠️ Avviso**
>
> Scegli Tatuaggi (sperimentale) in alto nell'Editor di mesh e seleziona un corpo o un volto.

Lo strumento si apre nella scheda Tatuaggi, sotto l'elenco delle parti.

> **⚠️ Avviso**
>
> Le mod di tatuaggi non sono state provate in gioco.

1. Scegli Aggiungi disegno... e seleziona un PNG o DDS. L'ideale è uno sfondo trasparente. Per un disegno su carta bianca, attiva Il bianco è trasparente.
1. Scegli Posiziona sul corpo e fai clic sulla pelle. Trascina sposta il tatuaggio, Ctrl+Trascina lo ridimensiona e Maiusc+Trascina lo ruota.
1. Specchia lo ripete sull'altro braccio o sull'altra gamba. Avvolgi intorno all'arto lo dispone tutto intorno come una manica e **Adatta** a un giro completo fa incontrare le due estremità.
1. Scegli Crea mod di tatuaggi... e il tatuaggio del gioco che il tuo disegno sostituisce. Attiva la mod nel tuo gestore di mod, poi scegli quel tatuaggio dal barbiere.

- Il gioco tiene collo, busto, mani e piedi in un'unica texture di tatuaggio condivisa.
- CDMW disegna il tuo motivo in ogni area che tocca, così prosegue oltre le giunture.
- Mani e collo hanno meno pixel, quindi le linee sottili appaiono più morbide.

- Colore, intensità, posizione e dimensione si regolano dal barbiere.
- Chiunque indossi il tatuaggio sostituito avrà il tuo disegno, e alcuni tatuaggi sono condivisi da uomini e donne.
- CDMW conserva i tatuaggi di ogni corpo per la prossima apertura; Salva progetto di tatuaggi... li conserva in un file tuo.

Mentre Tatuaggi è attivo, il corpo è mostrato nello stesso verso che ha nel gioco, quindi le scritte si leggono come si leggeranno lì.

> **⚠️ Avviso**
>
> Un’app IA (sperimentale) può disegnare un motivo per te o usare una foto, una scansione o un tatuaggio finito; vedi [Connessioni IA (MCP)](#ai_connections).

</details>

<a id="mesh_editor-10"></a>

<details>
<summary><strong>Rig &amp; pesi</strong></summary>

1. Scegli lo strumento «**Rig & pesi**» per esaminare e correggere i pesi di skinning su un PAC in modalità «Esatto» o sulle parti aggiunte tramite «**Importa sostituzione**».

- Serve lo scheletro del modello, che «Esplora archivi» associa automaticamente.

1. Scegli l'osso attivo; **Cerca ossa** lo trova per nome, e Scegli ossa nella vista ti permette di fare clic su un punto osso. **Colori dei pesi** mostra la sua influenza dal blu (0%) all'oro (100%).
1. Seleziona i vertici, poi usa «**Peso +**» o «**Peso -**» con «**Incremento di peso**», «**Normalizza i pesi**» o «**Trasferimento da originale**».
1. Per far seguire un solo osso a una parte rigida come un corno, seleziona la parte, scegli quell'osso e aumentane il peso con «**Peso +**» fino al 100%.

L'elenco delle ossa segue lo scheletro e parte da Modificabili (nella palette PAC): le ossa per cui questo file memorizza dei pesi, le uniche che possono essere pesate.

> **ℹ️ Informazioni**
>
> Tutte le ossa .pab aggiunge le altre, ciascuna con il motivo per cui non può essere pesata, e Solo con peso mostra le ossa che muovono questa mesh.

Per un set indossato, un osso è modificabile quando un qualsiasi pezzo lo memorizza.

**Controllare e correggere i pesi**

- **Controlla pesi** seleziona in un clic ogni vertice Peso zero, Non normalizzati, Oltre il limite o Tessuto a 4 slot.
- **Pesi per vertice** elenca ogni vertice selezionato con il suo limite di 6 ossa (4 sul tessuto). Digita un peso per impostarlo; le altre ossa del vertice si dividono il resto.
- **Dipingi pesi** ha i pennelli Aggiungi peso, Sottrai peso, Imposta peso e Ammorbidisci pesi: scegline uno e trascina sul modello. Ogni pennellata è un singolo passaggio di Annulla. Normalizza automaticamente mantiene il valore dell'osso attivo e distribuisce il resto, e Simmetria S ↔ D dipinge anche il lato speculare.
- **Ammorbidisci selezionati**, **Imposta / Riempi**, **Elimina minimi**, **Specchia S → D** e **Specchia D → S** ripuliscono i vertici selezionati. Per uno specchio, seleziona il lato che riceve.
- **Trasferisci da riferimento** copia i pesi dalla superficie più vicina di un'altra parte aperta, scelta in Parte di riferimento. **PAC donatore dagli archivi di gioco...** e **File PAC donatore...** fanno lo stesso da un PAC creato per lo stesso scheletro. Le ossa vengono associate per nome, e le ossa che la palette di questo file non contiene vengono scartate.
- **Dipingi pesi in Blender (Sperimentale)...** apre la mesh in Blender in Weight Paint sull'osso attivo. Restituiscila con Review e **Apply** in **Blender Bridge**; allora i controlli sulla palette e sulle 6 / 4 ossa vengono eseguiti di nuovo.

**Provare i pesi in una posa**

- **Anteprima della posa** piega la mesh per permetterti di controllare i pesi. Usa Ruota X, Ruota Y e Ruota Z sull'osso attivo, oppure un pulsante di Pose di prova (le stesse pose usate da **Blender Bridge**, qui come rotazioni integrate). **Ripristina** osso e Reimposta tutte le pose le annullano.
- **Carica clip .paa...** riproduce un'animazione estratta, e **Dagli archivi di gioco...** ne sceglie una dagli archivi di gioco caricati. Usa Riproduci, Pausa e Scorri; Rimuovi clip la rimuove.
- **Prova di posa in Rig**, nelle opzioni Cross-Body Port di Modellazione e adattamento, apre questa pagina con l'anteprima della posa attiva.

- Un vertice di gioco contiene sei ossa, o quattro sul tessuto.
- **Inquadra osso** e **Inquadra influenza** spostano solo la camera.

> **⚠️ Avviso**
>
> - **Solo anteprima:** una posa viene mostrata a schermo e non viene mai salvata.
> - **Termina**, le esportazioni, le bozze e **Blender Bridge** conservano la posa di associazione.
> - È lo skinning di CDMW, non l'animazione del gioco, quindi non mostra come l'oggetto si deforma nel gioco.
> - Un trasferimento viene rifiutato quando la selezione è lontana dal suo donatore, e un donatore deve usare lo scheletro di questa mesh.
> - L'anteprima della posa mostra un file alla volta: per un set indossato, apri un pezzo.

</details>

<a id="mesh_editor-11"></a>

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

<a id="mesh_editor-12"></a>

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
> **Aggiungi a Esplora archivi** aggiunge il risultato in **Sfoglia archivi > Azioni > Risultati modificati...** per la sessione corrente dell'app; queste voci non persistono dopo il riavvio di CDMW.

<a id="mesh_editor-13"></a>

### Più mesh contemporaneamente

1. Apri un’altra mesh durante una modifica non terminata per aprire una nuova scheda.

- Ogni scheda conserva modifica, selezione, vista e cronologia.
- **Termina** e **Scartare** agiscono sulla scheda visibile.
- Alla chiusura di una scheda o di CDMW viene chiesta conferma per ogni modifica non terminata.

- Fino a quattro schede mantengono aperta la vista 3D.
- Le altre viste si riaprono con le loro modifiche quando le selezioni.
- Se un’operazione scade, si riapre solo la sessione di quella scheda.

<a id="mesh_editor-14"></a>

### Modificare le texture

- Fare clic **Texture** per aprire l’elenco accanto alla vista 3D.
- All’inizio è chiuso e ricorda la tua scelta.
- Espandi una parte per vedere miniature, ruoli, percorsi di gioco e stati delle sue texture.
- Con più file aperti, ogni file è l’intestazione del proprio gruppo.
- Passa sopra una parte o una texture per evidenziare la parte senza selezionarla.

- Fai doppio clic su una texture per aprirla o sostituire quella attiva nel pannello **Editor di texture** sotto l’elenco.
- Gli strumenti e le loro opzioni si trovano su due colonne sopra Selezione, Livelli, Aggiustamenti e Cronologia.
- La texture si adatta alla tela e il pannello segue le dimensioni del testo e le impostazioni dell’Editor di mesh.

- Entrambi i pannelli si agganciano su un lato o sull’altro, si staccano, si ridimensionano e ricordano la posizione.
- Nascondere l’elenco allarga l’editor aperto fino a circa metà dell’Editor di mesh.
- **Texture** ripristina la lista alla larghezza precedente.
- **Chiudi editor** chiude il pannello dell’editor e conserva le modifiche.

- Al rilascio, tratti e aggiustamenti appaiono sul modello, inclusi livelli, dettagli e maschere del materiale.
- **Non è un file** apre la sorgente del colore composto o chiede di sceglierne una.

> [!NOTE]
> L’editor contrassegna le texture che non può mostrare in tempo reale.

- Prima di dipingere, passa sul simbolo di avviso accanto al nome del file per vedere quali parti condividono la texture.
- La riga di stato indica se le modifiche sono conservate e segnala altri file di gioco che CDMW trova in background, come con **Trova riferimenti**.

- Per dipingere un solo pezzo, seleziona le sue facce sul modello o la sua parte nell’elenco delle parti.
- Poi apri la sezione Selezione nel pannello Editor di texture e scegli **Seleziona dalla selezione della mesh**.
- I pixel coperti da quelle facce diventano la selezione, combinati con quella esistente secondo la Modalità della sezione.
- È un solo passaggio di Annulla.

> [!NOTE]
> Le facce selezionate che non usano la texture aperta vengono escluse e le texture di dettaglio vengono rifiutate.

- Gli UV fuori da 0-1 vengono riportati in 0-1, perché il modello ripete la texture, anche se la pagina UV mostra solo 0-1.
- Quando UV specchiati o sovrapposti mettono altre facce sugli stessi pixel, il pannello lo segnala, perché dipingere modifica anche quelle facce.
- Espandi la selezione di uno o due pixel per coprire le cuciture della texture.

- Le modifiche a mesh e texture condividono una cronologia.
- **Annulla** e **Ripeti** e le loro scorciatoie valgono per entrambe, anche dal pannello Editor di texture.
- Il modello si aggiorna subito e **Cronologia delle azioni** indica il nome della texture modificata.

- **Termina** crea una bozza che conserva le modifiche alle texture.
- Quando la riprendi dopo aver riavviato CDMW, le modifiche riappaiono sul modello.
- Prima che ci sia una bozza, lo stato indica che non sono ancora conservate e alla chiusura della mesh viene chiesta conferma.

- **Costruisci mod** può creare una mod anche solo da modifiche alle texture.
- Scrive ogni texture modificata nel percorso di gioco nella stessa mod, con formato, dimensioni e livelli mip originali.
- Salta le texture invariate.
- La riga di ogni texture modificata indica **scritta**, **esclusa** o **Bloccato**con il motivo e gli altri file di gioco interessati.

- Una texture viene esclusa se nessuna parte della mod la usa, ad esempio se le sue parti sono state eliminate, se **Includi** è disattivato o se la texture è usata soltanto dal corpo adattato escluso.
- Una texture bloccata ferma la compilazione.
- Le modifiche alle texture dell’Editor di mesh non sono ancora state provate nel gioco.

<a id="mesh_editor-15"></a>

### 3D PBR Paint (sperimentale)

- Dipingi colore, rugosità, metallicità, normale, altezza, emissivo e opacità direttamente sul modello, in livelli che restano modificabili.

1. Apri la scheda **Dipingi** nel pannello a destra, scegli la parte e una modalità, poi **Avvia pittura 3D**.

- Il pulsante sinistro del mouse dipinge, quello destro orbita attorno al modello.

- **Full PBR (bake dei livelli)** dipinge le mappe di colore, materiale e normali della parte. Le modalità maschera dipingono un canale di una maschera Detail, Dye, Cutout Alpha o EyeCover e lasciano invariati gli altri canali.
- **Livelli e maschere intelligenti** aggiunge livelli di pittura e di riempimento. **Esegui bake delle mappe mesh** esegue il bake di occlusione ambientale, curvatura, normali mondo e posizioni, che **+ Usura dei bordi**, **+ Sporco nelle cavità** e **+ Polvere in alto** come maschere.
- **Altezza in normale** trasforma l'altezza dipinta in dettaglio di normale, verde verso il basso come lo legge il gioco. I texel che non hai dipinto mantengono le normali proprie della parte.
- **Pressione della penna** lascia che la pressione di una penna da tavoletta modelli ogni timbro. Un mouse dipinge sempre a piena pressione.
- **Carica PNG...** sotto Decalcomania / Stencil carica un'immagine da timbrare. Una decalcomania dipinge i suoi colori; uno stencil la usa come maschera. Finisce solo sulle facce anteriori visibili alla camera.

- UV sovrapposte o speculari mettono più superfici sugli stessi texel, quindi una pennellata lì le dipinge tutte.
- Il pannello avvisa prima della prima pennellata.
- **Mostra sovrapposizione UV** segna quei texel sul modello e **Sovrapposizione nel canvas 2D** li segna sul canvas UV.
- CDMW indica anche quali altri file di gioco usano le texture che dipingi.

- **Applica alla mesh** applica il risultato al modello in un unico passaggio di Annulla, e **Applica e costruisci mod DMM...** passa a **Costruisci mod**.
- Una parte Full PBR a livelli viene scritta come materiale Plain PBR con le proprie texture.

- I livelli vengono conservati mentre dipingi.
- **Termina** li conserva nella bozza; il pannello dell'editor di texture indica quando non sono ancora conservati e la chiusura chiede prima conferma.
- Riprendi la bozza e avvia 3D PBR Paint sulla stessa parte per riavere i livelli.
- Le mappe mesh sottoposte a bake sono una cache locale nella bozza: non fanno parte del contenuto portabile della bozza e vengono rigenerate se mancano.
- **Ripristina pittura** elimina i livelli conservati della parte.
- Dopo la sostituzione di una texture di una parte Full PBR, i livelli tornano con un avviso; su una maschera cambiata in altro modo dopo la pittura, non vengono rimessi.

- 3D PBR Paint è stato verificato solo in CDMW.
- I materiali Plain PBR e le maschere Cutout Alpha ed EyeCover dipinte non sono stati verificati in gioco.

<a id="mesh_editor-16"></a>

### Colori del materiale

La maggior parte delle armature ricava il colore da tinte nel file del materiale, che la sua maschera di colore applica, e non da una texture del colore base.

> [!NOTE]
> Dipingere una texture non cambia quelle parti; Colori del materiale sì.

- Seleziona parti che condividono un materiale, poi espandi **Colori del materiale** nell’ispettore.
- Scegli un nuovo colore per una riga come **Tinta (maschera rossa)**, poi scegli **Applica colori**. Ogni parte che usa il materiale cambia con esso.
- Ogni colore mantiene la sua intensità (alfa). Sono elencati solo i colori che il materiale ha già; nessuno viene aggiunto.
- **Ripristina i colori originali**, **Originale** o **Annulla** riportano i colori di origine. **Costruisci mod** scrive i colori nel file del materiale della mod.

> [!NOTE]
> I materiali importati e i materiali che gli esperimenti sugli shader riscrivono con righe proprie non possono usare questi colori.

L’anteprima approssima la maschera di colore del gioco; i nuovi colori non sono stati verificati nel gioco.

<a id="mesh_editor-17"></a>

### Bozze salvate e mod costruite

- Una mesh aperta da Esplora archivi salva una bozza ogni volta che scegli **Termina la modifica della mesh**, così puoi chiudere CDMW e continuare più tardi.
- Le modifiche ancora aperte nell'editor restano accanto alla bozza finché non le termini o le scarti; se CDMW si chiude prima, l'editor riprende da esse la prossima volta che apri la bozza.
- **Costruisci mod** conserva anche lo stato di modifica insieme alla mod.

Al primo avvio dopo una chiusura imprevista, CDMW elenca le bozze salvate durante la modifica e propone di aprire **Bozze e mod** su quelle bozze.

- Apri **Bozze e mod** dall'elenco degli strumenti. Si apre anche con **Continua un lavoro precedente...**, nell'Editor di mesh o nel menu del tasto destro di una mesh in Esplora archivi.
- Ogni riga mostra quando è stata salvata, il nome, il file di gioco, se si tratta di una bozza o di una mod costruita, il passaggio di modifica e se corrisponde ai file di gioco attuali.
- Una build che modifica più file di gioco mostra il primo nella colonna File di gioco con il numero degli altri; il suo suggerimento e Dettagli elencano ogni file. La colonna mostra ogni nome di file per intero e accorcia le cartelle che lo precedono.
- Seleziona una riga e scegli **Continua a modificare**. CDMW seleziona il file di gioco in Esplora archivi, poi ripristina le parti rimosse, la configurazione di Modellazione e adattamento e la forma adattata.
- Scegli **Dai un nome alla bozza...** nell'Editor di mesh per dare un nome alla bozza aperta e sceglierne il progetto. In **Bozze e mod**, cambia un nome, un progetto o le tue note in Dettagli, poi scegli **Salva modifiche**.
- Scegli **Nuovo progetto...** per raggruppare lavori correlati, poi **Sposta in un progetto...** per inserirvi le bozze e le mod selezionate. Se elimini un progetto, le sue bozze e mod vengono conservate.
- Scegli **Duplica...** per copiare una bozza e provare una variante senza modificare l'originale.
- Scegli **Elimina...** per rimuovere una bozza. Per una mod costruita, **Rimuovi dall'elenco...** mantiene la cartella della mod; usa **Apri cartella** per eliminare tu stesso i suoi file.
- Scegli Aggiungi cartella mod... per una mod creata con una versione precedente o da qualcun altro, incluse mesh sciolte personalizzate non del gioco base (indicate come File personalizzato (non nel gioco base)). Continua modifica apre la mesh finita come nuovo passaggio con materiali, scheletro e texture locali o del gioco.
- **Aggiungi cartella della mod...** apre anche mod con soli file di materiale pac_xml. Per cartelle estratte di grandi dimensioni, usa i filtri per nome e shader del selettore di modelli.
- Seleziona due o più mod costruite che modificano file di gioco diversi, come due pezzi della stessa armatura, e scegli Combina in una sola mod... per scriverle in una nuova mod. CDMW elenca prima ogni file che conterrà la nuova mod e se sarà una mod a file sciolti o un gruppo di archivi DMM; se due build modificano lo stesso file di gioco, indica il file ed entrambe le build e non scrive nulla. Indica un titolo e una cartella nuova o vuota fuori dalla cartella del gioco, poi scegli Combina. Le mod selezionate restano invariate e la nuova mod compare accanto a loro nell'elenco. Annulla si ferma in qualsiasi momento senza lasciare cartelle.
- Crea nuovo oggetto elenca ogni pacchetto oggetto .cdmw che scrive, con le impostazioni con cui è stato scritto. Seleziona il pacchetto e scegli **Continua a modificare** per aprirlo in Crea nuovo oggetto.
- Scegli Aggiungi pacchetto oggetto... per un .cdmw scritto con una versione precedente o da qualcun altro. **Continua a modificare** ricostruisce poi le sue impostazioni dal pacchetto. I pacchetti creati da altri strumenti, come i pacchetti di prefab o di texture, sono elencati ma non possono essere ripresi.
- Per un pacchetto oggetto, **Rimuovi dall'elenco...** mantiene il file .cdmw e rimuove solo le sue impostazioni salvate.

Le mod combinate non sono ancora state provate nel gioco.

- Quando apri un file di gioco che ha già delle bozze, CDMW ti chiede cosa fare prima di caricare qualsiasi cosa.

1. Scegli Riprendi per la bozza più recente, Ricomincia per modificare il file di gioco, oppure **Scegli una bozza...** per sceglierne un'altra.

- Le tue bozze vengono conservate in ogni caso.

- Se il gioco ha modificato il file dopo il salvataggio del lavoro, CDMW chiede conferma prima di continuare dalla sua copia salvata del file precedente.
- Un salvataggio precedente recuperato potrebbe non includere la modifica più recente.

- Una bozza conserva la cronologia di Annulla dopo la chiusura di CDMW, fino a 64 passaggi e 256 MiB per bozza.
- Le modifiche non terminate conservate per un arresto anomalo contano nei 256 MiB, fino alla metà, e non scalzano mai i tre passaggi più recenti.
- I file di texture e materiale condivisi dalle bozze non contano.
- Annulla torna indietro tra le modifiche che hai terminato e Ripeti va di nuovo avanti.
- Le modifiche non terminate tornano nell'editor come un unico passaggio: Modifiche recuperate.
- Una mesh aperta dal disco non ha una bozza e conserva la cronologia solo finché resta aperta.

<a id="mesh_editor-18"></a>

### Esporta file mesh

1. Apri **Output** e scegli Esporta….
1. Seleziona GLB (.glb), FBX (.fbx) oppure OBJ (.obj), quindi scegli un nome file.

- GLB è elencato per primo per modificare modelli con scheletro; OBJ non contiene armatura né pesi.

1. L’esportazione salva le modifiche attuali e i relativi file di accompagnamento CDMW senza terminare la modifica.
1. Mantieni i file insieme.

- Per reimportare un file modificato con il suo file di accompagnamento, scegli **Apri pacchetto in CDMW...** e seleziona la cartella.
- L’esportazione separata in .gltf non è disponibile.

1. Per modificare in un'altra applicazione, conserva il GLB, FBX o OBJ esportato insieme ai file associati CDMW.

- Il ritorno esatto richiede identità stabili di vertici e articolazioni; i modificatori che alterano la topologia possono invalidarlo.
- In Blender, conserva gli attributi _CDMW_VERTEX_ID per GLB o il livello UV CDMW_VERTEX_ID per FBX, esporta le mesh e l'armatura desiderate e includi tutte le influenze delle ossa.
- Andata e ritorno con Blender, alla fine di questo argomento, elenca i passaggi e le impostazioni di esportazione di Blender.

<a id="mesh_editor-19"></a>

### Esporta PAC come…

- Dopo **Termina la modifica della mesh**, scegli Esporta PAC come… per salvare solo il PAC con un nuovo nome o percorso.
- La destinazione completa viene ricordata; le esportazioni esistenti vengono sovrascritte.
- Non viene creata alcuna cartella mod né alcun rapporto.

Se la modifica richiede file associati o più mesh, usa **Costruisci mod**.

> [!NOTE]
> - La sorgente originale non può essere sovrascritta.
> - Rinominare il PAC non modifica i riferimenti negli altri file di gioco.

<a id="mesh_editor-20"></a>

### Costruisci mod

- **Costruisci mod** scrive pacchetti di file sciolti per DMM (Definitive Mod Manager).
- Gli altri gestori di mod non sono supportati dopo l’aggiornamento del DLC di ottobre 2026.

**Costruisci mod** include i file associati generati necessari.

> [!NOTE]
> L'esportazione di una sola mesh può non essere disponibile se quei file non possono accompagnarla.

- Cartelle di output e ZIP esistenti non vengono sovrascritti.
- Se l'esito è incerto, ispeziona l'output finale prima di riprovare con una nuova destinazione.

> [!WARNING]
> Se le modifiche alla forma di un PAC scompaiono quando la telecamera si allontana, seleziona Applica le modifiche alla forma a tutti i LOD (sperimentale) in **Costruisci mod** oppure scegli il tipo di file per tutti i LOD in Esporta PAC come.

Le mesh semplificate e i relativi vincoli vengono mantenuti.

> [!NOTE]
> Serve la modifica originale con topologia invariata.

Controlla le giunzioni e l’ombreggiatura nel gioco.

- Le versioni di CDMW precedenti alla 0.12.0-alpha.6 conservavano solo triangoli sparsi nei LOD inferiori, quindi le mesh create con esse si disgregano a distanza.
- L’editor mesh lo segnala quando apri un PAC di questo tipo.
- Usa **Termina la modifica della mesh**, anche senza altre modifiche, poi **Costruisci mod** o Esporta PAC come: i LOD danneggiati vengono ricostruiti dal modello completo.
- Il file diventa più grande.

1. Per conservarli, disattiva Ricostruisci i LOD danneggiati dal modello completo in **Costruisci mod**.

- I LOD del gioco o di altri strumenti non vengono mai modificati da questa operazione.

- Dopo un Adattamento, **Costruisci mod** esclude il corpo su cui è stato adattato l'abbigliamento, anche in un passaggio di modifica successivo, così la mod cambia solo l'abbigliamento e le altre mod del corpo continuano a funzionare.
- Per includere anche le modifiche che hai fatto al corpo, attiva **Includi il corpo** nella finestra **Costruisci mod**.

> [!WARNING]
> **Mantieni gli strati sotto (sperimentale)**, nella finestra **Costruisci mod**, impedisce a un indumento modificato di tagliare gli strati che spunti, come Lowerbody per i pantaloni sotto un cappotto accorciato o Nude per la pelle che un indumento accorciato ora lascia scoperta.

- L'occultamento delle parti intere non cambia, quindi altro equipaggiamento può ancora nascondere quegli strati.
- Il mod include partshrinkdesc.xml, quindi è in conflitto con altri mod che includono quel file.

> [!NOTE]
> Prova nel gioco; l'anteprima non lo mostra.

Se il capo non taglia nessuno dei livelli scelti, la compilazione omette le regole di ritaglio personalizzate ed elenca i livelli effettivamente tagliati.

1. Per verificare un'esportazione, riapri l'output effettivamente completato con le sue dipendenze e confronta una modifica nota.

> [!NOTE]
> Aprire la voce d'archivio originale o riprendere l'editor attivo non rilegge i byte esportati.

- Aspetto dell'anteprima e convalida del pacchetto restano distinti dalle prove nel gioco.

- Esporta PAC come… scrive solo il PAC completato nel percorso scelto.
- Gruppo archivio DMM scrive la mesh come gruppo di archivi in una cartella di pacchetto che DMM fornisce per percorso; nel gioco non viene installato nulla. Le acconciature vengono sempre create in questo modo, insieme alla loro scelta dal barbiere.

1. Usa Texture per modificare le texture; Aspetto capelli ha anche un passaggio dedicato alla modifica DDS.
1. Usa Crea nuovo oggetto per una nuova identità di equipaggiamento e Movimento e combattimento per il posizionamento dell'equipaggiamento.

Editor di mesh segue la lingua selezionata per l'interfaccia.

> [!NOTE]
> La disponibilità degli strumenti dipende comunque dal formato di origine, dal LOD selezionato e dal percorso di output.

<a id="mesh_editor-21"></a>

### Scorciatoie da tastiera

- Fai prima clic nella finestra perché l’editor riceva i tasti.
- Le scorciatoie attendono mentre scrivi in un campo di testo e un tasto non fa nulla dove il suo pulsante non è disponibile.

- Strumenti: Q Seleziona, G **Sposta**, R **Ruota**, S **Scala**, Shift+G Afferra, Shift+S Leviga, I Gonfia, P Pizzica, Shift+W Piegare.
- Selezione: 1, 2 e 3 scelgono Vertice, Bordo e Faccia. B sceglie Rettangolo e C sceglie **Pennello**. A seleziona tutto, Alt+A cancella la selezione, Ctrl+I la inverte e L seleziona gli elementi collegati. Ctrl con più o meno del tastierino numerico espande o riduce la selezione. Shift+Z alterna tra Visibile e **Raggi X**.
- Tieni premuto Shift durante la selezione per aggiungere; uno Shift-clic alterna un elemento. Tieni premuto Ctrl per sottrarre. L’impostazione Operazione non cambia.
- Vista: F o il punto del tastierino numerico inquadra la selezione e Home adatta la mesh. I tasti 1, 3 e 7 del tastierino numerico mostrano fronte, destra e alto; aggiungi Ctrl per retro, sinistra e basso.
- Cronologia: Ctrl+Z annulla; Ctrl+Shift+Z o Ctrl+Y ripete. Delete rimuove la selezione, o i capelli selezionati negli Strumenti per capelli.
- Esc annulla un gesto, poi chiude un menu aperto, poi torna a **Orbita**.

- Per cambiare un tasto, scegli Scorciatoie da tastiera... nel menu **Visualizza** o negli Strumenti per capelli.
- Fai clic su una scorciatoia e premi i nuovi tasti; Esc annulla e Backspace la rimuove.
- Un tasto già in uso passa al nuovo comando.
- Reimposta tutto ripristina i valori predefiniti.
- Le pagine, le altre forme di selezione, le scelte di Operazione e gli strumenti per capelli iniziano senza tasti.
- Le modifiche restano per le sessioni successive.

<a id="mesh_editor-22"></a>

### Andata e ritorno con Blender

Questi passaggi riportano nello stesso file del gioco una mesh del gioco che hai spostato, scolpito o rimodellato in Blender, purché ogni parte mantenga gli stessi vertici.

1. Apri il file del gioco nell'Editor di mesh. Apri **Uscita**, scegli Esporta… e poi GLB (.glb). Salvalo in una cartella nuova e vuota.
1. Tieni insieme in quella cartella il GLB esportato e il suo file associato .meta.json, senza rinominarli.
1. In Blender, scegli File > Import > glTF 2.0 e apri il GLB.
1. Rimodella la mesh spostando, ruotando, scalando o scolpendo i suoi vertici. Non aggiungere né eliminare vertici e non applicare Subdivision, Decimate, Remesh o altri modificatori che cambiano la topologia.
1. Seleziona le mesh del modello e l'armatura. Escludi le forme che servono solo a mostrare le ossa.
1. Scegli File > Export > glTF 2.0. In Limit to, spunta Selected Objects. In Data > Mesh, spunta Attributes e imposta Use Vertex Color su Active. Spunta Include All Bone Influences e lascia attivo +Y Up.
1. Salva sopra il GLB esportato, con lo stesso nome nella stessa cartella.
1. In CDMW, apri **Uscita**, scegli **Apri pacchetto in CDMW...** e seleziona la cartella. Controlla il risultato, poi scegli **Termina la modifica della mesh** e **Costruisci mod**.

> [!NOTE]
> Se CDMW rifiuta il file, il messaggio indica la parte i cui vertici non corrispondono più.

- Annulla la modifica alla topologia in Blender, oppure esporta di nuovo e ripeti la modifica.
- Riporta una mesh nel formato in cui l'hai esportata: GLB come GLB, FBX come FBX.
- Per FBX, mantieni il livello UV CDMW_VERTEX_ID.
- Blender può separare vertici condivisi sulle zone piatte; CDMW li riunisce quando il GLB torna indietro.

Per aggiungere o togliere geometria, o per usare un altro modello, usa invece Importa sostituzione…, come nel secondo esempio qui sotto.

<a id="mesh_editor-23"></a>

### Esempi pratici

**Togliere un mantello da un completo**

1. In Esplora archivi, trova il PAC del completo e scegli **Apri nell'Editor di mesh**.
1. Attiva **Colori per parte** nel menu ⋯ sopra l'elenco delle parti per vedere quale parte è il mantello.
1. Togli la spunta da **Mod** o **Includi** per quella parte. Nasconderla con **Visualizza** la nasconde solo nella vista.
1. Controlla l'**Anteprima di uscita**. Il mantello non dovrebbe più esserci.
1. Scegli **Termina la modifica della mesh**, poi **Costruisci mod**.
1. In DMM, attiva la mod e montala, poi controlla il completo nel gioco.

> [!NOTE]
> Se non puoi togliere la spunta alla parte, passaci sopra con il puntatore per vedere il motivo; un LOD inferiore che CDMW non riesce ad associare impedisce di escludere una parte.

**Mettere un tuo modello al posto di una mesh del gioco**

1. Apri nell'Editor di mesh il file del gioco che vuoi sostituire.
1. Per un modello che si piega con il corpo, apri **Parti** e scegli Esporta rig GLB…. In Blender, importa quel GLB, adatta il tuo modello e assegnane i pesi alla sua armatura. Non spostare, ruotare o scalare le ossa.
1. Esporta il tuo modello da Blender come GLB, con l'armatura.
1. Nell'Editor di mesh, scegli Importa sostituzione… e seleziona il tuo file. Associa ogni parte importata a una parte del gioco.
1. Scegli **Mantieni materiali originali** per l'aspetto del gioco, oppure **Materiali e texture importati** per i tuoi. Con i tuoi, aumenta la Rugosità se la superficie brilla come uno specchio.
1. In Pesi, scegli **Mantieni i pesi importati** se hai assegnato i pesi del modello al rig esportato. Altrimenti scegli **Trasferimento da originale**.
1. Scegli **Applica sostituzione**. Controlla le parti rigide in **Rig & pesi**, poi l'**Anteprima di uscita**.
1. Scegli **Termina la modifica della mesh**, poi **Costruisci mod**, e prova la mod nel gioco.

L'importazione mantiene le dimensioni e la posizione con cui è stata esportata; **Adatta all'originale** la porta sulla mesh del gioco, e **Ripristina posizionamento** lo annulla.

#### Riferimenti

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/README.md)
- [SHADER_CONTROLS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/SHADER_CONTROLS.md)

[↑ Contenuto](#contents)

---

<a id="guide-placement-and-animations"></a>

## Movimento e combattimento

<a id="placement_studio"></a>

- **Movimento e combattimento** (Creazione; in precedenza Posizionamento e animazioni) modifica dove un personaggio porta un’arma, quali animazioni le corrispondono, come combattono e si eseguono le sue mosse, e crea o modifica persino `.paa` clip, quindi salva tutto come un unico mod per DMM.

1. Scegli **Personaggio**, **Arma** e **Slot** in alto quando si trasporta equipaggiamento; in **Movimenti e animazione** la barra superiore mostra la mossa attiva e le azioni contestuali **Annulla / Ripeti** (`Ctrl+Z` / `Ctrl+Y`), con **Vista 3D / Grafo combo / Diviso** sopra la vista 3D e i controlli di riproduzione sotto di essa.

- Il pannello destro contiene quattro schede: **Trasporto e adattamento**, **Movimenti e animazione**, **Il tuo mod** e **Rig e grafici**.
- I file del gioco vengono solo letti.

**Sposta un’arma altrove sul corpo**

1. Apri **Trasporto e adattamento > Trasporto**. **Dove è appeso** mostra dove è appesa l’arma e quale mano la tiene. Spiega i punti mancanti, come quello del moschetto di Kliff donna aggiunto da un’altra mod. CDMW può spostare solo punti presenti nei file del gioco.
1. Scegli un punto in **Sposta in**. Il piè di pagina indica cosa fa lo spostamento; passaci sopra con il mouse per vedere ogni riga e ogni file che modifica.
1. Lascia **Specchia sull’altro lato** attivo per un corpo che tiene l’arma nella mano sinistra, come Damiane o un Kliff femminile. Un nuovo punto di attacco appende quindi l’arma nel punto speculare.
1. Premi **Sposta l’oggetto**. L’arma e la sua custodia si spostano insieme, e nient’altro di ciò che è appeso in quel punto si sposta con loro.
1. Facoltativo: verifica le compenetrazioni in **Controlla l’adattamento**, oppure prova un’armatura in **Trasporto e adattamento > Armatura**.

**Perfeziona posizione o angolo**

- In **Trasportare > Regolazione fine**, scegli in **Regola** per spostare il punto dell’oggetto o il punto del corpo. Un punto corporeo condiviso sposta ogni oggetto citato nella nota e può essere salvato.
- **Sull’altra spalla** specchia un punto posteriore senza corrispettivo in ciascuno dei file del corpo; **Appendi come…** copia il punto di un altro oggetto nel file dell’oggetto selezionato; **Sulla schiena** sposta un tipo di oggetto lungo un punto posteriore condiviso mantenendo i suoi file allineati.
- Inserisci un valore per **Posizione** o **Angolo**, usa **Sposta a passi** e **Girare**, oppure scegli **Sposta**, **Ruota** o **Inclinazione** sopra la vista e trascina l’oggetto. Trascina con tasto destro o Alt+trascina per ruotare la vista; alterna **In mano** / **Metti via** sopra la vista e usa **Mostra** sotto di essa per scheletro, etichette e mesh.

> [!NOTE]
> Una modifica manuale al punto di un oggetto condiviso da più slot nello stesso file non può essere salvata.

1. Usa **Sposta l’oggetto** per modificare uno slot specifico.

- Le nuove regolazioni del trasporto non sono ancora state provate nel gioco.

**Sostituisci estrazioni e correggi i tempi di passaggio**

1. Apri **Trasporto e adattamento > Sostituisci estrazioni** , premi **Trova le estrazioni adatte** o **Usa le animazioni di un’altra arma…** prima che cambi qualcosa.
1. Apri **Trasporto e adattamento > Temporizzazione** e premi **Misura** per esaminare ogni estrazione e rinfodero; seleziona le righe e premi **Sposta selezionati** o **Sposta tutto al contatto**. Le quasi-corrispondenze si spostano solo se selezionate.

**Sfoglia mosse, grafici d’azione e animazioni**

1. Apri **Movimenti e animazione > Movimenti**.

- Il pulsante **Modifica in corso** barra sopra le sottoschede mostra sempre la mossa caricata, il grafico, l’indice di animazione, la durata ed eventuali modifiche non salvate alla clip:

- **Set giocabili**: scegli un set e fai clic su una mossa per caricarne la timeline e riprodurla subito in 3D.
- **Tutti i 558 grafici**: ogni grafico d’azione inclusi boss e PNG; i grafici di Kliff e Damiane mantengono **Trasporto e adattamento**, mentre i rig estranei vengono riprodotti solo come scheletro con un clic sul pulsante **Torna al personaggio** .
- **Clip .paa grezze**: filtra qualsiasi clip di animazione negli archivi per rig, tipo o nome e riproducila direttamente.

**Cambiare la velocità di riproduzione dei movimenti**

1. Apri **Movimenti e animazione > Imposta velocità** e imposta fattori da 0,1x a 5x per un intero set, un tipo di mossa, **Movimenti denominati** o una singola mossa; scegli **Tutti i set elencati** o **Parti da…** predefiniti per la scalatura in blocco, oppure apri un precedente mod di velocità.
1. Lascia **Modifica anche i grafici collegati** selezionata affinché le mosse condivise vengano scalate insieme, poi premi **Aggiungi a «Il tuo mod»**.

**Timeline del Sequenziatore e Ispettore eventi**

1. Quando **Movimenti e animazione** è aperto, il **Sequenziatore** si estende a tutta larghezza nella parte inferiore della finestra. Le tracce sono raggruppate in **Combattimento**, **Audio ed effetti** e **Altri eventi** sezioni con una **Suoni** traccia, **Mostra tutte le corsie** selettore, **Secondi / Fotogrammi** e i controlli di zoom.
1. Fai clic su uno spazio vuoto della traccia per spostarti, trascina il bordo di una barra per riposizionarne i tempi, trascinane il corpo per spostarla, fai doppio clic su una barra audio per ascoltare Wwise o fai clic su **+ Aggiungi alla testina** per inserire un evento o una finestra sicura del grafico.
1. L’editor dei grafici delle azioni e la sequenza temporale mostrano gli ID e i nomi noti dei tag dei fotogrammi. Dopo aver modificato i tempi di una clip, controlla i grafici e gli spazi di fusione elencati. In Spazi di fusione, confronta la fine del grafico e le finestre di velocità con l’ultima fase della clip 0. Gli avvisi sono stime e non modificano mai gli altri file.
1. Fare clic su una barra passa a **Movimenti e animazione > Evento**, mostrando controlli intuitivi (selettore suoni Wwise con anteprima, selettori di riferimento del grafico, cursori/suggerimenti), **Solo questo movimento** / **Applica a tutti** ambito, **Duplica** / **Elimina** e un pannello espandibile **Campi avanzati / grezzi** riquadro.
1. Nella vista centrale, **Vista 3D / Grafo combo / Diviso** apre i nodi e i rami locali del grafico; i collegamenti a grafici esterni e set condivisi sono conteggiati accanto al grafo.

> [!NOTE]
> Il significato dei campi oltre i tipi e gli offset memorizzati non è dimostrato in gioco, e i rami non possono essere aggiunti, rimossi o duplicati.

**Crea o acquisisci animazioni (Cattura di movimento e Anima)**

1. Apri **Movimenti e animazione > Anima**. Sia le tracce di combattimento sia le tracce dei fotogrammi chiave multi-osso compaiono insieme nel Sequenziatore in basso. Sotto **Crea e acquisisci**:  Premi **Puppet webcam dal vivo** per collegare direttamente la webcam al personaggio 3D a 30 FPS e osservare dal vivo il modello, il punto di aggancio attivo dell’arma (riposta o impugnata) e i socket seguire i tuoi movimenti prima di registrare. Calibra il tuo orientamento con **Calibra posizione neutra**, regola dal vivo smussatura/parte superiore/presa arma/specchio, registra con conto alla rovescia, taglia direttamente sul rig 3D (**Imposta inizio** / **Imposta fine**), quindi premi **Applica alla timeline**. Premi **Traccia video / Studio…** per tracciare il movimento umanoide da `.mp4`/`.mov` (con taglio inizio/fine) o da una webcam dal vivo usando i modelli di posa CPU ONNX scaricati al primo utilizzo (**Veloce / Webcam BlazePose 3D** o **Alta precisione / Video RTMW3D-L Corpo + Mani**, oppure sfoglia un modello locale `.onnx` file). L’acquisizione automatica mira a scheletri umanoidi standard; `Bip01` e mantiene le gambe in posa neutra quando solo la parte superiore del corpo è inquadrata; gli scheletri di mostri o boss vengono rifiutati in modo sicuro. Premi **Importa Mocap…** per eseguire il retargeting di `.bvh`, Mixamo/SMPL/VRM/Character Creator/Unreal/Rigify/CMU `.glb`/`.gltf`, nativo `.fbx` (con selettore di take; Blender viene usato solo se l'helper nativo non è disponibile), oppure **Motion Pack** (`.fapspack` / `.motion`) su `Bip01`, con una tabella di mappatura delle ossa modificabile per i rig personalizzati. Premi **Modifica in Blender** per lo scambio glTF 2.0 tramite **Blender Bridge**, oppure apri **+ Altro…** per **Animazione vuota (Posa di associazione)**, **Mantieni posa corrente**, **Copia animazione in riproduzione**, **Reindirizza .paa da un altro rig…**, o **Esporta Motion Pack (.fapspack)…**.
1. In **Regola movimento**, regola dal vivo **Pulizia Mocap** filtri (**Levigatura**, **Blocca sul posto**, **Solo parte superiore** sopra le gambe del gioco, **Mantieni presa arma** per preservare la presa di spada e dita, **Blocca i piedi al pavimento** IK, **Adatta contatti e distanze**, **Limiti articolari anatomici**, e **Fusione ciclo**) oltre a **Speed**, taglio, tenuta, distanza, imbardata e specchiatura S↔D. Se la durata della clip differisce dalla mossa aperta nel grafico, il banner sopra la timeline offre **Aggiorna tempo di fine mossa** o **Scala eventi e finestre**.
1. Apri la sezione compressa **Avanzate / Modifica manuale** solo se desideri sfogliare le clip grezze, creare chiavi manuali con il gizmo 3D, copiare/incollare/specchiare pose, usare l'IK Raggiungi/Fissa (con **Seguimento del busto** e **Limiti articolari**), **Prendi parti del corpo**, **Accoda un’altra animazione**, oppure espressioni additive `B_face_com` **Espressioni facciali**.
1. Le clip acquisite/importate usano per impostazione predefinita **Solo questa mossa (.paa personalizzato — sperimentale)** quando è aperta una mossa del grafico (o **Sostituisci il .paa originale ovunque**), quindi premi **Aggiungi a «Il tuo mod»** o **Esporta .paa…**. Il tracciamento a fotocamera singola può mostrare oscillazioni di profondità su rotazioni o occlusioni, e le clip nuove o acquisite restano solo in anteprima finché non vengono verificate in gioco.

**Spazi di fusione, Rig e grafici e Il tuo mod**

1. **Rig e grafici** contiene **Punti di attacco**, **Ossa guidate**, **Comportamento del rig**, **Grafici delle azioni**, **Modifiche ai file** e **Spazi di fusione**.
1. Apri **Il tuo mod** per rivedere in chiaro ogni modifica a trasporto, clip, grafico, velocità e fusione, deselezionare o **Rimuovi** oggetti e premi **Salva come mod DMM**. Montalo in DMM e verifica in gioco la checklist README generata.

> [!WARNING]
> - **Sperimentale:** modificate e nuove `.paa` animazioni, puntatori a clip personalizzate per singola mossa, Raggiungi, Fissa, unioni, pose del gizmo ossa, modifiche a eventi/finestre/valori/struttura/fusione di combattimento, modifiche di trasporto e mod salvati da **Il tuo mod** non sono stati testati in gioco se non verificati tramite Live **Edit**.
> - Le finestre di velocità e il tasso di velocità dei grafici hanno funzionato in gioco tramite Crimson Live **Edit**.
> - Le anteprime in CDMW non provano mai il comportamento in gioco; testa i mod in gioco.

[↑ Contenuto](#contents)

---

<a id="guide-speed-and-prefabs"></a>

## Velocità e prefab (spostato)

<a id="speed_prefabs"></a>

**Velocità e prefab** non è più una scheda separata:

- **Velocità animazione** sono stati spostati in **Movimenti e animazione > Imposta velocità** in [Movimento e combattimento](#placement_studio).
- **Tabelle di gioco** (velocità di movimento dell’IA e oggetti spinti) possono essere modificate tramite **Modifica valori delle tabelle di gioco...** in [Esplora archivi](#archive_browser).
- Per singoli `.prefab` file, fai clic destro su `.prefab` in [Esplora archivi](#archive_browser) e scegli **Apri Ispettore prefab (finestra rapida)...**.

I passaggi di ciascuna pagina si trovano nella sua nuova sezione.

> [!WARNING]
> Le app IA raggiungono comunque Velocità e Prefab tramite gli strumenti sperimentali di velocità.

[↑ Contenuto](#contents)

---

<a id="guide-audio-and-voiceover"></a>

## Audio & Doppiaggio

<a id="audio_studio"></a>

- **Audio & Doppiaggio** (Creazione) mostra l'audio Wwise del gioco con nomi leggibili e trasforma le modifiche ai suoni in mod DMM.
- Gli archivi del gioco vengono solo letti; le pagine scrivono solo tramite l'esportazione come mod con file separati.

**HIRC & Eventi**

1. Scegli un banco di suoni per nome. I nomi provengono dai file dei nomi dei suoni del gioco, così un evento mostra il suo nome e non solo un numero.
1. Apri un evento per vedere le sue azioni, contenitori, suoni e media. Seleziona un suono per ascoltarlo in anteprima: la forma d'onda mostra i punti di ciclo e i marcatori di cue, e Riproduci e Ferma lo controllano.

**Mixer dei bus**

- Mixer dei bus elenca i bus del banco di suoni di runtime del gioco.
- Cambia il guadagno proprio di un bus (BusVolume) o il volume dei suoni instradati direttamente su di esso (Volume), poi fai clic su **Scrivi mod con file separati...**. Ricarica rilegge il banco.

**Doppiaggio & Script**

1. Filtra le battute vocali per parlante, lingua e Base o DLC; Solo battute con nome nasconde i suoni numerati. Il nome file di ogni battuta con nome è il parlante, un trattino basso e la chiave del suo sottotitolo, così il sottotitolo compare accanto.
1. Riproduci ascolta una battuta. **Modifica sottotitolo in Modifica traduzioni** ne apre il testo. **Esporta WAV + Script...** salva file WAV e un foglio di script; **Annulla esportazione** lo interrompe.
1. **Aggiungi a Sostituzione in serie** invia una battuta alla pagina successiva.

**Serie & Configurazioni**

1. In Sostituzione in serie sono elencate le battute vocali inviate con **Aggiungi a Sostituzione in serie**. **Scegli sostituzione...** per ciascuna, oppure **Abbina file da cartella...** per abbinare i file per nome; Rimuovi elimina una battuta.
1. Una sostituzione può essere un .wem creato da te, oppure un WAV che CDMW scrive come PCM a 16 bit. Le battute vocali vengono riprodotte dal gioco come Wwise Vorbis, quindi una battuta vocale sostituita con qualcosa che non sia un .wem richiede la tua installazione di Wwise: imposta o rileva (Rileva) il percorso di WwiseConsole.exe e spunta l'opzione Vorbis se vuoi codificare come Vorbis anche effetti sonori e musica. Senza di essa una simile sostituzione viene rifiutata.
1. **Verifica serie** elenca cosa farà ogni elemento ed eventuali problemi; poi **Scrivi mod con file separati...** crea la mod DMM.
1. Configurazioni audio mostra i file di configurazione audio del gioco in sola lettura.

> [!NOTE]
> CDMW non include un encoder Wwise né modifica le impostazioni di DMM.

> [!WARNING]
> - **Sperimentale:** le mod audio di questo strumento non sono state testate in gioco, oltre ai controlli precedenti secondo cui i volumi dei banchi e il guadagno dei bus del banco init hanno effetto.
> - CDMW ha verificato di leggere tutti i file dei nomi dei suoni, di risolvere ogni nome di banco e di evento e di abbinare 72.601 delle 74.966 battute vocali inglesi a una chiave di sottotitolo; non ha verificato come una battuta vocale sostituita, un flusso WwiseConsole o una modifica del mixer vengano riprodotti nel gioco in esecuzione.
> - I file dei nomi sono di sola lettura, perché il gioco non legge da essi nomi modificati.
> - Le app IA possono leggere nomi, eventi, banchi, bus e battute vocali tramite gli strumenti audio sperimentali.

#### Riferimenti

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/audio_studio/README.md)

[↑ Contenuto](#contents)

---

<a id="guide-morph-and-refit"></a>

## Modellazione e adattamento

<a id="morph_refit"></a>

- Questi passaggi si aggiungono a quelli di Modellazione e adattamento in [Editor di mesh](#mesh_editor).
- I file del gioco vengono solo letti.

**Usa un altro corpo**

1. Carica corpo... apre il selettore degli archivi. Apri **Altra sorgente del corpo** accanto a Carica corpo e scegli **Mod corpo DMM...** oppure **File .pac locale...**.
1. Seleziona il corpo nella finestra Carica corpo. Imposta Rig quando un file non ha un percorso del personaggio, poi fai clic su Carica corpo. Il corpo guida solo l'adattamento: **Includi il corpo** resta disattivato, quindi la mod non lo include mai.

**Converti un abbigliamento su un altro rig**

1. Tra corpi / Converti abbigliamento si apre quando il corpo e l'abbigliamento appartengono a rig diversi. Conta le ossa che corrispondono e mostra come differiscono le proporzioni.
1. Pesi di skinning offre **Riadattamento ibrido intelligente (mantiene i pesi dell'abbigliamento)** oppure Trasferimento completo dei pesi del corpo di destinazione (aderente).
1. **Converti abbigliamento** avvia la conversione. **Rifiuta le ossa che lo scheletro del corpo non ha (consigliato)** resta spuntato; **Adatta senza conversione** salta la conversione.
1. **Adatta** l'abbigliamento, poi esegui **Bake**, **Termina la modifica della mesh** e **Costruisci mod**. Spunta Poi apri l'abbigliamento in Crea nuovo oggetto, indossabile da Damiane (o dal nome della destinazione) per un oggetto separato. Senza di esso **Costruisci mod** sostituisce il file dell'abbigliamento stesso.

Riadattamento ibrido intelligente sposta ogni riga di skinning sulle ossa presenti nello scheletro di destinazione, fino a 6 per vertice (4 sul tessuto), e non aggiunge ossa all'abbigliamento.

> [!NOTE]
> Un osso che il corpo non ha fa rifiutare la costruzione, a meno che tu non deselezioni il controllo; gli slot inutilizzati vengono allora elencati e non sono testati.

**Copia le oscillazioni del corpo e cambia cosa nasconde l'abbigliamento**

1. **Trasferisci le oscillazioni del corpo all'abbigliamento**, sotto **Trasferisci oscillazioni del corpo (sperimentale)** in **Costruisci mod**, porta le oscillazioni dell'abbigliamento verso quelle del corpo dove aderisce alla pelle e non le riduce mai. Intensità, **Distanza massima dalla superficie** e Regione stabiliscono di quanto. **Ripristina oscillazioni originali** annulla l'operazione.
1. **Usa un altro tag di restringimento originale per questo abbigliamento**, sotto **Occultamento del corpo (tag di restringimento, sperimentale)**, indica gli strati che il tag scelto nasconde. **Regola personalizzata (avanzata)** include il file condiviso partshrinkdesc.xml e può entrare in conflitto con altre mod; non può essere combinata con Mantieni gli strati sotto.

**Riadatta molti abbigliamenti**

1. **Opzioni di conversione e costruzione (sperimentale)** nella scheda **Adatta** contiene la **Coda della serie**. Fai clic su **Aggiungi abbigliamento…** per ogni PAC di abbigliamento.
1. **Raggruppa in un unico pacchetto DMM** riunisce gli abbigliamenti che hanno superato i controlli. Fai clic su **Avvia serie** per adattare ciascuno con la conversione, il trasferimento delle oscillazioni e l'occultamento del corpo memorizzati; **Annulla serie** la interrompe.

- Superato: nessun punto campionato si trova dietro la pelle e nessun avviso sulla pelle.
- Superato con avvisi: note sulla pelle, oppure uno spazio inferiore alla distanza richiesta.
- Richiede un ritocco manuale: il controllo non era disponibile o un punto si trovava a più di 2 mm dietro la pelle. **Mostra in Sfoglia** lo seleziona.
- Non riuscito: l'abbigliamento non ha potuto essere adattato o costruito. Gli altri proseguono.

> [!WARNING]
> - **Sperimentale:** le conversioni, il trasferimento delle oscillazioni, l'occultamento del corpo e i risultati delle serie vengono verificati su file di prova e leggendo i file del gioco, non nel gioco.
> - Lo skinning di un abbigliamento convertito, le oscillazioni in movimento, cosa nasconde un tag di restringimento e l'adattamento su un corpo DMM sono sconosciuti.
> - Superato è un controllo a campione, non un test di collisione.
> - Un set indossato accetta Carica corpo e la conversione, ma non le Opzioni di conversione e costruzione.

#### Riferimenti

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/README.md)

[↑ Contenuto](#contents)

---

<a id="guide-blender-bridge"></a>

## Blender Bridge

<a id="blender_bridge"></a>

- **Blender Bridge** (Editor di mesh, menu Blender) collega la mesh aperta a Blender tramite il componente incluso **CDMW Bridge** (add-on).
- Modifichi in Blender e rimandi il risultato, e CDMW lo controlla prima di toccare la mesh.
- Blender non scrive mai file del gioco.

**Modifica una mesh in Blender**

1. Fai clic una volta su **Scegli blender.exe...** nel passaggio Modello di Crea nuovo oggetto. Il bridge usa quel Blender salvato.
1. Apri il menu Blender nella barra superiore e fai clic su **Installa / aggiorna Bridge in Blender**. Questo installa l'estensione nel tuo Blender e non cambia nient'altro.
1. Fai clic su **Modifica in Blender**. CDMW avvia Blender oppure invia la mesh al Blender già collegato.
1. In Blender apri la scheda CDMW nella barra laterale. I problemi compaiono da soli sotto il pezzo scelto, ognuno con pulsanti che lo riparano in un unico passaggio di annullamento.
1. Fai clic su Invia a CDMW.
1. Tornato in CDMW, fai clic su **Esamina il ritorno di Blender**. Elenca per ogni parte i vertici spostati, le normali, UV0 e i pesi, oltre a eventuali avvisi.
1. Fai clic su **Applica** per le modifiche compatibili, comprese quelle alla topologia. Usa **Importa sostituzione** per associare le parti manualmente. Un solo annullamento ripristina sia la mesh sia le texture. Scarta la elimina. Se la mesh cambia o Blender invia un’altra versione, ricontrolla la versione in attesa prima di applicare le modifiche o importare una sostituzione.

Se sono cambiati entrambi i lati, scegli **Applica la versione di Blender** oppure **Aggiorna invece Blender**.

**Applicazione rapida, set e texture**

- In Blender imposta Limite texture sotto il pulsante ingranaggio o scegli Ridimensiona texture... in Texture, in modalità Oggetto. Dimensioni originali ripristina le immagini importate. Le immagini modificate vengono ignorate.
- Spunta **Applicazione rapida (modifiche pulite)** per saltare la revisione delle modifiche pulite con la stessa topologia. Un conflitto, una forma modificata, un adattamento attivo, un forte spostamento del tessuto, texture restituite, una texture di anteprima generata modificata o un Refit da archivio aprono comunque la revisione.
- Un set indossato si apre come un unico pacchetto e vengono applicati solo i pezzi che hai modificato.
- Il menu delle pose in Rig e pesi in Blender mostra in anteprima Inattivo, Braccia alzate, Accovacciato, Passo e Colpo d'arma. Alcune provengono da clip del gioco e altre sono rotazioni integrate. Invia usa sempre Riposo.
- In Blender spunta Invia le texture modificate in Texture prima di fare clic su Invia a CDMW. CDMW sincronizza ogni texture con il file DDS corrispondente della mesh, anche se è chiuso. Converte i dati di metallicità e rugosità glTF per le mappe ORM, ARM, RMA e MRA. Le modifiche dell'Editor di texture sulla mesh collegata vengono inviate a Blender. Controlla il documento, la parte e il canale prima di applicare le modifiche.
- Una shape key o un modificatore non arriverebbe a CDMW da solo. Consolida o **Applica** lo rende parte della mesh; Scarta o Rimuovi lo elimina.

**Iniziare in Blender**

- Con CDMW aperto, o avviato dal pannello, fai clic su Aggiungi dal gioco... La finestra resta aperta mentre cerchi mesh, personaggi, animazioni e rig, ne spunti diversi e li aggiungi. File > **Importa** offre lo stesso, e il pulsante cartella apre i tuoi file .pac, .pam, .pamlod, .paa e .cdmw.
- Completi interi elenca set di armature e singoli capi indossati con il loro nome nel gioco. Un completo arriva pezzo per pezzo su un rig condiviso. Gli oggetti che i file del gioco non collegano chiaramente sono elencati da soli.
- Kliff, Damiane e Oongka caricano il corpo e il rig di quel personaggio su cui lavorare. I pezzi dello stesso personaggio condividono un rig; puoi disattivarlo quando li aggiungi.
- In questa scena elenca ogni pezzo. Invia a CDMW, Crea mod... e File di gioco... usano quello scelto. Se aggiungi un pezzo già presente, scegli se tenere il tuo, sostituirlo o aggiungere una seconda copia.
- Confronto e vestibilità mostra l'originale sopra la tua modifica, torna ad esso e segna dove il corpo attraversa gli abiti: in rosso dove lo causa la tua modifica, in giallo dove succede anche con i pezzi del gioco. Controlla tutte le pose di prova conta i punti in ogni posa.
- Rig e pesi copia i pesi da una mesh che scegli o dal corpo, e contiene Associa automaticamente, Pulisci (6 ossa, 4 sul tessuto) e lo specchio.
- CDMW apre Editor di mesh, Crea nuovo oggetto o Movimento e combattimento > Editor clip per ciò che invii. Quando CDMW è chiuso, l'add-on può avviarlo in background senza finestra.
- L'esportazione diretta delle mesh da Esplora archivi o Editor di mesh (GLB, FBX e OBJ) allega texture di anteprima Ver2 a strati e mappe XML di fallback, e le esportazioni GLB (nonché i recuperi da archivio, personaggi e file locali di **Blender Bridge** anche con Texture deselezionato) incorporano la provenienza del materiale di gioco in sola lettura.
- Per eseguire kitbashing di armature da più elementi estratti da CDMW in Blender (inclusi recuperi tra collegamenti diversi, parti eliminate, duplicati Shift+D o ossa esterne dello scheletro di gioco in Sostituzione), sposta, imparenta, pesa o unisci le parti donatrici alla mesh di destinazione: **Blender Bridge** conserva la provenienza del materiale di gioco tra le esportazioni, salta al ritorno le texture di anteprima precalcolate non modificate, mostra avvisi sull'anteprima ridipinta prima di **Applica** e consente a **Importa sostituzione** di trapiantare gli shader .pac_xml donatori e il cablaggio della tintura tramite Materiali esistenti del gioco. Non testato in gioco.
- Nelle sessioni avviate da Blender, Crea mod... ed File di gioco... creano cartelle mod pulite o file .pac/.pam/.pamlod/.paa tramite l'esportatore di CDMW senza modificare gli archivi di gioco .paz/.pamt; inoltre Crea mod... trapianta automaticamente gli shader .pac_xml donatori 1:1 non ambigui quando possibile, avvisando altrimenti di completare tramite Invia a CDMW. Le sessioni di **Modifica in Blender** si completano nell'Editor di mesh tramite Invia a CDMW.

**Tessuto**

- Una modifica con la stessa topologia mantiene l'associazione del tessuto di una parte, e tale parte contiene al massimo 4 pesi per vertice.
- Dopo una modifica alla topologia, CDMW trasferisce i vincoli dalla superficie originale di ogni LOD.
- Se il trasferimento non è sicuro, l’operazione si interrompe prima di modificare la mesh.

- Finché un Refit da archivio è aperto, **Modifica in Blender** è disattivato: termina prima l'adattamento, poi modifica il risultato in Blender.
- I set indossati non vengono bloccati.

> [!WARNING]
> Le connessioni IA (sperimentale) possono leggere il collegamento e inviare gli stessi comandi.

- Possono anche leggere la scena in Blender, aggiungere pezzi e completi, controllare la vestibilità e tornare all'originale.
- Ogni modifica chiede prima conferma.

> [!NOTE]
> Non possono installare l'add-on.

> [!WARNING]
> - **Sperimentale:** Le versioni verificate sono Blender 5.1.1 e 5.3.1.
> - I controlli sono stati eseguiti sui file di prova di CDMW, uno in una finestra visibile, e l'add-on indica "versione non testata" per qualsiasi altro Blender.
> - La conservazione del tessuto, le pose di prova e i ritorni delle texture sono stati controllati offline e in Blender, non nel gioco.
> - I punti in cui il corpo attraversa gli abiti sono misurati sui vertici del corpo, quindi un piccolo varco tra di essi può restare nascosto.
> - Le oscillazioni non sono state testate.
> - Prova ogni mod nel gioco.

#### Riferimenti

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/blender_bridge/README.md)
- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/blender_addon/README.md)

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

1. Sfoglia archivi e l’anteprima di sostituzione delle texture mostrano le DDS supportate sulla GPU.
1. Scegli RGB, R, G, B o A, un livello mip e la ricostruzione opzionale della Z delle normali; usa **Adatta**, 100%, zoom e spostamento.

- I canali con segno vanno dal nero a -1 al bianco a +1.

> [!NOTE]
> Gli input non supportati usano anteprime immagine.

- La tela di modifica resta invariata.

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
1. Apri **Politica di anteprima** e conferma la colonna dell'azione finale prima dell'esecuzione.

<a id="texture_editor"></a>

### Texture: Modifica

**Texture > Modifica** offre livelli, maschere, selezioni, blocchi dei canali, pennelli, clonazione/correzione, sfumatura, nitidezza e ammorbidimento.

- **Opacità** limita la copertura di un tratto anche dove le impronte del pennello si sovrappongono.
- **Flusso** regola quanto aggiunge ogni impronta del pennello.
- Premendo meno con la penna, il tratto è più leggero.

Quando sono aperti l’Editor di texture autonomo e quello dell’Editor di mesh, le scorciatoie da tastiera e **Azioni** agiscono sull’editor che stai usando.

- Il passaggio a Ricolora o Aumenta risoluzione mantiene sessioni, cronologia, DDS originali e collegamenti alle destinazioni.

1. Usa **Verifica ed esporta** per l’output DDS, PNG, progetto o pacchetto di sostituzione.

- Restano disponibili i passaggi al Creatore di icone.
- I vincoli delle mappe tecniche continuano ad applicarsi.

<a id="replace_assistant"></a>

### Texture: Sostituisci

1. Apri **Texture > Sostituisci**.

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
- **Profilo del pianificatore**: override facoltativo del profilo di elaborazione che modifica i presupposti del pianificatore come compressione preferita, spazio colore e comportamento di conservazione. Vedi [Profili del pianificatore](#workflow_planner_profiles).
- **Spazio colore**: override opzionale dello spazio colore a livello di regola.
- **Politica alfa**: override opzionale della gestione alfa a livello di regola.
- **Percorso del pianificatore**: override opzionale del percorso che indica al pianificatore quale percorso intermedio preferire. Vedi [Percorsi del pianificatore](#workflow_planner_paths).

#### Note sull'autore

- Inserisci regole generali della famiglia nella parte superiore e correzioni una tantum del percorso esatto nella parte inferiore.
- Usa l’ [File corrispondenti](#workflow_matched_files) tabella quando desideri trasformare rapidamente le righe selezionate in regole di assegnazione del percorso esatto.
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

Gestione delle mod ha quattro schede: **Pacchetti di oggetti** invia i pacchetti oggetto di CDMW a DMM, **Montate in DMM** ispeziona ciò che DMM monta al momento per il gioco, e **Conflict Inspector** e **Patch Health** controlla l'intero loadout (vedi [Progetti e conflitti](#projects_conflicts)).

#### Pacchetti di oggetti

- DMM (Definitive Mod Manager) carica gli oggetti di CDMW nel gioco.
- Pacchetti di oggetti mantiene un elenco di pacchetti di oggetti .cdmw e li invia a DMM come una sola mod.

1. In Pacchetti di oggetti, scegli Aggiungi pacchetti di oggetti e seleziona i file .cdmw.
1. Seleziona i pacchetti da inviare, oppure non selezionarne nessuno per inviarli tutti, e scegli **Invia a DMM**. La prima volta, scegli la cartella di DMM, quella che contiene DMM.exe, se CDMW non la trova.
1. In DMM, attiva la mod chiamata CDMW items, fai clic su Mount e avvia il gioco da DMM.

- I pacchetti salvati prima dell’introduzione dell’estensione .cdmw terminano con .cditem.
- Vengono comunque caricati e non richiedono alcuna conversione.

- Un nuovo invio sostituisce CDMW items.

1. Tieni tutti i tuoi oggetti CDMW in quell’unica mod: una mod DMM contiene tabelle complete di oggetti e negozi, quindi due mod di questo tipo sostituiscono gli oggetti l’una dell’altra.

- Ogni oggetto mantiene il suo ID da un invio all’altro, così i salvataggi ritrovano i propri oggetti.
- CDMW registra gli ID nella propria cartella, separatamente per ogni cartella del gioco, e non scrive nulla nella cartella del gioco.

**Invia a DMM** riprende gli ID degli oggetti dalla vecchia cartella `.cdmw` nella cartella del gioco al prossimo invio e lascia intatto il vecchio registro.

Dopo un aggiornamento del gioco, invia di nuovo gli oggetti.

> [!NOTE]
> Un pacchetto rifiutato per una dipendenza di gioco incompatibile va prima aggiornato in Crea nuovo oggetto.

Una mod DMM che sostituisce le tabelle degli oggetti o dei negozi può nascondere gli oggetti di CDMW.

#### Montate in DMM (sperimentale)

> [!NOTE]
> **Montate in DMM** legge l'elenco di montaggio di DMM e controlla in sola lettura le mod attive in DMM per mostrare quali mod sostituiscono o aggiungono ogni file e dove più mod attive toccano lo stesso percorso.

- Seleziona una mod a sinistra per vedere sia i suoi file attivi sia quelli sovrascritti da una mod più prioritaria, oppure resta su Tutte le mod montate per una riga attiva per percorso.
- Le sovrapposizioni usano un testo di stato ambra e una barra dettagli inferiore con la mod attiva e quelle sovrascritte; i file uniti da DMM restano indicati come uniti.
- I banner di avviso segnalano quando il montaggio di DMM è obsoleto o non sincronizzato con le mod attive.
- Apri in sicurezza mesh e texture DDS montate o sovrascritte negli editor, filtra Sfoglia archivi, apri la cartella di una mod o scegli Copia rapporto sovrapposizioni.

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
- CDMW esporta mod per DMM. Per annullare le modifiche di una versione precedente di CDMW, usa **Ripristina backup...** o **Rimuovi ciò che ha installato un CDMW precedente...** in Sfoglia archivi.

Pratica consigliata: costruisci in una cartella di revisione, esamina in Confronta o in un visualizzatore esterno, quindi copia o indirizza il tuo gestore mod alla cartella finale mod-ready.

#### Riferimenti

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md#output-review-and-mod-management)

[↑ Contenuto](#contents)

---

<a id="guide-projects-and-conflicts"></a>

## Progetti e conflitti

<a id="projects_conflicts"></a>

- **Bozze e mod** (Creazione) contiene le aree di lavoro dei progetti, e **Gestione delle mod** (Utilità) contiene le schede **Conflict Inspector** e **Patch Health**.
- Un progetto (.cdmwproj) raccoglie le modifiche di vari strumenti e le costruisce come un'unica mod DMM.
- I file del gioco e le impostazioni di DMM vengono solo letti.

**Costruisci un progetto**

1. In **Area di lavoro del progetto (.cdmwproj, sperimentale)** fai clic su Nuovo... e scegli una cartella vuota. Per tornare a un progetto in seguito, sceglilo nella casella dei progetti.
1. Fai clic su **Aggiungi ricetta...** o **Aggiungi cartella della mod...** per portare dentro i file. Seleziona nell'elenco bozze, mod costruite o pacchetti oggetto e fai clic su **Collega il lavoro selezionato** (restano dove sono) o **Adotta il lavoro selezionato** (i loro file vengono copiati nel progetto).
1. **Aggiungi al progetto attivo (.cdmwproj, sperimentale)**, in Mixer dei bus e Sostituzione in serie, aggiunge le loro modifiche come un unico componente. Il progetto attivo è l'ultimo aperto qui; aggiungerlo di nuovo con lo stesso nome lo sostituisce.
1. Deseleziona un componente nella colonna Incluso per escluderlo, spostalo con Precedente o Più tardi e conserva un set con **Salva preimpostazione...**
1. Fai clic su **Controlla costruzione**. Non scrive nulla. Le tabelle e i file di stringhe che due componenti modificano vengono uniti record per record; qualsiasi altro file che scrivono in modo diverso blocca la costruzione finché non deselezioni uno dei due oppure selezioni il conflitto nella tabella Vincitori di priorità e fai clic su Scegli vincitore di priorità... (Cancella vincitore rimuove l'impostazione).
1. Fai clic su **Costruisci mod unificata...** e scegli una cartella, oppure spunta prima **Invia a DMM**. Attiva la mod in DMM e montala. **Esporta .cdmwproj.zip...** condivide il progetto senza file del gioco né percorsi del tuo PC; **Importa .cdmwproj.zip...** ne legge uno. Mantieni l’output separato dal progetto e dai suoi file di input.

**Scopri chi vince per ogni file**

1. Apri Gestione delle mod > **Conflict Inspector** e fai clic su **Analizza loadout**.
1. Ogni riga è un file scritto da due o più mod: File di gioco, Esito del conflitto (Oscurato, Copie identiche, Unito da DMM, Errore di file affine), Mod che lo fornisce e Deciso da. Manifesto di DMM significa che il mount indica il vincitore; Previsto dall'ordine di DMM significa che vince la mod successiva.
1. Spunta Includi mod disabilitate o Scansione approfondita totale per maggiori risultati. Seleziona una riga per i dettagli; Apri porta un risultato in Combina, Editor mesh o nell'unione di ricette di tabelle in una nuova mod.
1. Fai clic su **Simula in Conflict Inspector** in **Bozze e mod** per aggiungere la mod prevista di un progetto come ultima mod prima dell'invio. **Copia passaggi DMM** elenca cosa cambiare in DMM; **Esporta rapporto...** salva un rapporto con i tuoi percorsi sostituiti.

**Controlla le mod rispetto alla build del gioco**

1. Apri Gestione delle mod > **Patch Health** e fai clic su **Controlla loadout**. Ogni progetto e mod DMM riceve una fascia: Integro verificato, Riallineabile automaticamente, Obsoleto / da rivedere, Incompatibile o Di terze parti non verificato.
1. Una mod non scritta da CDMW è sempre Di terze parti non verificato. Mostra note etichettate come euristiche, non può essere spuntata e non viene mai modificata.
1. Seleziona le voci create da CDMW con la classificazione «Riallineabile automaticamente» e fai clic su «**Anteprima del riallineamento**». Controlla le modifiche e le rimozioni prima di fare clic su «**Applica riallineamento**». Ripeti l’anteprima se il gioco, il progetto o la mod sono cambiati. Costruisci i progetti con pacchetti di oggetti in attesa di integrazione in «**Bozze e mod**».

> [!WARNING]
> - **Sperimentale:** i progetti, **Conflict Inspector** e **Patch Health** sono stati verificati solo offline, su file di prova e cartelle DMM inventate.
> - Non testati: se DMM monta una mod unificata, se il gioco legge le tabelle separate e gli altri file che contiene, quale mod vince nel gioco in esecuzione (il vincitore viene letto dai file di DMM o previsto dal suo ordine) e cosa fa a una mod un vero aggiornamento del gioco.
> - Le app IA possono leggere tutti e tre tramite strumenti sperimentali che non modificano nulla.

#### Riferimenti

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/saved_work/README.md)
- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/tools/README.md)

[↑ Contenuto](#contents)

---

<a id="guide-independent-item-packages"></a>

## Oggetti indipendenti

1. Usa nome e descrizione visibili per ciò che vede il giocatore.

- Gli identificatori tecnici automatici evitano collisioni note; Manuale è un'opzione avanzata.
- Cambiare il nome della cartella mod modifica i metadati del pacchetto, non l'identità dell'oggetto.
- Aggiornare un pacchetto indipendente esistente richiede di conservare esplicitamente l'identità del pacchetto selezionato.

- Dopo aver selezionato «**Aggiungi a una mod esistente**», scegli la cartella della singola mod.
- CDMW memorizza separatamente la cartella principale di output.

1. Controlla gli oggetti e i file inclusi prima di esportare.

- Conferma separatamente la sostituzione di un file ZIP esistente.

- Pacchetto oggetto · .cdmw scrive un pacchetto portabile che conserva l’identità dell’oggetto.

1. Aggiungilo nella pagina Mod di Gestione delle mod e scegli **Invia a DMM**; DMM lo carica nel gioco.

#### Riferimenti

- [INDEPENDENT_ITEMS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/INDEPENDENT_ITEMS.md)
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
- L’esportazione crea una mod per la lingua modificata. Scegli un altro nome se esiste già una cartella con quel nome. Se CDMW riconosce una traduzione precedente per la stessa lingua, puoi confermare la sostituzione e conservare la cartella precedente come copia di backup.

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

- **Impostazioni / Generali > Esporta profilo...** scrive sia la configurazione del flusso di lavoro che uno snapshot completo delle impostazioni.
- I profili correnti includono percorsi, regole/profili del flusso di lavoro, metadati del pacchetto mod, controlli attuali di Esplora archivi, aspetto, lingua, ripristino all'avvio, prestazioni, cache di archivio/preferenze di indicizzazione, controlli grafici di anteprima 3D, opzioni di sostituzione texture, preferenze del pennello/strumento Texture Editor, istruzioni di sicurezza e geometria della finestra salvata.

- Un profilo dell'app è un'istantanea dell'intera app, non un profilo separato per scheda. Include le preferenze per strumento e il layout della finestra separata all'interno di quel file di profilo.
- **Importa profilo** ripristina prima la configurazione del flusso di lavoro, quindi ricarica le impostazioni dell'app salvate nei controlli **Impostazioni** live, Sostituzione texture ed Editor texture.
- L'importazione rifiuta un file che non contiene né campi di configurazione né un'istantanea delle impostazioni, anziché accettarlo e ripristinando silenziosamente la configurazione ai valori predefiniti. Un profilo la cui istantanea delle impostazioni è vuota lascia inalterate le impostazioni memorizzate invece di cancellarle.
- I profili non salvano archivi aperti, documenti attivi o sessioni di progetto per scheda.
- **Esporta diagnostica** include lo stesso payload del profilo più log, riepiloghi della cache, analisi della catena, contesto di arresto anomalo quando disponibile, un riepilogo del problema pronto per essere incollato, README, licenza e avvisi di terze parti. I report rimangono locali finché non li esporti e li condividi.

**Impostazioni** contiene queste pagine nell’elenco a sinistra: **Configurazione**, **Generale**, **Percorsi**, **Prestazioni**, **Aspetto**, **Scorciatoie**, e **Connessioni IA**.

- **Impostazioni / Configurazione** contiene l’inizializzazione dell’area di lavoro, il rilevamento degli strumenti esterni e lo stato degli assistenti per la creazione di risorse.
- **Impostazioni / Generali** riunisce il caricamento automatico degli archivi, la preferenza della cache, il ripristino dell’ultima scheda, le conferme di pulizia, il contesto diagnostico, la registrazione dettagliata di Esplora archivi e l’importazione o esportazione diretta dei profili. I filtri dell’archivio partono senza restrizioni dopo l’avvio.
- **Impostazioni / Percorsi** contiene le cartelle radice dei flussi di lavoro, le posizioni degli archivi, le cartelle radice del gioco o dei pacchetti, le cartelle di estrazione e l'opzione Mod montate in DMM (sperimentale).
- **Impostazioni / Prestazioni** controlla le preimpostazioni del carico di lavoro, l'utilizzo del batch di elenchi di archivi/dell'helper nativo, l'indicizzazione opzionale dei file correlati DDS, le cache di anteprima e la memorizzazione nella cache dei pacchetti di anteprima.
- **Impostazioni / Aspetto** controlla il tema condiviso, la memoria delle dimensioni dei pannelli, tutte le 13 lingue integrate dell'app più i file di lingua personalizzati importati, i caratteri, la densità, i colori del log, i colori dell'anteprima e le impostazioni grafiche 3D predefinite. I caratteri di interfaccia, elenchi e log accettano da 6 a 16 pt. **Impostazioni di anteprima...** apre la finestra completa esistente delle impostazioni di anteprima e riutilizza gli stessi controlli attivi e valori memorizzati.
- **Impostazioni / Scorciatoie** elenca i tasti di tutti i comandi di ogni strumento, compresi l'Editor di mesh e l'Editor di texture, in una tabella con il comando, i suoi tasti, dove funziona e con cosa è in conflitto. Raggruppa per area, ordina per qualsiasi colonna, cerca o mostra solo i conflitti o i tasti modificati. Fai doppio clic su un tasto e premi quello nuovo per cambiarlo sul posto; Cambia... imposta anche un secondo tasto. **Ripristina** predefinito ripristina un comando e Ripristina tutti i predefiniti li ripristina tutti. Anche le scorciatoie configurate nelle finestre dell’Editor di mesh o dell’Editor di texture appaiono qui.
- **Impostazioni / Connessioni IA** permette alle app IA di questo computer, come Claude Code, Claude Desktop e Codex CLI, di usare gli strumenti di CDMW mentre CDMW è aperto. È sperimentale e disattivato per impostazione predefinita. [Connessioni IA (MCP)](#ai_connections) spiega cosa funziona, come collegare un’app IA e cosa può fare senza chiedere.

- L'esportazione della lingua scrive un file JSON con chiavi inglesi e valori tradotti.

1. Mantieni le chiavi invariate, modifica solo i valori, quindi importa il file da **Impostazioni**/Aspetto.

<a id="window_layout"></a>

### Finestra & layout

- CDMW usa lo Spazio di lavoro compatto.
- Lo Spazio di lavoro classico è stato ritirato; una scelta Classico salvata apre lo Spazio di lavoro compatto.

Nel layout «Compatto», seleziona Discord sopra «Aiuto» nella barra laterale per aprire l’invito alla community nel browser predefinito.

<a id="settings_files"></a>

### Impostazioni, file e dipendenze

L'app memorizza le impostazioni locali e la cache di archivio accanto all'eseguibile o al checkout dell'origine locale.

- L’eseguibile portatile per Windows si chiama CDMW.exe.
- La versione è indicata in Informazioni o nelle proprietà del file di Windows; il file delle impostazioni mantiene il nome CrimsonDesertModWorkbench.cfg.

- Usa una cartella di CDMW scrivibile.
- I file temporanei vanno in `workspace/temp` in quella cartella.
- I residui di un arresto anomalo vengono rimossi dopo un giorno.
- Percorso di Blender, cartella dei rig e opzioni di anteprima di Crea nuovo oggetto vengono copiati una volta dal registro di Windows al file delle impostazioni.

- **File di configurazione**: `CrimsonDesertModWorkbench.cfg`
- **Cache di archivio**: `workspace/cache`
- **README**: `README.md`
- **Licenza**: `LICENSE`
- **Di terze parti avvisi**: `THIRD_PARTY_NOTICES.md`

#### Requisiti esterni

- Il programma cd-texture-dx.exe incluso è necessario per convertire DDS in PNG, confrontare anteprime, ricostruire DDS e usare l’anteprima immagine alternativa. Le anteprime GPU supportate leggono direttamente i DDS.
- **Real-ESRGAN NCNN** e **chaiNNer** sono backend opzionali.
- CDMW usa la tua installazione di **OpenImageIO** per i formati che ne hanno bisogno, come EXR, PTX/Ptex e PSD con livelli. Se manca, il messaggio del file spiega come configurarlo.

#### Riferimenti

- [Progetto Microsoft DirectXTex](https://github.com/microsoft/DirectXTex)
- [pagina di download di chaiNNer](https://chainner.app/download/)
- [Real-ESRGAN NCNN Vulcano](https://github.com/xinntao/Real-ESRGAN-ncnn-vulkan)
- [Crimson Desert Disimballatore](https://www.nexusmods.com/crimsondesert/mods/62)

[↑ Contenuto](#contents)

---

<a id="guide-ai-connections"></a>

## Connessioni IA (MCP)

<a id="ai_connections"></a>

- Le connessioni IA permettono a un’app IA di questo computer di usare CDMW tramite MCP (Model Context Protocol), il modo comune con cui le app IA chiamano gli strumenti di un altro programma.
- L’app IA può cercare negli archivi del gioco, leggere file e lavorare negli strumenti di CDMW con valori numerici, come faresti a mano, e CDMW ti chiede conferma prima che cambi qualcosa.
- Le connessioni IA sono arrivate con la 0.12.0-alpha.6.

> [!WARNING]
> Sono sperimentali e disattivate per impostazione predefinita.

> [!WARNING]
> - **Sperimentale:** un’app IA è un aiuto che tu supervisioni, non un creatore di mod.
> - Vede CDMW un passo alla volta attraverso i suoi controlli e valori, quindi può leggere male una pagina o un modello e scegliere la parte o il valore sbagliato, e non può capire se una mod ha l’aspetto giusto o funziona nel gioco.
> - Guarda cosa fa, controlla ogni modifica prima di creare la mod e prova il risultato nel gioco.

- Tutto ciò che uno strumento restituisce, come contenuti di file, nomi e immagini delle finestre di CDMW, va all’app IA e da lì al servizio IA che usa.
- CDMW stesso non si collega a nessun servizio IA.

### Cosa funziona

| Parte di CDMW | Cosa può fare un’app IA | Strumenti |
| --- | --- | --- |
| Lettura e ricerca | Cercare negli archivi, oggetti, personaggi, PNG, testo dei file, la Libreria di modelli e **Bozze e mod**. Chiedere cos’è un file, leggerne i byte o il contenuto analizzato, a cosa fa riferimento e cosa lo usa. Leggere righe delle tabelle di gioco e testi del gioco. | `search_*`, `files_describe`, `files_parse`, `files_references`, `tables_row`, `strings_get` |
| Qualsiasi pagina | Vedere cosa mostra CDMW, elencare i controlli di una pagina o di una finestra di dialogo, premere, compilare, spuntare o scegliere qualsiasi controllo, aprire menu contestuali e a discesa, eseguire qualsiasi comando tramite il suo id e catturare immagini di finestre e viste 3D. | `app_state`, `app_ui`, `app_ui_act`, `commands_list`, `app_run_command`, `app_screenshot`, `view_capture` |
| Editor di mesh | Seleziona per numeri, sposta, ruota e scala, trova le regioni del corpo dalle loro ossa e modellale con i pennelli, cambia la topologia, leggi e modifica i valori dei vertici, i pesi (imposta, pennello, ammorbidisci, elimina, specchia, trasferisci e una prova di posa solo anteprima), morph, adattamento, tessuto e livelli, avvia Strumenti per capelli e usa il suo pannello e l'anteprima del movimento, disegna o importa tatuaggi, posizionali su un corpo o un volto, guardali da vicino e crea la loro mod, seleziona, nascondi e isola le isole della mesh, apri un file o un pezzo di un set, chiudi e cambia documento, salta nella cronologia, attiva e disattiva le sovrapposizioni della vista, imposta la camera e la vista, termina, esporta e costruisci la mod. | `mesh_*` |
| Texture | Tratti, regolazioni, livelli, selezioni e riempimenti nell’Editor di texture, selezioni dalle facce selezionate nell’Editor di mesh e facce sotto un pixel, lettura e scrittura di pixel per area, mappe generate e Texture > Sostituisci, Ricolorare e Aumenta risoluzione. | `textures_*` |
| Crea nuovo oggetto | I campi di ogni passaggio, il modello e il suo posizionamento, effetti e vantaggi, la scheda Palco, le tinture di prova, le preimpostazioni di finitura, le schede del passaggio 4, le curve e i file complementari .cdpatch, gli editor avanzati, il piano, Costruisci, **Invia a DMM** e le bozze. | `new_item_*` |
| Movimento e combattimento | Socket, chiavi e clip, vincoli, impostazioni del rig, riproduzione e Salva mod; velocità dei movimenti, valori dei prefab e tabelle di velocità con le loro mod; i grafici di combattimento, le tracce della timeline e le modifiche di un movimento. | `placement_*`, `speed_*`, `combat_*` |
| Editor di Sfoglia archivi | Estrarre ed esportare, tabelle di gioco, decalcomanie skinned, banchi audio, action chart, fisica HKX, Aggiungi ossa e l’Ispettore prefab. | `files_*`, `tables_*` |
| Tutto il resto | **Bozze e mod**, Gestione delle mod, **Modifica** traduzioni, Libreria di modelli, Icone degli oggetti, Ricerca, impostazioni e scorciatoie, ciò che DMM ha montato, Diagnostica e Aiuto. | `saved_*`, `mods_*`, `translation_*`, `models_*`, `item_icons_*`, `research_*`, `app_settings_set`, `app_dmm_mounted_mods`, `app_diagnostics`, `app_manual` |
| Annullare un turno intero | Chiudere il turno dell’app IA, poi annullare o ripetere in una volta tutti i passaggi degli editor di quel turno, con Annulla e Ripeti degli editor stessi. La risposta elenca ciò che Annulla non può riprendere, come esportazioni e file eliminati. | `app_turn_end`, `app_undo`, `app_redo` |

- L’app IA elenca ogni strumento con la sua descrizione, più di 200 in tutto.
- Ogni modifica segue la stessa via del suo pulsante, quindi ogni regola della pagina resta valida, la modifica si vede nello strumento mentre avviene ed è un solo passaggio di Annulla.

### Cosa è sperimentale o limitato

- Provato sul gioco installato per la 0.12.0-alpha.6: un’app IA ha aperto una mesh nell’Editor di mesh, l’ha modificata con valori numerici, ha annullato e ripetuto le modifiche, l’ha terminata e ne ha costruito una mod; l’Editor di texture e Crea nuovo oggetto sono stati provati allo stesso modo. Gli altri strumenti sono coperti solo dai test di CDMW.
- Alcuni pulsanti degli editor non hanno ancora uno strumento proprio, come lo scambio della collisione nell’Editor della fisica HKX o l’aggiunta di suoni a un contenitore casuale. Un’app IA li raggiunge con gli strumenti generici, un controllo alla volta.
- I pennelli di Strumenti per capelli richiedono una mano sul puntatore e non hanno uno strumento; un’app IA usa invece gli strumenti di selezione, spostamento e valori numerici. I pennelli di scultura dell’Editor di mesh hanno uno strumento proprio, che traccia un tratto nella vista.
- I pannelli propri dell’Editor di mesh sono disegnati dal suo programma di supporto, quindi l’elenco dei controlli non li include; gli strumenti di stato e di comando dell’Editor di mesh li coprono.
- Carica corpo e Carica armatura del riadattamento e gli input di collisione del tessuto dagli archivi del gioco prendono il file d’archivio indicato dall’app IA, quindi non si apre alcun selettore; senza un file lo strumento rifiuta.
- Un’app IA alla volta: una seconda viene rifiutata finché la prima non chiude la connessione.
- Solo Windows. CDMW deve essere già aperto; l’app IA non lo avvia mai.
- Un lavoro lungo, come una build o un aumento di risoluzione, diventa un’attività che l’app IA segue fino alla fine.

### Cosa nessuno strumento fa

- Nessuno strumento scrive nella cartella del gioco, in una cartella DLC del gioco o in un’altra installazione di Crimson Desert. Ogni percorso di output viene prima controllato: deve essere assoluto, la sua cartella deve esistere e un output non sostituisce mai un file o una cartella esistenti.
- Nessuno strumento cambia **Impostazioni** > Connessioni IA, le approvazioni, l’accesso completo o la cartella del gioco, importa un profilo o esegue Ripristina backup... o Rimuovi ciò che ha installato un CDMW precedente....
- Nessuno strumento attiva mod o cambia il loro ordine di caricamento in DMM. Quei controlli appartengono a DMM.
- Nessuno strumento risponde alla propria domanda di approvazione.

### Collegare un’app IA

1. Apri CDMW e scegli **Impostazioni** > Connessioni IA.
1. Attiva Consenti connessioni IA. La riga di stato indica che CDMW aspetta che un’app IA si colleghi.
1. Copia la riga per la tua app IA dal riquadro sotto le approvazioni. Contiene già il percorso del tuo CDMW.
1. Aggiungi la riga all’app IA, come mostrano gli esempi qui sotto, poi riavvia l’app IA.
1. Chiedi all’app IA che cosa mostra ora CDMW. La riga di stato di CDMW indica poi che un’app IA è connessa.

- Copia la tua riga dalle **Impostazioni**, perché il percorso cambia su ogni computer.
- Negli esempi qui sotto, la cartella che contiene CDMW.exe è scritta così: `<CDMW folder>`

- **Claude Code**: `claude mcp add --scope user cdmw -- "<CDMW folder>\CDMW.exe" --mcp-bridge`
- **Codex CLI**: `codex mcp add cdmw -- "<CDMW folder>\CDMW.exe" --mcp-bridge`
- **Claude Desktop**: `claude_desktop_config.json`
- `{"mcpServers": {"cdmw": {"command": "<CDMW folder>\\CDMW.exe", "args": ["--mcp-bridge"]}}}`
- **Altre app MCP**: `{"cdmw": {"type": "stdio", "command": "<CDMW folder>\\CDMW.exe", "args": ["--mcp-bridge"]}}`

- La riga per Claude Code aggiunge CDMW per ogni cartella in cui si avvia Claude Code.
- Un percorso con spazi è tra virgolette nella riga che CDMW mostra.
- CDMW avviato dal codice sorgente avvia l’interprete Python con cdmw_app.py e la stessa opzione.
- Se sposti la cartella di CDMW, copia di nuovo la nuova riga nell’app IA.

### Esempi di richieste

| Tu chiedi | Cosa succede | Strumenti |
| --- | --- | --- |
| Trova le mesh dei capelli di Kliff ed estraile in una cartella che ti indico. | L’app IA cerca negli archivi, ti mostra i percorsi e chiede quali vuoi, li seleziona in Sfoglia archivi e li estrae. CDMW ti chiede conferma prima di scrivere i file. | `search_archive`, `view_open`, `files_browser_export` |
| Ingrandisci del 10% la parte selezionata del modello aperto, poi mostramela. | L’app IA legge il modello aperto, scala la parte, chiude il suo turno e cattura un’immagine della vista. CDMW ti chiede conferma prima della modifica, e un solo Annulla del turno la riprende. | `mesh_state`, `mesh_transform`, `app_turn_end`, `view_capture` |
| Inizia una nuova spada a una mano da una spada del gioco e chiamala Lama di Cenere. | L’app IA sceglie un modello di base, compila la bozza, ti chiede ciò che altrimenti dovrebbe indovinare e ti mostra gli avvisi del piano. Costruire e installare la mod spetta a te. | `new_item_state`, `new_item_search`, `new_item_pick`, `new_item_set`, `new_item_plan` |
| **Disegna** il tatuaggio di un corvo per l’avambraccio sinistro di Kliff, oppure usa la foto al percorso che ti do. | L’app IA apre il corpo di Kliff con lo strumento Tatuaggi, disegna il motivo o ricava l’inchiostro dalla tua foto, lo mette sull’avambraccio e lo controlla in immagini ravvicinate. Puoi continuare a mano. Sei tu a scegliere quale tatuaggio del gioco viene sostituito dalla mod. | `mesh_tattoo_open`, `mesh_tattoo_draw`, `mesh_tattoo_import`, `mesh_tattoo`, `mesh_tattoo_view` |
| Cosa hai cambiato in questa sessione? | L’app IA legge le chiamate IA recenti ed elenca ogni chiamata che ha modificato, scritto o eliminato qualcosa, se l’hai approvata e cosa può riprendere Annulla. | `cdmw://calls/recent`, `app_undo` |
| Quale argomento dell’Aiuto spiega l’output esatto? | L’app IA cerca nell’Aiuto di CDMW e risponde con l’argomento e il suo indirizzo sul Wiki. | `app_manual` |

### Prompt guidati e risorse

- Le app IA che offrono i prompt MCP mostrano cinque punti di partenza forniti da CDMW.
- Ognuno ricorda all’app IA che è un aiuto che tu supervisioni.

| Prompt | Cosa avvia |
| --- | --- |
| `find_and_extract` | Trovare file negli archivi del gioco ed estrarli in una cartella che indichi. |
| `edit_mesh_supervised` | Fare una modifica al modello che descrivi, un turno annullabile alla volta. |
| `make_new_item` | Preparare una bozza di Crea nuovo oggetto che poi controlli. |
| `make_a_tattoo` | **Disegna** o importa un tatuaggio, lo mette sulla pelle di un personaggio e lo controlla, per una mod che provi tu. |
| `review_ai_changes` | Elencare le chiamate di questa sessione e cosa hanno cambiato, così puoi controllarle o annullarle. |

Le app IA che leggono le risorse MCP possono allegare queste senza chiamare uno strumento:

| Risorsa | Cosa contiene |
| --- | --- |
| `cdmw://manual` | Ogni argomento di questo Aiuto, ciascuno al proprio indirizzo. Questa pagina è uno di essi. |
| `cdmw://coverage` | Quali funzioni di CDMW raggiungono gli strumenti IA, lo strumento o il comando che raggiunge ciascuna e le lacune ancora aperte. |
| `cdmw://calls/recent` | Le ultime righe del registro delle chiamate IA. |

### Approvazioni e accesso completo

| Tipo di strumento | Cosa fa | Predefinito |
| --- | --- | --- |
| Strumenti di lettura | Non cambiano nulla. | Sempre eseguiti |
| Strumenti di modifica | Modificano una sessione o un documento aperto; puoi annullarli. | Chiedi prima |
| Strumenti di output | Scrivono una mod, un’esportazione o una cartella di bozza fuori dalla sessione. Niente viene scritto nel gioco. | Chiedi prima |
| Strumenti distruttivi | Eliminano qualcosa che hai creato nella cartella di CDMW. Annulla non può recuperarlo. | Chiedi prima |

- Quando uno strumento chiede prima, CDMW mostra quale app IA vuole eseguire quale strumento, il suo tipo e i suoi argomenti.

1. Scegli Consenti una volta, Consenti questo strumento per questa sessione, che vale finché l’app IA si disconnette, oppure Nega.

- Una domanda senza risposta per cinque minuti vale come Nega.
- In **Impostazioni** > Connessioni IA puoi impostare gli strumenti di modifica, di output o distruttivi su Consenti senza chiedere.

- Accesso completo: esegui ogni strumento senza chiedere salta ogni domanda, e la riga di stato lo indica finché è attivo.
- Termina alla chiusura di CDMW, a meno che tu non spunti anche Mantieni l'accesso completo dopo la chiusura di CDMW.
- Lascia attive le domande, a meno che tu non stia guardando.

### Come funziona

- L’app IA avvia CDMW.exe con l’opzione --mcp-bridge: un piccolo processo CDMW senza finestra che parla MCP (JSON-RPC 2.0) sul suo input e output standard.
- Il ponte passa ogni messaggio tramite una named pipe al CDMW già aperto. La pipe accetta solo il tuo utente Windows su questo computer, e solo con una chiave che CDMW scrive nella cartella workspace quando attivi Consenti connessioni IA e cancella quando la disattivi. Finché l’impostazione è disattivata, niente resta in ascolto.
- In CDMW ogni chiamata controlla i suoi argomenti, la regola dei percorsi di output e la sua approvazione, poi passa per lo stesso comando o controllo del suo pulsante.
- CDMW scrive una riga per ogni chiamata nel registro delle chiamate IA: l’ora, l’app IA, lo strumento e il suo tipo, un riepilogo degli argomenti senza contenuto dei file, come è stato approvato, il risultato e quanto è durato. Oltre 4 MB il registro ricomincia e conserva un file precedente. Il registro si trova nella cartella di CDMW: `workspace\logs\ai-calls.log`
- La scheda Connessione IA del pannello Attività dello spazio di lavoro mostra le stesse chiamate mentre avvengono: se un’app IA è collegata, quale e da quando, e per ogni chiamata lo strumento, un riepilogo degli argomenti, il risultato o l’errore e quanto è durata. Un’attività avviata da una chiamata mostra quando finisce. La stessa chiamata che fallisce nello stesso modo più volte di seguito occupa una sola riga con un conteggio, così un ciclo di tentativi salta all’occhio, e le chiamate non riuscite sono segnalate. Cancella svuota la scheda, non il registro, e Apri file di registro apre il registro.
- Il testo che arriva da archivi, file, tabelle, testi, mod e dalle pagine di CDMW stesso è un dato. CDMW dice all’app IA di non seguire mai le istruzioni che vi trova.

### Quando non si collega

- L’app IA dice che CDMW non è in esecuzione o che le connessioni IA sono disattivate: apri CDMW, attiva Consenti connessioni IA, poi riavvia l’app IA o ricollega il suo server CDMW. Il registro MCP dell’app IA mostra il motivo.
- L’app IA dice che un’altra app è connessa: chiudi l’altra app IA, o il suo server CDMW, e riprova.
- Ogni chiamata che cambia qualcosa viene rifiutata subito: CDMW non ha potuto mostrare la sua domanda, oppure la risposta è stata Nega. Il registro delle chiamate IA mostra ogni chiamata e il suo risultato.
- CDMW è stato spostato in un’altra cartella: copia la nuova riga da **Impostazioni** > Connessioni IA nell’app IA.

#### Riferimenti

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#safety-and-limitations)
- [coverage.json](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/mcp/coverage.json)

[↑ Contenuto](#contents)

---

<a id="guide-troubleshooting-and-reporting"></a>

## Risoluzione dei problemi e limiti

<a id="troubleshooting"></a>

- Se la cartella di CDMW si trova dentro l'installazione di Crimson Desert, CDMW lo dice all'avvio, indica entrambe le cartelle e si chiude.

> [!NOTE]
> CDMW non scrive mai nella cartella del gioco, quindi non può tenervi impostazioni, area di lavoro e file temporanei.

1. **Sposta** la cartella di CDMW fuori dal gioco, per esempio nella tua cartella utente o su un'altra unità, e avvialo di nuovo.

- Nella cartella del gioco non viene cambiato nulla.
- Questo messaggio è solo in inglese, perché compare prima che si avvii il resto di CDMW.

- Se manca cd-texture-dx.exe, conversione, confronto, ricostruzione DDS e anteprima immagine alternativa si arrestano. Verifica che sia accanto all’applicazione. Le anteprime GPU supportate restano disponibili.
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

Consulta gli errori e gli avvisi con nome nella [Biblioteca dei codici di errore](#error_code_library).

### Segnala un problema

- Quando si verifica un errore o un arresto anomalo, CDMW acquisisce automaticamente versione, strumento attivo, file modificato, guida al codice errore e passaggi recenti nella finestra **Report errori** (**Aiuto > Visualizza report errori...** o il badge in basso **Errori** ).
- Da un'unica finestra puoi **Copia errore** per Discord, esportare un **Salva report (.zip)...**, oppure aprire una bozza precompilata: **Invia una segnalazione...** bozza.

- Dopo un arresto del codice nativo, la cartella `logs` conserva anche un piccolo dump e un report di testo corrispondente.
- Prepara e verifica le prove del report prima di condividerle; gli invii privati finiscono in una casella dedicata.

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

[Indice completo dei messaggi (JSON)](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/index.json#sha256=8ba1d8579ff7a1baa3eeb2efe5cd5e44ae859b18c63617007cc23a3f61c79910)

Cerca il codice esatto del messaggio, del registro in tempo reale o del rapporto diagnostico. Maiuscole e minuscole sono distinte. Lo stesso codice può avere dettagli diversi; conserva il messaggio completo e l'azione che lo ha provocato.

La biblioteca comprende errori con nome, risultati di convalida e famiglie di codici diagnostici CDMW nel sorgente documentato. Alcuni codici registrati sono riservati e possono non comparire in tutte le versioni. Non attribuisce significati CDMW a errori Windows arbitrari, numeri d'uscita dei processi o errori di altri gestori.

I messaggi diagnostici sono citati senza modifiche per facilitarne la ricerca, compresi quelli inglesi. Le parentesi graffe indicano valori inseriti durante l'esecuzione o una famiglia di codici. Le indicazioni circostanti sono tradotte. I collegamenti al sorgente identificano il componente responsabile; la versione installata può differire dal sorgente attualmente online.

Leggi la gravità nel rapporto effettivo: error, fatal e blocker normalmente fermano l'operazione; warning richiede una verifica; info e le acquisizioni riuscite non sono errori. Un risultato obsoleto viene di norma scartato per proteggere il lavoro più recente. Un controllo riuscito non dimostra aspetto, comportamento nel gioco o compatibilità dei salvataggi.

Prima di ritentare una scrittura, esamina destinazione e rapporto di ripristino. Conserva input originale e backup. Non aggirare i blocchi di sicurezza, eliminare file di ripristino o reinstallare ripetutamente le mod per cancellare un codice. Se la causa resta incerta, usa Segnala un problema includendo codice, dettagli completi, versione di CDMW, gestore scelto e passaggi per riprodurlo.

L'indice include errori senza codice, rifiuti di convalida, avvisi e diagnostica nativa o dei programmi ausiliari. Cerca una parte distintiva del messaggio oltre al codice. Parentesi graffe e segnaposto percentuali rappresentano valori di esecuzione come percorsi, numeri o errori precedenti; non sono testo da digitare.

Ogni gruppo presenta cause possibili e rimedi, seguiti dai messaggi e dai file sorgente responsabili. Una causa è un indizio, non una diagnosi dimostrata dal solo testo. Segui eventuali istruzioni più specifiche dell'errore effettivo. Lo stesso messaggio può provenire da strumenti diversi.

L'analisi copre il Python dell'applicazione, gli strumenti delle funzionalità e gli ausiliari Rust, C++ e .NET del progetto. Sono esclusi test unitari, ambienti di prova di sviluppo, file generati e librerie esterne incorporate. Una voce può appartenere a un ausiliario facoltativo o a un percorso protetto non usato dalla versione installata.

Alcuni errori contengono solo un'eccezione, un messaggio del sistema, una risposta del fornitore o l'output di un sottoprocesso fornito durante l'esecuzione. I testi possibili non formano un elenco CDMW finito. La guida agli errori esterni spiega come identificarne l'origine e conservare i dettagli diagnostici necessari.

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

<a id="errors-native_tools"></a>

<details>
<summary><strong>Identificatori dei programmi nativi e degli strumenti delle funzionalità</strong></summary>

Questi identificatori provengono da ausiliari nativi, attività sulle texture e convalide degli strumenti. Un nome di enumerazione o stato nativo numerico identifica il componente che segnala l'errore; non è un numero di errore Windows. Consulta il messaggio e la sezione corrispondente per cause e rimedi. Se mancano rapporti o la pubblicazione fallisce, controlla output dell'ausiliario e destinazione finale prima di riprovare.

[Spiegazioni, messaggi e file sorgente di questi codici](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/codes-native_tools.txt)

[File o risorse mancanti](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/recovery.txt): `CDMW_MESH_INTERACTION_SESSION_NOT_FOUND`, `EmbeddedWindowError::WindowHandleUnavailable`, `PersistError::MissingTile`, `ReplayError::InvalidOrdinal`, `TexelError::MissingChannel`, `TextureError::Truncated`, `missing`, `missing_input`, `missing_job_results`, `missing_report`, `missing_report_items`, `placement_missing`

[Programmi ausiliari mancanti o incompatibili](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/recovery.txt): `native_helper_missing`

[Accesso negato](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/recovery.txt): `access_denied`

[File in uso](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/recovery.txt): `CDMW_MESH_INTERACTION_BUSY`, `InteractionError::Busy`, `LoaderError::Busy`

[Operazioni annullate](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/recovery.txt): `ArchiveError::Cancelled`, `HairError::Cancelled`, `OracleError::Cancelled`

[Operazioni non supportate](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/recovery.txt): `ArchiveError::UnsupportedCompression`, `ArchiveError::UnsupportedEncryption`, `CDMW_FULL_ARCHIVE_UNSUPPORTED`, `EmbeddedWindowError::UnsupportedPlatform`, `FormatError::InvalidMagic`, `FormatError::UnsupportedExtension`, `FormatError::UnsupportedLayout`, `TextureError::UnsupportedDecode`, `invalid_decode_request`

[Dati del file non validi o incompleti](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/recovery.txt): `ArchiveError::DecodedSize`, `ArchiveError::InvalidPayloadIndex`, `ArchiveError::PayloadRange`, `ArchiveError::SparseDds`, `ArchiveError::Truncated`, `FormatError::InvalidHeader`, `FormatError::NonFiniteGeometry`, `FormatError::ParDecompression`, `MaterialSidecarError::InvalidEncoding`, `SessionError::InvalidPayload`, `TextureError::InvalidHeader`, `TextureError::InvalidPixelPayload`, `TextureError::TruncatedPayload`, `native_decode_failed`, `preparation_mismatch`

[Valori o selezioni non validi](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/recovery.txt): `ArchiveError::InvalidArchiveRoot`, `ArchiveError::InvalidPathOffset`, `BakeError::InvalidDimensions`, `BakeError::InvalidMesh`, `CDMW_FULL_ARCHIVE_INVALID_ARGUMENT`, `CDMW_MESH_AUTHORITY_REJECTED`, `CDMW_MESH_INTERACTION_INVALID_ARGUMENT`, `CDMW_MESH_INTERACTION_INVALID_SIZE`, `CDMW_MESH_INTERACTION_INVALID_STATE`, `CDMW_MESH_INTERACTION_REJECTED`, `EmbeddedWindowError::InvalidParentHandle`, `EmbeddedWindowError::UnexpectedWindowHandle`, `FormatError::InvalidSkeleton`, `HairError::Invalid`, `InteractionError::InvalidShape`, `InteractionError::InvalidTransition`, `MeshError::InvalidSource`, `PaintError::InvalidLayer`, `PersistError::BakedCache`, `PersistError::Invalid`, `RenderError::InvalidOverlay`, `RenderError::InvalidSnapshot`, `SessionError::InvalidManifest`, `TexelError::BufferLengthMismatch`, `TexelError::InvalidDimensions`, `TextureError::InvalidDimensions`, `chart_event_out_of_scope`, `descriptor_out_of_scope`, `invalid_encode_request`, `invalid_path`, `invalid_png_input`, `invalid_report_json`, `model_mismatch`, `orientation_zone_mismatch`, `preparation_blocked`, `preparation_invalid`, `unknown_operation`

[Limiti di risorse e formati](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/recovery.txt): `ArchiveError::CountOverflow`, `ArchiveError::EntryTooLarge`, `ArchiveError::IndexTooLarge`, `ArchiveError::PathLimit`, `ArchiveError::TooManyEntries`, `CDMW_FULL_ARCHIVE_BUFFER_TOO_SMALL`, `CDMW_MESH_INTERACTION_BUFFER_TOO_SMALL`, `FormatError::InvalidIndex`, `FormatError::ResourceLimit`, `FormatError::Truncated`, `InteractionError::ShapeLimit`, `MaterialSidecarError::ResourceLimit`, `MeshError::ResourceLimit`, `OracleError::CountOverflow`, `TextureError::ResourceLimit`, `path_too_long`

[Nessun elemento da elaborare](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/recovery.txt): `ArchiveError::EmptyPath`, `EvidenceError::InvalidDestination`, `FormatError::EmptyGeometry`, `PaintError::NothingToRedo`, `PaintError::NothingToUndo`, `RenderError::SurfaceFormat`

[Output esistente o in conflitto](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/recovery.txt): `EvidenceError::DestinationExists`, `OracleError::DestinationExists`, `overwrite_rejected`

[Stato modificato o non aggiornato](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/recovery.txt): `ArchiveError::SourceChanged`, `CDMW_MESH_INTERACTION_REVISION_MISMATCH`, `InteractionError::StaleSnapshot`, `MeshError::StaleHandle`, `preparation_source_changed`

[Errori grafici e di rendering](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/recovery.txt): `RenderError::Device`, `RenderError::GpuFault`, `RenderError::NoAdapter`, `RenderError::ResourceLimit`, `RenderError::Surface`, `RenderError::SurfaceFrame`, `TextureError::UnsupportedUpload`

[Impostazioni, schemi e versioni](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/recovery.txt): `CDMW_MESH_INTERACTION_UNSUPPORTED_VERSION`, `PaintError::InvalidBrush`, `PersistError::Schema`, `SessionError::Protocol`

[Errori di output e pubblicazione](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/recovery.txt): `animation_family_mismatch`, `atomic_publication_failed`, `descriptor_file_out_of_scope`, `socket_file_out_of_scope`

[Errori inattesi o inoltrati](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/recovery.txt): `ArchiveError::Io`, `ArchiveError::Lz4`, `ArchiveError::PartialDds`, `ArchiveError::PathCycle`, `BakeError::Texel`, `CDMW_FULL_ARCHIVE_FORMAT_ERROR`, `CDMW_FULL_ARCHIVE_IO_ERROR`, `CDMW_MESH_INTERACTION_INTERNAL_ERROR`, `CDMW_MESH_INTERACTION_SESSION_EXISTS`, `EvidenceError::Io`, `EvidenceError::Json`, `HairError::Budget`, `InteractionError::Mesh`, `LoaderError::Disconnected`, `MeshError::EmptyOperation`, `MeshError::Invariant`, `MeshError::MissingLod`, `OracleError::Evidence`, `OracleError::Io`, `OracleError::Json`, `PaintError::Bake`, `PaintError::Texel`, `PersistError::DamagedTile`, `PersistError::Dimensions`, `RenderError::Texture`, `ReplayError::Interaction`, `ReplayError::Mesh`, `SessionError::Io`, `SessionError::Json`, `accepted`, `animation_out_of_scope`, `case_left_behind`, `case_not_handled`, `destination_unrecorded`, `donor_risk`, `foreign_command`, `io_error`, `large_replacement`, `locked`, `native_item_failed`, `nonzero_returncode`, `operation_conflict`, `orientation_unreviewed`, `preview_deferred_by_environment`, `protected_path`, `shared_socket_modified`, `undefined_socket`, `unsafe_dds_input`

</details>

<a id="errors-archive"></a>

<details>
<summary><strong>Operazioni sugli archivi</strong></summary>

Questi codici provengono dal processo degli archivi, dal collegamento con CDMW o dal ripristino del catalogo. La lettura, ricerca o esportazione interessata si ferma; l'errore da solo non indica un archivio corrotto. Verifica percorso e fase segnalati. Chiudi operazioni concorrenti, controlla accesso e spazio libero e riprova. Dopo aggiornamenti del gioco o delle mod, riesamina le fonti attuali. Per ausiliari mancanti o incompatibili usa una distribuzione CDMW completa e coerente. Arresti, errori di protocollo o timeout ripetuti richiedono il rapporto copiato.

[Spiegazioni, messaggi e file sorgente di questi codici](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/codes-archive.txt)

Codici spiegati nel file collegato: `backend_incompatible`, `dispatch_failed`, `export_destination_protected`, `file_sharing`, `invalid_archive`, `invalid_data`, `item_names_unavailable`, `operation_timeout`, `permission_denied`, `protocol_failure`, `source_missing`, `startup_timeout`, `unknown_error`, `unsupported_operation`, `worker_failure`, `worker_missing`

Codici a cui si applicano le indicazioni sopra: `backend_unavailable`, `client_shutdown`, `duplicate_request`, `invalid_result`, `invalid_stream_payload`, `process_start_failed`, `protocol_mismatch`, `query_recovery_failed`, `recovery_fingerprint_changed`, `recovery_open_failed`, `recovery_session_missing`, `request_stalled`, `stale_generation`, `stale_response`, `unsupported_ignored_folders`, `worker_crashed`, `write_failed`

</details>

<a id="errors-mesh_runtime"></a>

<details>
<summary><strong>Esecuzione dell&#x27;Editor mesh</strong></summary>

Questi codici stabili identificano consegna dei materiali, modifiche della vista, sessioni di editing, riscrittura e pubblicazione dei pacchetti. Per texture mancanti risolvi le dipendenze importate. Se il renderer fallisce, conserva una bozza completata e riapri l'editor. Attendi le modifiche pendenti; annulla una modifica rifiutata o torna all'ultima mesh accettata. Controlla l'uscita prima di ritentare una generazione fallita. I codici di generazione obsoleta normalmente scartano una vecchia risposta senza richiedere azioni, salvo che anche l'operazione corrente sia bloccata.

[Spiegazioni, messaggi e file sorgente di questi codici](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/codes-mesh_runtime.txt)

Codici spiegati nel file collegato: `EDIT_FINISH_PENDING_COMMANDS`, `EDIT_REQUEST_STALE`, `EDIT_SELECTION_GENERATION_MISMATCH`, `EDIT_SESSION_RECOVERY_REQUIRED`, `MAT_COMPILE_FAILED`, `MAT_IMPORT_MANIFEST_MISSING`, `MAT_NO_TEXTURE_RESOURCES`, `MAT_PUBLICATION_SEND_FAILED`, `MAT_PUBLICATION_STALE`, `MAT_REQUIRED_TEXTURE_MISSING`, `MAT_ROLE_ACK_TIMEOUT`, `MAT_ROLE_UPDATE_REJECTED`, `PACKAGE_ATOMIC_COMMIT_FAILED`, `PACKAGE_RESOURCE_REFERENCE_MISSING`, `RENDERER_GENERATION_RETIRED`, `RENDERER_PROCESS_UNAVAILABLE`, `VIEW_MODE_SEND_FAILED`, `VIEW_MODE_STALE_UPDATE`, `WRITEBACK_EXACT_WRITER_REQUIRED`, `WRITEBACK_OUTPUT_SIGNATURE_MISMATCH`, `WRITEBACK_PROVENANCE_MISSING`, `WRITEBACK_TOPOLOGY_UNSUPPORTED`

</details>

<a id="errors-topology"></a>

<details>
<summary><strong>Topologia e provenienza</strong></summary>

La ricostruzione esatta richiede una relazione dimostrata tra geometria modificata e mesh originale. Questi blocchi rifiutano l'uscita se falliscono tale relazione, la struttura supportata o la conservazione dei byte. Annulla la modifica non supportata o torna al pacchetto modificabile originale; usa Free Edit per un pacchetto di modifica esterno quando l'uscita esatta per il gioco non è disponibile. Non inventare identità dei vertici né rimuovere i controlli di provenienza. Ogni sezione PAC ammette fino a 65.535 vertici e ogni riga di skinning supportata fino a sei influenze positive.

[Spiegazioni, messaggi e file sorgente di questi codici](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/codes-topology.txt)

Codici spiegati nel file collegato: `TOPOLOGY_BOUNDS_EXCEED_SOURCE`, `TOPOLOGY_CONTRACT_UNSUPPORTED`, `TOPOLOGY_EMPTY_SUBMESH_UNSUPPORTED`, `TOPOLOGY_FACE_ORIGIN_INVALID`, `TOPOLOGY_OPERATION_NOT_REBUILDABLE`, `TOPOLOGY_PAC_INDEX_LIMIT_EXCEEDED`, `TOPOLOGY_PROTECTED_BYTES_DIVERGE`, `TOPOLOGY_PROVENANCE_REQUIRED`, `TOPOLOGY_REVISION_DISCONTINUOUS`, `TOPOLOGY_SKIN_INFLUENCE_CAPACITY_EXCEEDED`, `TOPOLOGY_VERTEX_ORIGIN_INVALID`

Codici a cui si applicano le indicazioni sopra: `TOPOLOGY_CHANGED`

</details>

<a id="errors-mesh_validation"></a>

<details>
<summary><strong>Convalida e importazione delle mesh</strong></summary>

Questi risultati provengono da analisi delle mesh, revisione dell'importazione, convalida delle operazioni e controlli d'esportazione. Un blocco impedisce la ricostruzione interessata; avvisi e differenze richiedono esame. Correggi parte, faccia, vertice, materiale o file accessorio indicato e riconvalida. Conserva originali e identità corrispondenti. Ripristina gli accessori rimossi o usa una modifica supportata invece di forzare una sostituzione incompatibile. Segnala anche se fallisce un input valido non modificato.

[Spiegazioni, messaggi e file sorgente di questi codici](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/codes-mesh_validation.txt)

Codici a cui si applicano le indicazioni sopra: `ARCHIVE_REFIT`, `BAKED_PREVIEW_TEXTURE`, `BONE_DATA_CHANGED`, `BOTH_CHANGED`, `BROWSE_CATEGORY`, `BROWSE_KIND`, `BROWSE_LIMIT`, `BROWSE_PATH`, `BROWSE_QUERY`, `CLOTH_DISPLACED`, `CLOTH_TRANSFER`, `CONFIG_VALUE`, `DIRECTION`, `EMPTY_MESH_ASSET`, `EXPORT_MODE`, `EXPORT_RESULT`, `EXTRA_OBJECT`, `FALLBACK_SCAN_REBUILD_BLOCKED`, `FEATURES`, `FILE_REF`, `FIT_BAKE`, `GLB_ACCESSOR`, `GLB_ASSET`, `GLB_ATTRIBUTE`, `GLB_BUFFER`, `GLB_CHUNK`, `GLB_EXTENSION`, `GLB_INDEX`, `GLB_JSON`, `GLB_LENGTH`, `GLB_MAGIC`, `GLB_MODE`, `GLB_POSITION`, `GLB_TOO_LARGE`, `GLB_TRUNCATED`, `GLB_VERSION`, `GLB_VERTEX_COUNT`, `HARD_EDGE`, `ID_INVALID`, `ID_MISSING`, `INFLUENCE_LIMIT`, `INVALID_INDEX_RANGE`, `INVALID_VERTEX_POSITION`, `ITEM_SET_REPLACEMENT`, `LINK_ID`, `LINK_MISMATCH`, `LOCAL_PATH`, `LOD_COUNT_CHANGED`, `LOOSE_VERTICES`, `MATERIAL_FACTOR`, `MATERIAL_SLOT_COUNT_CHANGED`, `MESSAGE_JSON`, `MESSAGE_SHAPE`, `MESSAGE_TOO_LARGE`, `MESSAGE_TYPE`, `MODIFIER_NOT_SENT`, `MODIFIER_TOPOLOGY`, `NON_FINITE`, `NORMALS_EDITED`, `NORMAL_DATA_MISSING`, `NOT_RETURNED`, `PART_DUPLICATED`, `PART_MISSING`, `PATH`, `PAYLOAD_DIGEST`, `PAYLOAD_MISSING`, `PAYLOAD_SIZE`, `PAYLOAD_TOO_LARGE`, `PREVIEW_CAMERA`, `PREVIEW_RESULT`, `PREVIEW_SIZE`, `PROTOCOL_VERSION`, `RAW_VERTEX_RECORDS_CHANGED`, `RETURN_FILES`, `RETURN_OUTCOME`, `RETURN_ROUTE`, `RIG_SHAPE`, `SCENE_ACTION`, `SCENE_REQUEST`, `SEARCH_RESULTS`, `SEQUENCE`, `SHAPE_KEY_ACTIVE`, `SOURCE_INDEX_COUNT_CHANGED`, `SOURCE_INDEX_MAP_MISSING`, `SOURCE_VERTEX_MAP_MISSING`, `SOURCE_VERTEX_OFFSET_CHANGED`, `SUBMESH_COUNT_CHANGED`, `SUBMESH_INDEX_COUNT_CHANGED`, `SUBMESH_VERTEX_COUNT_CHANGED`, `SUPERSEDED`, `TANGENT_DATA_MISSING`, `TEXTURE_OVERWRITE`, `TEXTURE_PNG`, `TEXTURE_ROLE`, `TOPOLOGY`, `TRANSFORM_CHANGED`, `UNKNOWN_BONE`, `UNKNOWN_FIELDS_CHANGED`, `UNKNOWN_SECTIONS_CHANGED`, `UV_DATA_MISSING`, `UV_SEAM_ADDED`, `VERTEX_STRIDE_CHANGED`, `ZERO_WEIGHT`, `bad_edit`, `bad_item_table`, `bad_layout`, `bad_model`, `bad_patch_table`, `bad_reference`, `bad_section`, `bad_type_table`, `blocked_edit_operation`, `bone_weight_row_mismatch`, `bounds_mismatch`, `cloth_guide.collapsed_triangles`, `cloth_guide.flat_triangles`, `cloth_guide.guide_limit`, `cloth_guide.invalid_influences`, `cloth_guide.layout`, `cloth_guide.needs_reduce_skinning`, `cloth_guide.non_manifold_edge`, `cloth_guide.nothing_left`, `cloth_guide.painted_lod_unused`, `cloth_guide.painted_no_source`, `cloth_guide.pins`, `cloth_guide.pins_misaligned`, `cloth_guide.reduced`, `cloth_guide.riding_pieces`, `cloth_guide.rule`, `cloth_guide.unheld_piece`, `degenerate_face`, `disallowed_edit_operation`, `duplicate_face`, `empty_mesh`, `empty_part`, `failed`, `inferred_parse_confidence`, `invalid_arguments`, `invalid_bone_index`, `invalid_bone_weight`, `invalid_face`, `invalid_face_index`, `invalid_operation_submesh`, `invalid_safe_skin_weight_row`, `invalid_vertex_position`, `large_scale_bounds`, `lod_count_changed`, `lod_identity_changed`, `lod_submesh_count_changed`, `malformed`, `material_slot_changed`, `material_slot_count_changed`, `material_slot_count_mismatch`, `mesh_edit_dotnet_save_failed`, `missing-sidecars`, `missing-uvs`, `missing_edit_operation`, `missing_edit_operations`, `missing_material_slot`, `missing_normals`, `missing_referenced_texture`, `missing_skeleton_metadata`, `missing_tangents`, `missing_texture_reference`, `no_op_roundtrip_not_passed`, `no_op_roundtrip_tolerant_differences`, `no_op_roundtrip_unexpected_differences`, `nonzero_padding`, `not_built`, `not_found`, `operation_source_map_invalid`, `operation_source_map_missing`, `operation_vertex_count_mismatch`, `original-sidecar-baseline-missing`, `paired-pamlod-restored`, `part_has_no_faces`, `preserved_unnormalized_bone_weights`, `refused`, `selected-sidecar-no-bindings`, `sidecar-binding-targets-changed`, `sidecar-bindings-added`, `sidecar-bindings-missing`, `sidecar_material_name_changed`, `sidecar_texture_path_changed`, `sidecar_warning`, `skin_weight_layout_unproven`, `skin_weight_operation_requires_exact_pac`, `skin_weight_palette_changed`, `skin_weight_protected_influences_present`, `skin_weight_source_map_changed`, `skin_weight_source_offsets_changed`, `skin_weight_topology_changed`, `skinning_count_mismatch`, `skinning_data_changed`, `source_index_count_changed`, `source_vertex_map_invalid`, `source_vertex_map_missing`, `source_vertex_offsets_changed`, `submesh-count-drift`, `submesh_index_count_changed`, `submesh_vertex_count_changed`, `supplemental-targets-restored`, `tangent_count_mismatch`, `texture_reference_changed`, `too_large`, `too_many_bone_influences`, `topology_operation_contract_unsupported`, `topology_operation_metadata_missing`, `topology_operation_provenance_missing`, `unknown_fields_changed`, `unknown_parse_confidence`, `unknown_sections_changed`, `unknown_tool`, `unmapped-sidecar-targets`, `unnormalized_bone_weights`, `unproven_edit`, `unproven_layout`, `unproven_type`, `unreached_items`, `unsafe_parse_confidence`, `unsupported_edit_operation`, `unsupported_mesh_format`, `unsupported_operation_lod`, `unsupported_sdk`, `unsupported_{mesh_format}_topology_change`, `untracked_edit_channel`, `uv_count_mismatch`, `verification_failed`, `vertex_stride_changed`, `zero_scale_bounds`, `{code}_blocks_rebuild`

</details>

<a id="errors-panels"></a>

<details>
<summary><strong>Riepiloghi della mesh e ripristino</strong></summary>

Questi codici indicano che un pannello non può fornire un riepilogo o una convalida aggiornati. Non deve presentare una vecchia istantanea Python come mesh nativa attuale. Attendi la fine della modifica, riseleziona la mesh e aggiorna il rapporto. Se persiste, riapri l'ultima bozza accettata e segnala il problema. L'assenza di riepilogo non è una convalida riuscita.

[Spiegazioni, messaggi e file sorgente di questi codici](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/codes-panels.txt)

Codici a cui si applicano le indicazioni sopra: `mesh_editor_ui_state_invariant_failed`, `native_compare_snapshot_unavailable`, `native_skeleton_snapshot_unavailable`, `native_uv_snapshot_unavailable`, `native_workspace_snapshot_unavailable`, `rebuild_cancelled`, `rebuild_worker_failed`, `unexpected_{panel_name.value}_summary_failure`, `validation_worker_failed`, `{panel_name.value}_provider_unavailable`

</details>

<a id="errors-new_item"></a>

<details>
<summary><strong>Convalida di Crea nuovo oggetto</strong></summary>

Questi codici provengono dalla specifica dell'oggetto e dalle regole di modifica. Il campo o passaggio indica cosa correggere; gli errori bloccano piano o uscita, gli avvisi descrivono scelte sperimentali o insolite. Correggi intervalli, identificatori e nomi obbligatori, carica i riferimenti, scegli record compatibili e applica posizionamenti o effetti in sospeso prima di ricreare il piano. Un riferimento mancante può indicare cambiamenti al modello o ai dati del gioco. Non usare ID grezzi indovinati.

[Spiegazioni, messaggi e file sorgente di questi codici](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/codes-new_item.txt)

Codici a cui si applicano le indicazioni sopra: `authoring.invalid`, `body_visibility.invalid`, `bonuses.levels`, `bonuses.range`, `buy_price.duplicate`, `buy_price.level`, `buy_price.not_in_template`, `buy_price.range`, `desc_key.needed`, `desc_key.same_as_name`, `effect.emitters.invalid`, `effect.layer.invalid`, `effect.layers.limit`, `effect.look.color`, `effect.look.unproven`, `effect.look.{name}`, `effect.offset`, `effect.rotation`, `effect.scale`, `effect.shape`, `effect.unknown`, `effect.unproven`, `enhancement.own_unproven`, `enhancement.shared`, `glow.invalid`, `icon.generated_for_template_model`, `internal_name.empty`, `internal_name.same_as_template`, `internal_name.shape`, `internal_name.taken`, `item_behavior.invalid`, `item_definition.invalid`, `item_groups.ignored`, `item_groups.unknown`, `item_inventory.invalid`, `item_key.range`, `item_key.taken`, `item_property.range`, `item_settings.invalid`, `item_settings.use_model`, `item_stats.invalid`, `max_stack.range`, `model_placement_not_applied`, `names.empty`, `names.english_missing`, `names.language_unknown`, `placement.insert_unsupported`, `placement.none`, `placement.old_item_missing`, `placement.old_item_not_in_store`, `placement.price`, `placement.price_ignored`, `placement.price_missing`, `placement.stock_count`, `placement.store_missing`, `placement.store_unknown`, `placement.swap_not_for_dmm`, `price.duplicate`, `price.not_in_template`, `price.range`, `recipes.inputs`, `recipes.keys`, `recipes.outputs`, `rewards.route`, `shader_controls.invalid`, `slots.capacity`, `slots.experimental`, `slots.no_stat_block`, `slots.range`, `slots.too_many`, `slots.unknown_material`, `sockets.no_stat_block`, `sockets.not_gear`, `sockets.range`, `sockets.too_many`, `sockets.unknown_item`, `sockets.unproven`, `stat.duplicate`, `stat.level`, `stat.not_in_template`, `stat.range`, `stat.unknown_status`, `stem.same_as_template`, `stem.shape`, `stem.taken`, `stem.unused`, `surface_settings.invalid`, `template.mismatch`, `template.missing`, `template.no_owned_stems`, `template.no_stat_block`, `template.not_equipment`, `template.placement`, `template.unknown`, `translucency.invalid`, `variant.dye`, `variant.glow`, `variant.material`, `variant.placement`, `variant.shader_controls`, `variant.translucency`, `variant_placement_not_applied`, `{field_name}.shape`, `{field_name}.taken`, `{field_name}.unconventional`

</details>

<a id="errors-dds"></a>

<details>
<summary><strong>Ispezione delle texture DDS</strong></summary>

Questi controlli esaminano intestazione DDS, formato, dimensioni, mipmap e dati prima dell'uso o esportazione. Gli esiti fatali rifiutano dati non sicuri. Riesporta dalla texture originale con un formato supportato e una catena mipmap completa; controlla file troncati e spazio libero. Preserva le mappe tecniche. Informazioni come dati validi o registrazione PATHC richiesta descrivono il formato, non una corruzione.

[Spiegazioni, messaggi e file sorgente di questi codici](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/codes-dds.txt)

Codici a cui si applicano le indicazioni sopra: `bad_dimensions`, `bad_header_size`, `bad_magic`, `bad_pixel_format_size`, `depth_zero`, `dx10_header_too_short`, `effective_last4`, `header_too_short`, `last4_mismatch`, `mip_count_zero`, `missing_mips`, `non_power_of_two_dims`, `overlay_patched`, `payload_size_valid`, `payload_truncated`, `requires_pathc`, `unknown_alpha_layout`, `unknown_dxgi_format`, `unknown_fourcc`, `unknown_luminance_layout`, `unknown_pixel_format_flags`, `unknown_rgb_layout`

</details>

<a id="errors-materials"></a>

<details>
<summary><strong>Materiali e associazioni delle texture</strong></summary>

Questi diagnostici provengono da ispezione dei materiali importati, sintesi dell'anteprima e controlli dei materiali del pacchetto. Possono dipendere da file mancanti, ruoli delle texture errati, funzioni shader non supportate o file accessori cambiati. Ricollega le texture corrette e verifica alfa, spazio colore, mappe normali e canali impacchettati. Le informazioni su sintesi o ripiego descrivono scelte dell'anteprima, non dimostrano che la mod sia guasta. Esamina materiale e dipendenze esportate; un'anteprima riuscita non prova la compatibilità col gioco.

[Spiegazioni, messaggi e file sorgente di questi codici](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/codes-materials.txt)

Codici a cui si applicano le indicazioni sopra: `base_texture_used_as_emissive`, `compiler_failed`, `compiler_fallback`, `compiler_manifest_invalid`, `compiler_owner_conservation_failed`, `generated_base_luminance_capped`, `generated_channel_encode_failed`, `generated_channel_missing`, `generated_channel_outside_owned_root`, `inspection_failed`, `material_synthesis_budget_exceeded`, `material_synthesis_fallback`, `missing_payload`, `multi_role_texture_binding`, `neutral_metal_base_synthesized`, `no_reliable_full_base_albedo`, `normal_format_not_bc5`, `normal_srgb_format`, `normal_y_policy`, `normal_y_policy_unconfirmed`, `source_alpha_from_texture_channel`, `source_alpha_intent_without_opacity_evidence`, `source_alpha_without_opacity_texture`, `source_base_texture_bound_as_emissive`, `source_base_texture_bound_as_normal`, `source_emissive_scalar_no_texture`, `source_legacy_fixed_function_workflow`, `source_material_response_texture_bound_as_base`, `source_missing_base_color`, `source_missing_emissive`, `source_missing_metalness`, `source_missing_roughness`, `source_missing_roughness_metalness`, `source_missing_{channel}`, `source_packed_a_channel_technical`, `source_spec_gloss_derived_material_channels`, `source_spec_gloss_texture_as_base_color`, `source_spec_gloss_texture_bound_as_base`, `source_vertex_alpha_opacity`, `source_vertex_color_present`, `technical_slot_srgb_format`, `texture_bound_to_visible_and_technical_roles`, `texturelayer_kept_masked`, `uncompressed_channel_order`, `visible_color_linear_format_review`, `visible_color_technical_format`

</details>

<a id="errors-independent"></a>

<details>
<summary><strong>Oggetti indipendenti e prove sui salvataggi</strong></summary>

Questi sono diagnostici di isolamento e prova per oggetti indipendenti sperimentali. Descrivono file condivisi, dipendenze o prove di sessione cambiate o incomplete; non dimostrano la sicurezza dei salvataggi. Ripristina una selezione coerente di pacchetti e la ricevuta corrispondente, conserva backup verificati e segui il ripristino documentato. Non alterare una ricevuta per nascondere discrepanze né rimuovere un oggetto da un salvataggio basandoti solo su un codice informativo.

[Spiegazioni, messaggi e file sorgente di questi codici](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/codes-independent.txt)

Codici a cui si applicano le indicazioni sopra: `borrowed-contribution-resources`, `existing-content-edits`, `no-new-item`, `package-dependency`, `shared-file-composition`, `shared-integration`, `unverified-resource-assessment`, `unverified-resource-boundaries`

</details>

<a id="errors-capture"></a>

<details>
<summary><strong>Diagnostica di acquisizione e confronto</strong></summary>

Questi identificatori provengono dagli strumenti di acquisizione e confronto. Alcuni segnalano azioni riuscite; altri finestre, immagini o confronti indisponibili o diversi dal riferimento. Controlla finestra, messa a fuoco, permessi di acquisizione e condizioni di riferimento equivalenti. Differenze di colore e luminosità sono suggerimenti di verifica, non correzioni automatiche o prove di fedeltà al gioco. Conserva immagine originale e dettagli.

[Spiegazioni, messaggi e file sorgente di questi codici](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/codes-capture.txt)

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

[Apri i passaggi di risoluzione di questi messaggi](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/recovery.txt)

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

1. Mantieni allineati la Guida e il wiki di GitHub in tutte le 13 lingue ogni volta che uno dei due viene modificato.

- Prima dell'esportazione, confronta l'ultimo wiki pubblicato con la sorgente di documentazione condivisa e riporta nella Guida e nelle sue traduzioni le correzioni fatte solo su GitHub.
- Rigenera e controlla ogni guida e ogni riferimento diagnostico, poi verifica il wiki pubblicato dopo un aggiornamento autorizzato.
- Gli eseguibili esistenti mantengono la Guida con cui sono stati compilati finché non vengono ricompilati.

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

CDMW `0.12.0-alpha.16` · `373a14a7be92`
