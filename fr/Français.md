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
- [Mouvement et combat](#guide-placement-and-animations)
- [Vitesse & prefabs (déplacé)](#guide-speed-and-prefabs)
- [Audio & voix off](#guide-audio-and-voiceover)
- [Morphologie et ajustement](#guide-morph-and-refit)
- [Blender Bridge](#guide-blender-bridge)
- [Textures](#guide-textures)

**Utilitaires**

- [Gestion des mods](#guide-mod-management)
- [Projets et conflits](#guide-projects-and-conflicts)
- [Objets indépendants](#guide-independent-item-packages)
- [Traductions / Recherche de texte](#guide-translations-and-text-search)
- [Explorateur de formats / Recherche](#guide-formats-and-research)

**Aide**

- [Profil et paramètres](#guide-settings-and-profiles)
- [Connexions IA (MCP)](#guide-ai-connections)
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

[Liste de contrôle de première exécution](#guide-getting-started) · [Créer un nouvel objet](#guide-create-new-item) · [Éditeur de maillage](#guide-mesh-editor)

<a id="overview"></a>

### Aperçu

| Zone | Outils |
| --- | --- |
| Actifs | [Créer un nouvel objet](#new_item_studio), [Navigateur d'archives](#archive_browser), [Bibliothèque de modèles](#model_library), et [Créateur d'icônes](#icon_creator) |
| Création | [Éditeur de maillage](#mesh_editor), [Mouvement et combat](#placement_studio), [Audio & voix off](#audio_studio), [Morphologie et ajustement](#morph_refit), [Blender Bridge](#blender_bridge), et [Textures](#workflow_overview) |
| Utilitaires | [Gestion des mods](#mod_management), [Projets et conflits](#projects_conflicts), [Explorateur de formats](#format_explorer), [Traductions](#translation_studio), [Recherche](#research), et [Recherche de texte](#text_search) |

- Lors d'une première exécution, suivez les instructions suivantes : [Liste de contrôle de première exécution](#first_run_checklist).
- L’application s’ouvre dans l’Espace de travail compact.

**Aide > Documentation** ouvre le manuel du wiki GitHub dans la langue de votre interface.

> [!NOTE]
> Si CDMW ne parvient pas à ouvrir un navigateur, il ouvre le manuel intégré.

- **Palette de commandes** s’ouvre avec Ctrl+Maj+P depuis l’application ou la vue 3D de l’Éditeur de maillage.
- Recherchez les commandes de l’outil actuel ou de l’application.
- Les commandes récentes figurent en premier, avec leurs raccourcis.
- Les commandes indisponibles indiquent pourquoi.
- Dans l’Éditeur de maillage, elles agissent sur l’onglet visible.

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
- CDMW n'écrit jamais dans les archives du jeu : l'extraction et l'aperçu ne font que les lire, et ce que vous créez est écrit sous forme de mod.

- CDMW n'écrit jamais dans le dossier du jeu.
- Un dossier de sortie, de build ou de mod que vous choisissez dedans, dans un dossier DLC du jeu ou dans toute autre installation de Crimson Desert est refusé avant que quoi que ce soit soit écrit, et le message nomme le dossier.

1. Choisissez un dossier hors du jeu ; un gestionnaire de mods installe le mod.

- Seuls Restaurer la sauvegarde... et Retirer ce qu'un ancien CDMW a installé... dans Parcourir les archives y écrivent, pour remettre ou retirer ce qu'un ancien CDMW a changé.
- Si vous changez le dossier du jeu pendant que CDMW tourne, le précédent reste protégé jusqu'à la fermeture de CDMW.

> [!NOTE]
> **Effacer la racine** et **Effacer les racines du flux de travail** refusent aussi tout dossier contenant une installation du jeu.

Si vous n'êtes pas sûr de ce qu'est un fichier, classez-le ou inspectez-le dans Recherche avant d'attribuer un profil de flux de travail agressif.

[↑ Contenu](#contents)

---

<a id="guide-getting-started"></a>

## Liste de contrôle de première exécution

<a id="first_run_checklist"></a>

1. Dans **Paramètres > Apparence**, choisissez la langue et le thème partagé souhaités.
1. Dans **Paramètres > Configuration**, exécutez **Initialiser l'espace de travail** si vous souhaitez que l’application crée ses dossiers de travail habituels, puis vérifiez l’état des composants auxiliaires inclus et facultatifs.
1. Dans **Paramètres > Chemins > Emplacements des archives**, définissez **Jeu / Paquet** sur le dossier Crimson Desert ou la racine des paquets avant la première analyse du Navigateur d’archives.
1. Commencez dans le **Navigateur d'archives** par une exploration en lecture seule : analysez, filtrez, prévisualisez, inspectez les liens de familles de ressources et extrayez un petit échantillon avant d’ouvrir un outil de création.
1. Utilisez l’ [Index de la documentation](#guide-tools-and-navigation) ou recherchez un outil.
1. Dans **Textures > Agrandir**, définissez **Racine DDS d'origine**, **Racine PNG**, et **Racine de sortie**. Utilisez d’abord **Désactivé** puis un **Real-ESRGAN NCNN** ou **chaiNNer** configuré.
1. Laissez activées la politique de texture privilégiant la préservation et les règles automatiques, prévisualisez le plan, puis testez un petit lot filtré avant de l’élargir.
1. Choisissez des dossiers de sortie en dehors du dossier du jeu. Activez et montez les mods terminés dans DMM.
1. Une fois la configuration stable, exportez depuis **Paramètres > Général** un profil de l’application afin de pouvoir restaurer ensemble les chemins, les préférences, la langue et la disposition.

Si quelque chose échoue, ouvrez [Dépannage et limites](#troubleshooting) et vérifiez le Live Log avant de modifier plusieurs paramètres à la fois.

#### Références

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#install)

[↑ Contenu](#contents)

---

<a id="guide-tools-and-navigation"></a>

## Index de la documentation

| Nom | Chemin |
|---|---|
| [Parcourir les archives](#guide-archive-browser) | Actifs > Parcourir les archives |
| [Créer un nouvel objet](#guide-create-new-item) | Actifs > Créer un nouvel objet |
| [Bibliothèque de modèles](#guide-model-library) | Actifs > Bibliothèque de modèles |
| [Icônes d’objets](#guide-item-icons) | Actifs > Icônes d’objets |
| [Éditeur de maillage](#guide-mesh-editor) | Création > Éditeur de maillage |
| [Brouillons et mods](#guide-mesh-editor) | Création > **Brouillons et mods** |
| [Mouvement et combat](#guide-placement-and-animations) | Création > Mouvement et combat |
| [Audio & voix off](#guide-audio-and-voiceover) | Création > Audio & voix off |
| [Textures](#guide-textures) | Création > Textures |
| [Gestion des mods](#guide-mod-management) | Utilitaires > Gestion des mods |
| [Inspecter les formats de fichier](#guide-formats-and-research) | Utilitaires > Inspecter les formats de fichier |
| [Modifier les traductions](#guide-translations-and-text-search) | Utilitaires > **Modifier** les traductions |
| [Recherche de ressources](#guide-formats-and-research) | Utilitaires > Recherche de ressources |
| [Rechercher du texte dans les fichiers](#guide-translations-and-text-search) | Utilitaires > Rechercher du texte dans les fichiers |

[↑ Contenu](#contents)

---

<a id="guide-faq"></a>

## FAQ

<a id="faq"></a>

##### Dois-je utiliser Éditeur de maillage ou Créer un nouvel objet ?

Utilisez Éditeur de maillage pour modifier un modèle existant du jeu. Utilisez Créer un nouvel objet pour créer un objet distinct avec sa propre identité, son apparence et un moyen de l'obtenir ; son modèle importé peut être ouvert dans Éditeur de maillage.

### [Éditeur de maillage](#mesh_editor)

##### Terminer l'édition du maillage installe-t-il mes modifications ?

Pour un modèle ouvert depuis Navigateur d'archives, **Terminer l'édition du maillage** valide la modification et enregistre un brouillon. Utilisez **Créer un mod** pour écrire le mod, puis activez-le et montez-le dans DMM. **Édition libre** possède son propre export de paquet.

##### Pourquoi une pièce masquée figure-t-elle encore dans l'export ?

**Vue** masque uniquement la pièce dans l'aperçu. Pour un modèle de jeu compatible, excluez-la de l'export avec **Mod** ou **Inclure**, puis vérifiez **Aperçu de la sortie**. Dans Créer un nouvel objet, décochez le composant entier ou supprimez les faces indésirables.

##### Comment reprendre une modification de maillage enregistrée ?

Ouvrez **Brouillons et mods** et choisissez **Continuer l'édition** sur le brouillon ou le mod créé. Les modifications encore ouvertes dans l'éditeur sont conservées jusqu'à ce que vous les terminiez ou les abandonniez, et le brouillon garde son historique Annuler.

##### Puis-je modifier un modèle dans Blender et le réimporter ?

Utilisez Exporter… pour enregistrer un GLB, FBX ou OBJ avec ses fichiers compagnons, puis **Ouvrir le paquet dans CDMW...** pour le réimporter. Gardez les fichiers compagnons ensemble. Le retour exact exige des identités de sommets et d'articulations stables ; modifier la topologie peut l'empêcher.

##### Quelle option de poids choisir à l'importation dans Éditeur de maillage ?

**Conserver les poids importés** exige le rig du jeu correspondant au modèle. **Réduire à six influences** réduit les poids compatibles à la limite du jeu. **Déplacer vers les os parents** conserve les poids des os que le modèle d’origine n’utilise pas en les déplaçant vers un os parent. **Transfert depuis l'original** copie les poids de la surface d'origine ; vérifiez le résultat dans **Armature et poids**.

##### Quels réglages d'export de Blender permettent de renvoyer un maillage ?

Exportez en glTF 2.0 limité à Selected Objects, avec Data > Mesh > Attributes coché, Use Vertex Color réglé sur Active et Include All Bone Influences coché. Enregistrez par-dessus le GLB exporté, à côté de son fichier associé .meta.json, puis choisissez **Ouvrir le paquet dans CDMW...**. Toutes les étapes figurent dans Aller-retour avec Blender, dans l'Éditeur de maillage.

##### Pourquoi CDMW refuse-t-il mon maillage venant de Blender ?

Ses sommets ne correspondent plus à l'export : des sommets ont été ajoutés ou supprimés, un modificateur a changé la topologie, les ID de sommet n'ont pas été exportés, ou le fichier est revenu dans un autre format. Le message nomme la pièce. Annulez ce changement, ou utilisez Importer un remplacement… pour une nouvelle forme.

##### Pourquoi mon modèle importé brille-t-il comme un miroir ?

Avec **Matériaux et textures importés**, la surface provient de la carte ou de la valeur de rugosité du modèle, sinon de la pièce du jeu qu'il remplace. Une rugosité proche de 0 % brille comme un miroir ; augmentez la Rugosité pour un rendu plus mat.

### [Créer un nouvel objet](#new_item_studio)

##### Comment choisir un modèle de base pour un nouvel objet ?

Commencez par la même famille d'équipement et testez d'abord son modèle d'origine avec une seule boutique. Le modèle de base fournit le comportement en jeu et les dépendances, sans ajuster automatiquement toute forme importée.

##### Pourquoi mes poids de skinning importés sont-ils refusés ?

**Conserver les poids importés** exige le squelette propre au modèle de base, avec ses os au repos inchangés. Obtenez ce rig avec **Exporter l'armature en GLB…**, ou importez avec **Transférer depuis le modèle** pour copier ses poids. Vérifiez ensuite l'ajustement.

##### Comment récupérer les modifications de Éditeur de maillage dans mon nouvel objet ?

Choisissez **Terminer et revenir à Créer un nouvel objet**. CDMW accepte la modification et réapplique le placement s'il avait déjà été appliqué. Si la modification reste ouverte, terminez-la, puis choisissez **Utiliser les modifications de l’Éditeur de maillage** dans Créer un nouvel objet.

##### Pourquoi Construire le plan signale-t-il des modifications non appliquées ?

Choisissez **Appliquer le placement** après avoir modifié le modèle importé ou son placement, puis recréez le plan. Appliquez aussi les modifications d'effets en attente. Sélectionnez chaque composant modifié pour vérifier son état ; **Construire le plan** n'applique pas ces modifications à votre place.

##### Comment exporter un nouvel objet et le trouver en jeu ?

Choisissez une boutique, une recette ou une récompense dans **Répartition**. Exportez un dossier de mod DMM, ou envoyez un paquet .cdmw via **Envoyer vers DMM** dans Gestion des mods. Activez le mod et son éventuelle entrée d'enregistrement des objets, puis montez-le dans DMM ; l'objet n'est pas ajouté directement à votre inventaire.

##### Peut être porté par et les références d'ajustement adaptent-ils automatiquement mon modèle ?

Non. Peut être porté par change qui peut équiper l'objet. Une référence d'ajustement est un guide visuel uniquement et n'est pas incluse dans l'export. Ajustez votre propre modèle et testez-le en jeu ; l'ajustement automatique et la compatibilité ne sont pas vérifiés.

##### Pourquoi manque-t-il de la peau après avoir raccourci un vêtement ?

Dans **Corps en dessous**, conservez le corps ou les couches de vêtements que le composant sélectionné ne doit plus découper. Utilisez un dossier de mod DMM ; les paquets .cdmw ne peuvent pas contenir ces changements. D'autres objets équipés peuvent encore masquer ces couches : vérifiez en jeu.

##### Pourquoi le tissu peint ne bouge-t-il pas dans l'aperçu ?

Créer un nouvel objet ne simule pas le mouvement du tissu. Gardez **Tissu / physique de référence** activé pour un modèle importé avec de la peinture de tissu, appliquez le placement et examinez les avertissements. Le tissu peint et les guides générés sont expérimentaux et n'ont pas été vérifiés en jeu.

##### Pourquoi mon objet importé est-il minuscule, énorme ou mal orienté ?

Les armures et vêtements sont placés exactement tels qu'exportés : exportez-les donc debout, droits dans le repère corporel du jeu, de préférence sur l'armature obtenue avec **Exporter l'armature en GLB…**. **Adapter au modèle de référence** met le modèle à l'échelle, le tourne et le déplace sur le modèle de référence, et **Réinitialiser la rotation** annule la rotation. Pour les armes, utilisez **Rotation rapide** et les valeurs de placement. Choisissez ensuite **Appliquer le placement**.

##### Puis-je importer du FBX ?

Oui. CDMW convertit le FBX avec Blender ; il demande donc blender.exe la première fois. GLB est le meilleur choix pour les modèles avec armature.

##### Que faire si mon modèle a trop de sommets ?

Chaque section de maillage est limitée à 65 535 sommets. Réduisez le modèle dans Blender avant de l'importer, par exemple avec Decimate.

### [Textures](#workflow_overview)

##### Dois-je installer un convertisseur DDS ?

Non. Le fichier cd-texture-dx.exe fourni assure la conversion et la reconstruction DDS. Les aperçus GPU pris en charge lisent directement les DDS ; les autres utilisent toujours le convertisseur.

##### Dois-je mettre à l'échelle chaque texture ?

Non. Commencez par des couleurs visibles, une interface utilisateur ou des textures émissives. Les normales, les masques compressés, les vecteurs, les cartes de hauteur et les cartes de déplacement doivent généralement rester préservés en premier, sauf si vous connaissez la famille.

##### Quand dois-je utiliser Remplaceur de texture ?

Utilisez-le pour des remplacements PNG/DDS modifiés ponctuels. Utilisez Texture Workflow pour la reconstruction par lots ou la mise à niveau par lots d'une arborescence DDS libre.

##### Quel est le premier backend le plus sûr ?

Utilisez **Désactivé** d'abord pour prouver les chemins et le comportement de reconstruction DDS. Ensuite, testez directement **Real-ESRGAN NCNN** ou une extraction connue **chaiNNer** chaîne sur un petit sous-ensemble.

##### Pourquoi la luminosité ou les détails de sortie ont-ils changé ?

Amélioration des modèles et des modes de correction peuvent modifier la luminance, le contraste, l'alpha ou les détails. Comparez avec l'original, testez un modèle différent, réduisez les paramètres agressifs ou essayez la correction Source Match pour les textures visibles.

### Général

##### Une application d’IA peut-elle faire des mods pour moi ?

Une application d’IA peut travailler dans les outils de CDMW pendant que vous regardez, mais c’est une aide, pas un créateur de mods : vérifiez chaque changement avant de construire et testez vous-même le mod en jeu. Voir [Connexions IA (MCP)](#ai_connections).

##### Le correctif de l'application peut-il être archivé directement ?

CDMW construit des mods pour DMM. La navigation, l’aperçu et l’extraction lisent seulement les archives du jeu.

##### Où sont stockés les paramètres ?

Le fichier de configuration et le cache sont stockés à côté de l'exécutable ou de l'extraction de la source locale. Voir [Paramètres, fichiers et dépendances](#settings_files).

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

- **Navigateur d'archives** analyse et parcourt les archives de Crimson Desert en vue plate ou arborescente.

1. Prévisualisez et extrayez des fichiers ou enregistrez les modifications prises en charge sous forme de mods DMM non empaquetés.

> [!WARNING]
> - **Remarque sur la première analyse :** définissez **Paramètres > Chemins > Emplacements d'archives > Jeu/Paquet** d'abord.
> - L’indexation globale facultative des fichiers associés peut prendre beaucoup de temps, car elle lit de nombreux fichiers associés de matériaux pour créer des connexions de texture inversée.
> - Si vous l'activez, laissez-le se terminer ; le nombre de travailleurs et le comportement du cache sont configurés dans **Paramètres > Performances**.

- L’analyse du dossier du jeu ignore par défaut bin64 (y compris BSX, CDAL, dmm, CrimsonFastLoad et .CrimsonModsCache) ainsi que les dossiers de premier niveau BSX, CDAL, CrimsonFastLoad, dmm et .CrimsonModsCache.
- Les listes d’exclusion personnalisées enregistrées restent inchangées.
- Pour exclure manuellement un chargeur de mods ou un dossier de vidage, ajoutez bin64 ou ce dossier dans **Paramètres** > Chemins > Dossiers ignorés, puis rechargez ou actualisez les archives.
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
| Mouvement et combat | Placement de l’équipement, animation et revue du combat. | Ouvrez l'espace de travail dédié depuis Création. Les fichiers de physique HKX s'ouvrent dans l'Éditeur de physique HKX depuis le menu Outils ou le menu contextuel du fichier. |

- Analysez les racines des paquets et mettez en cache l'index d'archive découvert localement.
- Filtrer par chemin, paquet, dossier, rôle probable, taille et prévisualisation, puis basculer entre la navigation plate et arborescente si nécessaire.
- Utilisez l’ **État** colonne pour comprendre les doublons des gestionnaires de mods tels que DMM : les lignes de mod actives remplacent les originales, les lignes ombrées sont présentes mais pas la charge utile active, et les lignes ajoutées par le mod n'ont pas d'équivalent original.
- Aperçu des DDS/images pris en charge, des fichiers de type texte, des ressources structurées telles que `.app_xml`, `.prefabdata_xml`, `.prefab`, `.levelinfo`, `.palevel`, `.roadsector`, `.road`, `.nav`, `.pabc`, `.pabv`, `.pabgb`, `.pabgh`, résumés HKX/Havok, audio/vidéo et éléments de modèle tels que `.pam`, `.pamlod`, et `.pac`.
- Extraire le contenu sélectionné ou filtré vers des dossiers libres.
- Utilisez **Recherche d’objets** quand un nom/une catégorie/une icône est un meilleur point de départ qu'un chemin brut ; Les catégories d'armures et d'équipements équestres sont déduites des noms d'objets, des identifiants et des métadonnées du jeu lorsque cela est possible.
- Dans la recherche d’objets, sélectionnez Navires pour parcourir les équipements, plans et matériaux de navires. Cochez Objets du DLC uniquement pour afficher les nouveaux objets de chaque catégorie ; les objets du jeu de base modifiés par le DLC sont exclus. Les nombres affichés par catégorie suivent cette case et le filtre est conservé à la réouverture. Effacer le réinitialise.
- « Masquer les objets non équipables » vérifie les avertissements, les équipements de test ou cachés et les modèles de joueur. Choisissez « Armures masculines » ou « Armures féminines » selon le modèle. Les pièces communes figurent dans les deux listes. « Toutes les armures » inclut les cas incertains. L’utilisation en jeu reste à vérifier. « Effacer » réinitialise ces filtres.
- Les engrenages de l’Abysse à sertir se trouvent dans Progression / Reward, sous Skill ou Stat. Les indications d’emplacement d’équipement ne classent pas ces objets parmi les armures.
- Utilisez **Recherche de corps et visages** pour parcourir les modèles et variantes, y compris les créatures et montures, avec des miniatures et un aperçu interactif indépendant.
- Utilisez **Recherche de PNJ** pour trouver un PNJ par nom ou ID et lister chaque pièce que liste son fichier d'apparence : armure, corps, tête et cheveux, chacune avec son fichier `.pac` .
- Inspectez les textures du modèle référencé, exportez les maillages pris en charge au format OBJ/FBX avec les dépendances, ou ouvrez-en un directement dans Éditeur de maillage. Le remplacement/l'aperçu d'importation, l'échange, l'édition de matériaux et les transferts d'outils de texture ne sont pas des actions de maillage Navigateur d'archives.
- Utilisez [Mouvement et combat](#placement_studio) pour examiner le placement d’équipement pris en charge, les sockets, les remplacements d’animation et les événements de combat d’un mouvement.
- Utilisez [Inspecteur de prefab](#prefab_inspector) pour modifier ce qui compose un prefab et l’enregistrer comme mod.
- Inspecter et extraire des entrées DDS sans les modifier ici.
- Restaurer la sauvegarde... remet en place les fichiers d’archive qu’une ancienne version de CDMW a modifiés dans le jeu, à partir de la sauvegarde qu’elle avait créée. L’outil demande confirmation avant d’écrire et ne restaure que les fichiers de cette sauvegarde. CDMW ne modifie plus les archives du jeu ; tout ce qu’il crée est un mod. Il ne réécrit un fichier qu’à l’intérieur du dossier du jeu défini dans CDMW ; une sauvegarde faite pour un autre dossier du jeu est refusée avant toute écriture, et le message nomme le fichier.
- Retirer ce qu'un ancien CDMW a installé... retire les overlays et le chargeur de jeu que CDMW jusqu’à 0.11.0-alpha.31 pouvait installer dans le dossier du jeu. Il vérifie d’abord et liste chaque dossier, fichier et entrée qu’il va retirer ; il ne retire que ce dont il peut prouver que CDMW l’a mis là, et liste tout le reste comme n’appartenant pas à CDMW. Votre chargeur ASI et vos sauvegardes de parties sont conservés, et les numéros d’objets qu’utilise **Envoyer vers DMM** sont d’abord reportés dans le dossier de CDMW. Il demande confirmation avant de retirer quoi que ce soit, refuse tant que le jeu ou DMM est ouvert, et sauvegarde chaque fichier qu’il modifie, donc Restaurer la sauvegarde... remet tout en place. Si la vérification indique que la liste de montage de la version actuelle du jeu nomme encore des dossiers de CDMW, utilisez d’abord Vérifier l’intégrité des fichiers du jeu dans Steam, puis vérifiez de nouveau.
- Remplacez des sons et modifiez des banques de sons sous forme de mods DMM de fichiers libres : **Importer un WAV comme mod de fichiers libres** sur un `.wem`, et **Remplacer un son intégré comme mod de fichiers libres** ou **Modifier la banque de sons comme mod de fichiers libres** sur un `.bnk`. Les archives du jeu installé ne sont pas modifiées. Voir [Guides du navigateur d'archives](#archive_guides).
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

- **Recherche d’objets** ouvre ensemble les pièces portées d’un objet dans Parcourir les archives, avec ses variantes de matériau et sans son modèle posé au sol.
- **Composants de l’ensemble** regroupe l’ensemble par fichier.
- Sélectionner un fichier met ses pièces en évidence et garde l’ensemble visible.

- **Scène** est une liste redimensionnable de fichiers et de pièces à côté de l’aperçu 3D.

1. Cochez un fichier ou une pièce pour l’afficher, même une pièce de prefab non chargée, comme un fourreau.

- Survolez pour mettre en évidence, cliquez pour sélectionner, puis cliquez dans le vide ou appuyez sur Échap pour effacer la sélection.

- Utilisez **Tout afficher** ou **Isoler** dans le panneau ou son menu contextuel.
- Le menu propose aussi **Masquer** et **Afficher uniquement ce fichier en aperçu**.
- Choisissez **Ouvrir les parties cochées dans l'éditeur de maillage** pour ouvrir dans une seule session tous les fichiers ayant une pièce cochée.
- Les pièces non cochées restent masquées.

- **Ajouter à la scène** rassemble des modèles de différents objets ou dossiers dans un même aperçu.
- Faites un clic droit sur un modèle dans la liste des fichiers et choisissez cette commande : le modèle s'affiche avec les modèles déjà présents dans l'aperçu.
- Choisie sur le modèle affiché, la commande commence une scène avec ce modèle.
- Cherchez le modèle suivant et ajoutez-le aussi ; la scène est conservée pendant que vous cherchez, et Effacer le périmètre y met fin.

- **Retirer de la scène** dans le menu contextuel du panneau Scène retire un fichier de la scène.
- Quand il ne reste qu'un modèle, l'aperçu l'affiche seul.
- **Ouvrir les parties cochées dans l'éditeur de maillage** ouvre les modèles de la scène en une seule session, et **Créer un mod** écrit chaque fichier modifié dans un seul mod.

- Une scène contient jusqu'à 33 modèles, et seuls les modèles .pac peuvent être ajoutés.
- Chaque modèle est dessiné dans son propre espace de modèle : une armure s'aligne sur le corps, tandis qu'une arme ou un accessoire reste à sa propre origine.

> [!NOTE]
> Ajouter à la scène ne déplace rien.

- Un modèle que vous ajoutez s'affiche dans sa variante de matériau par défaut ; les pièces de l'ensemble d'un objet gardent les couleurs de l'objet.
- Choisissez Afficher uniquement ce fichier en aperçu sur un modèle de la scène pour en commencer une nouvelle.

- Parcourir les archives affiche le panneau pour tous les modèles.
- Bibliothèque de modèles, Créer un nouvel objet, la recherche de personnages et l’aperçu de référence l’affichent pour les modèles en plusieurs pièces.

- La Recherche d’objets affiche les icônes de navires et les liens vers les modèles retrouvés ; les icônes indisponibles restent représentées par une lettre.
- La Recherche de corps et visages lit les noms des personnages du jeu de base et du DLC.

- Le DLC fournit ses propres copies d'environ 13 500 fichiers de base, surtout des textures, des données de niveau et des modèles.
- Le navigateur d'archives, les aperçus et les éditeurs ouvrent la copie du DLC, que le jeu devrait charger à la place du fichier de base.
- La recherche par nom d'objet trouve aussi les objets du DLC.
- Les paquets de textures peuvent remplacer des textures fournies uniquement par le DLC ; un tel paquet nécessite le DLC installé.
- Les entrées audio proposent **Importer** un WAV comme mod de fichiers libres, qui écrit un mod de fichiers libres pour DMM au lieu de modifier les archives du jeu.

1. Parcourir les archives et l’aperçu de remplacement des textures affichent les DDS pris en charge sur le GPU.
1. Choisissez RGB, R, G, B ou A, un niveau mip et, si nécessaire, la reconstruction de Z des normales ; utilisez Ajuster, 100 %, le zoom et le déplacement.

- Les canaux signés vont du noir à -1 au blanc à +1.

> [!NOTE]
> Les entrées non prises en charge utilisent un aperçu d’image.

- Le canevas d’édition ne change pas.

Si l’aperçu d’un DDS affiche des octets bruts, ouvrez Détails et joignez à votre rapport le chemin du fichier et la ligne commençant par Decoded preview failed.

> [!NOTE]
> Les chaînes lisibles seules ne permettent pas d’identifier l’erreur de décodage.

- Les fichiers préparés des archives et le cache des aperçus DDS prennent en charge les chemins Windows longs sans modifier les paramètres de Windows.
- Si l’accès échoue encore, Détails indique l’erreur du système d’exploitation et la longueur du chemin.

- Rouvrez l’entrée DDS ou choisissez Actualiser pour relancer un aperçu ayant échoué.
- L’affichage de secours des octets bruts n’est pas enregistré comme un aperçu réussi.

1. Les actions à côté de l’aperçu indiquent les modifications ou exports disponibles pour l’entrée sélectionnée.

- Si les textures référencées par un modèle sont introuvables, l’aperçu affiche sa géométrie avec l’avertissement Textures indisponibles.
- Les textures par défaut d’un autre matériau ne sont pas réutilisées.

**Actions > Résultats modifiés...** affiche les maillages ajoutés depuis Éditeur de maillage pendant la session actuelle afin que vous puissiez en rouvrir un pour une autre passe.

#### Mods montés dans DMM (expérimental)

- Lorsque DMM 5 monte des mods via `bin64\dmm\manifest.tsv`, Parcourir les archives, les aperçus, l'Éditeur de maillage, l'Éditeur de textures et Extraire ouvrent les fichiers montés de DMM à la place de ceux du jeu tout en conservant les tables du jeu d'origine.
- Les aperçus affichent un badge de mod DMM et Détails indique le mod actif ; CDMW ne modifie jamais les fichiers de DMM.

Cliquez **Mods DMM** dans la barre d’outils Parcourir les archives pour accéder directement à **Gestion des mods > Montés dans DMM**, inspectez chaque fichier monté et les chevauchements entre mods activés, basculez entre DMM et les fichiers du jeu avec actualisation immédiate de l’aperçu, filtrez Parcourir les archives ou ouvrez directement les maillages et textures DDS montés ou remplacés.

#### Séquences de décalques liés au squelette

- Dans le navigateur d’archives, faites un clic droit sur un PASEQ et choisissez **Modifier** le décalque lié au squelette... pour modifier les chemins des textures et les paramètres existants, puis enregistrer une copie indépendante.
- Seuls les paramètres enregistrés sont affichés ; les paramètres absents conservent les valeurs par défaut du jeu.
- La longueur des chemins peut changer.
- Un enregistrement sans modification conserve les octets d’origine ; les fichiers modifiés sont rouverts et contrôlés pour détecter toute modification non demandée.

> [!WARNING]
> Cet éditeur expérimental prend en charge les séquences de décalques liés au squelette avec les métadonnées 3 et la sérialisation 13/14.

> [!NOTE]
> Il n’ajoute ni événements ni paramètres, n’installe pas l’effet et ne vérifie pas son mélange, son attachement ou son retrait en jeu.

#### Export GLB / FBX / OBJ

- **Paramètres** > Performances > Limite des textures à l’export des maillages limite le côté le plus long à 512, 1K, 2K, 4K ou 8K.
- Automatique conserve les tailles d’export habituelles.
- Essayez 2K pour les grands maillages.
- Les petites images et les fichiers d’origine restent inchangés.

1. Choisissez Exporter ce modèle en GLB... pour un modèle PAC, PAM ou PAMLOD.

- GLB apparaît en premier pour l’édition avec armature ; FBX et OBJ restent disponibles.
- GLB comprend les métadonnées associées et les textures trouvées, ainsi que les poids si le squelette et la correspondance des os sont résolus.

1. Gardez les fichiers associés ensemble pour l’édition aller-retour.
1. Consultez les avertissements : sans squelette ou correspondance résolue, l’export ne contient aucun poids utilisable.

- OBJ ne contient que la géométrie.

- Pour les armures et vêtements de PNJ sous `character/model/3_npc/`, **GLB** et **FBX** les exports utilisent le squelette de joueur correspondant au peuple et au corps du PNJ.
- Quelques pièces n'ont pas d'armature : aucun squelette du jeu ne contient tous leurs os, elles ne peuvent donc être exportées que sans squelette ni poids.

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
1. Utilisez **Actualiser** après une mise à jour du jeu. Le bouton devient **Annuler** dès la première vérification de version. L’analyse et le champ du dossier du jeu restent indisponibles jusqu’à la fin de l’actualisation.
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
- Les flèches se trouvent dans **Arme > Flèches / Munitions** dans la Recherche d’objets.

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

1. Dans Navigateur d'archives, cliquez sur **Diagrammes d'action** et choisissez **Trouver un diagramme d'action par personnage...**, sélectionnez l'emplacement d'arme d'un personnage et cliquez sur **Modifier le diagramme**. Vous pouvez aussi faire un clic droit sur un diagramme d'action (.paac) et choisir **Modifier le diagramme d'action (Expérimental)...**.
1. Appuyez sur Ctrl+F pour rechercher à la fois par personnage, emplacement et graphique, ou collez un chemin .paac.
1. Sous chaque emplacement, la recherche liste les diagrammes que le diagramme de l'emplacement inclut. Le diagramme lu dépend des armes équipées : vérifiez donc l'emplacement de cet équipement et ses diagrammes inclus. La posture au repos de Kliff avec deux armes vient de dualweapon_upper, que son diagramme SubWeapon inclut.
1. Dans l'onglet Animations, sélectionnez une animation. Changez son clip, son espace de fusion, Masque corporel (MaskPart) ou Clip inférieur apparié et cliquez sur **Définir pour cette animation** ; les autres animations qui lisent le même clip gardent le leur. Modifier Clip inférieur apparié met automatiquement à jour son hachage.
1. **Utiliser la durée du clip** règle la Fin du clip de l'animation sur la durée du clip du champ Clip. **Afficher dans le Navigateur d'archives** trouve ce clip pour que vous puissiez le prévisualiser pendant que l'éditeur reste ouvert.
1. Cliquez sur **Autres diagrammes lisant ce clip...** pour voir quels autres diagrammes lisent le clip sélectionné et quels personnages les utilisent. Le jeu choisit un diagramme selon le personnage et l'arme en main ; cochez donc chaque diagramme qui doit changer et cliquez sur **Modifier dans les diagrammes cochés** : ils reçoivent le même changement de clip dans le même mod à l'export.
1. Saisissez de nouvelles valeurs de temps dans la colonne Nouveau sous Synchronisation temporelle. La vitesse du diagramme, au-dessus des onglets, s'applique à tout le diagramme.
1. Certains mouvements, comme les esquives et les roulades, peuvent être lus depuis le diagramme du bas du corps du personnage (pour Kliff, basic_lower). Si une modification de temps ne se voit pas en jeu, vérifiez aussi ce diagramme.
1. Sous Événements d’image, sélectionnez un événement pour modifier son socket, sa pièce d’équipement, son effet, son prefab ou son séquenceur, ou le mode et le temps de fusion d’un événement de socket. Choisissez Seulement cette animation ou Toutes les animations qui utilisent cet événement, puis cliquez sur Définir les champs de l’événement. Les événements de combat (attaque, projectile, son, voix, échelle de temps, tremblement de caméra, rotation et illusion) listent aussi des nombres typés, et les événements sonores affichent leurs noms Wwise ; l’effet d’un nombre en jeu n’est pas prouvé.
1. Dans l'onglet Noms et chemins, choisissez une table, sélectionnez une entrée et cliquez sur **Remplacer partout** pour modifier chacune de ses utilisations dans le diagramme.
1. Cliquez sur **Appliquer et relire**. Les tableaux et la liste des modifications montrent maintenant ce que contient le diagramme modifié.
1. Cliquez sur **Exporter le mod DMM...**, nommez le mod et cliquez sur **Envoyer vers DMM**, puis activez-le dans DMM et cliquez sur Mount. **Enregistrer le dossier du mod...** écrit le même dossier de mod ailleurs.
1. Pour livrer plusieurs diagrammes en un seul mod, exportez chaque diagramme sous le même nom de mod avec Garder les autres diagrammes déjà présents dans un mod de ce nom coché. Pour reprendre un mod plus tard, cliquez sur **Diagrammes d'action**, choisissez **Ouvrir un mod de diagrammes d'action...** et sélectionnez son dossier.
1. Filtrez les graphiques par nom ou par dossier. Seuls le graphique sélectionné et les modifications liées sont exportés dans un nouveau mod. Les mods avec des fichiers séparés restent intacts.

Seuls les champs listés ci-dessus peuvent changer ici.

> [!NOTE]
> - Les branches, les conditions et les autres contenus d'événements d'image restent tels que livrés, et les tables partagées commonactioninfo ne peuvent pas être modifiées ; Mouvement et combat modifie les fenêtres de combat et les valeurs des fenêtres de branche, et ajoute ou supprime des événements d'image et des fenêtres.
> - CDMW avertit lorsqu'un clip, un espace de fusion ou un séquenceur ne figure pas dans les archives du jeu, ou lorsqu'un nom de socket, de pièce ou d'effet ne figure pas dans le diagramme ; un socket ou une pièce que le personnage n'a pas ne produit aucun effet.

- Si un nouveau clip est plus long ou plus court, ajustez les temps de début et de fin de l'animation.
- Les changements de clip (une fois que tous les diagrammes qui lisent le clip ont été modifiés), le taux de vitesse du diagramme et les fenêtres de vitesse ont fonctionné en jeu ; le réglage du masque corporel sur FullBody dans les lignes d'attente de fist_upper a aussi été signalé en externe comme fonctionnel en jeu.

> [!WARNING]
> Les autres valeurs de synchronisation, modifications d'événements, autres masques et clips inférieurs appariés n'ont pas encore été testés en jeu.

- Famille d'actifs liste les métadonnées d'événements d'un clip, son LOD de distance et ses copies dans les autres langues de doublage sous Structure de chemin.
- Un clip de synchronisation labiale et la réplique vocale de même nom et de même langue sont associés sous Nom de la réplique ; aucun des deux fichiers ne nomme l'autre.
- Les détails des sons Wwise indiquent le codec, la durée, les points de boucle et les marqueurs.

> [!NOTE]
> La recherche est en lecture seule et peut être annulée.

Les fichiers de plus de 32 Mio sont ignorés ; la recherche continue par lots limités, sans plafond fixe du nombre total d’octets lus, jusqu’à 2 000 résultats.

> [!NOTE]
> Vérifiez les compteurs de fichiers ignorés, illisibles et non pris en charge ; l’absence de résultats ne signifie pas que la ressource est inutilisée.

Pour changer la vitesse de lecture des mouvements, utilisez [Mouvement et combat](#placement_studio) sous Création.

> [!WARNING]
> Cliquez sur Diagrammes d’action et choisissez Vitesse d’animation dans Mouvement et combat (expérimental)..., ou faites un clic droit sur un diagramme d’action (.paac), pour ouvrir Mouvements et animation > Définir la vitesse sur l’ensemble de ce diagramme.

Ouvrir dans Mouvement et combat affiche les événements de combat et combos du diagramme.

> [!WARNING]
> **Modifier** les valeurs des tables du jeu propose aussi les vitesses de déplacement de l'IA et la vitesse des objets poussés (expérimental, non testé en jeu).

#### Inspecter et patcher les octets bruts (Avancé)

1. Faites un clic droit sur n'importe quel fichier d'archive dans le Navigateur d'archives et choisissez Inspecter / patcher l'hexadécimal (Avancé)..., ou cliquez sur Inspecter les octets bruts (Avancé)... dans l'Éditeur de diagrammes d'action pour accéder directement à l'en-tête de l'animation sélectionnée.
1. Parcourez d'abord en lecture seule : utilisez Aller à l'offset (hexadécimal par défaut, ou d: pour décimal), Section ou Rechercher (octets hexadécimaux ou texte ASCII) pour naviguer dans le fichier. Pour les fichiers .paac et .paacdesc, CDMW met en évidence les sections décodées et explique les champs connus des en-têtes d'animation et de nœud.
1. Pour modifier des octets, cochez Activer la modification d'octets sur place (Avancé), choisissez Octets hexadécimaux ou un type numérique little-endian (u8, i8, u16, i16, u32, i32, f32), saisissez la valeur et cliquez sur **Appliquer** le patch. Vérifiez Octets modifiés (Diff) et les éventuels avertissements structurels, puis cliquez sur **Exporter le mod DMM...** ou Enregistrer le fichier patché....

Les modifications sur place conservent la longueur d'origine du fichier (sans insertion ni suppression d'octets) et ne modifient jamais les archives du jeu.

> [!WARNING]
> Les patchs d'octets bruts sont expérimentaux, liés au build exact du jeu et n'ont pas été testés en jeu.

#### Modifier les valeurs des tables du jeu

1. Dans le Navigateur d'archives, sélectionnez une table de données du jeu décodée (`.staticinfoheader` ou `.staticinfobody`) et cliquez sur **Modifier la table...**, ou faites un clic droit dessus et choisissez **Modifier les valeurs des tables du jeu...**.
1. Choisissez n'importe quelle table prise en charge et cliquez sur **Charger la table**. Les tables de gameplay courantes s'ouvrent avec des libellés sélectionnés ; cochez **Toutes les valeurs sûres (Expérimental)** (activé automatiquement sur les autres tables décodées) pour modifier chaque nombre à taille fixe ou interrupteur vérifié tandis que les clés, compteurs et ID de référence restent en lecture seule.
1. Filtrez les lignes par nom localisé, nom interne ou clé (utilisez Afficher plus si besoin), filtrez les champs ou cochez **Afficher les champs en lecture seule** pour le contexte. Pour les champs bruts non typés, basculez entre Entier non signé, Entier signé et Flottant pour afficher ou saisir des nombres lisibles.
1. Sélectionnez une valeur, saisissez la nouvelle valeur et cliquez sur **Définir la valeur**, ou utilisez Édition en lot (Définir, Multiplier ou Ajouter avec Min et Max optionnels) et cliquez sur **Ajouter au mod** pour traiter toutes les lignes correspondantes en une fois.
1. Nommez le mod et cliquez sur **Écrire le mod DMM…**, activez-le dans DMM puis cliquez sur Mount. Utilisez **Ouvrir un mod existant…** pour recharger un mod de table écrit précédemment, ou **Exporter les fichiers libres…** pour enregistrer les fichiers modifiés dans un dossier.

- **Écrire le mod DMM…** intègre des recettes .cdpatch dans le manifeste du mod afin que **Inspecteur de conflits** et **Santé des patchs** puissent fusionner et rebaser les mods compatibles.
- Les chances de butin sont en millionièmes : 1 000 000 signifie à chaque fois.

> [!NOTE]
> Seules les valeurs à taille fixe peuvent changer (pas d'édition de texte ni d'ajout de lignes) ; les lignes présentes uniquement dans le DLC sont verrouillées pour la compatibilité DMM, et aucune de ces modifications n'a été testée en jeu.

Pour inclure des modifications de table avec un nouvel objet, utilisez **Modifications des tables du jeu…** à l'étape Statistiques de Créer un nouvel objet.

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

- **Utilisé par / Composants** relie les maillages et apparences partagés.
- Double-cliquez sur un résultat ou choisissez **Afficher les fichiers exacts** pour ouvrir ses fichiers exacts dans Parcourir les archives.

1. Utilisez **Afficher les fichiers liés** pour ses dépendances.

- Les miniatures se chargent pendant la navigation.

- L’aperçu du visage et **Exporter en FBX…** incluent les yeux, les sourcils et les autres éléments du visage de cette apparence.
- **Afficher les fichiers exacts** continue à lister uniquement le fichier de la tête pour un résultat de visage.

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

#### Trouver les pièces d'un PNJ

- Après l'analyse, ouvrez **Recherche de PNJ** depuis Parcourir les archives, ou choisissez **Ouvrir dans la Recherche de PNJ** dans la Recherche de corps et visages.
- Recherchez un nom comme *Ross*, un nom interne, un fichier d'apparence ou un ID de personnage ; un ID exact n'affiche que ce personnage.
- **Type** limite la liste aux PNJ, créatures, montures ou au joueur, et **Avec armure** masque les apparences sans armure.

- Sélectionner un PNJ liste les pièces de son fichier d'apparence : d'abord l'armure de chaque préfabriqué `<Armor>` , avec son emplacement (Upperbody, Lowerbody, Cloak, Foot, Hand, Helm), puis le corps, la tête et les cheveux.
- Un PNJ avec plusieurs variantes d'apparence a une liste de variantes.
- La première analyse d'une session lit chaque fichier d'apparence et préfabriqué ; les ouvertures suivantes utilisent un cache.

- **Afficher la tenue dans Parcourir les archives** affiche chaque pièce de la tenue comme un ensemble porté, **Afficher dans Parcourir les archives** affiche la pièce sélectionnée, et **Ouvrir dans l'Éditeur de maillage** ouvre la pièce sélectionnée.
- **Utiliser dans Créer un nouvel objet** démarre d'un objet qui utilise la pièce, lorsqu'il est connu.
- **Porté par** liste chaque apparence qui utilise le même modèle ou préfabriqué.
- **Exporter la liste…** enregistre la tenue en CSV ou en texte.

- Une pièce dont le préfabriqué ou le modèle est absent des archives reste listée avec la raison.
- CDMW ne fait que lire les fichiers ici ; il ne modifie rien.

| Objectif | Utilisez | Remarques |
| --- | --- | --- |
| Trouver un modèle de personnage ou d'objet | Recherche par racine de fichier, dossier ou nom dans le jeu ; utilisez **Nom de l’objet** colonne quand disponible. | L'info-bulle identifie les noms directs et les preuves de navigation déduites sans consacrer une deuxième colonne de tableau à la confiance. |
| Indiquer quel doublon est actif | Lisez l' **État** colonne. | **Mod actif** est la charge utile de remplacement qui l'emporte actuellement sur un original ; **Original ombré** ou **Mod masqué** signifie qu'une autre ligne avec le même chemin virtuel a la priorité. |
| Trouver des textures utilisées par un modèle | Sélectionnez le modèle et cliquez **Famille d'actifs**. | Résolu signifie que l'application a trouvé une entrée d'archive ; partiel signifie que les métadonnées existent mais que certaines données de décodage de texture ou d'archive sont incomplètes. |
| Vérifier l'emplacement de l'équipement | Ouvrir **Mouvement et combat**. | préparez la cible et le remplacement, comparez leur placement et leur animation, puis examinez les fichiers exacts avant l'exportation. |
| Trouver les valeurs des matériaux | Rechercher `.pac_xml`, `.pam_xml`, `.pamlod_xml`, ou `.pami` fichiers associés. | Inspectez le fichier associé et sa famille de ressources comme contexte en lecture seule. L’éditeur de maillage propose **Lueur**, Translucidité et Expériences de shader à titre expérimental pour les pièces prises en charge dont les dépendances de matériaux sont capturées. |
| Comprendre un fichier sélectionné | Ouvrir **Détails**. | Les détails incluent le paquet, la taille brute/stockée, la compression, l'aperçu diagnostics, chaînes lisibles et résumés d'importation. |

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
- [Tableaux](#new_item_studio-2)
- [Identité](#new_item_studio-3)
- [Reprendre un paquet](#new_item_studio-4)
- [Modèle et emplacement](#new_item_studio-5)
- [Statistiques, avantages & prix](#new_item_studio-6)
- [Effets visuels](#new_item_studio-7)
- [Répartition](#new_item_studio-8)
- [Sortie](#new_item_studio-9)
- [Dépannage](#new_item_studio-10)
- [Exemples concrets](#new_item_studio-11)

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
1. **Statistiques, avantages & prix**: comparez les valeurs brutes du jeu avec le modèle, choisissez les avantages de gameplay, les sockets et les bonus, et passez en revue les réparations, les règles de l’objet et les modifications des tables du jeu dans des onglets à côté d’une fiche récapitulative. Les modifications avancées des statistiques restent expérimentales.
1. **Effets visuels**: choisissez un effet visuel séparément des avantages de gameplay, placez-le et jugez-le sur l’onglet Scène. Appliquez le placement d’effet préparé avant de planifier.
1. **Répartition**: vérifiez les boutiques, les recettes de fabrication, les sources de récompenses prises en charge et les groupes d’objets. Les modes de distribution enregistrés sont inclus dans le plan final.
1. **Sortie**: **Construire le plan** est une opération en lecture seule. Exportez un dossier de mod DMM ou un paquet d’objet .cdmw.

Les sockets valides du modèle sont conservés.

> [!NOTE]
> Le transfert des poids d'armure nécessite un modèle compatible ou un corps donneur vérifié ; désactivez la physique du modèle et examinez les avertissements de **Construire le plan**.

- Chaque section de maillage est limitée à 65,535 sommets.
- Les teintures des modèles importés sont désactivées par défaut.

> [!NOTE]
> Les effets sont des aperçus approximatifs et n’ajoutent pas de dégâts élémentaires.

> [!WARNING]
> La création du mod ou le démarrage du jeu réussis ne confirment ni la possibilité d’équiper l’objet, ni son apparence, ses caractéristiques ou son comportement dans une partie sauvegardée.

<a id="new_item_studio-1"></a>

### Modèle

1. Commencez par un modèle de la même famille d'équipement.
1. Gardez son modèle original pour un premier essai, attribuez un nom, choisissez une boutique prise en charge, puis créez un paquet distinct.

- Vous vérifiez ainsi l'identité et la distribution avant d'ajouter géométrie importée, matériaux ou effets.

- Peut être porté par, sous l’aperçu de **Modèle**, ajoute Kliff, Damiane ou Oongka sans changer les personnages hérités ni l’ajustement du modèle.
- Pour un Kliff féminin, choisissez Kliff.
- Les exports DMM et les paquets .cdmw conservent ce choix ; changer de modèle de base le réinitialise.

> [!NOTE]
> L’équipement reste à vérifier en jeu.

> [!NOTE]
> Les modèles comprennent aussi de l’équipement qu’aucun personnage jouable ne porte : équipement de cheval, équipement d’animal de compagnie, armure pour montures et pour le dragon, pièces de navire, pièces de chariot et pièces de machine de guerre.

- Pour ceux-ci, Peut être porté par montre qui porte le modèle au lieu des choix de personnage : son type, les races de chevaux, animaux de compagnie, coques de navire ou chariots pour lesquels ses modèles sont faits, et combien de modèles portés il a.
- Il les montre seulement.
- Porté par, à côté de la catégorie, liste les modèles d’un seul type à la fois, avec le nombre par type ; Tout liste chaque modèle.
- Les nouveaux objets créés à partir de ces modèles ne sont pas testés en jeu.

- Pour les armures et les vêtements, « Modèle et emplacement » peut afficher un modèle installé via DMM comme référence d’ajustement : sous l’aperçu, choisissez « Parcourir les modèles installés… » dans « Référence d’ajustement — aperçu uniquement ».

1. Choisissez une modification installée, une pièce d’équipement et un modèle, puis « **Afficher la référence d’ajustement** ».
1. Comparez-le à côté de votre objet ou utilisez la vue superposée.
1. Importez votre propre modèle et choisissez « **Appliquer le placement** » pour modifier l’objet.

- La référence installée et ses textures ne sont jamais incluses dans les exportations DMM ni dans les paquets .cdmw.

1. « Retirer la référence » la retire de l’aperçu.

- Rouvrez la sélection ou utilisez Actualiser DMM pour lire les mises à jour installées ; une référence mise à jour doit être sélectionnée de nouveau.
- Les mods restent installés séparément.

> [!NOTE]
> CDMW ne lit pas les profils privés de CC et n’applique pas ses règles d’ajustement automatique.

- Les nouveaux objets conservant les pièces d’origine du jeu peuvent utiliser ces règles en jeu ; les pièces personnalisées doivent être ajustées séparément.
- Peut être porté par écrit les autorisations dans le nouvel objet, indépendamment d’Equip All Armor.
- Un modèle sans restriction autorise déjà tous les personnages.

- Les nouvelles pièces sont exportées comme ajouts pour DMM 4.4.0 ou ultérieur, sans remplacer la table commune des pièces.
- Dans DMM, activez l’entrée d’enregistrement des objets en plus de l’archive.

> [!NOTE]
> CDMW n’ajoute pas de règles de pièces CC/FAF/FAM en double.

Les teintures des nouveaux modèles nécessitent leurs propres lignes de chemin de modèle et des associations de matériaux prises en charge.

> [!NOTE]
> Les vérifications d’aperçu et d’export ne prouvent pas l’ajustement ni la possibilité de s’équiper dans le jeu.

<a id="new_item_studio-2"></a>

### Tableaux

> [!WARNING]
> **Nouveau tableau (Expérimental)...**, à côté de Rechercher sur la page **Modèle**, ajoute vos propres images comme nouveaux tableaux.

1. Choisissez un cadre (les cadres utilisés par les tableaux du jeu, classés par taille), une image PNG ou JPG, et si l'image remplit la toile ou s'affiche en entier.

- Saisissez un nom et une description ; l'anglais est obligatoire et les autres langues s'y rabattent.
- **Ajouter un tableau** réunit plusieurs tableaux dans une seule construction.

- Le centre de la boîte de dialogue montre le résultat.
- **Vue de face** dessine le cadre choisi à l'échelle avec votre image sur la toile, aussi douce que la texture que la génération écrit.
- **Vue 3D** montre le maillage du cadre tiré du jeu avec votre image sur la toile, dans l'aperçu 3D de Créer un nouvel objet ; faites glisser pour le tourner et utilisez la molette pour zoomer.
- Ni l'un ni l'autre n'est le jeu lui-même.
- **Journal de génération**, à côté de la ligne d'état, montre ce que la dernière génération a écrit.

- **Construire le mod** écrit un dossier de mod DMM.
- Chaque tableau reçoit son propre objet, son gimmick et son objet d'habitation avec de nouvelles clés et rejoint le groupe d'habitation des tableaux.
- Le maillage du cadre est partagé et l'image devient une texture propre, donc aucun tableau du jeu n'est remplacé.
- Pour ajouter d'autres tableaux plus tard, construisez-les dans le même dossier ; les tableaux déjà présents sont conservés.
- Un dossier contenant un autre mod est refusé.

- Un nouveau tableau reprend le prix et l'entrée de connaissance d'un tableau du jeu au même cadre, et n'est ajouté à aucune boutique ni à aucun groupe d'objets.
- Les tableaux personnalisés n'ont pas été testés en jeu : on ne sait pas s'ils apparaissent dans le menu d'habitation ni comment un joueur en obtient un.

<a id="new_item_studio-3"></a>

### Identité

1. Le nom et la description visibles définissent ce que voit le joueur.

- Les identifiants techniques automatiques évitent les collisions connues ; Manuel est une option avancée.
- Renommer le dossier du mod change les métadonnées du paquet, pas l'identité de l'objet.
- Mettre à jour un paquet indépendant existant exige de conserver explicitement l'identité du paquet choisi.

<a id="new_item_studio-4"></a>

### Reprendre un paquet

- **Brouillons et mods** liste chaque paquet d’objet .cdmw que vous enregistrez ici.

1. Choisissez-y **Continuer l'édition** pour rouvrir l’objet avec les paramètres utilisés pour l’enregistrer.

- Construisez le plan, puis choisissez Mettre à jour le paquet repris à l’étape **Sortie** pour le réenregistrer avec la même identité.

- Un objet repris conserve le modèle terminé du paquet, avec son placement et ses matériaux tels qu’ils ont été enregistrés.
- Pour modifier son placement, sa transparence, sa surface ou ses paramètres de shader, importez de nouveau le modèle source.
- Une icône personnalisée dont l’image a été déplacée conserve l’icône du paquet jusqu’à ce que vous choisissiez une autre image.

<a id="new_item_studio-5"></a>

### Modèle et emplacement

1. Importez le modèle avec les textures qu'il référence.

- FBX utilise l'exécutable Blender configuré.

1. Inspectez chaque pièce et variante ; les armures nécessitent des poids de skinning compatibles et un modèle ou corps donneur pris en charge.

> [!NOTE]
> Une section ne peut pas dépasser 65 535 sommets.

> [!WARNING]
> Un aperçu fonctionnel ne suffit pas à établir la compatibilité d'exportation.

- « **Composants** », à gauche de l’aperçu, choisit la pièce que vous modifiez.
- À droite se trouvent ses réglages en sections : « Modèle » (fichier, source, poids, rig et notes d’importation), « **Éditeur de maillage et tissu** », puis « Emplacement », « Apparence », « Teintures » et « Icône », et « **Corps en dessous** » pour les armures et vêtements.
- « **Appliquer le placement** » reste en bas ; les options d’affichage et la référence d’ajustement sont sous l’aperçu.

1. Choisissez « **Ouvrir dans l'Éditeur de maillage** » pour séparer le modèle importé en pièces ou peindre le tissu.
1. Sélectionnez des faces et choisissez « **Créer une pièce** », ou peignez le tissu sur la page « Tissu ».
1. Lorsque vous avez terminé, choisissez « **Terminer et revenir à Créer un nouvel objet** ».

- CDMW revient à l’écran précédent, utilise la modification et applique à nouveau le placement s’il avait déjà été appliqué.
- Si la modification reste dans l’Éditeur de maillage, choisissez « **Utiliser les modifications de l’Éditeur de maillage** ».
- Masquer une pièce dans l’Éditeur de maillage la masque uniquement à cet endroit ; supprimez ses faces pour l’exclure de l’objet.

- La peinture de tissu (expérimentale) définit les zones d’un vêtement importé qui doivent osciller.
- Activez « **Tissu / physique de référence** », puis sur la page « Tissu » de l’Éditeur de maillage, choisissez « **Pinceau** » et faites glisser sur les parties qui doivent flotter, ou choisissez « **Peindre tout le modèle** » pour une robe ou une cape.
- « Gomme » rend les zones peintes aux os.
- À 0, les zones suivent les os ; à 1, elles oscillent pleinement.
- « **Appliquer le placement** » relie les zones peintes au tissu du modèle de base : choisissez donc un modèle de base dont le tissu correspond à peu près à votre vêtement.
- L’aperçu ne montre pas les mouvements du tissu, et la peinture de tissu n’a pas encore été vérifiée en jeu.

- **Tissu peint** détermine ce que suivent les zones peintes.
- **Suit le tissu du modèle de base** est le choix par défaut.

> [!WARNING]
> **Reçoit ses propres guides de tissu (expérimental)** supprime les guides de tissu du modèle de base et en construit de nouveaux à partir de la zone peinte : le vêtement n’a donc pas besoin d’un modèle de base dont le tissu lui correspond.

- Le nouveau tissu est suspendu là où la peinture rejoint les zones non peintes et aux épingles : sur la page Tissu de l’Éditeur de maillage, choisissez **Pinceau d’épinglage** et faites glisser sur les endroits qui restent attachés.
- Une peinture sur tout le modèle n’a aucun bord non peint, elle a donc besoin d’épingles.
- Une pièce peinte séparée que rien ne retient, comme un bouton, suit le tissu retenu le plus proche.

- Une grande zone peinte est allégée jusqu’à la limite de 1 024 guides de tissu ; si **Appliquer le placement** indique que la zone n’a pas pu être réduite, peignez une zone plus petite.
- **Profil de tissu** définit la façon dont le nouveau tissu bouge (rigidité, poids, amortissement) : le profil du modèle de base est conservé, sauf si vous en choisissez un autre dans le catalogue du jeu.
- Les guides de tissu propres au vêtement ne sont pas affichés dans l’aperçu et ne sont pas vérifiés en jeu.

Pour un modèle riggé, choisissez « Poids » dans la section « Modèle » avant d’importer.

> [!NOTE]
> Si « **Conserver les poids importés** » refuse le modèle, la section « Modèle » en donne la raison et propose « **Réimporter avec « Transférer depuis le modèle »** ».

**Transférer depuis le modèle** remplace ses poids par ceux du modèle ; utilisez-le pour un objet qui n’a pas été pondéré sur le squelette de ce jeu.

> [!NOTE]
> - Si son armature ne correspond pas au squelette du modèle, l’objet est utilisé tel quel ; vérifiez alors son placement.
> - **Conserver les poids importés** garde vos poids, mais uniquement sur le squelette propre au modèle : choisissez **Exporter l'armature en GLB…** dans la ligne Armature, pondérez votre objet sur cette armature dans Blender, et ne déplacez, ne tournez ni ne redimensionnez ses os, et n’appliquez pas une pose comme pose de repos.

Une autre armature est refusée, et le message nomme l’os le plus décalé.

- Pour modifier les poids d’une créature, d’une monture ou de tout autre modèle qui n’est pas un objet, ouvrez plutôt son PAC depuis « Navigateur d'archives » dans « Éditeur de maillage ».
- Sa fonction « **Importer un remplacement** » propose les mêmes choix de poids et sa propre fonction « Exporter l’armature en GLB ».

- Les armures et les vêtements sont placés tels qu’exportés, sans rotation ni mise à l’échelle automatiques ; exportez-les donc debout, dans le repère du corps du jeu.
- **Adapter au modèle de référence** met à l’échelle, fait pivoter et déplace l’objet sur le modèle ; le résultat apparaît dans les valeurs de placement, et **Réinitialiser la rotation** annule la rotation.

1. **Déplacer**, **Rotation** et **Échelle** sélectionnent les poignées de l'aperçu.

- Les champs numériques permettent des valeurs exactes ; **Échelle uniforme** garde les proportions lors d'un changement d'axe.

1. Vérifiez le personnage de référence, la taille et l'attache sous plusieurs angles.
1. Choisissez **Appliquer le placement** avant **Construire le plan**, puis à nouveau après toute modification du modèle importé ou de son placement.

- L'apparence et **Corps en dessous** appartiennent au composant choisi dans **Composants** ; un composant décoché perd aussi sa règle de découpe du corps.

1. Vérifiez séparément ses matériaux, textures, lueur, transparence et icône.

- Les teintures des modèles importés sont désactivées au départ.

> [!NOTE]
> - La transparence progressive et les découpes peintes ont des exigences de shader différentes ; les surfaces transparentes superposées et la transmission non prise en charge peuvent différer dans le jeu.
> - Le jeu n'affiche pas la lueur sur les pièces translucides.

1. Consultez les avertissements de matériaux du plan.

> [!WARNING]
> Pièces sous-jacentes (expérimentales) conserve ce que l'équipement masquerait en dessous : peau, cheveux ou couches de vêtements comme Lowerbody pour le pantalon, que **Trouver les couches** liste pour la variante.

> [!NOTE]
> Cela modifie des règles de rétrécissement partagées : créez une sortie DMM plutôt qu'un paquet d'objet, et testez en jeu ; l'aperçu ne le montre pas.

- Apparence regroupe **Lueur**, Translucidité, Surface et les expériences de shader dans des cartes.
- Finition et textures du matériau propose six préréglages de finition ; **Appliquer à la pièce sélectionnée** définit la couleur de surface, la rugosité et l’aspect métallique de la pièce choisie comme point de départ.
- Il liste aussi les textures du modèle de référence avec des miniatures.
- **Remplacer…** remplace une map pour l’export DMM uniquement et **Réinitialiser** remet la source en place ; l’aperçu continue d’afficher la texture source.

> [!NOTE]
> Les maps de couleur acceptent une image, les autres maps nécessitent un DDS.

**Construire le plan** s’arrête et explique pourquoi pour un paquet d’objet, un objet avec variantes ou un remplacement qui n’est plus stocké sur ce PC.

- **Peindre PBR / masques en 3D…** ouvre le modèle dans l’Éditeur de maillage, où vous choisissez 3D PBR Paint.
- **Modifier dans Blender…** envoie aussitôt le modèle à Blender lorsqu’il est déjà ouvert dans l’Éditeur de maillage, et l’y ouvre d’abord dans le cas contraire.

Teintures propose des teintures de test (vue 3D uniquement).

> [!NOTE]
> Cochez **Prévisualiser les teintures de test sur le modèle**, choisissez un emplacement sous **Appliquer à :** et un échantillon de **Palette :**, qui liste les groupes de couleurs de teinture du jeu ou, si le dossier du jeu est illisible, un ensemble sélectionné et étiqueté.

- **Couleur personnalisée…** choisit n’importe quelle couleur.
- **Canaux de masque** met en évidence les régions R, V et B et bascule l’aperçu sur la vue Masque de calque.
- **Peindre le masque de teinture en 3D…** ouvre l’Éditeur de maillage.
- Les teintures de test n’entrent jamais dans le brouillon ni dans un export, et aucune teinture n’a été comparée en jeu avec les couleurs de la palette.

<a id="new_item_studio-6"></a>

### Statistiques, avantages & prix

1. Comparez les valeurs brutes à celles du modèle avant de les modifier.

- Le prix et les données d'amélioration sont distincts de l'apparence.

> [!WARNING]
> Les statistiques avancées, niveaux supplémentaires et bonus sont expérimentaux ; un nombre accepté par l'éditeur ne prouve pas que le jeu l'interprète comme prévu.

> [!NOTE]
> Cinq onglets se trouvent à côté d’un récapitulatif en direct des valeurs brutes de l’objet ; il ne juge pas l’équilibre.

- **Statistiques de combat & prix**: modifiez l’échelle d’amélioration et les prix. Sélectionnez une colonne de statistique, choisissez une **Courbe d’échelle** (Linéaire, Progression douce, Exponentielle ou × Facteur) et choisissez **Appliquer à la colonne de statistique sélectionnée** pour réécrire ses niveaux.
- **Avantages, sockets & bonus**: choisissez des avantages dans des listes avec recherche, affinées par les pastilles **Tout**, **Gemmes de statistiques** et **Compétences abyssales** . La limite par défaut est de quatre avantages ; de cinq à huit nécessite le mode expérimental. Les coûts de déverrouillage de socket disposent d’un sélecteur de matériau, et les bonus inhérents peuvent être mis à l’échelle sur les niveaux d’amélioration dans la plage fournie.
- **Fabrication, réparations & extraction** et **Règles de l’objet & avancé**: les pages Paramètres de l’objet ci-dessous. Les recettes d’amélioration et de fabrication restent dans **Répartition**.
- **Tables du jeu / .cdpatch**: modifiez des valeurs dans d’autres tables du jeu, ou choisissez **Joindre une recette .cdpatch…** pour ajouter des règles de tables associées. Les deux n’atteignent que les dossiers de mods DMM. **Construire le plan** s’arrête et explique pourquoi pour un paquet d’objet, une table que Créer un nouvel objet n’écrit pas, une table absente du jeu, ou une recette refusée ou en conflit.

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

<a id="new_item_studio-7"></a>

### Effets visuels

1. Parcourez les effets, filtrez par catégorie ou par moment, et inspectez l’effet sélectionné dans l’aperçu placé.
1. Passez en revue les calques, les émetteurs et le placement des attaches, puis appliquez les modifications préparées avant la planification.

- Les effets visuels et les avantages de gameplay sont distincts ; choisissez les avantages dans Statistiques, avantages & prix.

- L’onglet Scène ne modifie que l’apparence de l’aperçu, jamais ce qui est exporté.
- **Fond** propose Studio, Arène sombre, Crépuscule et Torche nocturne (en atténuant l’éclairage ambiant en conséquence).
- **Éclairer l’objet depuis l’effet** ajoute jusqu’à quatre lumières ponctuelles regroupées depuis les particules lumineuses et éclairs sur l’objet et le sol.
- **Mouvement** (Statique, Balancement léger, Coup d’arme, Trajectoire orbitale) anime l’objet afin que particules non locales et rubans laissent une traînée dans l’espace monde, et **Afficher le sol de la scène** active ou masque le sol.
- Décochez un émetteur pour le masquer, choisissez **Isoler la sélection** pour en isoler un, ou choisissez **Tout afficher** pour tout rétablir.

- La passe HDR cumule l’éclat additif sans écrêtage par particule et restitue réfraction sur copie de scène, distorsion RG 2D, textures dédiées masque/base/normales, contours Fresnel signés, fumée alpha éclairée, maillages instanciés GPU, rubans B-spline cubiques reliés, faisceaux croisés, champs vectoriels 3D, courbes spline à 128 points et porteurs sous-émetteurs parent-enfant.
- Ce sont des approximations hors ligne calibrées sur le désassemblage de shaders et les ressources du jeu, sans preuve en jeu ; vérifiez les effets exportés en jeu.

<a id="new_item_studio-8"></a>

### Répartition

1. Choisissez comment le joueur obtient l'objet : boutique, recette, récompense ou groupe d'objets pris en charge.
1. Vérifiez quantités, prix, ingrédients et dépendances.

> [!WARNING]
> Les modifications de recettes et de récompenses restent expérimentales.

- Un enregistrement d'objet valide sans méthode de distribution fonctionnelle peut ne jamais devenir accessible en jeu normal.

<a id="new_item_studio-9"></a>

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

- Après avoir coché « **Ajouter à un mod existant** », choisissez le dossier du mod concerné.
- CDMW mémorise séparément le dossier parent de sortie.

1. Vérifiez les objets et les fichiers inclus avant d’exporter.

- Confirmez séparément le remplacement d’un fichier ZIP existant.

- Paquet d’objet · .cdmw écrit un paquet portable qui conserve l’identité de l’objet.

1. Ajoutez-le dans la page Mods de Gestion des mods et choisissez **Envoyer vers DMM** ; DMM le charge dans le jeu.

<a id="new_item_studio-10"></a>

### Dépannage

- Les données des boutiques mises à jour dans la version 1.0.0.3663 du jeu sont prises en charge.
- Les anciens formats compacts restent lisibles et les exports conservent les nouveaux champs des boutiques et des récompenses.

1. Utilisez une version de DMM compatible avec cette mise à jour du jeu.

- Les mods ajoutant de nouveaux objets doivent encore être testés en jeu.

- La première lecture des archives après une modification par le jeu ou un mod vérifie le catalogue d’archives en cache par rapport aux fichiers d’index du jeu.
- Cela peut prendre jusqu’à une minute sur un disque lent ; les lectures suivantes réutilisent le résultat jusqu’à la prochaine modification des archives.

> [!NOTE]
> Une erreur de structure ItemInfo peut survenir après une mise à jour du jeu qui modifie les données des objets ; les petits correctifs ne nécessitent pas toujours une mise à jour de CDMW.

- Recherchez des mises à jour de CDMW et des mods d’objets.
- Copier le rapport d’erreur inclut la table source et les détails de lecture.
- Une structure inconnue peut aussi indiquer un mod obsolète ou des données endommagées.

> [!NOTE]
> Si un import signale que les positions des articulations au repos ne correspondent pas à l’armature du jeu, l’armature de l’objet n’est pas le squelette du modèle.

1. Choisissez **Transférer depuis le modèle** dans Poids au prochain import, ou pondérez l’objet sur l’armature obtenue avec **Exporter l'armature en GLB…** et importez-le à nouveau.

- Les versions antérieures à 0.11.0-alpha.25 ignoraient l’armature ; un objet importé à l’époque peut donc être refusé maintenant.

- Si **Construire le plan** signale des changements non appliqués, revenez à l'étape du modèle ou de l'effet et appliquez-les.
- Pour des textures manquantes, inspectez les dépendances d'importation.
- Pour une sortie indisponible, consultez les exigences du gestionnaire choisi.

> [!NOTE]
> Distinguez modèle original, fichiers de travail, paquet exporté et reçu d'installation afin que la récupération ne dépende pas de l'aperçu.

<a id="new_item_studio-11"></a>

### Exemples concrets

**Premier test : une copie renommée d'une épée du jeu**

1. Dans **Modèle**, recherchez l'épée et sélectionnez-la.
1. Dans **Identité**, gardez les ID attribués et saisissez un nom et une description en anglais.
1. Dans Modèle et emplacement, gardez le modèle propre au modèle de référence pour ce premier test.
1. Dans **Répartition**, choisissez une boutique prise en charge et fixez un prix.
1. Dans **Sortie**, choisissez **Construire le plan** et lisez ses avertissements. Exportez ensuite un dossier de mod DMM, ou choisissez **Envoyer vers DMM**.
1. Dans DMM, activez le mod et son entrée d'enregistrement des objets, puis montez. Achetez l'épée dans cette boutique en jeu.

Quand cela fonctionne, créez un nouveau paquet avec votre propre modèle, afin qu'un problème ultérieur vienne du modèle et non de la configuration de l'objet.

**Votre propre épée ou bouclier depuis Blender**

1. Dans Blender, exportez le modèle en GLB avec ses textures. FBX fonctionne aussi, mais demande Blender choisi à l'étape du modèle. Gardez chaque section de maillage sous 65 535 sommets.
1. Dans **Modèle**, choisissez un objet du jeu du même type d'arme.
1. Dans Modèle et emplacement, importez votre fichier. Les armes sont ajustées sur la poignée et l'extrémité lourde du modèle de référence.
1. Utilisez **Rotation rapide**, **Déplacer**, **Rotation** et **Échelle**, ou les valeurs de placement, jusqu'à ce que l'arme paraisse correcte face à la référence du personnage sous plusieurs angles.
1. Choisissez **Appliquer le placement**, puis vérifiez Apparence et l'icône.
1. Choisissez une boutique dans **Répartition**, puis **Construire le plan**, et exportez comme dans le premier exemple.

**Armure ou vêtement depuis Blender**

1. Dans **Modèle**, choisissez un objet du jeu pour le même emplacement du corps. Pour un vêtement qui doit onduler, choisissez-en un dont le tissu ressemble à peu près au vôtre.
1. Dans Modèle et emplacement, choisissez **Exporter l'armature en GLB…** dans la ligne Armature. Cela enregistre le maillage du modèle de référence sur l'armature de la variante actuelle.
1. Dans Blender, importez ce GLB. Modélisez votre vêtement debout, droit sur ce corps, et attribuez ses poids à cette armature. Ne déplacez, ne tournez et ne mettez pas à l'échelle les os, et n'appliquez pas une pose comme pose de repos.
1. Exportez votre vêtement depuis Blender en GLB, avec l'armature.
1. Sous Poids, choisissez **Conserver les poids importés**, puis importez votre fichier. S'il est refusé, le message nomme l'os le plus éloigné. Corrigez-le dans Blender, ou choisissez **Réimporter avec « Transférer depuis le modèle »**.
1. Dans **Corps en dessous**, gardez les couches de corps ou de vêtements que votre vêtement n'a plus besoin de découper. Cela nécessite un dossier de mod DMM.
1. Choisissez **Appliquer le placement**, puis **Construire le plan**, et exportez un dossier de mod DMM. Testez-le en jeu avec chaque personnage qui peut porter le vêtement.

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
- [Guides de tissu, épingles et formes de collision (expérimental)](#mesh_editor-7)
- [Outils de coiffure (expérimentaux)](#mesh_editor-8)
- [Tatouages (expérimental)](#mesh_editor-9)
- [Armature et poids](#mesh_editor-10)
- [Morphologie et ajustement](#mesh_editor-11)
- [Terminer l'édition du maillage](#mesh_editor-12)
- [Plusieurs maillages à la fois](#mesh_editor-13)
- [Modifier les textures](#mesh_editor-14)
- [3D PBR Paint (expérimental)](#mesh_editor-15)
- [Couleurs du matériau](#mesh_editor-16)
- [Brouillons enregistrés et mods créés](#mesh_editor-17)
- [Exporter le fichier de maillage](#mesh_editor-18)
- [Exporter le PAC sous…](#mesh_editor-19)
- [Créer un mod](#mesh_editor-20)
- [Raccourcis clavier](#mesh_editor-21)
- [Aller-retour avec Blender](#mesh_editor-22)
- [Exemples concrets](#mesh_editor-23)

</details>

<a id="mesh_editor"></a>

**Éditeur de maillage** ouvre les archives prises en charge ou les maillages locaux dans l'éditeur Rust/D3D12 intégré.

> [!NOTE]
> Un assistant manquant ou incompatible bloque l'édition et propose de réessayer.

1. Ouvrir dans l’éditeur de maillage permet de modifier une pièce avec les autres comme références.

- Changer de pièce modifiable demande de régler les modifications non enregistrées avant de changer de fichier.

<a id="mesh_editor-1"></a>

### Ouvrir et modifier un maillage

- Choisissez Ouvrir dans l'éditeur de maillage pour un fichier PAC, PAM ou PAMLOD pris en charge dans l'explorateur d'archives, ou cliquez sur **Ouvrir un maillage local...** (ou appuyez sur `Ctrl+Shift+P`) pour ouvrir un fichier PAC, PAM ou PAMLOD libre ou non original directement depuis le disque sans l'empaqueter ni charger les archives du jeu.
- Vous pouvez aussi glisser-déposer des fichiers pris en charge dans l'Éditeur de maillage (y compris la vue 3D) : `.pac`, `.pam`, `.pamlod`, dossiers de mod, paquets modifiables aller-retour ou `.glb`/`.gltf`/`.fbx`/`.obj`/`.dae` remplacements, `.paa` clips de pose ou textures image/DDS (ouverts dans Textures > **Modifier**).
- Pour un maillage local, CDMW charge les fichiers annexes de matériau voisins, `.dds` textures et `.pab` squelettes depuis le dossier du fichier et utilise les archives du jeu chargées pour les références d'origine restantes. Un fichier isolé sans chemin relatif au jeu peut être exporté en GLB/FBX/OBJ ou enregistré avec **Exporter le PAC sous…** (qui refuse d'écraser le fichier source), tandis que **Créer un mod** nécessite un chemin de dossier relatif au jeu.
- La barre supérieure contient les menus Sélectionner, Maillage, UV, **Vue**, Blender et **Sortie**. Chaque section d’un menu est une carte, et ses commandes sont des boutons avec des icônes. Cliquez en dehors d’un menu ou appuyez sur Échap pour le fermer, ou cliquez sur son épingle pour le garder ouvert. La liste des pièces est toujours affichée à droite, avec les onglets Matériau, Sommet, Calques, Historique et Peinture en dessous.
- Utilisez la sélection, les transformations, les pinceaux, la topologie, le nettoyage, les normales, les UV, les calques et Morph & Refit lorsqu'ils sont disponibles. Chaque commande désactivée explique sa limite.
- **Exact Game Asset** conserve les enregistrements source protégés. Le mode **Édition libre** permet les modifications de géométrie prises en charge pour une nouvelle sortie validée.
- Les Calques géométriques fonctionnent aussi en Exact pour les fichiers PAC : Copier la sélection et Coller un nouveau calque ; à la fin de l'édition, chaque copie est écrite dans la Pièce du jeu dont elle provient, au niveau de détail maximal uniquement. Une copie doit rester dans les limites de cette Pièce ; PAM, PAMLOD et Archive Refit nécessitent **Édition libre** pour toute nouvelle géométrie.
- **Sortie**, à côté de **Terminer l'édition du maillage**, indique la voie suivie à la fin de l’édition. Ouvrez-la pour basculer entre Exact et **Édition libre**, choisir un dossier de paquet du mode **Édition libre** ou ouvrir un paquet dans CDMW.
- Les modifications et Annuler/Refaire restent dans une session isolée jusqu'à ce que **Terminer l'édition du maillage** valide et publie le résultat. Exécutez à nouveau la validation avant d'exporter la révision modifiée.

1. Utilisez **Orbit** pour naviguer sans éditer : faites glisser avec le bouton droit pour tourner, avec le bouton central pour déplacer la vue, et utilisez la molette pour zoomer.

- **Fit** cadre tout le maillage ; **Frame Selected** cadre la sélection.
- **Solid (Textured)** nécessite des matériaux résolus.
- **Base Color** en a besoin aussi et affiche la texture de couleur de base de chaque matériau sans éclairage ni reflets, ce qui rend les modèles sombres ou très réfléchissants plus lisibles.
- **Solid + Wire**, **X-Ray**, **Normals**, **Bounds** et **Os** proposent des vues d’inspection.

- **Sol** affiche le sol et l’ombre qui s’y projette.
- **Grille au sol** affiche la grille et les axes X rouge et Z bleu.
- **Ombres** et **Occlusion ambiante** sont activés au départ dans les vues texturée et extérieure du jeu.
- Les icônes et miniatures omettent le sol.
- Les icônes conservent les ombres propres du modèle sur un fond transparent.

- **Studio (lumières fixes)** est le choix par défaut de **Préréglage d’éclairage**.
- Les lumières restent fixes quand vous tournez autour du modèle.
- Elles sont réglées d’après les icônes d’objets du jeu.
- L’aperçu a son propre éclairage et son propre post-traitement.

1. Avec Studio (lumières fixes), la barre et la fenêtre contextuelle Ombrage de la vue en haut à droite de la vue 3D (ainsi que le panneau **Vue** dans l'Éditeur de maillage) proposent six environnements d'éclairage intégrés (Studio, Jour de Pywel, Crépuscule de Pywel, Forêt couverte, Nuit au clair de lune et Intérieur aux torches), le chargement optionnel de fichiers HDRI .hdr personnalisés et les curseurs Rotation de la lumière, Exposition, Opacité du monde, Flou et Humidité.

- Ils ne modifient que l'apparence de la vue 3D, pas le maillage ni ses fichiers ; **Réinitialiser** les rétablit.

- Le mode de vue, la couleur de fond, l’éclairage et le sol sont partagés entre l’Éditeur de maillage et les aperçus 3D.
- Créer un nouvel objet peut utiliser son propre **Mode sombre** ou **Utiliser les réglages globaux**.

1. Désactivez **Charger automatiquement les textures après la géométrie** pour commencer avec la géométrie seule.

- Lorsque la ressource les déclare, les aperçus de tête chargent les yeux et les dents avec le visage et appliquent sa forme définie.
- Les textures de l’iris et de la pupille conservent leurs propres couleurs.

- Les modèles très volumineux comportant de nombreux matériaux ne composent leurs matériaux que tant qu’ils tiennent dans la limite de textures de 768 MiB.
- Les autres pièces affichent leurs textures de jeu simples, et la ligne d’état indique combien de pièces utilisent des matériaux simplifiés.

- **Ouvrir l’ensemble dans Mesh Editor** modifie les pièces ensemble.
- **Vue** contrôle la visibilité.
- **Inclure** contrôle la sortie.
- La construction écrit un PAC distinct par fichier modifié et inclus.
- Dans la liste des pièces, chaque fichier .pac a sa propre ligne sur fond plein, avec ses pièces en dessous.
- Cliquez sur le nom du fichier pour sélectionner toutes ses pièces.
- Toutes les commandes du menu Maillage et Dépliage automatique fonctionnent dans un ensemble tant que la sélection reste dans un seul fichier .pac.
- Si une pièce modifiée doit être reconstruite, elle utilise le maillage modifié à tous les niveaux de détail.
- Les rigs incompatibles et sorties vides sont refusés.
- Avant d’ouvrir un ensemble trop grand, CDMW indique les références dont le niveau de détail est réduit et pourquoi.
- Enregistrez un brouillon de l’ensemble pour le reprendre.

1. La sortie des ensembles n’a pas encore été testée en jeu.

- Les aperçus texturés appliquent les règles de matériau du jeu pour la teinture, les couleurs et symboles des couches, l’usure, les yeux, la peau, les cheveux et le feuillage.
- La Recherche d’objets ouvre les variantes de l’objet.
- Les aperçus en cache d’anciennes versions sont reconstruits à la première ouverture.

<a id="mesh_editor-2"></a>

### Pièces

- **Pièces** propose les mêmes commandes de menu contextuel que le [Panneau de scène](#archive_browser)même sur les pièces masquées.
- Cliquez dans le vide ou appuyez sur Échap si rien ne reste à fermer ou à annuler pour effacer la sélection.

- **Couleurs par pièce** et **Couleurs par îlot** se trouvent dans le menu ⋯ au-dessus de la liste des pièces et sous **Vue** > Affichage.
- Elles fonctionnent aussi en dehors de Morphologie et ajustement.
- Les pastilles de couleur identifient les pièces et les îlots ; désactivez l’option de couleur active pour revenir à l’affichage normal.

- **Couleurs par îlot** s’applique dans la vue d’édition et préserve la sélection, les ajustements en attente, les textures et les exports.
- La nouvelle géométrie locale reste grise jusqu’à la mise à jour de ses données d’îlots.

- **Ouvrir Pièces au survol** se trouve dans le même menu ⋯ et est désactivé par défaut.
- Activez-le pour ouvrir un inspecteur replié au survol d’une surface visible ; les préférences enregistrées sont conservées.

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

1. Utilisez Importer un remplacement... pour un maillage d'archive complet ou des parties sélectionnées.

- Associez chaque partie importée, puis choisissez **Conserver les matériaux originaux**, Matériaux existants du jeu ou **Matériaux et textures importés**.

> [!NOTE]
> Avec Matériaux existants du jeu, CDMW transplante des blocs de matériaux .pac_xml natifs et des références de textures du jeu depuis un autre élément du jeu vers votre fichier compagnon de remplacement sans dupliquer les fichiers DDS d'archive.

- Lors de l'import d'un GLB exporté depuis CDMW ou **Blender Bridge**, CDMW lit automatiquement la provenance intégrée du matériau de jeu et sélectionne par défaut Matériaux existants du jeu pour les assemblages ou armures multicouches.

1. Utilisez Sélectionner un matériau existant... (ou par partie Sélectionner un matériau... ou **Réinitialiser**) pour choisir n'importe quel shader donneur dans les archives chargées et inspecter son badge de teinture Ver2.

- Chaque partie cible du jeu ne contient qu'une seule enveloppe de shader : si plusieurs pièces importées ayant des shaders donneurs différents pointent vers la même partie cible, séparez-les sur des parties cibles distinctes ou choisissez un matériau partagé.
- L'apparence des couches et la teinture en jeu dépendent de l'élément et de l'emplacement cibles ; vérifiez vos assemblages exportés en jeu.

Si un import apporte des textures d'aperçu cuites de Blender provenant d'une armure Ver2 multicouche et que vous choisissez **Matériaux et textures importés**, CDMW avertit que les pixels d'aperçu cuits écrasent les shaders multicouches et les masques de teinture du jeu avec des textures albédo plates.

- Avec « **Matériaux et textures importés** », la surface importée reprend les textures ou valeurs de rugosité et de métallique du modèle lorsque son MTL ou son glTF en contient, et sinon la surface moyenne de la pièce du jeu qu'elle remplace : elle ne brille donc plus comme un miroir.
- « Rugosité » et « Métallique » partent de cette surface ; en déplacer un définit à la place une seule valeur pour toute l'importation, qui remplace les textures propres au modèle.
- Ils fonctionnent avec les matériaux d'équipement Ver2 utilisés par les armures et avec les matériaux standard de la plupart des créatures ; survolez-les pour savoir pourquoi ils sont indisponibles sur d'autres objets.

- Les matériaux PBR simples préservent les détails de rugosité et de métallicité sur les pièces Standard et Ver2 compatibles.
- Décochez cette option pour conserver les shaders d’origine.

- Les pièces auxiliaires, comme la pièce intérieure d’un casque nommée `_inside` gardent le matériau du jeu.
- Si l’association signale un de ces éléments, affectez l’importation à une pièce principale ou gardez les matériaux d’origine.

- « **Importer un remplacement** » lit les formats OBJ, DAE, glTF, GLB et FBX.
- Le FBX est converti avec le Blender choisi pour « Créer un nouvel objet » ; le premier FBX demande blender.exe.

Un modèle avec armature affiche un choix de « Poids » avant « **Appliquer le remplacement** » :

- **Conserver les poids importés** utilise les poids propres au modèle. Son armature doit être le squelette du jeu de ce modèle : choisissez « Exporter l’armature en GLB... » dans « **Pièces** », pondérez votre modèle sur cette armature dans Blender, sans déplacer, faire pivoter ni redimensionner les os.
- **Réduire à six influences** conserve les six os ayant les poids les plus élevés pour chaque sommet et rééquilibre ces poids. Un sommet du jeu peut en avoir six.
- **Déplacer vers les os parents** conserve les poids du modèle, mais déplace le poids d’un os que le modèle d’origine n’utilise pas vers son os parent le plus proche qu’il utilise. Ces sommets suivent alors rigidement cet os parent. Utilisez-le pour un modèle fusionné à partir de deux pièces du jeu, comme deux coiffures.
- **Ajouter des os au modèle (expérimental)** conserve exactement les poids et ajoute les os du jeu utilisés par le modèle à la liste d’os de ce modèle. Un modèle avec des os ajoutés n’a pas encore été testé en jeu ; testez-le donc avant de partager le mod.
- **Transfert depuis l'original** remplace les poids du modèle par ceux du modèle d’origine à la surface la plus proche. Cela fonctionne avec n’importe quelle armature, ou sans armature.

- Survolez un choix indisponible pour en connaître la raison, par exemple l’os le plus éloigné du squelette du jeu.
- Les pièces sans poids prennent toujours les poids de la pièce d’origine.
- Après « **Appliquer** », « **Poids de la dernière importation** » récapitule les opérations effectuées.

- Les poids transférés suivent la surface la plus proche ; les pièces rigides comme les cornes peuvent donc se déformer avec ce qu’elles touchent.
- Vérifiez-les dans « **Armature et poids** » et fixez-les au bon os à cet endroit.

- Les imports conservent leur taille et leur position décodées.
- **Fit to Original** est facultatif ; **Reset Placement** restaure le placement importé.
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

1. Sélectionnez les pièces dans la liste des pièces, ouvrez l’onglet Matériau en dessous, puis dépliez **Lueur**, Translucidité ou **Expériences de shaders**.

- **Îlots de maillage** est une liste distincte à côté de **Pièces**.
- Les options prises en charge dépendent du shader source capturé et des dépendances des matériaux.

> **ℹ️ Informations**
>
> Le jeu n’affiche pas la lueur sur les pièces translucides.

1. **Appliquer** prépare la modification ; Restaurer et Annuler/Refaire rétablissent les réglages antérieurs.

- Terminez, validez, puis utilisez **Créer un mod** pour inclure les fichiers associés des matériaux.

- Les pièces partageant une enveloppe de matériau nécessitent des réglages identiques.
- Restaurez les substitutions incompatibles avant de choisir une autre expérience.
- Les aperçus approximant les shaders du jeu, la réfraction, l’éclairage et l’animation peuvent différer en jeu.

- Dans **Expériences de shaders**les curseurs partent des valeurs d’origine.
- Les changements sont visibles pendant le déplacement du curseur.
- Réinitialisez un champ, choisissez un préréglage intégré ou enregistré, ou utilisez **Indice** pour choisir une variante de matériau.
- Utilisez **Copier les lignes** pour obtenir les valeurs source et **Afficher le matériau d'origine** pour comparer.
- **Remplacer...** accepte les DDS ou convertit les PNG, TGA, JPG ou BMP en DDS.
- La texture de remplacement est rechargée quand elle est de nouveau enregistrée.

- Pour passer au voile en filet ou au verre multicouche, utilisez **Réécrire avec le jeu de paramètres propre à ce shader**.
- Les couches Ver2 sont d’abord précalculées.
- **Remplacer entièrement le matériau (forcer)** peut réécrire d’autres matériaux d’équipement en conservant les textures choisies.
- La teinture et les couleurs de couche sont perdues.
- Ces conversions n’ont pas encore été testées en jeu.

- Sur le voile de mariée, utilisez **Échelle de l'épaisseur du fil**, **Intensité de la dentelle** ainsi que la répétition, le décalage et la rotation de la dentelle.
- **Taille d'écran du jeu** règle l’espacement du filet dans l’aperçu.
- Les modifications de dentelle n’ont pas encore été testées en jeu.

1. Utilisez **Masquer la surbrillance de sélection** (Maj+H) pour juger le matériau sans la couleur de sélection.

</details>

<a id="mesh_editor-5"></a>

<details>
<summary><strong>Paramètres des sommets</strong></summary>

1. Ouvrez l’onglet Sommet sous la liste des pièces et sélectionnez des sommets, arêtes, faces ou pièces.
1. Inspectez **Position**, **Coordonnées UV**, **Normales** et **Poids de skinning**, saisissez des modifications prises en charge, puis choisissez **Appliquer** pour valider le lot en une seule étape d’annulation.

- Abandonner efface les saisies en attente.

> **ℹ️ Informations**
>
> - La modification dépend du format, du LOD, de la correspondance avec la source et des possibilités de sortie.
> - Les canaux non pris en charge restent en lecture seule ; un lot rejeté ne modifie aucun sommet.
> - UV1 et les couleurs des sommets ne sont pas modifiables.
> - La modification des poids de skinning nécessite une structure PAC LOD0 prise en charge en mode « Exact » et une palette d’os résolue ; modifiez dans « **Armature et poids** » les poids des pièces ajoutées via « **Importer un remplacement** ».

</details>

<a id="mesh_editor-6"></a>

<details>
<summary><strong>Profils de tissu créés</strong></summary>

**Aperçu**

1. Choisissez l’outil Tissu, ouvrez « **Profil physique** » et choisissez une variante capturée.

> **ℹ️ Informations**
>
> Utiliser le profil dans l’aperçu charge les valeurs initiales prises en charge ; les curseurs d’aperçu ne modifient pas le mod.

**Modifier**

1. Sous **Modifier le profil pour le mod**, choisissez le groupe d’affectation partagé et le profil source, puis les valeurs brutes à remplacer.

- **Appliquer la modification du profil** et Restaurer l’affectation du profil prennent en charge Annuler/Rétablir.

> **ℹ️ Informations**
>
> **Terminer** et **Créer un mod** incluent le profil cloné, le catalogue et l’affectation du fichier associé ; une exportation PAC seule ne peut pas contenir ces fichiers associés.

> **ℹ️ Informations**
>
> La variante active du jeu n’est pas déduite.

> **⚠️ Avertissement**
>
> Modifier un profil ne crée ni guides de tissu ni liaisons osseuses, et le mouvement d’aperçu ne prouve pas le comportement en jeu.

</details>

<a id="mesh_editor-7"></a>

<details>
<summary><strong>Guides de tissu, épingles et formes de collision (expérimental)</strong></summary>

Ces outils fonctionnent sur un PAC d’origine du jeu.

> **⚠️ Avertissement**
>
> - Ils se trouvent dans l’outil Tissu, sous « **Fonctionnalités expérimentales** ».
> - Aucun d’eux n’a été vérifié en jeu, et le mouvement d’aperçu ne prouve pas le comportement en jeu.

- **Créer des guides de tissu** construit un nouveau maillage de guidage pour les pièces de tissu incluses à partir du LOD source que vous choisissez, jusqu’à 1 024 guides.
- Les guides ont besoin de quelque chose pour les retenir.

1. Cochez **Épingler les guides à Y ou au-dessus**, ou peignez des épingles : sous **Épingles de tissu**, choisissez **Pinceau d’épinglage** et faites glisser sur les endroits où le tissu est attaché.

- **Pinceau de désépinglage** retire des épingles, et **Épingler la sélection** épingle les sommets sélectionnés.
- Cochez ensuite Utiliser les épingles peintes et choisissez **Créer/mettre à jour des guides**.
- Les guides épinglés suivent les os et le reste oscille à partir d’eux.

> **ℹ️ Informations**
>
> Chaque pièce séparée a besoin d’une épingle ou d’un sommet au-dessus de la hauteur.

- Après avoir modifié les épingles, choisissez de nouveau **Créer/mettre à jour des guides** pour les utiliser ; le panneau vous le rappelle.
- Un triangle qui s'effondre lors de la soudure d'une couture, ou qui est trop fin pour être enregistré, est exclu des guides ; le panneau indique combien ont été ignorés sur chaque pièce, et le modèle lui-même reste inchangé.
- Les guides créés ainsi ne sont pas vérifiés en jeu.

- Formes de collision répertorie les formes avec lesquelles le tissu entre en collision.

1. Choisissez une forme et saisissez une nouvelle taille ou une nouvelle position, choisissez **Copier la forme** pour en ajouter une autre sur le même os, ou choisissez **Supprimer la forme**.

- **Mettre toutes les tailles à l’échelle** redimensionne toutes les formes en une fois.

1. **Appliquer les modifications de formes** prépare la modification et l’aperçu du tissu l’utilise ; Annuler/Refaire et **Restaurer les formes sources** rétablissent l’original.

- Terminez, validez, puis utilisez **Créer un mod** pour inclure le fichier modifié.

- Les formes propres à un modèle sont stockées dans son PAC et ne modifient que ce modèle.
- Les formes du corps et de la tête, chargées sous **Sources de collision**, se trouvent dans un fichier utilisé par tous les modèles de ce corps : **Créer un mod** inclut le fichier modifié, ce qui les modifie tous et entre en conflit avec les autres mods qui l’incluent.

> **ℹ️ Informations**
>
> Limites : une nouvelle forme ne peut être qu’une copie d’une forme existante, et son type ne peut pas changer.

- Les formes maillées peuvent être déplacées, copiées ou supprimées, mais pas redimensionnées.
- Chaque ensemble conserve au moins une forme, et un ensemble de corps ou de tête comportant des formes de tête en conserve au moins une.

> **ℹ️ Informations**
>
> Un ensemble de corps ou de tête contenant une boîte ou une forme maillée ne peut pas être chargé, et les fichiers de corps dont CDMW ne lit pas la structure sont refusés.

</details>

<a id="mesh_editor-8"></a>

<details>
<summary><strong>Outils de coiffure (expérimentaux)</strong></summary>

> **⚠️ Avertissement**
>
> Outils de coiffure est expérimental pour Kliff, Damiane et Oongka.

**Créer** démarre sur un cuir chevelu d’ajustement vide ; **Modifier** charge une coiffure existante.

> **⚠️ Avertissement**
>
> Les cheveux, les tables additives, les icônes personnalisées et le mouvement n’ont pas été testés en jeu et peuvent ne pas fonctionner correctement.

- **Modifier** affiche toutes les coiffures de la table du jeu du personnage.
- Une coiffure marquée « not offered by the barber » existe dans le jeu mais n’est pas proposée par son coiffeur ; un mod créé à partir d’elle est proposé, avec une icône empruntée.

> **ℹ️ Informations**
>
> - Une coiffure composée de plusieurs maillages est indiquée comme indisponible, et une coiffure dont le jeu ne fournit pas le maillage est omise.
> - Si la table ne peut pas être lue, la fenêtre de configuration nomme le fichier et la coiffure en cause.

Recharger les choix interroge de nouveau le catalogue d’archives.

- Dans **Créer**, activez Choisir le matériau et les textures donneurs... pour choisir le donneur fournissant le matériau, les textures et les bandes de mèches, et Conserver la calotte du cuir chevelu donneur pour garder la base ajustée du donneur comme couche rigide.

1. Utilisez « Dessiner les cheveux » pour ajouter des mèches à la main.

- Pour utiliser un maillage créé dans un autre logiciel, ouvrez « Configuration » et choisissez « Importer un maillage de coiffure personnalisé… » pour les fichiers GLB, FBX ou OBJ.

- L’outil « Dessiner les cheveux » fonctionne aussi bien pour **Créer** que pour **Modifier** une coiffure et propose **À main levée**, **Droit**, **Arc** et **Cercle**.

1. Utilisez **Lissage du tracé**, **Plier**, **Suivi du cuir chevelu**, **Portée de déplacement**, Section cible et Carte de mèche pour contrôler la forme et la bande UV ; Ctrl trace temporairement en s’écartant du cuir chevelu tout en gardant la collision active.

- Dans Apparence, **Appliquer la couleur des cheveux** met à jour l’aperçu et les textures DDS exportées, et Carte de mèche sélectionnée modifie la bande UV des mèches dessinées sélectionnées.

- Après **Préparer les sections de cheveux existantes**l’aperçu du mouvement peut jouer même si certaines sections sont dépourvues de guides.
- Ces sections suivent la tête.
- Définissez leur racine pour les faire osciller.

Une partie de matériau PAC contient au plus 65 535 sommets, et le panneau Outils de coiffure indique combien la partie en utilise.

> **ℹ️ Informations**
>
> Une coiffure dense utilise moins de sections de carte par mèche à l'approche de la limite, les mèches dessinées courtes prennent moins de points de guide, et les cheveux qui ne tiennent pas sont refusés avec la raison.

- Importer un maillage de coiffure personnalisé… ne convertit la coiffure que lorsque vous appliquez l'import, en une seule étape d'annulation ; annuler laisse les Outils de coiffure tels quels.
- Les cheveux convertis gardent Couleur des cheveux et l'édition des textures dans le panneau Outils de coiffure, et Pièces de référence affiche ou masque le buste du personnage pendant que vous ajustez les cheveux importés à la tête.

> **ℹ️ Informations**
>
> Les cheveux dessinés, générés et importés sont exportés comme cheveux statiques, car CDMW ne crée pas de guides de tissu pour les nouveaux cheveux.

Les cheveux d'origine du donneur gardent sa physique, sauf si vous les peignez en Statique.

- Appliquer le DDS édité… accepte un fichier PNG, JPG, WEBP, BMP ou DDS et le convertit à la taille, au format et au nombre de mips de la texture d'origine.
- **Appliquer la couleur des cheveux** recolore la texture ; en jeu, les teintures du coiffeur s'appliquent par-dessus.

- Après **Terminer l'édition du maillage**, **Créer un mod** propose Add New Barber Hairstyle (DMM Additive), Replace Existing Hairstyle (DMM Loose **Mod**) et Add New Barber Hairstyle (Full Tables Archive).
- Vous pouvez aussi personnaliser la racine d’actif, choisir une icône de coiffeur PNG, JPG, WEBP, BMP ou DDS et activer Envoyer directement vers le dossier mods de DMM.

- DMM affiche un mod Add New Barber Hairstyle (DMM Additive) sous forme de deux entrées, la coiffure et ses enregistrements d'objets ; activez les deux dans DMM 4.4.0 ou plus récent.
- Deux mods qui ajoutent une coiffure au même personnage peuvent utiliser le même emplacement chez le coiffeur.
- La façon dont le jeu gère ce cas n'est pas encore vérifiée, c'est pourquoi **Créer un mod** avertit quand il en trouve un.

> **ℹ️ Informations**
>
> Une coiffure qu'Add New Barber Hairstyle ne peut pas copier, par exemple ajoutée par un autre mod DMM ou sans fichier de physique des cheveux, est signalée dans le panneau Outils de coiffure à son ouverture.

Replace Existing Hairstyle peut toujours l'exporter.

</details>

<a id="mesh_editor-9"></a>

<details>
<summary><strong>Tatouages (expérimental)</strong></summary>

Tatouages place vos propres images sur la peau de Kliff, Damiane ou Oongka.

> **⚠️ Avertissement**
>
> Choisissez Tatouages (expérimental) en haut de l'Éditeur de maillage, puis un corps ou un visage.

L'outil s'ouvre dans l'onglet Tatouages, sous la liste des pièces.

> **⚠️ Avertissement**
>
> Les mods de tatouage n'ont pas été testés en jeu.

1. Choisissez Ajouter un motif... puis un PNG ou un DDS. Un fond transparent convient le mieux. Pour un dessin sur papier blanc, cochez Le blanc est transparent.
1. Choisissez Placer sur le corps et cliquez sur la peau. Glisser déplace le tatouage, Ctrl+Glisser le redimensionne et Maj+Glisser le tourne.
1. Miroir le répète sur l'autre bras ou l'autre jambe. Enrouler autour du membre le place tout autour comme une manche, et Ajuster à un tour complet fait se rejoindre ses deux bouts.
1. Choisissez Créer le mod de tatouage... puis le tatouage du jeu que votre motif remplace. Activez le mod dans votre gestionnaire de mods, puis choisissez ce tatouage chez le barbier.

- Le jeu réunit le cou, le torse, les mains et les pieds dans une seule texture de tatouage partagée.
- CDMW dessine votre motif dans chaque zone qu'il touche, pour qu'il continue par-dessus les coutures.
- Les mains et le cou y ont moins de pixels, les lignes fines y paraissent donc plus douces.

- La couleur, l'intensité, la position et la taille se règlent chez le barbier.
- Tous ceux qui portent le tatouage remplacé auront votre motif, et certains tatouages sont communs aux hommes et aux femmes.
- CDMW garde les tatouages de chaque corps pour la prochaine ouverture ; Enregistrer le projet de tatouage... les garde dans un fichier à vous.

Tant que Tatouages est activé, le corps est montré dans le même sens que dans le jeu : un texte s’y lit donc comme il s’y lira.

> **⚠️ Avertissement**
>
> Une application d’IA (expérimental) peut dessiner un motif pour vous ou reprendre une photo, un scan ou un tatouage terminé ; voir [Connexions IA (MCP)](#ai_connections).

</details>

<a id="mesh_editor-10"></a>

<details>
<summary><strong>Armature et poids</strong></summary>

1. Choisissez l’outil « **Armature et poids** » pour inspecter et corriger les poids de skinning d’un PAC en mode « Exact » ou des pièces ajoutées via « **Importer un remplacement** ».

- Le squelette du modèle est nécessaire ; « Navigateur d'archives » l’associe automatiquement.

1. Choisissez l’os actif ; **Rechercher des os** le trouve par son nom, et Choisir les os dans la vue 3D permet de cliquer plutôt sur un point d’os. **Couleurs de poids** montre son influence du bleu (0 %) à l’or (100 %).
1. Sélectionnez des sommets, puis utilisez « **Poids +** » ou « **Poids -** » avec « **Pas de poids** », « **Normaliser les poids** » ou « **Transfert depuis l'original** ».
1. Pour qu’une pièce rigide comme une corne suive un seul os, sélectionnez la pièce, choisissez cet os et augmentez son poids avec « **Poids +** » jusqu’à atteindre 100%.

La liste des os suit le squelette et démarre sur Modifiable (dans la palette PAC) : les os pour lesquels ce fichier stocke des poids, les seuls qui peuvent être pondérés.

> **ℹ️ Informations**
>
> Tous les os .pab ajoute les autres, chacun avec la raison pour laquelle il ne peut pas être pondéré, et Pondérés seulement montre les os qui déplacent ce maillage.

Pour un ensemble porté, un os est modifiable dès qu’une pièce le stocke.

**Vérifier et corriger les poids**

- **Vérifier les poids** sélectionne en un clic tous les sommets Poids nul, Non normalisé, Dépassement ou Tissu 4 emplacements.
- **Poids par sommet** liste chaque sommet sélectionné avec sa limite de 6 os (4 sur le tissu). Saisissez un poids pour le définir ; les autres os du sommet se partagent le reste.
- **Peindre les poids** propose les pinceaux Ajouter du poids, Soustraire du poids, Définir le poids et Lisser les poids : choisissez-en un et faites glisser sur le modèle. Chaque coup de pinceau est une étape d’annulation. Normalisation auto conserve la valeur de l’os actif et répartit le reste, et Symétrie G ↔ D peint aussi le côté symétrique.
- **Lisser la sélection**, **Définir / Remplir**, **Élaguer les minuscules**, **Miroir G → D** et **Miroir D → G** nettoient les sommets sélectionnés. Pour un miroir, sélectionnez le côté qui reçoit.
- **Transférer depuis la référence** copie les poids depuis la surface la plus proche d’une autre pièce ouverte, choisie dans Pièce de référence. **PAC donneur depuis les archives du jeu...** et **Fichier PAC donneur...** font de même depuis un PAC conçu pour le même squelette. Les os sont associés par nom, et les os absents de la palette de ce fichier sont ignorés.
- **Peindre les poids dans Blender (Expérimental)...** ouvre le maillage dans Blender en mode Weight Paint sur l’os actif. Renvoyez-le avec Vérifier et appliquer dans **Blender Bridge** ; les vérifications de la palette et des 6 / 4 os sont alors relancées.

**Tester les poids dans une pose**

- **Aperçu de la pose** plie le maillage pour que vous puissiez vérifier les poids. Utilisez Pivoter X, Pivoter Y et Pivoter Z sur l’os actif, ou un bouton de Poses de test (les mêmes poses que **Blender Bridge**, ici sous forme de rotations intégrées). **Réinitialiser** l’os et **Réinitialiser** toutes les poses l’annulent.
- **Charger un clip .paa...** lit une animation extraite, et **Depuis les archives du jeu...** en choisit un parmi les archives du jeu chargées. Utilisez Lire, Pause et Défilement ; Effacer le clip le retire.
- **Test de pose dans Armature**, dans les options de transposition inter-corps de Morphologie et ajustement, ouvre cette page avec l’aperçu de la pose activé.

- Un sommet du jeu contient six os, ou quatre sur un tissu.
- **Cadrer l’os** et **Cadrer l’influence** ne déplacent que la caméra.

> **⚠️ Avertissement**
>
> - **Aperçu uniquement :** une pose est affichée à l'écran et n'est jamais enregistrée.
> - **Terminer**, les exports, les brouillons et **Blender Bridge** conservent la pose de liaison.
> - Il s'agit du skinning propre à CDMW, et non de l'animation du jeu ; il ne montre donc pas comment l'objet se déforme en jeu.
> - Un transfert est refusé lorsque la sélection est éloignée de son donneur, et un donneur doit utiliser le squelette de ce maillage.
> - L'aperçu de la pose affiche un fichier à la fois : pour un ensemble porté, ouvrez une seule pièce.

</details>

<a id="mesh_editor-11"></a>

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

<a id="mesh_editor-12"></a>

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
> **Ajouter au Navigateur d'archives** ajoute le résultat dans **Parcourir les archives > Actions > Résultats modifiés...** pour la session actuelle ; ces entrées ne persistent pas après le redémarrage de CDMW.

<a id="mesh_editor-13"></a>

### Plusieurs maillages à la fois

1. Ouvrez un autre maillage pendant une modification en cours pour ouvrir un nouvel onglet.

- Chaque onglet conserve ses modifications, sa sélection, sa vue et son historique.
- **Terminer** et **Jeter** agissent sur l’onglet visible.
- À la fermeture d’un onglet ou de CDMW, une confirmation est demandée pour chaque modification en cours.

- Jusqu’à quatre onglets gardent leur vue 3D ouverte.
- Les autres vues rouvrent avec leurs modifications quand vous les sélectionnez.
- Si une étape dépasse son délai, seule la session de cet onglet redémarre.

<a id="mesh_editor-14"></a>

### Modifier les textures

- Cliquez **Textures** pour ouvrir la liste à côté de la vue 3D.
- Elle est fermée au départ et mémorise votre choix.
- Dépliez une pièce pour voir les miniatures, rôles, chemins dans le jeu et états de ses textures.
- Si plusieurs fichiers sont ouverts, chaque fichier est indiqué au-dessus de son groupe.
- Survolez une pièce ou une texture pour mettre la pièce en évidence sans la sélectionner.

- Double-cliquez sur une texture pour l’ouvrir ou remplacer celle qui est ouverte dans le panneau **Éditeur de textures** sous la liste.
- Les outils et leurs options sont en deux colonnes au-dessus de Sélection, Calques, Ajustements et Historique.
- La texture s’adapte au canevas, et le panneau reprend la taille de texte et les paramètres de l’Éditeur de maillage.

- Les deux panneaux peuvent être ancrés de chaque côté, détachés et redimensionnés.
- Ils mémorisent leur position.
- Masquer la liste agrandit l’éditeur ouvert à environ la moitié de l’Éditeur de maillage.
- **Textures** rétablit la liste à sa largeur précédente.
- **Fermer l'éditeur** ferme le panneau de l’éditeur et conserve les modifications.

- Les coups de pinceau et ajustements s’affichent sur le modèle au relâchement, y compris sur les couches, les détails et les masques de matériau.
- **Pas un seul fichier** ouvre la source d’une couleur composite ou vous demande d’en choisir une.

> [!NOTE]
> L’éditeur signale les textures qu’il ne peut pas afficher en direct.

- Avant de peindre, survolez l’avertissement à côté du nom du fichier pour voir les pièces qui partagent cette texture.
- La ligne d’état indique si les modifications sont conservées et liste les autres fichiers du jeu trouvés en arrière-plan par CDMW, comme avec **Trouver les références**.

- Pour peindre une seule pièce, sélectionnez ses faces sur le modèle, ou sa pièce dans la liste des pièces.
- Ouvrez ensuite la section Sélection du panneau Éditeur de textures et choisissez **Sélectionner depuis la sélection du maillage**.
- Les pixels que couvrent ces faces deviennent la sélection, combinés à la sélection existante selon le Mode de la section.
- C’est une seule étape d’annulation.

> [!NOTE]
> Les faces sélectionnées qui n’utilisent pas la texture ouverte sont ignorées, et les textures de détail sont refusées.

- Les UV hors de 0-1 sont ramenés dans 0-1, car le modèle répète la texture, même si la page UV n’affiche que 0-1.
- Quand des UV en miroir ou superposés placent d’autres faces sur les mêmes pixels, le panneau le signale, car peindre modifie aussi ces faces.
- Agrandissez la sélection d’un ou deux pixels pour couvrir les coutures de texture.

- Les modifications du maillage et de la texture partagent un historique.
- **Annuler** et **Refaire** et leurs raccourcis s’appliquent aux deux types de modification, y compris depuis le panneau de l’Éditeur de textures.
- Le modèle se met aussitôt à jour, et **Historique des actions** indique la texture modifiée.

- **Terminer** crée un brouillon qui conserve les modifications de texture.
- Si vous reprenez le brouillon après avoir redémarré CDMW, elles réapparaissent sur le modèle.
- Tant que le brouillon n’existe pas, l’état indique qu’elles ne sont pas conservées et une confirmation est demandée à la fermeture du maillage.

- **Créer un mod** peut construire un mod avec des modifications de texture seules.
- Chaque texture modifiée est écrite au chemin du jeu dans le même mod, avec son format, ses dimensions et ses niveaux mip d’origine.
- Les textures inchangées sont omises.
- Chaque ligne de texture modifiée indique **écrit**, **omis** ou **Bloqué**avec le motif et les autres fichiers du jeu touchés.

- Une texture est omise si aucune pièce du mod ne l’utilise, par exemple si ses pièces ont été supprimées, si **Inclure** est désactivé ou si seul le corps ajusté exclu l’utilise.
- Une texture bloquée arrête la construction.
- Les modifications de texture dans l’Éditeur de maillage n’ont pas encore été testées en jeu.

<a id="mesh_editor-15"></a>

### 3D PBR Paint (expérimental)

- Peignez la couleur, la rugosité, la métallicité, la normale, la hauteur, l'émissif et l'opacité directement sur le modèle, dans des calques qui restent modifiables.

1. Ouvrez l’onglet **Peinture** dans le panneau de droite, choisissez la pièce et un mode, puis **Démarrer la peinture 3D**.

- Le bouton gauche de la souris peint, le bouton droit oriente la vue.

- **Full PBR (précalculer les calques)** peint les cartes de couleur, de matériau et de normales de la pièce. Les modes de masque peignent un canal d'un masque Detail, Dye, Cutout Alpha ou EyeCover et laissent ses autres canaux inchangés.
- **Calques et masques intelligents** ajoute des calques de peinture et de remplissage. **Précalculer les cartes du maillage** précalcule l'occlusion ambiante, la courbure, les normales monde et les positions, que **+ Usure des arêtes**, **+ Crasse des creux** et **+ Poussière sur le dessus** comme masques.
- **Hauteur vers normale** transforme la hauteur peinte en détail de normale, vert vers le bas comme le jeu le lit. Les texels que vous n'avez pas peints gardent les normales propres de la pièce.
- **Pression du stylet** laisse la pression d'un stylet de tablette modeler chaque tampon. Une souris peint toujours à pleine pression.
- **Charger un PNG...** sous Décalque / Stencil charge une image à tamponner. Un décalque peint ses couleurs ; un stencil l'utilise comme masque. Il n'atterrit que sur les faces avant visibles par la caméra.

- Des UV qui se chevauchent ou en miroir placent plusieurs surfaces sur les mêmes texels, si bien qu'un trait à cet endroit les peint toutes.
- Le panneau avertit avant le premier trait.
- **Afficher le chevauchement UV** marque ces texels sur le modèle et **Chevauchement dans le canevas 2D** les marque sur le canevas UV.
- CDMW indique aussi quels autres fichiers du jeu utilisent les textures que vous peignez.

- **Appliquer au maillage** applique le résultat au modèle en une seule étape d'annulation, et **Appliquer et créer un mod DMM...** passe à **Créer un mod**.
- Une pièce Full PBR en calques est écrite comme matériau Plain PBR avec ses propres textures.

- Les calques sont conservés au fur et à mesure que vous peignez.
- **Terminer** les conserve dans le brouillon ; le panneau de l'éditeur de textures indique quand ils ne sont pas encore conservés, et la fermeture demande d'abord confirmation.
- Reprenez le brouillon et lancez 3D PBR Paint sur la même pièce pour retrouver les calques.
- Les cartes de maillage précalculées sont un cache local dans le brouillon : elles ne font pas partie du contenu portable du brouillon et sont précalculées à nouveau si elles manquent.
- **Réinitialiser la peinture** supprime les calques conservés de la pièce.
- Après le remplacement d'une texture d'une pièce Full PBR, les calques reviennent avec un avertissement ; sur un masque modifié autrement depuis leur peinture, ils ne sont pas remis.

- 3D PBR Paint n'a été vérifié que dans CDMW.
- Les matériaux Plain PBR ainsi que les masques Cutout Alpha et EyeCover peints n'ont pas été vérifiés en jeu.

<a id="mesh_editor-16"></a>

### Couleurs du matériau

La plupart des armures tirent leur couleur de teintes de leur fichier de matériau, qu’applique leur masque de couleur, et non d’une texture de couleur de base.

> [!NOTE]
> Peindre une texture ne change pas ces pièces ; Couleurs du matériau, si.

- Sélectionnez des pièces qui partagent un même matériau, puis développez **Couleurs du matériau** dans l’inspecteur.
- Choisissez une nouvelle couleur pour une ligne telle que **Teinte (masque rouge)**, puis choisissez **Appliquer les couleurs**. Toutes les pièces qui utilisent le matériau changent avec lui.
- Chaque couleur conserve sa force (alpha). Seules les couleurs que le matériau possède déjà sont listées ; aucune n’est ajoutée.
- **Restaurer les couleurs d’origine**, **Origine** ou **Annuler** rétablissent les couleurs source. **Créer un mod** écrit les couleurs dans le fichier de matériau du mod.

> [!NOTE]
> Les matériaux importés et les matériaux que les expériences de shaders réécrivent avec leurs propres lignes ne peuvent pas utiliser ces couleurs.

L’aperçu approche le masque de couleur du jeu ; les nouvelles couleurs n’ont pas été vérifiées en jeu.

<a id="mesh_editor-17"></a>

### Brouillons enregistrés et mods créés

- Un maillage ouvert depuis le Navigateur d'archives enregistre un brouillon chaque fois que vous choisissez **Terminer l'édition du maillage**, pour que vous puissiez fermer CDMW et reprendre plus tard.
- Les modifications encore ouvertes dans l'éditeur sont conservées à côté du brouillon jusqu'à ce que vous les terminiez ou les abandonniez ; si CDMW se ferme avant, l'éditeur reprend à partir d'elles la prochaine fois que vous ouvrez le brouillon.
- **Créer un mod** conserve aussi l'état d'édition avec le mod.

Au prochain démarrage après une fermeture inattendue, CDMW liste les brouillons enregistrés pendant vos modifications et propose d’ouvrir **Brouillons et mods** sur ces brouillons.

- Ouvrez **Brouillons et mods** depuis la liste des outils. **Continuer un travail précédent...**, dans l'Éditeur de maillage ou dans le menu du clic droit d'un maillage dans le Navigateur d'archives, l'ouvre également.
- Chaque ligne indique quand l'élément a été enregistré, son nom, le fichier du jeu, s'il s'agit d'un brouillon ou d'un mod créé, sa passe d'édition et s'il correspond aux fichiers actuels du jeu.
- Un build qui modifie plusieurs fichiers du jeu affiche le premier dans la colonne Fichier du jeu avec le nombre des autres ; son info-bulle et Détails listent chaque fichier. La colonne garde chaque nom de fichier entier et raccourcit les dossiers qui le précèdent.
- Sélectionnez une ligne et choisissez **Continuer l'édition**. CDMW sélectionne le fichier du jeu dans le Navigateur d'archives, puis restaure les pièces supprimées, la configuration Morphologie et ajustement et la forme ajustée.
- Choisissez **Nommer le brouillon...** dans l'Éditeur de maillage pour nommer le brouillon ouvert et choisir son projet. Dans **Brouillons et mods**, modifiez un nom, un projet ou vos notes sous Détails, puis choisissez **Enregistrer les modifications**.
- Choisissez **Nouveau projet...** pour regrouper des travaux liés, puis **Déplacer vers un projet...** pour y placer les brouillons et mods sélectionnés. Supprimer un projet conserve ses brouillons et ses mods.
- Choisissez **Dupliquer...** pour copier un brouillon et essayer une variante sans modifier l'original.
- Choisissez **Supprimer...** pour supprimer un brouillon. Pour un mod créé, **Retirer de la liste...** conserve le dossier du mod ; utilisez **Ouvrir le dossier** pour supprimer vous-même ses fichiers.
- Choisissez **Ajouter un dossier de mod...** pour un mod créé dans une version précédente ou par quelqu'un d'autre, y compris des maillages libres personnalisés hors jeu de base (affichés comme Fichier personnalisé (hors jeu de base)). **Continuer l'édition** ouvre son maillage terminé pour une nouvelle passe, avec matériaux, squelette et textures locaux ou du jeu.
- **Ajouter un dossier de mod...** ouvre aussi les mods qui ne contiennent que des fichiers de matériau pac_xml. Pour un grand dossier extrait, utilisez les filtres par nom et par shader du sélecteur de modèles.
- Sélectionnez au moins deux mods créés qui modifient des fichiers du jeu différents, comme deux pièces d’une même armure, puis choisissez Combiner en un seul mod... pour les écrire dans un nouveau mod. CDMW liste d’abord chaque fichier que contiendra le nouveau mod et indique s’il sera un mod en fichiers libres ou un groupe d’archives DMM ; si deux builds modifient le même fichier du jeu, il nomme le fichier et les deux builds et n’écrit rien. Indiquez un titre et un dossier nouveau ou vide en dehors du dossier du jeu, puis choisissez Combiner. Les mods sélectionnés restent tels quels et le nouveau mod apparaît à côté d’eux dans la liste. Annuler s’arrête à tout moment sans laisser de dossier.
- Créer un nouvel objet liste chaque paquet d’objet .cdmw qu’il enregistre, avec les paramètres utilisés pour l’enregistrer. Sélectionnez le paquet et choisissez **Continuer l'édition** pour l’ouvrir dans Créer un nouvel objet.
- Choisissez Ajouter un paquet d’objet... pour un .cdmw enregistré par une version antérieure ou par quelqu’un d’autre. **Continuer l'édition** reconstruit alors ses paramètres à partir du paquet. Les paquets créés par d’autres outils, comme les paquets de prefab ou de textures, sont listés mais ne peuvent pas être repris.
- Pour un paquet d’objet, **Retirer de la liste...** conserve le fichier .cdmw et supprime uniquement ses paramètres enregistrés.

Les mods combinés n’ont pas encore été testés en jeu.

- Si vous ouvrez un fichier du jeu qui a déjà des brouillons, CDMW pose d'abord la question, avant tout chargement.

1. Choisissez Reprendre pour le brouillon le plus récent, Recommencer pour modifier le fichier du jeu, ou **Choisir un brouillon...** pour en choisir un autre.

- Vos brouillons sont conservés dans tous les cas.

- Si le jeu a modifié le fichier depuis l'enregistrement du travail, CDMW vous demande confirmation avant de continuer à partir de sa copie enregistrée de l'ancien fichier.
- Une sauvegarde plus ancienne récupérée peut ne pas inclure la dernière modification.

- Un brouillon garde son historique Annuler après la fermeture de CDMW, jusqu'à 64 étapes et 256 Mio par brouillon.
- Les modifications non terminées gardées en cas de plantage comptent dans les 256 Mio, jusqu'à la moitié, et ne chassent jamais les trois étapes les plus récentes.
- Les fichiers de texture et de matériau que les brouillons partagent ne comptent pas.
- Annuler remonte les modifications que vous avez terminées, et Rétablir avance à nouveau.
- Les modifications non terminées reviennent dans l'éditeur en une seule étape : Modifications récupérées.
- Un maillage ouvert depuis le disque n'a pas de brouillon et ne garde son historique que tant qu'il est ouvert.

<a id="mesh_editor-18"></a>

### Exporter le fichier de maillage

1. Ouvrez **Sortie** et choisissez Exporter….
1. Sélectionnez GLB (.glb), FBX (.fbx) ou OBJ (.obj), puis un nom de fichier.

- GLB apparaît en premier pour les modèles avec squelette ; OBJ ne contient ni armature ni poids.

1. L’export enregistre les modifications en cours et leurs fichiers associés CDMW sans terminer l’édition.
1. Conservez ces fichiers ensemble.

- Pour réimporter un fichier modifié avec son fichier associé, choisissez **Ouvrir le paquet dans CDMW...** et sélectionnez son dossier.
- L’export séparé en .gltf n’est pas disponible.

1. Pour modifier dans un autre logiciel, conservez le GLB, FBX ou OBJ exporté avec ses fichiers associés CDMW.

- Un retour exact exige une identité stable des sommets et articulations ; les modificateurs de topologie peuvent l'invalider.
- Dans Blender, conservez les attributs _CDMW_VERTEX_ID pour GLB ou la couche UV CDMW_VERTEX_ID pour FBX, exportez les maillages et l'armature prévus et incluez toutes les influences des os.
- Aller-retour avec Blender, à la fin de ce sujet, donne les étapes et les réglages d'export de Blender.

<a id="mesh_editor-19"></a>

### Exporter le PAC sous…

- Après **Terminer l'édition du maillage**, choisissez Exporter le PAC sous… pour enregistrer uniquement le PAC sous un nouveau nom ou chemin.
- La destination complète est mémorisée ; les exports existants sont écrasés.
- Aucun dossier de mod ni rapport n'est créé.

Si la modification nécessite des fichiers associés ou plusieurs maillages, utilisez **Créer un mod**.

> [!NOTE]
> - La source d'origine ne peut pas être écrasée.
> - Renommer le PAC ne modifie pas les références dans les autres fichiers du jeu.

<a id="mesh_editor-20"></a>

### Créer un mod

- Construire un module écrit des paquets de fichiers libres pour DMM (Definitive Mod Manager).
- Les autres gestionnaires de mods ne sont plus pris en charge depuis la mise à jour du DLC d’octobre 2026.

**Créer un mod** inclut les fichiers associés générés nécessaires.

> [!NOTE]
> L'export d'un maillage seul peut être indisponible si ces fichiers ne peuvent pas l'accompagner.

- Les dossiers et ZIP existants ne sont pas écrasés.
- Si le résultat est incertain, inspectez la sortie finale avant de réessayer vers une nouvelle destination.

> [!WARNING]
> Si les changements de forme d’un PAC disparaissent lorsque la caméra s’éloigne, cochez « Appliquer les changements de forme à tous les LOD (expérimental) » dans « **Créer un mod** » ou sélectionnez le type de fichier pour tous les LOD dans « Exporter le PAC sous ».

Les maillages simplifiés et leurs liaisons sont conservés.

> [!NOTE]
> Vous devez utiliser la modification d’origine sans changement de topologie.

Vérifiez les raccords et l’ombrage en jeu.

- Les versions de CDMW antérieures à 0.12.0-alpha.6 ne conservaient que des triangles épars dans les LOD inférieurs : les maillages créés avec elles se désagrègent donc à distance.
- L’éditeur de maillage le signale à l’ouverture d’un tel PAC.
- Utilisez « **Terminer l'édition du maillage** », même sans autre modification, puis « **Créer un mod** » ou « Exporter le PAC sous » : les LOD endommagés sont reconstruits à partir du modèle complet.
- Le fichier devient plus volumineux.

1. Pour les conserver, désactivez « Reconstruire les LOD endommagés à partir du modèle complet » dans « **Créer un mod** ».

- Les LOD du jeu ou d’un autre outil ne sont jamais modifiés par cette opération.

- Après un **Ajustement**, Construire un module laisse de côté le corps sur lequel la tenue a été ajustée, y compris lors d'une passe d'édition ultérieure : le mod ne modifie que la tenue et les autres mods de corps continuent de fonctionner.
- Pour livrer aussi les modifications apportées au corps, activez **Inclure le corps** dans la fenêtre Construire un module.

> [!WARNING]
> **Conserver les couches en dessous (expérimental)**, dans la fenêtre **Créer un mod**, empêche un vêtement modifié de couper les couches que vous cochez, par exemple Lowerbody pour le pantalon sous un manteau raccourci, ou Nude pour la peau qu'un vêtement raccourci laisse désormais à nu.

- Le masquage de pièces entières ne change pas, donc un autre équipement peut encore masquer ces couches.
- Le mod livre partshrinkdesc.xml et entre donc en conflit avec les autres mods qui livrent ce fichier.

> [!NOTE]
> Testez en jeu ; l'aperçu ne le montre pas.

Si le vêtement ne rogne aucune des couches choisies, la construction omet les règles de rognage personnalisées et liste les couches réellement rognées.

1. Pour vérifier une exportation, rouvrez la sortie réellement terminée avec ses dépendances et comparez une modification connue.

> [!NOTE]
> Ouvrir l'entrée d'archive originale ou reprendre l'éditeur actif ne relit pas les octets exportés.

- L'apparence de l'aperçu et la validation du paquet restent distinctes des essais en jeu.

- Exporter le PAC sous… écrit uniquement le PAC terminé à l'emplacement choisi.
- Groupe d'archives DMM écrit le maillage sous forme de groupe d'archives dans un dossier de paquet que DMM sert par chemin ; rien n'est installé dans le jeu. Les coiffures sont toujours construites ainsi, avec leur choix chez le barbier.

1. Utilisez Textures pour modifier les textures ; Apparence des cheveux dispose aussi d’un transfert dédié pour l’édition DDS.
1. Utilisez Créer un nouvel objet pour une nouvelle identité d’équipement et Mouvement et combat pour le placement de l’équipement.

Éditeur de maillage suit la langue choisie pour l'interface.

> [!NOTE]
> La disponibilité des outils dépend toujours du format source, du LOD sélectionné et de la méthode de sortie.

<a id="mesh_editor-21"></a>

### Raccourcis clavier

- Cliquez d’abord dans la fenêtre pour que l’éditeur reçoive les touches.
- Les raccourcis attendent pendant la saisie dans un champ de texte, et une touche n’a aucun effet là où son bouton est indisponible.

- Outils : Q Sélectionner, G **Déplacer**, R **Rotation**, S **Échelle**, Shift+G Saisir, Shift+S Lisser, I Gonfler, P Pincer, Shift+W **Plier**.
- Sélection : 1, 2 et 3 choisissent Sommet, Bord et Face. B choisit Rectangulaire et C choisit **Pinceau**. A sélectionne tout, Alt+A efface la sélection, Ctrl+I l’inverse et L sélectionne les éléments liés. Ctrl avec plus ou moins du pavé numérique agrandit ou réduit la sélection. Shift+Z bascule entre Visible et **Rayons X**.
- Maintenez Shift pendant la sélection pour ajouter ; un Shift-clic bascule un élément. Maintenez Ctrl pour soustraire. Le réglage Opération reste inchangé.
- **Vue** : F ou le point du pavé numérique cadre la sélection et Home ajuste le maillage. Les touches 1, 3 et 7 du pavé numérique affichent l’avant, la droite et le dessus ; ajoutez Ctrl pour l’arrière, la gauche et le dessous.
- Historique : Ctrl+Z annule ; Ctrl+Shift+Z ou Ctrl+Y rétablit. Delete supprime la sélection, ou les cheveux sélectionnés dans les Outils de coiffure.
- Échap annule un geste, puis ferme un menu ouvert, puis revient à **Orbite**.

- Pour changer une touche, choisissez Raccourcis clavier... dans le menu **Vue** ou dans les Outils de coiffure.
- Cliquez sur un raccourci et appuyez sur les nouvelles touches ; Échap annule et Retour arrière le supprime.
- Une touche déjà utilisée passe à la nouvelle commande.
- Tout réinitialiser rétablit les valeurs par défaut.
- Les pages, les autres formes de sélection, les choix d’Opération et les outils de coiffure commencent sans touche.
- Les modifications sont conservées pour les sessions suivantes.

<a id="mesh_editor-22"></a>

### Aller-retour avec Blender

Ces étapes renvoient dans le même fichier du jeu un maillage du jeu que vous avez déplacé, sculpté ou remodelé dans Blender, à condition que chaque pièce garde les mêmes sommets.

1. Ouvrez le fichier du jeu dans l'Éditeur de maillage. Ouvrez **Sortie**, choisissez Exporter… puis GLB (.glb). Enregistrez-le dans un nouveau dossier vide.
1. Gardez ensemble dans ce dossier le GLB exporté et son fichier associé .meta.json, sans les renommer.
1. Dans Blender, choisissez File > Import > glTF 2.0 et ouvrez le GLB.
1. Remodelez le maillage en déplaçant, tournant, mettant à l'échelle ou sculptant ses sommets. N'ajoutez ni ne supprimez de sommets, et n'appliquez pas Subdivision, Decimate, Remesh ni d'autres modificateurs qui changent la topologie.
1. Sélectionnez les maillages du modèle et l'armature. Laissez de côté les formes qui servent seulement à afficher les os.
1. Choisissez File > Export > glTF 2.0. Sous Limit to, cochez Selected Objects. Sous Data > Mesh, cochez Attributes et réglez Use Vertex Color sur Active. Cochez Include All Bone Influences et laissez +Y Up activé.
1. Enregistrez par-dessus le GLB exporté, avec le même nom dans le même dossier.
1. Dans CDMW, ouvrez **Sortie**, choisissez **Ouvrir le paquet dans CDMW...** et sélectionnez le dossier. Vérifiez le résultat, puis choisissez **Terminer l'édition du maillage** et **Créer un mod**.

> [!NOTE]
> Si CDMW refuse le fichier, le message nomme la pièce dont les sommets ne correspondent plus.

- Annulez le changement de topologie dans Blender, ou exportez à nouveau et refaites la modification.
- Renvoyez un maillage dans le format exporté : GLB en GLB, FBX en FBX.
- Pour FBX, gardez la couche UV CDMW_VERTEX_ID.
- Blender peut séparer des sommets partagés sur les zones plates ; CDMW les réunit à nouveau au retour du GLB.

Pour ajouter ou retirer de la géométrie, ou utiliser un autre modèle, utilisez plutôt Importer un remplacement…, comme dans le deuxième exemple ci-dessous.

<a id="mesh_editor-23"></a>

### Exemples concrets

**Retirer une cape d'une tenue**

1. Dans le Navigateur d'archives, trouvez le PAC de la tenue et choisissez **Ouvrir dans l'Éditeur de maillage**.
1. Activez **Couleurs par pièce** dans le menu ⋯ au-dessus de la liste des pièces pour voir quelle pièce est la cape.
1. Décochez **Mod** ou **Inclure** pour cette pièce. La masquer avec **Vue** la cache seulement dans la fenêtre d'affichage.
1. Vérifiez l'**Aperçu de la sortie**. La cape doit avoir disparu.
1. Choisissez **Terminer l'édition du maillage**, puis **Créer un mod**.
1. Dans DMM, activez le mod et montez-le, puis vérifiez la tenue en jeu.

> [!NOTE]
> Si vous ne pouvez pas décocher la pièce, survolez-la pour voir pourquoi ; un LOD inférieur que CDMW ne sait pas faire correspondre empêche d'exclure une pièce.

**Mettre votre propre modèle à la place d'un maillage du jeu**

1. Ouvrez dans l'Éditeur de maillage le fichier du jeu que vous voulez remplacer.
1. Pour un modèle qui se plie avec le corps, ouvrez **Pièces** et choisissez Exporter l’armature en GLB…. Dans Blender, importez ce GLB, ajustez votre modèle dessus et attribuez ses poids à son armature. Ne déplacez, ne tournez et ne mettez pas à l'échelle les os.
1. Exportez votre modèle depuis Blender en GLB, avec l'armature.
1. Dans l'Éditeur de maillage, choisissez Importer un remplacement… et sélectionnez votre fichier. Associez chaque pièce importée à une pièce du jeu.
1. Choisissez **Conserver les matériaux originaux** pour l'aspect du jeu, ou **Matériaux et textures importés** pour les vôtres. Avec les vôtres, augmentez la Rugosité si la surface brille comme un miroir.
1. Sous Poids, choisissez **Conserver les poids importés** si vous avez attribué les poids de votre modèle à l'armature exportée. Sinon, choisissez **Transfert depuis l'original**.
1. Choisissez **Appliquer le remplacement**. Vérifiez les pièces rigides dans **Armature et poids**, puis l'**Aperçu de la sortie**.
1. Choisissez **Terminer l'édition du maillage**, puis **Créer un mod**, et testez le mod en jeu.

L'import garde la taille et la position avec lesquelles il a été exporté ; **Ajustement à l'original** le place sur le maillage du jeu, et **Réinitialiser le placement** annule cela.

#### Références

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/README.md)
- [SHADER_CONTROLS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/SHADER_CONTROLS.md)

[↑ Contenu](#contents)

---

<a id="guide-placement-and-animations"></a>

## Mouvement et combat

<a id="placement_studio"></a>

- **Mouvement et combat** (Création ; anciennement Placement et animations) modifie l’endroit où un personnage porte une arme, les animations associées, le déroulement et le combat de ses mouvements, et permet même de créer ou modifier des `.paa` clips, puis enregistre le tout en un seul mod pour DMM.

1. Choisissez le **Personnage**, **Arme** et **Emplacement** en haut lors du port d’équipement ; sur **Mouvements et animation** la barre supérieure affiche le mouvement actif et les actions contextuelles **Annuler / Rétablir** (`Ctrl+Z` / `Ctrl+Y`), avec **Vue 3D / Graphe de combos / Scindé** au-dessus de la vue 3D et les contrôles de lecture en dessous.

- Le panneau droit contient quatre onglets : **Port et ajustement**, **Mouvements et animation**, **Votre mod** et **Armature & diagrammes**.
- Les fichiers du jeu sont uniquement lus.

**Déplacer une arme ailleurs sur le corps**

1. Ouvrir **Port et ajustement > Porter**. **Où il est suspendu** montre où l’arme est portée et quelle main la tient. Les points manquants sont expliqués, comme le point du mousquet de Kliff au féminin ajouté par un autre mod. CDMW peut déplacer les points présents dans les fichiers du jeu.
1. Choisissez un endroit dans **Déplacer vers**. Le pied de page indique ce que fait le déplacement ; survolez-le pour voir chaque ligne et chaque fichier qu’il modifie.
1. Laissez **Refléter de l’autre côté** coché pour un corps qui tient l’arme de la main gauche, comme Damiane ou un Kliff féminin. Un nouveau point d’attache suspend alors l’arme à l’endroit symétrique.
1. Appuyez sur **Déplacer l’objet**. L’arme et son étui se déplacent ensemble, et rien d’autre de ce qui est suspendu à cet endroit ne bouge avec eux.
1. Facultatif : vérifiez les chevauchements sous **Vérifier l’ajustement**, ou essayez une armure dans **Port et ajustement > Armure**.

**Affiner la position ou l’angle**

- Sous **Porter > Réglage fin**, choisissez dans **Ajuster** pour déplacer le point de l’objet ou celui du corps. Un point corporel partagé déplace tous les objets cités dans la note et peut être enregistré.
- **Par-dessus l’autre épaule** symétrise un point dorsal sans équivalent dans chacun des fichiers du corps ; **Suspendre comme…** copie le point d’un autre objet dans le fichier de l’objet sélectionné ; **Dans le dos** décale un type d’objet sur un point dorsal partagé tout en gardant ses fichiers synchronisés.
- Saisissez une valeur pour **Position** ou **Angle**, utilisez **Décaler** et **Tourner**, ou choisissez **Déplacer**, **Rotation** ou **Inclinaison** au-dessus de la vue et faites glisser l’objet. Clic droit ou Alt+glisser fait pivoter la vue ; basculez **En main** / **Ranger** au-dessus de la vue et utilisez **Afficher** en dessous pour le squelette, les étiquettes et les maillages.

> [!NOTE]
> Une modification manuelle d’un point d’objet utilisé par plusieurs emplacements dans le même fichier ne peut pas être enregistrée.

1. Utilisez **Déplacer l’objet** pour modifier uniquement cet emplacement.

- Les nouveaux réglages de port n’ont pas encore été testés en jeu.

**Remplacer les dégainés et corriger le timing de transfert**

1. Ouvrir **Port et ajustement > Remplacer les dégainés** , appuyez sur **Trouver les dégainages adaptés** ou **Utiliser les animations d’une autre arme…** avant toute modification.
1. Ouvrir **Port et ajustement > Synchronisation temporelle** et appuyez sur **Mesurer** pour analyser chaque dégainé et rengainé ; sélectionnez des lignes et appuyez sur **Déplacer la sélection** ou **Tout déplacer au contact**. Les quasi-correspondances ne sont déplacées que si elles sont sélectionnées.

**Parcourir les mouvements, diagrammes d’action et animations**

1. Ouvrir **Mouvements et animation > Mouvements**.

- Le bouton **En cours d’édition** barre au-dessus des sous-onglets affiche toujours le mouvement chargé, le diagramme, l’index d’animation, la durée et toute modification non enregistrée du clip :

- **Ensembles jouables**: choisissez un ensemble et cliquez sur un mouvement pour charger sa chronologie et le lire aussitôt en 3D.
- **Tous les 558 diagrammes**: chaque diagramme d’action, y compris les boss et PNJ ; les diagrammes de Kliff et de Damiane conservent **Port et ajustement**, tandis que les armatures étrangères s’affichent en squelette seul avec un bouton **Retour au personnage** .
- **Clips .paa bruts**: filtrez n’importe quel clip d’animation des archives par armature, type ou nom et lisez-le directement.

**Changer la vitesse de lecture des mouvements**

1. Ouvrir **Mouvements et animation > Définir la vitesse** et définissez des facteurs de 0,1x à 5x pour tout un ensemble, un type de mouvement, **Mouvements nommés** ou un seul mouvement ; choisissez **Tous les ensembles listés** ou **Partir de…** préréglages pour la mise à l’échelle par lot, ou ouvrez un mod de vitesse antérieur.
1. Laissez **Modifier aussi les diagrammes liés** cochée afin que les mouvements partagés soient mis à l’échelle ensemble, puis appuyez sur **Ajouter à Votre mod**.

**Chronologie du Séquenceur et inspecteur d’événements**

1. Quand **Mouvements et animation** est ouvert, le **Séquenceur** s’étend sur toute la largeur en bas de la fenêtre. Les pistes sont regroupées en **Combat**, **Audio et effets** et **Autres événements** sections avec une **Sons** piste, **Afficher toutes les pistes** bouton, **Secondes / Images** et des contrôles de zoom.
1. Cliquez sur une piste vide pour déplacer la lecture, faites glisser le bord d’une barre pour la recaler, son corps pour la déplacer, double-cliquez une barre sonore pour écouter l’audio Wwise, ou cliquez sur **+ Ajouter à la tête de lecture** pour insérer un événement ou une fenêtre sûre du diagramme.
1. L’éditeur de graphes d’actions et la chronologie affichent les identifiants des balises d’image et leurs noms connus. Après avoir modifié le minutage d’un clip, vérifiez les graphes et espaces de mélange indiqués. Dans Espaces de mélange, comparez la fin du graphe et les plages de vitesse à la dernière phase du clip 0. Les avertissements sont des estimations et ne modifient jamais les autres fichiers.
1. Cliquer sur une barre bascule vers **Mouvements et animation > Événement**, affichant des contrôles conviviaux (sélecteur de sons Wwise avec préécoute, sélecteurs de référence de diagramme, curseurs/indications), **Seulement ce mouvement** / **Appliquer à tous** périmètre, **Dupliquer** / **Supprimer** et un panneau dépliable **Champs avancés / bruts** tiroir.
1. Dans la vue centrale, **Vue 3D / Graphe de combos / Scindé** ouvre les nœuds et branches locales du diagramme ; les pistes vers des diagrammes externes et des ensembles partagés sont comptées à côté du graphe.

> [!NOTE]
> La signification des champs au-delà des types et décalages enregistrés n’est pas prouvée en jeu, et les branches ne peuvent être ni ajoutées, ni supprimées, ni dupliquées.

**Créer ou capturer des animations (Capture de mouvement et Animer)**

1. Ouvrir **Mouvements et animation > Animer**. Les pistes de combat et les pistes d’images clés multi-os apparaissent ensemble dans le Séquenceur inférieur. Sous **Créer et capturer**:  Appuyez sur **Marionnette webcam en direct** pour relier directement votre webcam au personnage 3D à 30 FPS et observer en direct le personnage, le point d’attache actif de l’arme (rangée ou en main) et les points de fixation suivre vos mouvements avant d’enregistrer. Calibrez votre orientation avec **Calibrer la position neutre**, ajustez en direct le lissage et les options haut du corps/prise de l’arme/miroir, enregistrez avec compte à rebours, rognez directement sur le squelette 3D (**Définir le début** / **Définir la fin**), puis cliquez sur **Appliquer à la chronologie**. Appuyez sur **Suivre une vidéo / Studio…** pour suivre les mouvements humanoïdes depuis une `.mp4`/`.mov` (avec découpe début/fin) ou une webcam en direct grâce aux modèles de pose CPU ONNX téléchargés à la première utilisation (**Rapide / Webcam BlazePose 3D** ou **Haute précision / Vidéo RTMW3D-L Corps + Mains**, ou parcourez un fichier local `.onnx` fichier). La capture automatique cible les squelettes humanoïdes standard ; `Bip01` et conserve les jambes dans une posture neutre lorsque seul le haut du corps est dans le cadre ; les squelettes de monstres ou de boss sont refusés proprement. Appuyez sur **Importer Mocap…** pour recibler `.bvh`, Mixamo/SMPL/VRM/Character Creator/Unreal/Rigify/CMU `.glb`/`.gltf`, natif `.fbx` (avec sélecteur de prise ; Blender n'est utilisé que si l'assistant natif est indisponible), ou **Motion Pack** (`.fapspack` / `.motion`) sur `Bip01`, avec un tableau de correspondance d’os modifiable pour les armatures personnalisées. Appuyez sur **Modifier dans Blender** pour les allers-retours glTF 2.0 via **Blender Bridge**, ou ouvrez **+ Plus…** pour **Animation vierge (Pose de liaison)**, **Maintenir la pose actuelle**, **Copier l’animation en cours**, **Rediriger un .paa depuis un autre squelette…**, ou **Exporter un Motion Pack (.fapspack)…**.
1. Sous **Ajuster le mouvement**, ajuster en direct **Nettoyage Mocap** filtres (**Lissage**, **Verrouiller sur place**, **Haut du corps uniquement** par-dessus les jambes du jeu, **Conserver la prise de l’arme** pour préserver la prise d’épée et des doigts, **Verrouiller les pieds au sol** IK, **Ajuster les contacts et dégagements**, **Limites articulaires anatomiques**, et **Fondu de boucle**) ainsi que **Speed**, rognage, maintien, distance, lacet et symétrie G↔D. Si la durée du clip diffère du mouvement ouvert dans le diagramme, la bannière au-dessus de la chronologie propose **Mettre à jour la fin du mouvement** ou **Mettre à l’échelle événements et fenêtres**.
1. Ouvrez le tiroir replié **Avancé / Édition manuelle** que pour parcourir les clips bruts, poser des clés manuelles via le gizmo 3D, copier/coller/inverser des poses, utiliser l'IK Atteindre/Fixer (avec **Suivi du buste** et **Limites articulaires**), **Emprunter des parties du corps**, **Enchaîner une autre animation**, ou des expressions additives `B_face_com` **Expressions faciales**.
1. Les clips capturés/importés utilisent par défaut **Ce mouvement uniquement (.paa personnalisé — expérimental)** lorsqu’un mouvement de diagramme est ouvert (ou **Remplacer le .paa d’origine partout**), puis appuyez sur **Ajouter à Votre mod** ou **Exporter en .paa…**. Le suivi monocaméra peut présenter des oscillations de profondeur lors des rotations ou occlusions, et les clips nouveaux ou capturés restent uniquement en aperçu jusqu’à vérification en jeu.

**Espaces de fusion, Armature & diagrammes et Votre mod**

1. **Armature & diagrammes** contient **Points d’attache**, **Os entraînés**, **Comportement de l’armature**, **Diagrammes d’action**, **Fichiers modifiés** et **Espaces de fusion**.
1. Ouvrir **Votre mod** pour passer en revue en clair chaque modification de port, clip, diagramme, vitesse et fusion, décocher ou **Supprimer** objets, puis appuyez sur **Enregistrer comme mod DMM**. Montez le mod dans DMM et vérifiez la liste de contrôle README générée en jeu.

> [!WARNING]
> - **Expérimental :** modifiés et nouveaux `.paa` animations, pointeurs de clips personnalisés par mouvement, Atteindre, Fixer, enchaînements, poses au gizmo d’os, modifications d’événements/fenêtres/valeurs/structure/fusion, modifications de port et mods enregistrés depuis **Votre mod** n’ont pas été testés en jeu, sauf vérification via Live **Edit**.
> - Les fenêtres de vitesse et le taux de vitesse de diagramme ont fonctionné en jeu via Crimson Live **Edit**.
> - Les aperçus dans CDMW ne prouvent jamais le comportement en jeu ; testez les mods en jeu.

[↑ Contenu](#contents)

---

<a id="guide-speed-and-prefabs"></a>

## Vitesse & prefabs (déplacé)

<a id="speed_prefabs"></a>

**Vitesse et prefabs** n’est plus un onglet distinct :

- **Vitesse d'animation** ont été déplacés vers **Mouvements et animation > Définir la vitesse** dans [Mouvement et combat](#placement_studio).
- **Tables du jeu** (vitesses de déplacement de l’IA et objets poussés) peuvent être modifiées via **Modifier les valeurs des tables du jeu...** dans [Navigateur d'archives](#archive_browser).
- Pour chaque `.prefab` fichiers, faites un clic droit sur un `.prefab` dans [Navigateur d'archives](#archive_browser) et choisissez **Ouvrir l’inspecteur de prefab (dialogue rapide)...**.

Les étapes de chaque page se trouvent dans sa nouvelle section.

> [!WARNING]
> Les applications IA accèdent toujours à Vitesse et Prefabs via les outils de vitesse expérimentaux.

[↑ Contenu](#contents)

---

<a id="guide-audio-and-voiceover"></a>

## Audio & voix off

<a id="audio_studio"></a>

- **Audio & voix off** (Création) affiche l’audio Wwise du jeu avec des noms lisibles et transforme les modifications sonores en mods DMM.
- Les archives du jeu sont seulement lues ; les pages n’écrivent que par l’exportation du mod de fichiers libres.

**HIRC & événements**

1. Choisissez une banque de sons par son nom. Les noms proviennent des propres fichiers de noms de sons du jeu : un événement affiche donc son nom et pas seulement un numéro.
1. Ouvrez un événement pour voir ses actions, conteneurs, sons et médias. Sélectionnez un son pour l’écouter : la forme d’onde montre les points de boucle et les repères, et Lire et Arrêter le contrôlent.

**Mixeur de bus**

- Mixeur de bus liste les bus de la banque de sons d’exécution du jeu.
- Modifiez le gain propre d’un bus (BusVolume) ou le volume des sons acheminés directement vers lui (Volume), puis cliquez sur Écrire le mod de fichiers libres.... Recharger relit la banque.

**Voix off & script**

1. Filtrez les répliques vocales par locuteur, langue et jeu de base ou DLC ; Répliques nommées seulement masque les sons numérotés. Le nom de fichier de chaque réplique nommée est le locuteur, un trait de soulignement et la clé de son sous-titre : le sous-titre s’affiche donc à côté.
1. Lire écoute une réplique. **Modifier le sous-titre dans Modifier les traductions** ouvre son texte. **Exporter WAV + script...** enregistre des fichiers WAV et une feuille de script ; **Annuler l’exportation** l’arrête.
1. **Ajouter au remplacement par lot** envoie une réplique vers la page suivante.

**Lot & configs**

1. Dans Remplacement par lot figurent les répliques vocales que vous avez envoyées avec **Ajouter au remplacement par lot**. Choisissez **Choisir le remplacement...** pour chacune, ou **Associer des fichiers depuis un dossier...** pour associer les fichiers par nom ; Supprimer retire une réplique.
1. Un remplacement peut être un .wem que vous avez créé, ou un WAV que CDMW écrit en PCM 16 bits. Le jeu lit les répliques vocales en Wwise Vorbis ; une réplique vocale remplacée par autre chose qu’un .wem nécessite donc votre propre installation Wwise : définissez ou Détectez le chemin de son WwiseConsole.exe, et cochez l’option Vorbis si vous voulez que les effets sonores et la musique soient aussi encodés en Vorbis. Sans cela, un tel remplacement est refusé.
1. **Vérifier le lot** liste ce que fera chaque élément et les éventuels problèmes ; ensuite, Écrire le mod de fichiers libres... crée le mod DMM.
1. Configs sonores affiche les fichiers de configuration sonore du jeu en lecture seule.

> [!NOTE]
> CDMW n’inclut pas d’encodeur Wwise et ne modifie pas les paramètres de DMM.

> [!WARNING]
> - **Expérimental :** les mods audio issus de cet outil n’ont pas été testés en jeu, hormis des vérifications antérieures montrant que les volumes de banque et le gain de bus de la banque init prennent effet.
> - CDMW a vérifié qu’il lit chaque fichier de noms de sons et résout chaque nom de banque et d’événement, et qu’il associe 72 601 des 74 966 répliques vocales anglaises à une clé de sous-titre ; il n’a pas vérifié comment une réplique vocale remplacée, un flux WwiseConsole ou un changement du mixeur se comportent dans le jeu en cours d’exécution.
> - Les fichiers de noms sont en lecture seule, car le jeu ne lit pas de noms modifiés dans ces fichiers.
> - Les applications d’IA peuvent lire les noms, événements, banques, bus et répliques vocales grâce aux outils audio expérimentaux.

#### Références

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/audio_studio/README.md)

[↑ Contenu](#contents)

---

<a id="guide-morph-and-refit"></a>

## Morphologie et ajustement

<a id="morph_refit"></a>

- Ces étapes s’ajoutent à celles de Morphologie et ajustement dans [Éditeur de maillage](#mesh_editor).
- Les fichiers du jeu sont uniquement lus.

**Utiliser un autre corps**

1. Charger le corps... ouvre le sélecteur d’archives. Ouvrez **Autre source de corps** à côté de Charger le corps et choisissez **Mod de corps DMM...** ou **Fichier .pac local...**.
1. Sélectionnez le corps dans la fenêtre Charger le corps. Définissez Armature lorsqu’un fichier n’a pas de chemin de personnage, puis cliquez sur Charger le corps. Le corps ne pilote que l’ajustement : **Inclure le corps** reste désactivé, le mod ne le livre donc jamais.

**Transposer une tenue sur une autre armature**

1. Inter-corps / Transposer la tenue s’ouvre lorsque le corps et la tenue appartiennent à des armatures différentes. Il compte les os qui correspondent et montre en quoi les proportions diffèrent.
1. Poids de skinning propose **Reciblage intelligent hybride (conserver les poids de la tenue)** ou Transfert complet des poids du corps cible (près du corps).
1. **Transposer la tenue** lance la transposition. **Refuser les os que le squelette du corps n’a pas (recommandé)** reste coché ; **Ajuster sans transposition** saute la transposition.
1. Ajustez la tenue, puis **Précalculer**, Terminer l’édition du maillage et **Créer un mod**. Pour un objet distinct, cochez Puis ouvrir la tenue dans Créer un nouvel objet, peut être porté par Damiane (ou le nom de la cible). Sans cela, **Créer un mod** remplace le fichier propre à la tenue.

Reciblage intelligent hybride déplace chaque ligne de skinning vers des os que possède le squelette cible, jusqu’à 6 par sommet (4 sur le tissu), et n’ajoute aucun os à la tenue.

> [!NOTE]
> Un os absent du corps refuse la création sauf si vous décochez la vérification ; les emplacements inutilisés sont alors nommés et non testés.

**Copier les oscillations du corps et modifier ce que la tenue masque**

1. **Transférer les oscillations du corps à la tenue**, sous **Transférer les oscillations du corps (expérimental)** dans **Créer un mod**, rapproche les oscillations de la tenue de celles du corps là où elle repose sur la peau, sans jamais les diminuer. Force, **Distance maximale à la surface** et Zone définissent l’ampleur. **Restaurer les oscillations d’origine** annule l’opération.
1. **Utiliser une autre balise de rétrécissement d’origine pour cette tenue**, sous **Masquage du corps (balise de rétrécissement, expérimental)**, nomme les couches que la balise choisie masque. **Règle personnalisée (avancé)** livre le fichier partagé partshrinkdesc.xml et peut entrer en conflit avec d’autres mods ; elle ne peut pas être combinée avec Conserver les couches en dessous.

**Réajuster plusieurs tenues**

1. **Options de transposition et de création (expérimental)**, dans l’onglet **Ajustement**, contient la **File d’attente du lot**. Cliquez sur **Ajouter une tenue…** pour chaque PAC de tenue.
1. **Regrouper dans un seul pack DMM** rassemble les tenues qui ont réussi. Cliquez sur **Démarrer le lot** pour ajuster chacune avec la transposition, le transfert d’oscillations et le masquage du corps enregistrés ; **Annuler le lot** l’arrête.

- Réussi : aucun point échantillonné ne se trouve derrière la peau, et aucun avertissement de peau.
- Réussi avec avertissements : notes de peau, ou un écart inférieur au dégagement demandé.
- Retouche manuelle requise : la vérification était indisponible ou un point se trouvait à plus de 2 mm derrière la peau. **Afficher dans Parcourir** le sélectionne.
- Échec : la tenue n’a pas pu être ajustée ou créée. Les autres continuent.

> [!WARNING]
> - **Expérimental :** les transpositions, le transfert d’oscillations, le masquage du corps et les résultats par lot sont vérifiés sur des fichiers de test et par lecture des fichiers du jeu, pas en jeu.
> - Le skinning d’une tenue transposée, le déplacement des oscillations, ce que masque une balise de rétrécissement et l’ajustement sur un corps DMM sont inconnus.
> - Réussi est une vérification par échantillonnage, pas un test de collision.
> - Un ensemble porté accepte Charger le corps et la transposition, mais pas Options de transposition et de création.

#### Références

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/README.md)

[↑ Contenu](#contents)

---

<a id="guide-blender-bridge"></a>

## Blender Bridge

<a id="blender_bridge"></a>

- **Blender Bridge** (Éditeur de maillage, menu Blender) relie le maillage ouvert à Blender via le module complémentaire fourni **CDMW Bridge** .
- Vous modifiez dans Blender et renvoyez le résultat, et CDMW le vérifie avant de toucher au maillage.
- Blender n’écrit jamais de fichiers du jeu.

**Modifier un maillage dans Blender**

1. Cliquez une fois sur **Choisir blender.exe...** à l’étape Modèle de Créer un nouvel objet. Le pont utilise ce Blender enregistré.
1. Ouvrez le menu Blender dans la barre supérieure et cliquez sur **Installer / mettre à jour Bridge dans Blender**. Cela installe l’extension dans votre Blender et n’y modifie rien d’autre.
1. Cliquez sur **Modifier dans Blender**. CDMW lance Blender, ou envoie le maillage au Blender déjà lié.
1. Dans Blender, ouvrez l’onglet CDMW de la barre latérale. Les problèmes apparaissent d’eux-mêmes sous la pièce choisie, chacun avec des boutons qui le réparent en une seule étape d’annulation.
1. Cliquez sur Envoyer à CDMW.
1. De retour dans CDMW, cliquez sur **Examiner le retour de Blender**. Il liste, pour chaque pièce, les sommets déplacés, les normales, les UV0 et les poids, ainsi que les avertissements éventuels.
1. Cliquez sur **Appliquer** pour les modifications compatibles, y compris les changements de topologie. Utilisez **Importer un remplacement** pour associer les pièces manuellement. Une seule annulation restaure le maillage et les textures. **Jeter** la supprime. Si le maillage change ou si Blender envoie une autre version, vérifiez à nouveau la version en attente avant d’appliquer les modifications ou d’importer un remplacement.

Si les deux côtés ont changé, choisissez **Appliquer la version de Blender** ou **Mettre plutôt à jour Blender**.

**Application rapide, ensembles et textures**

- Dans Blender, réglez Limite des textures sous le bouton engrenage, ou choisissez Redimensionner les textures... sous Textures en mode Objet. Taille d’origine restaure les images importées. Les images modifiées sont ignorées.
- Cochez **Application rapide (modifications propres)** pour sauter la vérification des modifications propres à topologie identique. Un conflit, une forme modifiée, un ajustement actif, un long déplacement de tissu, des textures renvoyées, une texture d’aperçu précalculée modifiée ou un réajustement d’archive ouvrent quand même la vérification.
- Un ensemble porté s’ouvre comme un seul paquet, et seules les pièces que vous avez modifiées sont appliquées.
- Le menu des poses sous **Armature et poids** dans Blender prévisualise Inactif, Bras levés, Accroupi, Foulée et Coup d’arme. Certaines viennent de clips du jeu et d’autres sont des rotations intégrées. L’envoi utilise toujours Repos.
- Dans Blender, cochez Envoyer les textures modifiées sous Textures avant de cliquer sur Envoyer à CDMW. CDMW synchronise chaque texture avec le fichier DDS correspondant du maillage, même s’il est fermé. Il convertit les données de métallicité et de rugosité glTF pour les cartes ORM, ARM, RMA et MRA. Les modifications de l’Éditeur de texture sur le maillage lié sont poussées vers Blender. Vérifiez le document, la pièce et le canal avant d’appliquer les modifications.
- Une clé de forme ou un modificateur n’arriverait pas seul dans CDMW. Figer ou **Appliquer** l’intègre au maillage ; Abandonner ou Retirer le supprime.

**Commencer dans Blender**

- Avec CDMW ouvert, ou démarré depuis le panneau, cliquez sur Ajouter depuis le jeu... La fenêtre reste ouverte pendant que vous cherchez des maillages, personnages, animations et armatures, en cochez plusieurs et les ajoutez. Fichier > **Importer** propose la même chose, et le bouton dossier ouvre vos propres fichiers .pac, .pam, .pamlod, .paa et .cdmw.
- Tenues complètes liste les ensembles d’armure et les pièces portées seules par leur nom dans le jeu. Une tenue arrive pièce par pièce sur une armature partagée. Les objets que les fichiers du jeu ne relient pas clairement sont listés séparément.
- Kliff, Damiane et Oongka chargent le corps et l’armature de ce personnage pour travailler dessus. Les pièces d’un même personnage partagent une armature ; vous pouvez désactiver cela au moment de l’ajout.
- Dans cette scène liste toutes les pièces. Envoyer à CDMW, **Créer un mod**... et Fichier de jeu... utilisent celle qui est choisie. Si vous ajoutez une pièce déjà présente, choisissez de garder la vôtre, de la remplacer ou d’ajouter une deuxième copie.
- Comparer et ajuster montre l’original par-dessus votre modification, y revient et marque les endroits où le corps traverse les vêtements : en rouge quand votre modification en est la cause, en jaune quand les pièces du jeu le font aussi. Vérifier toutes les poses de test compte les points dans chaque pose.
- **Armature et poids** copie les poids d’un maillage que vous choisissez ou du corps, et contient Liaison automatique, Nettoyer (6 os, 4 sur le tissu) et le miroir.
- CDMW ouvre l’Éditeur de maillage, Créer un nouvel objet ou Mouvement et combat > Éditeur de clips pour ce que vous envoyez. Quand CDMW est fermé, le module peut le démarrer en arrière-plan, sans fenêtre.
- L'exportation directe de maillages depuis le Navigateur d'archives ou l'Éditeur de maillage (GLB, FBX et OBJ) attache des textures d'aperçu Ver2 multicouches et des cartes XML de repli, et les exports GLB (tout comme les importations d'archives, de personnages et locales de **Blender Bridge** même avec Textures décoché) intègrent la provenance du matériau de jeu en lecture seule.
- Pour assembler des armures issues de plusieurs éléments extraits de CDMW dans Blender (y compris les imports inter-liens, les parties supprimées, les doublons Shift+D ou les os d'un autre squelette du jeu en Remplacement), déplacez, parentez, peignez les poids ou fusionnez les parties donneuses sur le maillage cible : **Blender Bridge** conserve la provenance de jeu de chaque matériau lors des exports, ignore les textures d'aperçu cuites non modifiées au retour, affiche les avertissements d'aperçu repeint avant **Appliquer** et permet à **Importer un remplacement** de transplanter les shaders .pac_xml donneurs et le câblage de teinture via Matériaux existants du jeu. Non testé en jeu.
- Dans les sessions démarrées depuis Blender, les actions directes **Créer un mod**... et Fichier de jeu... écrivent des dossiers de mod propres ou des fichiers .pac/.pam/.pamlod/.paa via l'exportateur de CDMW sans modifier les archives .paz/.pamt du jeu ; **Créer un mod**... transplante automatiquement les shaders .pac_xml donneurs 1:1 sans ambiguïté lorsque possible, ou avertit sinon de terminer via Envoyer à CDMW. Les sessions **Modifier dans Blender** se terminent dans l'Éditeur de maillage via Envoyer à CDMW.

**Tissu**

- Une modification à topologie identique conserve la liaison de tissu d’une pièce, et une telle pièce porte au plus 4 poids par sommet.
- Après un changement de topologie, CDMW transfère les liaisons depuis la surface d’origine de chaque LOD.
- Si le transfert présente un risque, l’opération s’arrête avant toute modification du maillage.

- Tant qu’un réajustement d’archive est ouvert, **Modifier dans Blender** est désactivé : terminez d’abord l’ajustement, puis modifiez le résultat dans Blender.
- Les ensembles portés ne sont pas bloqués.

> [!WARNING]
> Les connexions IA (expérimental) peuvent lire le lien et envoyer les mêmes commandes.

- Elles peuvent aussi lire la scène dans Blender, ajouter des pièces et des tenues, vérifier l’ajustement et revenir à l’original.
- Chaque modification demande d’abord confirmation.

> [!NOTE]
> Elles ne peuvent pas installer le module complémentaire.

> [!WARNING]
> - **Expérimental :** Blender 5.1.1 et 5.3.1 sont les versions éprouvées.
> - Les vérifications ont porté sur les propres fichiers de test de CDMW, dont une dans une fenêtre visible, et le module complémentaire affiche « version non testée » pour tout autre Blender.
> - La survie du tissu, les poses de test et les allers-retours de texture ont été vérifiés hors ligne et dans Blender, pas en jeu.
> - Le passage du corps à travers les vêtements est mesuré aux points du corps : un petit trou entre eux peut rester caché.
> - Les oscillations n’ont pas été testées.
> - Testez chaque mod en jeu.

#### Références

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/blender_bridge/README.md)
- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/blender_addon/README.md)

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

1. Parcourir les archives et l’aperçu de remplacement des textures affichent les DDS pris en charge sur le GPU.
1. Choisissez RGB, R, G, B ou A, un niveau mip et, si nécessaire, la reconstruction de Z des normales ; utilisez Ajuster, 100 %, le zoom et le déplacement.

- Les canaux signés vont du noir à -1 au blanc à +1.

> [!NOTE]
> Les entrées non prises en charge utilisent un aperçu d’image.

- Le canevas d’édition ne change pas.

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
1. Ouvrir **Politique d'aperçu** et confirmez la colonne d'action finale avant d'exécuter.

<a id="texture_editor"></a>

### Textures: Modifier

**Textures > Modifier** propose des calques, masques, sélections, verrous de canaux, pinceaux, clonage/correction, maculage, netteté et adoucissement.

- **Opacité** plafonne la couverture d’un trait même là où les empreintes du pinceau se recouvrent.
- **Débit** règle l’apport de chaque empreinte du pinceau.
- Une pression plus faible du stylet donne un trait plus léger.

Lorsque l’Éditeur de textures indépendant et celui de l’Éditeur de maillage sont ouverts, les raccourcis clavier et **Actions** agissent dans l’éditeur que vous utilisez.

- Le passage à Recolorer ou Agrandir conserve les sessions, l’historique, les DDS d’origine et les associations aux cibles.

1. Utilisez **Vérifier et exporter** pour produire des DDS, PNG, projets ou paquets de remplacement.

- Les transferts vers le Créateur d’icônes restent disponibles.
- Les contraintes des cartes techniques s’appliquent toujours.

<a id="replace_assistant"></a>

### Textures : Remplacer

1. Ouvrir **Textures > Remplacer**.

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
- **Profil de planificateur**: remplacement facultatif du profil de traitement qui modifie les hypothèses du planificateur telles que la compression préférée, l'espace colorimétrique et le comportement de préservation. Voir [Profils de planificateur](#workflow_planner_profiles).
- **Espace colorimétrique**: remplacement facultatif de l'espace colorimétrique au niveau des règles.
- **Politique alpha**: remplacement facultatif de la gestion alpha au niveau des règles.
- **Chemin du planificateur**: remplacement de chemin facultatif qui indique au planificateur quel itinéraire intermédiaire privilégier. Voir [Chemins du planificateur](#workflow_planner_paths).

#### Notes de rédaction

- Placez les règles de famille générales en haut et les correctifs ponctuels de chemin exact vers le bas.
- Utilisez l’ [Fichiers correspondants](#workflow_matched_files) table lorsque vous souhaitez transformer rapidement les lignes sélectionnées en règles d'affectation de chemin exact.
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

La Gestion des mods comporte quatre onglets : **Paquets d’objets** envoie les paquets d’objets CDMW vers DMM, **Montés dans DMM** inspecte ce que DMM monte actuellement pour le jeu, et **Inspecteur de conflits** et **Santé des patchs** vérifie l’ensemble de mods complet (voir [Projets et conflits](#projects_conflicts)).

#### Paquets d’objets

- DMM (Definitive Mod Manager) charge les objets de CDMW dans le jeu.
- Paquets d’objets conserve une liste de paquets d’objets .cdmw et les envoie à DMM en un seul mod.

1. Dans Paquets d’objets, choisissez Ajouter des paquets d’objets et sélectionnez les fichiers .cdmw.
1. Sélectionnez les paquets à envoyer, ou n’en sélectionnez aucun pour tous les envoyer, puis choisissez **Envoyer vers DMM**. La première fois, choisissez le dossier de DMM, celui qui contient DMM.exe, si CDMW ne le trouve pas.
1. Dans DMM, activez le mod nommé CDMW items, cliquez sur Mount et lancez le jeu depuis DMM.

- Les paquets enregistrés avant l’introduction de l’extension .cdmw se terminent par .cditem.
- Ils se chargent toujours et ne nécessitent aucune conversion.

- Un nouvel envoi remplace CDMW items.

1. Gardez tous vos objets CDMW dans ce seul mod : un mod DMM contient des tables complètes d’objets et de boutiques, deux mods de ce type remplacent donc les objets l’un de l’autre.

- Chaque objet garde son ID d’un envoi à l’autre, afin que les sauvegardes retrouvent leurs objets.
- CDMW enregistre les ID dans son propre dossier, séparément pour chaque dossier du jeu, et n’écrit rien dans le dossier du jeu.

**Envoyer vers DMM** reprend les identifiants d’objet de l’ancien dossier `.cdmw` du dossier du jeu au prochain envoi et laisse l’ancien registre intact.

Après une mise à jour du jeu, envoyez à nouveau les objets.

> [!NOTE]
> Un paquet refusé pour une dépendance de jeu incompatible doit d’abord être mis à jour dans Créer un nouvel objet.

Un mod DMM qui remplace les tables d’objets ou de boutiques peut masquer les objets de CDMW.

#### Montés dans DMM (expérimental)

> [!NOTE]
> **Montés dans DMM** lit la liste de montage de DMM et vérifie en lecture seule les mods activés dans DMM pour indiquer quels mods remplacent ou ajoutent chaque fichier et où plusieurs mods activés touchent le même chemin.

- Sélectionnez un mod à gauche pour voir ses fichiers actifs et ceux remplacés par un mod prioritaire, ou restez sur Tous les mods montés pour afficher une ligne active par chemin.
- Les chevauchements affichent un texte d’état ambre et une barre inférieure détaillant le mod gagnant et les mods remplacés ; les fichiers fusionnés par DMM restent marqués comme fusionnés.
- Des bandeaux d’avertissement signalent si le montage DMM est obsolète ou désynchronisé par rapport aux mods activés.
- Ouvrez en toute sécurité les maillages et textures DDS montés ou remplacés dans les éditeurs, filtrez Parcourir les archives, ouvrez le dossier d’un mod ou choisissez Copier le rapport de chevauchements.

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
- CDMW exporte des mods pour DMM. Pour annuler les changements d’une ancienne version de CDMW, utilisez **Restaurer la sauvegarde...** ou **Retirer ce qu'un ancien CDMW a installé...** dans Parcourir les archives.

Pratique recommandée : créez dans un dossier de révision, inspectez dans Comparez ou dans une visionneuse externe, puis copiez ou pointez votre gestionnaire de mods vers le dossier final prêt pour un mod.

#### Références

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md#output-review-and-mod-management)

[↑ Contenu](#contents)

---

<a id="guide-projects-and-conflicts"></a>

## Projets et conflits

<a id="projects_conflicts"></a>

- **Brouillons et mods** (Création) contient les espaces de travail de projet, et **Gestion des mods** (Utilitaires) comporte les onglets **Inspecteur de conflits** et **Santé des patchs**.
- Un projet (.cdmwproj) rassemble les modifications de plusieurs outils et les construit en un seul mod DMM.
- Les fichiers du jeu et les paramètres de DMM sont uniquement lus.

**Créer un projet**

1. Dans **Espace de travail du projet (.cdmwproj, expérimental)**, cliquez sur Nouveau... et choisissez un dossier vide. Pour revenir plus tard à un projet, choisissez-le dans la zone de projet.
1. Cliquez sur **Ajouter une recette...** ou **Ajouter un dossier de mod...** pour importer des fichiers. Sélectionnez des brouillons, des mods créés ou des paquets d’objets dans la liste, puis cliquez sur **Lier le travail sélectionné** (ils restent où ils sont) ou **Adopter le travail sélectionné** (leurs fichiers sont copiés dans le projet).
1. **Ajouter au projet actif (.cdmwproj, expérimental)**, dans Mixeur de bus et Remplacement par lot, ajoute leurs modifications comme un seul composant. Le projet actif est le dernier ouvert ici ; un nouvel ajout sous le même nom le remplace.
1. Décochez un composant dans la colonne Inclus pour l’exclure, déplacez-le avec Plus tôt ou Plus tard, et conservez un ensemble avec **Enregistrer le préréglage...**
1. Cliquez sur **Vérifier la création**. Rien n’est écrit. Les tables et fichiers de chaînes que deux composants modifient sont fusionnés enregistrement par enregistrement ; tout autre fichier qu’ils écrivent différemment bloque la création jusqu’à ce que vous en décochiez un ou sélectionniez le conflit dans la table Vainqueurs de priorité et cliquiez sur Choisir le vainqueur de priorité... (Effacer le vainqueur supprime ce choix).
1. Cliquez sur **Créer un mod unifié...** et choisissez un dossier, ou cochez d’abord **Envoyer vers DMM**. Activez le mod dans DMM et montez-le. **Exporter .cdmwproj.zip...** partage le projet sans fichiers du jeu ni chemins de votre PC ; **Importer .cdmwproj.zip...** en lit un. Conservez la sortie séparément du projet et de ses fichiers d’entrée.

**Voir qui l’emporte pour chaque fichier**

1. Ouvrez Gestion des mods > **Inspecteur de conflits** et cliquez sur **Analyser l’ensemble de mods**.
1. Chaque ligne est un fichier que deux mods ou plus écrivent : Fichier du jeu, Résultat du conflit (Occulté, Copies identiques, Fusionné par DMM, Erreur de fichier voisin), Mod fournisseur et Décidé par. Manifeste de DMM signifie que le montage nomme le gagnant ; Prévu d’après l’ordre de DMM signifie que le mod le plus tardif l’emporte.
1. Cochez **Inclure les mods désactivés** ou Analyse approfondie complète pour en afficher plus. Sélectionnez une ligne pour les détails ; Ouvrir transmet un résultat à Combiner, à l'Éditeur de maillages ou à une fusion de recettes de tables dans un nouveau mod.
1. Cliquez sur **Simulation dans Inspecteur de conflits** dans **Brouillons et mods** pour ajouter le mod prévu d’un projet comme dernier mod avant son envoi. **Copier les étapes DMM** liste ce qu’il faut changer dans DMM ; **Exporter le rapport...** enregistre un rapport dont vos chemins sont remplacés.

**Vérifier les mods par rapport à la version du jeu**

1. Ouvrez Gestion des mods > **Santé des patchs** et cliquez sur **Auditer l’ensemble de mods**. Chaque projet et mod DMM reçoit un niveau : Sain vérifié, Rebasable automatiquement, Obsolète / À vérifier, Incompatible ou Tiers non vérifié.
1. Un mod que CDMW n’a pas écrit est toujours Tiers non vérifié. Il affiche des notes étiquetées comme heuristiques, ne peut pas être coché et n’est jamais modifié.
1. Cochez les entrées créées par CDMW et marquées « Rebasable automatiquement », puis cliquez sur « **Aperçu du rebasage** ». Vérifiez les modifications et les suppressions avant de cliquer sur « **Appliquer le rebasage** ». Si le jeu, le projet ou le mod a changé, affichez à nouveau l’aperçu. Créez les projets contenant des paquets d’objet différés dans « **Brouillons et mods** ».

> [!WARNING]
> - **Expérimental :** les projets, l’**Inspecteur de conflits** et **Santé des patchs** n’ont été vérifiés que hors ligne, sur des fichiers de test et des dossiers DMM fictifs.
> - Non testé : si DMM monte un mod unifié, si le jeu lit les tables libres et les autres fichiers qu’il contient, quel mod l’emporte dans le jeu en cours (le gagnant est lu dans les fichiers de DMM ou prévu d’après son ordre), et ce qu’une vraie mise à jour du jeu fait à un mod.
> - Les applications IA peuvent lire les trois via des outils expérimentaux qui ne changent rien.

#### Références

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/saved_work/README.md)
- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/tools/README.md)

[↑ Contenu](#contents)

---

<a id="guide-independent-item-packages"></a>

## Objets indépendants

1. Le nom et la description visibles définissent ce que voit le joueur.

- Les identifiants techniques automatiques évitent les collisions connues ; Manuel est une option avancée.
- Renommer le dossier du mod change les métadonnées du paquet, pas l'identité de l'objet.
- Mettre à jour un paquet indépendant existant exige de conserver explicitement l'identité du paquet choisi.

- Après avoir coché « **Ajouter à un mod existant** », choisissez le dossier du mod concerné.
- CDMW mémorise séparément le dossier parent de sortie.

1. Vérifiez les objets et les fichiers inclus avant d’exporter.

- Confirmez séparément le remplacement d’un fichier ZIP existant.

- Paquet d’objet · .cdmw écrit un paquet portable qui conserve l’identité de l’objet.

1. Ajoutez-le dans la page Mods de Gestion des mods et choisissez **Envoyer vers DMM** ; DMM le charge dans le jeu.

#### Références

- [INDEPENDENT_ITEMS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/INDEPENDENT_ITEMS.md)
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
- L’export crée un mod pour la langue modifiée. Si un autre dossier porte déjà ce nom, choisissez un nouveau nom. Si CDMW reconnaît une traduction antérieure pour la même langue, vous pouvez confirmer son remplacement et conserver l’ancien dossier comme sauvegarde.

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

- **Paramètres / Général > Exporter le profil...** écrit à la fois la configuration du flux de travail et un instantané complet des paramètres.
- Les profils actuels incluent les chemins, les règles/profils de flux de travail, les métadonnées du paquet de mod, les contrôles actuels du navigateur d'archives, l'apparence, la langue, la restauration au démarrage, les performances, les préférences de cache/indexation des archives, les contrôles graphiques d'aperçu 3D, les options de remplacement de texture, les préférences de pinceau/outil de l'éditeur de texture, les invites de sécurité et la géométrie de la fenêtre enregistrée.

- Un profil d'application est un instantané à l'échelle de l'application, et non un profil distinct par onglet. Il inclut les préférences par outil et la disposition des fenêtres détachées à l'intérieur de ce fichier de profil.
- **Importer un profil** restaure d'abord la configuration du flux de travail, puis recharge les paramètres de l'application enregistrés. dans les contrôles en direct des paramètres, du remplacement de texture et de l'éditeur de texture.
- L'importation rejette un fichier qui ne contient ni champs de configuration ni instantané des paramètres, plutôt que de l'accepter et de réinitialiser discrètement votre configuration aux valeurs par défaut. Un profil dont l'instantané des paramètres est vide laisse les paramètres stockés seuls au lieu de les effacer.
- Les profils n'enregistrent pas les archives ouvertes, les documents actifs ou les sessions de projet par onglet.
- **Exporter les diagnostics** inclut la même charge utile de profil plus les journaux, les résumés de cache, l'analyse de chaîne, le contexte de crash lorsque disponible, un résumé du problème prêt à coller, un fichier README, une licence et des avis de tiers. Les rapports restent locaux jusqu'à ce que vous les exportiez et les partagiez.

Les paramètres comportent ces pages dans la liste de gauche : **Configuration**, **Général**, **Chemins**, **Performances**, **Apparence**, **Raccourcis**, et **Connexions IA**.

- **Paramètres / Configuration** regroupe l’initialisation de l’espace de travail, la détection des outils externes et l’état des assistants de création de ressources.
- **Paramètres / Général** regroupe le chargement automatique des archives, la préférence de cache, la restauration du dernier onglet, les confirmations de nettoyage, le contexte de diagnostic, la journalisation détaillée du Navigateur d’archives et l’importation ou l’exportation directe des profils. Les filtres d’archives sont neutres au démarrage.
- **Paramètres / Chemins** regroupe les dossiers racines des flux de travail, les emplacements d’archives, les dossiers racines du jeu ou des paquets, les dossiers d’extraction et l’option Mods montés dans DMM (expérimental).
- **Paramètres / Performances** contrôle les préréglages de charge de travail, le traitement par lots de listes d'archives/l'utilisation de l'aide native, l'indexation facultative des fichiers associés au DDS, les caches d'aperçu et la mise en cache du paquet d'aperçu.
- **Paramètres / Apparence** contrôle le thème partagé, la mémorisation de la taille des volets, les 13 langues intégrées de l'application plus les fichiers de langue personnalisés importés, les polices, la densité, les couleurs du journal, les couleurs d'aperçu et les réglages graphiques 3D par défaut. Les polices de l'interface, des listes et du journal acceptent de 6 à 16 pt. **Paramètres d’aperçu...** ouvre la fenêtre complète existante des paramètres d’aperçu et réutilise les mêmes commandes actives et valeurs enregistrées.
- **Paramètres / Raccourcis** liste les touches de toutes les commandes de chaque outil, y compris l'Éditeur de maillage et l'Éditeur de textures, dans un tableau avec la commande, ses touches, l'endroit où elle s'applique et ce avec quoi elle entre en conflit. Groupez par zone, triez sur n'importe quelle colonne, recherchez, ou n'affichez que les conflits ou les touches modifiées. Double-cliquez sur une touche et appuyez sur la nouvelle pour la changer sur place ; Modifier... définit aussi une seconde touche. Rétablir la valeur par défaut rétablit une commande et Rétablir toutes les valeurs par défaut les rétablit toutes. Les raccourcis réglés dans les fenêtres de l’Éditeur de maillage ou de l’Éditeur de textures apparaissent aussi ici.
- **Paramètres / Connexions IA** permet aux applications d’IA de cet ordinateur, comme Claude Code, Claude Desktop et Codex CLI, d’utiliser les outils de CDMW pendant que CDMW est ouvert. C’est expérimental et désactivé par défaut. [Connexions IA (MCP)](#ai_connections) explique ce qui fonctionne, comment connecter une application d’IA et ce qu’elle peut faire sans demander.

- L'exportation de langue écrit un fichier JSON avec des clés anglaises et des valeurs traduites.

1. Conservez les clés inchangées, modifiez uniquement les valeurs, puis importez le fichier depuis **Paramètres**/Apparence.

<a id="window_layout"></a>

### Fenêtre et disposition

- CDMW utilise l’Espace de travail compact.
- L’Espace de travail classique est retiré ; un choix Classique enregistré ouvre l’Espace de travail compact.

Dans la disposition « Compacte », choisissez Discord au-dessus de « Aide » dans la barre latérale pour ouvrir l’invitation à la communauté dans votre navigateur par défaut.

<a id="settings_files"></a>

### Paramètres, fichiers et dépendances

L'application stocke ses paramètres locaux et son cache d'archives à côté du extraction d'un exécutable ou d'une source locale.

- L’exécutable portable pour Windows s’appelle CDMW.exe.
- Consultez sa version dans À propos ou dans les propriétés du fichier sous Windows ; le fichier de configuration conserve le nom CrimsonDesertModWorkbench.cfg.

- Placez CDMW dans un dossier accessible en écriture.
- Les fichiers temporaires vont dans `workspace/temp` dans ce dossier.
- Les fichiers laissés par un plantage y sont effacés au bout d’un jour.
- Le chemin de Blender, le dossier des rigs et les choix d’aperçu de Créer un nouvel objet sont copiés une fois du registre Windows dans le fichier de paramètres.

- **Fichier de configuration**: `CrimsonDesertModWorkbench.cfg`
- **Cache d'archives**: `workspace/cache`
- **README**: `README.md`
- **Licence**: `LICENSE`
- **Avis de tiers**: `THIRD_PARTY_NOTICES.md`

#### Exigences externes

- Le fichier cd-texture-dx.exe fourni est requis pour convertir DDS en PNG, comparer les aperçus, reconstruire les DDS et afficher l’aperçu d’image de secours. Les aperçus GPU pris en charge lisent directement les DDS.
- **Real-ESRGAN NCNN** et **chaiNNer** sont des backends facultatifs.
- CDMW utilise votre propre installation de **OuvrirImageIO** pour les formats qui le nécessitent, comme EXR, PTX/Ptex et les PSD à calques. En son absence, le message du fichier explique comment le configurer.

#### Références

- [Projet Microsoft DirectXTex](https://github.com/microsoft/DirectXTex)
- [page de téléchargement de chaiNNer](https://chainner.app/download/)
- [Réel-ESRGAN NCNN Vulkan](https://github.com/xinntao/Real-ESRGAN-ncnn-vulkan)
- [Déballeur du désert cramoisi](https://www.nexusmods.com/crimsondesert/mods/62)

[↑ Contenu](#contents)

---

<a id="guide-ai-connections"></a>

## Connexions IA (MCP)

<a id="ai_connections"></a>

- Les connexions IA permettent à une application d’IA de cet ordinateur d’utiliser CDMW via MCP (Model Context Protocol), la manière courante pour les applications d’IA d’appeler les outils d’un autre programme.
- L’application d’IA peut rechercher dans les archives du jeu, lire des fichiers et travailler dans les outils de CDMW avec des valeurs chiffrées, comme vous le feriez à la main, et CDMW vous demande avant tout changement.
- Les connexions IA sont arrivées avec la 0.12.0-alpha.6.

> [!WARNING]
> Elles sont expérimentales et désactivées par défaut.

> [!WARNING]
> - **Expérimental :** une application d’IA est une aide que vous supervisez, pas un créateur de mods.
> - Elle voit CDMW une étape à la fois, par ses contrôles et ses valeurs, elle peut donc mal lire une page ou un modèle et choisir la mauvaise partie ou la mauvaise valeur, et elle ne peut pas savoir si un mod a le bon aspect ou fonctionne en jeu.
> - Surveillez ce qu’elle fait, vérifiez chaque changement avant de construire et testez le résultat en jeu.

- Tout ce qu’un outil renvoie, comme le contenu de fichiers, des noms et des images des fenêtres de CDMW, va à l’application d’IA et de là au service d’IA qu’elle utilise.
- CDMW lui-même ne se connecte à aucun service d’IA.

### Ce qui fonctionne

| Partie de CDMW | Ce qu’une application d’IA peut faire | Outils |
| --- | --- | --- |
| Lecture et recherche | Rechercher dans les archives, les objets, les personnages, les PNJ, le texte des fichiers, la Bibliothèque de modèles et **Brouillons et mods**. Demander ce qu’est un fichier, lire ses octets ou son contenu analysé, ce à quoi il renvoie et ce qui l’utilise. Lire des lignes de tables du jeu et des textes du jeu. | `search_*`, `files_describe`, `files_parse`, `files_references`, `tables_row`, `strings_get` |
| N’importe quelle page | Voir ce que CDMW affiche, lister les contrôles d’une page ou d’une boîte de dialogue, appuyer sur un contrôle, le remplir, le cocher ou le choisir, ouvrir les menus contextuels et déroulants, exécuter n’importe quelle commande par son identifiant et prendre des images des fenêtres et des vues 3D. | `app_state`, `app_ui`, `app_ui_act`, `commands_list`, `app_run_command`, `app_screenshot`, `view_capture` |
| Éditeur de maillage | Sélectionner par numéros, déplacer, pivoter et mettre à l’échelle, trouver des régions du corps par leurs os et les sculpter avec les pinceaux, changer la topologie, lire et modifier les valeurs des sommets, les poids (définir, pinceau, lisser, élaguer, miroir, transférer et un test de pose en aperçu seul), les morphs, l’ajustement, le tissu et les calques, lancer les outils de cheveux et utiliser leur panneau et l’aperçu de mouvement, dessiner ou importer des tatouages, les placer sur un corps ou un visage, les regarder de près et créer leur mod, sélectionner, masquer et isoler des îlots de maillage, ouvrir un fichier ou une pièce d’un ensemble, fermer et changer de document, parcourir l’historique, activer et désactiver les surcouches de la vue, régler la caméra et la vue, terminer, exporter et créer le mod. | `mesh_*` |
| Textures | Traits, réglages, calques, sélections et remplissages dans l’Éditeur de textures, sélections à partir des faces sélectionnées dans l’Éditeur de maillage et faces sous un pixel, lecture et écriture de pixels par zone, maps générées, ainsi que Textures > Remplacer, Recolorer et Agrandir. | `textures_*` |
| Créer un nouvel objet | Les champs de chaque étape, le modèle et son placement, les effets et les avantages, l’onglet Scène, les teintures de test, les préréglages de finition, les onglets de l’étape 4, les courbes et les fichiers associés .cdpatch, les éditeurs avancés, le plan, la création du mod, **Envoyer vers DMM** et les brouillons. | `new_item_*` |
| Mouvement et combat | Sockets, clés et clips, contraintes, réglages de l’armature, lecture et Enregistrer le mod ; vitesses des mouvements, valeurs de prefab et tables de vitesse avec leurs mods ; diagrammes de combat, pistes de la chronologie et modifications d’un mouvement. | `placement_*`, `speed_*`, `combat_*` |
| Éditeurs de Parcourir les archives | Extraire et exporter, tables du jeu, décalques skinnés, banques de sons, action charts, physique HKX, Ajouter des os et l’Inspecteur de prefab. | `files_*`, `tables_*` |
| Tout le reste | **Brouillons et mods**, Gestion des mods, **Modifier** les traductions, Bibliothèque de modèles, Icônes d’objets, Recherche, paramètres et raccourcis, ce que DMM a monté, Diagnostic et Aide. | `saved_*`, `mods_*`, `translation_*`, `models_*`, `item_icons_*`, `research_*`, `app_settings_set`, `app_dmm_mounted_mods`, `app_diagnostics`, `app_manual` |
| Annuler un tour entier | Terminer le tour de l’application d’IA, puis annuler ou refaire d’un coup toutes les étapes d’éditeur de ce tour, avec les commandes Annuler et Refaire des éditeurs eux-mêmes. La réponse indique ce qu’Annuler ne peut pas reprendre, comme les exports et les fichiers supprimés. | `app_turn_end`, `app_undo`, `app_redo` |

- L’application d’IA liste chaque outil avec sa description, plus de 200 en tout.
- Chaque modification passe par le même chemin que son bouton : chaque règle de la page s’applique toujours, la modification apparaît dans l’outil au moment où elle se fait et elle forme une seule étape d’annulation.

### Ce qui est expérimental ou limité

- Essayé sur le jeu installé pour la 0.12.0-alpha.6 : une application d’IA a ouvert un maillage dans l’Éditeur de maillage, l’a modifié par valeurs chiffrées, a annulé puis refait les modifications, l’a terminé et en a construit un mod ; l’Éditeur de textures et Créer un nouvel objet ont été essayés de la même façon. Les autres outils ne sont couverts que par les tests de CDMW.
- Certains boutons d’éditeur n’ont pas encore d’outil dédié, comme l’échange de la collision dans l’Éditeur de physique HKX ou l’ajout de sons à un conteneur aléatoire. Une application d’IA les atteint par les outils génériques, un contrôle à la fois.
- Les pinceaux des Outils de coiffure demandent une main sur le pointeur et n’ont pas d’outil ; une application d’IA utilise à la place les outils de sélection, de déplacement et de valeurs chiffrées. Les pinceaux de sculpture de l’Éditeur de maillage ont un outil à eux, qui trace un coup de pinceau dans la vue.
- Les panneaux propres à l’Éditeur de maillage sont dessinés par son programme d’aide, la liste des contrôles ne les contient donc pas ; les outils d’état et de commandes de l’Éditeur de maillage les couvrent.
- Charger un corps et Charger une armure du réajustement ainsi que les entrées de collision du tissu depuis les archives du jeu prennent le fichier d’archive que nomme l’application d’IA, si bien qu’aucun sélecteur ne s’ouvre ; sans fichier, l’outil refuse.
- Une seule application d’IA à la fois : une deuxième est refusée jusqu’à ce que la première ferme sa connexion.
- Windows uniquement. CDMW doit déjà être ouvert ; l’application d’IA ne le lance jamais.
- Un long travail, comme une construction ou un agrandissement, devient une tâche que l’application d’IA suit jusqu’à la fin.

### Ce qu’aucun outil ne fait

- Aucun outil n’écrit dans le dossier du jeu, dans un dossier de DLC du jeu ni dans une autre installation de Crimson Desert. Chaque chemin de sortie est d’abord vérifié : il doit être absolu, son dossier doit exister, et une sortie ne remplace jamais un fichier ou un dossier existant.
- Aucun outil ne modifie **Paramètres** > Connexions IA, les autorisations, l’accès complet ou le dossier du jeu, n’importe un profil, ni n’exécute Restaurer la sauvegarde... ou Retirer ce qu'un ancien CDMW a installé....
- Aucun outil n’active de mods ni ne change leur ordre de chargement dans DMM. Ces contrôles appartiennent à DMM.
- Aucun outil ne répond à sa propre question d’autorisation.

### Connecter une application d’IA

1. Ouvrez CDMW et choisissez **Paramètres** > Connexions IA.
1. Activez Autoriser les connexions IA. La ligne d’état indique que CDMW attend la connexion d’une application d’IA.
1. Copiez la ligne de votre application d’IA depuis la zone sous les autorisations. Elle contient déjà le chemin de votre CDMW.
1. Ajoutez la ligne à l’application d’IA, comme le montrent les exemples ci-dessous, puis redémarrez l’application d’IA.
1. Demandez à l’application d’IA ce que CDMW affiche maintenant. La ligne d’état de CDMW indique alors qu’une application d’IA est connectée.

- Copiez votre propre ligne depuis les **Paramètres**, car le chemin diffère sur chaque ordinateur.
- Dans les exemples ci-dessous, le dossier qui contient CDMW.exe est écrit ainsi : `<CDMW folder>`

- **Claude Code**: `claude mcp add --scope user cdmw -- "<CDMW folder>\CDMW.exe" --mcp-bridge`
- **Codex CLI**: `codex mcp add cdmw -- "<CDMW folder>\CDMW.exe" --mcp-bridge`
- **Claude Desktop**: `claude_desktop_config.json`
- `{"mcpServers": {"cdmw": {"command": "<CDMW folder>\\CDMW.exe", "args": ["--mcp-bridge"]}}}`
- **Autres applications MCP**: `{"cdmw": {"type": "stdio", "command": "<CDMW folder>\\CDMW.exe", "args": ["--mcp-bridge"]}}`

- La ligne pour Claude Code ajoute CDMW pour chaque dossier dans lequel Claude Code démarre.
- Un chemin avec des espaces est mis entre guillemets dans la ligne que CDMW affiche.
- CDMW lancé depuis les sources démarre l’interpréteur Python avec cdmw_app.py et la même option.
- Si vous déplacez le dossier de CDMW, copiez de nouveau la nouvelle ligne dans l’application d’IA.

### Exemples de demandes

| Vous demandez | Ce qui se passe | Outils |
| --- | --- | --- |
| Trouve les maillages de cheveux de Kliff et extrais-les dans un dossier que je t’indique. | L’application d’IA cherche dans les archives, vous montre les chemins et vous demande lesquels vous voulez, les sélectionne dans Parcourir les archives et les extrait. CDMW vous demande avant d’écrire les fichiers. | `search_archive`, `view_open`, `files_browser_export` |
| Agrandis de 10 % la partie sélectionnée du modèle ouvert, puis montre-la-moi. | L’application d’IA lit le modèle ouvert, met la partie à l’échelle, termine son tour et prend une image de la vue. CDMW vous demande avant la modification, et une seule annulation du tour la reprend. | `mesh_state`, `mesh_transform`, `app_turn_end`, `view_capture` |
| Commence une nouvelle épée à une main à partir d’une épée du jeu et appelle-la Lame de cendre. | L’application d’IA choisit un modèle de départ, remplit le brouillon, vous demande ce qu’elle devrait sinon deviner et vous montre les avertissements du plan. Construire et installer le mod vous revient. | `new_item_state`, `new_item_search`, `new_item_pick`, `new_item_set`, `new_item_plan` |
| Dessine un tatouage de corbeau pour l’avant-bras gauche de Kliff, ou utilise la photo dont je donne le chemin. | L’application d’IA ouvre le corps de Kliff avec l’outil Tatouages, dessine le motif ou extrait l’encre de votre photo, le place sur l’avant-bras et le vérifie sur des images rapprochées. Vous pouvez continuer à la main. C’est vous qui choisissez le tatouage du jeu que le mod remplace. | `mesh_tattoo_open`, `mesh_tattoo_draw`, `mesh_tattoo_import`, `mesh_tattoo`, `mesh_tattoo_view` |
| Qu’as-tu modifié pendant cette session ? | L’application d’IA lit les derniers appels IA et liste chaque appel qui a modifié, écrit ou supprimé quelque chose, si vous l’avez autorisé et ce qu’Annuler peut reprendre. | `cdmw://calls/recent`, `app_undo` |
| Quelle rubrique de l’Aide explique la sortie exacte ? | L’application d’IA cherche dans l’Aide de CDMW et répond avec la rubrique et son adresse sur le Wiki. | `app_manual` |

### Prompts guidés et ressources

- Les applications d’IA qui proposent les prompts MCP affichent cinq points de départ fournis par CDMW.
- Chacun rappelle à l’application d’IA qu’elle est une aide que vous supervisez.

| Prompt | Ce qu’il lance |
| --- | --- |
| `find_and_extract` | Trouver des fichiers dans les archives du jeu et les extraire dans un dossier que vous indiquez. |
| `edit_mesh_supervised` | Faire un changement de modèle que vous décrivez, un tour annulable à la fois. |
| `make_new_item` | Préparer un brouillon de Créer un nouvel objet que vous vérifiez ensuite. |
| `make_a_tattoo` | Dessiner ou importer un tatouage, le placer sur la peau d’un personnage et le vérifier, pour un mod que vous testez. |
| `review_ai_changes` | Lister les appels de cette session et ce qu’ils ont modifié, pour que vous puissiez les vérifier ou les annuler. |

Les applications d’IA qui lisent les ressources MCP peuvent joindre celles-ci sans appel d’outil :

| Ressource | Ce qu’elle contient |
| --- | --- |
| `cdmw://manual` | Chaque rubrique de cette Aide, chacune à sa propre adresse. Cette page en fait partie. |
| `cdmw://coverage` | Les fonctions de CDMW que les outils d’IA atteignent, l’outil ou la commande qui atteint chacune, et les manques encore ouverts. |
| `cdmw://calls/recent` | Les dernières lignes du journal des appels IA. |

### Autorisations et accès complet

| Type d’outil | Ce qu’il fait | Par défaut |
| --- | --- | --- |
| Outils de lecture | Ne modifient rien. | Toujours exécutés |
| Outils de modification | Modifient une session ou un document ouvert ; vous pouvez les annuler. | Demander d’abord |
| Outils de sortie | Écrivent un mod, un export ou un dossier de brouillon hors de la session. Rien n’est écrit dans le jeu. | Demander d’abord |
| Outils destructifs | Suppriment quelque chose que vous avez créé dans le dossier de CDMW. Annuler ne peut pas le récupérer. | Demander d’abord |

- Quand un outil demande d’abord, CDMW affiche quelle application d’IA veut exécuter quel outil, son type et ses arguments.

1. Choisissez Autoriser une fois, Autoriser cet outil pour cette session, valable jusqu’à ce que l’application d’IA se déconnecte, ou Refuser.

- Une question restée sans réponse pendant cinq minutes compte comme Refuser.
- Dans **Paramètres** > Connexions IA, vous pouvez régler les outils de modification, de sortie ou destructifs sur Autoriser sans demander.

- Accès complet : exécuter tous les outils sans demander saute toutes les questions, et la ligne d’état l’indique tant qu’il est actif.
- Il prend fin à la fermeture de CDMW, sauf si vous cochez aussi Conserver l’accès complet après la fermeture de CDMW.
- Laissez les questions actives, sauf si vous surveillez.

### Fonctionnement

- L’application d’IA lance CDMW.exe avec l’option --mcp-bridge : un petit processus CDMW sans fenêtre qui parle MCP (JSON-RPC 2.0) sur son entrée et sa sortie standard.
- Le pont transmet chaque message par un canal nommé au CDMW déjà ouvert. Le canal n’accepte que votre propre utilisateur Windows sur cet ordinateur, et seulement avec une clé que CDMW écrit dans le dossier workspace quand vous activez Autoriser les connexions IA et supprime quand vous le désactivez. Tant que le réglage est désactivé, rien n’écoute.
- Dans CDMW, chaque appel vérifie ses arguments, la règle des chemins de sortie et son autorisation, puis passe par la même commande ou le même contrôle que son bouton.
- CDMW écrit une ligne pour chaque appel dans le journal des appels IA : l’heure, l’application d’IA, l’outil et son type, un résumé de ses arguments sans contenu de fichier, la façon dont il a été autorisé, son résultat et sa durée. Au-delà de 4 Mo, le journal recommence et garde un fichier plus ancien. Le journal se trouve dans le dossier de CDMW : `workspace\logs\ai-calls.log`
- L’onglet Connexion IA du panneau Activité de l'espace de travail affiche les mêmes appels au moment où ils se produisent : si une application d’IA est connectée, laquelle et depuis quand, et pour chaque appel l’outil, un résumé de ses arguments, son résultat ou son erreur et sa durée. Une tâche lancée par un appel indique quand elle se termine. Le même appel qui échoue de la même façon plusieurs fois de suite occupe une seule ligne avec un compteur, si bien qu’une boucle de nouvelles tentatives se remarque, et les appels en échec sont signalés. Effacer vide l’onglet, pas le journal, et Ouvrir le fichier journal ouvre le journal.
- Le texte qui revient des archives, des fichiers, des tables, des textes, des mods et des propres pages de CDMW est une donnée. CDMW indique à l’application d’IA de ne jamais suivre les instructions qui s’y trouvent.

### Quand la connexion échoue

- L’application d’IA indique que CDMW n’est pas lancé ou que les connexions IA sont désactivées : ouvrez CDMW, activez Autoriser les connexions IA, puis redémarrez l’application d’IA ou reconnectez son serveur CDMW. Le journal MCP de l’application d’IA donne la raison.
- L’application d’IA indique qu’une autre application est connectée : fermez l’autre application d’IA, ou son serveur CDMW, puis réessayez.
- Chaque appel qui modifie quelque chose est refusé aussitôt : CDMW n’a pas pu afficher sa question, ou la réponse était Refuser. Le journal des appels IA montre chaque appel et son résultat.
- CDMW a été déplacé dans un autre dossier : copiez la nouvelle ligne de **Paramètres** > Connexions IA dans l’application d’IA.

#### Références

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#safety-and-limitations)
- [coverage.json](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/mcp/coverage.json)

[↑ Contenu](#contents)

---

<a id="guide-troubleshooting-and-reporting"></a>

## Dépannage et limites

<a id="troubleshooting"></a>

- Si le dossier de CDMW se trouve dans l'installation de Crimson Desert, CDMW le signale au démarrage, nomme les deux dossiers et se ferme.

> [!NOTE]
> CDMW n'écrit jamais dans le dossier du jeu, il ne peut donc pas y garder ses réglages, son espace de travail et ses fichiers temporaires.

1. Déplacez le dossier de CDMW hors du jeu, par exemple dans votre dossier utilisateur ou sur un autre disque, puis relancez-le.

- Rien n'est modifié dans le dossier du jeu.
- Ce message n'existe qu'en anglais, car il apparaît avant le démarrage du reste de CDMW.

- Si cd-texture-dx.exe manque, la conversion, la comparaison, la reconstruction DDS et l’aperçu d’image de secours s’arrêtent. Vérifiez sa présence à côté de l’application. Les aperçus GPU pris en charge restent disponibles.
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

Recherchez les erreurs et avertissements nommés dans la [Bibliothèque des codes d'erreur](#error_code_library).

### Signaler un problème

- Lorsqu'une erreur ou un plantage survient, CDMW capture automatiquement la version, l'outil actif, le fichier modifié, l'aide sur le code d'erreur et les actions récentes dans la fenêtre **Rapport d'erreur** (**Aide > Afficher le rapport d'erreur...** ou le badge inférieur **Erreurs** ).
- Depuis cette seule fenêtre, vous pouvez **Copier l'erreur** pour Discord, exporter un fichier **Enregistrer le rapport (.zip)...**, ou ouvrir un brouillon prérempli : **Envoyer un rapport...** brouillon.

- Après un plantage du code natif, le dossier `logs` conserve également un petit vidage mémoire et un rapport texte associé.
- Préparez et vérifiez les éléments du rapport avant de les partager ; les envois privés arrivent dans une boîte dédiée.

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

[Index complet des messages (JSON)](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/index.json#sha256=071f07e18f11c55065a69b4ce0b147dc3e6c6a3a2f3ca03c2cd3520fa593abe4)

Recherchez le code exact du message, du journal en direct ou du rapport de diagnostic. La casse est significative. Un même code peut avoir des détails différents ; conservez le message complet et l'action déclenchante.

Cette bibliothèque couvre les erreurs nommées, résultats de validation et familles de diagnostics CDMW du code source documenté. Certains codes enregistrés sont réservés et peuvent ne pas apparaître à chaque version. Elle n'attribue pas de sens CDMW aux erreurs Windows arbitraires, codes de sortie de processus ou erreurs d'un autre gestionnaire.

Les diagnostics sont cités à l'identique pour faciliter la recherche, y compris les messages anglais. Les accolades désignent des valeurs renseignées à l'exécution ou une famille de codes. Les conseils qui les accompagnent sont traduits. Les liens source indiquent le composant responsable du contrôle ; la version installée peut différer du code actuellement en ligne.

Lisez la gravité dans le rapport réel : error, fatal et blocker arrêtent généralement l'opération ; warning demande une vérification ; info et les captures réussies ne sont pas des échecs. Un résultat obsolète est normalement écarté pour protéger les travaux récents. Un contrôle réussi ne prouve ni l'apparence, ni le comportement en jeu, ni la compatibilité des sauvegardes.

Avant de réessayer une écriture, examinez la destination et le rapport de récupération. Conservez l'entrée d'origine et les sauvegardes. Ne contournez pas un refus de sécurité, ne supprimez pas les fichiers de récupération et ne réinstallez pas les mods en boucle pour effacer un code. Si la cause reste inconnue, utilisez Signaler un problème avec le code, le détail complet, la version de CDMW, le gestionnaire choisi et les étapes de reproduction.

L'index comprend les erreurs sans code, les refus de validation, les avertissements et les diagnostics natifs ou d'utilitaires. Recherchez une partie distinctive du message ainsi que son code. Les accolades et les paramètres avec pourcentage représentent des valeurs d'exécution, comme un chemin, un nombre ou une erreur en amont ; ce n'est pas du texte à saisir.

Chaque groupe présente les causes possibles et les étapes de résolution, puis les messages et leurs fichiers sources responsables. Une cause est une piste, pas un diagnostic prouvé par le seul libellé. Suivez toute instruction plus précise de l'erreur réelle. Un même message peut provenir de plusieurs outils.

L'audit des sources couvre le Python de l'application, les outils de fonction et les utilitaires Rust, C++ et .NET du projet. Tests unitaires, bancs de développement, fichiers générés et bibliothèques tierces intégrées sont exclus. Une entrée peut appartenir à un utilitaire facultatif ou à un chemin protégé que votre version installée n'utilise pas.

Certains échecs ne contiennent qu'une exception, un message système, une réponse de fournisseur ou une sortie de sous-processus fournie à l'exécution. Leurs textes possibles ne forment pas une liste CDMW finie. Le guide des erreurs externes explique comment identifier leur origine et conserver les détails nécessaires au diagnostic.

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

<a id="errors-native_tools"></a>

<details>
<summary><strong>Identifiants des utilitaires natifs et des outils de fonction</strong></summary>

Ces identifiants proviennent des utilitaires natifs, des tâches de texture et de la validation des outils. Un nom d'énumération ou un statut natif numérique identifie le composant qui signale l'erreur ; ce n'est pas un numéro d'erreur Windows. Consultez le message associé et la section correspondante pour les causes et solutions. En cas de rapport absent ou de publication échouée, vérifiez la sortie de l'utilitaire et la destination finale avant de réessayer.

[Explications, messages et fichiers source de ces codes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/codes-native_tools.txt)

[Fichiers ou ressources manquants](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/recovery.txt): `CDMW_MESH_INTERACTION_SESSION_NOT_FOUND`, `EmbeddedWindowError::WindowHandleUnavailable`, `PersistError::MissingTile`, `ReplayError::InvalidOrdinal`, `TexelError::MissingChannel`, `TextureError::Truncated`, `missing`, `missing_input`, `missing_job_results`, `missing_report`, `missing_report_items`, `placement_missing`

[Utilitaires manquants ou incompatibles](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/recovery.txt): `native_helper_missing`

[Accès refusé](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/recovery.txt): `access_denied`

[Fichiers en cours d'utilisation](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/recovery.txt): `CDMW_MESH_INTERACTION_BUSY`, `InteractionError::Busy`, `LoaderError::Busy`

[Opérations annulées](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/recovery.txt): `ArchiveError::Cancelled`, `HairError::Cancelled`, `OracleError::Cancelled`

[Opérations non prises en charge](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/recovery.txt): `ArchiveError::UnsupportedCompression`, `ArchiveError::UnsupportedEncryption`, `CDMW_FULL_ARCHIVE_UNSUPPORTED`, `EmbeddedWindowError::UnsupportedPlatform`, `FormatError::InvalidMagic`, `FormatError::UnsupportedExtension`, `FormatError::UnsupportedLayout`, `TextureError::UnsupportedDecode`, `invalid_decode_request`

[Données de fichier invalides ou incomplètes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/recovery.txt): `ArchiveError::DecodedSize`, `ArchiveError::InvalidPayloadIndex`, `ArchiveError::PayloadRange`, `ArchiveError::SparseDds`, `ArchiveError::Truncated`, `FormatError::InvalidHeader`, `FormatError::NonFiniteGeometry`, `FormatError::ParDecompression`, `MaterialSidecarError::InvalidEncoding`, `SessionError::InvalidPayload`, `TextureError::InvalidHeader`, `TextureError::InvalidPixelPayload`, `TextureError::TruncatedPayload`, `native_decode_failed`, `preparation_mismatch`

[Valeurs ou sélections invalides](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/recovery.txt): `ArchiveError::InvalidArchiveRoot`, `ArchiveError::InvalidPathOffset`, `BakeError::InvalidDimensions`, `BakeError::InvalidMesh`, `CDMW_FULL_ARCHIVE_INVALID_ARGUMENT`, `CDMW_MESH_AUTHORITY_REJECTED`, `CDMW_MESH_INTERACTION_INVALID_ARGUMENT`, `CDMW_MESH_INTERACTION_INVALID_SIZE`, `CDMW_MESH_INTERACTION_INVALID_STATE`, `CDMW_MESH_INTERACTION_REJECTED`, `EmbeddedWindowError::InvalidParentHandle`, `EmbeddedWindowError::UnexpectedWindowHandle`, `FormatError::InvalidSkeleton`, `HairError::Invalid`, `InteractionError::InvalidShape`, `InteractionError::InvalidTransition`, `MeshError::InvalidSource`, `PaintError::InvalidLayer`, `PersistError::BakedCache`, `PersistError::Invalid`, `RenderError::InvalidOverlay`, `RenderError::InvalidSnapshot`, `SessionError::InvalidManifest`, `TexelError::BufferLengthMismatch`, `TexelError::InvalidDimensions`, `TextureError::InvalidDimensions`, `chart_event_out_of_scope`, `descriptor_out_of_scope`, `invalid_encode_request`, `invalid_path`, `invalid_png_input`, `invalid_report_json`, `model_mismatch`, `orientation_zone_mismatch`, `preparation_blocked`, `preparation_invalid`, `unknown_operation`

[Limites des ressources et des formats](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/recovery.txt): `ArchiveError::CountOverflow`, `ArchiveError::EntryTooLarge`, `ArchiveError::IndexTooLarge`, `ArchiveError::PathLimit`, `ArchiveError::TooManyEntries`, `CDMW_FULL_ARCHIVE_BUFFER_TOO_SMALL`, `CDMW_MESH_INTERACTION_BUFFER_TOO_SMALL`, `FormatError::InvalidIndex`, `FormatError::ResourceLimit`, `FormatError::Truncated`, `InteractionError::ShapeLimit`, `MaterialSidecarError::ResourceLimit`, `MeshError::ResourceLimit`, `OracleError::CountOverflow`, `TextureError::ResourceLimit`, `path_too_long`

[Aucun élément à traiter](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/recovery.txt): `ArchiveError::EmptyPath`, `EvidenceError::InvalidDestination`, `FormatError::EmptyGeometry`, `PaintError::NothingToRedo`, `PaintError::NothingToUndo`, `RenderError::SurfaceFormat`

[Sortie existante ou conflictuelle](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/recovery.txt): `EvidenceError::DestinationExists`, `OracleError::DestinationExists`, `overwrite_rejected`

[État modifié ou périmé](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/recovery.txt): `ArchiveError::SourceChanged`, `CDMW_MESH_INTERACTION_REVISION_MISMATCH`, `InteractionError::StaleSnapshot`, `MeshError::StaleHandle`, `preparation_source_changed`

[Échecs graphiques et de rendu](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/recovery.txt): `RenderError::Device`, `RenderError::GpuFault`, `RenderError::NoAdapter`, `RenderError::ResourceLimit`, `RenderError::Surface`, `RenderError::SurfaceFrame`, `TextureError::UnsupportedUpload`

[Réglages, schémas et versions](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/recovery.txt): `CDMW_MESH_INTERACTION_UNSUPPORTED_VERSION`, `PaintError::InvalidBrush`, `PersistError::Schema`, `SessionError::Protocol`

[Échecs de sortie et de publication](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/recovery.txt): `animation_family_mismatch`, `atomic_publication_failed`, `descriptor_file_out_of_scope`, `socket_file_out_of_scope`

[Échecs inattendus ou transmis](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/recovery.txt): `ArchiveError::Io`, `ArchiveError::Lz4`, `ArchiveError::PartialDds`, `ArchiveError::PathCycle`, `BakeError::Texel`, `CDMW_FULL_ARCHIVE_FORMAT_ERROR`, `CDMW_FULL_ARCHIVE_IO_ERROR`, `CDMW_MESH_INTERACTION_INTERNAL_ERROR`, `CDMW_MESH_INTERACTION_SESSION_EXISTS`, `EvidenceError::Io`, `EvidenceError::Json`, `HairError::Budget`, `InteractionError::Mesh`, `LoaderError::Disconnected`, `MeshError::EmptyOperation`, `MeshError::Invariant`, `MeshError::MissingLod`, `OracleError::Evidence`, `OracleError::Io`, `OracleError::Json`, `PaintError::Bake`, `PaintError::Texel`, `PersistError::DamagedTile`, `PersistError::Dimensions`, `RenderError::Texture`, `ReplayError::Interaction`, `ReplayError::Mesh`, `SessionError::Io`, `SessionError::Json`, `accepted`, `animation_out_of_scope`, `case_left_behind`, `case_not_handled`, `destination_unrecorded`, `donor_risk`, `foreign_command`, `io_error`, `large_replacement`, `locked`, `native_item_failed`, `nonzero_returncode`, `operation_conflict`, `orientation_unreviewed`, `preview_deferred_by_environment`, `protected_path`, `shared_socket_modified`, `undefined_socket`, `unsafe_dds_input`

</details>

<a id="errors-archive"></a>

<details>
<summary><strong>Opérations sur les archives</strong></summary>

Ces codes proviennent du processus d'archives, de sa liaison avec CDMW ou de la récupération du catalogue. La lecture, requête ou exportation concernée s'arrête ; l'erreur seule n'implique pas une archive corrompue. Vérifiez chemin et étape indiqués. Fermez les opérations concurrentes, vérifiez accès et espace libre puis réessayez. Après une mise à jour du jeu ou des mods, réanalysez les sources actuelles. Pour un auxiliaire manquant ou incompatible, utilisez une distribution CDMW complète et cohérente. Les plantages, erreurs de protocole ou dépassements de délai répétés nécessitent le rapport d'erreur copié.

[Explications, messages et fichiers source de ces codes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/codes-archive.txt)

Codes expliqués dans le fichier lié : `backend_incompatible`, `dispatch_failed`, `export_destination_protected`, `file_sharing`, `invalid_archive`, `invalid_data`, `item_names_unavailable`, `operation_timeout`, `permission_denied`, `protocol_failure`, `source_missing`, `startup_timeout`, `unknown_error`, `unsupported_operation`, `worker_failure`, `worker_missing`

Codes concernés par les indications ci-dessus : `backend_unavailable`, `client_shutdown`, `duplicate_request`, `invalid_result`, `invalid_stream_payload`, `process_start_failed`, `protocol_mismatch`, `query_recovery_failed`, `recovery_fingerprint_changed`, `recovery_open_failed`, `recovery_session_missing`, `request_stalled`, `stale_generation`, `stale_response`, `unsupported_ignored_folders`, `worker_crashed`, `write_failed`

</details>

<a id="errors-mesh_runtime"></a>

<details>
<summary><strong>Exécution de l&#x27;Éditeur de maillage</strong></summary>

Ces codes stables identifient livraison des matériaux, changements de vue, sessions d'édition, réécriture et publication de paquets. Pour des textures absentes, résolvez les dépendances importées. En cas de panne du rendu, conservez un brouillon finalisé et rouvrez l'éditeur. Attendez les éditions en cours ; annulez une édition refusée ou revenez au dernier maillage accepté. Examinez la sortie avant de réessayer une génération échouée. Les codes de génération obsolète écartent généralement une ancienne réponse sans action requise, sauf si l'opération actuelle est également bloquée.

[Explications, messages et fichiers source de ces codes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/codes-mesh_runtime.txt)

Codes expliqués dans le fichier lié : `EDIT_FINISH_PENDING_COMMANDS`, `EDIT_REQUEST_STALE`, `EDIT_SELECTION_GENERATION_MISMATCH`, `EDIT_SESSION_RECOVERY_REQUIRED`, `MAT_COMPILE_FAILED`, `MAT_IMPORT_MANIFEST_MISSING`, `MAT_NO_TEXTURE_RESOURCES`, `MAT_PUBLICATION_SEND_FAILED`, `MAT_PUBLICATION_STALE`, `MAT_REQUIRED_TEXTURE_MISSING`, `MAT_ROLE_ACK_TIMEOUT`, `MAT_ROLE_UPDATE_REJECTED`, `PACKAGE_ATOMIC_COMMIT_FAILED`, `PACKAGE_RESOURCE_REFERENCE_MISSING`, `RENDERER_GENERATION_RETIRED`, `RENDERER_PROCESS_UNAVAILABLE`, `VIEW_MODE_SEND_FAILED`, `VIEW_MODE_STALE_UPDATE`, `WRITEBACK_EXACT_WRITER_REQUIRED`, `WRITEBACK_OUTPUT_SIGNATURE_MISMATCH`, `WRITEBACK_PROVENANCE_MISSING`, `WRITEBACK_TOPOLOGY_UNSUPPORTED`

</details>

<a id="errors-topology"></a>

<details>
<summary><strong>Topologie et provenance</strong></summary>

La reconstruction exacte exige un lien démontré entre géométrie modifiée et maillage d'origine. Ces blocages refusent la sortie si ce lien, la structure prise en charge ou la préservation des octets échoue. Annulez la modification incompatible ou revenez au paquet éditable d'origine ; utilisez Free Edit pour un paquet destiné à l'édition externe lorsque la sortie exacte pour le jeu est indisponible. N'inventez pas d'identités de sommets et ne retirez pas les contrôles de provenance. Une section PAC est limitée à 65 535 sommets et une ligne de skinning prise en charge à six influences positives.

[Explications, messages et fichiers source de ces codes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/codes-topology.txt)

Codes expliqués dans le fichier lié : `TOPOLOGY_BOUNDS_EXCEED_SOURCE`, `TOPOLOGY_CONTRACT_UNSUPPORTED`, `TOPOLOGY_EMPTY_SUBMESH_UNSUPPORTED`, `TOPOLOGY_FACE_ORIGIN_INVALID`, `TOPOLOGY_OPERATION_NOT_REBUILDABLE`, `TOPOLOGY_PAC_INDEX_LIMIT_EXCEEDED`, `TOPOLOGY_PROTECTED_BYTES_DIVERGE`, `TOPOLOGY_PROVENANCE_REQUIRED`, `TOPOLOGY_REVISION_DISCONTINUOUS`, `TOPOLOGY_SKIN_INFLUENCE_CAPACITY_EXCEEDED`, `TOPOLOGY_VERTEX_ORIGIN_INVALID`

Codes concernés par les indications ci-dessus : `TOPOLOGY_CHANGED`

</details>

<a id="errors-mesh_validation"></a>

<details>
<summary><strong>Validation et import de maillages</strong></summary>

Ces résultats viennent de l'analyse de maillages, de la revue d'import, de la validation des opérations et des contrôles d'export. Un blocage empêche la reconstruction concernée ; avertissements et différences doivent être examinés. Corrigez la pièce, face, sommet, matériau ou annexe indiqués puis revalidez. Conservez les originaux et identités correspondants. Restaurez les annexes supprimées ou utilisez une modification prise en charge au lieu de forcer un remplacement incompatible. Signalez aussi l'échec d'une entrée valide inchangée.

[Explications, messages et fichiers source de ces codes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/codes-mesh_validation.txt)

Codes concernés par les indications ci-dessus : `ARCHIVE_REFIT`, `BAKED_PREVIEW_TEXTURE`, `BONE_DATA_CHANGED`, `BOTH_CHANGED`, `BROWSE_CATEGORY`, `BROWSE_KIND`, `BROWSE_LIMIT`, `BROWSE_PATH`, `BROWSE_QUERY`, `CLOTH_DISPLACED`, `CLOTH_TRANSFER`, `CONFIG_VALUE`, `DIRECTION`, `EMPTY_MESH_ASSET`, `EXPORT_MODE`, `EXPORT_RESULT`, `EXTRA_OBJECT`, `FALLBACK_SCAN_REBUILD_BLOCKED`, `FEATURES`, `FILE_REF`, `FIT_BAKE`, `GLB_ACCESSOR`, `GLB_ASSET`, `GLB_ATTRIBUTE`, `GLB_BUFFER`, `GLB_CHUNK`, `GLB_EXTENSION`, `GLB_INDEX`, `GLB_JSON`, `GLB_LENGTH`, `GLB_MAGIC`, `GLB_MODE`, `GLB_POSITION`, `GLB_TOO_LARGE`, `GLB_TRUNCATED`, `GLB_VERSION`, `GLB_VERTEX_COUNT`, `HARD_EDGE`, `ID_INVALID`, `ID_MISSING`, `INFLUENCE_LIMIT`, `INVALID_INDEX_RANGE`, `INVALID_VERTEX_POSITION`, `ITEM_SET_REPLACEMENT`, `LINK_ID`, `LINK_MISMATCH`, `LOCAL_PATH`, `LOD_COUNT_CHANGED`, `LOOSE_VERTICES`, `MATERIAL_FACTOR`, `MATERIAL_SLOT_COUNT_CHANGED`, `MESSAGE_JSON`, `MESSAGE_SHAPE`, `MESSAGE_TOO_LARGE`, `MESSAGE_TYPE`, `MODIFIER_NOT_SENT`, `MODIFIER_TOPOLOGY`, `NON_FINITE`, `NORMALS_EDITED`, `NORMAL_DATA_MISSING`, `NOT_RETURNED`, `PART_DUPLICATED`, `PART_MISSING`, `PATH`, `PAYLOAD_DIGEST`, `PAYLOAD_MISSING`, `PAYLOAD_SIZE`, `PAYLOAD_TOO_LARGE`, `PREVIEW_CAMERA`, `PREVIEW_RESULT`, `PREVIEW_SIZE`, `PROTOCOL_VERSION`, `RAW_VERTEX_RECORDS_CHANGED`, `RETURN_FILES`, `RETURN_OUTCOME`, `RETURN_ROUTE`, `RIG_SHAPE`, `SCENE_ACTION`, `SCENE_REQUEST`, `SEARCH_RESULTS`, `SEQUENCE`, `SHAPE_KEY_ACTIVE`, `SOURCE_INDEX_COUNT_CHANGED`, `SOURCE_INDEX_MAP_MISSING`, `SOURCE_VERTEX_MAP_MISSING`, `SOURCE_VERTEX_OFFSET_CHANGED`, `SUBMESH_COUNT_CHANGED`, `SUBMESH_INDEX_COUNT_CHANGED`, `SUBMESH_VERTEX_COUNT_CHANGED`, `SUPERSEDED`, `TANGENT_DATA_MISSING`, `TEXTURE_OVERWRITE`, `TEXTURE_PNG`, `TEXTURE_ROLE`, `TOPOLOGY`, `TRANSFORM_CHANGED`, `UNKNOWN_BONE`, `UNKNOWN_FIELDS_CHANGED`, `UNKNOWN_SECTIONS_CHANGED`, `UV_DATA_MISSING`, `UV_SEAM_ADDED`, `VERTEX_STRIDE_CHANGED`, `ZERO_WEIGHT`, `bad_edit`, `bad_item_table`, `bad_layout`, `bad_model`, `bad_patch_table`, `bad_reference`, `bad_section`, `bad_type_table`, `blocked_edit_operation`, `bone_weight_row_mismatch`, `bounds_mismatch`, `cloth_guide.collapsed_triangles`, `cloth_guide.flat_triangles`, `cloth_guide.guide_limit`, `cloth_guide.invalid_influences`, `cloth_guide.layout`, `cloth_guide.needs_reduce_skinning`, `cloth_guide.non_manifold_edge`, `cloth_guide.nothing_left`, `cloth_guide.painted_lod_unused`, `cloth_guide.painted_no_source`, `cloth_guide.pins`, `cloth_guide.pins_misaligned`, `cloth_guide.reduced`, `cloth_guide.riding_pieces`, `cloth_guide.rule`, `cloth_guide.unheld_piece`, `degenerate_face`, `disallowed_edit_operation`, `duplicate_face`, `empty_mesh`, `empty_part`, `failed`, `inferred_parse_confidence`, `invalid_arguments`, `invalid_bone_index`, `invalid_bone_weight`, `invalid_face`, `invalid_face_index`, `invalid_operation_submesh`, `invalid_safe_skin_weight_row`, `invalid_vertex_position`, `large_scale_bounds`, `lod_count_changed`, `lod_identity_changed`, `lod_submesh_count_changed`, `malformed`, `material_slot_changed`, `material_slot_count_changed`, `material_slot_count_mismatch`, `mesh_edit_dotnet_save_failed`, `missing-sidecars`, `missing-uvs`, `missing_edit_operation`, `missing_edit_operations`, `missing_material_slot`, `missing_normals`, `missing_referenced_texture`, `missing_skeleton_metadata`, `missing_tangents`, `missing_texture_reference`, `no_op_roundtrip_not_passed`, `no_op_roundtrip_tolerant_differences`, `no_op_roundtrip_unexpected_differences`, `nonzero_padding`, `not_built`, `not_found`, `operation_source_map_invalid`, `operation_source_map_missing`, `operation_vertex_count_mismatch`, `original-sidecar-baseline-missing`, `paired-pamlod-restored`, `part_has_no_faces`, `preserved_unnormalized_bone_weights`, `refused`, `selected-sidecar-no-bindings`, `sidecar-binding-targets-changed`, `sidecar-bindings-added`, `sidecar-bindings-missing`, `sidecar_material_name_changed`, `sidecar_texture_path_changed`, `sidecar_warning`, `skin_weight_layout_unproven`, `skin_weight_operation_requires_exact_pac`, `skin_weight_palette_changed`, `skin_weight_protected_influences_present`, `skin_weight_source_map_changed`, `skin_weight_source_offsets_changed`, `skin_weight_topology_changed`, `skinning_count_mismatch`, `skinning_data_changed`, `source_index_count_changed`, `source_vertex_map_invalid`, `source_vertex_map_missing`, `source_vertex_offsets_changed`, `submesh-count-drift`, `submesh_index_count_changed`, `submesh_vertex_count_changed`, `supplemental-targets-restored`, `tangent_count_mismatch`, `texture_reference_changed`, `too_large`, `too_many_bone_influences`, `topology_operation_contract_unsupported`, `topology_operation_metadata_missing`, `topology_operation_provenance_missing`, `unknown_fields_changed`, `unknown_parse_confidence`, `unknown_sections_changed`, `unknown_tool`, `unmapped-sidecar-targets`, `unnormalized_bone_weights`, `unproven_edit`, `unproven_layout`, `unproven_type`, `unreached_items`, `unsafe_parse_confidence`, `unsupported_edit_operation`, `unsupported_mesh_format`, `unsupported_operation_lod`, `unsupported_sdk`, `unsupported_{mesh_format}_topology_change`, `untracked_edit_channel`, `uv_count_mismatch`, `verification_failed`, `vertex_stride_changed`, `zero_scale_bounds`, `{code}_blocks_rebuild`

</details>

<a id="errors-panels"></a>

<details>
<summary><strong>Résumés du maillage et récupération</strong></summary>

Ces codes indiquent qu'un panneau ne peut fournir un résumé ou une validation à jour. Il ne doit pas présenter un ancien instantané Python comme le maillage natif actuel. Attendez la fin de l'édition, resélectionnez le maillage et actualisez le rapport. Si le problème persiste, rouvrez le dernier brouillon accepté et signalez-le. Un résumé absent n'est pas une validation réussie.

[Explications, messages et fichiers source de ces codes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/codes-panels.txt)

Codes concernés par les indications ci-dessus : `mesh_editor_ui_state_invariant_failed`, `native_compare_snapshot_unavailable`, `native_skeleton_snapshot_unavailable`, `native_uv_snapshot_unavailable`, `native_workspace_snapshot_unavailable`, `rebuild_cancelled`, `rebuild_worker_failed`, `unexpected_{panel_name.value}_summary_failure`, `validation_worker_failed`, `{panel_name.value}_provider_unavailable`

</details>

<a id="errors-new_item"></a>

<details>
<summary><strong>Validation de la création d&#x27;objet</strong></summary>

Ces codes viennent de la spécification d'objet et des règles d'édition. Le champ ou l'étape nommés indiquent quoi corriger ; les erreurs bloquent le plan ou la sortie, les avertissements décrivent des choix expérimentaux ou inhabituels. Corrigez limites, identifiants et noms requis, chargez les références d'objets, choisissez des enregistrements compatibles et appliquez placements ou effets préparés avant de refaire le plan. Une référence absente peut venir d'une modification du modèle ou des données du jeu. N'utilisez pas d'identifiants bruts devinés.

[Explications, messages et fichiers source de ces codes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/codes-new_item.txt)

Codes concernés par les indications ci-dessus : `authoring.invalid`, `body_visibility.invalid`, `bonuses.levels`, `bonuses.range`, `buy_price.duplicate`, `buy_price.level`, `buy_price.not_in_template`, `buy_price.range`, `desc_key.needed`, `desc_key.same_as_name`, `effect.emitters.invalid`, `effect.layer.invalid`, `effect.layers.limit`, `effect.look.color`, `effect.look.unproven`, `effect.look.{name}`, `effect.offset`, `effect.rotation`, `effect.scale`, `effect.shape`, `effect.unknown`, `effect.unproven`, `enhancement.own_unproven`, `enhancement.shared`, `glow.invalid`, `icon.generated_for_template_model`, `internal_name.empty`, `internal_name.same_as_template`, `internal_name.shape`, `internal_name.taken`, `item_behavior.invalid`, `item_definition.invalid`, `item_groups.ignored`, `item_groups.unknown`, `item_inventory.invalid`, `item_key.range`, `item_key.taken`, `item_property.range`, `item_settings.invalid`, `item_settings.use_model`, `item_stats.invalid`, `max_stack.range`, `model_placement_not_applied`, `names.empty`, `names.english_missing`, `names.language_unknown`, `placement.insert_unsupported`, `placement.none`, `placement.old_item_missing`, `placement.old_item_not_in_store`, `placement.price`, `placement.price_ignored`, `placement.price_missing`, `placement.stock_count`, `placement.store_missing`, `placement.store_unknown`, `placement.swap_not_for_dmm`, `price.duplicate`, `price.not_in_template`, `price.range`, `recipes.inputs`, `recipes.keys`, `recipes.outputs`, `rewards.route`, `shader_controls.invalid`, `slots.capacity`, `slots.experimental`, `slots.no_stat_block`, `slots.range`, `slots.too_many`, `slots.unknown_material`, `sockets.no_stat_block`, `sockets.not_gear`, `sockets.range`, `sockets.too_many`, `sockets.unknown_item`, `sockets.unproven`, `stat.duplicate`, `stat.level`, `stat.not_in_template`, `stat.range`, `stat.unknown_status`, `stem.same_as_template`, `stem.shape`, `stem.taken`, `stem.unused`, `surface_settings.invalid`, `template.mismatch`, `template.missing`, `template.no_owned_stems`, `template.no_stat_block`, `template.not_equipment`, `template.placement`, `template.unknown`, `translucency.invalid`, `variant.dye`, `variant.glow`, `variant.material`, `variant.placement`, `variant.shader_controls`, `variant.translucency`, `variant_placement_not_applied`, `{field_name}.shape`, `{field_name}.taken`, `{field_name}.unconventional`

</details>

<a id="errors-dds"></a>

<details>
<summary><strong>Inspection des textures DDS</strong></summary>

Ces contrôles examinent en-tête DDS, format, dimensions, mipmaps et données avant utilisation ou export. Les résultats fatals refusent les données dangereuses. Réexportez la texture d'origine avec un format pris en charge et une chaîne complète de mipmaps ; vérifiez fichiers tronqués et espace libre. Préservez les textures techniques. Un contenu valide ou une inscription PATHC nécessaire constitue une information de format, pas un signalement de corruption.

[Explications, messages et fichiers source de ces codes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/codes-dds.txt)

Codes concernés par les indications ci-dessus : `bad_dimensions`, `bad_header_size`, `bad_magic`, `bad_pixel_format_size`, `depth_zero`, `dx10_header_too_short`, `effective_last4`, `header_too_short`, `last4_mismatch`, `mip_count_zero`, `missing_mips`, `non_power_of_two_dims`, `overlay_patched`, `payload_size_valid`, `payload_truncated`, `requires_pathc`, `unknown_alpha_layout`, `unknown_dxgi_format`, `unknown_fourcc`, `unknown_luminance_layout`, `unknown_pixel_format_flags`, `unknown_rgb_layout`

</details>

<a id="errors-materials"></a>

<details>
<summary><strong>Matériaux et associations de textures</strong></summary>

Ces diagnostics viennent de l'inspection des matériaux importés, de la synthèse d'aperçu et des contrôles du paquet. Ils peuvent résulter de fichiers absents, rôles de texture erronés, fonctions de shader non prises en charge ou fichiers annexes modifiés. Reconnectez les bonnes textures et vérifiez alpha, espace colorimétrique, normales et canaux empaquetés. Les informations de synthèse ou de repli décrivent des choix d'aperçu, pas un mod nécessairement défectueux. Vérifiez matériau et dépendances exportées ; un aperçu réussi ne prouve pas la compatibilité en jeu.

[Explications, messages et fichiers source de ces codes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/codes-materials.txt)

Codes concernés par les indications ci-dessus : `base_texture_used_as_emissive`, `compiler_failed`, `compiler_fallback`, `compiler_manifest_invalid`, `compiler_owner_conservation_failed`, `generated_base_luminance_capped`, `generated_channel_encode_failed`, `generated_channel_missing`, `generated_channel_outside_owned_root`, `inspection_failed`, `material_synthesis_budget_exceeded`, `material_synthesis_fallback`, `missing_payload`, `multi_role_texture_binding`, `neutral_metal_base_synthesized`, `no_reliable_full_base_albedo`, `normal_format_not_bc5`, `normal_srgb_format`, `normal_y_policy`, `normal_y_policy_unconfirmed`, `source_alpha_from_texture_channel`, `source_alpha_intent_without_opacity_evidence`, `source_alpha_without_opacity_texture`, `source_base_texture_bound_as_emissive`, `source_base_texture_bound_as_normal`, `source_emissive_scalar_no_texture`, `source_legacy_fixed_function_workflow`, `source_material_response_texture_bound_as_base`, `source_missing_base_color`, `source_missing_emissive`, `source_missing_metalness`, `source_missing_roughness`, `source_missing_roughness_metalness`, `source_missing_{channel}`, `source_packed_a_channel_technical`, `source_spec_gloss_derived_material_channels`, `source_spec_gloss_texture_as_base_color`, `source_spec_gloss_texture_bound_as_base`, `source_vertex_alpha_opacity`, `source_vertex_color_present`, `technical_slot_srgb_format`, `texture_bound_to_visible_and_technical_roles`, `texturelayer_kept_masked`, `uncompressed_channel_order`, `visible_color_linear_format_review`, `visible_color_technical_format`

</details>

<a id="errors-independent"></a>

<details>
<summary><strong>Objets indépendants et preuves liées aux sauvegardes</strong></summary>

Ces diagnostics d'isolation et de preuve concernent les objets indépendants expérimentaux. Ils décrivent des fichiers partagés, dépendances ou preuves de session modifiées ou incomplètes ; ils ne démontrent pas la sûreté des sauvegardes. Restaurez une sélection cohérente de paquets et le reçu correspondant, conservez des sauvegardes vérifiées et suivez la récupération documentée. Ne modifiez pas un reçu pour masquer une divergence et ne retirez pas un objet d'une sauvegarde sur la seule base d'un code informatif.

[Explications, messages et fichiers source de ces codes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/codes-independent.txt)

Codes concernés par les indications ci-dessus : `borrowed-contribution-resources`, `existing-content-edits`, `no-new-item`, `package-dependency`, `shared-file-composition`, `shared-integration`, `unverified-resource-assessment`, `unverified-resource-boundaries`

</details>

<a id="errors-capture"></a>

<details>
<summary><strong>Diagnostics de capture et de comparaison</strong></summary>

Ces identifiants viennent des outils de capture et de comparaison. Certains signalent une réussite ; d'autres une fenêtre, capture ou comparaison indisponible ou différente de la référence. Vérifiez fenêtre cible, focus, permissions de capture et conditions de référence identiques. Les écarts de couleur et luminosité sont des pistes de vérification, pas des corrections automatiques ni des preuves de fidélité au jeu. Conservez l'image d'origine et les détails.

[Explications, messages et fichiers source de ces codes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/codes-capture.txt)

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

[Ouvrir les étapes de résolution de ces messages](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/fr/recovery.txt)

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

1. Gardez l'aide et le wiki GitHub alignés dans les 13 langues chaque fois que l'un des deux est modifié.

- Avant l'export, comparez le dernier wiki publié avec la source de documentation partagée et reportez les corrections faites uniquement sur GitHub dans l'aide et ses traductions.
- Régénérez et vérifiez chaque guide et chaque référence de diagnostic, puis contrôlez le wiki publié après une mise à jour autorisée.
- Les exécutables existants conservent l'aide avec laquelle ils ont été construits jusqu'à leur reconstruction.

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

CDMW `0.12.0-alpha.16` · `373a14a7be92`
