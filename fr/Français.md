# Crimson Desert Mod Workbench · Documentation

**Français** · [🌐 Langue](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<a id="contents"></a>

<details>
<summary>Contenu</summary>

**Commencer ici**

- [Accueil](#guide-home)
- [Liste de contrôle de première exécution](#guide-getting-started)
- [Index de la documentation](#guide-tools-and-navigation)
- [FAQ](#guide-faq)

**Actifs**

- [Navigateur d'archives](#guide-archive-browser)
- [Créer un nouvel objet](#guide-create-new-item)
- [Bibliothèque de modèles](#guide-model-library)
- [Créateur d'icônes](#guide-item-icons)

**Création**

- [Éditeur de maillage](#guide-mesh-editor)
- [Placement et animations](#guide-placement-and-animations)
- [Textures](#guide-textures)

**Utilitaires**

- [Gestion des mods](#guide-mod-management)
- [Objets indépendants](#guide-independent-item-packages)
- [Traductions / Recherche de texte](#guide-translations-and-text-search)
- [Explorateur de formats / Recherche](#guide-formats-and-research)

**Aide**

- [Profil et paramètres](#guide-settings-and-profiles)
- [Dépannage et limites](#guide-troubleshooting-and-reporting)
- [Bibliothèque des codes d'erreur](#guide-error-code-library)
- [Contribuer](#guide-contributing)

</details>

---

<a id="guide-home"></a>

## Accueil

[⬇ Download](https://github.com/Ratty123/CDMW-Full/releases) · [Source](https://github.com/Ratty123/CDMW-Full) · [CHANGELOG.md](https://github.com/Ratty123/CDMW-Full/blob/main/CHANGELOG.md)

<a id="start-here"></a>

### Commencer ici

[Liste de contrôle de première exécution](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-getting-started) · [Créer un nouvel objet](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-create-new-item) · [Éditeur de maillage](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-mesh-editor)

<a id="overview"></a>

### Aperçu

| Zone | Outils |
| --- | --- |
| Actifs | [Créer un nouvel objet](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#new_item_studio), [Navigateur d'archives](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#archive_browser), [Bibliothèque de modèles](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#model_library), et [Créateur d'icônes](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#icon_creator) |
| Création | [Éditeur de maillage](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#mesh_editor), [Placement et animations](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#placement_studio), et [Textures](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#workflow_overview) |
| Utilitaires | [Gestion des mods](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#mod_management), [Explorateur de formats](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#format_explorer), [Traductions](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#translation_studio), [Recherche](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#research), et [Recherche de texte](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#text_search) |

- Lors d'une première exécution, suivez les instructions suivantes : [Liste de contrôle de première exécution](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#first_run_checklist).
- L’Espace de travail compact est la disposition du premier démarrage ; un choix Compact ou Classique enregistré reste prioritaire.

> [!NOTE]
> - La documentation décrit une version précise des sources.
> - Les versions publiées et de développement peuvent différer ; consultez les notes de version si les commandes ou sorties diffèrent de votre version installée.

<a id="safety"></a>

### Modèle de sécurité

- L'application est conservatrice car de nombreux fichiers DDS sont des textures de données, pas des images ordinaires.
- Une texture qui semble terne, plate, bruyante ou remplie de canaux peut contenir des données de normales, de masques, de vecteurs, de hauteur ou de réponse des matériaux.

- **Politique de texture** et les règles automatiques tentent de garder les cartes techniques à risque à l'écart du traitement PNG/upscale générique visible.
- **Profils de planificateur** et **chemins du planificateur** sont des contrôles avancés pour modifier ces hypothèses lorsque vous connaissez la famille de fichiers.
- **Politique d'aperçu** est la vue de contrôle en amont par fichier. Utilisez-le avant les grandes séries.
- **Simulation** et les filtres de petits dossiers sont utiles pour valider un plan sans vous engager dans une passe de sortie complète.
- Le correctif d'archive nécessite une action explicite et utilise des sauvegardes lorsqu'elles sont prises en charge ; l'extraction et l'aperçu sont en lecture seule.

Si vous n'êtes pas sûr de ce qu'est un fichier, classez-le ou inspectez-le dans Recherche avant d'attribuer un profil de flux de travail agressif.

### Index de la documentation

- [Liste de contrôle de première exécution](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-getting-started)
- [Index de la documentation](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-tools-and-navigation)
- [Navigateur d'archives](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-archive-browser)
- [Créer un nouvel objet](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-create-new-item)
- [Éditeur de maillage](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-mesh-editor)
- [Textures](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-textures)
- [Placement et animations](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-placement-and-animations)
- [Bibliothèque de modèles](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-model-library)
- [Créateur d'icônes](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-item-icons)
- [Gestion des mods](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-mod-management)
- [Objets indépendants](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-independent-item-packages)
- [Traductions / Recherche de texte](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-translations-and-text-search)
- [Explorateur de formats / Recherche](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-formats-and-research)
- [Profil et paramètres](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-settings-and-profiles)
- [Dépannage et limites](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-troubleshooting-and-reporting)
- [Bibliothèque des codes d'erreur](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-error-code-library)
- [FAQ](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-faq)
- [Contribuer](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-contributing)

[↑ Contenu](#contents)

---

<a id="guide-getting-started"></a>

## Liste de contrôle de première exécution

<a id="first_run_checklist"></a>

1. Dans **Paramètres > Apparence**, choisissez la langue, le thème partagé et la disposition Compacte ou Classique souhaités. Compacte est la valeur par défaut au premier démarrage ; un choix enregistré reste prioritaire.
1. Dans **Paramètres > Configuration**, exécutez **Initialiser l'espace de travail** si vous souhaitez que l’application crée ses dossiers de travail habituels, puis vérifiez l’état des composants auxiliaires inclus et facultatifs.
1. Dans **Paramètres > Chemins > Emplacements des archives**, définissez **Jeu / Paquet** sur le dossier Crimson Desert ou la racine des paquets avant la première analyse du Navigateur d’archives.
1. Commencez dans le **Navigateur d'archives** par une exploration en lecture seule : analysez, filtrez, prévisualisez, inspectez les liens de familles de ressources et extrayez un petit échantillon avant d’ouvrir un outil de création.
1. Utilisez l’ [Index de la documentation](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-tools-and-navigation) ou recherchez un outil.
1. Dans **Textures > Agrandir**, définissez **Racine DDS d'origine**, **Racine PNG**, et **Racine de sortie**. Utilisez d’abord **Désactivé** puis un **Real-ESRGAN NCNN** ou **chaiNNer** configuré.
1. Laissez activées la politique de texture privilégiant la préservation et les règles automatiques, prévisualisez le plan, puis testez un petit lot filtré avant de l’élargir.
1. Traitez les actions de modification et d’installation d’archives comme des écritures délibérées : vérifiez la cible, la confirmation, la sauvegarde et le mode de sortie. L’aperçu, l’extraction et la création ordinaire de paquets autonomes ne modifient pas les archives.
1. Une fois la configuration stable, exportez depuis **Paramètres > Général** un profil de l’application afin de pouvoir restaurer ensemble les chemins, les préférences, la langue et la disposition.

Si quelque chose échoue, ouvrez [Dépannage et limites](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#troubleshooting) et vérifiez le Live Log avant de modifier plusieurs paramètres à la fois.

#### Références

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#install)

[↑ Contenu](#contents)

---

<a id="guide-tools-and-navigation"></a>

## Index de la documentation

| Nom | Chemin |
|---|---|
| [Parcourir les archives](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-archive-browser) | Actifs > Parcourir les archives |
| [Créer un nouvel objet](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-create-new-item) | Actifs > Créer un nouvel objet |
| [Bibliothèque de modèles](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-model-library) | Actifs > Bibliothèque de modèles |
| [Icônes d’objets](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-item-icons) | Actifs > Icônes d’objets |
| [Éditeur de maillage](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-mesh-editor) | Création > Éditeur de maillage |
| [Brouillons et mods](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-mesh-editor) | Création > **Brouillons et mods** |
| [Placement et animations](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-placement-and-animations) | Création > Placement et animations |
| [Textures](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-textures) | Création > Textures |
| [Gestion des mods](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-mod-management) | Utilitaires > Gestion des mods |
| [Inspecter les formats de fichier](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-formats-and-research) | Utilitaires > Inspecter les formats de fichier |
| [Modifier les traductions](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-translations-and-text-search) | Utilitaires > **Modifier** les traductions |
| [Recherche de ressources](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-formats-and-research) | Utilitaires > Recherche de ressources |
| [Rechercher du texte dans les fichiers](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-translations-and-text-search) | Utilitaires > Rechercher du texte dans les fichiers |

### Index de la documentation

- [Crimson Desert Mod Workbench · Documentation](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-home)
- [Liste de contrôle de première exécution](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-getting-started)
- [Navigateur d'archives](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-archive-browser)
- [Créer un nouvel objet](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-create-new-item)
- [Éditeur de maillage](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-mesh-editor)
- [Textures](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-textures)
- [Placement et animations](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-placement-and-animations)
- [Bibliothèque de modèles](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-model-library)
- [Créateur d'icônes](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-item-icons)
- [Gestion des mods](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-mod-management)
- [Objets indépendants](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-independent-item-packages)
- [Traductions / Recherche de texte](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-translations-and-text-search)
- [Explorateur de formats / Recherche](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-formats-and-research)
- [Profil et paramètres](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-settings-and-profiles)
- [Dépannage et limites](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-troubleshooting-and-reporting)
- [Bibliothèque des codes d'erreur](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-error-code-library)
- [FAQ](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-faq)
- [Contribuer](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#guide-contributing)

[↑ Contenu](#contents)

---

<a id="guide-faq"></a>

## FAQ

<a id="faq"></a>

##### Dois-je installer un convertisseur DDS ?

- Non.
- Offres groupées CDMW **cd-texture-dx.exe** et l'utilise pour tous les flux de travail d’aperçu et de reconstruction DDS.

##### Dois-je mettre à l'échelle chaque texture ?

- Non.

1. Commencez par des couleurs visibles, une interface utilisateur ou des textures émissives.

- Les normales, les masques compressés, les vecteurs, les cartes de hauteur et les cartes de déplacement doivent généralement rester préservés en premier, sauf si vous connaissez la famille.

##### Quand dois-je utiliser Remplaceur de texture ?

1. Utilisez-le pour des remplacements PNG/DDS modifiés ponctuels.
1. Utilisez Texture Workflow pour la reconstruction par lots ou la mise à niveau par lots d'une arborescence DDS libre.

##### Quel est le premier backend le plus sûr ?

1. Utilisez **Désactivé** d'abord pour prouver les chemins et le comportement de reconstruction DDS.

- Ensuite, testez directement **Real-ESRGAN NCNN** ou une extraction connue **chaiNNer** chaîne sur un petit sous-ensemble.

##### Pourquoi la luminosité ou les détails de sortie ont-ils changé ?

- Amélioration des modèles et des modes de correction peuvent modifier la luminance, le contraste, l'alpha ou les détails.

1. Comparez avec l'original, testez un modèle différent, réduisez les paramètres agressifs ou essayez la correction Source Match pour les textures visibles.

##### Le correctif de l'application peut-il être archivé directement ?

Uniquement pour les workflows pris en charge.

> [!NOTE]
> La navigation, l'aperçu et l'extraction ordinaires sont en lecture seule ; Les actions de correctif nécessitent une confirmation explicite et utilisent la prise en charge de la sauvegarde/restauration lorsqu'elles sont mises en œuvre.

##### Où sont stockés les paramètres ?

- Le fichier de configuration et le cache sont stockés à côté de l'exécutable ou de l'extraction de la source locale.
- Voir [Paramètres, fichiers et dépendances](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#settings_files).

##### Pourquoi la recherche ne trouve-t-elle pas mon sujet ?

Essayez les noms de fonctionnalités, les noms d'onglets, les types de fichiers, les étiquettes de champs ou les symptômes tels que `DDS natif`, `Luminosité`, `normale`, `archive`, `profil`, ou `prêt pour le mod`.

[↑ Contenu](#contents)

---

<a id="guide-archive-browser"></a>

## Navigateur d'archives

<details>
<summary>Index de la documentation</summary>

- [Navigateur d'archives](#archive_browser)
- [Guides du navigateur d'archives](#archive_guides)
- [Inspecteur de prefab](#prefab_inspector)
- [Éditeur de physique HKX](#hkx_physics_editor)

</details>

<a id="archive_browser"></a>

### Navigateur d'archives

- **Navigateur d'archives** est la surface d'inspection intégrée à l'application pour les données du paquet Crimson Desert.
- Il peut parcourir les archives sous forme plate ou arborescente, prévisualiser directement de nombreux formats pris en charge, extraire des fichiers et, pour les flux de travail pris en charge, soit corriger les archives du jeu, soit écrire une sortie libre prête pour un mod avec prise en charge de la confirmation et de la sauvegarde.

> [!WARNING]
> - **Remarque sur la première analyse :** définissez **Paramètres > Chemins > Emplacements d'archives > Jeu/Paquet** d'abord.
> - L’indexation globale facultative des fichiers associés peut prendre beaucoup de temps, car elle lit de nombreux fichiers associés de matériaux pour créer des connexions de texture inversée.
> - Si vous l'activez, laissez-le se terminer ; le nombre de travailleurs et le comportement du cache sont configurés dans **Paramètres > Performances**.

- L’analyse du dossier du jeu ignore par défaut .CrimsonModsCache et bin64/.CrimsonModsCache.
- Les listes d’exclusion personnalisées enregistrées restent inchangées.
- Pour exclure le cache manuellement, ajoutez bin64/.CrimsonModsCache dans **Paramètres** > Chemins > Dossiers ignorés, puis rechargez ou actualisez les archives.
- Aucun fichier n’est supprimé.

- Si une analyse échoue, la fenêtre d’erreur affiche le chemin de l’archive concernée lorsque le processus en arrière-plan le fournit.
- Pour un dossier de mods ou de sauvegarde reconnu, Exclure le dossier et actualiser ajoute ce dossier aux Dossiers ignorés et lance une nouvelle analyse.

> [!NOTE]
> - Aucun fichier n’est supprimé.
> - Cette action n’est pas proposée pour les archives originales du jeu ni pour les dossiers inconnus ; consultez Détails et vérifiez l’installation si nécessaire.

| Zone | À quoi ça sert | Actions typiques |
| --- | --- | --- |
| Fichiers d’archive | Index consultable des entrées de paquet. | Filtrer, trier les colonnes, redimensionner les colonnes, changer de plat/dossiers/catégories, sélectionner des fichiers ou dossiers et lisez les **État** colonne pour le statut de mod actif/original/dupprimé ombré. |
| Aperçu | Aperçu rapide de l'élément sélectionné. | Afficher les images, les résumés de texte/XML/HKX à code couleur, les résumés binaires, l'audio/vidéo, les modèles 3D et le contexte de matériau dérivé du fichier associé. |
| Famille d'actifs | Carte de connexion à la demande pour l'élément sélectionné. | Cliquez **Famille d'actifs** pour charger ou masquer sa liste de relations de textures, de fichiers associés des matériaux, de squelettes, d'animations, de métadonnées, de paquets, d'état de résolution et d'utilisation compte sans réduire la largeur d'aperçu initiale. |
| Détails | Métadonnées et diagnostics structurés. | Vérifiez les tailles, la compression, les étiquettes de paquet, les chaînes, les résumés d'importation, les diagnostics d'aperçu et les avertissements. |
| Recherche d’objets | Recherche visuelle d'objets appuyée par les informations sur les objets, la localisation, les icônes et les relations d'archive. | Recherchez par nom/catégorie d'objet, parcourez les icônes, revenez aux entrées d'archive et choisissez une source de placement parmi les objets résolus. |
| Actions de maillage | Inspection, exportation et création directe de maillages. | Ouvrir dans Éditeur de maillage, exporter OBJ/FBX et les dépendances, examiner les références et séparer les flux de travail HKX/placement non liés. |
| Placement et animations | Placement d'équipement et revue d'animation. | Ouvrez l'espace de travail dédié depuis Création. Les fichiers de physique HKX s'ouvrent dans l'Éditeur de physique HKX depuis le menu Outils ou le menu contextuel du fichier. |

- Analysez les racines des paquets et mettez en cache l'index d'archive découvert localement.
- Filtrer par chemin, paquet, dossier, rôle probable, taille et prévisualisation, puis basculer entre la navigation plate et arborescente si nécessaire.
- Utilisez l’ **État** colonne pour comprendre les doublons des gestionnaires de mods tels que DMM : les lignes de mod actives remplacent les originales, les lignes ombrées sont présentes mais pas la charge utile active, et les lignes ajoutées par le mod n'ont pas d'équivalent original.
- Aperçu des DDS/images pris en charge, des fichiers de type texte, des ressources structurées telles que `.app_xml`, `.prefabdata_xml`, `.prefab`, `.levelinfo`, `.palevel`, `.roadsector`, `.road`, `.nav`, `.pabc`, `.pabv`, `.pabgb`, `.pabgh`, résumés HKX/Havok, audio/vidéo et éléments de modèle tels que `.pam`, `.pamlod`, et `.pac`.
- Extraire le contenu sélectionné ou filtré vers des dossiers libres.
- Utilisez **Recherche d’objets** quand un nom/une catégorie/une icône est un meilleur point de départ qu'un chemin brut ; Les catégories d'armures et d'équipements équestres sont déduites des noms d'objets, des identifiants et des métadonnées du jeu lorsque cela est possible.
- Dans la recherche d’objets, sélectionnez Navires pour parcourir les équipements, plans et matériaux de navires. Cochez Objets du DLC uniquement pour afficher les nouveaux objets de chaque catégorie ; les objets du jeu de base modifiés par le DLC sont exclus. Les nombres affichés par catégorie suivent cette case et le filtre est conservé à la réouverture. Effacer le réinitialise.
- Les engrenages de l’Abysse à sertir se trouvent dans Progression / Reward, sous Skill ou Stat. Les indications d’emplacement d’équipement ne classent pas ces objets parmi les armures.
- Utilisez **Recherche de corps et visages** pour parcourir les modèles et variantes, y compris les créatures et montures, avec des miniatures et un aperçu interactif indépendant.
- Inspectez les textures du modèle référencé, exportez les maillages pris en charge au format OBJ/FBX avec les dépendances, ou ouvrez-en un directement dans Éditeur de maillage. Le remplacement/l'aperçu d'importation, l'échange, l'édition de matériaux et les transferts d'outils de texture ne sont pas des actions de maillage Navigateur d'archives.
- Utilisez [Placement et animations](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#placement_studio) pour examiner le placement des équipements pris en charge, les sockets et les remplacements d'animations.
- Utilisez [Inspecteur de prefab](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#prefab_inspector) pour modifier ce qui compose un prefab et l’enregistrer comme mod.
- Inspectez et extrayez les entrées DDS sans les modifier ici, et restaurez les sauvegardes créées par les opérations de correction non liées à la texture prises en charge.
- Remplacez des sons et modifiez des banques de sons sous forme de mods DMM de fichiers libres : **Importer un WAV comme mod de fichiers libres** sur un `.wem`, et **Remplacer un son intégré comme mod de fichiers libres** ou **Modifier la banque de sons comme mod de fichiers libres** sur un `.bnk`. Les archives du jeu installé ne sont pas modifiées. Voir [Guides du navigateur d'archives](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#archive_guides).
- Utilisez Textures pour modifier, recolorer, agrandir et vérifier les remplacements.

- DLC d’octobre 2026 : analysez le dossier complet du jeu pour inclure dlc/dlc_01.
- La navigation, l’extraction et Créer un nouvel objet prennent en charge les tables compactes du jeu de base et du DLC.
- Les tables DLC vides sont ignorées ; les tables non vides incomplètes bloquent toujours le chargement.
- Créer un nouvel objet exporte des dossiers de mod DMM et des paquets d’objet .cdmw ; les autres gestionnaires de mods ne sont plus pris en charge depuis la mise à jour.
- La modification directe des archives et l’installation par superposition restent indisponibles.

> [!NOTE]
> Les vérifications d’export ne garantissent pas la compatibilité en jeu.

Une table d’extensions PAMT compacte peut omettre son dernier octet nul si sa taille déclarée correspond exactement.

> [!NOTE]
> Les tables invalides sont toujours refusées ; l’écriture dans les archives reste non prise en charge.

- La Recherche d’objets affiche les icônes de navires et les liens vers les modèles retrouvés ; les icônes indisponibles restent représentées par une lettre.
- La Recherche de corps et visages lit les noms des personnages du jeu de base et du DLC.

- Le DLC fournit ses propres copies d'environ 13 500 fichiers de base, surtout des textures, des données de niveau et des modèles.
- Le navigateur d'archives, les aperçus et les éditeurs ouvrent la copie du DLC, que le jeu devrait charger à la place du fichier de base.
- La recherche par nom d'objet trouve aussi les objets du DLC.
- Les paquets de textures peuvent remplacer des textures fournies uniquement par le DLC ; un tel paquet nécessite le DLC installé.
- Les entrées audio proposent **Importer** un WAV comme mod de fichiers libres, qui écrit un mod de fichiers libres pour DMM au lieu de modifier les archives du jeu.

Si l’aperçu d’un DDS affiche des octets bruts, ouvrez Détails et joignez à votre rapport le chemin du fichier et la ligne commençant par Decoded preview failed.

> [!NOTE]
> Les chaînes lisibles seules ne permettent pas d’identifier l’erreur de décodage.

- Les fichiers préparés des archives et le cache des aperçus DDS prennent en charge les chemins Windows longs sans modifier les paramètres de Windows.
- Si l’accès échoue encore, Détails indique l’erreur du système d’exploitation et la longueur du chemin.

- Rouvrez l’entrée DDS ou choisissez Actualiser pour relancer un aperçu ayant échoué.
- L’affichage de secours des octets bruts n’est pas enregistré comme un aperçu réussi.

- Tous les formats d'archive ne sont pas modifiables.
- La prise en charge de la navigation et de l'aperçu est plus large que la prise en charge des correctifs, utilisez donc les actions visibles à côté de l'aperçu pour voir ce qui est actuellement disponible pour l'entrée sélectionnée.

- Si les textures référencées par un modèle sont introuvables, l’aperçu affiche sa géométrie avec l’avertissement Textures indisponibles.
- Les textures par défaut d’un autre matériau ne sont pas réutilisées.

#### Export GLB / FBX / OBJ

1. Choisissez Exporter ce modèle en GLB... pour un modèle PAC, PAM ou PAMLOD.

- GLB apparaît en premier pour l’édition avec armature ; FBX et OBJ restent disponibles.
- GLB comprend les métadonnées associées et les textures trouvées, ainsi que les poids si le squelette et la correspondance des os sont résolus.

1. Gardez les fichiers associés ensemble pour l’édition aller-retour.
1. Consultez les avertissements : sans squelette ou correspondance résolue, l’export ne contient aucun poids utilisable.

- OBJ ne contient que la géométrie.

L’export OBJ accepte les caractères chinois et les autres caractères non anglais dans les noms des dossiers et fichiers de sortie, quelle que soit la langue de l’interface.

1. Sélectionnez des lignes de fichiers PAC, PAM ou PAMLOD avec Ctrl ou Maj. Les dossiers et les autres types de fichiers sont exclus.
1. Pour plusieurs modèles, choisissez « Export groupé des modèles sélectionnés en GLB... » (ou FBX ou OBJ) sous Exporter, puis un dossier de sortie.
1. Chaque modèle reçoit un nouveau dossier avec ses fichiers référencés trouvés. Les dossiers existants sont conservés. OBJ garde les coordonnées d’origine. L’export PAC en GLB ou FBX échoue sans squelette utilisable, sauf si Autoriser l’export sans squelette est activé.
1. Les modèles sont exportés un par un. Annuler conserve les exportations terminées et arrête le travail restant. Consultez les résultats finaux par modèle et utilisez Copier le rapport pour partager les échecs ou les avertissements.

<a id="archive_guides"></a>

### Guides du navigateur d'archives

#### Analysez les paquets

1. Définissez la racine du paquet dans **Paramètres > Chemins > Emplacements des archives**. Il doit s’agir du dossier Crimson Desert ou de la racine de paquet qui contient les fichiers d’archive du jeu.
1. Cliquez **Numériser**. Réutilisez le résultat mis en cache lors des analyses suivantes si les fichiers du paquet n’ont pas changé.
1. Utilisez la vue plate lors d'une recherche large et la vue arborescente lorsque vous suivez des dossiers.

> [!NOTE]
> - **Trouver des éléments rapidement :** la recherche principale vérifie les chemins, les noms de base et les alias d'objet/localisation liés lorsque l'index du nom de l'objet est disponible.
> - **Nom de l’objet** affichent un nom de hachage ItemInfo/localisation vers le modèle direct lorsqu'il est disponible, sinon il affiche le nom de famille de modèles, d'icône, de texture ou de fichier associé le mieux associé.
> - Passez la souris sur la cellule pour voir si le nom est exact ou déduit ; un nom déduit est une preuve de navigation, et non une preuve que le fichier sélectionné est cet objet.

#### Trouver les fichiers utiles

- Filtrer par fragments de chemin, paquet, extension de fichier, rôle, taille et prévisualisation.
- Utilisez des filtres d'inclusion pour ce que vous voulez et des filtres d'exclusion pour les familles bruyantes.
- Pour les maillages et les fichiers associés, cliquez sur **Famille d'actifs** pour charger les textures associées, XML, les fichiers associés de matériaux, les squelettes et les métadonnées uniquement lorsque cela est nécessaire.
- Utilisez **Recherche d’objets** pour la recherche basée sur le nom/l'icône/la catégorie lorsque le chemin de l'archive est inconnu.

#### Recherche inversée de références

1. Sélectionnez une texture, un son, un clip d'animation, un espace de fusion, un diagramme d'action ou une séquence, ouvrez Famille d'actifs et cliquez sur Rechercher les références pour parcourir les fichiers pris en charge dans les archives chargées.
1. Examinez séparément Références confirmées et Correspondances supposées par nom. Les fichiers référents apparaissent dans Utilisé par et Famille d'actifs sans devenir automatiquement des dépendances d’exportation.

Références confirmées indique les chemins explicites ou les identifiants de médias Wwise.

> [!NOTE]
> Un identifiant ne détermine ni la langue ni le remplacement d’archive utilisé à l’exécution.

Les chaînes complètes d’événements, de musique et de déclencheurs du jeu ne sont pas reconstruites.

Les recherches de sons examinent d’abord les banques et les métadonnées textuelles.

> [!NOTE]
> Les identifiants des banques correspondent aux noms de fichiers .wem numériques ; les sons nommés nécessitent une référence à leur chemin ou à leur nom de fichier.

- Les diagrammes d'action, les espaces de fusion et les séquences enregistrent les clips et les sous-diagrammes par rapport aux dossiers depuis lesquels le jeu les lit.
- Ces chemins comptent comme des références confirmées, et la Famille d'actifs d'un diagramme d'action liste les clips, espaces de fusion, sous-diagrammes et prefabs qu'il nomme.

#### Modifier un diagramme d'action

1. Dans Navigateur d'archives, cliquez sur **Diagrammes d'action** et choisissez **Trouver un diagramme d'action par personnage...**, sélectionnez l'emplacement d'arme d'un personnage et cliquez sur **Modifier le diagramme**. Vous pouvez aussi faire un clic droit sur un diagramme d'action (.paac) et choisir **Modifier le diagramme d'action...**.
1. Sous chaque emplacement, la recherche liste les diagrammes que le diagramme de l'emplacement inclut. Le diagramme lu dépend des armes équipées : vérifiez donc l'emplacement de cet équipement et ses diagrammes inclus. La posture au repos de Kliff avec deux armes vient de dualweapon_upper, que son diagramme SubWeapon inclut.
1. Dans l'onglet Animations, sélectionnez une animation. Changez son clip ou son espace de fusion et cliquez sur **Définir pour cette animation** ; les autres animations qui lisent le même clip gardent le leur.
1. **Utiliser la durée du clip** règle la Fin du clip de l'animation sur la durée du clip du champ Clip. **Afficher dans le Navigateur d'archives** trouve ce clip pour que vous puissiez le prévisualiser pendant que l'éditeur reste ouvert.
1. Cliquez sur **Autres diagrammes lisant ce clip...** pour voir quels autres diagrammes lisent le clip sélectionné et quels personnages les utilisent. Le jeu choisit un diagramme selon le personnage et l'arme en main ; cochez donc chaque diagramme qui doit changer et cliquez sur **Modifier dans les diagrammes cochés** : ils reçoivent le même changement de clip dans le même mod à l'export.
1. Saisissez de nouvelles valeurs de temps dans la colonne Nouveau sous Synchronisation temporelle. La vitesse du diagramme, au-dessus des onglets, s'applique à tout le diagramme.
1. Certains mouvements, comme les esquives et les roulades, peuvent être lus depuis le diagramme du bas du corps du personnage (pour Kliff, basic_lower). Si une modification de temps ne se voit pas en jeu, vérifiez aussi ce diagramme.
1. Sous Événements d'image, sélectionnez un événement pour changer son socket, sa pièce d'équipement, son effet, son prefab ou son séquenceur, ou le mode et la durée de transition d'un événement de socket. Choisissez Seulement cette animation ou Toutes les animations qui utilisent cet événement, puis cliquez sur **Définir les champs de l'événement**.
1. Dans l'onglet Noms et chemins, choisissez une table, sélectionnez une entrée et cliquez sur **Remplacer partout** pour modifier chacune de ses utilisations dans le diagramme.
1. Cliquez sur **Appliquer et relire**. Les tableaux et la liste des modifications montrent maintenant ce que contient le diagramme modifié.
1. Cliquez sur **Exporter le mod DMM...**, nommez le mod et cliquez sur **Envoyer vers DMM**, puis activez-le dans DMM et cliquez sur Mount. **Enregistrer le dossier du mod...** écrit le même dossier de mod ailleurs.
1. Pour livrer plusieurs diagrammes en un seul mod, exportez chaque diagramme sous le même nom de mod avec Garder les autres diagrammes déjà présents dans un mod de ce nom coché. Pour reprendre un mod plus tard, cliquez sur **Diagrammes d'action**, choisissez **Ouvrir un mod de diagrammes d'action...** et sélectionnez son dossier.

Seuls les champs ci-dessus peuvent changer.

> [!NOTE]
> - Les branches, les conditions et le reste du contenu des événements d'image restent ceux d'origine, et les tables partagées commonactioninfo ne peuvent pas être modifiées.
> - CDMW avertit quand un clip, un espace de fusion ou un séquenceur est absent des archives du jeu, ou quand un nom de socket, de pièce ou d'effet n'est pas dans le diagramme ; un socket ou une pièce que le personnage n'a pas ne fait rien.

Si un nouveau clip est plus long ou plus court, ajustez les temps de début et de fin de l'animation.

> [!WARNING]
> Les changements de clip (une fois modifiés tous les diagrammes qui lisent le clip), la vitesse du diagramme et les fenêtres de vitesse ont fonctionné en jeu ; les autres valeurs de temps et les modifications d'événements n'ont pas encore été testées en jeu.

- Famille d'actifs liste les métadonnées d'événements d'un clip, son LOD de distance et ses copies dans les autres langues de doublage sous Structure de chemin.
- Un clip de synchronisation labiale et la réplique vocale de même nom et de même langue sont associés sous Nom de la réplique ; aucun des deux fichiers ne nomme l'autre.
- Les détails des sons Wwise indiquent le codec, la durée, les points de boucle et les marqueurs.

> [!NOTE]
> La recherche est en lecture seule et peut être annulée.

Les fichiers de plus de 32 Mio sont ignorés ; la recherche continue par lots limités, sans plafond fixe du nombre total d’octets lus, jusqu’à 2 000 résultats.

> [!NOTE]
> Vérifiez les compteurs de fichiers ignorés, illisibles et non pris en charge ; l’absence de résultats ne signifie pas que la ressource est inutilisée.

#### Modifier les valeurs des tables du jeu

1. Dans le Navigateur d'archives, faites un clic droit sur une table de données du jeu (`.staticinfoheader` ou `.staticinfobody`), comme inventory ou dropsetinfo, et choisissez **Modifier les valeurs des tables du jeu...**.
1. Choisissez une table et cliquez sur **Charger la table**, puis sélectionnez une ligne. Saisissez une partie d’un nom ou une clé pour filtrer les lignes.
1. Sélectionnez une valeur, saisissez la nouvelle valeur et cliquez sur **Définir la valeur**. La liste des modifications regroupe toutes les modifications de ce mod, toutes tables confondues.
1. Nommez le mod et cliquez sur **Écrire le mod DMM…**, puis activez-le dans DMM et cliquez sur Mount.

- Les valeurs proposées sont la taille des sacs, les taux de butin et les quantités des ensembles de butin, la probabilité qu’un PNJ lâche son équipement, l’expérience de chaque niveau, les niveaux et temps de recharge des compétences, les hausses de prime, les limites de mercenaires et les options de gameplay.
- Les taux de butin sont exprimés en millionièmes : 1 000 000 signifie à chaque fois.

> [!NOTE]
> - Les lignes que le DLC modifie conservent les autres valeurs du DLC, et les lignes qui n’existent que dans le DLC ne peuvent pas être modifiées, car DMM ne prend pas en compte la copie d’une table du DLC fournie par un mod.
> - Pour livrer des modifications de tables avec un nouvel objet, utilisez **Modifications des tables du jeu…** à l’étape Statistiques de Créer un nouvel objet ; les paquets d’objets (.cdmw) ne les contiennent pas.

Aucune de ces modifications n’a été testée en jeu.

#### Remplacer des sons et modifier des banques de sons

1. Pour remplacer un son, faites un clic droit sur un `.wem` et choisissez **Importer un WAV comme mod de fichiers libres**, ou faites un clic droit sur un `.bnk` et choisissez **Remplacer un son intégré comme mod de fichiers libres** pour choisir l'un des sons qu'il contient.
1. Choisissez le nouvel audio. Un `.wem` créé avec votre propre installation de Wwise est utilisé tel quel ; tout autre audio devient du PCM non compressé avec les canaux et la fréquence d'échantillonnage de l'original, ce qui est plusieurs fois plus volumineux.
1. CDMW trouve toutes les banques de sons qui jouent ce son et les écrit avec le nouveau fichier dans un seul mod, afin que les banques décrivent la nouvelle taille et le nouveau format. Cela peut prendre une minute lors de la première analyse de toutes les banques.
1. Pour modifier les valeurs stockées d'une banque, faites un clic droit sur un `.bnk` et choisissez **Modifier la banque de sons comme mod de fichiers libres**. Modifiez le volume, la hauteur, les filtres, les délais, le nombre de boucles ou les poids de playlist dans la colonne **Nouveau** ou ajoutez ou supprimez ces propriétés. Vous pouvez aussi ajouter un son à un conteneur aléatoire (une copie de l'un de ses sons qui joue votre audio) ou en retirer un.
1. Choisissez le dossier d'exportation, puis copiez le mod dans le dossier des mods de DMM, activez-le et cliquez sur Mount.

- Sur un bus, Volume n'affecte que les sons routés directement vers ce bus ; BusVolume est le volume propre du bus.
- La musique conserve la durée de clip du son d'origine : un remplacement plus long est coupé et un plus court est suivi de silence. Le message de fin l'indique.
- DMM traite les fichiers d'un dossier de langue (par exemple `sound\windows\english(us)\`) comme une variante linguistique et ne les utilise que lorsque cette langue est sélectionnée dans DMM.

> [!WARNING]
> - **Limites :** CDMW ne peut pas encoder lui-même en Wwise Vorbis.
> - Une réplique vocale nommée (un `.wem` portant un nom au lieu d'un numéro) n'accepte qu'un fichier Wwise Vorbis `.wem`, car c'est le jeu qui décide comment il est décodé ; le remplacement d'une telle réplique n'a pas encore été testé en jeu, pas plus que la suppression d'un son d'un conteneur.
> - Les sons qu'une banque ne diffuse qu'avec un préfixe non reconnu, ou qui sont lus via les sources externes du jeu, sont refusés.
> - Les modifications de valeurs, les propriétés ajoutées, les sons échangés, le PCM et les sons ajoutés aux conteneurs ont été testés en jeu via DMM.

#### Ajouter des os à un squelette

1. Faites un clic droit sur un squelette `.pab` et choisissez **Ajouter des os...**.
1. Sélectionnez l'os auquel rattacher les nouveaux os, dans l'arborescence ou dans les vues de face et de côté, puis cliquez sur **Ajouter un os enfant** ou **Ajouter une chaîne...** et définissez le décalage de chaque nouvel os.
1. Cliquez **Enregistrer comme mod...** pour écrire un paquet libre prêt pour le mod, ou **Enregistrer le brouillon...** pour reprendre plus tard.
1. Pour un nouvel objet, choisissez plutôt **Ajouter des os...** dans la ligne Armature de Créer un nouvel objet, afin qu'un modèle importé puisse être pondéré sur les nouveaux os et que l'objet les inclue.

> [!WARNING]
> - **Expérimental :** un squelette avec des os ajoutés n'a pas été testé en jeu.
> - Les nouveaux os n'ont ni animation ni physique propres, les os d'origine ne peuvent pas être renommés, supprimés ni réordonnés, et un autre mod qui remplace le même fichier de squelette écrase les os ajoutés.

#### Trouver des corps et visages

- Après l'analyse, ouvrez **Recherche de corps et visages**.

1. Choisissez **Corps** ou **Faces**, puis **Ressources uniques** ou **Variantes d'apparence**.

- Recherchez des noms, ID ou chemins, puis filtrez par composant, famille et état de résolution.

- **Utilisé par / Composants** relie les maillages partagés et les apparences.
- **Afficher les fichiers exacts** ou **Afficher les fichiers liés** renvoie la sélection au navigateur d'archives pour l'extraction ou l'exportation.
- Les miniatures se chargent pendant la navigation.

- **Apparence de base** applique le contexte pris en charge ; la personnalisation complète n'est pas reproduite.
- **Textures indisponibles** indique un aperçu géométrique seul.
- Les visages intégrés utilisent leur corps ; les modèles non résolus restent listés avec leurs sources.

> [!NOTE]
> Rouvrez la recherche après l'actualisation des archives.

- Les aperçus conservent la forme de visage sélectionnée lorsque le squelette est partagé.
- Les visages sans ajustement de forme conservent leur géométrie d’origine.

- **Exporter en FBX…** exporte les modèles sélectionnés en fichiers FBX, chacun avec la forme de visage que lui donne l'apparence sélectionnée.

1. Choisissez un dossier de sortie ; l'export suivant commence à cet endroit.

- **Apparence de Kliff issue de Character Creator…** exporte l'apparence que le mod Character Creator de Khione95 donne à Kliff, un FBX par partie (corps, tête, cheveux et barbe), chacun avec la forme de visage que lui donne son préfabriqué du jeu.
- Il lit les fichiers du mod dans `bin64\CharacterCreator` et ne modifie rien ni là ni dans vos sauvegardes.
- Le bouton est disponible lorsque le mod est installé ; choisissez un dossier de sortie, et le résultat liste les fichiers de chaque partie.

La taille, l'échelle de la tête, les couleurs et les curseurs sont indiqués mais pas appliqués aux fichiers FBX.

> [!NOTE]
> - Seule l'apparence de Kliff est lue, car les profils de Damiane et d'Oongka n'atteignent pas ces personnages en jeu.
> - CDMW lit Character Creator 9.1.16 et refuse les autres versions.

| Objectif | Utilisez | Remarques |
| --- | --- | --- |
| Trouver un modèle de personnage ou d'objet | Recherche par racine de fichier, dossier ou nom dans le jeu ; utilisez **Nom de l’objet** colonne quand disponible. | L'info-bulle identifie les noms directs et les preuves de navigation déduites sans consacrer une deuxième colonne de tableau à la confiance. |
| Indiquer quel doublon est actif | Lisez l' **État** colonne. | **Mod actif** est la charge utile de remplacement qui l'emporte actuellement sur un original ; **Original ombré** ou **Mod masqué** signifie qu'une autre ligne avec le même chemin virtuel a la priorité. |
| Trouver des textures utilisées par un modèle | Sélectionnez le modèle et cliquez **Famille d'actifs**. | Résolu signifie que l'application a trouvé une entrée d'archive ; partiel signifie que les métadonnées existent mais que certaines données de décodage de texture ou d'archive sont incomplètes. |
| Vérifier l'emplacement de l'équipement | Ouvert **Placement et animations**. | préparez la cible et le remplacement, comparez leur placement et leur animation, puis examinez les fichiers exacts avant l'exportation. |
| Trouver les valeurs des matériaux | Rechercher `.pac_xml`, `.pam_xml`, `.pamlod_xml`, ou `.pami` fichiers associés. | Inspectez le fichier associé et sa famille de ressources comme contexte en lecture seule. L’éditeur de maillage propose **Lueur**, Translucidité et Expériences de shader à titre expérimental pour les pièces prises en charge dont les dépendances de matériaux sont capturées. |
| Comprendre un fichier sélectionné | Ouvert **Détails**. | Les détails incluent le paquet, la taille brute/stockée, la compression, l'aperçu diagnostics, chaînes lisibles et résumés d'importation. |

#### Doublons modifiés et lignes actives

- Lorsque les paquets d'origine et modifiés contiennent le même chemin virtuel, le navigateur garde les deux lignes visibles afin que vous puissiez inspecter exactement ce qui existe.
- **Mod actif** et **Original actif** marquez la ligne qui gagne actuellement pour ce chemin virtuel. **Ombré** les lignes ont une priorité inférieure. **Ajouté par un mod** signifie que le fichier n'existe que dans un paquet de mod.
- Utilisez-le avant d'extraire ou de remplacer des fichiers afin de savoir si vous recherchez des données de jeu originales ou un remplacement de DMM/gestionnaire de mods.

#### Exporter les chemins de fichiers

- Choisissez Actions > Exporter les chemins de fichiers... pour enregistrer une référence TXT ou CSV sans extraire le contenu des fichiers.
- Choisissez Tous les fichiers, Résultats filtrés, Fichiers sélectionnés (jusqu'à 4 096) ou Dossier sélectionné (avec sous-dossiers). Les exports filtrés et de dossiers utilisent la dernière recherche appliquée et incluent les lignes correspondantes au-delà de la page visible.
- TXT écrit un chemin relatif à l'archive par ligne. CSV ajoute les colonnes filename, package et source_pamt. Les chemins en double sont conservés afin de distinguer les copies présentes dans les archives.
- Tous les fichiers inclut uniquement le catalogue chargé ; les dossiers ignorés restent exclus. Annuler laisse le fichier de destination existant intact. La liste n'ajoute aucun préfixe d'installation pour les gestionnaires de mods.

#### Extraire ou transférer

- Sélectionnez tous types de fichiers avec Ctrl ou Maj, puis faites un clic droit sur une ligne sélectionnée et choisissez Extraire la sélection. Vous pouvez mélanger les formats.
- Choisissez Extraire les éléments filtrés dans Actions ou dans le menu contextuel d’un fichier pour extraire tous les résultats de la recherche appliquée, y compris les pages non chargées. Appliquez d’abord les filtres modifiés avec Rechercher.
- Faites un clic droit sur un dossier et choisissez Exporter le dossier... pour extraire son contenu correspondant aux filtres et ses sous-dossiers.
- Définissez le dossier Extrait dans **Emplacements des archives**, puis vérifiez la destination et les options pour les fichiers existants. Les fichiers conservent leurs formats et chemins de dossiers d’origine ; la conversion OBJ/FBX est distincte.
- La sélection de fichiers individuels est limitée à 4 096 lignes. Pour des ensembles plus volumineux, utilisez Extraire les éléments filtrés ou Exporter le dossier....
- Les exports attendent que chaque fichier soit sur le disque avant de signaler leur réussite. Désactivez **Paramètres > Performances > Sécurité de l'export** pour des exports de nombreux fichiers bien plus rapides ; une coupure de courant ou un plantage du système juste après un tel export peut laisser certains fichiers exportés vides ou incomplets.
- Extrayez les images DDS/compatibles si nécessaire, puis ouvrez directement l'outil de texture dédié. Navigateur d'archives maintient le traitement des textures en dehors de sa surface d'action normale.

- Le correctif d'archive est intentionnellement séparé de la navigation normale.
- Les actions de correctif n'apparaissent que pour les formats pris en charge et utilisent une confirmation explicite ainsi qu'une sauvegarde/restauration si disponible.
- L'audio est plutôt écrit sous forme de mods DMM de fichiers libres.

<a id="prefab_inspector"></a>

### Inspecteur de prefab

- Un prefab liste les éléments qui composent un objet : son maillage et ses autres fichiers, ses sockets, ses effets et la position de chaque élément.
- L’inspecteur de prefab affiche cette liste et vous permet de la modifier.
- Les archives du jeu ne sont jamais modifiées ; le résultat est enregistré comme mod.

#### Ouvrir un prefab

1. Dans le Navigateur d'archives, faites un clic droit sur un fichier .prefab et choisissez **Ouvrir l’inspecteur de prefab...** La barre de progression indique la lecture du fichier et l’indexation des archives.
1. Cochez **Seules les lignes que je peux modifier** pour masquer tout ce que vous ne pouvez pas modifier.

Chaque objet est un titre, avec ses fichiers, textes et valeurs en dessous.

#### Le modifier

- Double-cliquez sur un chemin de fichier pour en saisir un nouveau, ou choisissez **Remplacer par un autre fichier...** pour choisir parmi les fichiers de ce type présents dans le jeu. Toutes les longueurs sont acceptées.
- Double-cliquez sur un texte, comme un nom de socket, une étiquette ou un alias, pour le modifier. Laissez une ligne vide pour l’effacer.
- Double-cliquez sur un placement pour le déplacer, le faire pivoter ou le redimensionner. Chaque entrée d’une liste de placements a sa propre ligne.
- Double-cliquez sur un nombre, une option ou un vecteur pour le modifier. Les valeurs dont la structure n’est pas confirmée, comme les couleurs, sont affichées mais ne peuvent pas être modifiées.
- Faites un clic droit sur un objet et choisissez **Dupliquer cet objet** ou **Supprimer cet objet**. Ces actions s’appliquent immédiatement : enregistrez ou annulez d’abord les modifications des lignes.
- Faites un clic droit sur une ligne et choisissez **Annuler cette ligne**, ou cliquez sur **Annuler toutes les modifications** pour recommencer.

#### L’enregistrer

1. Cliquez sur **Enregistrer les modifications...**, lisez la liste des modifications et les éventuels avertissements, puis confirmez.
1. Fermez la fenêtre et choisissez comment enregistrer : **Paquet d’objet (.cdmw)...** crée un nouveau paquet d’objet pour la page Mods, **Ajouter à un paquet d’objet...** ajoute la modification à un paquet existant comme sa version suivante, et **Dossier de fichiers libres...** crée un dossier de mod pour DMM.

Avec **Ajouter à un paquet d’objet...**, le prefab peut utiliser un maillage ajouté par l’objet du paquet lui-même.

Pour réutiliser des modifications, **Exporter le JSON de modification du prefab...** les enregistre dans un fichier texte, et **Importer un JSON de modification du prefab...** en applique un au prefab sélectionné et propose les trois mêmes façons d’enregistrer.

> [!WARNING]
> - **Limites :** Le chargement de prefabs modifiés en jeu n’a pas été testé.
> - Environ 0,5 % des prefabs ne sont lus qu’en partie ; sur ceux-ci, un chemin de fichier ne peut être remplacé que par un chemin de même longueur exacte, et rien d’autre ne peut être modifié.
> - Un paquet d’objet ne se charge pas après une mise à jour du jeu qui modifie le prefab d’origine, si la modification a été faite sur la version d’un autre mod, ou si un chemin désigne un fichier que ni le jeu ni le paquet ne fournit.
> - Les prefabs enregistrés avec **Dupliquer cet objet** ou **Supprimer cet objet** dans la version 0.11.0-alpha.31 ou antérieure sont endommagés ; refaites ces modifications à partir de la copie du jeu.

<a id="hkx_physics_editor"></a>

### Éditeur de physique HKX

- L'Éditeur de physique HKX affiche un fichier de physique Havok de façon lisible et enregistre vos modifications sous forme de mod DMM.

1. Sélectionnez un fichier HKX dans le Navigateur d'archives, puis choisissez Outils > Physique / HKX > Modifier la physique HKX, ou utilisez le menu contextuel du fichier.

| Onglet | Ce que vous pouvez modifier |
| --- | --- |
| Aperçu | Ce qu'est le fichier, combien d'articulations et de noms il contient, et les étapes pour créer un mod. |
| Articulations | Jusqu'où chaque articulation de ragdoll ou de système physique se plie, se tord et pivote, en degrés, et quelle est sa raideur. La raideur de toutes les articulations peut être ajustée d'un coup. |
| Noms | Noms de corps, d'os et d'articulations, de n'importe quelle longueur. |
| Collision | Un objet peut reprendre le fichier de collision complet d'un autre objet du même type. |

#### Créer un mod de ragdoll

1. Sélectionnez un fichier dans le dossier character/bin__/havokphysics et ouvrez l'éditeur.
1. Choisissez une articulation dans l'onglet Articulations et modifiez ses valeurs. La valeur d'origine est affichée à côté de chacune.
1. Cliquez sur Enregistrer comme mod DMM, choisissez un dossier et un nom, puis activez le mod dans DMM et cliquez sur Mount.
1. Testez-le en jeu et modifiez une seule chose à la fois.

> [!WARNING]
> - **Limites :** la physique modifiée n'a pas été testée en jeu.
> - Les formes de collision ne peuvent pas être redimensionnées ni modifiées une par une, et il est impossible d'ajouter des corps, des articulations ou du tissu ; aucun fichier HKX ne contient de tissu.
> - Renommer une section de fichier, un squelette ou un os peut rendre un fichier inutilisable.
> - L'enregistrement ne modifie jamais les archives du jeu.

#### Références

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/README.md)

[↑ Contenu](#contents)

---

<a id="guide-create-new-item"></a>

## Créer un nouvel objet

<details>
<summary>Index de la documentation</summary>

- [Modèle](#new_item_studio-1)
- [Identité](#new_item_studio-2)
- [Reprendre un paquet](#new_item_studio-3)
- [Modèle et emplacement](#new_item_studio-4)
- [Stats & Tarifs](#new_item_studio-5)
- [Effets et avantages](#new_item_studio-6)
- [Répartition](#new_item_studio-7)
- [Sortie](#new_item_studio-8)
- [Dépannage](#new_item_studio-9)

</details>

<a id="new_item_studio"></a>

**Créer un nouvel objet** crée un nouvel équipement ou objet utilisable à partir d’un modèle de jeu pris en charge.

- DLC d’octobre 2026 : analysez le dossier complet du jeu pour inclure dlc/dlc_01.
- La navigation, l’extraction et Créer un nouvel objet prennent en charge les tables compactes du jeu de base et du DLC.
- Les tables DLC vides sont ignorées ; les tables non vides incomplètes bloquent toujours le chargement.
- Créer un nouvel objet exporte des dossiers de mod DMM et des paquets d’objet .cdmw ; les autres gestionnaires de mods ne sont plus pris en charge depuis la mise à jour.
- La modification directe des archives et l’installation par superposition restent indisponibles.

> [!NOTE]
> Les vérifications d’export ne garantissent pas la compatibilité en jeu.

1. **Modèle**: recherchez des noms internes, des clés d'objet, des types d'équipement ou tout nom de langage de jeu disponible. Le tableau affiche les noms anglais lorsqu'ils sont disponibles.
1. **Identité**: conserver les ID attribués ou choisir Manuel. Les noms anglais sont requis ; les entrées de langue d'objet manquantes reviennent à l'anglais.
1. **Modèle et emplacement**: conserver le modèle ou importer un glTF, un GLB, un OBJ, un DAE, un FBX ou un ZIP. FBX a besoin du convertisseur configuré. Vérifiez l'emplacement, les matériaux, les variantes, les colorants et l'icône.
1. **Stats & Tarifs**: comparez les valeurs brutes du jeu avec le modèle. Les modifications avancées des statistiques restent expérimentales.
1. **Effets et avantages**: choisissez les avantages du gameplay séparément des effets visuels. Quatre avantages est le plafond par défaut ; cinq à huit nécessitent le mode expérimental. Appliquez un placement d’effet par étapes avant la planification.
1. **Répartition**: vérifiez les boutiques, les recettes de fabrication, les sources de récompenses prises en charge et les groupes d’objets. Les modes de distribution enregistrés sont inclus dans le plan final.
1. **Sortie**: **Construire le plan** est une opération en lecture seule. Exportez un dossier de mod DMM ou un paquet d’objet .cdmw.

Les sockets valides du modèle sont conservés.

> [!NOTE]
> Le transfert des poids d'armure nécessite un modèle compatible ou un corps donneur vérifié ; désactivez la physique du modèle et examinez les avertissements de **Construire le plan**.

- Chaque section de maillage est limitée à 65,535 sommets.
- Les teintures des modèles importés sont désactivées par défaut.

Les superpositions d’archives sont désactivées, car elles sont incompatibles avec la mise à jour du DLC.

> [!NOTE]
> Les effets sont des aperçus approximatifs et n’ajoutent pas de dégâts élémentaires.

> [!WARNING]
> La création du mod ou le démarrage du jeu réussis ne confirment ni la possibilité d’équiper l’objet, ni son apparence, ses caractéristiques ou son comportement dans une partie sauvegardée.

<a id="new_item_studio-1"></a>

### Modèle

1. Commencez par un modèle de la même famille d'équipement.
1. Gardez son modèle original pour un premier essai, attribuez un nom, choisissez une boutique prise en charge, puis créez un paquet distinct.

- Vous vérifiez ainsi l'identité et la distribution avant d'ajouter géométrie importée, matériaux ou effets.

<a id="new_item_studio-2"></a>

### Identité

1. Le nom et la description visibles définissent ce que voit le joueur.

- Les identifiants techniques automatiques évitent les collisions connues ; Manuel est une option avancée.
- Renommer le dossier du mod change les métadonnées du paquet, pas l'identité de l'objet.
- Mettre à jour un paquet indépendant existant exige de conserver explicitement l'identité du paquet choisi.

<a id="new_item_studio-3"></a>

### Reprendre un paquet

- **Brouillons et mods** liste chaque paquet d’objet .cdmw que vous enregistrez ici.

1. Choisissez-y **Continuer l'édition** pour rouvrir l’objet avec les paramètres utilisés pour l’enregistrer.

- Construisez le plan, puis choisissez Mettre à jour le paquet repris à l’étape **Sortie** pour le réenregistrer avec la même identité.

- Un objet repris conserve le modèle terminé du paquet, avec son placement et ses matériaux tels qu’ils ont été enregistrés.
- Pour modifier son placement, sa transparence, sa surface ou ses paramètres de shader, importez de nouveau le modèle source.
- Une icône personnalisée dont l’image a été déplacée conserve l’icône du paquet jusqu’à ce que vous choisissiez une autre image.

<a id="new_item_studio-4"></a>

### Modèle et emplacement

1. Importez le modèle avec les textures qu'il référence.

- FBX utilise l'exécutable Blender configuré.

1. Inspectez chaque pièce et variante ; les armures nécessitent des poids de skinning compatibles et un modèle ou corps donneur pris en charge.

> [!NOTE]
> Une section ne peut pas dépasser 65 535 sommets.

> [!WARNING]
> Un aperçu fonctionnel ne suffit pas à établir la compatibilité d'exportation.

- Pour un objet 3D riggé, choisissez **Poids au prochain import** avant l’import.
- **Transférer depuis le modèle** remplace ses poids par ceux du modèle ; utilisez-le pour un objet qui n’a pas été pondéré sur le squelette de ce jeu.

> [!NOTE]
> - Si son armature ne correspond pas au squelette du modèle, l’objet est utilisé tel quel ; vérifiez alors son placement.
> - **Conserver les poids importés** garde vos poids, mais uniquement sur le squelette propre au modèle : choisissez **Exporter l'armature en GLB…** dans la ligne Armature, pondérez votre objet sur cette armature dans Blender, et ne déplacez, ne tournez ni ne redimensionnez ses os, et n’appliquez pas une pose comme pose de repos.

Une autre armature est refusée, et le message nomme l’os le plus décalé.

- Les armures et les vêtements sont placés tels qu’exportés, sans rotation ni mise à l’échelle automatiques ; exportez-les donc debout, dans le repère du corps du jeu.
- **Adapter au modèle de référence** met à l’échelle, fait pivoter et déplace l’objet sur le modèle ; le résultat apparaît dans les valeurs de placement, et **Réinitialiser la rotation** annule la rotation.

1. **Déplacer**, **Rotation** et **Échelle** sélectionnent les poignées de l'aperçu.

- Les champs numériques permettent des valeurs exactes ; **Échelle uniforme** garde les proportions lors d'un changement d'axe.

1. Vérifiez le personnage de référence, la taille et l'attache sous plusieurs angles.
1. Choisissez **Appliquer le placement** avant **Construire le plan**, puis à nouveau après toute modification du modèle importé ou de son placement.

- L'apparence appartient à la variante de modèle sélectionnée.

1. Vérifiez séparément ses matériaux, textures, lueur, transparence et icône.

- Les teintures des modèles importés sont désactivées au départ.

> [!NOTE]
> - La transparence progressive et les découpes peintes ont des exigences de shader différentes ; les surfaces transparentes superposées et la transmission non prise en charge peuvent différer dans le jeu.
> - Le jeu n'affiche pas la lueur sur les pièces translucides.

1. Consultez les avertissements de matériaux du plan.

<a id="new_item_studio-5"></a>

### Stats & Tarifs

1. Comparez les valeurs brutes à celles du modèle avant de les modifier.

- Le prix et les données d'amélioration sont distincts de l'apparence.

> [!WARNING]
> Les statistiques avancées, niveaux supplémentaires et bonus sont expérimentaux ; un nombre accepté par l'éditeur ne prouve pas que le jeu l'interprète comme prévu.

- Palier, Niveau requis et Durabilité maximale héritent du modèle tant qu’ils ne sont pas modifiés.
- **Réinitialiser** rétablit l’héritage.

> [!WARNING]
> Ce sont des valeurs brutes du jeu ; les structures indisponibles sont désactivées et les effets en jeu ne sont pas vérifiés.

> [!NOTE]
> Les recettes d’équipement sans remplacement restent compatibles v1 ; les paramètres étendus nécessitent le lecteur v2 correspondant.

- Paramètres de l’objet ajoute les matériaux de réparation, règles d’objet, récompenses d’extraction, actions d’utilisation, délais de recharge, charges et montants sur toute la largeur.

1. Chargez les références d’objets avant de choisir les ressources.

- Les valeurs vides héritent du modèle ; les listes vides effacent leur contenu.

1. Choisissez Objets utilisables dans **Modèle** pour les modèles d’utilisation depuis l’inventaire pris en charge ; ils conservent leur apparence d’origine.

> [!NOTE]
> Les paramètres étendus nécessitent item.properties version 2.

> [!WARNING]
> Les dépendances manquantes et structures inconnues sont refusées ; le comportement en jeu et dans les sauvegardes reste non vérifié.

- Statistiques et compétences passives permet de modifier les compteurs de régénération et les paramètres bruts dépendant du niveau dans les niveaux d’amélioration existants.

1. Chargez les références d’objets, ajoutez ou supprimez des entrées de statistiques et modifiez les compétences passives d’équipement et leurs niveaux.

- Les valeurs vides héritent du modèle ; **Réinitialiser** rétablit l’héritage.
- Les listes de compétences passives peuvent être héritées ou explicitement vidées.

> [!NOTE]
> - Ces paramètres nécessitent item.stats version 1.
> - Les références d’état ou de compétence manquantes sont refusées.

> [!WARNING]
> Les paramètres dépendant du niveau sont des octets bruts, pas des bonus fixes ; leur signification en jeu reste non vérifiée.

- Inventaire et consommables permet de modifier les options de consommation, les ID bruts de types et d’étiquettes, les emplacements de réserve et l’admissibilité des matériaux.
- Cocher Remplacer substitue une liste ; une liste cochée vide l’efface.
- Séparez les entrées par des points-virgules.
- Réserves : emplacement:condition ; groupes : groupe:valeur brute.
- Pile maximale accepte des entiers exacts jusqu’à 18 446 744 073 709 551 615 ; vide hérite.

> [!NOTE]
> - Les grandes piles et les modifications d’inventaire exigent item.inventory version 1.
> - Les références de matériaux ou de réserves absentes sont refusées.

> [!WARNING]
> Les ID, énumérations, paramètres de groupe et effets en jeu ou sur les sauvegardes restent non vérifiés.

- Définition étendue d’objet regroupe texte et connaissances, objets liés et lots, indicateurs, équipement et tranchant, présentation, monde et économie.

1. Chargez les références de définition, sélectionnez un champ et cochez Remplacer le champ sélectionné.

- Modifiez Valeur ; sélectionnez les listes pour ajouter des entrées ou les lignes pour les supprimer.
- Décochez pour hériter ; une liste remplacée vide efface son contenu.

> [!NOTE]
> - Les descriptions secondaires nécessitent un objet source ayant une description secondaire ; les langues sans remplacement utilisent l’anglais ou le texte source.
> - Ces réglages nécessitent item.definition version 1 et préservent les anciens paquets.
> - Les références absentes ou ambiguës sont refusées.

> [!WARNING]
> Les sélecteurs bruts, identifiants monétaires, routage, unités de réapparition et effets en jeu et sur les sauvegardes restent non vérifiés.

- Comportements supplémentaires de l’objet regroupe classification, liens, métadonnées, valeurs de butin, pages et inspections, événements d’inventaire, ancrage, monnaie, icônes et prefabs conditionnels.

1. Chargez les références de comportement, choisissez un champ et cochez Remplacer le champ sélectionné.

- Modifiez Valeur ; ajoutez ou retirez des entrées de liste.
- Activer la section crée les données facultatives ; supprimer leur racine les efface.
- Décochez pour hériter.

> [!NOTE]
> Ces réglages exigent item.behavior version 1.

- Les références imbriquées d’objets et de ressources sont vérifiées.

> [!WARNING]
> La signification des sélecteurs, empreintes, bits de décalage au jet, unités monétaires et effets sur le jeu ou les sauvegardes reste non vérifiée.

- Écrire un paquet pour un objet existant exporte les réglages actuels de combat et d’objet du modèle sélectionné sans créer de plan de nouvel objet.
- L’identité existante est conservée, sans nouvel identifiant d’objet.
- L’apparence, les noms de nouveaux objets et leur placement en boutique utilisent l’exportation normale.

> [!NOTE]
> - Les modifications d’objets existants exigent item.overrides version 1 et des sources correspondantes.
> - Les champs compatibles se combinent ; les remplacements contradictoires et les modifications de données empruntées sont refusés.
> - Sélectionnez des références de traduction existantes ; un nouveau texte traduit exige un nouvel objet.

Les données auxiliaires opaques et les recherches à l’exécution restent des dépendances sources.

<a id="new_item_studio-6"></a>

### Effets et avantages

1. Parcourez les effets, filtrez par catégorie ou comportement temporel et inspectez l'effet sélectionné dans l'aperçu positionné.
1. Vérifiez les calques, émetteurs et points d'attache, puis appliquez les changements en attente avant la planification.

- Les effets visuels et les avantages de jeu sont distincts.

> [!WARNING]
> Gardez la limite de quatre avantages par défaut sauf pour tester délibérément la limite supérieure expérimentale.

> [!NOTE]
> Les particules de type sprite ignorent les références de maillage inutilisées : un fichier de maillage manquant ne les masque donc pas.

- Les particules de maillage conservent leur géométrie.
- Les traînées en ruban et les trajectoires des émetteurs en mouvement ne sont pas entièrement simulées.
- Les particules dépendant d’un émetteur parent restent inactives lorsque son nombre de particules à générer est nul.
- Les particules à durée de vie infinie, comme la flamme de Torch 4, restent dans l’aperçu là où se termine leur durée de vie définie et continuent de jouer leur animation ; la façon dont le jeu les déplace ensuite n’est pas décodée.
- Boucle, activé par défaut, rejoue les effets qui ne se jouent qu’une fois.

<a id="new_item_studio-7"></a>

### Répartition

1. Choisissez comment le joueur obtient l'objet : boutique, recette, récompense ou groupe d'objets pris en charge.
1. Vérifiez quantités, prix, ingrédients et dépendances.

> [!WARNING]
> Les modifications de recettes et de récompenses restent expérimentales.

- Un enregistrement d'objet valide sans méthode de distribution fonctionnelle peut ne jamais devenir accessible en jeu normal.

<a id="new_item_studio-8"></a>

### Sortie

> [!NOTE]
> **Construire le plan** est une opération en lecture seule.

1. Vérifiez les fichiers prévus, les avertissements et les erreurs avant l’export.

> [!WARNING]
> - Dossier du mod · DMM écrit un dossier de mod pour DMM (Definitive Mod Manager), avec un ZIP facultatif.
> - Ajoutez le dossier dans DMM et montez-le là.

- Les exports pour DMM contiennent les fichiers de texture dans l’archive du mod.
- Ils omettent meta/0.pathc, car DMM enregistre les textures lors du montage.

**Envoyer vers DMM** écrit le même mod directement dans le dossier de mods de DMM.

> [!NOTE]
> La première fois, choisissez le dossier de DMM, celui qui contient DMM.exe, si CDMW ne le trouve pas.

Activez ensuite le mod dans DMM et cliquez sur Mount.

1. **Ajouter à un mod existant** étend le paquet sélectionné.
1. Vérifiez les objets et fichiers inclus avant l’export.

- Paquet d’objet · .cdmw écrit un paquet portable qui conserve l’identité de l’objet.

1. Ajoutez-le dans la page Mods de Gestion des mods et choisissez **Envoyer vers DMM** ; DMM le charge dans le jeu.

<a id="new_item_studio-9"></a>

### Dépannage

- La première lecture des archives après une modification par le jeu ou un mod vérifie le catalogue d’archives en cache par rapport aux fichiers d’index du jeu.
- Cela peut prendre jusqu’à une minute sur un disque lent ; les lectures suivantes réutilisent le résultat jusqu’à la prochaine modification des archives.

> [!NOTE]
> Une erreur de structure ItemInfo peut survenir après une mise à jour du jeu qui modifie les données des objets ; les petits correctifs ne nécessitent pas toujours une mise à jour de CDMW.

- Recherchez des mises à jour de CDMW et des mods d’objets.
- Copier le rapport d’erreur inclut la table source et les détails de lecture.
- Une structure inconnue peut aussi indiquer un mod obsolète ou des données endommagées.

> [!NOTE]
> Si un import signale que les positions des articulations au repos ne correspondent pas à l’armature du jeu, l’armature de l’objet n’est pas le squelette du modèle.

1. Choisissez **Transférer depuis le modèle** dans **Poids au prochain import**, ou pondérez l’objet sur l’armature obtenue avec **Exporter l'armature en GLB…** et importez-le à nouveau.

- Les versions antérieures à 0.11.0-alpha.25 ignoraient l’armature ; un objet importé à l’époque peut donc être refusé maintenant.

- Si **Construire le plan** signale des changements non appliqués, revenez à l'étape du modèle ou de l'effet et appliquez-les.
- Pour des textures manquantes, inspectez les dépendances d'importation.
- Pour une sortie indisponible, consultez les exigences du gestionnaire choisi.

> [!NOTE]
> Distinguez modèle original, fichiers de travail, paquet exporté et reçu d'installation afin que la récupération ne dépende pas de l'aperçu.

#### Références

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md)

[↑ Contenu](#contents)

---

<a id="guide-model-library"></a>

## Bibliothèque de modèles

<a id="model_library"></a>

- **Bibliothèque de modèles** sépare la découverte de modèles réutilisables de l'inspection des archives.
- Analysez les emplacements configurés, examinez l'aperçu et les métadonnées disponibles, puis choisissez **Utiliser dans Créer un nouvel objet** Pour intégrer le modèle résolu dans le flux de travail de création guidée.

- **Miroir** et **Local** permettent de passer du catalogue miroir à vos propres dossiers de modèles. **Sources** affiche les paramètres du catalogue ou les dossiers de la vue actuelle, et **Filtres** ajoute des filtres de licence, de créateur, de format et par colonne. Chaque panneau peut être masqué.
- Utilisez les filtres et l'aperçu avant de sélectionner une source ; la bibliothèque ne remplace pas silencieusement une ressource fournie.
- Les modèles nécessitant un téléchargement ou une importation sont résolus avant que Créer un nouvel objet n'ouvre son étape Modèle.
- Le placement, la révision des matériaux, la planification de l'exportation et toute décision modifiant l'archive restent dans Créer un nouvel objet.

#### Références

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/model_library/README.md)

[↑ Contenu](#contents)

---

<a id="guide-item-icons"></a>

## Créateur d'icônes

<a id="icon_creator"></a>

**Créateur d'icônes** transforme une image source en icône d'objet en utilisant une cible d'archive compatible comme format et chemin d'accès.

- Choisissez ou envoyez une image, vérifiez son ajustement et utilisez les dimensions de l'icône cible ainsi que le contrat DDS.
- Générez un paquet de remplacement pour une icône existante ou laissez Créer un nouvel objet utiliser le résultat pour une nouvelle identité d'équipement.
- Éditeur de texture peut envoyer un résultat aplati directement à Créateur d'icônes depuis son **Envoyer vers** menu.

#### Références

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/item_icons/README.md)

[↑ Contenu](#contents)

---

<a id="guide-mesh-editor"></a>

## Éditeur de maillage

<details>
<summary>Index de la documentation</summary>

- [Ouvrir et modifier un maillage](#mesh_editor-1)
- [Pièces](#mesh_editor-2)
- [Importer un modèle de remplacement](#mesh_editor-3)
- [Expériences de matériaux](#mesh_editor-4)
- [Paramètres des sommets](#mesh_editor-5)
- [Profils de tissu créés](#mesh_editor-6)
- [Outils de coiffure (expérimentaux)](#mesh_editor-7)
- [Armature et poids](#mesh_editor-8)
- [Morphologie et ajustement](#mesh_editor-9)
- [Terminer l'édition du maillage](#mesh_editor-10)
- [Brouillons enregistrés et mods créés](#mesh_editor-11)
- [Exporter le fichier de maillage](#mesh_editor-12)
- [Créer un mod](#mesh_editor-13)
- [Raccourcis clavier](#mesh_editor-14)

</details>

<a id="mesh_editor"></a>

**Éditeur de maillage** ouvre les archives prises en charge ou les maillages locaux dans l'éditeur Rust/D3D12 intégré.

> [!NOTE]
> Un assistant manquant ou incompatible bloque l'édition et propose de réessayer.

<a id="mesh_editor-1"></a>

### Ouvrir et modifier un maillage

- choisissez Ouvrir dans l'éditeur de maillage pour un PAC, PAM ou PAMLOD pris en charge. La géométrie importée utilise le mode **Édition libre** disponible.
- Utilisez la sélection, les transformations, les pinceaux, la topologie, le nettoyage, les normales, les UV, les calques et Morph & Refit lorsqu'ils sont disponibles. Chaque commande désactivée explique sa limite.
- **Exact Game Asset** conserve les enregistrements source protégés. Le mode **Édition libre** permet les modifications de géométrie prises en charge pour une nouvelle sortie validée.
- Les Calques géométriques fonctionnent aussi en Exact pour les fichiers PAC : Copier la sélection et Coller un nouveau calque ; à la fin de l'édition, chaque copie est écrite dans la Pièce du jeu dont elle provient, au niveau de détail maximal uniquement. Une copie doit rester dans les limites de cette Pièce ; PAM, PAMLOD et Archive Refit nécessitent **Édition libre** pour toute nouvelle géométrie.
- **Sortie**, à côté de **Terminer l'édition du maillage** et en haut des Outils, indique la voie suivie à la fin de l’édition. Ouvrez-la pour basculer entre Exact et **Édition libre**, choisir un dossier de paquet du mode **Édition libre** ou ouvrir un paquet dans CDMW.
- Les modifications et Annuler/Refaire restent dans une session isolée jusqu'à ce que **Terminer l'édition du maillage** valide et publie le résultat. Exécutez à nouveau la validation avant d'exporter la révision modifiée.

1. Utilisez **Orbit** pour naviguer sans éditer : faites glisser avec le bouton droit pour tourner, avec le bouton central pour déplacer la vue, et utilisez la molette pour zoomer.

- **Fit** cadre tout le maillage ; **Frame Selected** cadre la sélection.
- **Solid (Textured)** nécessite des matériaux résolus.
- **Solid + Wire**, **X-Ray**, **Normals**, **Bounds** et **Os** proposent des vues d’inspection.

- Les modèles très volumineux comportant de nombreux matériaux ne composent leurs matériaux que tant qu’ils tiennent dans la limite de textures de 768 MiB.
- Les autres pièces affichent leurs textures de jeu simples, et la ligne d’état indique combien de pièces utilisent des matériaux simplifiés.

<a id="mesh_editor-2"></a>

### Pièces

1. Ouvrez **Pièces** pour trouver **Couleurs par pièce** et **Couleurs par îlot** au-dessus des deux listes.

- Ces options figurent aussi sous Fenêtre > Affichage et fonctionnent en dehors de Morphologie et ajustement.
- Les pastilles de couleur identifient les pièces et les îlots ; désactivez l’option de couleur active pour revenir à l’affichage normal.

- **Couleurs par îlot** s’applique dans la vue d’édition et préserve la sélection, les ajustements en attente, les textures et les exports.
- La nouvelle géométrie locale reste grise jusqu’à la mise à jour de ses données d’îlots.

- **Ouvrir Pièces au survol** se trouve sous les options de couleur dans **Pièces** et est désactivé par défaut.
- Activez-le pour ouvrir la liste au survol d’une surface visible ; les préférences enregistrées sont conservées.

1. Les listes ouvertes continuent de surligner et de révéler les noms correspondants en gardant l’onglet **Pièces** ou **Îlots de maillage** choisi.

- La sélection et les réglages en attente restent inchangés.

- Survolez un nom d’îlot dans **Îlots de maillage** ou Morphologie et ajustement > Choisir des îlots de maillage pour surligner uniquement cet îlot dans la vue.
- Survolez un îlot visible dans la vue pour surligner et révéler son nom dans les listes ouvertes.

1. Éloignez le pointeur pour effacer le surlignage.

- La sélection et les réglages en attente restent inchangés ; la géométrie masquée reste masquée.

- **Vue** masque la géométrie uniquement dans l’aperçu ; **Mod** ou **Inclure** contrôlent son inclusion dans la sortie.

1. Utilisez **Aperçu de la sortie** pour inspecter le résultat préparé.

- **Îlots de maillage** traite les éléments déconnectés au sein d’une pièce.

> [!NOTE]
> Les correspondances de LOD inférieurs non prises en charge bloquent l’exclusion au lieu de deviner quels triangles supprimer.

<a id="mesh_editor-3"></a>

### Importer un modèle de remplacement

1. Utilisez **Import Replacement...** pour remplacer tout un maillage d’archive ou certaines pièces.

- Associez chaque pièce importée, puis choisissez les matériaux d’origine ou les matériaux et textures importés.

- Les imports conservent leur taille et leur position décodées.
- **Fit** to Original est facultatif ; **Reset** Placement restaure le placement importé.
- **Mod** contrôle les parties exportées, indépendamment de leur visibilité.

> [!WARNING]
> - Les maillages à apparence neutre affichent un avertissement Expérimental ; les imports et l’inclusion dans le mod sont disponibles sans bouton d’activation supplémentaire.
> - La position, l’échelle ou l’animation peuvent être incorrectes en jeu.

Les imports conservent leur placement ; l’exportation inverse la transformation d’affichage neutre à l’aide des poids de skinning transférés.

> [!NOTE]
> Une géométrie invalide ou des dépendances manquantes bloquent toujours la sortie.

- **Aperçu de la sortie** affiche le résultat préparé.
- Terminez, validez, puis utilisez **Créer un mod** pour inclure les fichiers associés requis.
- Les brouillons conservent la géométrie, les parties incluses, les matériaux et le placement.

Le remplacement prend en charge un fichier PAC, PAM ou PAMLOD compatible à la fois.

> [!NOTE]
> Supprimez d’abord les liaisons Morph & Refit actives ; les structures non prises en charge ou les dépendances manquantes bloquent **Apply**.

<a id="mesh_editor-4"></a>

<details>
<summary><strong>Expériences de matériaux</strong></summary>

1. Ouvrez **Pièces** en haut de l’inspecteur et sélectionnez-y des pièces.
1. Choisissez **Retour à l’inspecteur**, puis ouvrez **Lueur**, Translucidité ou **Expériences de shaders** sous leurs propres rubriques de l’inspecteur.

- La page **Pièces** remplace l’inspecteur ; ces rubriques sont donc masquées tant qu’elle est ouverte.
- **Îlots de maillage** est un onglet distinct de la page **Pièces**.
- Les options prises en charge dépendent du shader source capturé et des dépendances des matériaux.

> **ℹ️ Informations**
>
> Le jeu n’affiche pas la lueur sur les pièces translucides.

1. **Appliquer** prépare la modification ; Restaurer et Annuler/Refaire rétablissent les réglages antérieurs.

- Terminez, validez, puis utilisez **Créer un mod** pour inclure les fichiers associés des matériaux.

- Les pièces partageant une enveloppe de matériau nécessitent des réglages identiques.
- Restaurez les substitutions incompatibles avant de choisir une autre expérience.
- Les aperçus approximant les shaders du jeu, la réfraction, l’éclairage et l’animation peuvent différer en jeu.

</details>

<a id="mesh_editor-5"></a>

<details>
<summary><strong>Paramètres des sommets</strong></summary>

1. Ouvrez Données du maillage > **Paramètres des sommets** et sélectionnez des sommets, arêtes, faces ou pièces.
1. Inspectez **Position**, **Coordonnées UV**, **Normales** et **Poids de skinning**, saisissez des modifications prises en charge, puis choisissez **Appliquer** pour valider le lot en une seule étape d’annulation.

- Abandonner efface les saisies en attente.

> **ℹ️ Informations**
>
> - L’édition dépend du format, du LOD, de l’association source et de la prise en charge de la sortie.
> - Les canaux non pris en charge restent en lecture seule ; un lot refusé ne modifie aucun sommet.
> - UV1 et les couleurs de sommets ne sont pas modifiables.
> - L’édition des poids nécessite une structure PAC LOD0 Exacte prise en charge et une palette osseuse résolue ; l’outil distinct Armature et poids reste masqué.

</details>

<a id="mesh_editor-6"></a>

<details>
<summary><strong>Profils de tissu créés</strong></summary>

**Aperçu**

1. Ouvrez Données du maillage > Tissu > Profil de tissu créé et choisissez une variante capturée.

> **ℹ️ Informations**
>
> Utiliser le profil dans l’aperçu charge les valeurs initiales prises en charge ; les curseurs d’aperçu ne modifient pas le mod.

**Modifier**

1. Sous **Modifier le profil pour le mod**, choisissez le groupe d’affectation partagé et le profil source, puis les valeurs brutes à remplacer.

- **Appliquer la modification du profil** et Restaurer l’affectation du profil prennent en charge Annuler/Rétablir.

> **ℹ️ Informations**
>
> Terminer et **Créer un mod** incluent le profil cloné, le catalogue et l’affectation du fichier associé ; une exportation PAC seule ne peut pas contenir ces fichiers associés.

> **ℹ️ Informations**
>
> La variante active du jeu n’est pas déduite.

> **⚠️ Avertissement**
>
> Modifier un profil ne crée ni guides de tissu ni liaisons osseuses, et le mouvement d’aperçu ne prouve pas le comportement en jeu.

</details>

<a id="mesh_editor-7"></a>

<details>
<summary><strong>Outils de coiffure (expérimentaux)</strong></summary>

> **⚠️ Avertissement**
>
> Les outils de coiffure pour Kliff, Damiane et Oongka sont expérimentaux.

**Créer** démarre sur un cuir chevelu de référence vide ; **Modifier** charge une coiffure existante.

> **⚠️ Avertissement**
>
> Les cheveux et les mouvements n'ont pas été testés en jeu et peuvent ne pas fonctionner correctement.

- **Draw** propose **Freehand**, **Straight**, **Arc** et **Circle**.

1. Utilisez **Stroke smoothing**, **Bend**, **Follow scalp** et **Move reach** pour contrôler la forme.

- Ctrl permet de dessiner temporairement à distance du cuir chevelu, tout en gardant les collisions actives.

</details>

<a id="mesh_editor-8"></a>

<details>
<summary><strong>Armature et poids</strong></summary>

> **ℹ️ Informations**
>
> Armature et poids est temporairement masqué dans la barre d'outils.

Son implémentation est conservée.

</details>

<a id="mesh_editor-9"></a>

### Morphologie et ajustement

1. Pour un objet existant, commencez par **Ouvrir dans l'Éditeur de maillage**.
1. Chargez ou attribuez le corps pilote, chargez les vêtements, sélectionnez leurs pièces et liez-les.
1. Inspectez l’ajustement aux poignets, aux aisselles, aux ceintures et aux bordures fines.
1. **Réinitialiser** abandonne l’aperçu ; **Précalculer** le conserve.

- Le réajustement modifie la géométrie, pas le squelette ni l’animation.

- **Précalculer** est la dernière étape de Morphologie et ajustement, pas l’exportation.
- Après **Précalculer**, le panneau indique les étapes suivantes : choisissez **Terminer l'édition du maillage** en haut à droite, puis **Créer un mod** sur la page qui s’ouvre.
- Avec la sortie **Édition libre**, Terminer l'édition du maillage enregistre le paquet.

- **Ajuster tous les vêtements activés** commence les nouvelles configurations avec un ajustement de 100 % et conserve les choix explicites des pièces et îlots de maillage.
- Les couches de tissu restent séparées ; les accessoires solides reconnus et les nœuds attachés gardent leur forme.

1. Utilisez Composant rigide pour les détails durs non reconnus.

> [!NOTE]
> - Les noms des matériaux ne déterminent pas seuls la rigidité.
> - Les surfaces exclues ne modifient pas l’ajustement.

1. **Réinitialiser** abandonne l’aperçu ; **Précalculer** le conserve.

- Pour les vêtements chargés depuis l’archive du jeu, l’ajustement utilise aussi le corps pour lequel ils ont été créés, trouvé grâce à leur squelette.
- Ce corps est amené sur le corps actuel et la différence est appliquée à toutes les couches ensemble, ce qui conserve les drapés amples, l’ordre des couches et les pièces rigides.
- Le panneau indique le corps utilisé.

1. Désactivez « **Utiliser le corps d’origine** » pour ajuster au corps actuel uniquement.

> [!NOTE]
> Tant que le corps d’origine est utilisé, le serrage ne change pas la manière dont le tissu épouse le corps.

- Beaucoup de tenues laissent de la place pour des vêtements portés dessous.
- Rapprocher de la peau referme cette part de l’espace propre à la tenue jusqu’au corps, jusqu’à l’écart choisi, lorsque le corps d’origine est utilisé.
- Les couches au-dessus suivent, et le tissu qui pend bien à l’écart du corps garde son drapé.
- À 0 %, la valeur par défaut, la tenue reste telle qu’elle a été créée.

> [!NOTE]
> Si l’ajustement ne peut pas utiliser le corps d’origine, une ligne sous **Ajuster tous les vêtements activés** en indique la raison ; cet ajustement n’a alors utilisé que le corps actuel.

- Cet ajustement donne aussi au tissu proche de la peau les poids de skinning du corps actuel, pour qu’il bouge avec ce corps plutôt qu’avec celui pour lequel il a été créé.

> [!NOTE]
> - Le tissu conçu pour pendre librement, comme une cape à côté du bras, garde ses propres poids, et chaque pièce rigide ou petite pièce fermée reçoit un seul jeu de poids et ne se plie donc pas.
> - Les pièces dont le fichier du jeu ne peut pas stocker de nouveaux poids conservent les leurs, et l’ajustement indique lesquelles.

1. Désactivez « **Reprendre les poids du corps** » pour conserver les poids de la tenue.

- Avec un ajustement maximal, le tissu à la taille suit les contours du corps et les ceintures souples s’ajustent par-dessus.
- Réglez les dagues et autres pièces dures sur Composant rigide pour qu’elles suivent leur support ajusté sans se plier.

- Les bords repliés conservent leur largeur d’origine lorsque le tissu épouse le corps et les autres couches.
- Les coutures correspondantes entre matériaux restent jointes.
- Vérifiez tous les côtés avant d’utiliser **Précalculer** ; des points fixes incompatibles peuvent empêcher un ajustement sûr.

Le réajustement préserve un ombrage lisse aux raccords de textures et de matériaux sans arrondir les arêtes volontairement vives.

> [!NOTE]
> Il n’ajoute pas de polygones : les contours peu détaillés et les plis d’origine peuvent rester anguleux.

Les formes incompatibles peuvent encore nécessiter des retouches manuelles du maillage.

- Les petits embouts peuvent rester attachés à un accessoire rigide plus grand dans la même pièce si leurs réglages d’îlot correspondent.
- Des réglages, régions du corps ou masques de protection différents maintiennent les îlots indépendants.

- Les ajustements importants et les modifications des curseurs de morphologie peuvent prendre jusqu'à 90 secondes.

1. Vérifiez les poignets, les aisselles, les ceintures et les ornements fins avant le précalcul ; les plis complexes peuvent encore nécessiter un ajustement manuel.

- Annulez un mauvais précalcul ou rechargez les maillages d'origine avant de recommencer.

1. Pour ajuster et retirer des pièces, une séquence fiable est : ajuster, inspecter, **Précalculer**, **Terminer l'édition du maillage**, puis **Démarrer la passe d’édition suivante**.

- Excluez les pièces indésirables lors de cette passe suivante et créez le mod.

> [!NOTE]
> Une topologie non prise en charge le reste après réouverture.

- Le corps et les vêtements conservent chacun leur chemin d’archive d’origine.

<a id="mesh_editor-10"></a>

### Terminer l'édition du maillage

> [!IMPORTANT]
> - Terminer l'édition du maillage accepte une révision validée dans CDMW.
> - Cette action n’écrit pas de dossier de mod et n’installe pas de superposition.
> - Pour un maillage ouvert depuis le Navigateur d'archives, elle enregistre aussi un brouillon que vous pourrez reprendre après avoir redémarré CDMW.
> - **Créer un mod** peut réutiliser cette validation jusqu’à ce qu’une autre modification change la révision.
> - **Édition libre** utilise sa propre procédure d’exportation de paquet.

- **Reprendre l’édition** poursuit la session acceptée en conservant la source originale comme référence.

1. **Démarrer la passe d’édition suivante** reconstruit les données de jeu acceptées comme nouvelle base.

> [!NOTE]
> **Ajouter au Navigateur d'archives** prépare **Résultats modifiés** pour la session actuelle ; ces entrées ne persistent pas après le redémarrage de CDMW.

<a id="mesh_editor-11"></a>

### Brouillons enregistrés et mods créés

- Un maillage ouvert depuis le Navigateur d'archives enregistre un brouillon chaque fois que vous choisissez **Terminer l'édition du maillage**, pour que vous puissiez fermer CDMW et reprendre plus tard.
- Les modifications encore ouvertes dans l'éditeur sont enregistrées quand vous les terminez.
- **Créer un mod** conserve aussi l'état d'édition avec le mod.

- Ouvrez **Brouillons et mods** depuis la liste des outils. **Continuer un travail précédent...**, dans l'Éditeur de maillage ou dans le menu du clic droit d'un maillage dans le Navigateur d'archives, l'ouvre également.
- Chaque ligne indique quand l'élément a été enregistré, son nom, le fichier du jeu, s'il s'agit d'un brouillon ou d'un mod créé, sa passe d'édition et s'il correspond aux fichiers actuels du jeu.
- Sélectionnez une ligne et choisissez **Continuer l'édition**. CDMW sélectionne le fichier du jeu dans le Navigateur d'archives, puis restaure les pièces supprimées, la configuration Morphologie et ajustement et la forme ajustée.
- Choisissez **Nommer le brouillon...** dans l'Éditeur de maillage pour nommer le brouillon ouvert et choisir son projet. Dans **Brouillons et mods**, modifiez un nom, un projet ou vos notes sous Détails, puis choisissez **Enregistrer les modifications**.
- Choisissez **Nouveau projet...** pour regrouper des travaux liés, puis **Déplacer vers un projet...** pour y placer les brouillons et mods sélectionnés. Supprimer un projet conserve ses brouillons et ses mods.
- Choisissez **Dupliquer...** pour copier un brouillon et essayer une variante sans modifier l'original.
- Choisissez **Supprimer...** pour supprimer un brouillon. Pour un mod créé, **Retirer de la liste...** conserve le dossier du mod ; utilisez **Ouvrir le dossier** pour supprimer vous-même ses fichiers.
- Choisissez **Ajouter un dossier de mod...** pour un mod créé avec une version antérieure ou par quelqu'un d'autre. **Continuer l'édition** ouvre son maillage terminé comme une nouvelle passe d'édition, avec les matériaux, le squelette et les textures du jeu.
- Créer un nouvel objet liste chaque paquet d’objet .cdmw qu’il enregistre, avec les paramètres utilisés pour l’enregistrer. Sélectionnez le paquet et choisissez **Continuer l'édition** pour l’ouvrir dans Créer un nouvel objet.
- Choisissez Ajouter un paquet d’objet... pour un .cdmw enregistré par une version antérieure ou par quelqu’un d’autre. **Continuer l'édition** reconstruit alors ses paramètres à partir du paquet. Les paquets créés par d’autres outils, comme les paquets de prefab ou de textures, sont listés mais ne peuvent pas être repris.
- Pour un paquet d’objet, **Retirer de la liste...** conserve le fichier .cdmw et supprime uniquement ses paramètres enregistrés.

- Si vous ouvrez un fichier du jeu qui a déjà des brouillons, CDMW pose d'abord la question, avant tout chargement.

1. Choisissez Reprendre pour le brouillon le plus récent, Recommencer pour modifier le fichier du jeu, ou **Choisir un brouillon...** pour en choisir un autre.

- Vos brouillons sont conservés dans tous les cas.

- Si le jeu a modifié le fichier depuis l'enregistrement du travail, CDMW vous demande confirmation avant de continuer à partir de sa copie enregistrée de l'ancien fichier.
- L'historique Annuler/Refaire n'est pas enregistré.
- Une sauvegarde plus ancienne récupérée peut ne pas inclure la dernière modification.

<a id="mesh_editor-12"></a>

### Exporter le fichier de maillage

1. Ouvrez **Sortie** et choisissez Exporter….
1. Sélectionnez GLB (.glb), FBX (.fbx) ou OBJ (.obj), puis un nom de fichier.

- GLB apparaît en premier pour les modèles avec squelette ; OBJ ne contient ni armature ni poids.

1. L’export enregistre les modifications en cours et leurs fichiers associés CDMW sans terminer l’édition.
1. Conservez ces fichiers ensemble.

- Pour réimporter un fichier modifié avec son fichier associé, choisissez Ouvrir le paquet dans CDMW... et sélectionnez son dossier.
- L’export séparé en .gltf n’est pas disponible.

1. Pour modifier dans un autre logiciel, conservez le GLB, FBX ou OBJ exporté avec ses fichiers associés CDMW.

- Un retour exact exige une identité stable des sommets et articulations ; les modificateurs de topologie peuvent l'invalider.
- Dans Blender, conservez les attributs _CDMW_VERTEX_ID pour GLB ou la couche UV CDMW_VERTEX_ID pour FBX, exportez les maillages et l'armature prévus et incluez toutes les influences des os.

1. Suivez le guide d'échange éditable pour les réglages propres à chaque format.

<a id="mesh_editor-13"></a>

### Créer un mod

- Construire un module écrit des paquets de fichiers libres pour DMM (Definitive Mod Manager).
- Les autres gestionnaires de mods ne sont plus pris en charge depuis la mise à jour du DLC d’octobre 2026.

**Créer un mod** inclut les fichiers associés générés nécessaires.

> [!NOTE]
> L'export d'un maillage seul peut être indisponible si ces fichiers ne peuvent pas l'accompagner.

- Les dossiers et ZIP existants ne sont pas écrasés.
- Si le résultat est incertain, inspectez la sortie finale avant de réessayer vers une nouvelle destination.

- Après un **Ajustement**, Construire un module laisse de côté le corps sur lequel la tenue a été ajustée, y compris lors d'une passe d'édition ultérieure : le mod ne modifie que la tenue et les autres mods de corps continuent de fonctionner.
- Pour livrer aussi les modifications apportées au corps, activez **Inclure le corps** dans la fenêtre Construire un module.

1. Pour vérifier une exportation, rouvrez la sortie réellement terminée avec ses dépendances et comparez une modification connue.

> [!NOTE]
> Ouvrir l'entrée d'archive originale ou reprendre l'éditeur actif ne relit pas les octets exportés.

- L'apparence de l'aperçu et la validation du paquet restent distinctes des essais en jeu.

- **Exporter le fichier de maillage** écrit une ressource reconstruite séparément.
- Les superpositions d’archives sont désactivées, car elles sont incompatibles avec la mise à jour du DLC.
- Groupe d'archives DMM écrit le maillage sous forme de groupe d'archives dans un dossier de paquet que DMM sert par chemin ; rien n'est installé dans le jeu. Les coiffures sont toujours construites ainsi, avec leur choix chez le barbier.

1. Utilisez Textures pour modifier les textures ; Apparence des cheveux dispose aussi d’un transfert dédié à l’édition DDS.
1. Utilisez Créer un nouvel objet pour une nouvelle identité d’équipement et Placement et animations pour placer l’équipement.

Éditeur de maillage suit la langue choisie pour l'interface.

> [!NOTE]
> La disponibilité des outils dépend toujours du format source, du LOD sélectionné et de la méthode de sortie.

<a id="mesh_editor-14"></a>

### Raccourcis clavier

- Cliquez d’abord dans la fenêtre pour que l’éditeur reçoive les touches.
- Les raccourcis attendent pendant la saisie dans un champ de texte, et une touche n’a aucun effet là où son bouton est indisponible.

- Outils : Q Sélectionner, G **Déplacer**, R **Rotation**, S **Échelle**, Shift+G Saisir, Shift+S Lisser, I Gonfler, P Pincer, Shift+W **Plier**.
- Sélection : 1, 2 et 3 choisissent Sommet, Bord et Face. B choisit Rectangulaire et C choisit Pinceau. A sélectionne tout, Alt+A efface la sélection, Ctrl+I l’inverse et L sélectionne les éléments liés. Ctrl avec plus ou moins du pavé numérique agrandit ou réduit la sélection. Shift+Z bascule entre Visible et **Rayons X**.
- Maintenez Shift pendant la sélection pour ajouter ; un Shift-clic bascule un élément. Maintenez Ctrl pour soustraire. Le réglage Opération reste inchangé.
- **Vue** : F ou le point du pavé numérique cadre la sélection et Home ajuste le maillage. Les touches 1, 3 et 7 du pavé numérique affichent l’avant, la droite et le dessus ; ajoutez Ctrl pour l’arrière, la gauche et le dessous.
- Historique : Ctrl+Z annule ; Ctrl+Shift+Z ou Ctrl+Y rétablit. Delete supprime la sélection, ou les cheveux sélectionnés dans les Outils de coiffure.
- Échap annule un geste, puis ferme le panneau flottant au premier plan, puis revient à **Orbite**.

- Pour changer une touche, choisissez Raccourcis clavier... dans Fenêtre ou dans les Outils de coiffure.
- Cliquez sur un raccourci et appuyez sur les nouvelles touches ; Échap annule et Retour arrière le supprime.
- Une touche déjà utilisée passe à la nouvelle commande.
- Tout réinitialiser rétablit les valeurs par défaut.
- Les pages, les autres formes de sélection, les choix d’Opération et les outils de coiffure commencent sans touche.
- Les modifications sont conservées pour les sessions suivantes.

#### Références

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/README.md)
- [SHADER_CONTROLS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/SHADER_CONTROLS.md)

[↑ Contenu](#contents)

---

<a id="guide-placement-and-animations"></a>

## Placement et animations

<a id="placement_studio"></a>

- **Placement et animations** change où le personnage porte une arme et ses animations, puis enregistre le résultat comme mod pour DMM.
- La vue 3D est à gauche ; les onglets à droite sont **Emplacement**, **Animations**, **Modifier l’animation**, **Armure**, **Votre mod**, **Avancé** et **Aide**.

**Déplacer une arme ailleurs sur le corps**

1. Choisissez **Personnage** et **Arme** en haut. L’emplacement correspondant est sélectionné automatiquement.
1. Sur **Emplacement**, choisissez un endroit dans **Porté à**. L’arme s’y déplace une fois rangée et reçoit son propre point d’attache afin que rien d’autre ne bouge avec elle.
1. Définir **Afficher l’objet** à **Ranger**, essayez une armure dans l’onglet **Armure** et appuyez sur **Vérifier les intersections**.
1. Facultatif : dans **Animations**, choisissez **Utiliser les animations d’une autre arme…** pour lui donner un dégainage qui atteint le nouvel endroit. Vous voyez tous les fichiers concernés et pouvez regarder le résultat avant toute modification.

**Affiner la position ou l’angle**

- **Emplacement > Réglage fin** affiche déjà le point d’attache qui maintient l’objet tel qu’il apparaît à l’écran. Utilisez les boutons **Déplacer** et **Étape**, saisissez un **Angle**, ou choisissez **Déplacer**, **Rotation** ou **Inclinaison** et faites glisser dans la vue.
- La note sous le nom du point indique ce qui bouge avec lui. Un point d’attache partagé par plusieurs emplacements ne peut être enregistré après modification, car cela les déplacerait tous ; déplacez l’objet avec **Porté à** à la place.

**Modifier une animation ou en créer une**

1. Lancez l’animation dans **Animations**, ouvrez **Modifier l’animation** et choisissez **Modifier l’animation en cours de lecture**. **Créer une animation à partir de cette pose** crée plutôt une nouvelle animation à partir de la pose affichée.
1. Choisissez un **Os**, ou cliquez sur son articulation dans la vue, déplacez la tête de lecture sur la chronologie en haut de l’onglet, puis **Tourner** ou **Déplacer** l’os. Chaque modification ajoute une image clé à cet os à cet instant, par-dessus l’animation ; entre les images clés, l’os passe progressivement de l’une à la suivante. Faites glisser une image clé sur la chronologie pour la déplacer à un autre instant, ou faites un clic droit dessus pour la supprimer.
1. Pour placer une main ou un pied, utilisez **Atteindre un point avec une main ou un pied**: **Déplacer** la main ou le pied, et le bras ou la jambe se plie pour l’y amener. **Fixer ici** maintient la main ou le pied en place, comme un pied au sol ou une main sur une poignée, jusqu’à ce que vous utilisiez **Relâcher ici**. Si le corps s’éloigne au-delà de la portée du bras ou de la jambe, le membre se tend vers ce point.
1. Modification **Vitesse** ou la portion de l’animation utilisée, lisez-la à l’envers, maintenez la pose finale, modifiez la **Distance parcourue**, **Inverser la gauche et la droite**, ou reprenez une partie du corps, comme les bras, de l’animation sélectionnée dans **Animations**. Le personnage montre chaque modification à mesure que vous la faites.
1. **Enchaîner une autre animation après celle-ci** lit l’animation sélectionnée dans **Animations** juste après. Les deux s’enchaînent pendant le **Fondu**, et le personnage poursuit son mouvement depuis la position finale de la première, dans la même direction.
1. Pour animer dans Blender, choisissez **Exporter pour Blender…**, importez le .glb dans Blender, animez les articulations, exportez en glTF 2.0 avec l’animation, puis choisissez **Importer depuis Blender…**. Les os sont associés par leur nom.
1. Vérifier **Remplace**, qui indique l’animation du jeu à remplacer, puis choisissez **Ajouter à Votre mod**. Le jeu demande toujours ce fichier et reçoit le nouveau mouvement ; les copies pour la distance (LOD) ne sont pas modifiées.

**Enregistrer le mod**

1. Ouvert **Votre mod**. Chaque modification est décrite simplement ; décochez celles à exclure, ou supprimez-les.
1. Donnez un nom au mod et choisissez **Directement dans le dossier des mods de DMM** ou **Un dossier de mon choix**, puis appuyez sur **Enregistrer comme mod**.
1. Dans DMM, cochez le mod et appuyez sur Mount. Le README.txt du mod indique quoi vérifier en jeu.

> [!WARNING]
> **Avancé** contient la liste complète des points d’attache et de leurs effets, la création de points, Os entraînés (expérimental : le jeu ne lit peut-être pas ces fichiers), Comportement de l’armature, le reciblage des diagrammes d’action et les fichiers modifiés exacts.

> [!WARNING]
> - **Expérimental :** les animations modifiées et nouvelles, Atteindre, Fixer, les enchaînements et les ajustements de timing, ainsi que les mods enregistrés depuis **Votre mod** n'ont pas encore été testés en jeu.
> - Vérifiez le résultat en jeu avant de vous y fier.

À chaque ouverture, l’onglet compare ses copies des fichiers au jeu installé et les actualise après une mise à jour.

> [!NOTE]
> - Les modifications antérieures à une mise à jour ne peuvent pas être enregistrées.
> - Les aperçus et vérifications de cet outil ne prouvent pas le comportement en jeu ; testez le mod en jeu.

#### Références

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#placement--animations)

[↑ Contenu](#contents)

---

<a id="guide-textures"></a>

## Textures

<details>
<summary>Index de la documentation</summary>

- [Textures](#workflow_overview)
- [Guides Texture Workflow](#texture_workflow_guides)
- [Textures: Modifier](#texture_editor)
- [Textures : Remplacer](#replace_assistant)
- [Textures: Recolorer](#texture_recolor)
- [Vérifier et exporter](#compare_review)
- [Profils de flux de travail](#workflow_profiles)
- [Règles ordonnées](#workflow_rules)
- [Fichiers correspondants](#workflow_matched_files)
- [Sortie DDS et préparation](#dds_output)
- [Mise à l'échelle et backends](#upscaling_backends)
- [Profils de planificateur](#workflow_planner_profiles)
- [Chemins du planificateur](#workflow_planner_paths)

</details>

<a id="workflow_overview"></a>

### Textures

**Textures** conserve les mêmes documents, calques, historique, sélection et liens vers les DDS originaux dans **Modifier**, Remplacer, Recolorer et Agrandir.

- **Modifier**: ajoutez des images ou ouvrez un projet existant, puis utilisez l’éditeur de calques.
- **Remplacer**: ouvrez un dossier de fichiers PNG/DDS modifiés ailleurs, associez automatiquement les originaux et créez un mod. **Recharger le dossier** actualise le lot ; Supprimer la sélection et Tout effacer le gèrent sans modifier chaque fichier.
- **Recolorer**: ajoutez un dossier de mod ou un ZIP, sélectionnez les textures ou couleurs de matériaux prises en charge et vérifiez un modèle.
- **Agrandir**: analysez le dossier racine DDS d’origine configuré ou utilisez les ressources actuelles, configurez les chemins de sortie, profils, règles et moteur, puis prévisualisez la politique.
- **Vérifier et exporter**: choisissez l’exportation d’images modifiées, les correspondances de remplacement, les paquets de recoloration ou les images agrandies. Les originaux ambigus nécessitent une correspondance explicite.

- Les traitements par lots préparent leurs sorties et les publient uniquement en cas de succès.
- Une annulation ou un échec conserve la sortie précédente.
- Ces exportations ne modifient ni les mods sources ni les archives du jeu.

<a id="texture_workflow_guides"></a>

### Guides Texture Workflow

#### Reconstruire DDS sans mise à l'échelle

1. Définir **Racine DDS d'origine**, **Racine PNG**, et **Racine de sortie**. L’assistant DDS natif fourni est sélectionné automatiquement.
1. Définissez le backend sur **Désactivé**.
1. Placez les fichiers PNG modifiés sous **Racine PNG** en utilisant des chemins relatifs correspondants.
1. Utilisez **Numériser**, puis **Politique d'aperçu**, puis **Commencer**.

#### Test de mise à l'échelle NCNN direct

1. Configurez l'exécutable NCNN et le dossier modèle.
1. Commencez avec la couleur/l'interface utilisateur/le contenu émissif uniquement, ou attribuez des règles de chemin exact pour les fichiers que vous souhaitez tester.
1. Utilisez une valeur de tuile modeste si la VRAM est limitée. Si le backend échoue, réduisez la taille des vignettes avant de changer de modèle.
1. Examinez dans Comparer, puis développez le filtre.

#### Utilisez des profils pour un dossier mixte

1. Créez ou dupliquez des profils de flux de travail pour les couleurs visibles, conservez uniquement les cartes techniques et tout besoin spécial de sortie DDS.
1. Ajoutez des règles globales générales pour les familles de suffixes courantes vers le haut.
1. Utilisez **Fichiers correspondants** pour créer des règles de chemin exact pour les exceptions vers le bas.
1. Ouvert **Politique d'aperçu** et confirmez la colonne d'action finale avant d'exécuter.

<a id="texture_editor"></a>

### Textures: Modifier

**Textures > Modifier** propose des calques, masques, sélections, verrous de canaux, pinceaux, clonage/correction, maculage, netteté et adoucissement.

- Le passage à Recolorer ou Agrandir conserve les sessions, l’historique, les DDS d’origine et les associations aux cibles.

1. Utilisez **Vérifier et exporter** pour produire des DDS, PNG, projets ou paquets de remplacement.

- Les transferts vers le Créateur d’icônes restent disponibles.
- Les contraintes des cartes techniques s’appliquent toujours.

<a id="replace_assistant"></a>

### Textures : Remplacer

1. Ouvert **Textures > Remplacer**.

- **Ouvrir le dossier** remplace le travail de textures partagé par les fichiers PNG/DDS d’un dossier et de ses sous-dossiers.
- **Recharger le dossier** relit ce dossier après des modifications externes ; **Ajouter des fichiers** ajoute des fichiers.
- Les chargements de dossiers annulés, échoués ou vides conservent le lot actuel.

1. Sélectionnez des lignes pour **Supprimer la sélection**, ou utilisez **Tout effacer**.

- Les cases à cocher déterminent les éléments exportés.
- Une seule confirmation est demandée avant de fermer les documents de l’éditeur ; les fichiers source et les paquets précédents sont conservés.

1. Sous **Originaux pour la correspondance automatique**, choisissez **Archives du jeu** pour rechercher dans l’archive chargée, ou **Dossier DDS local** et **Choisir un dossier...** pour rechercher dans un dossier et ses sous-dossiers.

- Cliquez sur **Correspondance automatique** à nouveau après l’ajout d’originaux.
- La **Fichier sélectionné** ligne propose **Choisir un DDS local...** et **Choisir un DDS d’archive...** pour attribuer un original à un remplacement.

Résolvez les originaux manquants ou ambigus, choisissez un profil de paquet, puis créez un paquet de remplacement non compressé.

> [!NOTE]
> Les fichiers importés ne s’ouvrent pas dans l’éditeur.

**Ouvrir dans l’éditeur** ouvre volontairement une texture ; ses modifications actuelles restent disponibles pour la création de paquets.

<a id="texture_recolor"></a>

### Textures: Recolorer

- **Textures > Recolorer** accepte un dossier de mod non empaqueté ou un ZIP.
- Ses cibles apparaissent dans la liste de ressources commune.

1. Choisissez un modèle et des cibles, prévisualisez le traitement des couleurs sur le canevas commun et ouvrez les textures modifiables dans **Modifier** si nécessaire.

- Les modifications actuelles du document alimentent les aperçus et exportations de recoloration.
- Les cibles de couleur de matériau conservent l’identité de leur fichier annexe.

1. Utilisez **Vérifier et exporter > Paquet de recoloration** pour choisir les profils de gestionnaire et la sortie.

- Les sources restent inchangées ; les tâches infructueuses conservent la sortie précédente.

<a id="compare_review"></a>

### Vérifier et exporter

**Vérifier et exporter** utilise les ressources sélectionnées et l’état actuel du document.

- **Texture modifiée**: exportez en DDS ou PNG, ou enregistrez le projet avec ses calques.
- **Correspondances de remplacement**: ouvre l’onglet Remplacer pour importer des dossiers, associer les originaux et créer des paquets. Choisissez explicitement les correspondances ambiguës.
- **Paquet de recoloration**: choisissez un profil de gestionnaire et un emplacement de sortie pour le modèle de recoloration actuel.
- **Paquet agrandi**: vérifiez la progression du lot et les paramètres de sortie.

- Le canevas commun propose des vues d’origine et partagées.

1. Les résultats d’exportation restent disponibles lors des changements de mode ; les lots échoués ou annulés conservent la sortie utilisable précédente.

<a id="workflow_profiles"></a>

### Profils de flux de travail

<details>
<summary>Profils de flux de travail</summary>

- **Profils de flux de travail** sont des ensembles de remplacement nommés réutilisables.
- Ils sont attribués par des règles ordonnées et remplacent uniquement les champs que vous remplissez.
- Les champs vides héritent des paramètres de flux de travail globaux actuels.

#### Champs de profil sélectionnés

- **Nom**: nom d'affichage utilisé dans le tableau des règles et table des fichiers correspondants.
- **Action**: forcer un mode d'action pour les fichiers correspondants. `Hériter le planificateur` permet au planificateur de décider ; `Amélioration puis reconstruction`, `Reconstruire à partir de PNG`, `Conserver l'original`, et `Sauter` forcez ce résultat.
- **Format DDS / Taille DDS / Mipmaps**: remplacements de sortie DDS facultatifs appliqués une fois le fichier mis en correspondance.
- **Modèle NCNN direct / Échelle / Mosaïque / Args supplémentaires / Post-correction**: remplacements facultatifs de NCNN direct par fichier. Ceux-ci n'ont d'importance que lorsque le backend sélectionné est direct. **Real-ESRGAN NCNN**.

#### Profils du démarreur

- **Couleur de démarrage/Albédo**: ligne de base de mise à l'échelle par lots pour les textures de style de couleur visibles.
- **Carte de normales initiale**: conserver la première ligne de base pour les cartes de normales.
- **Hauteur/déplacement du démarreur**: conserver la première ligne de base pour les cartes de hauteur/déplacement scalaires.
- **Spéculaire du démarreur**: conserver la première ligne de base pour les masques scalaires de type spéculaire.

- Les entrées sont censées être des valeurs par défaut saines, et non des « meilleures » réponses universelles.
- Si une famille de fichiers doit vraiment être reconstruite ou directement NCNN, dupliquez le démarreur et créez une variante plus agressive.

</details>

<a id="workflow_rules"></a>

### Règles ordonnées

<details>
<summary>Règles ordonnées</summary>

- **Règles ordonnées** sont évalués de haut en bas avec **la dernière correspondance prévaut**.
- Les règles de chemin exact et les règles glob partagent une même liste.

#### Champs de règle sélectionnés

- **Activé**: les règles désactivées restent dans la liste mais sont ignorées.
- **Correspondance**: `Motif glob` correspond aux modèles de nom de base ou de chemin relatif ; `Chemin exact` cible un chemin relatif exact.
- **Modèle**: le chemin global ou relatif exact à correspondre.
- **Profil de flux de travail**: attribue l'un des profils de flux de travail réutilisables ci-dessus.
- **Sémantique**: remplacement sémantique manuel facultatif comme `normal:normal` ou `height:displacement`.
- **Profil de planificateur**: remplacement facultatif du profil de traitement qui modifie les hypothèses du planificateur telles que la compression préférée, l'espace colorimétrique et le comportement de préservation. Voir [Profils de planificateur](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#workflow_planner_profiles).
- **Espace colorimétrique**: remplacement facultatif de l'espace colorimétrique au niveau des règles.
- **Politique alpha**: remplacement facultatif de la gestion alpha au niveau des règles.
- **Chemin du planificateur**: remplacement de chemin facultatif qui indique au planificateur quel itinéraire intermédiaire privilégier. Voir [Chemins du planificateur](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#workflow_planner_paths).

#### Notes de rédaction

- Placez les règles de famille générales en haut et les correctifs ponctuels de chemin exact vers le bas.
- Utilisez l’ [Fichiers correspondants](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#workflow_matched_files) table lorsque vous souhaitez transformer rapidement les lignes sélectionnées en règles d'affectation de chemin exact.
- Si vous n'êtes pas sûr, inspectez le résultat dans **Politique d'aperçu** avant d'exécuter **Commencer**.

</details>

<a id="workflow_matched_files"></a>

### Fichiers correspondants

<details>
<summary>Fichiers correspondants</summary>

**Fichiers correspondants** est un tableau dynamique pour l'ensemble de correspondances du workflow actuel : fichiers DDS sous **Racine DDS d'origine** qui correspondent également au filtre de dossier/fichier actuel.

#### Colonnes

- **Chemin**: chemin relatif à l'intérieur de la racine DDS d'origine actuelle.
- **Sémantique**: type/sous-type sémantique actuel déduit ou remplacé.
- **Règle**: la dernière règle ordonnée correspondante.
- **Flux de travail**: le profil de flux de travail attribué, le cas échéant.
- **Sortie DDS**: résumé de remplacement de sortie DDS effectif.
- **NCNN**: résumé NCNN direct effectif pour ce fichier.
- **Action**: action finale planifiée après la combinaison du planificateur, de la règle, du profil, du backend et de la logique de sécurité.

- **Attribuer un profil** crée de nouvelles règles de chemin exact pour la sélection rangées.
- Étant donné que les règles ordonnées sont gagnantes en dernier match, ces règles d'affectation uniques sont ajoutées à la fin de la liste de règles actuelle.

</details>

<a id="dds_output"></a>

### Sortie DDS et préparation

<details>
<summary>Sortie DDS et préparation</summary>

> **ℹ️ Informations**
>
> **Sortie DDS** définit les valeurs par défaut de reconstruction globale pour les fichiers qui ne reçoivent pas de profil de flux de travail remplacer.

- **Formater**: faites correspondre le DDS d'origine ou forcez un format DDS natif pris en charge.
- **Taille**: reconstruction à la taille PNG, à la taille DDS d'origine ou à une taille personnalisée.
- **Mipmaps**: conservez le nombre d'origine, générez une chaîne complète, utilisez un seul mip ou forcez un décompte personnalisé.
- **Staging DDS**: lorsqu'elle est activée avec un backend de mise à l'échelle, l'application convertit d'abord les fichiers DDS correspondants en une racine PNG intermédiaire avant l'exécution du backend.

- Les profils de workflow peuvent les remplacer par fichier.
- C'est pourquoi la sortie DDS doit être considérée comme la couche globale par défaut, pas toujours comme le résultat final.

</details>

<a id="upscaling_backends"></a>

### Mise à l'échelle et backends

<details>
<summary>Mise à l&#x27;échelle et backends</summary>

L'application prend en charge trois modes de haut niveau dans **Mise à l'échelle**.

- **Désactivé**: pas de backend haut de gamme. Le workflow peut toujours reconstruire le DDS à partir des entrées PNG existantes.
- **Real-ESRGAN NCNN**: backend direct dans l'application avec modèle global, échelle, vignette, arguments supplémentaires, comportement de nouvelle tentative/de repli et correction de post facultative.
- **chaiNNer**: backend basé sur une chaîne externe. La chaîne reste la source de vérité sur ce qui se passe réellement.

#### Remarques importantes

- Les remplacements NCNN directs par fichier ne s'appliquent que lorsque le backend sélectionné est direct **Real-ESRGAN NCNN**.
- Les règles de texture automatiques et le comportement du planificateur sont toujours importants même lorsqu'un backend haut de gamme est activé.
- **Résumé de l’exécution** est la vue de contrôle en amont en lecture seule pour les sources actuelles, le backend, les préréglages de texture et le comportement d'exportation.
- **Politique d'aperçu** est la vue en plan par fichier pour l'ensemble de correspondances de flux de travail actuel.

</details>

<a id="workflow_planner_profiles"></a>

### Profils de planificateur

<details>
<summary>Profils de planificateur</summary>

- **Profil de planificateur** est un profil de traitement de bas niveau utilisé par le planificateur.
- Il influence le format de texture préféré, l'espace colorimétrique, la politique alpha, l'indice MIP, les types de chemin autorisés et le comportement de préservation d'abord.

- `color_default`: textures de couleurs visibles. Préfère la gestion des couleurs compatible sRGB et le traitement MIP de style de couleur.
- `color_cutout_alpha`: textures visibles avec découpe alpha où la couverture alpha doit être préservée plus soigneusement.
- `ui_alpha`: textures visibles de style interface utilisateur avec alpha.
- `normal_bc5`: cartes de normales. Linéaire, orienté BC5, priorité à la préservation.
- `scalar_bc4`: données scalaires/masques génériques monocanal. Linéaire, orienté BC4, préserver d'abord.
- `scalar_high_precision_bc4`: cartes techniques scalaires éligibles qui peuvent utiliser le chemin technique de haute précision au lieu du chemin PNG visible générique.
- `packed_mask_preserve_layout`: masques de canaux compressés et cartes de réponse. Préservez d'abord pour éviter la dérive des canaux.
- `premultiplied_alpha_review_required`: contenu alpha prémultiplié qui doit être révisé manuellement.
- `float_or_vector_preserve_only`: données flottantes, vectorielles ou autres données techniques sensibles à la précision qui doivent rester uniquement conservées.

En pratique, utilisez des profils de workflow pour le comportement par lots face à l'utilisateur et utilisez les profils de planificateur uniquement lorsque vous avez spécifiquement besoin de modifier les hypothèses techniques du planificateur pour un fichier ou une famille de fichiers correspondant.

</details>

<a id="workflow_planner_paths"></a>

### Chemins du planificateur

<details>
<summary>Chemins du planificateur</summary>

**Chemin du planificateur** choisit l'itinéraire intermédiaire que le planificateur doit préférer pour un fichier correspondant.

- `visible_color_png_path`: Chemin PNG de couleur visible : images intermédiaires génériques sur 8 bits pour les textures de couleur.
- `technical_preserve_path`: Chemin technique de préservation : conserve le DDS original, car le flux actuel n'est pas jugé fiable pour cette texture.
- `technical_high_precision_path`: Chemin technique haute précision : utilise des PNG intermédiaires à grande profondeur pour les textures techniques scalaires admissibles, plutôt que le chemin générique de couleur visible.

#### Comportement du back-end

- **Backend désactivé**: le chemin en couleur visible est reconstruit à partir des entrées PNG actuelles. Le chemin de haute précision peut être reconstruit à partir de données PNG valides à haute résolution, le cas échéant.
- **NCNN direct ESRGAN réel**: le chemin des couleurs visibles est pris en charge. Le chemin technique de haute précision n'est pas pris en charge dans la tranche actuelle, donc préserver le comportement gagne lorsque ce chemin est choisi.
- **chaiNNer**: seul le chemin de couleur visible est approuvé dans la tranche actuelle. Les chemins de préservation technique/haute précision restent prioritaires.

1. Utilisez les remplacements de chemin du planificateur avec précaution.

- Forcer les textures techniques `visible_color_png_path` est intentionnellement traité comme un choix à plus haut risque.

</details>

#### Références

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/texture_workflow/README.md)
- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/replace_assistant/README.md)

[↑ Contenu](#contents)

---

<a id="guide-mod-management"></a>

## Gestion des mods

<details>
<summary>Index de la documentation</summary>

- [Gestion des mods](#mod_management)
- [Retrofit/Repackage](#mod_package_retrofit)
- [Création de paquets de mods et sortie](#mod_packaging)

</details>

<a id="mod_management"></a>

### Gestion des mods

- DMM (Definitive Mod Manager) charge les objets de CDMW dans le jeu.
- Gestion des mods tient une liste de paquets d’objets .cdmw et les envoie à DMM en un seul mod.

1. Dans Mods, choisissez Ajouter des paquets d’objets et sélectionnez les fichiers .cdmw.
1. Sélectionnez les paquets à envoyer, ou n’en sélectionnez aucun pour tous les envoyer, puis choisissez **Envoyer vers DMM**. La première fois, choisissez le dossier de DMM, celui qui contient DMM.exe, si CDMW ne le trouve pas.
1. Dans DMM, activez le mod nommé CDMW items, cliquez sur Mount et lancez le jeu depuis DMM.

- Les paquets enregistrés avant l’introduction de l’extension .cdmw se terminent par .cditem.
- Ils se chargent toujours et ne nécessitent aucune conversion.

- Un nouvel envoi remplace CDMW items.

1. Gardez tous vos objets CDMW dans ce seul mod : un mod DMM contient des tables complètes d’objets et de boutiques, deux mods de ce type remplacent donc les objets l’un de l’autre.

- Chaque objet garde son ID d’un envoi à l’autre, afin que les sauvegardes retrouvent leurs objets ; CDMW enregistre les ID dans le dossier .cdmw du dossier du jeu.

Après une mise à jour du jeu, envoyez à nouveau les objets.

> [!NOTE]
> Un paquet refusé pour une dépendance de jeu incompatible doit d’abord être mis à jour dans Créer un nouvel objet.

Un mod DMM qui remplace les tables d’objets ou de boutiques peut masquer les objets de CDMW.

<a id="mod_package_retrofit"></a>

### Retrofit/Repackage

- La conversion de mods entre gestionnaires de mods n’est plus proposée.
- Depuis la mise à jour du DLC d’octobre 2026, CDMW écrit les mods uniquement pour DMM (Definitive Mod Manager), et les nouveaux objets aussi sous forme de paquets .cdmw.

<a id="mod_packaging"></a>

### Création de paquets de mods et sortie

- Construire un module écrit des paquets de fichiers libres pour DMM (Definitive Mod Manager).
- Les autres gestionnaires de mods ne sont plus pris en charge depuis la mise à jour du DLC d’octobre 2026.

L'application conserve la sortie normale du flux de travail et la création de paquets de mods afin que vous puissiez examiner les résultats avant de les placer dans un gestionnaire de mods.

- **Racine de sortie** est le dossier de résultats DDS normal pour Texture Workflow.
- **Exportation prête pour un mod** écrit une arborescence libre préfixée par un paquet avec `manifest.json` et les métadonnées facultatives du gestionnaire lorsque ce mode d'exportation est activé.
- **Gestionnaires de mods cibles**: les paquets sont écrits pour DMM. Les paquets de maillages, de textures et de nouveaux objets ont des structures et des limites de compatibilité différentes. Conservez la structure des dossiers et les descripteurs générés ; ne transposez pas les règles de métadonnées d'un autre flux de travail.
- **Remplaceur de texture** est généralement le chemin le plus propre pour une sortie de texture unique prête pour un mod, car elle démarre à partir du fichier modifié et correspond à celle-ci. original.
- **Navigateur d'archives** les workflows de correctifs sont des opérations explicites et confirmées avec prise en charge de sauvegarde/restauration lorsqu'elles sont implémentées. Ils ne font pas partie de la navigation ordinaire.

Pratique recommandée : créez dans un dossier de révision, inspectez dans Comparez ou dans une visionneuse externe, puis copiez ou pointez votre gestionnaire de mods vers le dossier final prêt pour un mod.

#### Références

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md#output-review-and-mod-management)

[↑ Contenu](#contents)

---

<a id="guide-independent-item-packages"></a>

## Objets indépendants

1. Le nom et la description visibles définissent ce que voit le joueur.

- Les identifiants techniques automatiques évitent les collisions connues ; Manuel est une option avancée.
- Renommer le dossier du mod change les métadonnées du paquet, pas l'identité de l'objet.
- Mettre à jour un paquet indépendant existant exige de conserver explicitement l'identité du paquet choisi.

1. **Ajouter à un mod existant** étend le paquet sélectionné.
1. Vérifiez les objets et fichiers inclus avant l’export.

- Paquet d’objet · .cdmw écrit un paquet portable qui conserve l’identité de l’objet.

1. Ajoutez-le dans la page Mods de Gestion des mods et choisissez **Envoyer vers DMM** ; DMM le charge dans le jeu.

#### Références

- [INDEPENDENT_ITEMS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/INDEPENDENT_ITEMS.md)
- [VIRTUAL_LOADER.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/VIRTUAL_LOADER.md)
- [INDEPENDENT_TEXTURES.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/INDEPENDENT_TEXTURES.md)

[↑ Contenu](#contents)

---

<a id="guide-translations-and-text-search"></a>

## Traductions / Recherche de texte

<details>
<summary>Index de la documentation</summary>

- [Traductions](#translation_studio)
- [Recherche de texte](#text_search)

</details>

<a id="translation_studio"></a>

### Traductions

- **Traductions** espace de travail du texte du jeu pour la recherche.
- `.paloc` Tableaux.
- Il conserve une langue de travail et une langue de référence optionnelle affichées, tandis que les modifications restent séparées jusqu'à l'exportation.

1. Ouvrez des fichiers .paloc existants sans installer le jeu, ou utilisez le dossier du jeu configuré pour charger les tables de langue actuelles.

- L’exportation conserve le chemin d'archive d'origine de chaque table et préserve le paquet existant en cas d'échec.

- Choisissez une langue et une référence facultative, chargez-les, puis recherchez des touches et du texte ou filtrez par groupe.
- Double-cliquez sur la colonne Texte pour la modifier. Surlignage, infobulles du texte original, **Rétablir la ligne**, **Edité uniquement**, et **Tout réinitialiser** afin de garder l’ensemble de modifications explicite.
- La traduction IA optionnelle (apportez votre propre clé) est disponible dans ses paramètres ; l’édition manuelle ordinaire ne la requiert pas.
- L'exportation enregistre la langue modifiée comme un mod pour le gestionnaire de fichiers compatible sélectionné. La table d'archive fournie n'est pas modifiée par une édition normale.

<a id="text_search"></a>

### Recherche de texte

**Recherche de texte** est destiné à la recherche d'archives ou de fichiers libres dans des ressources de type texte telles que `.xml`, `.json`, `.cfg`, `.lua`et formats similaires.

- Recherchez avec un aperçu et un contexte de correspondance de couleur syntaxique.
- Travailler sur des données d'archives ou des dossiers libres.
- Dans Filtre de chemin, un texte simple correspond n'importe où dans le chemin. Avec \* ou ? comme jokers, \*.xml correspond aux noms de fichier et object/\* correspond à ce dossier à n'importe quelle profondeur.
- Lorsque Expression régulière est activé, ^ et $ marquent le début et la fin de chaque ligne.
- Exporter les résultats correspondants tout en préservant la structure des dossiers.

#### Références

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/text_search/README.md)

[↑ Contenu](#contents)

---

<a id="guide-formats-and-research"></a>

## Explorateur de formats / Recherche

<details>
<summary>Index de la documentation</summary>

- [Explorateur de formats](#format_explorer)
- [Recherche](#research)

</details>

<a id="format_explorer"></a>

### Explorateur de formats

**Explorateur de formats** indique le format du jeu, les limites de lecture et d'écriture de la version actuelle et l'outil Workbench propriétaire du chemin d'édition pris en charge.

- Recherchez ou filtrez par extension et zone, ou affichez uniquement les formats actuellement modifiables.
- Sélectionnez une ligne pour consulter ses preuves et limitations restantes au lieu de considérer une couleur d'état comme une preuve.
- Les liens d'outils pointent directement vers l'espace de travail propriétaire. Les données proviennent du même manifeste de capacités que le rapport de décodage du projet ; les deux surfaces partagent donc une source unique de vérité.

<a id="research"></a>

### Recherche

Recherche de ressources étudie les textures de la vue actuelle du Navigateur d'archives : comment elles se regroupent en ensembles, le type de chaque texture, ce qui y fait référence et comment vos textures reconstruites se comparent aux originaux.

> [!NOTE]
> Elle lit seulement les archives et ne modifie aucun fichier du jeu.

1. Chargez les archives dans le Navigateur d'archives et filtrez-le sur les fichiers que vous voulez étudier.
1. Ouvrez Recherche de ressources dans Utilitaires et cliquez sur **Actualiser la recherche**. Ensembles de textures, Examen de la classification, Carte thermique et Analyse de texture affichent cet instantané jusqu’à la prochaine actualisation ; Références effectue ses recherches dans l’archive actuelle, et Contraintes d’interface dispose de sa propre analyse.
1. Choisissez une page dans la rangée d’onglets. Sur la plupart des pages, le panneau Fichiers d’archive à droite liste les mêmes fichiers ; sélectionnez-en un pour l’afficher en aperçu. Examen de la classification et Analyse de texture y affichent plutôt leurs propres détails.

| Page | Ce qu’elle affiche | Que faire |
| --- | --- | --- |
| Ensembles de textures | Textures liées regroupées en ensembles, et le type attribué à chaque texture. | Sélectionnez un ensemble et cliquez sur **Extraire l'ensemble sélectionné** pour extraire ensemble ses textures et ses fichiers sidecar. |
| Examen de la classification | Textures qui n’ont pas pu être classées avec certitude, avec un aperçu et les raisons de chaque suggestion. | Choisissez une étiquette. Sous Enregistrer pour, choisissez ce fichier, les fichiers inconnus de cette famille ou les fichiers inconnus des familles sélectionnées. Retirer de supprime à nouveau les étiquettes enregistrées. |
| Références | Matériaux, sidecars et fichiers XML qui pointent vers une texture, ou textures qu’utilise un matériau. | Cliquez sur **Trouver les références** dans Fichiers d’archive ou double-cliquez sur un fichier. Vous pouvez aussi saisir un chemin d’archive et cliquer sur Résoudre. |
| Contraintes d’interface | Textures d’interface dont la taille à l’écran est fixée par une zone GetRect dans le XML d’interface du jeu. | Cliquez sur **Analyser les références Rect de l'interface utilisateur**. Agrandir seulement une telle texture ne la rend pas plus grande en jeu. |
| Carte thermique | Où se concentrent les textures, classées par zone système, dossier et paquet. | Survolez une ligne pour voir des exemples de chemins. |
| Analyse de texture | Chaînes de mips, cartes normales et budget mémoire de vos textures reconstruites comparées aux originaux. | Dans Textures, définissez les deux dossiers DDS, celui des originaux et celui de vos textures reconstruites, puis actualisez. Sélectionnez une ligne pour les détails, ou exportez le rapport en CSV ou JSON. |
| Remarques | Vos propres notes et balises sur des fichiers d’archive, des résultats de Recherche de texte ou des fichiers comparés. | Choisissez une cible, rédigez la note et cliquez sur **Enregistrer la note**. Les notes sont stockées à côté de l’EXE. |

- Les étiquettes enregistrées restent sur ce PC.
- Les analyses suivantes et les politiques de textures utilisées lors de la génération les réutilisent.

> [!WARNING]
> - Les types de textures et les références proviennent des noms de fichiers, des chemins et des fichiers sidecar.
> - Considérez-les comme des indices à vérifier, pas comme la preuve de l’usage d’une texture par le jeu.

#### Références

- [crimson-desert-research.md](https://github.com/Ratty123/CDMW-Full/blob/main/docs/crimson-desert-research.md)
- [archive_content_capabilities.v1.json](https://github.com/Ratty123/CDMW-Full/blob/main/schemas/archive_content_capabilities.v1.json)

[↑ Contenu](#contents)

---

<a id="guide-settings-and-profiles"></a>

## Profil et paramètres

<details>
<summary>Index de la documentation</summary>

- [Profil et paramètres](#profile_settings)
- [Fenêtre et disposition](#window_layout)
- [Paramètres, fichiers et dépendances](#settings_files)

</details>

<a id="profile_settings"></a>

### Profil et paramètres

- **Profil > Exporter le profil** écrit à la fois la configuration du flux de travail et un instantané complet des paramètres.
- Les profils actuels incluent les chemins, les règles/profils de flux de travail, les métadonnées du paquet de mod, les contrôles actuels du navigateur d'archives, l'apparence, la langue, la restauration au démarrage, les performances, les préférences de cache/indexation des archives, les contrôles graphiques d'aperçu 3D, les options de remplacement de texture, les préférences de pinceau/outil de l'éditeur de texture, les invites de sécurité et la géométrie de la fenêtre enregistrée.

- Un profil d'application est un instantané à l'échelle de l'application, et non un profil distinct par onglet. Il inclut les préférences par outil et la disposition des fenêtres détachées à l'intérieur de ce fichier de profil.
- **Importer un profil** restaure d'abord la configuration du flux de travail, puis recharge les paramètres de l'application enregistrés. dans les contrôles en direct des paramètres, du remplacement de texture et de l'éditeur de texture.
- L'importation rejette un fichier qui ne contient ni champs de configuration ni instantané des paramètres, plutôt que de l'accepter et de réinitialiser discrètement votre configuration aux valeurs par défaut. Un profil dont l'instantané des paramètres est vide laisse les paramètres stockés seuls au lieu de les effacer.
- Les profils n'enregistrent pas les archives ouvertes, les documents actifs ou les sessions de projet par onglet.
- **Exporter les diagnostics** inclut la même charge utile de profil plus les journaux, les résumés de cache, l'analyse de chaîne, le contexte de crash lorsque disponible, un résumé du problème prêt à coller, un fichier README, une licence et des avis de tiers. Les rapports restent locaux jusqu'à ce que vous les exportiez et les partagiez.

Les paramètres comportent cinq pages dans la liste de gauche : **Configuration**, **Général**, **Chemins**, **Performances**, et **Apparence**.

- **Paramètres / Configuration** regroupe l’initialisation de l’espace de travail, la détection des outils externes et l’état des assistants de création de ressources.
- **Paramètres / Général** regroupe le chargement automatique des archives, la préférence de cache, la restauration du dernier onglet, les confirmations de nettoyage, le contexte de diagnostic, la journalisation détaillée du Navigateur d’archives et l’importation ou l’exportation directe des profils. Les filtres d’archives sont neutres au démarrage.
- **Paramètres / Chemins** regroupe les dossiers racines des flux de travail, les emplacements d’archives, les dossiers racines du jeu ou des paquets et les dossiers d’extraction.
- **Paramètres / Performances** contrôle les préréglages de charge de travail, le traitement par lots de listes d'archives/l'utilisation de l'aide native, l'indexation facultative des fichiers associés au DDS, les caches d'aperçu et la mise en cache du paquet d'aperçu.
- **Paramètres / Apparence** contrôle la disposition, le thème partagé, la mémorisation de la taille des panneaux, les 14 langues intégrées de l’application ainsi que les fichiers de langue personnalisés importés, les polices, la densité, les couleurs du journal et de l’aperçu, et les réglages graphiques 3D par défaut. **Paramètres d’aperçu...** ouvre la fenêtre complète existante des paramètres d’aperçu et réutilise les mêmes commandes actives et valeurs enregistrées.

- L'exportation de langue écrit un fichier JSON avec des clés anglaises et des valeurs traduites.

1. Conservez les clés inchangées, modifiez uniquement les valeurs, puis importez le fichier depuis **Paramètres**/Apparence.

<a id="window_layout"></a>

### Fenêtre et disposition

1. Choisissez Compact ou Classique dans **Paramètres** > Apparence > Disposition, puis redémarrez.

Compact est le choix par défaut ; votre disposition enregistrée est conservée.

Dans la disposition « Compacte », choisissez Discord au-dessus de « Aide » dans la barre latérale pour ouvrir l’invitation à la communauté dans votre navigateur par défaut.

<a id="settings_files"></a>

### Paramètres, fichiers et dépendances

L'application stocke ses paramètres locaux et son cache d'archives à côté du extraction d'un exécutable ou d'une source locale.

- L’exécutable portable pour Windows s’appelle CDMW.exe.
- Consultez sa version dans À propos ou dans les propriétés du fichier sous Windows ; le fichier de configuration conserve le nom CrimsonDesertModWorkbench.cfg.

- **Fichier de configuration**: `CrimsonDesertModWorkbench.cfg`
- **Cache d'archives**: `workspace/cache`
- **README**: `README.md`
- **Licence**: `LICENSE`
- **Avis de tiers**: `THIRD_PARTY_NOTICES.md`

#### Exigences externes

- **cd-texture-dx.exe** est fourni et requis pour l'aperçu DDS, la conversion DDS en PNG, la comparaison. aperçu et reconstruction DDS.
- **Real-ESRGAN NCNN** et **chaiNNer** sont des backends facultatifs.

#### Références

- [Projet Microsoft DirectXTex](https://github.com/microsoft/DirectXTex)
- [page de téléchargement de chaiNNer](https://chainner.app/download/)
- [Réel-ESRGAN NCNN Vulkan](https://github.com/xinntao/Real-ESRGAN-ncnn-vulkan)
- [Déballeur du désert cramoisi](https://www.nexusmods.com/crimsondesert/mods/62)

[↑ Contenu](#contents)

---

<a id="guide-troubleshooting-and-reporting"></a>

## Dépannage et limites

<a id="troubleshooting"></a>

- **Aide DDS native manquante**: l'aperçu DDS et l'arrêt de la reconstruction avec un explicite erreur du backend natif. Vérifiez que `cd-texture-dx.exe` a été intégré à côté de l'application.
- **Modèles NCNN manquants**: NCNN direct nécessite un exécutable valide et une correspondance `.param` / `.bin` modèles.
- **Aucune sortie PNG correspondante**: si le backend sélectionné ne produit aucune sortie PNG utilisable, la reconstruction DDS n'a rien à convertir.
- **Chemins de chaîne incorrects**: les chemins de chaîne codés en dur peuvent obliger la chaîne à lire ou à écrire dans le mauvais répertoire.
- **Dérive de luminosité ou de détail**: comparez soigneusement les sorties, testez un autre modèle ou modifiez la post-correction directe-NCNN.
- **Limites d'aperçu d'archive**: les mises en page DDS inhabituelles et les analyses d'archives très volumineuses restent des cas de meilleure qualité.
- **Textures techniques**: la gestion de la préservation en premier est toujours la valeur par défaut la plus sûre pour les normales, les masques, les canaux compressés, les vecteurs et autres cartes sensibles à la précision.

<a id="dds-raw-preview"></a>

### Octets bruts au lieu de l’aperçu DDS

`Showing raw stored bytes because the decoded preview path failed.`

- Cet avertissement peut apparaître pour les entrées DDS du Navigateur d’archives lorsque le décodage normal de l’aperçu échoue.
- CDMW affiche alors les octets stockés dans l’archive à la place de l’image décodée.
- Il s’agit d’un avertissement signalant un affichage de secours, et non d’un code d’erreur numéroté.
- Il ne prouve pas à lui seul que le DDS est endommagé.

1. Ouvrez Détails pour l’entrée sélectionnée.
1. Copiez la ligne d’erreur complète, y compris le texte après les deux-points. `Decoded preview failed: ...`
1. Indiquez dans votre rapport le chemin complet de l’entrée d’archive, le paquet, la version de CDMW et l’action ayant déclenché l’avertissement.

L’erreur sous-jacente peut concerner la décompression de l’archive, la reconstruction d’un DDS partiel ou l’utilitaire DDS natif.

> [!NOTE]
> Appuyez-vous sur cette erreur pour choisir l’étape suivante ; cet avertissement d’affichage de secours ne fournit pas de solution universelle.

`Readable strings from the first 128.0 KB of binary data:`

Ce sont des fragments imprimables trouvés dans les données binaires, pas l’erreur de décodage.

> [!NOTE]
> Les chaînes illisibles ne permettent pas d’identifier la cause.

`String scan truncated to keep the preview responsive.`

La recherche s’arrête après les 128 premiers KB pour que l’aperçu reste réactif.

> [!NOTE]
> Cela ne signifie pas que le fichier DDS lui-même est tronqué.

Recherchez les erreurs et avertissements nommés dans la [Bibliothèque des codes d'erreur](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#error_code_library).

### Signaler un problème

- **Report a Problem** se trouve sous Soutenez-moi dans la barre latérale et également dans Aide.
- Indiquez la version installée, l'action exacte, les étapes de reproduction, le résultat attendu et réel ainsi que la configuration pertinente du jeu ou du gestionnaire.
- Préparez et vérifiez le brouillon de diagnostic et les captures avant l'envoi.
- Les rapports vont dans une boîte privée distincte ; gardez leurs liens de preuves privés.

#### Références

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#privacy-and-support)
- [SECURITY.md](https://github.com/Ratty123/CDMW-Full/blob/main/SECURITY.md)

[↑ Contenu](#contents)

---

<a id="guide-error-code-library"></a>

## Bibliothèque des codes d'erreur

<details>
<summary>Index de la documentation</summary>

- [Bibliothèque des codes d'erreur](#error_code_library)
- [Messages d'erreur des archives](#error_messages_archive)
- [Messages d'erreur des formats de fichiers](#error_messages_formats)
- [Messages d'erreur du maillage et de l'édition](#error_messages_mesh)
- [Messages d'erreur des matériaux](#error_messages_materials)
- [Messages d'erreur des textures](#error_messages_textures)
- [Messages d'erreur de création d'objets](#error_messages_items)
- [Messages d'erreur du placement et de l'animation](#error_messages_placement)
- [Messages d'erreur des paquets et de la récupération](#error_messages_packages)
- [Messages d'erreur des objets indépendants et du chargeur](#error_messages_independent)
- [Messages d'erreur de traduction et de fournisseurs](#error_messages_translations)
- [Messages d'erreur des réglages et du démarrage](#error_messages_settings)
- [Messages d'erreur de capture et de recherche](#error_messages_capture)
- [Autres messages d'erreur de l'application](#error_messages_other)
- [Erreurs Windows et des outils externes](#external_errors)

</details>

<a id="error_code_library"></a>

### Bibliothèque des codes d'erreur

L'index complet des messages est conservé avec ce Wiki dans les fichiers ci-dessous, car GitHub limite la quantité de texte affichable sur une page. Ces fichiers contiennent chaque message indexé, sa source et son groupe de résolution. Le fichier JSON est destiné aux outils de recherche et aux assistants IA.

[Index complet des messages (JSON)](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/index.json#sha256=6474a0898aa3994ef88489bc956c53f9b60a848a2ac301827cc54438a0c8bfe2)

Recherchez le code exact du message, du journal en direct ou du rapport de diagnostic. La casse est significative. Un même code peut avoir des détails différents ; conservez le message complet et l'action déclenchante.

Cette bibliothèque couvre les erreurs nommées, résultats de validation et familles de diagnostics CDMW du code source documenté. Certains codes enregistrés sont réservés et peuvent ne pas apparaître à chaque version. Elle n'attribue pas de sens CDMW aux erreurs Windows arbitraires, codes de sortie de processus ou erreurs d'un autre gestionnaire.

Les diagnostics sont cités à l'identique pour faciliter la recherche, y compris les messages anglais. Les accolades désignent des valeurs renseignées à l'exécution ou une famille de codes. Les conseils qui les accompagnent sont traduits. Les liens source indiquent le composant responsable du contrôle ; la version installée peut différer du code actuellement en ligne.

Lisez la gravité dans le rapport réel : error, fatal et blocker arrêtent généralement l'opération ; warning demande une vérification ; info et les captures réussies ne sont pas des échecs. Un résultat obsolète est normalement écarté pour protéger les travaux récents. Un contrôle réussi ne prouve ni l'apparence, ni le comportement en jeu, ni la compatibilité des sauvegardes.

Avant de réessayer une écriture, examinez la destination et le rapport de récupération. Conservez l'entrée d'origine et les sauvegardes. Ne contournez pas un refus de sécurité, ne supprimez pas les fichiers de récupération et ne réinstallez pas les mods en boucle pour effacer un code. Si la cause reste inconnue, utilisez Signaler un problème avec le code, le détail complet, la version de CDMW, le gestionnaire choisi et les étapes de reproduction.

L'index comprend les erreurs sans code, les refus de validation, les avertissements et les diagnostics natifs ou d'utilitaires. Recherchez une partie distinctive du message ainsi que son code. Les accolades et les paramètres avec pourcentage représentent des valeurs d'exécution, comme un chemin, un nombre ou une erreur en amont ; ce n'est pas du texte à saisir.

Chaque groupe présente les causes possibles et les étapes de résolution, puis les messages et leurs fichiers sources responsables. Une cause est une piste, pas un diagnostic prouvé par le seul libellé. Suivez toute instruction plus précise de l'erreur réelle. Un même message peut provenir de plusieurs outils.

L'audit des sources couvre le Python de l'application, les outils de fonction et les utilitaires Rust, C++ et .NET du projet. Tests unitaires, bancs de développement, fichiers générés et bibliothèques tierces intégrées sont exclus. Une entrée peut appartenir à un utilitaire facultatif ou à un chemin protégé que votre version installée n'utilise pas.

Certains échecs ne contiennent qu'une exception, un message système, une réponse de fournisseur ou une sortie de sous-processus fournie à l'exécution. Leurs textes possibles ne forment pas une liste CDMW finie. Le guide des erreurs externes explique comment identifier leur origine et conserver les détails nécessaires au diagnostic.

- [Messages d'erreur des archives](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#error_messages_archive)
- [Messages d'erreur des formats de fichiers](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#error_messages_formats)
- [Messages d'erreur du maillage et de l'édition](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#error_messages_mesh)
- [Messages d'erreur des matériaux](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#error_messages_materials)
- [Messages d'erreur des textures](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#error_messages_textures)
- [Messages d'erreur de création d'objets](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#error_messages_items)
- [Messages d'erreur du placement et de l'animation](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#error_messages_placement)
- [Messages d'erreur des paquets et de la récupération](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#error_messages_packages)
- [Messages d'erreur des objets indépendants et du chargeur](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#error_messages_independent)
- [Messages d'erreur de traduction et de fournisseurs](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#error_messages_translations)
- [Messages d'erreur des réglages et du démarrage](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#error_messages_settings)
- [Messages d'erreur de capture et de recherche](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#error_messages_capture)
- [Autres messages d'erreur de l'application](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#error_messages_other)
- [Erreurs Windows et des outils externes](https://github.com/Ratty123/CDMW-Full/wiki/Fran%C3%A7ais#external_errors)

<a id="errors-native_tools"></a>

<details>
<summary><strong>Identifiants des utilitaires natifs et des outils de fonction</strong></summary>

Ces identifiants proviennent des utilitaires natifs, des tâches de texture et de la validation des outils. Un nom d'énumération ou un statut natif numérique identifie le composant qui signale l'erreur ; ce n'est pas un numéro d'erreur Windows. Consultez le message associé et la section correspondante pour les causes et solutions. En cas de rapport absent ou de publication échouée, vérifiez la sortie de l'utilitaire et la destination finale avant de réessayer.

**`ArchiveError::Cancelled`**

- [Opérations annulées](#errors-recovery-cancelled)
- `operation cancelled`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::CountOverflow`**

- [Limites des ressources et des formats](#errors-recovery-limits)
- `archive table count is not representable`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::DecodedSize`**

- [Données de fichier invalides ou incomplètes](#errors-recovery-format)
- `decoded entry size mismatch: expected {expected}, actual {actual}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::EmptyPath`**

- [Aucun élément à traiter](#errors-recovery-empty)
- `virtual path is empty for entry {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::EntryTooLarge`**

- [Limites des ressources et des formats](#errors-recovery-limits)
- `archive entry exceeds configured limit ({actual} > {limit} bytes)`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::IndexTooLarge`**

- [Limites des ressources et des formats](#errors-recovery-limits)
- `archive index exceeds configured limit ({actual} > {limit} bytes)`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::InvalidArchiveRoot`**

- [Valeurs ou sélections invalides](#errors-recovery-input)
- `invalid archive root: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::InvalidPathOffset`**

- [Valeurs ou sélections invalides](#errors-recovery-input)
- `invalid virtual path record at offset {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::InvalidPayloadIndex`**

- [Données de fichier invalides ou incomplètes](#errors-recovery-format)
- `payload index {payload_index} is outside the PAZ table`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::Io`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)
- `I/O error: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::Lz4`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)
- `LZ4 block failed: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::PartialDds`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)
- `Partial DDS reconstruction failed: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::PathCycle`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)
- `virtual path parent cycle at offset {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::PathLimit`**

- [Limites des ressources et des formats](#errors-recovery-limits)
- `virtual path exceeds configured depth or byte limit`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::PayloadRange`**

- [Données de fichier invalides ou incomplètes](#errors-recovery-format)
- `payload range is outside {path}: offset={offset}, size={size}, file={file_size}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::SourceChanged`**

- [État modifié ou périmé](#errors-recovery-stale)
- `source file changed during read: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::SparseDds`**

- [Données de fichier invalides ou incomplètes](#errors-recovery-format)
- `Sparse DDS reconstruction failed: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::TooManyEntries`**

- [Limites des ressources et des formats](#errors-recovery-limits)
- `archive contains {actual} entries, exceeding configured limit {limit}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::Truncated`**

- [Données de fichier invalides ou incomplètes](#errors-recovery-format)
- `archive index is truncated while reading {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::UnsupportedCompression`**

- [Opérations non prises en charge](#errors-recovery-unsupported)
- `unsupported archive compression type {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::UnsupportedEncryption`**

- [Opérations non prises en charge](#errors-recovery-unsupported)
- `unsupported archive encryption type {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`CDMW_ARCHIVE_BUFFER_TOO_SMALL`**

- [Limites des ressources et des formats](#errors-recovery-limits)
- `CDMW_ARCHIVE_BUFFER_TOO_SMALL = 5`

**Source**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_ARCHIVE_FORMAT_ERROR`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)
- `CDMW_ARCHIVE_FORMAT_ERROR = 3`

**Source**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_ARCHIVE_INVALID_ARGUMENT`**

- [Valeurs ou sélections invalides](#errors-recovery-input)
- `CDMW_ARCHIVE_INVALID_ARGUMENT = 1`

**Source**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_ARCHIVE_IO_ERROR`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)
- `CDMW_ARCHIVE_IO_ERROR = 2`

**Source**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_ARCHIVE_UNSUPPORTED`**

- [Opérations non prises en charge](#errors-recovery-unsupported)
- `CDMW_ARCHIVE_UNSUPPORTED = 4`

**Source**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_FULL_ARCHIVE_BUFFER_TOO_SMALL`**

- [Limites des ressources et des formats](#errors-recovery-limits)
- `CDMW_FULL_ARCHIVE_BUFFER_TOO_SMALL = 5`

**Source**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_FULL_ARCHIVE_FORMAT_ERROR`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)
- `CDMW_FULL_ARCHIVE_FORMAT_ERROR = 3`

**Source**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_FULL_ARCHIVE_INVALID_ARGUMENT`**

- [Valeurs ou sélections invalides](#errors-recovery-input)
- `CDMW_FULL_ARCHIVE_INVALID_ARGUMENT = 1`

**Source**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_FULL_ARCHIVE_IO_ERROR`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)
- `CDMW_FULL_ARCHIVE_IO_ERROR = 2`

**Source**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_FULL_ARCHIVE_UNSUPPORTED`**

- [Opérations non prises en charge](#errors-recovery-unsupported)
- `CDMW_FULL_ARCHIVE_UNSUPPORTED = 4`

**Source**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_MESH_AUTHORITY_REJECTED`**

- [Valeurs ou sélections invalides](#errors-recovery-input)
- `CDMW_MESH_AUTHORITY_REJECTED = 2`

**Source**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_BUFFER_TOO_SMALL`**

- [Limites des ressources et des formats](#errors-recovery-limits)
- `CDMW_MESH_INTERACTION_BUFFER_TOO_SMALL = 9`

**Source**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_BUSY`**

- [Fichiers en cours d'utilisation](#errors-recovery-locked)
- `CDMW_MESH_INTERACTION_BUSY = 7`

**Source**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_INTERNAL_ERROR`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)
- `CDMW_MESH_INTERACTION_INTERNAL_ERROR = 11`

**Source**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_INVALID_ARGUMENT`**

- [Valeurs ou sélections invalides](#errors-recovery-input)
- `CDMW_MESH_INTERACTION_INVALID_ARGUMENT = 1`

**Source**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_INVALID_SIZE`**

- [Valeurs ou sélections invalides](#errors-recovery-input)
- `CDMW_MESH_INTERACTION_INVALID_SIZE = 2`

**Source**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_INVALID_STATE`**

- [Valeurs ou sélections invalides](#errors-recovery-input)
- `CDMW_MESH_INTERACTION_INVALID_STATE = 8`

**Source**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_REJECTED`**

- [Valeurs ou sélections invalides](#errors-recovery-input)
- `CDMW_MESH_INTERACTION_REJECTED = 10`

**Source**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_REVISION_MISMATCH`**

- [État modifié ou périmé](#errors-recovery-stale)
- `CDMW_MESH_INTERACTION_REVISION_MISMATCH = 6`

**Source**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_SESSION_EXISTS`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)
- `CDMW_MESH_INTERACTION_SESSION_EXISTS = 5`

**Source**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_SESSION_NOT_FOUND`**

- [Fichiers ou ressources manquants](#errors-recovery-missing)
- `CDMW_MESH_INTERACTION_SESSION_NOT_FOUND = 4`

**Source**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_UNSUPPORTED_VERSION`**

- [Réglages, schémas et versions](#errors-recovery-configuration)
- `CDMW_MESH_INTERACTION_UNSUPPORTED_VERSION = 3`

**Source**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`EmbeddedWindowError::InvalidParentHandle`**

- [Valeurs ou sélections invalides](#errors-recovery-input)
- `embedded parent HWND is invalid`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_win32_embed/src/lib.rs)

**`EmbeddedWindowError::UnexpectedWindowHandle`**

- [Valeurs ou sélections invalides](#errors-recovery-input)
- `the created window is not a Win32 window`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_win32_embed/src/lib.rs)

**`EmbeddedWindowError::UnsupportedPlatform`**

- [Opérations non prises en charge](#errors-recovery-unsupported)
- `embedded child windows are supported on Windows only`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_win32_embed/src/lib.rs)

**`EmbeddedWindowError::WindowHandleUnavailable`**

- [Fichiers ou ressources manquants](#errors-recovery-missing)
- `the created window has no native HWND`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_win32_embed/src/lib.rs)

**`EvidenceError::DestinationExists`**

- [Sortie existante ou conflictuelle](#errors-recovery-conflict)
- `destination already exists; refusing non-atomic replacement: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_evidence/src/lib.rs)

**`EvidenceError::InvalidDestination`**

- [Aucun élément à traiter](#errors-recovery-empty)
- `destination has no usable file name: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_evidence/src/lib.rs)

**`EvidenceError::Io`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)
- `I/O error: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_evidence/src/lib.rs)

**`EvidenceError::Json`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)
- `JSON error: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_evidence/src/lib.rs)

**`FormatError::EmptyGeometry`**

- [Aucun élément à traiter](#errors-recovery-empty)
- `no validated renderable geometry was found`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::InvalidHeader`**

- [Données de fichier invalides ou incomplètes](#errors-recovery-format)
- `mesh header is invalid`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::InvalidIndex`**

- [Limites des ressources et des formats](#errors-recovery-limits)
- `mesh contains an out-of-range triangle index`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::InvalidMagic`**

- [Opérations non prises en charge](#errors-recovery-unsupported)
- `mesh container magic is unsupported`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::InvalidSkeleton`**

- [Valeurs ou sélections invalides](#errors-recovery-input)
- `PAB skeleton hierarchy is invalid: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::NonFiniteGeometry`**

- [Données de fichier invalides ou incomplètes](#errors-recovery-format)
- `mesh contains non-finite decoded geometry`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::ParDecompression`**

- [Données de fichier invalides ou incomplètes](#errors-recovery-format)
- `compressed PAR section failed to decompress: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::ResourceLimit`**

- [Limites des ressources et des formats](#errors-recovery-limits)
- `mesh table exceeds configured resource limits`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::Truncated`**

- [Limites des ressources et des formats](#errors-recovery-limits)
- `{0} input is too small or truncated`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::UnsupportedExtension`**

- [Opérations non prises en charge](#errors-recovery-unsupported)
- `unsupported mesh extension`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::UnsupportedLayout`**

- [Opérations non prises en charge](#errors-recovery-unsupported)
- `unsupported or ambiguous mesh layout: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`HairError::Cancelled`**

- [Opérations annulées](#errors-recovery-cancelled)
- `Hair preparation cancelled`

**Source**: [`hair.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/hair.rs)

**`HairError::Invalid`**

- [Valeurs ou sélections invalides](#errors-recovery-input)
- `Invalid hair authoring state: {0}`

**Source**: [`hair.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/hair.rs)

**`InteractionError::Busy`**

- [Fichiers en cours d'utilisation](#errors-recovery-locked)
- `another modal operator already owns pointer input`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::InvalidShape`**

- [Valeurs ou sélections invalides](#errors-recovery-input)
- `selection shape contains invalid coordinates`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::InvalidTransition`**

- [Valeurs ou sélections invalides](#errors-recovery-input)
- `operator transition is invalid`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::Mesh`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)
- `mesh operation failed: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::ShapeLimit`**

- [Limites des ressources et des formats](#errors-recovery-limits)
- `selection shape exceeds the retained-point limit`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::StaleSnapshot`**

- [État modifié ou périmé](#errors-recovery-stale)
- `interaction snapshot is stale`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`LoaderError::Busy`**

- [Fichiers en cours d'utilisation](#errors-recovery-locked)
- `the bounded loader queue is busy`

**Source**: [`loader.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/loader.rs)

**`LoaderError::Disconnected`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)
- `the loader worker is no longer available`

**Source**: [`loader.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/loader.rs)

**`MaterialSidecarError::InvalidEncoding`**

- [Données de fichier invalides ou incomplètes](#errors-recovery-format)
- `material sidecar is not valid UTF-8`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`MaterialSidecarError::ResourceLimit`**

- [Limites des ressources et des formats](#errors-recovery-limits)
- `material sidecar exceeds the {MATERIAL_SIDECAR_MAX_BYTES}-byte resource limit`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`MeshError::EmptyOperation`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)
- `operation has no eligible elements`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::InvalidSource`**

- [Valeurs ou sélections invalides](#errors-recovery-input)
- `source document contains an invalid vertex or face`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::Invariant`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)
- `topology invariant failed: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::MissingLod`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)
- `source document has no editable LOD`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::ResourceLimit`**

- [Limites des ressources et des formats](#errors-recovery-limits)
- `resource limit exceeded`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::StaleHandle`**

- [État modifié ou périmé](#errors-recovery-stale)
- `stale or missing element handle`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`OracleError::Cancelled`**

- [Opérations annulées](#errors-recovery-cancelled)
- `export cancelled`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::CountOverflow`**

- [Limites des ressources et des formats](#errors-recovery-limits)
- `resource count is not representable`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::DestinationExists`**

- [Sortie existante ou conflictuelle](#errors-recovery-conflict)
- `output already exists: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::Evidence`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)
- `evidence error: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::Io`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)
- `I/O error: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::Json`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)
- `JSON error: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`RenderError::Device`**

- [Échecs graphiques et de rendu](#errors-recovery-gpu)
- `wgpu device request failed: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::GpuFault`**

- [Échecs graphiques et de rendu](#errors-recovery-gpu)
- `GPU rendering stopped: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::InvalidOverlay`**

- [Valeurs ou sélections invalides](#errors-recovery-input)
- `overlay line geometry is invalid: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::InvalidSnapshot`**

- [Valeurs ou sélections invalides](#errors-recovery-input)
- `draw snapshot material ownership is invalid: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::NoAdapter`**

- [Échecs graphiques et de rendu](#errors-recovery-gpu)
- `no Direct3D 12 adapter is available`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::ResourceLimit`**

- [Échecs graphiques et de rendu](#errors-recovery-gpu)
- `draw snapshot exceeds GPU index limits`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::Surface`**

- [Échecs graphiques et de rendu](#errors-recovery-gpu)
- `window surface creation failed: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::SurfaceFormat`**

- [Aucun élément à traiter](#errors-recovery-empty)
- `window surface has no supported format`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::SurfaceFrame`**

- [Échecs graphiques et de rendu](#errors-recovery-gpu)
- `surface frame failed: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::Texture`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)
- `DDS texture upload failed: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`ReplayError::Interaction`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)
- `interaction failed: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_replay/src/lib.rs)

**`ReplayError::InvalidOrdinal`**

- [Fichiers ou ressources manquants](#errors-recovery-missing)
- `replay references an element ordinal that does not exist`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_replay/src/lib.rs)

**`ReplayError::Mesh`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)
- `mesh operation failed: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_replay/src/lib.rs)

**`SessionError::InvalidManifest`**

- [Valeurs ou sélections invalides](#errors-recovery-input)
- `CDMW session manifest is invalid: {0}`

**Source**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`SessionError::InvalidPayload`**

- [Données de fichier invalides ou incomplètes](#errors-recovery-format)
- `CDMW session payload is invalid: {0}`

**Source**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`SessionError::Io`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)
- `CDMW session IO failed: {0}`

**Source**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`SessionError::Json`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)
- `CDMW session JSON failed: {0}`

**Source**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`SessionError::Protocol`**

- [Réglages, schémas et versions](#errors-recovery-configuration)
- `CDMW session protocol failed: {0}`

**Source**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`TextureError::InvalidDimensions`**

- [Valeurs ou sélections invalides](#errors-recovery-input)
- `DDS dimensions or mip count are invalid`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::InvalidHeader`**

- [Données de fichier invalides ou incomplètes](#errors-recovery-format)
- `DDS magic or header size is invalid`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::InvalidPixelPayload`**

- [Données de fichier invalides ou incomplètes](#errors-recovery-format)
- `RGBA8 pixel payload length does not match the requested DDS dimensions`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::ResourceLimit`**

- [Limites des ressources et des formats](#errors-recovery-limits)
- `DDS payload exceeds the {DDS_MAX_PAYLOAD_BYTES}-byte resource limit`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::Truncated`**

- [Fichiers ou ressources manquants](#errors-recovery-missing)
- `DDS header is missing or truncated`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::TruncatedPayload`**

- [Données de fichier invalides ou incomplètes](#errors-recovery-format)
- `DDS mip payload is truncated`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::UnsupportedDecode`**

- [Opérations non prises en charge](#errors-recovery-unsupported)
- `DDS format is not supported for CPU material composition`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::UnsupportedUpload`**

- [Échecs graphiques et de rendu](#errors-recovery-gpu)
- `DDS format or resource kind is not supported for direct 2D GPU upload`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`accepted`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`access_denied`**

- [Accès refusé](#errors-recovery-permission)

**Source**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`animation_family_mismatch`**

- [Échecs de sortie et de publication](#errors-recovery-write)
- `{operation.operation_id} would write {command.game_path}, which is in the {family} family — not one of this equipment unit's target families ({', '.join(scope.allowed_animation_families)})`
- `{path} belongs to the {family} family, which is not one of the selected equipment unit's target families ({', '.join(sorted(allowed_families))})`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`animation_out_of_scope`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)
- `{operation.operation_id} would replace {command.game_path}, which its own animation target allowlist does not name`
- `{path} would be replaced but is not in the operation's animation target allowlist`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`atomic_publication_failed`**

- [Échecs de sortie et de publication](#errors-recovery-write)

**Source**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`case_left_behind`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)
- `{link.part_name} ({link.role}) stays on its old socket while {unit.primary_part} moves; the two may separate or snap`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`case_not_handled`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)
- `{unit.primary_part} moves but its {link.role} {link.part_name} was not, and no exception was confirmed`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`descriptor_file_out_of_scope`**

- [Échecs de sortie et de publication](#errors-recovery-write)
- `{path} changed but is not a descriptor file the selected operation may write`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`descriptor_out_of_scope`**

- [Valeurs ou sélections invalides](#errors-recovery-input)
- `{operation.operation_id} changed {command.target}, which its own allowlist does not name ({', '.join(scope.allowed_descriptor_parts) or 'nothing'})`
- `{part} changed but is not part of the selected operation (allowed: {', '.join(sorted(allowed_parts)) or 'none'})`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`destination_unrecorded`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)
- `This placement operation did not record its destination socket, so the orientation zone check could not run`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`donor_risk`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`foreign_command`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)
- `{operation.operation_id} carries commands from {', '.join(sorted(stray))}`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`invalid_decode_request`**

- [Opérations non prises en charge](#errors-recovery-unsupported)
- `unsupported output pixel type: {output_pixel_type}`

**Source**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`invalid_encode_request`**

- [Valeurs ou sélections invalides](#errors-recovery-input)

**Source**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`invalid_path`**

- [Valeurs ou sélections invalides](#errors-recovery-input)

**Source**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`invalid_png_input`**

- [Valeurs ou sélections invalides](#errors-recovery-input)

**Source**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`invalid_report_json`**

- [Valeurs ou sélections invalides](#errors-recovery-input)

**Source**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`io_error`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)

**Source**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`large_replacement`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)
- `{len(changed.animation_paths)} animation files would be replaced`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`locked`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)

**Source**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`missing`**

- [Fichiers ou ressources manquants](#errors-recovery-missing)

**Source**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`missing_input`**

- [Fichiers ou ressources manquants](#errors-recovery-missing)
- `PNG input does not exist: {request.input_path}`

**Source**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`missing_job_results`**

- [Fichiers ou ressources manquants](#errors-recovery-missing)
- `native report omitted {len(missing_jobs)} requested job(s)`

**Source**: [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`missing_report`**

- [Fichiers ou ressources manquants](#errors-recovery-missing)

**Source**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`missing_report_items`**

- [Fichiers ou ressources manquants](#errors-recovery-missing)

**Source**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`model_mismatch`**

- [Valeurs ou sélections invalides](#errors-recovery-input)
- `The selected operations belong to different characters: {', '.join(sorted(models))}`
- `{operation.operation_id} is scoped to {operation.scope.model} but its equipment unit belongs to {unit.model}`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`native_decode_failed`**

- [Données de fichier invalides ou incomplètes](#errors-recovery-format)
- `native texture decode item failed`

**Source**: [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`native_helper_missing`**

- [Utilitaires manquants ou incompatibles](#errors-recovery-helper)

**Source**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`native_item_failed`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)

**Source**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`nonzero_returncode`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)

**Source**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`operation_conflict`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`orientation_unreviewed`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)
- `The aim for {', '.join(sorted(borrowed_aims))} was borrowed or authored by hand and has not been marked reviewed`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`orientation_zone_mismatch`**

- [Valeurs ou sélections invalides](#errors-recovery-input)
- `{command.target} hangs on {destination} ({want_zone}) but is aimed by {child}, which belongs to the {have_zone}`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`overwrite_rejected`**

- [Sortie existante ou conflictuelle](#errors-recovery-conflict)
- `output exists and overwrite=false: {request.output_path}`

**Source**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`path_too_long`**

- [Limites des ressources et des formats](#errors-recovery-limits)

**Source**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`placement_missing`**

- [Fichiers ou ressources manquants](#errors-recovery-missing)
- `{operation.operation_id} is a placement operation but records no route change, so nothing would move`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preparation_blocked`**

- [Valeurs ou sélections invalides](#errors-recovery-input)
- `The operation contains blocked preparation checks`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preparation_invalid`**

- [Valeurs ou sélections invalides](#errors-recovery-input)
- `The operation preparation record is invalid`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preparation_mismatch`**

- [Données de fichier invalides ou incomplètes](#errors-recovery-format)
- `The operation payload differs from its reviewed preparation`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preparation_source_changed`**

- [État modifié ou périmé](#errors-recovery-stale)
- `Preparation source changed; refresh and prepare the operation again: {path}`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preview_deferred_by_environment`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)

**Source**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`shared_socket_modified`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)
- `{socket_name} is used by {', '.join(users)} and was changed in place; clone it and reroute only this operation's rows`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`socket_file_out_of_scope`**

- [Échecs de sortie et de publication](#errors-recovery-write)
- `{operation.operation_id} changed {command.game_path}, which its own allowlist does not name`
- `{path} changed but is not a socket file the selected operation may write`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`undefined_socket`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)
- `{command.target}.{command.field_name} points at {command.text}, which no packaged file defines`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`unknown_operation`**

- [Valeurs ou sélections invalides](#errors-recovery-input)
- `Operation {oid} is not in the session history, so it cannot be packaged`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`unsafe_dds_input`**

- [Échecs inattendus ou transmis](#errors-recovery-internal)

**Source**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

</details>

<a id="errors-archive"></a>

<details>
<summary><strong>Opérations sur les archives</strong></summary>

Ces codes proviennent du processus d'archives, de sa liaison avec CDMW ou de la récupération du catalogue. La lecture, requête ou exportation concernée s'arrête ; l'erreur seule n'implique pas une archive corrompue. Vérifiez chemin et étape indiqués. Fermez les opérations concurrentes, vérifiez accès et espace libre puis réessayez. Après une mise à jour du jeu ou des mods, réanalysez les sources actuelles. Pour un auxiliaire manquant ou incompatible, utilisez une distribution CDMW complète et cohérente. Les plantages, erreurs de protocole ou dépassements de délai répétés nécessitent le rapport d'erreur copié.

**`backend_incompatible`**

- L'auxiliaire d'archives ou sa bibliothèque ne fonctionne pas avec cette version ou architecture. Utilisez des composants correspondants.

**Source**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`backend_unavailable`**

- `The standalone archive backend is unavailable.`

**Source**: [`controller.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/controller.py), [`filter_workers.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/filter_workers.py), [`scan_lifecycle.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/scan_lifecycle.py)

**`client_shutdown`**

- `Archive backend request stopped during application shutdown.`

**Source**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`dispatch_failed`**

- CDMW n'a pas pu envoyer la requête d'archive. Examinez l'exception et réessayez après avoir rétabli la connexion.

**Source**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`duplicate_request`**

- `The request id is already active.`

**Source**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`file_sharing`**

- [Fichiers en cours d'utilisation](#errors-recovery-locked)

**Source**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`invalid_archive`**

- Le lecteur natif a refusé le format d'archive. Vérifiez que les fichiers d'index et de données correspondent ; ce code seul ne prouve pas une corruption.

**Source**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`invalid_data`**

- Le processus auxiliaire a rencontré des données de structure inattendue. Conservez l'entrée et joignez les détails au rapport.

**Source**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`invalid_result`**

- `Archive backend returned an invalid result.`

**Source**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`invalid_stream_payload`**

- `Archive backend returned an invalid {kind} payload.`

**Source**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`item_names_unavailable`**

- Le catalogue des noms d'objets n'a pas pu être préparé. Vérifiez la source ou l'avertissement d'indexation et relancez l'analyse.
- `Item-name indexing did not produce an available catalogue.`

**Source**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py), [`remote_finder_warmup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/remote_finder_warmup.py)

**`operation_timeout`**

- [Délais dépassés](#errors-recovery-timeout)

**Source**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`permission_denied`**

- [Accès refusé](#errors-recovery-permission)

**Source**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`process_start_failed`**

- `Archive backend process failed to start: {detail}`

**Source**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`protocol_failure`**

- La communication avec le processus d'archives était invalide ou incomplète. Redémarrez avec des composants correspondants et signalez les échecs répétés.

**Source**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py), [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`protocol_mismatch`**

- `Unsupported worker protocol version.`

**Source**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`query_recovery_failed`**

- `Archive query could not be retried after worker restart.`
- `Recovered query could not be dispatched.`
- `Recovered query target has an unsupported payload.`

**Source**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`recovery_fingerprint_changed`**

- `Archive sources changed while the worker was restarting; stale queries were not retried.`

**Source**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`recovery_open_failed`**

- `Archive session reopen could not be dispatched.`

**Source**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`recovery_session_missing`**

- `Archive session could not be reopened after worker restart.`

**Source**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`request_stalled`**

- `Archive operation stopped making progress for five minutes.`

**Source**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`source_missing`**

- [Fichiers ou ressources manquants](#errors-recovery-missing)

**Source**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`stale_generation`**

- `Archive backend request was superseded before dispatch.`
- `Archive backend response was invalidated by a newer UI generation.`

**Source**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`stale_response`**

- `Archive backend response correlation failed.`

**Source**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`startup_timeout`**

- L'auxiliaire d'archives n'était pas prêt dans le délai de démarrage. Vérifiez fichiers manquants, blocages de sécurité et fin du journal de diagnostic.
- `Archive backend did not become ready within 10 seconds.`

**Source**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`unknown_error`**

- Le composant en échec n'a fourni aucun code reconnu. Conservez le message complet et le rapport.

**Source**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`unsupported_ignored_folders`**

- `The archive backend does not support custom ignored folders. Update or rebuild CDMW before scanning with these exclusions.`

**Source**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`unsupported_operation`**

- [Opérations non prises en charge](#errors-recovery-unsupported)
- `Unsupported worker operation '{request.Operation}'.`

**Source**: [`WorkerRuntime.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerRuntime.cs), [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`worker_crashed`**

- `Archive backend stopped unexpectedly.`
- `The archive worker exited before this operation could start.`
- `Unresponsive archive worker is being stopped.`

**Source**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py), [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`worker_failure`**

- Le processus auxiliaire a rencontré une exception non classée. Son détail complet est nécessaire au diagnostic.
- `Archive backend request failed.`

**Source**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py), [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`worker_missing`**

- L'exécutable d'archives ou une bibliothèque requise manque. Restaurez une installation CDMW complète avec des composants correspondants.

**Source**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py), [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`write_failed`**

- `Archive backend request could not be written.`

**Source**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

</details>

<a id="errors-mesh_runtime"></a>

<details>
<summary><strong>Exécution de l&#x27;Éditeur de maillage</strong></summary>

Ces codes stables identifient livraison des matériaux, changements de vue, sessions d'édition, réécriture et publication de paquets. Pour des textures absentes, résolvez les dépendances importées. En cas de panne du rendu, conservez un brouillon finalisé et rouvrez l'éditeur. Attendez les éditions en cours ; annulez une édition refusée ou revenez au dernier maillage accepté. Examinez la sortie avant de réessayer une génération échouée. Les codes de génération obsolète écartent généralement une ancienne réponse sans action requise, sauf si l'opération actuelle est également bloquée.

**`EDIT_FINISH_PENDING_COMMANDS`**

- La finalisation attend des commandes d'édition. Laissez-les se terminer avant de finaliser.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`EDIT_REQUEST_STALE`**

- La réponse d'édition correspond à une ancienne requête et ne peut pas modifier le maillage actuel.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`EDIT_SELECTION_GENERATION_MISMATCH`**

- La sélection appartient à une autre génération du maillage. Sélectionnez à nouveau la géométrie voulue.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`EDIT_SESSION_RECOVERY_REQUIRED`**

- La session d'édition ne peut pas continuer en sécurité. Revenez au dernier maillage accepté ou brouillon enregistré.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_COMPILE_FAILED`**

- La compilation du matériau a échoué. Examinez le détail du compilateur et réessayez pour ce matériau.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_IMPORT_MANIFEST_MISSING`**

- Les métadonnées des textures importées manquent. Résolvez les textures ou réimportez-les avec leur manifeste.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_NO_TEXTURE_RESOURCES`**

- Aucune ressource de texture utilisable n'a été résolue. Vérifiez l'import et les chemins des textures.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_PUBLICATION_SEND_FAILED`**

- La mise à jour du matériau n'a pas atteint le moteur de rendu. Rouvrez l'éditeur puis réessayez.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_PUBLICATION_STALE`**

- Un résultat de matériau plus récent a remplacé celui-ci ; le résultat obsolète est ignoré.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_REQUIRED_TEXTURE_MISSING`**

- Une texture requise est indisponible. Restaurez son fichier ou résolvez à nouveau sa dépendance.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_ROLE_ACK_TIMEOUT`**

- Le moteur de rendu n'a pas confirmé la mise à jour à temps. Réessayez pour ce matériau et signalez les délais dépassés répétés.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_ROLE_UPDATE_REJECTED`**

- Le moteur de rendu a refusé une mise à jour de matériau. Examinez le motif avant de réessayer.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`PACKAGE_ATOMIC_COMMIT_FAILED`**

- Le paquet préparé n'a pas pu être publié. Vérifiez destination, autorisations et erreur complète avant de réessayer.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`PACKAGE_RESOURCE_REFERENCE_MISSING`**

- Le paquet référence une ressource absente. Restaurez la dépendance avant de le reconstruire.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`RENDERER_GENERATION_RETIRED`**

- La réponse provient d'une ancienne instance de rendu retirée et est ignorée.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`RENDERER_PROCESS_UNAVAILABLE`**

- Le moteur de rendu est arrêté ou inaccessible. Conservez le travail accepté et rouvrez l'éditeur.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`VIEW_MODE_SEND_FAILED`**

- La requête de mode d'affichage n'a pas atteint le moteur de rendu. Rouvrez l'éditeur.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`VIEW_MODE_STALE_UPDATE`**

- La réponse du mode d'affichage correspond à un ancien état et est ignorée.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`WRITEBACK_EXACT_WRITER_REQUIRED`**

- Le système d'écriture exacte requis est indisponible. Utilisez une sortie compatible ; ne forcez pas la réécriture.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`WRITEBACK_OUTPUT_SIGNATURE_MISMATCH`**

- La sortie reconstruite ne correspond pas à la signature de format attendue. Arrêtez et signalez l'échec du contrôle.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`WRITEBACK_PROVENANCE_MISSING`**

- La réécriture ne peut prouver l'origine de la géométrie modifiée. Revenez au maillage accepté et à son paquet éditable correspondant.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`WRITEBACK_TOPOLOGY_UNSUPPORTED`**

- Cette sortie ne permet pas d'écrire la modification de topologie en sécurité. Annulez-la ou utilisez Free Edit.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

</details>

<a id="errors-topology"></a>

<details>
<summary><strong>Topologie et provenance</strong></summary>

La reconstruction exacte exige un lien démontré entre géométrie modifiée et maillage d'origine. Ces blocages refusent la sortie si ce lien, la structure prise en charge ou la préservation des octets échoue. Annulez la modification incompatible ou revenez au paquet éditable d'origine ; utilisez Free Edit pour un paquet destiné à l'édition externe lorsque la sortie exacte pour le jeu est indisponible. N'inventez pas d'identités de sommets et ne retirez pas les contrôles de provenance. Une section PAC est limitée à 65 535 sommets et une ligne de skinning prise en charge à six influences positives.

**`TOPOLOGY_BOUNDS_EXCEED_SOURCE`**

- La géométrie reconstruite dépasse les limites prises en charge par la structure source.

**Source**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_CONTRACT_UNSUPPORTED`**

- La version ou la structure du contrat de topologie n'est pas prise en charge.
- `Topology {label} {parsed} is negative.`

**Source**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_EMPTY_SUBMESH_UNSUPPORTED`**

- La modification laisserait un sous-maillage vide, ce que cette reconstruction ne peut pas écrire.
- `A topology result must keep at least one triangle.`
- `An empty topology result cannot retain triangles.`

**Source**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_FACE_ORIGIN_INVALID`**

- Une face de sortie n'a pas de correspondance valide avec la face d'origine.
- `Output triangle {position} names pre-operation face {face_index} outside [0, {previous.output_face_count}).`

**Source**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_OPERATION_NOT_REBUILDABLE`**

- Cette opération de topologie ne fait pas partie des opérations prises en charge par l'écriture exacte.
- `Topology provenance was submitted without an authorized topology change.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py), [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_PAC_INDEX_LIMIT_EXCEEDED`**

- La section dépasse la capacité de sommets ou d'indices du PAC.

**Source**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_PROTECTED_BYTES_DIVERGE`**

- Des octets que l'écriture exacte doit préserver ont changé de manière inattendue.

**Source**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_PROVENANCE_REQUIRED`**

- La modification ne dispose pas d'une provenance exploitable de la géométrie d'origine.

**Source**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_REVISION_DISCONTINUOUS`**

- Les modifications de topologie enchaînées ne forment pas un historique de révisions continu.

**Source**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_SKIN_INFLUENCE_CAPACITY_EXCEEDED`**

- Un sommet dérivé nécessite plus d'influences osseuses que la ligne prise en charge ne peut en stocker.

**Source**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_VERTEX_ORIGIN_INVALID`**

- Un sommet de sortie possède des indices source ou des poids de mélange invalides.
- `Output vertex {index} has more than one blend derivation.`
- `Output vertex {output_index} copies pre-operation vertex {copy_index} outside [0, {previous_count}).`
- `Output vertex {output_index} has neither a copy source nor a blend derivation.`
- `Output vertex {output_index} is both a copy and a blend derivation.`
- `Topology weight {value} is not a real number.`
- `Topology weight {value} must be finite and strictly positive.`
- `Vertex blend factor {parsed_factor} must lie strictly between 0 and 1.`
- `Vertex blend for output vertex {index} references a pre-operation vertex outside [0, {previous_count}).`
- `Vertex blend must carry index, left, right, and factor; got {len(values)} value(s).`
- `Vertex blend names output vertex {index} outside [0, {output_vertex_count}).`
- `Vertex blend(s) {missing} do not correspond to a derived output vertex.`
- `Vertex origin has no parents.`
- `Vertex origin has {len(raw_parents)} parent(s) but {len(raw_weights)} weight(s).`
- `Vertex origin merged to a non-positive parent weight.`
- `Vertex origin normalization produced a non-positive weight.`
- `Vertex origin parent {parent} is outside the original vertex range [0, {original_vertex_count}).`
- `Vertex origin weights do not sum to a positive total.`
- `Vertex origin weights sum to {math.fsum(normalized)} after normalization.`

**Source**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

</details>

<a id="errors-mesh_validation"></a>

<details>
<summary><strong>Validation et import de maillages</strong></summary>

Ces résultats viennent de l'analyse de maillages, de la revue d'import, de la validation des opérations et des contrôles d'export. Un blocage empêche la reconstruction concernée ; avertissements et différences doivent être examinés. Corrigez la pièce, face, sommet, matériau ou annexe indiqués puis revalidez. Conservez les originaux et identités correspondants. Restaurez les annexes supprimées ou utilisez une modification prise en charge au lieu de forcer un remplacement incompatible. Signalez aussi l'échec d'une entrée valide inchangée.

**`BONE_DATA_CHANGED`**

- `A direct topology vertex did not preserve its original bone indices or weights.`
- `Bone indices or weights changed.`
- `Topology output does not carry one skin row per output vertex.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`EMPTY_MESH_ASSET`**

- `MeshAsset has no LODs.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`FALLBACK_SCAN_REBUILD_BLOCKED`**

- `Fallback-scan mesh layouts are preview-only until explicitly overridden.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`INVALID_INDEX_RANGE`**

- `Index buffer references a missing vertex.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`INVALID_VERTEX_POSITION`**

- `Vertex position is NaN, infinite, or malformed.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`LOD_COUNT_CHANGED`**

- `LOD count changed.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`MATERIAL_SLOT_COUNT_CHANGED`**

- `Material slot count changed.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`NORMAL_DATA_MISSING`**

- `Original normals are not preserved.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`RAW_VERTEX_RECORDS_CHANGED`**

- `A derived topology vertex must not carry a synthesized raw record.`
- `A direct topology vertex did not preserve its original raw record.`
- `Original raw vertex records were not preserved.`
- `Topology output does not carry one raw vertex record entry per output vertex.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SOURCE_INDEX_COUNT_CHANGED`**

- `A topology-changed submesh must retain the original source index count.`
- `Submesh source index count changed.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SOURCE_INDEX_MAP_MISSING`**

- `A topology-changed submesh must leave the same-count source index map empty.`
- `Each edited index must map back to an original source index.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SOURCE_VERTEX_MAP_MISSING`**

- `Each edited vertex must map back to an original source vertex.`
- `Topology source vertex map does not match the validated vertex origins.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SOURCE_VERTEX_OFFSET_CHANGED`**

- `A derived topology vertex must report no original record offset.`
- `A direct topology vertex did not preserve its original record offset.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SUBMESH_COUNT_CHANGED`**

- `Submesh count changed.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SUBMESH_INDEX_COUNT_CHANGED`**

- `Submesh index count changed.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SUBMESH_VERTEX_COUNT_CHANGED`**

- `Submesh vertex count changed.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`TANGENT_DATA_MISSING`**

- `Original tangent data is not preserved.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`UNKNOWN_FIELDS_CHANGED`**

- `Unknown submesh fields were not preserved.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`UNKNOWN_SECTIONS_CHANGED`**

- `Unknown binary sections were not preserved.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`UV_DATA_MISSING`**

- `Original UV channel is not preserved.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`VERTEX_STRIDE_CHANGED`**

- `Original vertex stride changed.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`blocked_edit_operation`**

- `Edit operation is blocked by default: {name}.`

**Source**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`bone_weight_row_mismatch`**

- `Bone index and weight row lengths differ.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`bounds_mismatch`**

- `Geometry extends outside stored mesh bounds; update bounds before export.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`capture_file_collected`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`capture_file_timeout`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`degenerate_face`**

- `Face uses the same vertex more than once.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`disallowed_edit_operation`**

- `Edit operation is not allowed by sidecar rules: {name}.`

**Source**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`duplicate_face`**

- `Duplicate triangle found.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`empty_mesh`**

- `Mesh has no parts to export.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`empty_part`**

- `Mesh part has no vertices.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`existing_game_window_running`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`calibrate_crimson_startup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/calibrate_crimson_startup.py)

**`hair_output`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`mesh_service_rebuild.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_rebuild.py)

**`import_failed`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`mesh_pipeline.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/mesh_pipeline.py)

**`inferred_parse_confidence`**

- `Parser confidence is inferred; verify the no-op round-trip before final rebuild.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_bone_index`**

- `Vertex references an invalid or missing bone.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_bone_weight`**

- `Vertex has an invalid bone weight.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_face`**

- `Face is not a valid triangle.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_face_index`**

- `Face references a missing vertex.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_operation_submesh`**

- `Edit operation targets a missing submesh.`

**Source**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`invalid_safe_skin_weight_row`**

- `Safe PAC skin-weight rows must contain one to six unique slots from the original palette and finite, nonnegative normalized weights.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_vertex_position`**

- `Vertex position is missing or non-finite.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`large_scale_bounds`**

- `Mesh bounds are very large; verify scale before export.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`lod_count_changed`**

- `LOD count changed; LOD replacement is blocked by default.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`lod_identity_changed`**

- `LOD identity metadata was not preserved.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`lod_submesh_count_changed`**

- `LOD submesh count changed; topology replacement is blocked by default.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`material_slot_changed`**

- `Material slot changes are blocked by default; preserve the original material unless an explicit safe material operation exists.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`material_slot_count_changed`**

- `Material slot count changed; material replacement is blocked by default.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`material_slot_count_mismatch`**

- `Edited part count differs from original material slot count.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`mesh_edit_dotnet_save_failed`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`tab_dotnet_launch.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_dotnet_launch.py)

**`missing-sidecars`**

- `Material sidecars were not resolved. Import can continue, but texture bindings may be incomplete.`

**Source**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`missing-uvs`**

- `Missing UVs can make textures invisible or incorrect in-game.`

**Source**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`missing_edit_operation`**

- `Edit operation is missing.`

**Source**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`missing_edit_operations`**

- `Imported OBJ sidecar rebuild requires explicit Mesh Editor v2 edit operations.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_material_slot`**

- `Mesh part has no material slot.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_normals`**

- `Normal count does not match vertex count.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_referenced_texture`**

- `Referenced texture is not available: {texture}.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_skeleton_metadata`**

- `Skinned mesh export needs linked skeleton metadata before export.{detail}`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_tangents`**

- `Tangents/bitangents are missing; generate them before final export if the target shader needs them.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_texture_reference`**

- `Mesh part has no referenced texture.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`no_op_roundtrip_not_passed`**

- `No-op round-trip status is {status}; rebuild is blocked.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`no_op_roundtrip_tolerant_differences`**

- `No-op round-trip passed with documented non-identical bytes.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`no_op_roundtrip_unexpected_differences`**

- `No-op round-trip has unexpected byte differences.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`operation_source_map_invalid`**

- `Same-count edit operation source vertex map contains invalid entries.`
- `Topology edit operation source vertex map contains invalid entries.`

**Source**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`operation_source_map_missing`**

- `Safe edit operation requires a source vertex map for every edited vertex.`
- `Topology edit operation requires one source vertex map entry per output vertex.`

**Source**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`operation_vertex_count_mismatch`**

- `Edit operation expected {operation.vertex_count} vertices but {target_description}.`
- `Topology edit operation expected {operation.vertex_count} vertices but submesh has {actual}.`

**Source**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`original-sidecar-baseline-missing`**

- `The tool could not recover the original archive sidecar bindings for one or more selected targets, so binding-level compatibility checks are incomplete.`

**Source**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`paired-pamlod-restored`**

- `Paired PAMLOD rebuild is prepared for {paired_lod_path}.`

**Source**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`part_has_no_faces`**

- `Mesh part has no faces and will not render.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`pasted_copy_not_exact`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`mesh_pac_paste_fold.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/modding/mesh_pac_paste_fold.py)

**`pose_completed`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`pose_failed`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`pose_skipped`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`pose_unknown`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`preserved_unnormalized_bone_weights`**

- `Bone weights are not normalized, but they match the original asset and will be preserved.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`renderdoc_capture_launch_requested`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`replacement_mapping`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`mesh_replacement_output.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_replacement_output.py)

**`replacement_writer`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`mesh_service_rebuild.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_rebuild.py)

**`selected-sidecar-no-bindings`**

- `The selected material sidecar file(s) were loaded, but no supported material/texture bindings were detected. Import can continue, but compatibility checks are limited.`

**Source**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`shutdown_failed`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`calibrate_crimson_startup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/calibrate_crimson_startup.py)

**`shutdown_requested`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`calibrate_crimson_startup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/calibrate_crimson_startup.py)

**`shutdown_skipped`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`calibrate_crimson_startup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/calibrate_crimson_startup.py)

**`sidecar-binding-targets-changed`**

- `{len(changed)} sidecar binding locator(s) now point to different texture target(s). This can change how the model shades or make parts render incorrectly.`

**Source**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`sidecar-bindings-added`**

- `{len(added)} extra sidecar binding locator(s) were added compared with the original archive sidecar. This is allowed, but it should be reviewed if the model is expected to remain game-compatible.`

**Source**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`sidecar-bindings-missing`**

- `{len(missing)} original sidecar binding locator(s) are missing from the selected local sidecar set. Missing bindings can leave textures, masks, or support maps unassigned.`

**Source**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`sidecar_material_name_changed`**

- `OBJ sidecar material changed for submesh {submesh_index}: expected {expected_material}, got {actual_material}.`

**Source**: [`mesh_obj_importer.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/modding/mesh_obj_importer.py)

**`sidecar_texture_path_changed`**

- `OBJ sidecar texture changed for submesh {submesh_index}: expected {expected_texture}, got {actual_texture}.`

**Source**: [`mesh_obj_importer.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/modding/mesh_obj_importer.py)

**`sidecar_warning`**

- `Sidecar import warning.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_layout_unproven`**

- `Safe skin-weight replacement requires the proven 40-byte pac_slot_u10x6 layout.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_operation_requires_exact_pac`**

- `Bone indices and weights must match the original asset unless an explicit safe skinning operation exists.`
- `Safe skin-weight replacement is available only for exact PAC LOD 0 output.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_palette_changed`**

- `Safe PAC skin-weight replacement requires the original submesh palette metadata.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_protected_influences_present`**

- `This PAC uses protected extra influence lanes, so its skin weights cannot be edited safely.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_source_map_changed`**

- `Safe PAC skin-weight replacement requires the original one-to-one LOD 0 source map.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_source_offsets_changed`**

- `Safe PAC skin-weight replacement requires every original vertex-record offset.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_topology_changed`**

- `Safe PAC skin-weight replacement requires unchanged vertex and face topology.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skinning_count_mismatch`**

- `An explicit skin-weight edit must retain complete bone index/weight rows.`
- `Bone index/weight rows must match vertex count.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skinning_data_changed`**

- `Bone indices and weights must match the original asset unless an explicit safe skinning operation exists.`
- `Safe skin-weight replacement is available only for exact PAC LOD 0 output.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`source_index_count_changed`**

- `Source index count was not preserved.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`source_vertex_map_invalid`**

- `Changed geometry source vertex map contains invalid entries.`
- `Changed geometry source vertex map disagrees with the validated topology origins.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`source_vertex_map_missing`**

- `Changed geometry requires a source vertex map for every edited vertex.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`source_vertex_offsets_changed`**

- `Source vertex offsets were not preserved.`
- `Topology source vertex offsets disagree with the validated vertex origins.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`submesh-count-drift`**

- `Static replacement changed the parsed output submesh count after mapped or empty draw sections were rebuilt. This is expected when replacing a mesh with a different part layout; review the static mapping summary if parts are missing.`
- `Submesh count changed compared with the original mesh. This can break bindings or make parts invisible.`

**Source**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`submesh_index_count_changed`**

- `Submesh index count changed; topology replacement is blocked by default.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`submesh_vertex_count_changed`**

- `Submesh vertex count changed; topology replacement is blocked by default.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`supplemental-targets-restored`**

- `Recovered {len(mapped)} selected supplemental target path(s).`

**Source**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`tangent_count_mismatch`**

- `Tangent count does not match vertex count.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`texture_reference_changed`**

- `Texture reference changes are blocked by default; preserve the original texture unless an explicit safe material operation exists.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`too_many_bone_influences`**

- `Vertex has more than {influence_limit} bone influences.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`topology_operation_contract_unsupported`**

- `Topology edit operation names an unsupported provenance contract.`

**Source**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`topology_operation_metadata_missing`**

- `Topology edit operation is missing metadata: {', '.join(missing)}.`

**Source**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`topology_operation_provenance_missing`**

- `Topology edit operation requires validated topology provenance on its submesh.`

**Source**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`unknown_fields_changed`**

- `Unknown submesh fields were not preserved.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unknown_parse_confidence`**

- `Parser confidence is unknown: {confidence}.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unknown_sections_changed`**

- `Unknown binary sections were not preserved.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unmapped-sidecar-targets`**

- `{len(unmapped)} selected sidecar file(s) could not be mapped back to archive targets. Examples: {_summarize_import_values(names)}.`

**Source**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`unnormalized_bone_weights`**

- `Vertex bone weights are not normalized.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unsafe_parse_confidence`**

- `Parser confidence is {confidence}; rebuild is blocked until the layout is exact or inferred.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unsupported_edit_operation`**

- `Edit operation is not supported for safe rebuild: {name}.`

**Source**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`unsupported_mesh_format`**

- `Unsupported game mesh format for export: {mesh_format or 'unknown'}.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unsupported_operation_lod`**

- `Only LOD 0 edit operations are supported by the current rebuild path.`

**Source**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`unsupported_pose_action`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`unsupported_{mesh_format}_topology_change`**

- `{mesh_format.upper()} export cannot use this topology change safely yet.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`untracked_edit_channel`**

- `Mesh channel changed without a matching safe edit operation: {channel}.`
- `Mesh submesh count changed without a matching safe edit operation.`

**Source**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`uv_count_mismatch`**

- `UV count does not match vertex count.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`vertex_stride_changed`**

- `Original vertex stride was not preserved.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`zero_scale_bounds`**

- `Mesh bounds are effectively zero-sized.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`{code}_blocks_rebuild`**

- `{message} Rebuild is blocked until the sidecar metadata is restored or an explicit safe material operation exists.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

</details>

<a id="errors-panels"></a>

<details>
<summary><strong>Résumés du maillage et récupération</strong></summary>

Ces codes indiquent qu'un panneau ne peut fournir un résumé ou une validation à jour. Il ne doit pas présenter un ancien instantané Python comme le maillage natif actuel. Attendez la fin de l'édition, resélectionnez le maillage et actualisez le rapport. Si le problème persiste, rouvrez le dernier brouillon accepté et signalez-le. Un résumé absent n'est pas une validation réussie.

**`mesh_editor_ui_state_invariant_failed`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`ui_state_reducer.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/ui_state_reducer.py)

**`native_compare_snapshot_unavailable`**

- `native mesh editor compare summary unavailable; Python mesh state is stale`

**Source**: [`mesh_service_uv.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_uv.py)

**`native_skeleton_snapshot_unavailable`**

- `native mesh editor skeleton summary unavailable; Python mesh state is stale`

**Source**: [`mesh_service_rigging.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_rigging.py)

**`native_uv_snapshot_unavailable`**

- `native mesh editor UV summary unavailable; Python mesh state is stale`

**Source**: [`mesh_service_uv.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_uv.py)

**`native_workspace_snapshot_unavailable`**

- `native mesh editor workspace summary failed; Python mesh state is stale`

**Source**: [`mesh_service_uv.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_uv.py)

**`rebuild_cancelled`**

- `Rebuild report cancelled.`

**Source**: [`tab_reports.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_reports.py)

**`rebuild_worker_failed`**

- `Rebuild report failed.`

**Source**: [`tab_reports.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_reports.py)

**`unexpected_{panel_name.value}_summary_failure`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`tab_panel_state.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_panel_state.py)

**`validation_worker_failed`**

- `Validation failed: {message}`

**Source**: [`tab_reports.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_reports.py)

**`{panel_name.value}_provider_unavailable`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`tab_panel_state.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_panel_state.py)

</details>

<a id="errors-new_item"></a>

<details>
<summary><strong>Validation de la création d&#x27;objet</strong></summary>

Ces codes viennent de la spécification d'objet et des règles d'édition. Le champ ou l'étape nommés indiquent quoi corriger ; les erreurs bloquent le plan ou la sortie, les avertissements décrivent des choix expérimentaux ou inhabituels. Corrigez limites, identifiants et noms requis, chargez les références d'objets, choisissez des enregistrements compatibles et appliquez placements ou effets préparés avant de refaire le plan. Une référence absente peut venir d'une modification du modèle ou des données du jeu. N'utilisez pas d'identifiants bruts devinés.

**`authoring.invalid`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`controller.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/controller.py)

**`body_visibility.invalid`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`bonuses.levels`**

- `Choose each enhancement level at most once.`

**Source**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`bonuses.range`**

- `Bonuses require a valid BuffInfo key and signed parameter level.`

**Source**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`buy_price.duplicate`**

- `Level {edit.level} prices item {edit.item_key} twice.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`buy_price.level`**

- `Enchant level {edit.level} is negative.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`buy_price.not_in_template`**

- `Level {edit.level} of {template.internal_name} has no buy price in item {edit.item_key}.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`buy_price.range`**

- `Prices are unsigned 32-bit; {edit.price} is not.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`desc_key.needed`**

- `The template has a description; the clone needs a description key too (leave both keys unset to allocate them together).`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`desc_key.same_as_name`**

- `The description key must differ from the name key.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.emitters.invalid`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.layer.invalid`**

- `Invalid layer name or visibility.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.layers.limit`**

- `An item supports at most 16 effect layers.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.look.color`**

- `The effect look's colour is three components between 0 and 1.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.look.unproven`**

- `A look edits the cloned effect's named colours, brightness, particle scale, spawn counts and lifetimes in place; which of them the game honours is unproven until the first in-game look.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.look.{name}`**

- `The effect look's {name} is a factor between 0.05 and 20 (1 = as shipped).`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.offset`**

- `The effect position is three metre-scale numbers within 5 of the item's origin.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.rotation`**

- `The effect rotation is three Euler degrees about the item's axes (x, then y, then z), each within 180.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.scale`**

- `The effect scale is a factor between 0.01 and 10.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.shape`**

- ``An effect is named `<stem>.<kind>.effect`, with a shipped level, action, gimmick, system or sequencer reference.``

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.unknown`**

- `No shipped effect is named {stem}.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.unproven`**

- `The visual effect is grafted into every compatible prefab the item owns as an EffectComponent. Compatibility is checked structurally; verify the final placement and fit in game.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`enhancement.own_unproven`**

- `Cloned enhancement rows are unproven in game; sharing the template's rows is the verified form.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`enhancement.shared`**

- `The item enhances through the template's own transition rows, which name the template.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`glow.invalid`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`icon.generated_for_template_model`**

- `A generated icon on the template's model will look like the template's icon; that is allowed, but check it is what you want.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`internal_name.empty`**

- `Give the item an internal name.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`internal_name.same_as_template`**

- `The clone needs its own internal name.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`internal_name.shape`**

- `Internal names are ASCII letters, digits and underscores, starting with a letter, at most 64 characters.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`internal_name.taken`**

- `An item named {name} already exists.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_behavior.invalid`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_definition.invalid`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_groups.ignored`**

- `The listed item groups are ignored while the template's groups are selected.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_groups.unknown`**

- `Unknown item group key(s): {', '.join((str(k) for k in unknown))}.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_inventory.invalid`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_key.range`**

- `Item keys are positive 32-bit integers.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_key.taken`**

- `Item key {spec.item_key} is already used.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_property.range`**

- `{name} must be an integer in 0..{maximum}.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_settings.invalid`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_settings.use_model`**

- `Inventory-use templates keep their source appearance; equipment model and effect authoring require an equipment template.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_stats.invalid`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`max_stack.range`**

- `Max stack count is a positive 32-bit integer.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`model_placement_not_applied`**

- `{self.model_import.label} is imported but its placement is not applied yet: step 3, Apply the placement.`

**Source**: [`controller.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/controller.py)

**`names.empty`**

- `The {code} display name is empty; leave the language out to fall back to English.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`names.english_missing`**

- `An English display name is required; other languages default to it.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`names.language_unknown`**

- `{code} is not one of the shipped language tables.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.insert_unsupported`**

- `Adding a stock entry is not available in this build; swap an existing entry instead.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.none`**

- `No shop placement: the item will exist but nothing in the game hands it out.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.old_item_missing`**

- `Choose which stock entry the new item replaces.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.old_item_not_in_store`**

- `{store} does not stock {placement.old_item_name}.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.price`**

- `A placement price is a non-negative 32-bit integer.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.price_ignored`**

- `StoreInfo entries carry no price of their own; the shop prices the item from its buy-price list, so this price is not written.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.price_missing`**

- `No shop price is set. Add one before placing the item in a shop.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.stock_count`**

- `A stock count is 1 or more (0xFFFFFFFF for unlimited).`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.store_missing`**

- `Choose a store.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.store_unknown`**

- `There is no store named {store}.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.swap_not_for_dmm`**

- `DMM can only add stock lines, so a Swap placement cannot be sent to DMM or written as a DMM mod folder. Choose Add to shop for an item that goes to DMM.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`price.duplicate`**

- `Item {edit.item_key} is priced twice.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`price.not_in_template`**

- `{template.internal_name} has no price in item {edit.item_key}.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`price.range`**

- `Prices are unsigned 32-bit; {edit.price} is not.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`recipes.inputs`**

- `Recipe inputs need a supported item or group and a positive quantity.`

**Source**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`recipes.keys`**

- `Choose each valid source recipe once.`

**Source**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`recipes.outputs`**

- `Recipe outputs require valid quantities and enhancement levels.`

**Source**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`rewards.route`**

- `Choose a supported reward consumer, entry and quantity range.`

**Source**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`shader_controls.invalid`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`slots.capacity`**

- `The selected perks need more slots. Increase capacity or explicitly remove perks.`

**Source**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py), [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`slots.experimental`**

- `More than five slots is experimental.`

**Source**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`slots.no_stat_block`**

- `The template's socket boundary has not been decoded.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`slots.range`**

- `Each slot needs an item key and positive unlock amount; values must fit u32.`

**Source**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`slots.too_many`**

- `At most eight socket slots fit the supported row.`

**Source**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`slots.unknown_material`**

- `A socket unlock material is missing from the active item table.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.no_stat_block`**

- `{template.internal_name}'s stat block did not decode, so its socket items cannot be replaced.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.not_gear`**

- `Not Abyss Gear socket items (nothing shipped embeds them): {', '.join((str(k) for k in odd))}.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.range`**

- `Socket items are positive 32-bit item keys.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.too_many`**

- `At most {MAX_SOCKET_ITEMS} socket items fit the row.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.unknown_item`**

- `Not item keys: {', '.join((str(k) for k in unknown))}.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.unproven`**

- `No shipped item carries more than {MAX_SHIPPED_SOCKET_ITEMS} socket items; more is unproven in game.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.duplicate`**

- `Level {edit.level} sets stat {edit.status_key} twice.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.level`**

- `Enchant level {edit.level} is negative.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.not_in_template`**

- `Level {edit.level} of {template.internal_name} has no {edit.status_key} entry; adding stats needs the stat-block rebuild, which this build does not have.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.range`**

- `Stat values are signed 32-bit; {edit.value} is not.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.unknown_status`**

- `{edit.status_key} is not a StatusInfo key.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stem.same_as_template`**

- `The new model family needs its own stem.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stem.shape`**

- `Model stems are lowercase letters, digits and underscores, at most 64 characters, no path separators.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stem.taken`**

- `Stem {stem} cannot be used: {reason}.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stem.unused`**

- `A stem was given but the item keeps the template's model and icon, so it is not used.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`surface_settings.invalid`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.mismatch`**

- `The snapshot describes a different template than the spec names.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.missing`**

- `Choose a template item.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.no_owned_stems`**

- `{template.internal_name} owns no prefab stems to clone (all of its parts are borrowed).`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.no_stat_block`**

- `{template.internal_name}'s stat block did not decode; stats and prices cannot be edited on this template.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.not_equipment`**

- `{template.internal_name} has no equip type; only equipment can be cloned into a new item.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.placement`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`template.unknown`**

- `Item {template.key} is not in the table.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`translucency.invalid`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`variant.dye`**

- `Dye assignments need exact names and three supported slot indices.`

**Source**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant.glow`**

- `Variant glow needs three color components and a supported intensity.`

**Source**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant.material`**

- `Choose a supported variant material route.`

**Source**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant.placement`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant.translucency`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant_placement_not_applied`**

- `Apply the imported placement for {state.appearance.model_path} in step 3.`

**Source**: [`controller.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/controller.py)

**`{field_name}.shape`**

- `Localisation keys are short ASCII identifiers.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`{field_name}.taken`**

- `Localisation key {value} already exists.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`{field_name}.unconventional`**

- `The game derives this key from the item key; a different key is carried in the row but the name stays blank in game. Leave it unset to allocate the derived one.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

</details>

<a id="errors-dds"></a>

<details>
<summary><strong>Inspection des textures DDS</strong></summary>

Ces contrôles examinent en-tête DDS, format, dimensions, mipmaps et données avant utilisation ou export. Les résultats fatals refusent les données dangereuses. Réexportez la texture d'origine avec un format pris en charge et une chaîne complète de mipmaps ; vérifiez fichiers tronqués et espace libre. Préservez les textures techniques. Un contenu valide ou une inscription PATHC nécessaire constitue une information de format, pas un signalement de corruption.

**`bad_dimensions`**

- `DDS dimensions are invalid: {width}x{height}.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`bad_header_size`**

- `DDS header size is {header_size}, expected 124.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`bad_magic`**

- `DDS magic is missing.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`bad_pixel_format_size`**

- `DDS pixel format size is {pf_size}, expected 32.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`depth_zero`**

- `DDS depth field is 0; preserve the target template/PATHC context for Crimson replacements.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`dx10_header_too_short`**

- `DDS declares a DX10 header, but the 20-byte DX10 payload is missing.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`effective_last4`**

- `Effective Crimson last4 class is 0x{effective_last4}.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`header_too_short`**

- `DDS header is too short: {len(blob)} bytes.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`last4_mismatch`**

- `DDS header last4 is 0x{crimson_last4_header}; expected 0x{effective_last4} for this path/format.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`mip_count_zero`**

- `DDS mip count field is 0; treating it as 1.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`missing_mips`**

- `DDS mip chain has {mip_count} level(s); {expected_mips} would be a full chain for {width}x{height}.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`non_power_of_two_dims`**

- `DDS dimensions are not powers of two: {width}x{height}.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`overlay_patched`**

- `DDS header last4 already matches 0x{effective_last4}.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`payload_size_valid`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`payload_truncated`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`requires_pathc`**

- `DDS format {dds_format or dxgi_format} uses DX10 metadata and should be registered through PATHC/manifest metadata.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_alpha_layout`**

- `DDS uses an unsupported alpha-only layout: bits={rgb_bit_count}.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_dxgi_format`**

- `DDS uses an unknown DXGI format id: {dxgi_format}.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_fourcc`**

- `DDS uses an unknown legacy FOURCC: {pretty_fourcc}.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_luminance_layout`**

- `DDS uses an unsupported luminance layout: bits={rgb_bit_count}.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_pixel_format_flags`**

- `DDS uses unsupported pixel format flags: 0x{pf_flags}.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_rgb_layout`**

- `DDS uses an unsupported RGB layout: bits={rgb_bit_count}.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

</details>

<a id="errors-materials"></a>

<details>
<summary><strong>Matériaux et associations de textures</strong></summary>

Ces diagnostics viennent de l'inspection des matériaux importés, de la synthèse d'aperçu et des contrôles du paquet. Ils peuvent résulter de fichiers absents, rôles de texture erronés, fonctions de shader non prises en charge ou fichiers annexes modifiés. Reconnectez les bonnes textures et vérifiez alpha, espace colorimétrique, normales et canaux empaquetés. Les informations de synthèse ou de repli décrivent des choix d'aperçu, pas un mod nécessairement défectueux. Vérifiez matériau et dépendances exportées ; un aperçu réussi ne prouve pas la compatibilité en jeu.

**`base_texture_used_as_emissive`**

- `Same DDS is bound to both base/color and emissive parameters; source emissive authority is ambiguous.`

**Source**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`compiler_failed`**

- `{type(exc).__name__}: {exc}`

**Source**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`compiler_fallback`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`compiler_manifest_invalid`**

- `canonical material compiler exceeded the generated-channel limit`
- `canonical material compiler returned an invalid generated-channel list`
- `canonical material compiler returned an invalid submesh list`
- `canonical material compiler returned an invalid submesh row`
- `canonical material compiler returned invalid channel metadata`

**Source**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`compiler_owner_conservation_failed`**

- `generated PAC channels were rejected because their exact material owner was not conserved`

**Source**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`generated_base_luminance_capped`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`generated_channel_encode_failed`**

- `{encode_channel}: {type(exc).__name__}: {exc}`

**Source**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`generated_channel_missing`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`generated_channel_outside_owned_root`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`inspection_failed`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`material_synthesis_budget_exceeded`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`material_synthesis_fallback`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`missing_payload`**

- `DDS payload bytes and source file are unavailable.`

**Source**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`multi_role_texture_binding`**

- `DDS has multiple material binding roles; verify routing is intentional.`

**Source**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`neutral_metal_base_synthesized`**

- `weapon/armor metal had no reliable full base albedo; neutral base seeded from vertex/material/category hints`

**Source**: [`native_preview_material_contract.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/native_preview_material_contract.py)

**`no_reliable_full_base_albedo`**

- `Crimson texturelayer diffuse inputs were retained as masked layer contribution, not whole-surface albedo`

**Source**: [`native_preview_material_contract.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/native_preview_material_contract.py)

**`normal_format_not_bc5`**

- `Normal texture is not BC5; verify tangent-space XY packing and normal Y policy.`

**Source**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`normal_srgb_format`**

- `Normal texture uses an sRGB format; normals should be linear.`

**Source**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`normal_y_policy`**

- `Normal Y policy is recorded for preview/export review.`

**Source**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`normal_y_policy_unconfirmed`**

- `Normal source filename did not declare green_up/directx; verify Y was not flipped incorrectly.`

**Source**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_alpha_from_texture_channel`**

- `Source packed material texture alpha channel carries technical data, not visible opacity.`
- `Source texture alpha channel carries visible opacity evidence.`

**Source**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_alpha_intent_without_opacity_evidence`**

- `Material name/class implies glass or translucent response, but no alpha/opacity source channel was found.`

**Source**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_alpha_without_opacity_texture`**

- `Source material declares alpha but no opacity/alpha texture slot is present.`

**Source**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_base_texture_bound_as_emissive`**

- `Texture name/path looks like a base color texture but is routed through an emissive slot.`

**Source**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_base_texture_bound_as_normal`**

- `Texture name/path looks like a base color texture but is routed through a normal slot.`

**Source**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_emissive_scalar_no_texture`**

- `Source material has emissive scalar/color data but no emissive texture.`

**Source**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_legacy_fixed_function_workflow`**

- `Source material uses legacy fixed-function/scalar channels rather than glTF PBR workflow.`

**Source**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_material_response_texture_bound_as_base`**

- `Texture name/path looks like packed material response data but is routed through a base color slot.`

**Source**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_missing_base_color`**

- `Source material has no base-color texture in the package preview model.`

**Source**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_missing_emissive`**

- `Source material has no emissive texture or scalar hint.`

**Source**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_missing_metalness`**

- `Source material has no metalness texture or scalar hint; preview/export must use defaults or target response.`

**Source**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_missing_roughness`**

- `Source material has no roughness texture or scalar hint; preview/export must use defaults or target response.`

**Source**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_missing_roughness_metalness`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_missing_{channel}`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_packed_a_channel_technical`**

- `Source packed material texture alpha channel carries technical data, not visible opacity.`
- `Source texture alpha channel carries visible opacity evidence.`

**Source**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_spec_gloss_derived_material_channels`**

- `Specular/glossiness source channels will derive roughness/metalness for Crimson material masks.`

**Source**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_spec_gloss_texture_as_base_color`**

- `Specular/gloss texture appears to be used as base color; verify source workflow routing.`

**Source**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_spec_gloss_texture_bound_as_base`**

- `Texture name/path looks like specular-glossiness data but is routed through a base color slot.`

**Source**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_vertex_alpha_opacity`**

- `Source material has vertex alpha opacity data.`

**Source**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_vertex_color_present`**

- `Source material has vertex color data that can tint or replace base color.`

**Source**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`technical_slot_srgb_format`**

- `Technical/material slot uses sRGB format; packed scalar channels should be linear.`

**Source**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`texture_bound_to_visible_and_technical_roles`**

- `Same DDS is bound to visible color/emissive and technical material roles.`

**Source**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`texturelayer_kept_masked`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`native_preview_material_contract.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/native_preview_material_contract.py)

**`uncompressed_channel_order`**

- `Uncompressed DDS channel order detected: {channel_order.upper()}. Verify RGBA/BGRA expectations.`

**Source**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`visible_color_linear_format_review`**

- `Visible color DDS is not marked sRGB; verify intended color space.`

**Source**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`visible_color_technical_format`**

- `Visible color slot uses a scalar/vector technical DDS format.`

**Source**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

</details>

<a id="errors-independent"></a>

<details>
<summary><strong>Objets indépendants et preuves liées aux sauvegardes</strong></summary>

Ces diagnostics d'isolation et de preuve concernent les objets indépendants expérimentaux. Ils décrivent des fichiers partagés, dépendances ou preuves de session modifiées ou incomplètes ; ils ne démontrent pas la sûreté des sauvegardes. Restaurez une sélection cohérente de paquets et le reçu correspondant, conservez des sauvegardes vérifiées et suivez la récupération documentée. Ne modifiez pas un reçu pour masquer une divergence et ne retirez pas un objet d'une sauvegarde sur la seule base d'un code informatif.

**`:bindings`**

- `Retained provider bindings have not changed.`

**Source**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:environment`**

- `Executable, recorded runtime files, compiler and physical underlay remain the same.`

**Source**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:other-packages`**

- `Other selected package content and bindings remain the same.`

**Source**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:provider`**

- `Provider presence follows the intended experiment stage.`

**Source**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:restored-context`**

- `Restored package content, bindings, source contracts and prepared output match the baseline.`

**Source**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:same-absent-context`**

- `The prepared absent-provider context stayed the same.`

**Source**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:selected-files`**

- `Every explicitly selected save file exists in this copy.`

**Source**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`absent-load-input`**

- `The absent-provider load starts with the original selected save bytes.`

**Source**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`absent-load-no-save`**

- `The selected save bytes did not change during the reported load-only case.`

**Source**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`added-proposed-provider`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`baseline-provider`**

- `The baseline selects the provider virtually.`

**Source**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`borrowed-contribution-resources`**

- `Decoded contribution references still reach borrowed source resources.`

**Source**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`changed-proposed-context`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`changed-proposed-provider`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`existing-content-edits`**

- `The package intentionally owns assignments to existing game content.`

**Source**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`missing-proposed-provider`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`new-absent-save`**

- `The reported absent-provider save has different selected bytes; this alone does not prove a game write.`

**Source**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`no-new-item`**

- `The package does not define a new inventory item.`

**Source**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`package-dependency`**

- `The contribution depends on other packages with exact installation pins.`

**Source**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`restore-new-save-input`**

- `The restored-provider load starts with the newly written copy, not the original recovery save.`

**Source**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`restore-save-attempt-input`**

- `The restored-provider case retains the attempted-save bytes. A failed or unknown attempt does not establish a committed save.`

**Source**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`restored-load-no-save`**

- `The selected save bytes stayed unchanged during the restored-provider load-only case. Different bytes, including possible autosaves, leave this sequence inconsistent and unverified.`

**Source**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`shared-file-composition`**

- `This backend composes shared game files. Native independent registration and resource discovery are not proven.`

**Source**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`shared-integration`**

- `Acquisition changes add membership to existing shop or item-group records.`

**Source**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`unknown-proposed-context`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`unverified-resource-assessment`**

- `No final resource ownership assessment was captured.`

**Source**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`unverified-resource-boundaries`**

- `The resource graph lists unverified boundaries or a partial edge inventory.`

**Source**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

</details>

<a id="errors-capture"></a>

<details>
<summary><strong>Diagnostics de capture et de comparaison</strong></summary>

Ces identifiants viennent des outils de capture et de comparaison. Certains signalent une réussite ; d'autres une fenêtre, capture ou comparaison indisponible ou différente de la référence. Vérifiez fenêtre cible, focus, permissions de capture et conditions de référence identiques. Les écarts de couleur et luminosité sont des pistes de vérification, pas des corrections automatiques ni des preuves de fidélité au jeu. Conservez l'image d'origine et les détails.

**`capture_blocked`**

- `Start/load the game, then rerun capture or pass --launch-game when launch is intended.`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`client_to_screen_failed`**

- `Could not map game client point to screen.`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`comparison_unavailable`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`focus_failed`**

- `Game window did not have focus after prompt interaction.`
- `Game window did not have focus; skipped key {key_label}.`
- `Game window did not have focus; skipped window capture.`
- `Game window did not have focus; skipped {button_key} mouse click.`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`game_exe_missing`**

- `Crimson Desert executable is missing: {exe}`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`game_launch_failed`**

- `Could not launch Crimson Desert: {exc}`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`game_launch_requested`**

- `Launched Crimson Desert process.`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`game_window_not_found`**

- `No running Crimson Desert game window was found.`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`increase_masked_detail_contrast`**

- `Preview has weaker masked detail contrast than the reference; increase masked detail contrast before brightness hacks.`

**Source**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_masked_gold_strength`**

- `Reference contains gold that preview under-represents; raise masked gold strength or mask contrast.`

**Source**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_masked_green_strength`**

- `Reference contains green that preview under-represents; raise masked green strength or mask visibility.`

**Source**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_masked_silver_strength`**

- `Reference contains silver that preview under-represents; raise masked silver strength or neutral metal base visibility.`

**Source**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_preview_luma_or_source_brightness`**

- `Preview is darker than the reference; raise source brightness slightly or lift the neutral metal base/tone response.`

**Source**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_red_gem_or_emissive_strength`**

- `Reference contains red that preview under-represents; check gem base/emissive color and red channel handling.`

**Source**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_tint_or_mask_saturation`**

- `Preview is less saturated than the reference; increase tint strength or masked green/gold/silver layer visibility.`

**Source**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`key_send_failed`**

- `Could not send key {key_label} to game window.`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`key_sent`**

- `Sent key {key_label} to game window.`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`lower_roughness_or_raise_reflection`**

- `Preview lacks highlights; lower roughness or raise specular/environment reflection.`

**Source**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`missing_masked_details`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`mouse_click_sent`**

- `Sent {button_key} mouse click to game window.`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`mouse_move_failed`**

- `Could not move cursor inside game window.`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`raise_roughness_or_reduce_reflection`**

- `Preview has too many highlights; raise roughness or reduce specular/environment reflection.`

**Source**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`reduce_blue_gem_or_check_channel_swizzle`**

- `Preview has more blue than the reference; check gem base/emissive color and possible red/blue channel swizzle.`

**Source**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`reduce_preview_luma_or_source_brightness`**

- `Preview is brighter than the reference; lower source brightness or compress the metal base tone response.`

**Source**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`reduce_tint_or_mask_saturation`**

- `Preview is more saturated than the reference; reduce tint strength or masked layer saturation.`

**Source**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`source_missing`**

- [Fichiers ou ressources manquants](#errors-recovery-missing)
- `Source mod directory is missing: {source}`

**Source**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`too_bright`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_dark`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_dull`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_glossy`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_matte`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_saturated`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`unexpected_blue`**

- Le détail associé identifie la valeur ou dépendance en échec. Suivez les conseils de récupération de cette section.

**Source**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`unexpected_mod_name`**

- `Refusing to sync anything except TestRunSword.`

**Source**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`unsupported_mouse_button`**

- `Unsupported mouse button: {button}`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`unsupported_platform`**

- `In-game window capture is only available on Windows.`
- `Key send is only available on Windows.`
- `Mouse input is only available on Windows.`
- `Window capture is only available on Windows.`
- `Window interaction is only available on Windows.`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_capture_failed`**

- `Could not capture game window: {exc}`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_captured`**

- `Captured game client area.`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_interacted_for_keyboard_prompts`**

- `Focused game window and clicked inside client area.`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_rect_empty`**

- `Game client bounds were empty.`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_rect_failed`**

- `Could not read game client bounds.`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

</details>

<a id="error_messages_archive"></a>

### Messages d'erreur des archives

[Ouvrir la liste complète des messages](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/archive.txt)

<a id="error_messages_formats"></a>

### Messages d'erreur des formats de fichiers

[Ouvrir la liste complète des messages](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/formats.txt)

<a id="error_messages_mesh"></a>

### Messages d'erreur du maillage et de l'édition

[Ouvrir la liste complète des messages](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/mesh.txt)

<a id="error_messages_materials"></a>

### Messages d'erreur des matériaux

[Ouvrir la liste complète des messages](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/materials.txt)

<a id="error_messages_textures"></a>

### Messages d'erreur des textures

[Ouvrir la liste complète des messages](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/textures.txt)

<a id="error_messages_items"></a>

### Messages d'erreur de création d'objets

[Ouvrir la liste complète des messages](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/items.txt)

<a id="error_messages_placement"></a>

### Messages d'erreur du placement et de l'animation

[Ouvrir la liste complète des messages](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/placement.txt)

<a id="error_messages_packages"></a>

### Messages d'erreur des paquets et de la récupération

[Ouvrir la liste complète des messages](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/packages.txt)

<a id="error_messages_independent"></a>

### Messages d'erreur des objets indépendants et du chargeur

[Ouvrir la liste complète des messages](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/independent.txt)

<a id="error_messages_translations"></a>

### Messages d'erreur de traduction et de fournisseurs

[Ouvrir la liste complète des messages](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/translations.txt)

<a id="error_messages_settings"></a>

### Messages d'erreur des réglages et du démarrage

[Ouvrir la liste complète des messages](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/settings.txt)

<a id="error_messages_capture"></a>

### Messages d'erreur de capture et de recherche

[Ouvrir la liste complète des messages](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/capture.txt)

<a id="error_messages_other"></a>

### Autres messages d'erreur de l'application

[Ouvrir la liste complète des messages](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/other.txt)

<a id="external_errors"></a>

### Erreurs Windows et des outils externes

Conservez le message complet, le nom de l'outil, l'opération et l'espace de noms de l'erreur. Erreur Windows, statut HTTP, HRESULT, statut natif et code de sortie de processus sont des systèmes distincts. Le même nombre décimal peut avoir des sens différents ; un code de sortie 1 ou 2 ne suffit pas à identifier un échec CDMW.

Pour les erreurs de fichiers Windows, 2 ou 3 désigne généralement un fichier ou chemin absent ; 5 un accès refusé ; 32 ou 33 un conflit de partage ou de verrouillage ; 112 un disque plein ; 123 ou 206 un nom invalide ou trop long. Vérifiez le chemin et l'action signalés. Ces significations concernent les numéros d'erreur Win32, pas les codes de sortie arbitraires des processus.

Les erreurs de chargement Windows 126, 127 ou 193 peuvent indiquer une dépendance absente, un point d'entrée manquant ou un exécutable incompatible. Le programme nommé peut exister alors qu'une dépendance manque. Restaurez la distribution complète correspondante et examinez les détails de démarrage de l'utilitaire.

Un processus terminé avec NTSTATUS 0xC0000005 a subi une violation d'accès ; 0xC000007B indique un format binaire invalide ; 0xC0000135 une DLL manquante ; 0xC0000142 un échec d'initialisation de DLL. Le journal peut afficher la même valeur 32 bits sous forme décimale signée. Conservez le journal de plantage et la version : ces valeurs identifient une classe d'échec, pas le fichier responsable ni un remède garanti.

Pour NCNN, chaiNNer, Blender, OpenImageIO, les convertisseurs audio et les autres outils externes, conservez la version de l'exécutable, l'étape de commande, le statut de sortie et la sortie d'erreur standard. Vérifiez le modèle, le format d'entrée, le chemin de sortie et les exigences propres à l'outil. CDMW ne peut pas donner un sens universel à tous les messages d'un autre programme.

Pour les échecs HTTP ou de fournisseurs d'IA, conservez le statut et le type d'erreur du fournisseur. Authentification, limites de débit, modèles indisponibles, requêtes mal formées et pannes serveur demandent des solutions différentes. Consultez la documentation actuelle du fournisseur et ses consignes de nouvel essai. Ne publiez pas d'identifiants et ne supposez pas que répéter une requête invalide la corrigera.

Si aucun code ou détail utile n'apparaît, utilisez Signaler un problème et joignez le rapport de diagnostic vérifié. Précisez ce que vous avez cliqué, le type d'entrée, le résultat attendu et si un original inchangé échoue aussi. L'absence de code ne signifie pas que l'opération a réussi.

[Référence des erreurs système Windows](https://learn.microsoft.com/en-us/windows/win32/debug/system-error-codes--0-499-) · [Référence NTSTATUS de Windows](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-erref/596a1078-e883-4972-9bbc-49e60bebca55)

<a id="errors-recovery"></a>

<details>
<summary><strong>Guide de résolution des messages</strong></summary>

<a id="errors-recovery-preview"></a>

#### Aperçu de secours en octets bruts

Ouvrez Détails et copiez la ligne complète Decoded preview failed, le chemin d’archive sélectionné et le paquet. Indiquez la version de CDMW et l’action dans votre rapport. Les chaînes extraites des octets stockés n’identifient pas la cause et ne prouvent pas que le fichier est endommagé. La limite de 128 KB s’applique à la recherche de texte, pas au fichier. Consultez l’erreur sous-jacente avant de choisir une solution.

</details>

<a id="errors-recovery-missing"></a>

<details>
<summary><strong>Fichiers ou ressources manquants</strong></summary>

Un fichier ou dossier source n'existe plus. Vérifiez le chemin configuré et relancez l'analyse.

</details>

<a id="errors-recovery-helper"></a>

<details>
<summary><strong>Utilitaires manquants ou incompatibles</strong></summary>

Un utilitaire, une bibliothèque ou un environnement requis manque, est bloqué ou provient d'une autre compilation. Utilisez une distribution CDMW complète et correspondante, puis vérifiez le chemin de l'exécutable indiqué. Conservez sa sortie d'erreur ; ne téléchargez pas de DLL isolées sur des sites sans rapport.

</details>

<a id="errors-recovery-permission"></a>

<details>
<summary><strong>Accès refusé</strong></summary>

Le système d'exploitation a refusé l'accès au fichier. Vérifiez les autorisations du dossier et la protection du fichier.

</details>

<a id="errors-recovery-locked"></a>

<details>
<summary><strong>Fichiers en cours d&#x27;utilisation</strong></summary>

Un autre processus verrouille le fichier de manière incompatible. Fermez l'opération concurrente puis réessayez.

</details>

<a id="errors-recovery-space"></a>

<details>
<summary><strong>Espace disque et mémoire</strong></summary>

L'opération n'a pas pu obtenir assez d'espace disque ou de mémoire. Vérifiez les lecteurs de sortie et temporaires, fermez les tâches inutiles et réduisez la taille de l'entrée. Préservez les fichiers de récupération ; relever une limite de sécurité ne corrige pas la cause.

</details>

<a id="errors-recovery-timeout"></a>

<details>
<summary><strong>Délais dépassés</strong></summary>

L'opération du moteur a dépassé son délai. Examinez la dernière étape et réessayez après correction de la cause.

</details>

<a id="errors-recovery-cancelled"></a>

<details>
<summary><strong>Opérations annulées</strong></summary>

L'opération a été annulée ou son propriétaire fermé. Une annulation ne prouve pas que l'entrée est corrompue. Conservez le dernier travail accepté et examinez la sortie ou le rapport de récupération avant de recommencer.

</details>

<a id="errors-recovery-unsupported"></a>

<details>
<summary><strong>Opérations non prises en charge</strong></summary>

Le moteur ne prend pas en charge l'opération ou l'entrée demandée. Utilisez une voie compatible.

</details>

<a id="errors-recovery-format"></a>

<details>
<summary><strong>Données de fichier invalides ou incomplètes</strong></summary>

Le lecteur a trouvé un en-tête, un encodage ou une structure inattendus, ou des données incomplètes. Confirmez le type de fichier et les fichiers associés correspondants, puis essayez un original inchangé ou réexportez avec des réglages pris en charge. Une erreur d'analyse ne prouve pas à elle seule que l'installation du jeu est corrompue.

</details>

<a id="errors-recovery-input"></a>

<details>
<summary><strong>Valeurs ou sélections invalides</strong></summary>

Une valeur, une sélection ou une relation requise ne respecte pas les règles de l'outil. Corrigez le champ, la plage, l'objet ou la dépendance indiqué, puis recréez le plan ou le rapport de validation. Reprenez les identifiants des données sources correspondantes sans en inventer.

</details>

<a id="errors-recovery-limits"></a>

<details>
<summary><strong>Limites des ressources et des formats</strong></summary>

L'entrée dépasse une limite de taille, de nombre, d'indice ou de ressources. Réduisez la sélection concernée ou exportez en parties prises en charge. Une limite du format peut imposer un autre flux de travail ; ne retirez pas la protection et ne forcez pas un résultat tronqué.

</details>

<a id="errors-recovery-empty"></a>

<details>
<summary><strong>Aucun élément à traiter</strong></summary>

L'opération ne dispose d'aucune entrée, sélection, correspondance ou modification en attente exploitable. Vérifiez filtres et chemins, chargez les données requises et sélectionnez le contenu voulu. Une sortie vide ne prouve pas la réussite d'un export ou d'une installation.

</details>

<a id="errors-recovery-conflict"></a>

<details>
<summary><strong>Sortie existante ou conflictuelle</strong></summary>

La destination existe déjà ou entre en conflit avec un autre paquet ou une autre opération. Examinez-la et choisissez un nom de sortie distinct ou le remplacement explicite prévu par l'outil. Ne supprimez pas de fichiers inconnus et ne combinez pas de mods qui se chevauchent pour faire disparaître l'avertissement.

</details>

<a id="errors-recovery-stale"></a>

<details>
<summary><strong>État modifié ou périmé</strong></summary>

La source, la sélection, la révision ou le résultat ne correspond plus à l'opération active. Actualisez depuis la source actuelle et recommencez la sélection ou la validation. Conservez le travail accepté ; une ancienne réponse peut être ignorée volontairement plutôt qu'appliquée à des modifications plus récentes.

</details>

<a id="errors-recovery-integrity"></a>

<details>
<summary><strong>Contrôles d&#x27;intégrité et d&#x27;identité</strong></summary>

Les octets, l'empreinte, la signature ou l'identité de la source ne correspondent pas à l'entrée ou à la sortie attendue. Conservez les originaux et le rapport d'échec, restaurez les fichiers associés correspondants et cessez les écritures répétées. Ne modifiez pas un manifeste ou un reçu pour masquer l'écart.

</details>

<a id="errors-recovery-recovery"></a>

<details>
<summary><strong>Refus de sécurité et de récupération</strong></summary>

L'opération ne peut pas établir qu'une écriture, un retour arrière ou une restauration est sûr. Conservez sauvegardes et reçus, examinez le rapport de récupération et suivez la procédure documentée pour cette cible précise. Ne contournez pas la confirmation et ne retirez pas les données de récupération.

</details>

<a id="errors-recovery-gpu"></a>

<details>
<summary><strong>Échecs graphiques et de rendu</strong></summary>

Le moteur de rendu n'a pas pu créer ou utiliser un périphérique, une surface, un shader ou une texture. Conservez le travail accepté, vérifiez le moteur graphique indiqué et le pilote pris en charge, puis rouvrez l'aperçu. Signalez les pertes de périphérique ou plantages répétés avec le journal natif ; un aperçu vide ne prouve pas que la ressource est vide.

</details>

<a id="errors-recovery-network"></a>

<details>
<summary><strong>Échecs du réseau et des fournisseurs</strong></summary>

Un service distant n'a pas pu être joint ou a renvoyé une réponse d'échec. Vérifiez la connexion, le service configuré et son état, puis réessayez après le délai indiqué. Conservez le statut HTTP et les détails de réponse, mais retirez les identifiants avant de partager un rapport.

</details>

<a id="errors-recovery-authentication"></a>

<details>
<summary><strong>Identifiants, autorisations et quotas</strong></summary>

Le service externe a refusé les identifiants, l'accès ou les limites d'utilisation. Vérifiez le fournisseur choisi, les droits du compte et le quota disponible. N'incluez jamais de clés API, d'en-têtes d'autorisation ni de jetons privés dans un rapport.

</details>

<a id="errors-recovery-configuration"></a>

<details>
<summary><strong>Réglages, schémas et versions</strong></summary>

Les réglages, le schéma du document ou le protocole ne correspondent pas à cette compilation. Utilisez des versions correspondantes de l'application et des utilitaires, vérifiez le réglage indiqué et rouvrez ou réexportez au format pris en charge. Conservez la configuration d'origine avant de la modifier.

</details>

<a id="errors-recovery-write"></a>

<details>
<summary><strong>Échecs de sortie et de publication</strong></summary>

L'écriture, la validation ou la publication de la sortie a échoué. Vérifiez destination, espace libre, autorisations et rapport complet. Un fichier préparé n'est pas forcément une sortie terminée ; vérifiez le chemin final avant de réessayer, remplacer ou installer quoi que ce soit.

</details>

<a id="errors-recovery-internal"></a>

<details>
<summary><strong>Échecs inattendus ou transmis</strong></summary>

Le composant s'est arrêté ou a transmis une erreur dont la cause exacte figure dans les détails joints. Notez l'action, le message complet, la version de l'application/utilitaire et une entrée reproductible. Rouvrez le dernier travail accepté ; signalez les échecs répétés au lieu de forcer l'opération.

</details>

[↑ Contenu](#contents)

---

<a id="guide-contributing"></a>

## Contribuer

<a id="contributing"></a>

1. Consultez le guide de contribution du dépôt pour les exigences de développement et les règles de signalement.

- Décrivez la tâche, le résultat attendu et un exemple reproductible.

1. Limitez les modifications au sujet traité et exécutez les vérifications du comportement concerné.

- Distinguez vérifications du code source, du paquet, de l'aperçu et du jeu.

1. Gardez l’aide et le Wiki GitHub alignés dans les 14 langues dès que l’un des deux est modifié.

- Avant l’export, comparez le dernier Wiki publié avec la source commune de documentation et reportez dans l’aide et ses traductions les corrections présentes uniquement sur GitHub.
- Régénérez et vérifiez tous les guides et références de diagnostic, puis contrôlez le Wiki publié après une mise à jour autorisée.
- Les exécutables existants conservent l’aide intégrée lors de leur compilation jusqu’à leur recompilation.

1. Conservez les résultats détaillés sur les formats dans la référence publique de recherche et les contrats exacts dans la documentation du composant responsable.

> [!NOTE]
> N'incluez pas de ressources du jeu, d'archives extraites, de diagnostics privés ni de sorties de compilation dans les contributions.

- Les signalements sensibles suivent la politique de sécurité.

- [Contribuer](https://github.com/Ratty123/CDMW-Full/blob/main/CONTRIBUTING.md)
- [Compiler depuis les sources](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#build-from-source)
- [Tests](https://github.com/Ratty123/CDMW-Full/blob/main/tests/README.md)
- [Sécurité](https://github.com/Ratty123/CDMW-Full/blob/main/SECURITY.md)

[↑ Contenu](#contents)

---

CDMW `0.12.0-alpha.2` · `611e4beabf02`
