# Profilo e impostazioni

[⌂ Casa](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [☰ Indice della documentazione](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-it) · [🌐 Lingua](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Indice della documentazione</summary>

- [Profilo e impostazioni](#profile_settings)
- [Finestra e layout](#window_layout)

</details>

<a id="profile_settings"></a>

## Profilo e impostazioni

**Profilo > Esporta profilo** scrive sia la configurazione del flusso di lavoro che uno snapshot completo delle impostazioni. I profili correnti includono percorsi, regole/profili del flusso di lavoro, metadati del pacchetto mod, controlli attuali del browser di archivio, aspetto, lingua, ripristino all'avvio, prestazioni, cache di archivio/preferenze di indicizzazione, controlli grafici di anteprima 3D, opzioni di sostituzione texture, preferenze del pennello/strumento Texture Editor, istruzioni di sicurezza e geometria della finestra salvata.

- Un profilo dell'app è un'istantanea dell'intera app, non un profilo separato per scheda. Include le preferenze per strumento e il layout della finestra separata all'interno di quel file di profilo.
- **Importa profilo** ripristina prima la configurazione del flusso di lavoro, quindi ricarica le impostazioni dell'app salvate nei controlli Impostazioni live, Sostituzione texture ed Editor texture.
- L'importazione rifiuta un file che non contiene né campi di configurazione né un'istantanea delle impostazioni, anziché accettarlo e ripristinando silenziosamente la configurazione ai valori predefiniti. Un profilo la cui istantanea delle impostazioni è vuota lascia inalterate le impostazioni memorizzate invece di cancellarle.
- I profili non salvano archivi aperti, documenti attivi o sessioni di progetto per scheda.
- **Esporta diagnostica** include lo stesso payload del profilo più log, riepiloghi della cache, analisi della catena, contesto di arresto anomalo quando disponibile, un riepilogo del problema pronto per essere incollato, README, licenza e avvisi di terze parti. I report rimangono locali finché non li esporti e li condividi.

Impostazioni contiene cinque pagine nell’elenco a sinistra: **Configurazione**, **Generale**, **Percorsi**, **Prestazioni**, e **Aspetto**.

- **Impostazioni / Configurazione** contiene l’inizializzazione dell’area di lavoro, il rilevamento degli strumenti esterni e lo stato degli assistenti per la creazione di risorse.
- **Impostazioni / Generali** riunisce il caricamento automatico degli archivi, la preferenza della cache, il ripristino dell’ultima scheda, le conferme di pulizia, il contesto diagnostico, la registrazione dettagliata del Browser archivio e l’importazione o esportazione diretta dei profili. I filtri dell’archivio partono senza restrizioni dopo l’avvio.
- **Impostazioni / Percorsi** contiene le cartelle radice dei flussi di lavoro, le posizioni degli archivi, le cartelle radice del gioco o dei pacchetti e le cartelle di estrazione.
- **Impostazioni / Prestazioni** controlla le preimpostazioni del carico di lavoro, l'utilizzo del batch di elenchi di archivi/dell'helper nativo, l'indicizzazione opzionale dei file correlati DDS, le cache di anteprima e la memorizzazione nella cache dei pacchetti di anteprima.
- **Impostazioni / Aspetto** controlla il layout, il tema condiviso, la memoria delle dimensioni dei pannelli, tutte le 14 lingue integrate dell’app e i file di lingua personalizzati importati, i caratteri, la densità, i colori del registro e dell’anteprima e le impostazioni grafiche 3D predefinite. **Impostazioni di anteprima...** apre la finestra completa esistente delle impostazioni di anteprima e riutilizza gli stessi controlli attivi e valori memorizzati.

L'esportazione della lingua scrive un file JSON con chiavi inglesi e valori tradotti. Mantieni le chiavi invariate, modifica solo i valori, quindi importa il file da Impostazioni/Aspetto.

<a id="window_layout"></a>

## Finestra e layout

Scegli Compatto o Classico in Impostazioni > Aspetto > Layout, quindi riavvia.

Compatto è il valore predefinito; il layout salvato viene mantenuto.

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-zh-Hant)
