# Crea nuovo oggetto

[⌂ Casa](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [☰ Indice della documentazione](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-it) · [🌐 Lingua](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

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

**Crea nuovo oggetto** crea un'identità dell'attrezzatura separata da un modello spedito.

1. **Modello**: cerca nomi interni, chiavi oggetto, tipi di equipaggiamento o qualsiasi nome disponibile nella lingua del gioco. La tabella mostra i nomi inglesi quando disponibili.
1. **Identità**: mantieni gli ID assegnati o scegli Manuale. Sono richiesti nomi inglesi; le voci mancanti nella lingua degli elementi ricadono nell'inglese.
1. **Modello e posizionamento**: mantieni il modello o importa glTF, GLB, OBJ, DAE, FBX o ZIP. FBX necessita del convertitore configurato. Controlla il posizionamento, i materiali, le varianti, i coloranti e l'icona.
1. **Statistiche e prezzi**: confronta i valori grezzi del gioco con il modello. Le modifiche avanzate alle statistiche rimangono sperimentali.
1. **Effetti e vantaggi**: scegli i vantaggi di gioco separatamente dagli effetti visivi. Quattro vantaggi è il limite predefinito; dalle cinque alle otto richiede la modalità sperimentale. Applicare il posizionamento dell'effetto scenico prima della pianificazione.
1. **Distribuzione**: controlla negozi, ricette di fabbricazione, fonti di ricompense supportate e gruppi di oggetti. I percorsi di distribuzione salvati sono inclusi nel piano finale.
1. **Uscita**: Crea piano è in sola lettura. Esporta un pacchetto mod oppure controlla e conferma un'installazione come overlay. Crea nuovo oggetto non installa negli archivi originali del gioco.

I punti di aggancio validi del modello vengono preservati. Il trasferimento dei pesi dell'armatura richiede un modello compatibile o un corpo donatore verificato; disabilita la fisica del modello e controlla gli avvisi di Crea piano. Ogni sezione della mesh è limitata a 65,535 vertici. Le tinture dei modelli importati sono disattivate per impostazione predefinita.

Overlay installati rimuove un'installazione CDMW selezionata preservando le altre. I conflitti nei file condivisi e le dipendenze delle ricette possono bloccare la rimozione.

Unisci mod scrive un pacchetto DMM separato da cartelle mod compatibili. I conflitti bloccano l'esportazione. Usa il pacchetto unito al posto dei pacchetti di origine.

Controlla le mod dopo gli aggiornamenti del gioco confronta gli originali registrati con il gioco attuale. Esamina i conflitti prima di scrivere un pacchetto DMM aggiornato separato; le mod di origine e i file del gioco restano invariati.

Gli effetti sono anteprime approssimative e non aggiungono danni elementali. Creare la mod o avviare il gioco con successo non verifica che l’oggetto sia equipaggiabile, né il suo aspetto, le statistiche o il comportamento in una partita salvata.

<a id="new_item_studio-1"></a>

## Modello

Inizia con un modello della stessa famiglia di equipaggiamento. Conserva il suo modello originale per una prima prova, assegna un nome, scegli un negozio supportato e crea un pacchetto separato. Così controlli identità e distribuzione prima di aggiungere geometria importata, materiali o effetti.

<a id="new_item_studio-2"></a>

## Identità

Usa nome e descrizione visibili per ciò che vede il giocatore. Gli identificatori tecnici automatici evitano collisioni note; Manuale è un'opzione avanzata. Cambiare il nome della cartella mod modifica i metadati del pacchetto, non l'identità dell'oggetto. Aggiornare un pacchetto indipendente esistente richiede di conservare esplicitamente l'identità del pacchetto selezionato.

<a id="new_item_studio-3"></a>

## Modello e posizionamento

Importa il modello con le texture a cui fa riferimento. FBX usa l'eseguibile Blender configurato. Controlla ogni parte e variante; le armature richiedono pesi di deformazione compatibili e un modello o corpo donatore supportato. Una sezione non può superare 65.535 vertici. Un'anteprima funzionante da sola non dimostra la compatibilità dell'esportazione.

Sposta, Ruota e Scala selezionano i manipolatori dell'anteprima. I campi numerici consentono valori esatti; Scala uniforme mantiene le proporzioni modificando un asse. Controlla personaggio di riferimento, dimensioni e aggancio da più angolazioni. Scegli Applica posizionamento prima di Costruisci piano e ripeti dopo aver modificato modello importato o posizionamento.

L'aspetto appartiene alla variante di modello selezionata. Controlla separatamente materiali, texture, bagliore, trasparenza e icona. Le tinture dei modelli importati sono inizialmente disattivate. Trasparenza sfumata e ritagli dipinti richiedono shader diversi; superfici trasparenti sovrapposte e trasmissione non supportata possono apparire diverse nel gioco. Leggi gli avvisi sui materiali del piano.

<a id="new_item_studio-4"></a>

## Statistiche e prezzi

Confronta i valori grezzi con il modello prima di modificarli. Prezzi e dati di potenziamento sono separati dall'aspetto. Statistiche avanzate, livelli aggiuntivi e bonus sono sperimentali; un numero accettato dall'editor non dimostra che il gioco lo interpreti come previsto.

Grado, Livello richiesto e Durabilità max ereditano il modello finché non vengono modificati. Ripristina ristabilisce l’ereditarietà. Sono valori grezzi del gioco; le strutture sconosciute sono disabilitate e gli effetti nel gioco restano non verificati. Le modifiche esplicite usano .cditem v2 e richiedono un lettore compatibile con item.properties; le ricette senza queste modifiche mantengono la compatibilità con v1.

<a id="new_item_studio-5"></a>

## Effetti e vantaggi

Sfoglia gli effetti, filtra per categoria o comportamento temporale e ispeziona l'effetto selezionato nell'anteprima posizionata. Controlla livelli, emettitori e punti di aggancio, quindi applica le modifiche in sospeso prima di pianificare. Gli effetti visivi e i vantaggi di gioco sono separati. Mantieni il limite predefinito di quattro vantaggi salvo prove intenzionali del limite superiore sperimentale.

<a id="new_item_studio-6"></a>

## Distribuzione

Scegli come il giocatore ottiene l'oggetto: negozio, ricetta, ricompensa o gruppo di oggetti supportato. Controlla quantità, prezzi, ingredienti e dipendenze. Le modifiche a ricette e ricompense restano sperimentali. Un record valido senza una distribuzione funzionante potrebbe non diventare mai disponibile durante il gioco normale.

<a id="new_item_studio-7"></a>

## Uscita

Scegli gestore, destinazione ed eventuale mod esistente usata come base prima di Costruisci piano. Leggi aggiunte previste, dipendenze, avvisi ed errori bloccanti. Cambiare questi dati invalida il piano. Costruisci piano è in sola lettura; esportare una cartella, scrivere un pacchetto e installare un overlay sono azioni separate.

> [!WARNING]
> Cartella della mod supporta CDUMM, JMM e, secondo la build, DMM, con ZIP facoltativo. DMM è stato riattivato per prove con un gestore aggiornato; la conservazione di nuovi oggetti e texture deve ancora essere verificata nel gioco. Le build precedenti disattivano questo percorso. Controlla versioni installate e note di rilascio prima di sceglierlo.

Aggiungi a una mod esistente estende deliberatamente un pacchetto selezionato. Includi oggetti montati in una nuova mod copia gli oggetti supportati degli overlay installati in un pacchetto separato. Controlla tutti gli oggetti e gli archivi inclusi e segui le istruzioni generate di sostituzione e ripristino, invece di attivare insieme i pacchetti originali e quello combinato.

Independent item package scrive un pacchetto di creazione portatile .cditem, non un archivio del gioco. Aggiungilo in Gestione delle mod, controlla Applica modifiche e usa il percorso di avvio sperimentale documentato. L'installazione fisica è un'azione avanzata separata. Conflitti di proprietà irrisolti, dipendenze mancanti e moduli non supportati restano bloccati.

<a id="new_item_studio-8"></a>

## Risoluzione dei problemi

Se Costruisci piano segnala modifiche non applicate, torna al passaggio del modello o dell'effetto e applicale. Per texture mancanti, controlla le dipendenze di importazione. Per output non disponibili, leggi i requisiti del gestore scelto. Distingui modello originale, file di lavoro, pacchetto esportato e ricevuta d'installazione, affinché il recupero non dipenda dalla sessione di anteprima.

### Riferimenti

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-zh-Hant)
