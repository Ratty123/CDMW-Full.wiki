# Textures

[⌂ Accueil](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [☰ Index de la documentation](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-fr) · [🌐 Langue](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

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
- [Sortie et mise en scène DDS](#dds_output)
- [Mise à l'échelle et backends](#upscaling_backends)
- [Profils de planificateur](#workflow_planner_profiles)
- [Chemins du planificateur](#workflow_planner_paths)

</details>

<a id="workflow_overview"></a>

## Textures

**Textures** conserve les mêmes documents, calques, historique, sélection et liens vers les DDS originaux dans Modifier, Remplacer, Recolorer et Agrandir.

- **Modifier**: ajoutez des images ou ouvrez un projet existant, puis utilisez l’éditeur de calques.
- **Remplacer**: ouvrez un dossier de fichiers PNG/DDS modifiés ailleurs, associez automatiquement les originaux et créez un mod. Recharger le dossier actualise le lot ; Supprimer la sélection et Tout effacer le gèrent sans modifier chaque fichier.
- **Recolorer**: ajoutez un dossier de mod ou un ZIP, sélectionnez les textures ou couleurs de matériaux prises en charge et vérifiez un modèle.
- **Agrandir**: analysez le dossier racine DDS d’origine configuré ou utilisez les ressources actuelles, configurez les chemins de sortie, profils, règles et moteur, puis prévisualisez la politique.
- **Vérifier et exporter**: choisissez l’export d’images modifiées, les correspondances de remplacement, les paquets de recoloration ou les images agrandies. Les originaux ambigus nécessitent une correspondance explicite.

Les traitements par lots préparent leurs sorties et les publient uniquement en cas de succès. Une annulation ou un échec conserve la sortie précédente. Ces exports ne modifient ni les mods sources ni les archives du jeu.

<a id="texture_workflow_guides"></a>

## Guides Texture Workflow

### Reconstruire DDS sans mise à l'échelle

1. Définir **Racine DDS d'origine**, **Racine PNG**, et **Racine de sortie**. L’assistant DDS natif fourni est sélectionné automatiquement.
1. Définissez le backend sur **Désactivé**.
1. Placez les fichiers PNG modifiés sous **Racine PNG** en utilisant des chemins relatifs correspondants.
1. Utilisez **Numériser**, puis **Politique d'aperçu**, puis **Commencer**.

### Test de mise à l'échelle NCNN direct

1. Configurez l'exécutable NCNN et le dossier modèle.
1. Commencez avec la couleur/l'interface utilisateur/le contenu émissif uniquement, ou attribuez des règles de chemin exact pour les fichiers que vous souhaitez tester.
1. Utilisez une valeur de tuile modeste si la VRAM est limitée. Si le backend échoue, réduisez la taille des vignettes avant de changer de modèle.
1. Examinez dans Comparer, puis développez le filtre.

### Utilisez des profils pour un dossier mixte

1. Créez ou dupliquez des profils de flux de travail pour les couleurs visibles, conservez uniquement les cartes techniques et tout besoin spécial de sortie DDS.
1. Ajoutez des règles globales générales pour les familles de suffixes courantes vers le haut.
1. Utilisez **Fichiers correspondants** pour créer des règles de chemin exact pour les exceptions vers le bas.
1. Ouvert **Politique d'aperçu** et confirmez la colonne d'action finale avant d'exécuter.

<a id="texture_editor"></a>

## Textures: Modifier

**Textures > Modifier** propose des calques, masques, sélections, verrous de canaux, pinceaux, clonage/correction, maculage, netteté et adoucissement.

Le passage à Recolorer ou Agrandir conserve les sessions, l’historique, les DDS d’origine et les associations aux cibles. Utilisez **Vérifier et exporter** pour produire des DDS, PNG, projets ou paquets de remplacement. Les transferts vers le Créateur d’icônes restent disponibles. Les contraintes des cartes techniques s’appliquent toujours.

<a id="replace_assistant"></a>

## Textures : Remplacer

Ouvert **Textures > Remplacer**. **Ouvrir le dossier** remplace le travail de textures partagé par les fichiers PNG/DDS d’un dossier et de ses sous-dossiers. **Recharger le dossier** relit ce dossier après des modifications externes ; **Ajouter des fichiers** ajoute des fichiers. Les chargements de dossiers annulés, échoués ou vides conservent le lot actuel.

Sélectionnez des lignes pour **Supprimer la sélection**, ou utilisez **Tout effacer**. Les cases à cocher déterminent les éléments exportés. Une seule confirmation est demandée avant de fermer les documents de l’éditeur ; les fichiers source et les paquets précédents sont conservés.

Sous **Originaux pour la correspondance automatique**, choisissez **Archives du jeu** pour rechercher dans l’archive chargée, ou **Dossier DDS local** et **Choisir un dossier...** pour rechercher dans un dossier et ses sous-dossiers. Cliquez sur **Correspondance automatique** à nouveau après l’ajout d’originaux. La **Fichier sélectionné** ligne propose **Choisir un DDS local...** et **Choisir un DDS d’archive...** pour attribuer un original à un remplacement.

Résolvez les originaux manquants ou ambigus, choisissez un profil de paquet, puis créez un paquet de remplacement non compressé. Les fichiers importés ne s’ouvrent pas dans l’éditeur. **Ouvrir dans l’éditeur** ouvre volontairement une texture ; ses modifications actuelles restent disponibles pour la création de paquets.

<a id="texture_recolor"></a>

## Textures: Recolorer

**Textures > Recolorer** accepte un dossier de mod non empaqueté ou un ZIP. Ses cibles apparaissent dans la liste de ressources commune.

Choisissez un modèle et des cibles, prévisualisez le traitement des couleurs sur le canevas commun et ouvrez les textures modifiables dans Modifier si nécessaire. Les modifications actuelles du document alimentent les aperçus et exports de recoloration. Les cibles de couleur de matériau conservent l’identité de leur fichier annexe.

Utilisez **Vérifier et exporter > Paquet de recoloration** pour choisir les profils de gestionnaire et la sortie. Les sources restent inchangées ; les tâches infructueuses conservent la sortie précédente.

<a id="compare_review"></a>

## Vérifier et exporter

**Vérifier et exporter** utilise les ressources sélectionnées et l’état actuel du document.

- **Texture modifiée**: exportez en DDS ou PNG, ou enregistrez le projet avec ses calques.
- **Correspondances de remplacement**: ouvre l’onglet Remplacer pour importer des dossiers, associer les originaux et créer des paquets. Choisissez explicitement les correspondances ambiguës.
- **Paquet de recoloration**: choisissez un profil de gestionnaire et un emplacement de sortie pour le modèle de recoloration actuel.
- **Paquet agrandi**: vérifiez la progression du lot et les paramètres de sortie.

Le canevas commun propose des vues d’origine et partagées. Les résultats d’export restent disponibles lors des changements de mode ; les lots échoués ou annulés conservent la sortie utilisable précédente.

<a id="workflow_profiles"></a>

## Profils de flux de travail

<details>
<summary>Profils de flux de travail</summary>

**Profils de flux de travail** sont des ensembles de remplacement nommés réutilisables. Ils sont attribués par des règles ordonnées et remplacent uniquement les champs que vous remplissez. Les champs vides héritent des paramètres de flux de travail globaux actuels.

### Champs de profil sélectionnés

- **Nom**: nom d'affichage utilisé dans le tableau des règles et table des fichiers correspondants.
- **Action**: forcer un mode d'action pour les fichiers correspondants. `Hériter le planificateur` permet au planificateur de décider ; `Amélioration puis reconstruction`, `Reconstruire à partir de PNG`, `Conserver l'original`, et `Sauter` forcez ce résultat.
- **Format DDS / Taille DDS / Mipmaps**: remplacements de sortie DDS facultatifs appliqués une fois le fichier mis en correspondance.
- **Modèle NCNN direct / Échelle / Mosaïque / Args supplémentaires / Post-correction**: remplacements facultatifs de NCNN direct par fichier. Ceux-ci n'ont d'importance que lorsque le backend sélectionné est direct. **Real-ESRGAN NCNN**.

### Profils du démarreur

- **Couleur de démarrage/Albédo**: ligne de base de mise à l'échelle par lots pour les textures de style de couleur visibles.
- **Démarreur normal**: conserver la première ligne de base pour les cartes normales.
- **Hauteur/déplacement du démarreur**: conserver la première ligne de base pour les cartes de hauteur/déplacement scalaires.
- **Spéculaire du démarreur**: conserver la première ligne de base pour les masques scalaires de type spéculaire.

Les entrées sont censées être des valeurs par défaut saines, et non des « meilleures » réponses universelles. Si une famille de fichiers doit vraiment être reconstruite ou directement NCNN, dupliquez le démarreur et créez une variante plus agressive.

</details>

<a id="workflow_rules"></a>

## Règles ordonnées

<details>
<summary>Règles ordonnées</summary>

**Règles ordonnées** sont évalués de haut en bas avec **le dernier match gagne**. Les règles de chemin exact et les règles glob partagent une même liste.

### Champs de règle sélectionnés

- **Activé**: les règles désactivées restent dans la liste mais sont ignorées.
- **Correspondance**: `Motif glob` correspond aux modèles de nom de base ou de chemin relatif ; `Chemin exact` cible un chemin relatif exact.
- **Modèle**: le chemin global ou relatif exact à correspondre.
- **Profil de flux de travail**: attribue l'un des profils de flux de travail réutilisables ci-dessus.
- **Sémantique**: remplacement sémantique manuel facultatif comme `normal:normal` ou `height:displacement`.
- **Profil de planificateur**: remplacement facultatif du profil de traitement qui modifie les hypothèses du planificateur telles que la compression préférée, l'espace colorimétrique et le comportement de préservation. Voir [Profils de planificateur](https://github.com/Ratty123/CDMW-Full/wiki/Textures-fr#workflow_planner_profiles).
- **Espace colorimétrique**: remplacement facultatif de l'espace colorimétrique au niveau des règles.
- **Politique alpha**: remplacement facultatif de la gestion alpha au niveau des règles.
- **Chemin du planificateur**: remplacement de chemin facultatif qui indique au planificateur quel itinéraire intermédiaire privilégier. Voir [Chemins du planificateur](https://github.com/Ratty123/CDMW-Full/wiki/Textures-fr#workflow_planner_paths).

### Notes de rédaction

- Placez les règles de famille générales en haut et les correctifs ponctuels de chemin exact vers le bas.
- Utilisez l’ [Fichiers correspondants](https://github.com/Ratty123/CDMW-Full/wiki/Textures-fr#workflow_matched_files) table lorsque vous souhaitez transformer rapidement les lignes sélectionnées en règles d'affectation de chemin exact.
- Si vous n'êtes pas sûr, inspectez le résultat dans **Politique d'aperçu** avant d'exécuter **Commencer**.

</details>

<a id="workflow_matched_files"></a>

## Fichiers correspondants

<details>
<summary>Fichiers correspondants</summary>

**Fichiers correspondants** est un tableau dynamique pour l'ensemble de correspondances du workflow actuel : fichiers DDS sous **Racine DDS d'origine** qui correspondent également au filtre de dossier/fichier actuel.

### Colonnes

- **Chemin**: chemin relatif à l'intérieur de la racine DDS d'origine actuelle.
- **Sémantique**: type/sous-type sémantique actuel déduit ou remplacé.
- **Règle**: la dernière règle ordonnée correspondante.
- **Flux de travail**: le profil de flux de travail attribué, le cas échéant.
- **Sortie DDS**: résumé de remplacement de sortie DDS effectif.
- **NCNN**: résumé NCNN direct effectif pour ce fichier.
- **Action**: action finale planifiée après la combinaison du planificateur, de la règle, du profil, du backend et de la logique de sécurité.

**Attribuer un profil** crée de nouvelles règles de chemin exact pour la sélection rangées. Étant donné que les règles ordonnées sont gagnantes en dernier match, ces règles d'affectation uniques sont ajoutées à la fin de la liste de règles actuelle.

</details>

<a id="dds_output"></a>

## Sortie et mise en scène DDS

<details>
<summary>Sortie et mise en scène DDS</summary>

**Sortie DDS** définit les valeurs par défaut de reconstruction globale pour les fichiers qui ne reçoivent pas de profil de flux de travail remplacer.

- **Formater**: faites correspondre le DDS d'origine ou forcez un format DDS natif pris en charge.
- **Taille**: reconstruction à la taille PNG, à la taille DDS d'origine ou à une taille personnalisée.
- **Mipmaps**: conservez le nombre d'origine, générez une chaîne complète, utilisez un seul mip ou forcez un décompte personnalisé.
- **Staging DDS**: lorsqu'elle est activée avec un backend de mise à l'échelle, l'application convertit d'abord les fichiers DDS correspondants en une racine PNG intermédiaire avant l'exécution du backend.

Les profils de workflow peuvent les remplacer par fichier. C'est pourquoi la sortie DDS doit être considérée comme la couche globale par défaut, pas toujours comme le résultat final.

</details>

<a id="upscaling_backends"></a>

## Mise à l'échelle et backends

<details>
<summary>Mise à l&#x27;échelle et backends</summary>

L'application prend en charge trois modes de haut niveau dans **Mise à l'échelle**.

- **Désactivé**: pas de backend haut de gamme. Le workflow peut toujours reconstruire le DDS à partir des entrées PNG existantes.
- **Real-ESRGAN NCNN**: backend direct dans l'application avec modèle global, échelle, vignette, arguments supplémentaires, comportement de nouvelle tentative/de repli et correction de post facultative.
- **chaiNNer**: backend basé sur une chaîne externe. La chaîne reste la source de vérité sur ce qui se passe réellement.

### Remarques importantes

- Les remplacements NCNN directs par fichier ne s'appliquent que lorsque le backend sélectionné est direct **Real-ESRGAN NCNN**.
- Les règles de texture automatiques et le comportement du planificateur sont toujours importants même lorsqu'un backend haut de gamme est activé.
- **Exécuter le résumé** est la vue de contrôle en amont en lecture seule pour les sources actuelles, le backend, les préréglages de texture et le comportement d'exportation.
- **Politique d'aperçu** est la vue en plan par fichier pour l'ensemble de correspondances de flux de travail actuel.

</details>

<a id="workflow_planner_profiles"></a>

## Profils de planificateur

<details>
<summary>Profils de planificateur</summary>

**Profil de planificateur** est un profil de traitement de bas niveau utilisé par le planificateur. Il influence le format de texture préféré, l'espace colorimétrique, la politique alpha, l'indice MIP, les types de chemin autorisés et le comportement de préservation d'abord.

- `color_default`: textures de couleurs visibles. Préfère la gestion des couleurs compatible sRGB et le traitement MIP de style de couleur.
- `color_cutout_alpha`: textures visibles avec découpe alpha où la couverture alpha doit être préservée plus soigneusement.
- `ui_alpha`: textures visibles de style interface utilisateur avec alpha.
- `normal_bc5`: cartes normales. Linéaire, orienté BC5, priorité à la préservation.
- `scalar_bc4`: données scalaires/masques génériques monocanal. Linéaire, orienté BC4, préserver d'abord.
- `scalar_high_precision_bc4`: cartes techniques scalaires éligibles qui peuvent utiliser le chemin technique de haute précision au lieu du chemin PNG visible générique.
- `packed_mask_preserve_layout`: masques de canaux compressés et cartes de réponse. Préservez d'abord pour éviter la dérive des canaux.
- `premultiplied_alpha_review_required`: contenu alpha prémultiplié qui doit être révisé manuellement.
- `float_or_vector_preserve_only`: données flottantes, vectorielles ou autres données techniques sensibles à la précision qui doivent rester uniquement conservées.

En pratique, utilisez des profils de workflow pour le comportement par lots face à l'utilisateur et utilisez les profils de planificateur uniquement lorsque vous avez spécifiquement besoin de modifier les hypothèses techniques du planificateur pour un fichier ou une famille de fichiers correspondant.

</details>

<a id="workflow_planner_paths"></a>

## Chemins du planificateur

<details>
<summary>Chemins du planificateur</summary>

**Chemin du planificateur** choisit l'itinéraire intermédiaire que le planificateur doit préférer pour un fichier correspondant.

- `visible_color_png_path`: Chemin PNG de couleur visible : images intermédiaires génériques sur 8 bits pour les textures de couleur.
- `technical_preserve_path`: Chemin technique de préservation : conserve le DDS original, car le flux actuel n'est pas jugé fiable pour cette texture.
- `technical_high_precision_path`: Chemin technique haute précision : utilise des PNG intermédiaires à grande profondeur pour les textures techniques scalaires admissibles, plutôt que le chemin générique de couleur visible.

### Comportement du back-end

- **Backend désactivé**: le chemin en couleur visible est reconstruit à partir des entrées PNG actuelles. Le chemin de haute précision peut être reconstruit à partir de données PNG valides à haute résolution, le cas échéant.
- **NCNN direct ESRGAN réel**: le chemin des couleurs visibles est pris en charge. Le chemin technique de haute précision n'est pas pris en charge dans la tranche actuelle, donc préserver le comportement gagne lorsque ce chemin est choisi.
- **chaiNNer**: seul le chemin de couleur visible est approuvé dans la tranche actuelle. Les chemins de préservation technique/haute précision restent prioritaires.

Utilisez les remplacements de chemin du planificateur avec précaution. Forcer les textures techniques `visible_color_png_path` est intentionnellement traité comme un choix à plus haut risque.

</details>

### Références

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/texture_workflow/README.md)
- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/replace_assistant/README.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Textures) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Textures-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Textures-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Textures-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Textures-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Textures-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Textures-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Textures-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Textures-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Textures-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Textures-zh-Hant)
