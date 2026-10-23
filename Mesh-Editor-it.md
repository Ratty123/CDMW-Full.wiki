# Editor di mesh

[⌂ Casa](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [☰ Indice della documentazione](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-it) · [🌐 Lingua](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Indice della documentazione</summary>

- [Apri e modifica una mesh](#mesh_editor-1)
- [Parti](#mesh_editor-2)
- [Importare modelli sostitutivi](#mesh_editor-3)
- [Esperimenti sui materiali](#mesh_editor-4)
- [Parametri dei vertici](#mesh_editor-5)
- [Profili tessuto creati](#mesh_editor-6)
- [Strumenti per capelli (sperimentali)](#mesh_editor-7)
- [Attrezzatura e pesi](#mesh_editor-8)
- [Modellazione e adattamento](#mesh_editor-9)
- [Termina la modifica della mesh](#mesh_editor-10)
- [Bozze](#mesh_editor-11)
- [Esporta file mesh](#mesh_editor-12)
- [Costruisci mod](#mesh_editor-13)

</details>

<a id="mesh_editor"></a>

**Editor di mesh** apre l'archivio supportato o le mesh locali nell'editor Rust/D3D12 integrato. Un helper mancante o incompatibile blocca la modifica e offre Riprova.

<a id="mesh_editor-1"></a>

## Apri e modifica una mesh

- scegliere Apri in Mesh Editor per un PAC, PAM o PAMLOD supportato. La geometria importata utilizza il percorso Free Edit disponibile.
- Usa selezione, trasformazioni, pennelli, topologia, pulizia, normali, UV, livelli e Morph & Refit dove abilitati. Ogni controllo disabilitato spiega il proprio limite.
- Exact Game Asset conserva i record di origine protetti. Free Edit consente modifiche alla geometria supportata per un nuovo output convalidato.
- Le modifiche e le operazioni Annulla/Ripeti rimangono in una sessione isolata finché Finish Edit Mesh non convalida e pubblica il risultato. Eseguire nuovamente la convalida prima di esportare la revisione modificata.

Usa Orbit per navigare senza modificare: trascina con il pulsante destro per orbitare, con quello centrale per spostare la vista e usa la rotella per lo zoom. Fit inquadra tutta la mesh; Frame Selected inquadra la selezione. Solid (Textured) richiede materiali risolti. Solid + Wire, X-Ray, Normals, Bounds e Bones offrono viste di ispezione.

<a id="mesh_editor-2"></a>

## Parti

Visualizza nasconde la geometria soltanto nell'anteprima; Mod o Includi controllano l'inclusione nell'output. Usa Anteprima di uscita per ispezionare il risultato preparato. Isole reticolari gestisce elementi scollegati all'interno di una parte. Le corrispondenze LOD inferiori non supportate bloccano l'esclusione invece di indovinare quali triangoli eliminare.

<a id="mesh_editor-3"></a>

## Importare modelli sostitutivi

Usa Import Replacement... per un’intera mesh dell’archivio o per le parti selezionate. Associa ogni parte importata, quindi scegli i materiali originali oppure materiali e texture importati.

I modelli mantengono dimensioni e posizione decodificate. Fit to Original è facoltativo; Reset Placement ripristina il posizionamento importato. Mod controlla le parti esportate, indipendentemente dalla loro visibilità.

Le mesh dall’aspetto neutro mostrano un avviso Sperimentale; le importazioni e l’inclusione nella mod sono disponibili senza un pulsante aggiuntivo di attivazione. Posizione, scala o animazione potrebbero essere errate nel gioco. Le importazioni mantengono il posizionamento; l’esportazione inverte la trasformazione della visualizzazione neutra usando i pesi di deformazione trasferiti. Geometria non valida e dipendenze mancanti continuano a bloccare l’output.

Output Preview mostra il risultato preparato. Termina, convalida e usa Build Mod per includere i file complementari necessari. Le bozze conservano geometria, parti incluse, materiali e posizionamento.

La sostituzione supporta un file PAC, PAM o PAMLOD compatibile alla volta. Rimuovi prima i collegamenti Morph & Refit attivi; strutture non supportate o dipendenze mancanti impediscono Apply.

<a id="mesh_editor-4"></a>

## Esperimenti sui materiali

Seleziona le parti e apri Bagliore, Translucency o Esperimenti sugli shader sotto le rispettive intestazioni dell'Ispettore. Parti può restare chiuso durante la modifica dei materiali. Isole reticolari è inizialmente chiuso dentro Parti. Le scelte supportate dipendono dallo shader di origine acquisito e dalle dipendenze dei materiali. Apply prepara la modifica; Restore e Undo/Redo recuperano le impostazioni precedenti. Termina, convalida e usa Costruisci mod per includere i file complementari dei materiali.

Le parti che condividono un contenitore di materiale richiedono impostazioni corrispondenti. Ripristina le modifiche incompatibili prima di scegliere un altro esperimento. Le anteprime approssimano gli shader del gioco; rifrazione, illuminazione e animazione possono differire nel gioco.

<a id="mesh_editor-5"></a>

## Parametri dei vertici

Apri Dati mesh > Parametri dei vertici e seleziona vertici, bordi, facce o parti. Esamina Posizione, Coordinate UV, Normali e Pesi di skinning, inserisci le modifiche supportate, quindi scegli Applica per registrarle come un unico passaggio di Annulla. Scarta cancella gli input in sospeso.

La modifica dipende dal formato, dal LOD, dalla mappatura di origine e dal supporto dell'output. I canali non supportati restano di sola lettura; un gruppo di modifiche rifiutato non cambia alcun vertice. UV1 e colori dei vertici non sono modificabili. La modifica dei pesi di skinning richiede una struttura PAC LOD0 Esatta supportata e una palette delle ossa risolta; lo strumento separato Rig & Weights resta nascosto.

<a id="mesh_editor-6"></a>

## Profili tessuto creati

Apri Dati mesh > Tessuto > Profilo tessuto creato e scegli una variante acquisita. Usa profilo nell'anteprima carica i valori iniziali supportati; i cursori di anteprima non modificano la mod.

In Modifica profilo per la mod, scegli il gruppo di assegnazione condiviso e il profilo originale, poi seleziona i valori grezzi da sovrascrivere. Applica modifica profilo e Ripristina assegnazione profilo supportano Annulla/Ripeti. Termina e Costruisci mod includono il profilo clonato, il catalogo e l'assegnazione nel file ausiliario; l'esportazione di un singolo PAC non può contenere questi file complementari.

La variante attiva nel gioco non viene dedotta. Le modifiche ai profili non creano guide del tessuto o collegamenti alle ossa e il movimento in anteprima non dimostra il comportamento nel gioco.

<a id="mesh_editor-7"></a>

## Strumenti per capelli (sperimentali)

Gli strumenti per i capelli di Kliff, Damiane e Oongka sono sperimentali. Crea parte da un cuoio capelluto di riferimento vuoto; Modifica carica un'acconciatura esistente. Capelli e movimento non sono stati testati nel gioco e potrebbero non funzionare correttamente.

Draw offre Freehand, Straight, Arc e Circle. Usa Stroke smoothing, Bend, Follow scalp e Move reach per controllare la forma. Ctrl permette di disegnare temporaneamente lontano dal cuoio capelluto, mantenendo attive le collisioni.

<a id="mesh_editor-8"></a>

## Attrezzatura e pesi

Rig & Weights è temporaneamente nascosto nella barra degli strumenti. L'implementazione è conservata.

<a id="mesh_editor-9"></a>

## Modellazione e adattamento

Per un oggetto esistente, inizia con Modifica originale. Carica o assegna il corpo guida, carica gli indumenti, seleziona le loro parti e collegale. Controlla la vestibilità su polsini, ascelle, cinture e dettagli sottili. Ripristina scarta l'anteprima; Cuocere la conserva. Refit modifica la geometria, non lo scheletro o l'animazione.

Fit to body mostra un'anteprima di tutti gli indumenti associati in modalità Surface al 100% di intensità, con una distanza minima dello 0.1%. Non serve un cursore del corpo. Reset scarta l'anteprima; Bake la conserva.

Gli adattamenti complessi e le modifiche ai cursori del corpo possono richiedere fino a 90 secondi. Controlla polsini, ascelle, cinture e decorazioni sottili prima di Bake; le pieghe complesse possono ancora richiedere correzioni manuali. Annulla un'applicazione errata o ricarica le mesh originali prima di riprovare.

Per adattare e rimuovere parti, una sequenza affidabile è adattare, ispezionare, Cuocere, Termina la modifica della mesh, quindi Start next edit pass. Escludi le parti indesiderate in quel passaggio successivo e crea la mod. La topologia non supportata resta tale dopo la riapertura. Corpo e indumenti mantengono separatamente i percorsi originali nell'archivio.

<a id="mesh_editor-10"></a>

## Termina la modifica della mesh

> [!IMPORTANT]
> Finish accetta una revisione convalidata in CDMW. Non scrive una cartella mod, non installa un overlay e non garantisce il salvataggio di una bozza recuperabile. Costruisci mod può riutilizzare la convalida finché un'altra modifica non cambia la revisione. Modifica libera usa la propria esportazione di pacchetti.

Resume current edit continua la sessione accettata mantenendo l'origine originale come riferimento. Start next edit pass ricostruisce i dati di gioco accettati come nuova base. Add to Archive Browser prepara Edited results per la sessione corrente; queste voci non persistono dopo il riavvio di CDMW.

<a id="mesh_editor-11"></a>

## Bozze

Il recupero delle bozze richiede un progetto associato e dati di origine corrispondenti. Conserva insieme descrittore del progetto, manifesto dell'area di lavoro e generazioni salvate. Una mancata corrispondenza dell'origine impedisce il recupero. Recuperare una generazione precedente non dimostra di aver recuperato l'ultima modifica o il pacchetto esportato.

<a id="mesh_editor-12"></a>

## Esporta file mesh

Per modificare in un'altra applicazione, conserva il GLB, FBX o OBJ esportato insieme ai file complementari CDMW. Il ritorno esatto richiede identità stabili di vertici e articolazioni; i modificatori che alterano la topologia possono invalidarlo. In Blender, conserva gli attributi _CDMW_VERTEX_ID per GLB o il livello UV CDMW_VERTEX_ID per FBX, esporta le mesh e l'armatura desiderate e includi tutte le influenze delle ossa. Segui la guida di scambio modificabile per le impostazioni specifiche del formato.

<a id="mesh_editor-13"></a>

## Costruisci mod

Costruisci mod include i file complementari generati necessari. L'esportazione di una sola mesh può non essere disponibile se quei file non possono accompagnarla. Cartelle di output e ZIP esistenti non vengono sovrascritti. Se l'esito è incerto, ispeziona l'output finale prima di riprovare con una nuova destinazione.

Per verificare un'esportazione, riapri l'output effettivamente completato con le sue dipendenze e confronta una modifica nota. Aprire la voce d'archivio originale o riprendere l'editor attivo non rilegge i byte esportati. Aspetto dell'anteprima e convalida del pacchetto restano distinti dalle prove nel gioco.

- Esporta file mesh scrive una risorsa ricostruita separata. Build Mod scrive un pacchetto di gestione sciolto o un pacchetto di gruppi di archivio DMM.
- l'installazione come overlay richiede revisione, conferma, un gioco chiuso e un ripristino verificato. Ripristina l'ultima installazione overlay utilizza la ricevuta salvata.

Usa Texture per modificare le texture; Aspetto capelli offre anche un passaggio dedicato alla modifica DDS. Usa Crea nuovo oggetto per una nuova identità di equipaggiamento e Posizionamento & Animazioni per il posizionamento dell'equipaggiamento.

Mesh Editor segue la lingua selezionata per l'interfaccia. La disponibilità degli strumenti dipende comunque dal formato di origine, dal LOD selezionato e dal percorso di output.

### Riferimenti

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/README.md)
- [SHADER_CONTROLS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/SHADER_CONTROLS.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-zh-Hant)
