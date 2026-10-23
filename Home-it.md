# Crimson Desert Mod Workbench · Documentazione

[⌂ Casa](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [☰ Indice della documentazione](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-it) · [🌐 Lingua](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Home-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Home-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Home-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant)

[⬇ Scarica](https://github.com/Ratty123/CDMW-Full/releases) · [Fonte](https://github.com/Ratty123/CDMW-Full) · [CHANGELOG.md](https://github.com/Ratty123/CDMW-Full/blob/main/CHANGELOG.md)

## Inizia qui

[Lista di controllo per la prima esecuzione](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-it) · [Crea nuovo oggetto](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-it) · [Editor di mesh](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-it)

<a id="overview"></a>

## Panoramica

| Zona | Strumenti |
| --- | --- |
| Beni | [Crea nuovo oggetto](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-it#new_item_studio), [Esplora archivi](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-it#archive_browser), [Libreria di modelli](https://github.com/Ratty123/CDMW-Full/wiki/Model-Library-it#model_library), e [Creatore di icone](https://github.com/Ratty123/CDMW-Full/wiki/Item-Icons-it#icon_creator) |
| Creazione | [Editor di mesh](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-it#mesh_editor), [Posizionamento e animazioni](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-it#placement_studio), e [Trame](https://github.com/Ratty123/CDMW-Full/wiki/Textures-it#workflow_overview) |
| Utilità | [Gestione delle mod](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-it#mod_management) (incluso [Riconfeziona](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-it#mod_package_retrofit)), [Esplora formato](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-it#format_explorer), [Traduzioni](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-it#translation_studio), [Ricerca](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-it#research), e [Ricerca di testo](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-it#text_search) |

Alla prima esecuzione, seguire le istruzioni [Lista di controllo per la prima esecuzione](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-it#first_run_checklist). L’Area di lavoro compatta è il layout del primo avvio; una scelta Compatta o Classica salvata resta prioritaria.

> [!NOTE]
> La documentazione segue la build sorgente che descrive. Versioni pubblicate e di sviluppo possono differire; consulta le note di rilascio se comandi o opzioni di output non corrispondono alla versione installata.

<a id="safety"></a>

## Modello di sicurezza

L'app è conservativa perché molti file DDS sono texture di dati, non immagini ordinarie. Una texture che appare opaca, piatta, rumorosa o piena di canali potrebbe contenere normali, maschere, vettori, altezza o dati di risposta del materiale.

- **Politica sulle texture** e le regole automatiche cercano di tenere le mappe tecniche rischiose lontane dall'elaborazione PNG visibile/upscale generica.
- **Profili del planner** e **percorsi del pianificatore** sono controlli avanzati per modificare tali presupposti quando si conosce la famiglia di file.
- **Politica di anteprima** è la vista di preflight per file. Usalo prima di esecuzioni di grandi dimensioni.
- **Prova a secco** i filtri delle cartelle piccole sono utili per convalidare un piano senza impegnarsi a un passaggio di output completo.
- L'applicazione di patch all'archivio richiede un'azione esplicita e utilizza i backup dove supportato; l'estrazione e l'anteprima sono di sola lettura.

Se non sei sicuro di cosa sia un file, classificalo o esaminalo in Ricerca prima di assegnare un profilo di flusso di lavoro aggressivo.

## Indice della documentazione

- [Lista di controllo per la prima esecuzione](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-it)
- [Indice della documentazione](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-it)
- [Esplora archivi](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-it)
- [Crea nuovo oggetto](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-it)
- [Editor di mesh](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-it)
- [Trame](https://github.com/Ratty123/CDMW-Full/wiki/Textures-it)
- [Posizionamento e animazioni](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-it)
- [Libreria di modelli](https://github.com/Ratty123/CDMW-Full/wiki/Model-Library-it)
- [Creatore di icone](https://github.com/Ratty123/CDMW-Full/wiki/Item-Icons-it)
- [Gestione delle mod](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-it)
- [Oggetti indipendenti](https://github.com/Ratty123/CDMW-Full/wiki/Independent-Item-Packages-it)
- [Traduzioni / Ricerca di testo](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-it)
- [Esplora formato / Ricerca](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-it)
- [Profilo e impostazioni](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-it)
- [Risoluzione dei problemi e limiti](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-it)
- [Domande frequenti](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-it)
- [Contribuire](https://github.com/Ratty123/CDMW-Full/wiki/Contributing-it)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Home-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Home-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Home-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant)
