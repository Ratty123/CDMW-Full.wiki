# Esplora archivi

[⌂ Casa](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [☰ Indice della documentazione](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-it) · [🌐 Lingua](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Indice della documentazione</summary>

- [Esplora archivi](#archive_browser)
- [Guide del browser archivio](#archive_guides)

</details>

<a id="archive_browser"></a>

## Esplora archivi

**Esplora archivi** è la superficie di ispezione in-app per i dati dei pacchetti Crimson Desert. Può sfogliare gli archivi in ​​visualizzazione piatta o ad albero, visualizzare in anteprima direttamente molti formati supportati, estrarre file e, per i flussi di lavoro supportati, applicare patch agli archivi del gioco o scrivere output sciolti pronti per il mod con supporto di conferma e backup.

> [!WARNING]
> **Prima nota di scansione:** impostare **Impostazioni > Percorsi > Posizioni di archivio > Gioco/Pacchetto** . L'indicizzazione del sidecar globale opzionale può richiedere molto tempo poiché legge molti sidecar di materiali per creare connessioni di texture inverse. Se lo abiliti, lascialo completare; il conteggio dei lavoratori e il comportamento della cache sono configurati in **Impostazioni > Prestazioni**.

| Zona | A cosa serve | Azioni tipiche |
| --- | --- | --- |
| File di archivio | Indice sfogliabile delle voci dei pacchetti. | Filtra, ordina colonne, ridimensiona colonne, cambia formato semplice/cartelle/categorie, seleziona file o cartelle e leggere il **Stato** colonna per lo stato mod attivo/originale/duplicato shadowed. |
| Anteprima | Sguardo rapido alla risorsa selezionata. | Visualizza immagini, testo codificato a colori/riepiloghi XML/HKX, riepiloghi binari, audio/video, modelli 3D e contesto materiale derivato dal sidecar. |
| Famiglia di asset | Mappa di connessione su richiesta per la risorsa selezionata. | Fare clic **Famiglia di asset** per caricare o nascondere l'elenco di relazioni di texture, materiali collaterali, scheletri, animazioni, metadati, pacchetti, stato di risoluzione e conteggi di utilizzo senza ridurre la larghezza dell'anteprima iniziale. |
| Dettagli | Metadati strutturati e diagnostica. | Controlla dimensioni, compressione, etichette dei pacchetti, stringhe, riepiloghi di importazione, anteprima della diagnostica e avvisi. |
| Ricerca oggetto | Ricerca visiva degli elementi supportata da informazioni sull'elemento, localizzazione, icone e relazioni di archivio. | Cerca per nome/categoria dell'elemento, sfoglia le icone, torna alle voci di archivio e scegli un'origine di posizionamento dalle risorse dell'elemento risolte. |
| Azioni mesh | Ispezione, esportazione e creazione diretta di mesh. | Apri in Editor di mesh, esporta OBJ/FBX e le relative dipendenze, ispeziona i riferimenti e mantieni separati i flussi di lavoro di posizionamento/posizionamento HKX non correlati. |
| Posizionamento e animazioni | posizionamento dell'attrezzatura e revisione dell'animazione. | aprire l'area di lavoro dedicata da Authoring. Le azioni HKX sono temporaneamente assenti dai menu Strumenti e contestuali dei file; l'ispezione in sola lettura rimane disponibile. |

- Scansiona le radici dei pacchetti e memorizza nella cache locale l'indice dell'archivio scoperto.
- Filtra per percorso, pacchetto, cartella, probabile ruolo, dimensione e anteprima, quindi passa dalla navigazione semplice a quella ad albero secondo necessità.
- Usa l’ **Stato** colonna per comprendere i duplicati dai gestori mod come DMM: le righe mod attive sostituiscono quelle originali, le righe ombreggiate sono presenti ma non il payload attivo e le righe aggiunte mod non hanno controparti originali.
- Anteprima DDS/immagini supportati, file simili a testo, risorse strutturate come `.app_xml`, `.prefabdata_xml`, `.prefab`, `.levelinfo`, `.palevel`, `.roadsector`, `.road`, `.nav`, `.pabc`, `.pabv`, `.pabgb`, `.pabgh`, riepiloghi HKX/Havok, audio/video e risorse del modello come `.pam`, `.pamlod`, e `.pac`.
- Estrai i contenuti selezionati o filtrati in cartelle separate.
- Usa **Ricerca oggetto** quando un nome/categoria/icona è un punto di partenza migliore di un percorso grezzo; le categorie di armature ed equipaggiamenti per cavalli vengono dedotte dai nomi degli oggetti, dagli ID e dai metadati del gioco, ove possibile.
- Usa **Ricerca corpi e volti** per esplorare modelli e varianti, incluse creature e cavalcature, con miniature e un'anteprima interattiva indipendente.
- Ispeziona le texture del modello di riferimento, esporta le mesh supportate come OBJ/FBX con dipendenze oppure aprine una direttamente in Editor di mesh. Sostituzione/anteprima di importazione, scambio, modifica dei materiali e passaggi di strumenti per le texture non sono azioni mesh di Browser archivio.
- Usa [Posizionamento e animazioni](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-it#placement_studio) per rivedere il posizionamento delle apparecchiature supportate, i socket e le sostituzioni delle animazioni.
- Ispeziona ed estrai le voci DDS senza modificarle, applica patch alle voci audio supportate e ripristina i backup creati da operazioni di patch non relative alle texture supportate.
- Usa Texture per modificare, ricolorare, aumentare la risoluzione e verificare le sostituzioni.

Non tutti i formati di archivio sono modificabili. Il supporto per la navigazione e l'anteprima è più ampio rispetto al supporto delle patch, quindi utilizza le azioni visibili accanto all'anteprima per vedere cosa è attualmente disponibile per la voce selezionata.

<a id="archive_guides"></a>

## Guide del browser archivio

### Scansiona i pacchetti

1. Imposta la radice del pacchetto in **Impostazioni > Percorsi > Posizioni degli archivi**. Deve essere la cartella di Crimson Desert o la radice del pacchetto che contiene i file degli archivi di gioco.
1. Fare clic **Scansione**. Nelle scansioni ripetute usa il risultato memorizzato nella cache se i file del pacchetto non sono cambiati.
1. Utilizza la visualizzazione piatta durante la ricerca in modo ampio e la visualizzazione ad albero quando segui le cartelle.

> [!NOTE]
> **Trovare rapidamente le cose:** la ricerca principale controlla percorsi, nomi di base e alias di localizzazione/elemento collegati quando l'indice del nome dell'elemento è disponibile. **Nome dell'articolo** mostra un nome hash ItemInfo/localizzazione al modello diretto quando disponibile, altrimenti mostra il nome della famiglia di modelli, dell'icona, della trama o del sidecar più correlato. Passa il mouse sulla cella per vedere se il nome è esatto o dedotto; un nome dedotto è una prova di navigazione, non una prova che il file selezionato sia quell'elemento.

### Trova file utili

- Filtra per frammenti di percorso, pacchetto, estensione file, ruolo, dimensione e anteprima.
- Utilizza i filtri di inclusione per ciò che desideri e i filtri di esclusione per le famiglie rumorose.
- Per mesh e sidecar, fai clic su **Famiglia di asset** per caricare texture correlate, XML, sidecar di materiali, scheletri e metadati solo quando necessario.
- Usa **Ricerca oggetto** per la ricerca basata su nome/icona/categoria quando il percorso dell'archivio è sconosciuto.

### Trova corpi e volti

Dopo la scansione, apri **Ricerca corpi e volti**. Scegli **Corpi** o **Facce**, quindi **Risorse uniche** o **Varianti di aspetto**. Cerca nomi, ID o percorsi e filtra i risultati per componente, famiglia e stato di risoluzione.

**Usato da / Componenti** collega mesh condivise e aspetti. **Mostra file esatti** o **Mostra file correlati** riporta la selezione al browser archivi per estrarla o esportarla. Le miniature si caricano durante la navigazione.

**Aspetto base** applica il contesto supportato; la personalizzazione completa non viene riprodotta. **Texture non disponibili** indica un'anteprima della sola geometria. I volti integrati usano il loro corpo e i modelli non risolti restano elencati con le fonti. Riapri la ricerca dopo aver aggiornato gli archivi.

| Obiettivo | Usa | Note |
| --- | --- | --- |
| Trova un modello di personaggio o oggetto | Cerca per radice del file, cartella o nome del gioco; usa il **Nome dell'articolo** colonna quando disponibile. | La descrizione comando identifica i nomi diretti e le prove di navigazione dedotte senza spendere una seconda colonna della tabella per la confidenza. |
| Indica quale duplicato è attivo | Leggi l' **Stato** colonna. | **Mod attivo** è il payload sostitutivo che attualmente prevale su quello originale; **Originale ombreggiato** o **Modalità ombreggiata** significa che un'altra riga con lo stesso percorso virtuale ha la priorità. |
| Trova texture utilizzate da un modello | Seleziona il modello e fai clic su **Famiglia di asset**. | Risolto significa che l'app ha trovato una voce di archivio; parziale significa che esistono metadati ma alcuni dati di decodifica o di archivio delle texture sono incompleti. |
| rivedere il posizionamento dell'attrezzatura | Aperto **Posizionamento e animazioni**. | Preparare la destinazione e la sostituzione, confrontare il posizionamento e l'animazione, quindi rivedere i file esatti prima dell'esportazione. |
| Trova valori materiali | Cerca `.pac_xml`, `.pam_xml`, `.pamlod_xml`, o `.pami` sidecar. | Esamina il file ausiliario e la relativa Famiglia di risorse come contesto di sola lettura. L'Editor di mesh offre esperimenti di Bagliore, Traslucenza e shader per le parti supportate con dipendenze dei materiali acquisite. |
| Comprendere un file selezionato | Aperto **Dettagli**. | I dettagli includono pacchetto, dimensioni raw/memorizzate, compressione, diagnostica di anteprima, stringhe leggibili e riepiloghi di importazione. |

### Duplicati modificati e righe attive

- Quando i pacchetti originali e modificati contengono lo stesso percorso virtuale, il browser mantiene entrambe le righe visibili in modo da poter controllare esattamente cosa esiste.
- **Mod attivo** e **Originale attivo** contrassegna la riga che attualmente vince per quel percorso virtuale. **Oscurato** le righe hanno priorità inferiore. **Mod aggiunta** significa che il file esiste solo in un pacchetto mod.
- Utilizza questo prima di estrarre o sostituire i file in modo da sapere se stai guardando i dati di gioco originali o una sostituzione DMM/mod-manager.

### Estrai o trasferisci

- **Esporta selezionato** è il percorso più sicuro per un numero limitato di file.
- **Esporta tutto** o filtrata è utile dopo aver verificato che il filtro corrisponda esattamente a ciò che ti aspetti.
- Estrae le immagini DDS/supportate quando necessario, quindi apre direttamente lo strumento texture dedicato. Browser archivio mantiene l'elaborazione delle texture al di fuori della sua normale superficie di azione.

L'applicazione delle patch all'archivio è intenzionalmente separata dalla normale navigazione. Le azioni di patch vengono visualizzate solo per i formati supportati e utilizzano la conferma esplicita più backup/ripristino dove disponibile.

### Riferimenti

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/README.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-zh-Hant)
