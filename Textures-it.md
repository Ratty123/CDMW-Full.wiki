# Trame

[⌂ Casa](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [☰ Indice della documentazione](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-it) · [🌐 Lingua](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Indice della documentazione</summary>

- [Trame](#workflow_overview)
- [Guide Texture Workflow](#texture_workflow_guides)
- [Trame: Modifica](#texture_editor)
- [Trame: Sostituisci](#replace_assistant)
- [Trame: Ricolorare](#texture_recolor)
- [Verifica ed esporta](#compare_review)
- [Profili del flusso di lavoro](#workflow_profiles)
- [Regole ordinate](#workflow_rules)
- [File corrispondenti](#workflow_matched_files)
- [Output e gestione temporanea DDS](#dds_output)
- [Upscaling e backend](#upscaling_backends)
- [Profili del pianificatore](#workflow_planner_profiles)
- [Percorsi del pianificatore](#workflow_planner_paths)

</details>

<a id="workflow_overview"></a>

## Trame

**Trame** conserva gli stessi documenti, livelli, cronologia, selezione e collegamenti ai DDS originali in Modifica, Sostituisci, Ricolorare e Aumenta risoluzione.

- **Modifica**: aggiungi immagini o apri un progetto esistente, quindi usa l’editor a livelli.
- **Sostituisci**: apri una cartella di file PNG/DDS modificati esternamente, abbina automaticamente gli originali e crea una mod. Ricarica cartella aggiorna il gruppo; Rimuovi selezionato e Cancella tutto lo gestiscono senza modificare ogni file.
- **Ricolorare**: aggiungi una cartella mod o ZIP, seleziona le texture o i colori dei materiali supportati e verifica un modello.
- **Aumenta risoluzione**: analizza la radice DDS originale configurata o usa le risorse attuali, configura percorsi di output, profili, regole e motore, quindi visualizza l’anteprima dei criteri.
- **Verifica ed esporta**: scegli l’esportazione delle immagini modificate, le corrispondenze di sostituzione, i pacchetti ricolorati o l’output ad alta risoluzione. Gli originali ambigui richiedono un’associazione esplicita.

I processi batch preparano l’output e lo pubblicano solo dopo il successo. Annullamenti o errori mantengono l’output precedente. Queste esportazioni non modificano i mod di origine né gli archivi del gioco.

<a id="texture_workflow_guides"></a>

## Guide Texture Workflow

### Ricostruisci DDS senza upscaling

1. Imposta **Radice DDS originale**, **Radice PNG**, e **Radice di uscita**. L’assistente DDS nativo incluso viene selezionato automaticamente.
1. Imposta backend su **Disabilitato**.
1. Posiziona i file PNG modificati in **Radice PNG** utilizzando percorsi relativi corrispondenti.
1. Usa **Scansione**, quindi **Politica di anteprima**, quindi **Inizia**.

### Test di upscale NCNN diretto

1. Configura l'eseguibile NCNN e la cartella del modello.
1. Inizia solo con contenuto a colori/interfaccia utente/emissivo oppure assegna regole di percorso esatto per i file che desideri testare.
1. Utilizza un valore di riquadro modesto se la VRAM è limitata. Se il backend non funziona, riduci le dimensioni dei riquadri prima di cambiare modello.
1. Rivedi in Confronta e solo dopo espandi il filtro.

### Utilizza i profili per una cartella mista

1. Crea o duplica profili di flusso di lavoro per colori visibili, conserva solo mappe tecniche ed eventuali esigenze speciali di output DDS.
1. Aggiungi regole globali per le famiglie di suffissi comuni nella parte superiore.
1. Usa **File corrispondenti** per creare regole del percorso esatto per le eccezioni nella parte inferiore.
1. Aperto **Politica di anteprima** e conferma la colonna dell'azione finale prima dell'esecuzione.

<a id="texture_editor"></a>

## Trame: Modifica

**Trame > Modifica** offre livelli, maschere, selezioni, blocchi dei canali, pennelli, clonazione/correzione, sfumatura, nitidezza e ammorbidimento.

Il passaggio a Ricolora o Aumenta risoluzione mantiene sessioni, cronologia, DDS originali e collegamenti alle destinazioni. Usa **Verifica ed esporta** per l’output DDS, PNG, progetto o pacchetto di sostituzione. Restano disponibili i passaggi al Creatore di icone. I vincoli delle mappe tecniche continuano ad applicarsi.

<a id="replace_assistant"></a>

## Trame: Sostituisci

Aperto **Trame > Sostituisci**. **Apri cartella** sostituisce il lavoro condiviso di texture con i file PNG/DDS di una cartella e delle sue sottocartelle. **Ricarica cartella** rilegge la cartella dopo modifiche esterne; **Aggiungi file** aggiunge file. I caricamenti di cartelle annullati, non riusciti o vuoti conservano il gruppo corrente.

Seleziona le righe per **Rimuovi selezionato**, oppure usa **Cancella tutto**. Le caselle controllano quali elementi esportare. La chiusura dei documenti dell’editor richiede una sola conferma; i file sorgente e i pacchetti precedenti vengono conservati.

In **Originali per abbinamento automatico**, scegli **Archivi del gioco** per cercare nell’archivio caricato, oppure **Cartella DDS locale** e **Scegli cartella...** per cercare in una cartella e nelle sottocartelle. Fai clic su **Abbinamento automatico** di nuovo dopo aver aggiunto gli originali. La **File selezionato** riga offre **Scegli DDS locale...** e **Scegli DDS dall’archivio...** per assegnare un originale a una sostituzione.

Risolvi gli originali mancanti o ambigui, scegli un profilo del pacchetto e crea un pacchetto di sostituzione non compresso. I file importati non si aprono nell’editor. **Apri nell’editor** apre intenzionalmente una texture e le sue modifiche correnti restano disponibili per creare pacchetti.

<a id="texture_recolor"></a>

## Trame: Ricolorare

**Trame > Ricolorare** accetta una cartella mod non compressa o un ZIP. Le destinazioni appaiono nell’elenco di risorse condiviso.

Scegli un modello e le destinazioni, visualizza l’anteprima del colore sulla tela condivisa e apri le texture modificabili in Modifica quando necessario. Le modifiche attuali del documento alimentano anteprime ed esportazioni di ricolorazione. Le destinazioni dei colori dei materiali mantengono l’identità del file ausiliario.

Usa **Verifica ed esporta > Pacchetto di ricolorazione** per scegliere i profili del gestore e l’output. Le origini rimangono invariate; le operazioni non riuscite mantengono l’output precedente.

<a id="compare_review"></a>

## Verifica ed esporta

**Verifica ed esporta** usa le risorse selezionate e lo stato attuale del documento.

- **Texture modificata**: esporta DDS o PNG, oppure salva il progetto con i livelli.
- **Corrispondenze di sostituzione**: apre la scheda Sostituisci per importare cartelle, abbinare gli originali e creare pacchetti. Scegli esplicitamente gli abbinamenti ambigui.
- **Pacchetto di ricolorazione**: scegli un profilo del gestore e una posizione di output per il modello di ricolorazione attuale.
- **Pacchetto ad alta risoluzione**: verifica l’avanzamento del batch e le impostazioni di output.

La tela condivisa offre viste dell’originale e divise. I risultati esportati restano disponibili cambiando modalità; i batch falliti o annullati mantengono l’output utilizzabile precedente.

<a id="workflow_profiles"></a>

## Profili del flusso di lavoro

<details>
<summary>Profili del flusso di lavoro</summary>

**Profili del flusso di lavoro** sono set di override denominati riutilizzabili. Vengono assegnati in base a regole ordinate e sovrascrivono solo i campi compilati. I campi vuoti ereditano le impostazioni globali correnti del flusso di lavoro.

### Campi profilo selezionati

- **Nome**: nome visualizzato utilizzato nella tabella delle regole e tabella dei file corrispondenti.
- **Azione**: forza una modalità di azione per i file corrispondenti. `Eredita pianificatore` consente al pianificatore di decidere; `Migliora e poi ricostruisci`, `Ricostruisci da PNG`, `Conserva originale`, e `Salta` forza questo risultato.
- **Formato DDS/dimensione DDS/Mipmap**: sovrascritture dell'output DDS opzionali applicate dopo che il file è stato abbinato.
- **Modello NCNN diretto/scala/piastrella/argomenti extra/post correzione**: sostituzioni facoltative dell'NCNN diretto per file. Questi contano solo quando il backend selezionato è diretto **Real-ESRGAN NCNN**.

### Profili iniziali

- **Colore iniziale/Albedo**: linea di base batch-upscale per texture visibili in stile colore.
- **Normale iniziale**: preserva-first baseline per mappe normali.
- **Altezza / Spostamento iniziale**: preserva-first baseline per mappe scalari di altezza/spostamento.
- **Speculare iniziale**: preserva-first baseline per maschere scalari di tipo speculare.

Gli antipasti sono pensati per essere valori predefiniti sensati, non risposte universali "migliori". Se una famiglia di file deve davvero essere sottoposta a ricostruzione o NCNN diretto, duplica lo starter e crea una variante più aggressiva.

</details>

<a id="workflow_rules"></a>

## Regole ordinate

<details>
<summary>Regole ordinate</summary>

**Regole ordinate** vengono valutati dall'alto verso il basso con **l'ultima partita vince**. Le regole con percorso esatto e quelle glob condividono un unico elenco.

### Campi regola selezionati

- **Abilitato**: le regole disabilitate rimangono nell'elenco ma vengono ignorate.
- **Partita**: `Pattern glob` corrisponde al nome base o ai modelli di percorso relativo; `Percorso esatto` prende di mira un percorso relativo esatto.
- **Modello**: il glob o il percorso relativo esatto da abbinare.
- **Profilo del flusso di lavoro**: assegna uno dei profili di flusso di lavoro riutilizzabili sopra.
- **Semantico**: sovrascrittura semantica manuale opzionale come as `normal:normal` o `height:displacement`.
- **Profilo del pianificatore**: override facoltativo del profilo di elaborazione che modifica i presupposti del pianificatore come compressione preferita, spazio colore e comportamento di conservazione. Vedi [Profili del pianificatore](https://github.com/Ratty123/CDMW-Full/wiki/Textures-it#workflow_planner_profiles).
- **Spazio colore**: override opzionale dello spazio colore a livello di regola.
- **Politica alfa**: override opzionale della gestione alfa a livello di regola.
- **Percorso del pianificatore**: override opzionale del percorso che indica al pianificatore quale percorso intermedio preferire. Vedi [Percorsi del pianificatore](https://github.com/Ratty123/CDMW-Full/wiki/Textures-it#workflow_planner_paths).

### Note sull'autore

- Inserisci regole generali della famiglia nella parte superiore e correzioni una tantum del percorso esatto nella parte inferiore.
- Usa l’ [File corrispondenti](https://github.com/Ratty123/CDMW-Full/wiki/Textures-it#workflow_matched_files) tabella quando desideri trasformare rapidamente le righe selezionate in regole di assegnazione del percorso esatto.
- Se non sei sicuro, esamina il risultato in **Politica di anteprima** prima di eseguirlo **Inizia**.

</details>

<a id="workflow_matched_files"></a>

## File corrispondenti

<details>
<summary>File corrispondenti</summary>

**File corrispondenti** è una tabella attiva per il set di corrispondenze del flusso di lavoro corrente: file DDS in **Radice DDS originale** che corrispondono anche alla cartella/filtro file corrente.

### Colonne

- **Percorso**: percorso relativo all'interno della radice DDS originale corrente.
- **Semantico**: tipo/sottotipo semantico corrente dedotto o sovrascritto.
- **Regola**: l'ultima regola ordinata corrispondente.
- **Flusso di lavoro**: il profilo di flusso di lavoro assegnato, se presente.
- **Uscita DDS**: riepilogo effettivo dell'override dell'output DDS.
- **NCNN**: riepilogo effettivo dell'NCNN diretto per quel file.
- **Azione**: azione pianificata finale dopo che pianificatore, regola, profilo, backend e logica di sicurezza sono stati combinati.

**Assegna profilo** crea nuove regole del percorso esatto per le righe selezionate. Poiché le regole ordinate sono vincenti per ultima, queste regole di assegnazione una tantum vengono aggiunte alla fine dell'elenco di regole corrente.

</details>

<a id="dds_output"></a>

## Output e gestione temporanea DDS

<details>
<summary>Output e gestione temporanea DDS</summary>

**Uscita DDS** definisce le impostazioni predefinite di ricostruzione globale per i file che non ricevono un profilo di flusso di lavoro sovrascrivi.

- **Formato**: corrisponde al DDS originale o forza un formato DDS nativo supportato.
- **Dimensioni**: ricostruisce nella dimensione PNG, nella dimensione DDS originale o in una dimensione personalizzata.
- **Mipmap**: mantiene il conteggio originale, genera una catena completa, utilizza un singolo mip o forza un conteggio personalizzato.
- **Staging DDS**: se abilitata con un backend di upscaling, l'app converte innanzitutto i file DDS corrispondenti in una radice PNG di staging prima dell'esecuzione del backend.

I profili flusso di lavoro possono sovrascriverli per file. Questo è il motivo per cui l'output DDS dovrebbe essere considerato come il livello predefinito globale, non sempre il risultato finale.

</details>

<a id="upscaling_backends"></a>

## Upscaling e backend

<details>
<summary>Upscaling e backend</summary>

L'app supporta tre modalità di alto livello in **Incrementamento**.

- **Disabilitato**: nessun backend di alto livello. Il flusso di lavoro può comunque ricostruire DDS dagli input PNG esistenti.
- **Real-ESRGAN NCNN**: backend in-app diretto con modello globale, scala, riquadro, argomenti aggiuntivi, comportamento di ripetizione/fallback e correzione post opzionale.
- **chaiNNer**: backend esterno basato su catena. La catena rimane la fonte della verità per ciò che realmente accade.

### Note importanti

- Le sostituzioni NCNN dirette per file si applicano solo quando il backend selezionato è diretto **Real-ESRGAN NCNN**.
- Le regole automatiche delle texture e il comportamento del pianificatore continuano ad avere importanza anche quando è abilitato un backend di alto livello.
- **Esegui riepilogo** è la visualizzazione di preflight di sola lettura per le origini correnti, il backend, le preimpostazioni delle texture e il comportamento di esportazione.
- **Politica di anteprima** è la vista in pianta per file per il set di corrispondenze del flusso di lavoro corrente.

</details>

<a id="workflow_planner_profiles"></a>

## Profili del pianificatore

<details>
<summary>Profili del pianificatore</summary>

**Profilo del pianificatore** è un profilo di elaborazione di basso livello utilizzato dal pianificatore. Influisce sul formato di texture preferito, sullo spazio colore, sulla policy alpha, sul suggerimento mip, sui tipi di percorso consentiti e sul comportamento preserva-prima.

- `color_default`: texture di colore visibili. Preferisce la gestione del colore compatibile con sRGB e il trattamento MIP dello stile colore.
- `color_cutout_alpha`: texture visibili con alfa ritagliato dove la copertura alfa dovrebbe essere preservata con maggiore attenzione.
- `ui_alpha`: texture visibili in stile interfaccia utente con alfa.
- `normal_bc5`: mappe normali. Lineare, orientato al BC5, preserva-first.
- `scalar_bc4`: dati scalari/maschera generici a canale singolo. Lineare, orientato a BC4, preserva-first.
- `scalar_high_precision_bc4`: mappe tecniche scalari idonee che possono utilizzare il percorso tecnico ad alta precisione anziché il percorso PNG visibile generico.
- `packed_mask_preserve_layout`: maschere di canali compressi e mappe di risposta. Preserva prima per evitare deviazioni del canale.
- `premultiplied_alpha_review_required`: contenuto alpha premoltiplicato che deve essere rivisto manualmente.
- `float_or_vector_preserve_only`: dati float, vettoriali o altri dati tecnici sensibili alla precisione che dovrebbero rimanere di sola conservazione.

In pratica, utilizza i profili del flusso di lavoro per il comportamento batch rivolto all'utente e utilizza i profili del pianificatore solo quando hai specificamente bisogno di modificare i presupposti tecnici del pianificatore per un file o una famiglia di file corrispondenti.

</details>

<a id="workflow_planner_paths"></a>

## Percorsi del pianificatore

<details>
<summary>Percorsi del pianificatore</summary>

**Percorso del pianificatore** sceglie il percorso intermedio che il pianificatore dovrebbe preferire per un file abbinato.

- `visible_color_png_path`: Percorso PNG per colore visibile: immagini intermedie generiche a 8 bit per texture di colore.
- `technical_preserve_path`: Percorso tecnico di conservazione: mantiene il DDS originale invariato perché il flusso attuale non è considerato affidabile per questa texture.
- `technical_high_precision_path`: Percorso tecnico ad alta precisione: usa PNG intermedi ad alta profondità di bit per le texture tecniche scalari idonee, invece del percorso generico per colore visibile.

### Comportamento del back-end

- **Backend disabilitato**: il percorso a colori visibili viene ricostruito dagli input PNG correnti. Il percorso ad alta precisione può essere ricostruito da dati PNG validi con profondità di bit elevata, se presenti.
- **Diretto Real-ESRGAN NCNN**: il percorso del colore visibile è supportato. Il percorso tecnico ad alta precisione non è supportato nella tranche corrente, quindi il comportamento di conservazione vince quando viene scelto quel percorso.
- **chaiNNer**: solo il percorso del colore visibile è attendibile nella tranche corrente. I percorsi di conservazione tecnica/ad alta precisione rimangono prioritari.

Utilizza attentamente le sostituzioni del percorso del pianificatore. Forzare le texture tecniche su `visible_color_png_path` è intenzionalmente trattata come una scelta ad alto rischio.

</details>

### Riferimenti

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/texture_workflow/README.md)
- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/replace_assistant/README.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Textures) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Textures-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Textures-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Textures-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Textures-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Textures-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Textures-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Textures-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Textures-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Textures-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Textures-zh-Hant)
