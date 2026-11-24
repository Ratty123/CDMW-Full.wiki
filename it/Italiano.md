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
- [Velocità e prefab](#guide-speed-and-prefabs)
- [Texture](#guide-textures)

**Utilità**

- [Gestione delle mod](#guide-mod-management)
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
| Creazione | [Editor di mesh](#mesh_editor), [Posizionamento e animazioni](#placement_studio), [Velocità e prefab](#speed_prefabs), e [Texture](#workflow_overview) |
| Utilità | [Gestione delle mod](#mod_management), [Esplora formato](#format_explorer), [Traduzioni](#translation_studio), [Ricerca](#research), e [Ricerca di testo](#text_search) |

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
| [Posizionamento e animazioni](#guide-placement-and-animations) | Creazione > Posizionamento e animazioni |
| [Velocità e prefab](#guide-speed-and-prefabs) | Creazione > Velocità e prefab |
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
- Usa **Ricerca PNG** per trovare un PNG per nome o ID ed elencare ogni pezzo indicato dal suo file di aspetto: armatura, corpo, testa e capelli, ciascuno con il suo file `.pac` .
- Ispeziona le texture del modello di riferimento, esporta le mesh supportate come OBJ/FBX con dipendenze oppure aprine una direttamente in Editor di mesh. Sostituzione/anteprima di importazione, scambio, modifica dei materiali e passaggi di strumenti per le texture non sono azioni mesh di Esplora archivi.
- Usa [Posizionamento e animazioni](#placement_studio) per rivedere il posizionamento delle apparecchiature supportate, i socket e le sostituzioni delle animazioni.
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

Per cambiare la velocità di movimenti, effetti dei prefab o movimento dell'IA, usa [Velocità e prefab](#speed_prefabs) in Creazione.

> [!WARNING]
> Fai clic su **Grafici delle azioni** e scegli Velocità e prefab (sperimentale)..., oppure fai clic destro su un grafico delle azioni (.paac), per aprirlo sul set di quel grafico.

> [!WARNING]
> **Modifica** valori delle tabelle di gioco offre anche le velocità di movimento dell'IA e la velocità degli oggetti spinti (sperimentale, non provato in gioco).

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
| rivedere il posizionamento dell'attrezzatura | Apri **Posizionamento e animazioni**. | Preparare la destinazione e la sostituzione, confrontare il posizionamento e l'animazione, quindi rivedere i file esatti prima dell'esportazione. |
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
- [Statistiche e prezzi](#new_item_studio-6)
- [Effetti e vantaggi](#new_item_studio-7)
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
1. **Statistiche e prezzi**: confronta i valori grezzi del gioco con il modello. Le modifiche avanzate alle statistiche rimangono sperimentali.
1. **Effetti e vantaggi**: scegli i vantaggi di gioco separatamente dagli effetti visivi. Quattro vantaggi è il limite predefinito; dalle cinque alle otto richiede la modalità sperimentale. Applicare il posizionamento dell'effetto scenico prima della pianificazione.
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

- **Nuovo dipinto...**, accanto a Cerca nella pagina **Modello**, aggiunge le tue immagini come nuovi dipinti.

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
- «**Gomma**» riporta le aree dipinte alle ossa.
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

<a id="new_item_studio-6"></a>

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

<a id="new_item_studio-7"></a>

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

1. **Aggiungi a una mod esistente** estende il pacchetto selezionato.
1. Controlla gli oggetti e i file inclusi prima di esportare.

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
- [Rig & pesi](#mesh_editor-9)
- [Modellazione e adattamento](#mesh_editor-10)
- [Termina la modifica della mesh](#mesh_editor-11)
- [Più mesh contemporaneamente](#mesh_editor-12)
- [Modificare le texture](#mesh_editor-13)
- [Colori del materiale](#mesh_editor-14)
- [Bozze salvate e mod costruite](#mesh_editor-15)
- [Esporta file mesh](#mesh_editor-16)
- [Esporta PAC come…](#mesh_editor-17)
- [Costruisci mod](#mesh_editor-18)
- [Scorciatoie da tastiera](#mesh_editor-19)
- [Andata e ritorno con Blender](#mesh_editor-20)
- [Esempi pratici](#mesh_editor-21)

</details>

<a id="mesh_editor"></a>

**Editor di mesh** apre l'archivio supportato o le mesh locali nell'editor Rust/D3D12 integrato.

> [!NOTE]
> Un helper mancante o incompatibile blocca la modifica e offre Riprova.

1. Apri in Mesh Editor modifica una parte con le altre come riferimenti.

- Cambia parte modificabile chiede di risolvere le modifiche non salvate prima di cambiare file.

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

1. Con Studio (luci fisse), i cursori Bagnato, Esposizione e Rotazione della luce del pannello **Visualizza** cambiano l'aspetto della vista 3D, non la mesh né i suoi file.
1. **Ripristina** li riporta ai valori iniziali.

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
- Incolla e le modifiche alla topologia restano nello stesso file sorgente.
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

- Con «**Materiali e texture importati**», la superficie importata usa le mappe o i valori di rugosità e metallico del modello quando il suo MTL o glTF li contiene, altrimenti la superficie media della parte del gioco che sostituisce, quindi non riflette più come uno specchio.
- «Rugosità» e «Metallico» partono da quella superficie; spostandone uno si imposta invece un unico valore per tutta l'importazione, che sostituisce le mappe del modello.
- Funzionano con i materiali di equipaggiamento Ver2 usati dalle armature e con i materiali standard usati dalla maggior parte delle creature; passa il cursore sopra per vedere perché non sono disponibili su altri oggetti.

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

1. Apri **Parti** in cima all’ispettore e seleziona lì le parti.
1. Scegli **Torna all’ispettore**, poi apri **Bagliore**, Traslucenza o **Esperimenti sugli shader** sotto le rispettive intestazioni dell'ispettore.

- La pagina **Parti** sostituisce l’ispettore, quindi queste sezioni restano nascoste finché è aperta.
- **Isole della mesh** è una scheda separata della pagina **Parti**.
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

1. Apri **Dati mesh** > **Parametri dei vertici** e seleziona vertici, bordi, facce o parti.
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

1. Apri **Dati mesh** > Tessuto > Profilo tessuto creato e scegli una variante acquisita.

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

- Questi strumenti funzionano su un PAC originale del gioco.

1. Apri **Dati mesh** > Tessuto e scegli **Funzionalità sperimentali**.

> **⚠️ Avviso**
>
> Nessuno di essi è stato verificato nel gioco, e il movimento in anteprima non dimostra il comportamento nel gioco.

- **Creare guide per tessuti** costruisce una nuova mesh guida per le parti di tessuto incluse a partire dal LOD sorgente che scegli, fino a 1.024 guide.
- Le guide hanno bisogno di qualcosa che le trattenga.

1. Seleziona **Fissa le guide a Y o al di sopra**, oppure dipingi dei fissaggi: in **Fissaggi del tessuto (sperimentale)** scegli **Pennello di fissaggio** e trascina sui punti in cui il tessuto è attaccato.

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

1. Sotto Configurazione, usa Forme iniziali per creare uno stile di partenza Corto, Caschetto, Lungo o Coda di cavallo, oppure Importa mesh capelli personalizzata... per sostituire l'acconciatura con una mesh GLB, FBX o OBJ.

- **Disegna** funziona sia in **Crea** sia in **Modifica** acconciatura e offre **A mano libera**, **Dritto**, **Arco** e **Cerchio**.

1. Usa **Levigatura del tratto**, **Piega**, **Seguire il cuoio capelluto**, **Portata di spostamento**, Sezione di destinazione e Scheda ciocca per controllare forma e striscia UV; Ctrl disegna temporaneamente staccandosi dal cuoio capelluto mantenendo attiva la collisione.

- In Aspetto, **Applica colore dei capelli** aggiorna sia l'anteprima sia le texture DDS esportate, mentre Scheda ciocca selezionata cambia la striscia UV delle ciocche generate selezionate.

- Dopo **Preparare sezioni di capelli esistenti**l’anteprima del movimento si avvia anche se alcune sezioni sono senza guide.
- Queste seguono la testa.
- Imposta la loro radice per farle oscillare.

Una parte di materiale PAC contiene al massimo 65.535 vertici, e il pannello Strumenti per capelli mostra quanti ne usa la parte.

> **ℹ️ Informazioni**
>
> I capelli densi usano meno sezioni di card per ciocca vicino al limite, le ciocche disegnate corte usano meno punti guida e i capelli che non entrano vengono rifiutati con il motivo.

- Importa mesh capelli personalizzata… converte l'acconciatura solo quando applichi l'importazione, in un unico passo di Annulla; annullare lascia gli Strumenti per capelli com'erano.
- I capelli convertiti mantengono Colore dei capelli e la modifica delle texture nel pannello Strumenti per capelli, e **Pezzi di riferimento** mostra o nasconde il busto del personaggio mentre adatti i capelli importati alla testa.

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
<summary><strong>Rig &amp; pesi</strong></summary>

1. Apri «Rig > **Rig & pesi**» per esaminare e correggere i pesi di skinning su un PAC in modalità «Esatto» o sulle parti aggiunte tramite «**Importa sostituzione**».

- Serve lo scheletro del modello, che «Esplora archivi» associa automaticamente.

1. Scegli l'osso in «**Osso attivo**»; «**Cerca ossa**» lo trova per nome. «**Colori dei pesi**» ne mostra l'influenza dal blu (0%) all'oro (100%).
1. Seleziona i vertici, poi usa «**Peso +**» o «**Peso -**» con «**Incremento di peso**», «**Normalizza i pesi**» o «**Trasferimento da originale**».
1. Per far seguire un solo osso a una parte rigida come un corno, seleziona la parte, scegli quell'osso e aumentane il peso con «**Peso +**» fino al 100%.

- Un vertice di gioco può avere sei ossa, o quattro per il tessuto.
- «**Inquadra osso**» e «**Inquadra influenza**» spostano solo la telecamera.

> **ℹ️ Informazioni**
>
> «**Rig & pesi**» non permette di modificare la posa del rig né di dipingere con un pennello.

</details>

<a id="mesh_editor-10"></a>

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

<a id="mesh_editor-11"></a>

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

<a id="mesh_editor-12"></a>

### Più mesh contemporaneamente

1. Apri un’altra mesh durante una modifica non terminata per aprire una nuova scheda.

- Ogni scheda conserva modifica, selezione, vista e cronologia.
- **Termina** e **Scartare** agiscono sulla scheda visibile.
- Alla chiusura di una scheda o di CDMW viene chiesta conferma per ogni modifica non terminata.

- Fino a quattro schede mantengono aperta la vista 3D.
- Le altre viste si riaprono con le loro modifiche quando le selezioni.
- Se un’operazione scade, si riapre solo la sessione di quella scheda.

<a id="mesh_editor-13"></a>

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

<a id="mesh_editor-14"></a>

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

<a id="mesh_editor-15"></a>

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
- Scegli **Aggiungi cartella della mod...** per una mod costruita con una versione precedente o da qualcun altro. **Continua a modificare** apre la sua mesh finita come nuovo passaggio di modifica, con i materiali, lo scheletro e le texture del gioco.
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

<a id="mesh_editor-16"></a>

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

<a id="mesh_editor-17"></a>

### Esporta PAC come…

- Dopo **Termina la modifica della mesh**, scegli Esporta PAC come… per salvare solo il PAC con un nuovo nome o percorso.
- La destinazione completa viene ricordata; le esportazioni esistenti vengono sovrascritte.
- Non viene creata alcuna cartella mod né alcun rapporto.

Se la modifica richiede file associati o più mesh, usa **Costruisci mod**.

> [!NOTE]
> - La sorgente originale non può essere sovrascritta.
> - Rinominare il PAC non modifica i riferimenti negli altri file di gioco.

<a id="mesh_editor-18"></a>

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

> [!WARNING]
> **Mantieni gli strati sotto (sperimentale)**, nella finestra **Costruisci mod**, impedisce a un indumento modificato di tagliare gli strati di abbigliamento che spunti, come Lowerbody per i pantaloni sotto un cappotto accorciato.

- L'occultamento delle parti intere non cambia.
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

1. Usa Texture per modificare le texture; Aspetto capelli offre anche un passaggio dedicato alla modifica DDS.
1. Usa Crea nuovo oggetto per una nuova identità di equipaggiamento e Posizionamento & Animazioni per il posizionamento dell'equipaggiamento.

Editor di mesh segue la lingua selezionata per l'interfaccia.

> [!NOTE]
> La disponibilità degli strumenti dipende comunque dal formato di origine, dal LOD selezionato e dal percorso di output.

<a id="mesh_editor-19"></a>

### Scorciatoie da tastiera

- Fai prima clic nella finestra perché l’editor riceva i tasti.
- Le scorciatoie attendono mentre scrivi in un campo di testo e un tasto non fa nulla dove il suo pulsante non è disponibile.

- Strumenti: Q Seleziona, G **Sposta**, R **Ruota**, S **Scala**, Shift+G Afferra, Shift+S Leviga, I Gonfia, P Pizzica, Shift+W Piegare.
- Selezione: 1, 2 e 3 scelgono Vertice, Bordo e Faccia. B sceglie Rettangolo e C sceglie **Pennello**. A seleziona tutto, Alt+A cancella la selezione, Ctrl+I la inverte e L seleziona gli elementi collegati. Ctrl con più o meno del tastierino numerico espande o riduce la selezione. Shift+Z alterna tra Visibile e **Raggi X**.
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

<a id="mesh_editor-20"></a>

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

<a id="mesh_editor-21"></a>

### Esempi pratici

**Togliere un mantello da un completo**

1. In Esplora archivi, trova il PAC del completo e scegli **Apri nell'Editor di mesh**.
1. Apri **Parti** e attiva **Colori per parte** per vedere quale parte è il mantello.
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

## Posizionamento e animazioni

<a id="placement_studio"></a>

- **Posizionamento e animazioni** cambia dove un personaggio porta un’arma e quali animazioni la accompagnano, poi salva il risultato come mod per DMM.

1. Scegli **Personaggio**, **Arma** e **Slot** in alto.

- La vista 3D è al centro e le schede sono a destra: **Trasportare**, **Animazioni**, **Modifica**, **Armatura**, **Il tuo mod** e **Avanzate**.
- Il pulsante **?** accanto alle schede apre questa pagina.

**Sposta un’arma altrove sul corpo**

1. Apri **Trasportare**. **Dove è appeso** mostra dove è appesa l’arma e quale mano la tiene. Spiega i punti mancanti, come quello del moschetto di Kliff donna aggiunto da un’altra mod. CDMW può spostare solo punti presenti nei file del gioco.
1. Scegli un punto in **Sposta in**. Il piè di pagina indica cosa fa lo spostamento; passaci sopra con il mouse per vedere ogni riga e ogni file che modifica.
1. Lascia **Specchia sull’altro lato** attivo per un corpo che tiene l’arma nella mano sinistra, come Damiane o un Kliff femminile. Un nuovo punto di attacco appende quindi l’arma nel punto speculare.
1. Premi **Sposta l’oggetto**. L’arma e la sua custodia si spostano insieme, e nient’altro di ciò che è appeso in quel punto si sposta con loro.
1. Facoltativo: apri **Controlla l’adattamento** e premi **Controlla compenetrazioni**, oppure prova un’armatura nella scheda **Armatura** .

**Righe di arma e custodia…** elenca le righe del descrittore di questo corpo che decidono dove sono appese l’arma e la sua custodia.

**Perfeziona posizione o angolo**

- In **Trasportare > Regolazione fine**, scegli in **Regola** se spostare il punto dell’oggetto o quello del corpo. Un punto del corpo condiviso muove tutti gli oggetti elencati nella nota. Puoi salvare la modifica.
- **Sull’altra spalla** specchia un punto della schiena senza corrispondente a destra o a sinistra in ogni file del corpo. Per i punti dell’anca usa **Specchia sull’altro lato** sotto **Dove è appeso**.
- **Appendi come…** copia il punto di un altro oggetto nel file dell’oggetto selezionato. Tutti i modelli che condividono il file cambiano insieme, ad esempio quelli di uno stesso tipo di scudo.
- **Sulla schiena** sposta un tipo di oggetto in un punto del corpo condiviso. Scegli una direzione o rotazione e usa − o + per andare a passi. **Con i file allineati** sposta anche gli altri file associati, come i due foderi. Un solo annullamento li ripristina.
- Inserisci un valore per **Posizione** o **Angolo**, usa le frecce **Sposta a passi** e **Girare** con il loro passo, oppure scegli **Sposta**, **Ruota** o **Inclinazione** sopra la vista e trascina l’oggetto.
- Per ruotare la vista senza spostare l’oggetto, tieni premuto Alt mentre trascini, oppure trascina con il tasto destro del mouse.
- Alterna la vista tra **In mano** e **Metti via** sopra la vista. Il menu **Mostra** sotto la vista mostra o nasconde lo scheletro, le etichette, i punti inutilizzati, le mesh e il corpo pieno.

> [!NOTE]
> Una modifica manuale al punto di un oggetto condiviso da più slot nello stesso file non può essere salvata.

1. Usa **Sposta l’oggetto** per modificare uno slot specifico.

- Le nuove regolazioni del trasporto non sono ancora state provate nel gioco.

**Assegnale estrazioni che raggiungono il nuovo punto**

1. Apri **Animazioni** e scegli **Sostituisci le estrazioni**.
1. Premi **Trova le estrazioni adatte** per vedere quali estrazioni raggiungono ogni punto, oppure **Usa le animazioni di un’altra arma…** per prendere le estrazioni e i rinfoderi di un’altra arma. Vedi ogni file che verrebbe modificato, e puoi guardare il risultato, prima che cambi qualcosa.

**Correggi il momento in cui la mano prende l’arma**

1. Apri **Animazioni > Temporizzazione** e premi **Misura**. Ogni estrazione e rinfodero viene riprodotto per trovare il momento in cui la mano raggiunge l’arma.
1. L’elenco mostra **Da spostare** per impostazione predefinita; scegli **Tutto** per vedere tutte le righe. Seleziona una riga per vederne la distanza sotto la vista.
1. Premi **Sposta tutto al contatto** per spostare ogni passaggio sicuro, oppure seleziona le righe e premi **Sposta selezionati**. I quasi contatti si spostano solo quando li selezioni.

- **Sfoglia** trova e riproduce qualsiasi animazione del gioco.
- Scrivi nella riga di ricerca, restringi per rig e tipo e premi **Riproduci**.

**Modifica un’animazione o creane una nuova**

1. Riproduci un’animazione, apri **Modifica** e scegli **Animazione in riproduzione**. **Questa posa** avvia invece una nuova animazione dalla posa sullo schermo.
1. In **Metti in posa un osso**, scegli un osso o fai clic sulla sua articolazione nella vista, sposta la testina di riproduzione sulla linea temporale sotto la vista e ruota o sposta l’osso. Ogni modifica inserisce lì un fotogramma chiave; tra due fotogrammi chiave l’osso passa gradualmente dall’uno al successivo. Trascina un fotogramma chiave per spostarlo, o fai clic destro su di esso per rimuoverlo.
1. In **Raggiungi un punto con una mano o un piede**, sposta una mano o un piede e il braccio o la gamba si piega per portarli lì. **Fissa qui** lo tiene fermo, come un piede a terra, fino a **Rilascia qui**.
1. In **Tempi e specchiatura**, cambia la velocità, la parte usata, la pausa finale e la distanza percorsa, riproducila al contrario o specchia sinistra e destra.
1. In **Prendi parti del corpo**, scegli una parte, come le braccia, dall’animazione selezionata in **Animazioni**. **Accoda un’altra animazione** riproduce quell’animazione subito dopo questa, fondendole durante la dissolvenza.
1. Per animare in Blender, scegli **Esporta…**, anima le articolazioni in Blender, esporta in glTF 2.0 con l’animazione e scegli **Importa…**. Le ossa vengono abbinate per nome.
1. Controlla **Sostituisce**, che indica l’animazione del gioco che sostituisce, poi scegli **Aggiungi a «Il tuo mod»**. Le copie per la distanza (LOD) non vengono modificate.

**Salva il mod**

1. Apri **Il tuo mod**. Ogni modifica è elencata in parole semplici; togli la spunta a ciò che vuoi escludere, oppure selezionalo e premi **Rimuovi**.
1. Dai un nome al mod, scegli **Cartella mod di DMM** o **Una cartella a mia scelta**, e premi **Salva come mod DMM**.
1. In DMM, seleziona il mod e premi Mount. Il README.txt del mod elenca cosa controllare nel gioco.

Le modifiche ai punti di aggancio di un oggetto in genere si salvano come `.sockets.xml.patch`.

> [!NOTE]
> Un nuovo punto può richiedere l’intero file.

Una mod che contiene l’intero file può prevalere sulla patch.

> [!WARNING]
> **Avanzate** ha un menu a discesa di pagine: l’elenco completo dei punti di attacco con ciò che ognuno influenza, i nuovi punti di attacco, Ossa guidate (sperimentale: il gioco potrebbe non leggere questi file), Comportamento del rig, il retargeting dei grafici delle azioni e le modifiche esatte ai file.

**Annulla** e **Ripeti** coprono anche le modifiche in **Vincoli** e **Comportamento del rig**e sono disponibili anche nell’editor di animazione.

> [!WARNING]
> - **Sperimentale:** le animazioni modificate e nuove, Raggiungi, Fissa, le unioni e la regolazione dei tempi, e i mod salvati da **Il tuo mod** non sono ancora stati provati nel gioco.
> - Controlla il risultato nel gioco prima di farci affidamento.

Ogni volta che lo strumento si apre, confronta le sue copie dei file di gioco con il gioco installato e le aggiorna dopo un aggiornamento.

> [!NOTE]
> - Le modifiche fatte prima di un aggiornamento non possono essere salvate.
> - Anteprime e controlli in questo strumento non dimostrano il comportamento nel gioco; prova il mod nel gioco.

[↑ Contenuto](#contents)

---

<a id="guide-speed-and-prefabs"></a>

## Velocità e prefab

<a id="speed_prefabs"></a>

- **Velocità e prefab** (Creazione) imposta la velocità con cui le cose vengono riprodotte.
- Ha tre pagine: **Velocità animazione**, **Prefab** e **Tabelle di gioco**.

> [!WARNING]
> Tutto qui è sperimentale e i file del gioco vengono solo letti.

**Velocità animazione**

1. Scegli un personaggio e un set. Un set è un grafico delle azioni, come Spada a due mani o Base (gambe). La prima visita legge i grafici delle azioni del gioco e richiede alcuni secondi.
1. Imposta un fattore da 0.1x a 5x: per l'intero set, per un tipo di movimento (attacchi, salti, guardia e parata, schivate, sfoderare e rinfoderare, spostamento, riposo), per Moves named o per un singolo movimento. 2x riproduce al doppio della velocità. Moves named prende parti di nomi di clip, come finish, takedown, e dà il suo fattore a ogni movimento il cui nome di clip ne contiene una. Il fattore proprio di un movimento prevale su Moves named, che prevale su quello del suo tipo; il fattore dell'intero set scala in più la velocità del grafico.
1. Lascia selezionato Modifica anche i grafici collegati: un movimento può essere riprodotto da un altro grafico, quindi una modifica a un solo grafico può non mostrare nulla in gioco.
1. Controlla la Revisione, fai clic su **Esporta mod DMM...**, dai un nome alla mod e fai clic su **Invia a DMM**, poi attivala in DMM e fai clic su Mount. I set esportati con lo stesso nome di mod confluiscono in una sola mod; un set riportato a 1x ne esce.

> [!NOTE]
> **Mostra inutilizzate** sopra le categorie di mosse mostra le categorie che il set selezionato non utilizza.

- Per modificare un intero personaggio in una volta, scegli **Tutti i set elencati** accanto ad **Applica** a.
- I fattori vanno allora a ogni set mostrato nell'elenco (digita in Cerca set per restringerlo), ed Esporta li controlla tutti, ti dice quanti set cambiano e quali restano esclusi, e scrive un'unica mod.
- Il fattore dell'intero set funziona su un set alla volta.

- **Parti da…** inserisce un punto di partenza, come Faster attacks (1.25x) o Slow-motion finishers (0.5x); i numeri sono una prima stima da regolare nel gioco.
- **Una mod di velocità creata da te…** apre la cartella di una mod di velocità scritta da CDMW: i suoi set sono mostrati in grassetto e si aprono con i fattori contenuti nella mod, e la prossima esportazione aggiorna quella mod.

- **Prefab**: scegli una categoria e fai clic su Cerca per elencare i prefab che contengono valori di velocità (telecamere di scena, oggetti rotanti e mossi dal vento, deriva delle nuvole).
- La prima ricerca legge ogni prefab e ne mostra l'avanzamento; le ricerche successive sono rapide.

> [!NOTE]
> Scegli un prefab e l'Ispettore prefab si apre accanto all'elenco con Valori di velocità selezionato.

- Seleziona le righe, fai clic su **Scala** per un fattore..., poi su **Salva modifiche...** e scegli come salvare il prefab.

1. La colonna Valori di velocità mostra quanti valori contiene ogni prefab e quali; i prefab che non ne contengono, o che sono letti solo in parte, sono in grigio e non possono essere scalati.

- Per modificarne molti insieme, digita un fattore accanto a **Scala** i prefab elencati per e fai clic su **Scala** prefab elencati…: CDMW ti dice quanti valori cambiano e quali prefab restano esclusi, poi salva un pacchetto oggetto (al massimo 128 prefab) da aggiungere nella pagina Mod.

- **Tabelle di gioco**: scegli Velocità di movimento dell'IA o Oggetti spinti.
- La tabella si carica qui; seleziona una riga e un valore, digita il nuovo valore e fai clic su **Imposta valore**, poi dai un nome alla mod e fai clic su **Scrivi mod DMM…**.
- Per modificare molte righe insieme, digita una parte del loro nome nella ricerca, scegli la velocità accanto a Moltiplicare, digita un fattore e fai clic su Aggiungi righe corrispondenti; il valore di gioco di ogni riga viene moltiplicato e le modifiche si aggiungono a Modifiche in questa mod.

> [!WARNING]
> - **Sperimentale:** le finestre di velocità e la velocità del grafico hanno funzionato in gioco quando sono state cambiate con Crimson Live **Edit**.
> - Le modifiche di velocità a prefab e tabelle di gioco non sono state provate in gioco, e le velocità degli effetti (emettitori) nei prefab non sono ancora modificabili perché CDMW non legge quei prefab fino a quel punto.
> - Per provare le velocità nel gioco in esecuzione senza una mod, usa Crimson Live **Edit**.
> - Le app di IA raggiungono tutto questo tramite gli strumenti di velocità sperimentali.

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

Gestione delle mod ha due schede: **Pacchetti di oggetti** invia pacchetti di oggetti CDMW a DMM, mentre **Montate in DMM** esamina ciò che DMM monta attualmente per il gioco.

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
- **Impostazioni / Aspetto** controlla il tema condiviso, la memoria delle dimensioni dei pannelli, tutte le 14 lingue integrate dell’app e i file di lingua personalizzati importati, i caratteri, la densità, i colori del registro e dell’anteprima e le impostazioni grafiche 3D predefinite. I font dell’interfaccia, degli elenchi e del log accettano dimensioni da 6 a 16 pt. **Impostazioni di anteprima...** apre la finestra completa esistente delle impostazioni di anteprima e riutilizza gli stessi controlli attivi e valori memorizzati.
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
| Editor di mesh | Selezionare per numeri, spostare, ruotare e scalare, trovare zone del corpo tramite le loro ossa e scolpirle con i pennelli, leggere e modificare i valori dei vertici, cambiare topologia, pesi, morph, riadattamento, tessuto e livelli, avviare gli Strumenti per capelli e usarne il pannello e l'anteprima del movimento, selezionare, nascondere e isolare isole della mesh, aprire un file o un solo pezzo di un set, chiudere e cambiare documenti, saltare nella cronologia, attivare e disattivare le sovrapposizioni della vista, impostare la camera e la vista, terminare, esportare e costruire la mod. | `mesh_*` |
| Texture | Tratti, regolazioni, livelli, selezioni e riempimenti nell’Editor di texture, selezioni dalle facce selezionate nell’Editor di mesh e facce sotto un pixel, lettura e scrittura di pixel per area, mappe generate e Texture > Sostituisci, Ricolorare e Aumenta risoluzione. | `textures_*` |
| Crea nuovo oggetto | I campi di ogni passaggio, il modello e il suo posizionamento, effetti e vantaggi, gli editor avanzati, il piano, Costruisci, **Invia a DMM** e le bozze. | `new_item_*` |
| Posizionamento e animazioni, Velocità e prefab | Socket, chiavi e clip, vincoli, impostazioni del rig, riproduzione e salvataggio della mod; velocità, valori dei prefab e le loro mod. | `placement_*`, `speed_*` |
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
| Cosa hai cambiato in questa sessione? | L’app IA legge le chiamate IA recenti ed elenca ogni chiamata che ha modificato, scritto o eliminato qualcosa, se l’hai approvata e cosa può riprendere Annulla. | `cdmw://calls/recent`, `app_undo` |
| Quale argomento dell’Aiuto spiega l’output esatto? | L’app IA cerca nell’Aiuto di CDMW e risponde con l’argomento e il suo indirizzo sul Wiki. | `app_manual` |

### Prompt guidati e risorse

- Le app IA che offrono i prompt MCP mostrano quattro punti di partenza forniti da CDMW.
- Ognuno ricorda all’app IA che è un aiuto che tu supervisioni.

| Prompt | Cosa avvia |
| --- | --- |
| `find_and_extract` | Trovare file negli archivi del gioco ed estrarli in una cartella che indichi. |
| `edit_mesh_supervised` | Fare una modifica al modello che descrivi, un turno annullabile alla volta. |
| `make_new_item` | Preparare una bozza di Crea nuovo oggetto che poi controlli. |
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

- Dopo un arresto del codice nativo, la cartella `logs` del profilo conserva un piccolo dump e il relativo rapporto di testo.
- Se il processo degli archivi si arresta, **Copia rapporto di errore** include il codice di uscita del processo e spiega i codici di arresto più comuni di Windows.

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

[Indice completo dei messaggi (JSON)](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/index.json#sha256=e73087124c3399588dfe698f460d7ebcfb6d7baa9baeeb8d6dc81a3ba96ae2de)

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

[Messaggi e file sorgente di questi codici](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/codes-native_tools.txt)

[File o risorse mancanti](#errors-recovery-missing): `CDMW_MESH_INTERACTION_SESSION_NOT_FOUND`, `EmbeddedWindowError::WindowHandleUnavailable`, `ReplayError::InvalidOrdinal`, `TextureError::Truncated`, `missing`, `missing_input`, `missing_job_results`, `missing_report`, `missing_report_items`, `placement_missing`

[Programmi ausiliari mancanti o incompatibili](#errors-recovery-helper): `native_helper_missing`

[Accesso negato](#errors-recovery-permission): `access_denied`

[File in uso](#errors-recovery-locked): `CDMW_MESH_INTERACTION_BUSY`, `InteractionError::Busy`, `LoaderError::Busy`

[Operazioni annullate](#errors-recovery-cancelled): `ArchiveError::Cancelled`, `HairError::Cancelled`, `OracleError::Cancelled`

[Operazioni non supportate](#errors-recovery-unsupported): `ArchiveError::UnsupportedCompression`, `ArchiveError::UnsupportedEncryption`, `CDMW_FULL_ARCHIVE_UNSUPPORTED`, `EmbeddedWindowError::UnsupportedPlatform`, `FormatError::InvalidMagic`, `FormatError::UnsupportedExtension`, `FormatError::UnsupportedLayout`, `TextureError::UnsupportedDecode`, `invalid_decode_request`

[Dati del file non validi o incompleti](#errors-recovery-format): `ArchiveError::DecodedSize`, `ArchiveError::InvalidPayloadIndex`, `ArchiveError::PayloadRange`, `ArchiveError::SparseDds`, `ArchiveError::Truncated`, `FormatError::InvalidHeader`, `FormatError::NonFiniteGeometry`, `FormatError::ParDecompression`, `MaterialSidecarError::InvalidEncoding`, `SessionError::InvalidPayload`, `TextureError::InvalidHeader`, `TextureError::InvalidPixelPayload`, `TextureError::TruncatedPayload`, `native_decode_failed`, `preparation_mismatch`

[Valori o selezioni non validi](#errors-recovery-input): `ArchiveError::InvalidArchiveRoot`, `ArchiveError::InvalidPathOffset`, `CDMW_FULL_ARCHIVE_INVALID_ARGUMENT`, `CDMW_MESH_AUTHORITY_REJECTED`, `CDMW_MESH_INTERACTION_INVALID_ARGUMENT`, `CDMW_MESH_INTERACTION_INVALID_SIZE`, `CDMW_MESH_INTERACTION_INVALID_STATE`, `CDMW_MESH_INTERACTION_REJECTED`, `EmbeddedWindowError::InvalidParentHandle`, `EmbeddedWindowError::UnexpectedWindowHandle`, `FormatError::InvalidSkeleton`, `HairError::Invalid`, `InteractionError::InvalidShape`, `InteractionError::InvalidTransition`, `MeshError::InvalidSource`, `RenderError::InvalidOverlay`, `RenderError::InvalidSnapshot`, `SessionError::InvalidManifest`, `TextureError::InvalidDimensions`, `chart_event_out_of_scope`, `descriptor_out_of_scope`, `invalid_encode_request`, `invalid_path`, `invalid_png_input`, `invalid_report_json`, `model_mismatch`, `orientation_zone_mismatch`, `preparation_blocked`, `preparation_invalid`, `unknown_operation`

[Limiti di risorse e formati](#errors-recovery-limits): `ArchiveError::CountOverflow`, `ArchiveError::EntryTooLarge`, `ArchiveError::IndexTooLarge`, `ArchiveError::PathLimit`, `ArchiveError::TooManyEntries`, `CDMW_FULL_ARCHIVE_BUFFER_TOO_SMALL`, `CDMW_MESH_INTERACTION_BUFFER_TOO_SMALL`, `FormatError::InvalidIndex`, `FormatError::ResourceLimit`, `FormatError::Truncated`, `InteractionError::ShapeLimit`, `MaterialSidecarError::ResourceLimit`, `MeshError::ResourceLimit`, `OracleError::CountOverflow`, `TextureError::ResourceLimit`, `path_too_long`

[Nessun elemento da elaborare](#errors-recovery-empty): `ArchiveError::EmptyPath`, `EvidenceError::InvalidDestination`, `FormatError::EmptyGeometry`, `RenderError::SurfaceFormat`

[Output esistente o in conflitto](#errors-recovery-conflict): `EvidenceError::DestinationExists`, `OracleError::DestinationExists`, `overwrite_rejected`

[Stato modificato o non aggiornato](#errors-recovery-stale): `ArchiveError::SourceChanged`, `CDMW_MESH_INTERACTION_REVISION_MISMATCH`, `InteractionError::StaleSnapshot`, `MeshError::StaleHandle`, `preparation_source_changed`

[Errori grafici e di rendering](#errors-recovery-gpu): `RenderError::Device`, `RenderError::GpuFault`, `RenderError::NoAdapter`, `RenderError::ResourceLimit`, `RenderError::Surface`, `RenderError::SurfaceFrame`, `TextureError::UnsupportedUpload`

[Impostazioni, schemi e versioni](#errors-recovery-configuration): `CDMW_MESH_INTERACTION_UNSUPPORTED_VERSION`, `SessionError::Protocol`

[Errori di output e pubblicazione](#errors-recovery-write): `animation_family_mismatch`, `atomic_publication_failed`, `descriptor_file_out_of_scope`, `socket_file_out_of_scope`

[Errori inattesi o inoltrati](#errors-recovery-internal): `ArchiveError::Io`, `ArchiveError::Lz4`, `ArchiveError::PartialDds`, `ArchiveError::PathCycle`, `CDMW_FULL_ARCHIVE_FORMAT_ERROR`, `CDMW_FULL_ARCHIVE_IO_ERROR`, `CDMW_MESH_INTERACTION_INTERNAL_ERROR`, `CDMW_MESH_INTERACTION_SESSION_EXISTS`, `EvidenceError::Io`, `EvidenceError::Json`, `HairError::Budget`, `InteractionError::Mesh`, `LoaderError::Disconnected`, `MeshError::EmptyOperation`, `MeshError::Invariant`, `MeshError::MissingLod`, `OracleError::Evidence`, `OracleError::Io`, `OracleError::Json`, `RenderError::Texture`, `ReplayError::Interaction`, `ReplayError::Mesh`, `SessionError::Io`, `SessionError::Json`, `accepted`, `animation_out_of_scope`, `case_left_behind`, `case_not_handled`, `destination_unrecorded`, `donor_risk`, `foreign_command`, `io_error`, `large_replacement`, `locked`, `native_item_failed`, `nonzero_returncode`, `operation_conflict`, `orientation_unreviewed`, `preview_deferred_by_environment`, `shared_socket_modified`, `undefined_socket`, `unsafe_dds_input`

</details>

<a id="errors-archive"></a>

<details>
<summary><strong>Operazioni sugli archivi</strong></summary>

Questi codici provengono dal processo degli archivi, dal collegamento con CDMW o dal ripristino del catalogo. La lettura, ricerca o esportazione interessata si ferma; l'errore da solo non indica un archivio corrotto. Verifica percorso e fase segnalati. Chiudi operazioni concorrenti, controlla accesso e spazio libero e riprova. Dopo aggiornamenti del gioco o delle mod, riesamina le fonti attuali. Per ausiliari mancanti o incompatibili usa una distribuzione CDMW completa e coerente. Arresti, errori di protocollo o timeout ripetuti richiedono il rapporto copiato.

[Messaggi e file sorgente di questi codici](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/codes-archive.txt)

**`backend_incompatible`**

L'ausiliario o la libreria degli archivi non funziona con questa versione o architettura. Usa componenti corrispondenti.

**`dispatch_failed`**

CDMW non ha potuto inviare la richiesta all'archivio. Esamina l'eccezione e riprova dopo aver ripristinato la connessione.

**`export_destination_protected`**

CDMW non scrive nella cartella del gioco né nella cache degli archivi. La destinazione dell'esportazione si trova in una di esse, ne contiene una o vi conduce tramite un collegamento; scegli una cartella al di fuori di entrambe, senza giunzioni né collegamenti simbolici nel percorso, ed esporta di nuovo.

**`file_sharing`**

Un altro processo blocca il file in modo incompatibile. Chiudi l'operazione concorrente e riprova.

**`invalid_archive`**

Il lettore nativo ha rifiutato il formato dell'archivio. Verifica che indice e dati corrispondano; questo codice da solo non dimostra un danneggiamento.

**`invalid_data`**

Il processo ausiliario ha trovato dati con una struttura inattesa. Conserva l'input e includi i dettagli nel rapporto.

**`item_names_unavailable`**

Non è stato possibile preparare il catalogo dei nomi degli oggetti. Controlla l'origine o l'avviso di indicizzazione e ripeti la scansione.

**`operation_timeout`**

L'operazione del motore ha superato il limite di tempo. Esamina l'ultima fase e riprova dopo aver risolto la causa.

**`permission_denied`**

Il sistema operativo ha negato l'accesso al file. Controlla autorizzazioni della cartella e protezione del file.

**`protocol_failure`**

La comunicazione con il processo degli archivi era non valida o incompleta. Riavvia con componenti corrispondenti e segnala i guasti ripetuti.

**`source_missing`**

Un file o una cartella di origine non esiste più. Controlla il percorso configurato e ripeti la scansione.

**`startup_timeout`**

L'ausiliario degli archivi non era pronto entro il limite di avvio. Controlla file mancanti, blocchi di sicurezza e parte finale del registro diagnostico.

**`unknown_error`**

Il componente in errore non ha fornito un codice riconosciuto. Conserva messaggio completo e rapporto diagnostico.

**`unsupported_operation`**

Il motore non supporta l'operazione o l'input richiesto. Usa un percorso supportato.

**`worker_failure`**

Il processo ausiliario ha generato un'eccezione non classificata. Per la diagnosi serve il dettaglio completo.

**`worker_missing`**

Manca l'eseguibile degli archivi o una libreria necessaria. Ripristina un'installazione CDMW completa con componenti corrispondenti.

Codici a cui si applicano le indicazioni sopra: `backend_unavailable`, `client_shutdown`, `duplicate_request`, `invalid_result`, `invalid_stream_payload`, `process_start_failed`, `protocol_mismatch`, `query_recovery_failed`, `recovery_fingerprint_changed`, `recovery_open_failed`, `recovery_session_missing`, `request_stalled`, `stale_generation`, `stale_response`, `unsupported_ignored_folders`, `worker_crashed`, `write_failed`

</details>

<a id="errors-mesh_runtime"></a>

<details>
<summary><strong>Esecuzione dell&#x27;Editor mesh</strong></summary>

Questi codici stabili identificano consegna dei materiali, modifiche della vista, sessioni di editing, riscrittura e pubblicazione dei pacchetti. Per texture mancanti risolvi le dipendenze importate. Se il renderer fallisce, conserva una bozza completata e riapri l'editor. Attendi le modifiche pendenti; annulla una modifica rifiutata o torna all'ultima mesh accettata. Controlla l'uscita prima di ritentare una generazione fallita. I codici di generazione obsoleta normalmente scartano una vecchia risposta senza richiedere azioni, salvo che anche l'operazione corrente sia bloccata.

[Messaggi e file sorgente di questi codici](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/codes-mesh_runtime.txt)

**`EDIT_FINISH_PENDING_COMMANDS`**

La finalizzazione attende comandi di modifica pendenti. Lasciali terminare prima di concludere.

**`EDIT_REQUEST_STALE`**

La risposta di modifica appartiene a una richiesta precedente e non può cambiare la mesh attuale.

**`EDIT_SELECTION_GENERATION_MISMATCH`**

La selezione appartiene a un'altra generazione della mesh. Seleziona nuovamente la geometria desiderata.

**`EDIT_SESSION_RECOVERY_REQUIRED`**

La sessione di modifica non può proseguire in sicurezza. Torna all'ultima mesh accettata o alla bozza salvata.

**`MAT_COMPILE_FAILED`**

La compilazione del materiale è fallita. Esamina il dettaglio del compilatore e riprova con il materiale interessato.

**`MAT_IMPORT_MANIFEST_MISSING`**

Mancano i metadati delle texture importate. Risolvi le texture o reimportale insieme al manifesto.

**`MAT_NO_TEXTURE_RESOURCES`**

Non sono state risolte risorse texture utilizzabili. Controlla importazione e percorsi delle texture.

**`MAT_PUBLICATION_SEND_FAILED`**

L'aggiornamento del materiale non ha raggiunto il renderer. Riapri l'editor e riprova.

**`MAT_PUBLICATION_STALE`**

Un risultato del materiale più recente ha sostituito questo; il risultato obsoleto viene ignorato.

**`MAT_REQUIRED_TEXTURE_MISSING`**

Manca una texture necessaria. Ripristina il file o risolvi nuovamente la dipendenza.

**`MAT_ROLE_ACK_TIMEOUT`**

Il renderer non ha confermato in tempo l'aggiornamento del materiale. Riprova per quel materiale e segnala i timeout ripetuti.

**`MAT_ROLE_UPDATE_REJECTED`**

Il renderer ha rifiutato un aggiornamento del materiale. Controlla il motivo prima di riprovare.

**`PACKAGE_ATOMIC_COMMIT_FAILED`**

Non è stato possibile pubblicare il pacchetto preparato. Prima di riprovare controlla destinazione, autorizzazioni ed errore completo.

**`PACKAGE_RESOURCE_REFERENCE_MISSING`**

Il pacchetto fa riferimento a una risorsa assente. Ripristina la dipendenza prima di ricrearlo.

**`RENDERER_GENERATION_RETIRED`**

La risposta proviene da un'istanza del renderer dismessa e viene ignorata.

**`RENDERER_PROCESS_UNAVAILABLE`**

Il renderer non è in esecuzione o non è raggiungibile. Conserva il lavoro accettato e riapri l'editor.

**`VIEW_MODE_SEND_FAILED`**

La richiesta della modalità di visualizzazione non ha raggiunto il renderer. Riapri l'editor.

**`VIEW_MODE_STALE_UPDATE`**

La risposta della modalità di visualizzazione appartiene a uno stato precedente e viene ignorata.

**`WRITEBACK_EXACT_WRITER_REQUIRED`**

Il sistema di scrittura esatta richiesto non è disponibile. Usa un'uscita supportata; non forzare la riscrittura.

**`WRITEBACK_OUTPUT_SIGNATURE_MISMATCH`**

L'uscita ricostruita non corrisponde alla firma di formato prevista. Fermati e segnala il controllo fallito.

**`WRITEBACK_PROVENANCE_MISSING`**

La riscrittura non può dimostrare l'origine della geometria modificata. Torna alla mesh accettata e al pacchetto modificabile corrispondente.

**`WRITEBACK_TOPOLOGY_UNSUPPORTED`**

La modifica di topologia non è scrivibile in sicurezza con questa uscita. Annullala o usa Free Edit.

</details>

<a id="errors-topology"></a>

<details>
<summary><strong>Topologia e provenienza</strong></summary>

La ricostruzione esatta richiede una relazione dimostrata tra geometria modificata e mesh originale. Questi blocchi rifiutano l'uscita se falliscono tale relazione, la struttura supportata o la conservazione dei byte. Annulla la modifica non supportata o torna al pacchetto modificabile originale; usa Free Edit per un pacchetto di modifica esterno quando l'uscita esatta per il gioco non è disponibile. Non inventare identità dei vertici né rimuovere i controlli di provenienza. Ogni sezione PAC ammette fino a 65.535 vertici e ogni riga di skinning supportata fino a sei influenze positive.

[Messaggi e file sorgente di questi codici](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/codes-topology.txt)

**`TOPOLOGY_BOUNDS_EXCEED_SOURCE`**

La geometria ricostruita supera i limiti supportati dalla struttura originale.

**`TOPOLOGY_CONTRACT_UNSUPPORTED`**

La versione o struttura del contratto di topologia non è supportata.

**`TOPOLOGY_EMPTY_SUBMESH_UNSUPPORTED`**

La modifica lascerebbe una sottomesh vuota, non scrivibile con questo percorso di ricostruzione.

**`TOPOLOGY_FACE_ORIGIN_INVALID`**

Una faccia di uscita non ha una corrispondenza valida con la faccia originale.

**`TOPOLOGY_OPERATION_NOT_REBUILDABLE`**

Questa operazione di topologia non rientra fra quelle supportate dalla scrittura esatta.

**`TOPOLOGY_PAC_INDEX_LIMIT_EXCEEDED`**

La sezione supera la capacità PAC di vertici o indici.

**`TOPOLOGY_PROTECTED_BYTES_DIVERGE`**

Sono cambiati inaspettatamente byte che la scrittura esatta deve preservare.

**`TOPOLOGY_PROVENANCE_REQUIRED`**

La modifica non ha una provenienza utilizzabile rispetto alla geometria originale.

**`TOPOLOGY_REVISION_DISCONTINUOUS`**

Le modifiche di topologia concatenate non formano una cronologia continua di revisioni.

**`TOPOLOGY_SKIN_INFLUENCE_CAPACITY_EXCEEDED`**

Un vertice derivato richiede più influenze ossee di quante la riga supportata possa contenere.

**`TOPOLOGY_VERTEX_ORIGIN_INVALID`**

Un vertice di uscita ha indici di origine o pesi di miscelazione non validi.

</details>

<a id="errors-mesh_validation"></a>

<details>
<summary><strong>Convalida e importazione delle mesh</strong></summary>

Questi risultati provengono da analisi delle mesh, revisione dell'importazione, convalida delle operazioni e controlli d'esportazione. Un blocco impedisce la ricostruzione interessata; avvisi e differenze richiedono esame. Correggi parte, faccia, vertice, materiale o file accessorio indicato e riconvalida. Conserva originali e identità corrispondenti. Ripristina gli accessori rimossi o usa una modifica supportata invece di forzare una sostituzione incompatibile. Segnala anche se fallisce un input valido non modificato.

[Messaggi e file sorgente di questi codici](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/codes-mesh_validation.txt)

Codici a cui si applicano le indicazioni sopra: `BONE_DATA_CHANGED`, `EMPTY_MESH_ASSET`, `FALLBACK_SCAN_REBUILD_BLOCKED`, `INVALID_INDEX_RANGE`, `INVALID_VERTEX_POSITION`, `LOD_COUNT_CHANGED`, `MATERIAL_SLOT_COUNT_CHANGED`, `NORMAL_DATA_MISSING`, `RAW_VERTEX_RECORDS_CHANGED`, `SOURCE_INDEX_COUNT_CHANGED`, `SOURCE_INDEX_MAP_MISSING`, `SOURCE_VERTEX_MAP_MISSING`, `SOURCE_VERTEX_OFFSET_CHANGED`, `SUBMESH_COUNT_CHANGED`, `SUBMESH_INDEX_COUNT_CHANGED`, `SUBMESH_VERTEX_COUNT_CHANGED`, `TANGENT_DATA_MISSING`, `UNKNOWN_FIELDS_CHANGED`, `UNKNOWN_SECTIONS_CHANGED`, `UV_DATA_MISSING`, `VERTEX_STRIDE_CHANGED`, `bad_edit`, `bad_item_table`, `bad_layout`, `bad_model`, `bad_patch_table`, `bad_reference`, `bad_section`, `bad_type_table`, `blocked_edit_operation`, `bone_weight_row_mismatch`, `bounds_mismatch`, `cloth_guide.collapsed_triangles`, `cloth_guide.flat_triangles`, `cloth_guide.guide_limit`, `cloth_guide.invalid_influences`, `cloth_guide.layout`, `cloth_guide.needs_reduce_skinning`, `cloth_guide.non_manifold_edge`, `cloth_guide.nothing_left`, `cloth_guide.painted_lod_unused`, `cloth_guide.painted_no_source`, `cloth_guide.pins`, `cloth_guide.pins_misaligned`, `cloth_guide.reduced`, `cloth_guide.riding_pieces`, `cloth_guide.rule`, `cloth_guide.unheld_piece`, `degenerate_face`, `disallowed_edit_operation`, `duplicate_face`, `empty_mesh`, `empty_part`, `failed`, `inferred_parse_confidence`, `invalid_arguments`, `invalid_bone_index`, `invalid_bone_weight`, `invalid_face`, `invalid_face_index`, `invalid_operation_submesh`, `invalid_safe_skin_weight_row`, `invalid_vertex_position`, `large_scale_bounds`, `lod_count_changed`, `lod_identity_changed`, `lod_submesh_count_changed`, `malformed`, `material_slot_changed`, `material_slot_count_changed`, `material_slot_count_mismatch`, `mesh_edit_dotnet_save_failed`, `missing-sidecars`, `missing-uvs`, `missing_edit_operation`, `missing_edit_operations`, `missing_material_slot`, `missing_normals`, `missing_referenced_texture`, `missing_skeleton_metadata`, `missing_tangents`, `missing_texture_reference`, `no_op_roundtrip_not_passed`, `no_op_roundtrip_tolerant_differences`, `no_op_roundtrip_unexpected_differences`, `nonzero_padding`, `not_built`, `not_found`, `operation_source_map_invalid`, `operation_source_map_missing`, `operation_vertex_count_mismatch`, `original-sidecar-baseline-missing`, `paired-pamlod-restored`, `part_has_no_faces`, `preserved_unnormalized_bone_weights`, `refused`, `selected-sidecar-no-bindings`, `sidecar-binding-targets-changed`, `sidecar-bindings-added`, `sidecar-bindings-missing`, `sidecar_material_name_changed`, `sidecar_texture_path_changed`, `sidecar_warning`, `skin_weight_layout_unproven`, `skin_weight_operation_requires_exact_pac`, `skin_weight_palette_changed`, `skin_weight_protected_influences_present`, `skin_weight_source_map_changed`, `skin_weight_source_offsets_changed`, `skin_weight_topology_changed`, `skinning_count_mismatch`, `skinning_data_changed`, `source_index_count_changed`, `source_vertex_map_invalid`, `source_vertex_map_missing`, `source_vertex_offsets_changed`, `submesh-count-drift`, `submesh_index_count_changed`, `submesh_vertex_count_changed`, `supplemental-targets-restored`, `tangent_count_mismatch`, `texture_reference_changed`, `too_large`, `too_many_bone_influences`, `topology_operation_contract_unsupported`, `topology_operation_metadata_missing`, `topology_operation_provenance_missing`, `unknown_fields_changed`, `unknown_parse_confidence`, `unknown_sections_changed`, `unknown_tool`, `unmapped-sidecar-targets`, `unnormalized_bone_weights`, `unproven_edit`, `unproven_layout`, `unproven_type`, `unreached_items`, `unsafe_parse_confidence`, `unsupported_edit_operation`, `unsupported_mesh_format`, `unsupported_operation_lod`, `unsupported_sdk`, `unsupported_{mesh_format}_topology_change`, `untracked_edit_channel`, `uv_count_mismatch`, `verification_failed`, `vertex_stride_changed`, `zero_scale_bounds`, `{code}_blocks_rebuild`

</details>

<a id="errors-panels"></a>

<details>
<summary><strong>Riepiloghi della mesh e ripristino</strong></summary>

Questi codici indicano che un pannello non può fornire un riepilogo o una convalida aggiornati. Non deve presentare una vecchia istantanea Python come mesh nativa attuale. Attendi la fine della modifica, riseleziona la mesh e aggiorna il rapporto. Se persiste, riapri l'ultima bozza accettata e segnala il problema. L'assenza di riepilogo non è una convalida riuscita.

[Messaggi e file sorgente di questi codici](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/codes-panels.txt)

Codici a cui si applicano le indicazioni sopra: `mesh_editor_ui_state_invariant_failed`, `native_compare_snapshot_unavailable`, `native_skeleton_snapshot_unavailable`, `native_uv_snapshot_unavailable`, `native_workspace_snapshot_unavailable`, `rebuild_cancelled`, `rebuild_worker_failed`, `unexpected_{panel_name.value}_summary_failure`, `validation_worker_failed`, `{panel_name.value}_provider_unavailable`

</details>

<a id="errors-new_item"></a>

<details>
<summary><strong>Convalida di Crea nuovo oggetto</strong></summary>

Questi codici provengono dalla specifica dell'oggetto e dalle regole di modifica. Il campo o passaggio indica cosa correggere; gli errori bloccano piano o uscita, gli avvisi descrivono scelte sperimentali o insolite. Correggi intervalli, identificatori e nomi obbligatori, carica i riferimenti, scegli record compatibili e applica posizionamenti o effetti in sospeso prima di ricreare il piano. Un riferimento mancante può indicare cambiamenti al modello o ai dati del gioco. Non usare ID grezzi indovinati.

[Messaggi e file sorgente di questi codici](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/codes-new_item.txt)

Codici a cui si applicano le indicazioni sopra: `authoring.invalid`, `body_visibility.invalid`, `bonuses.levels`, `bonuses.range`, `buy_price.duplicate`, `buy_price.level`, `buy_price.not_in_template`, `buy_price.range`, `desc_key.needed`, `desc_key.same_as_name`, `effect.emitters.invalid`, `effect.layer.invalid`, `effect.layers.limit`, `effect.look.color`, `effect.look.unproven`, `effect.look.{name}`, `effect.offset`, `effect.rotation`, `effect.scale`, `effect.shape`, `effect.unknown`, `effect.unproven`, `enhancement.own_unproven`, `enhancement.shared`, `glow.invalid`, `icon.generated_for_template_model`, `internal_name.empty`, `internal_name.same_as_template`, `internal_name.shape`, `internal_name.taken`, `item_behavior.invalid`, `item_definition.invalid`, `item_groups.ignored`, `item_groups.unknown`, `item_inventory.invalid`, `item_key.range`, `item_key.taken`, `item_property.range`, `item_settings.invalid`, `item_settings.use_model`, `item_stats.invalid`, `max_stack.range`, `model_placement_not_applied`, `names.empty`, `names.english_missing`, `names.language_unknown`, `placement.insert_unsupported`, `placement.none`, `placement.old_item_missing`, `placement.old_item_not_in_store`, `placement.price`, `placement.price_ignored`, `placement.price_missing`, `placement.stock_count`, `placement.store_missing`, `placement.store_unknown`, `placement.swap_not_for_dmm`, `price.duplicate`, `price.not_in_template`, `price.range`, `recipes.inputs`, `recipes.keys`, `recipes.outputs`, `rewards.route`, `shader_controls.invalid`, `slots.capacity`, `slots.experimental`, `slots.no_stat_block`, `slots.range`, `slots.too_many`, `slots.unknown_material`, `sockets.no_stat_block`, `sockets.not_gear`, `sockets.range`, `sockets.too_many`, `sockets.unknown_item`, `sockets.unproven`, `stat.duplicate`, `stat.level`, `stat.not_in_template`, `stat.range`, `stat.unknown_status`, `stem.same_as_template`, `stem.shape`, `stem.taken`, `stem.unused`, `surface_settings.invalid`, `template.mismatch`, `template.missing`, `template.no_owned_stems`, `template.no_stat_block`, `template.not_equipment`, `template.placement`, `template.unknown`, `translucency.invalid`, `variant.dye`, `variant.glow`, `variant.material`, `variant.placement`, `variant.translucency`, `variant_placement_not_applied`, `{field_name}.shape`, `{field_name}.taken`, `{field_name}.unconventional`

</details>

<a id="errors-dds"></a>

<details>
<summary><strong>Ispezione delle texture DDS</strong></summary>

Questi controlli esaminano intestazione DDS, formato, dimensioni, mipmap e dati prima dell'uso o esportazione. Gli esiti fatali rifiutano dati non sicuri. Riesporta dalla texture originale con un formato supportato e una catena mipmap completa; controlla file troncati e spazio libero. Preserva le mappe tecniche. Informazioni come dati validi o registrazione PATHC richiesta descrivono il formato, non una corruzione.

[Messaggi e file sorgente di questi codici](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/codes-dds.txt)

Codici a cui si applicano le indicazioni sopra: `bad_dimensions`, `bad_header_size`, `bad_magic`, `bad_pixel_format_size`, `depth_zero`, `dx10_header_too_short`, `effective_last4`, `header_too_short`, `last4_mismatch`, `mip_count_zero`, `missing_mips`, `non_power_of_two_dims`, `overlay_patched`, `payload_size_valid`, `payload_truncated`, `requires_pathc`, `unknown_alpha_layout`, `unknown_dxgi_format`, `unknown_fourcc`, `unknown_luminance_layout`, `unknown_pixel_format_flags`, `unknown_rgb_layout`

</details>

<a id="errors-materials"></a>

<details>
<summary><strong>Materiali e associazioni delle texture</strong></summary>

Questi diagnostici provengono da ispezione dei materiali importati, sintesi dell'anteprima e controlli dei materiali del pacchetto. Possono dipendere da file mancanti, ruoli delle texture errati, funzioni shader non supportate o file accessori cambiati. Ricollega le texture corrette e verifica alfa, spazio colore, mappe normali e canali impacchettati. Le informazioni su sintesi o ripiego descrivono scelte dell'anteprima, non dimostrano che la mod sia guasta. Esamina materiale e dipendenze esportate; un'anteprima riuscita non prova la compatibilità col gioco.

[Messaggi e file sorgente di questi codici](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/codes-materials.txt)

Codici a cui si applicano le indicazioni sopra: `base_texture_used_as_emissive`, `compiler_failed`, `compiler_fallback`, `compiler_manifest_invalid`, `compiler_owner_conservation_failed`, `generated_base_luminance_capped`, `generated_channel_encode_failed`, `generated_channel_missing`, `generated_channel_outside_owned_root`, `inspection_failed`, `material_synthesis_budget_exceeded`, `material_synthesis_fallback`, `missing_payload`, `multi_role_texture_binding`, `neutral_metal_base_synthesized`, `no_reliable_full_base_albedo`, `normal_format_not_bc5`, `normal_srgb_format`, `normal_y_policy`, `normal_y_policy_unconfirmed`, `source_alpha_from_texture_channel`, `source_alpha_intent_without_opacity_evidence`, `source_alpha_without_opacity_texture`, `source_base_texture_bound_as_emissive`, `source_base_texture_bound_as_normal`, `source_emissive_scalar_no_texture`, `source_legacy_fixed_function_workflow`, `source_material_response_texture_bound_as_base`, `source_missing_base_color`, `source_missing_emissive`, `source_missing_metalness`, `source_missing_roughness`, `source_missing_roughness_metalness`, `source_missing_{channel}`, `source_packed_a_channel_technical`, `source_spec_gloss_derived_material_channels`, `source_spec_gloss_texture_as_base_color`, `source_spec_gloss_texture_bound_as_base`, `source_vertex_alpha_opacity`, `source_vertex_color_present`, `technical_slot_srgb_format`, `texture_bound_to_visible_and_technical_roles`, `texturelayer_kept_masked`, `uncompressed_channel_order`, `visible_color_linear_format_review`, `visible_color_technical_format`

</details>

<a id="errors-independent"></a>

<details>
<summary><strong>Oggetti indipendenti e prove sui salvataggi</strong></summary>

Questi sono diagnostici di isolamento e prova per oggetti indipendenti sperimentali. Descrivono file condivisi, dipendenze o prove di sessione cambiate o incomplete; non dimostrano la sicurezza dei salvataggi. Ripristina una selezione coerente di pacchetti e la ricevuta corrispondente, conserva backup verificati e segui il ripristino documentato. Non alterare una ricevuta per nascondere discrepanze né rimuovere un oggetto da un salvataggio basandoti solo su un codice informativo.

[Messaggi e file sorgente di questi codici](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/codes-independent.txt)

Codici a cui si applicano le indicazioni sopra: `borrowed-contribution-resources`, `existing-content-edits`, `no-new-item`, `package-dependency`, `shared-file-composition`, `shared-integration`, `unverified-resource-assessment`, `unverified-resource-boundaries`

</details>

<a id="errors-capture"></a>

<details>
<summary><strong>Diagnostica di acquisizione e confronto</strong></summary>

Questi identificatori provengono dagli strumenti di acquisizione e confronto. Alcuni segnalano azioni riuscite; altri finestre, immagini o confronti indisponibili o diversi dal riferimento. Controlla finestra, messa a fuoco, permessi di acquisizione e condizioni di riferimento equivalenti. Differenze di colore e luminosità sono suggerimenti di verifica, non correzioni automatiche o prove di fedeltà al gioco. Conserva immagine originale e dettagli.

[Messaggi e file sorgente di questi codici](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/it/codes-capture.txt)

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

CDMW `0.12.0-alpha.7` · `3493a3deeb33`
