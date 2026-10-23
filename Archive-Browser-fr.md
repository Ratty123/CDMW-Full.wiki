# Navigateur d'archives

[⌂ Accueil](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [☰ Index de la documentation](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-fr) · [🌐 Langue](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Index de la documentation</summary>

- [Navigateur d'archives](#archive_browser)
- [Guides du navigateur d'archives](#archive_guides)

</details>

<a id="archive_browser"></a>

## Navigateur d'archives

**Navigateur d'archives** est la surface d'inspection intégrée à l'application pour les données du package Crimson Desert. Il peut parcourir les archives sous forme plate ou arborescente, prévisualiser directement de nombreux formats pris en charge, extraire des fichiers et, pour les flux de travail pris en charge, soit corriger les archives du jeu, soit écrire une sortie libre prête à être modifiée avec prise en charge de la confirmation et de la sauvegarde.

> [!WARNING]
> **Remarque sur la première analyse :** ensemble **Paramètres > Chemins > Emplacements d'archives > Jeu/Package** d'abord. L’indexation globale facultative des side-cars peut prendre beaucoup de temps, car elle lit de nombreux side-cars de matériaux pour créer des connexions de texture inversée. Si vous l'activez, laissez-le se terminer ; le nombre de travailleurs et le comportement du cache sont configurés dans **Paramètres > Performances**.

| Zone | À quoi ça sert | Actions typiques |
| --- | --- | --- |
| Archiver des fichiers | Index consultable des entrées de package. | Filtrer, trier les colonnes, redimensionner les colonnes, changer de plat/dossiers/catégories, sélectionner des fichiers ou dossiers et lisez les **État** colonne pour le statut de mod actif/original/dupprimé ombré. |
| Aperçu | Aperçu rapide de l'élément sélectionné. | Afficher les images, les résumés de texte/XML/HKX à code couleur, les résumés binaires, l'audio/vidéo, les modèles 3D et le matériel dérivé du side-car contexte. |
| Famille d'actifs | Carte de connexion à la demande pour l'élément sélectionné. | Cliquez **Famille d'actifs** pour charger ou masquer sa liste de relations de textures, de matériaux side-cars, de squelettes, d'animations, de métadonnées, de packages, d'état de résolution et d'utilisation compte sans réduire la largeur d'aperçu initiale. |
| Détails | Métadonnées et diagnostics structurés. | Vérifiez les tailles, la compression, les étiquettes de paquet, les chaînes, les résumés d'importation, les diagnostics d'aperçu et les avertissements. |
| Recherche d'articles | Recherche visuelle d'éléments appuyée par les informations sur les éléments, la localisation, les icônes et les relations d'archive. | Recherchez par nom/catégorie d'élément, parcourez les icônes, revenez aux entrées d'archive et choisissez une source de placement parmi les éléments résolus. |
| Actions de maillage | Inspection, exportation et création directe de maillages. | Ouvrir dans Éditeur de maillage, exporter OBJ/FBX et les dépendances, examiner les références et séparer les flux de travail HKX/placement non liés. |
| Placement et animations | Placement d'équipement et revue d'animation. | ouvrez l'espace de travail dédié depuis Authoring. Les actions HKX sont temporairement absentes des menus contextuels Outils et Fichier ; l'inspection en lecture seule reste disponible. |

- Analysez les racines des packages et mettez en cache l'index d'archive découvert localement.
- Filtrer par chemin, package, dossier, rôle probable, taille et prévisualisation, puis basculer entre la navigation plate et arborescente si nécessaire.
- Utilisez l’ **État** colonne pour comprendre les doublons des gestionnaires de mods tels que DMM : les lignes de mod actives remplacent les originales, les lignes ombrées sont présentes mais pas la charge utile active, et les lignes ajoutées par le mod n'ont pas d'équivalent original.
- Aperçu des DDS/images pris en charge, des fichiers de type texte, des ressources structurées telles que `.app_xml`, `.prefabdata_xml`, `.prefab`, `.levelinfo`, `.palevel`, `.roadsector`, `.road`, `.nav`, `.pabc`, `.pabv`, `.pabgb`, `.pabgh`, résumés HKX/Havok, audio/vidéo et éléments de modèle tels que `.pam`, `.pamlod`, et `.pac`.
- Extraire le contenu sélectionné ou filtré vers des dossiers libres.
- Utilisez **Recherche d'articles** quand un nom/une catégorie/une icône est un meilleur point de départ qu'un chemin brut ; Les catégories d'armures et d'équipements équestres sont déduites des noms d'objets, des identifiants et des métadonnées du jeu lorsque cela est possible.
- Utilisez **Recherche de corps et visages** pour parcourir les modèles et variantes, y compris les créatures et montures, avec des miniatures et un aperçu interactif indépendant.
- Inspectez les textures du modèle référencé, exportez les maillages pris en charge au format OBJ/FBX avec les dépendances, ou ouvrez-en un directement dans Éditeur de maillage. Le remplacement/l'aperçu d'importation, l'échange, l'édition de matériaux et les transferts d'outils de texture ne sont pas des actions de maillage Navigateur d'archives.
- Utilisez [Placement et animations](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-fr#placement_studio) pour examiner le placement des équipements pris en charge, les prises et les remplacements d'animations.
- Inspectez et extrayez les entrées DDS sans les modifier ici, corrigez les entrées audio prises en charge et restaurez les sauvegardes créées par les opérations de correction non liées à la texture prises en charge.
- Utilisez Textures pour modifier, recolorer, agrandir et vérifier les remplacements.

Tous les formats d'archive ne sont pas modifiables. La prise en charge de la navigation et de l'aperçu est plus large que la prise en charge des correctifs, utilisez donc les actions visibles à côté de l'aperçu pour voir ce qui est actuellement disponible pour l'entrée sélectionnée.

<a id="archive_guides"></a>

## Guides du navigateur d'archives

### Analysez les packages

1. Définissez la racine du package dans **Paramètres > Chemins > Emplacements des archives**. Il doit s’agir du dossier Crimson Desert ou de la racine de paquet qui contient les fichiers d’archive du jeu.
1. Cliquez **Numériser**. Réutilisez le résultat mis en cache lors des analyses suivantes si les fichiers du paquet n’ont pas changé.
1. Utilisez la vue plate lors d'une recherche large et la vue arborescente lorsque vous suivez des dossiers.

> [!NOTE]
> **Trouver des éléments rapidement :** la recherche principale vérifie les chemins, les noms de base et les alias d'élément/localisation liés lorsque l'index du nom de l'élément est disponible. **Nom de l'article** affichent un nom de hachage ItemInfo/localisation vers le modèle direct lorsqu'il est disponible, sinon il affiche le nom de famille de modèles, d'icône, de texture ou de side-car le mieux associé. Passez la souris sur la cellule pour voir si le nom est exact ou déduit ; un nom déduit est une preuve de navigation, et non une preuve que le fichier sélectionné est cet élément.

### Trouver les fichiers utiles

- Filtrer par fragments de chemin, package, extension de fichier, rôle, taille et prévisualisation.
- Utilisez des filtres d'inclusion pour ce que vous voulez et des filtres d'exclusion pour les familles bruyantes.
- Pour les maillages et les side-cars, cliquez sur **Famille d'actifs** pour charger les textures associées, XML, les side-cars de matériaux, les squelettes et les métadonnées uniquement lorsque cela est nécessaire.
- Utilisez **Recherche d'articles** pour la recherche basée sur le nom/l'icône/la catégorie lorsque le chemin de l'archive est inconnu.

### Trouver des corps et visages

Après l'analyse, ouvrez **Recherche de corps et visages**. Choisissez **Corps** ou **Visages**, puis **Ressources uniques** ou **Variantes d'apparence**. Recherchez des noms, ID ou chemins, puis filtrez par composant, famille et état de résolution.

**Utilisé par / Composants** relie les maillages partagés et les apparences. **Afficher les fichiers exacts** ou **Afficher les fichiers liés** renvoie la sélection au navigateur d'archives pour l'extraction ou l'exportation. Les miniatures se chargent pendant la navigation.

**Apparence de base** applique le contexte pris en charge ; la personnalisation complète n'est pas reproduite. **Textures indisponibles** indique un aperçu géométrique seul. Les visages intégrés utilisent leur corps ; les modèles non résolus restent listés avec leurs sources. Rouvrez la recherche après l'actualisation des archives.

| Objectif | Utilisez | Remarques |
| --- | --- | --- |
| Trouver un modèle de personnage ou d'élément | Recherche par racine de fichier, dossier ou nom dans le jeu ; utilisez **Nom de l'article** colonne quand disponible. | L'info-bulle identifie les noms directs et les preuves de navigation déduites sans consacrer une deuxième colonne de tableau à la confiance. |
| Indiquer quel doublon est actif | Lisez l' **État** colonne. | **Mod actif** est la charge utile de remplacement qui l'emporte actuellement sur un original ; **Original ombré** ou **Mod ombré** signifie qu'une autre ligne avec le même chemin virtuel a la priorité. |
| Trouver des textures utilisées par un modèle | Sélectionnez le modèle et cliquez **Famille d'actifs**. | Résolu signifie que l'application a trouvé une entrée d'archive ; partiel signifie que les métadonnées existent mais que certaines données de décodage de texture ou d'archive sont incomplètes. |
| Vérifier l'emplacement de l'équipement | Ouvert **Placement et animations**. | préparez la cible et le remplacement, comparez leur placement et leur animation, puis examinez les fichiers exacts avant l'exportation. |
| Trouver des valeurs matérielles | Rechercher `.pac_xml`, `.pam_xml`, `.pamlod_xml`, ou `.pami` side-cars. | Inspectez le fichier compagnon et sa famille de ressources comme contexte en lecture seule. L’éditeur de maillage propose Lueur, Translucidité et Expériences de shader à titre expérimental pour les parties prises en charge dont les dépendances de matériaux sont capturées. |
| Comprendre un fichier sélectionné | Ouvert **Détails**. | Les détails incluent le package, la taille brute/stockée, la compression, l'aperçu diagnostics, chaînes lisibles et résumés d'importation. |

### Doublons modifiés et lignes actives

- Lorsque les packages d'origine et modifiés contiennent le même chemin virtuel, le navigateur garde les deux lignes visibles afin que vous puissiez inspecter exactement ce qui existe.
- **Mod actif** et **Original actif** marquez la ligne qui gagne actuellement pour ce chemin virtuel. **Ombré** les lignes ont une priorité inférieure. **Mod ajouté** signifie que le fichier n'existe que dans un package de mod.
- Utilisez-le avant d'extraire ou de remplacer des fichiers afin de savoir si vous recherchez des données de jeu originales ou un remplacement de DMM/gestionnaire de modules.

### Extraire ou transférer

- **Exporter la sélection** est le chemin le plus sûr pour un petit nombre de fichiers.
- **Exporter tout** ou filtrée est utile après avoir vérifié que le filtre correspond exactement à ce que vous attendez.
- Extrayez les images DDS/compatibles si nécessaire, puis ouvrez directement l'outil de texture dédié. Navigateur d'archives maintient le traitement des textures en dehors de sa surface d'action normale.

Le correctif d'archive est intentionnellement séparé de la navigation normale. Les actions de correctif n'apparaissent que pour les formats pris en charge et utilisent une confirmation explicite ainsi qu'une sauvegarde/restauration si disponible.

### Références

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/README.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-zh-Hant)
