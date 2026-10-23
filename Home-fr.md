# Crimson Desert Mod Workbench · Documentation

[⌂ Accueil](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [☰ Index de la documentation](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-fr) · [🌐 Langue](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Home-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Home-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Home-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant)

[⬇ Télécharger](https://github.com/Ratty123/CDMW-Full/releases) · [Source](https://github.com/Ratty123/CDMW-Full) · [CHANGELOG.md](https://github.com/Ratty123/CDMW-Full/blob/main/CHANGELOG.md)

## Commencer ici

[Liste de contrôle de première exécution](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-fr) · [Créer un nouvel objet](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-fr) · [Éditeur de maillage](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-fr)

<a id="overview"></a>

## Aperçu

| Zone | Outils |
| --- | --- |
| Actifs | [Créer un nouvel objet](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-fr#new_item_studio), [Navigateur d'archives](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-fr#archive_browser), [Bibliothèque de modèles](https://github.com/Ratty123/CDMW-Full/wiki/Model-Library-fr#model_library), et [Créateur d'icônes](https://github.com/Ratty123/CDMW-Full/wiki/Item-Icons-fr#icon_creator) |
| Création | [Éditeur de maillage](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-fr#mesh_editor), [Placement et animations](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-fr#placement_studio), et [Textures](https://github.com/Ratty123/CDMW-Full/wiki/Textures-fr#workflow_overview) |
| Utilitaires | [Gestion des mods](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-fr#mod_management) (y compris [Reconditionner](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-fr#mod_package_retrofit)), [Explorateur de formats](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-fr#format_explorer), [Traductions](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-fr#translation_studio), [Recherche](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-fr#research), et [Recherche de texte](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-fr#text_search) |

Lors d'une première exécution, suivez les instructions suivantes : [Liste de contrôle de première exécution](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-fr#first_run_checklist). L’Espace de travail compact est la disposition du premier démarrage ; un choix Compact ou Classique enregistré reste prioritaire.

> [!NOTE]
> La documentation décrit une version précise des sources. Les versions publiées et de développement peuvent différer ; consultez les notes de version si les commandes ou sorties diffèrent de votre version installée.

<a id="safety"></a>

## Modèle de sécurité

L'application est conservatrice car de nombreux fichiers DDS sont des textures de données, pas des images ordinaires. Une texture qui semble terne, plate, bruyante ou remplie de canaux peut contenir des données de normales, de masques, de vecteurs, de hauteur ou de réponse matérielle.

- **Politique de texture** et les règles automatiques tentent de garder les cartes techniques à risque à l'écart du traitement PNG/upscale générique visible.
- **Profils de planificateur** et **chemins du planificateur** sont des contrôles avancés pour modifier ces hypothèses lorsque vous connaissez la famille de fichiers.
- **Politique d'aperçu** est la vue de contrôle en amont par fichier. Utilisez-le avant les grandes séries.
- **Essai à sec** et les filtres de petits dossiers sont utiles pour valider un plan sans vous engager dans une passe de sortie complète.
- Le correctif d'archive nécessite une action explicite et utilise des sauvegardes lorsqu'elles sont prises en charge ; l'extraction et l'aperçu sont en lecture seule.

Si vous n'êtes pas sûr de ce qu'est un fichier, classez-le ou inspectez-le dans Recherche avant d'attribuer un profil de flux de travail agressif.

## Index de la documentation

- [Liste de contrôle de première exécution](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-fr)
- [Index de la documentation](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-fr)
- [Navigateur d'archives](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-fr)
- [Créer un nouvel objet](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-fr)
- [Éditeur de maillage](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-fr)
- [Textures](https://github.com/Ratty123/CDMW-Full/wiki/Textures-fr)
- [Placement et animations](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-fr)
- [Bibliothèque de modèles](https://github.com/Ratty123/CDMW-Full/wiki/Model-Library-fr)
- [Créateur d'icônes](https://github.com/Ratty123/CDMW-Full/wiki/Item-Icons-fr)
- [Gestion des mods](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-fr)
- [Objets indépendants](https://github.com/Ratty123/CDMW-Full/wiki/Independent-Item-Packages-fr)
- [Traductions / Recherche de texte](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-fr)
- [Explorateur de formats / Recherche](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-fr)
- [Profil et paramètres](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-fr)
- [Dépannage et limites](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-fr)
- [FAQ](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-fr)
- [Contribuer](https://github.com/Ratty123/CDMW-Full/wiki/Contributing-fr)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Home-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Home-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Home-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant)
