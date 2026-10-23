# Éditeur de maillage

[⌂ Accueil](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [☰ Index de la documentation](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-fr) · [🌐 Langue](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Index de la documentation</summary>

- [Ouvrir et modifier un maillage](#mesh_editor-1)
- [Pièces](#mesh_editor-2)
- [Importer un modèle de remplacement](#mesh_editor-3)
- [Expériences de matériaux](#mesh_editor-4)
- [Paramètres des sommets](#mesh_editor-5)
- [Profils de tissu créés](#mesh_editor-6)
- [Outils de coiffure (expérimentaux)](#mesh_editor-7)
- [Plate-forme et poids](#mesh_editor-8)
- [Morphologie et ajustement](#mesh_editor-9)
- [Terminer l'édition du maillage](#mesh_editor-10)
- [Brouillons](#mesh_editor-11)
- [Exporter le fichier de maillage](#mesh_editor-12)
- [Construire un module](#mesh_editor-13)

</details>

<a id="mesh_editor"></a>

**Éditeur de maillage** ouvre les archives prises en charge ou les maillages locaux dans l'éditeur Rust/D3D12 intégré. Un assistant manquant ou incompatible bloque l'édition et propose de réessayer.

<a id="mesh_editor-1"></a>

## Ouvrir et modifier un maillage

- choisissez Ouvrir dans l'éditeur de maillage pour un PAC, PAM ou PAMLOD pris en charge. La géométrie importée utilise l'itinéraire Free Edit disponible.
- Utilisez la sélection, les transformations, les pinceaux, la topologie, le nettoyage, les normales, les UV, les calques et Morph & Refit lorsqu'ils sont disponibles. Chaque commande désactivée explique sa limite.
- Exact Game Asset conserve les enregistrements source protégés. Free Edit permet les modifications de géométrie prises en charge pour une nouvelle sortie validée.
- Les modifications et Annuler/Rétablir restent dans une session isolée jusqu'à ce que Finish Edit Mesh valide et publie le résultat. Exécutez à nouveau la validation avant d'exporter la révision modifiée.

Utilisez Orbit pour naviguer sans éditer : faites glisser avec le bouton droit pour tourner, avec le bouton central pour déplacer la vue, et utilisez la molette pour zoomer. Fit cadre tout le maillage ; Frame Selected cadre la sélection. Solid (Textured) nécessite des matériaux résolus. Solid + Wire, X-Ray, Normals, Bounds et Bones proposent des vues d’inspection.

<a id="mesh_editor-2"></a>

## Pièces

Voir masque la géométrie uniquement dans l'aperçu ; Mod ou Inclure contrôlent son inclusion dans la sortie. Utilisez Aperçu de la sortie pour inspecter le résultat préparé. Ilots maillés traite les éléments déconnectés au sein d'une partie. Les correspondances de LOD inférieurs non prises en charge bloquent l'exclusion au lieu de deviner quels triangles supprimer.

<a id="mesh_editor-3"></a>

## Importer un modèle de remplacement

Utilisez Import Replacement... pour remplacer tout un maillage d’archive ou certaines parties. Associez chaque partie importée, puis choisissez les matériaux d’origine ou les matériaux et textures importés.

Les imports conservent leur taille et leur position décodées. Fit to Original est facultatif ; Reset Placement restaure le placement importé. Mod contrôle les parties exportées, indépendamment de leur visibilité.

Les maillages à apparence neutre affichent un avertissement Expérimental ; les imports et l’inclusion dans le mod sont disponibles sans bouton d’activation supplémentaire. La position, l’échelle ou l’animation peuvent être incorrectes en jeu. Les imports conservent leur placement ; l’export inverse la transformation d’affichage neutre à l’aide des poids de déformation transférés. Une géométrie invalide ou des dépendances manquantes bloquent toujours la sortie.

Output Preview affiche le résultat préparé. Terminez, validez, puis utilisez Build Mod pour inclure les fichiers associés requis. Les brouillons conservent la géométrie, les parties incluses, les matériaux et le placement.

Le remplacement prend en charge un fichier PAC, PAM ou PAMLOD compatible à la fois. Supprimez d’abord les liaisons Morph & Refit actives ; les structures non prises en charge ou les dépendances manquantes bloquent Apply.

<a id="mesh_editor-4"></a>

## Expériences de matériaux

Sélectionnez des parties, puis ouvrez Lueur, Translucency ou Expériences de shaders sous leurs propres rubriques de l'Inspecteur. Pièces peut rester replié pendant la modification des matériaux. Ilots maillés est initialement replié dans Pièces. Les options prises en charge dépendent du shader source capturé et des dépendances des matériaux. Apply prépare la modification ; Restore et Undo/Redo rétablissent les réglages antérieurs. Terminez, validez, puis utilisez Construire un module pour inclure les fichiers complémentaires des matériaux.

Les parties partageant une enveloppe de matériau nécessitent des réglages identiques. Restaurez les substitutions incompatibles avant de choisir une autre expérience. Les aperçus approximant les shaders du jeu, la réfraction, l’éclairage et l’animation peuvent différer en jeu.

<a id="mesh_editor-5"></a>

## Paramètres des sommets

Ouvrez Données du maillage > Paramètres des sommets et sélectionnez des sommets, arêtes, faces ou parties. Inspectez Position, Coordonnées UV, Normales et Poids de skinning, saisissez des modifications prises en charge, puis choisissez Appliquer pour valider le lot en une seule étape d’annulation. Abandonner efface les saisies en attente.

L’édition dépend du format, du LOD, de l’association source et de la prise en charge de la sortie. Les canaux non pris en charge restent en lecture seule ; un lot refusé ne modifie aucun sommet. UV1 et les couleurs de sommets ne sont pas modifiables. L’édition des poids nécessite une structure PAC LOD0 Exacte prise en charge et une palette osseuse résolue ; l’outil distinct Rig & Weights reste masqué.

<a id="mesh_editor-6"></a>

## Profils de tissu créés

Ouvrez Données du maillage > Tissu > Profil de tissu créé et choisissez une variante capturée. Utiliser le profil dans l’aperçu charge les valeurs initiales prises en charge ; les curseurs d’aperçu ne modifient pas le mod.

Sous Modifier le profil pour le mod, choisissez le groupe d’affectation partagé et le profil source, puis les valeurs brutes à remplacer. Appliquer la modification du profil et Restaurer l’affectation du profil prennent en charge Annuler/Rétablir. Terminer et Construire un module incluent le profil cloné, le catalogue et l’affectation du fichier compagnon ; un export PAC seul ne peut pas contenir ces fichiers compagnons.

La variante active du jeu n’est pas déduite. Modifier un profil ne crée ni guides de tissu ni liaisons osseuses, et le mouvement d’aperçu ne prouve pas le comportement en jeu.

<a id="mesh_editor-7"></a>

## Outils de coiffure (expérimentaux)

Les outils de coiffure pour Kliff, Damiane et Oongka sont expérimentaux. Créer démarre sur un cuir chevelu de référence vide ; Modifier charge une coiffure existante. Les cheveux et les mouvements n'ont pas été testés en jeu et peuvent ne pas fonctionner correctement.

Draw propose Freehand, Straight, Arc et Circle. Utilisez Stroke smoothing, Bend, Follow scalp et Move reach pour contrôler la forme. Ctrl permet de dessiner temporairement à distance du cuir chevelu, tout en gardant les collisions actives.

<a id="mesh_editor-8"></a>

## Plate-forme et poids

Rig & Weights est temporairement masqué dans la barre d'outils. Son implémentation est conservée.

<a id="mesh_editor-9"></a>

## Morphologie et ajustement

Pour un objet existant, commencez par Modifier l'original. Chargez ou attribuez le corps pilote, chargez les vêtements, sélectionnez leurs parties et liez-les. Inspectez l'ajustement aux poignets, aux aisselles, aux ceintures et aux bordures fines. Réinitialiser abandonne l'aperçu ; Cuire le conserve. Refit modifie la géométrie, pas le squelette ni l'animation.

Fit to body prévisualise tous les vêtements liés en mode Surface à 100% d'intensité, avec au moins 0.1% d'écartement. Aucun curseur de morphologie n'est requis. Reset annule l'aperçu ; Bake le conserve.

Les ajustements importants et les modifications des curseurs de morphologie peuvent prendre jusqu'à 90 secondes. Vérifiez les poignets, les aisselles, les ceintures et les ornements fins avant Bake ; les plis complexes peuvent encore nécessiter un ajustement manuel. Annulez une mauvaise application ou rechargez les maillages d'origine avant de recommencer.

Pour ajuster et retirer des parties, une séquence fiable est : ajuster, inspecter, Cuire, Terminer l'édition du maillage, puis Start next edit pass. Excluez les parties indésirables lors de ce passage suivant et créez le mod. Une topologie non prise en charge le reste après réouverture. Le corps et les vêtements conservent chacun leur chemin d'archive original.

<a id="mesh_editor-10"></a>

## Terminer l'édition du maillage

> [!IMPORTANT]
> Finish accepte une révision validée dans CDMW. Cette action n'écrit pas de dossier de mod, n'installe pas de superposition et ne garantit pas l'enregistrement d'un brouillon récupérable. Construire un module peut réutiliser cette validation jusqu'à ce qu'une autre modification change la révision. Édition gratuite utilise sa propre exportation de paquet.

Resume current edit poursuit la session acceptée en conservant la source originale comme référence. Start next edit pass reconstruit les données de jeu acceptées comme nouvelle base. Add to Archive Browser prépare Edited results pour la session actuelle ; ces entrées ne persistent pas après le redémarrage de CDMW.

<a id="mesh_editor-11"></a>

## Brouillons

La récupération d'un brouillon nécessite un projet associé et des données sources correspondantes. Conservez ensemble le descripteur du projet, le manifeste de l'espace de travail et les générations enregistrées. Une source différente bloque la récupération. Récupérer une ancienne génération ne prouve pas que la dernière modification ou le paquet exporté a été récupéré.

<a id="mesh_editor-12"></a>

## Exporter le fichier de maillage

Pour modifier dans un autre logiciel, conservez le GLB, FBX ou OBJ exporté avec ses fichiers complémentaires CDMW. Un retour exact exige une identité stable des sommets et articulations ; les modificateurs de topologie peuvent l'invalider. Dans Blender, conservez les attributs _CDMW_VERTEX_ID pour GLB ou la couche UV CDMW_VERTEX_ID pour FBX, exportez les maillages et l'armature prévus et incluez toutes les influences des os. Suivez le guide d'échange éditable pour les réglages propres à chaque format.

<a id="mesh_editor-13"></a>

## Construire un module

Construire un module inclut les fichiers complémentaires générés nécessaires. L'export d'un maillage seul peut être indisponible si ces fichiers ne peuvent pas l'accompagner. Les dossiers et ZIP existants ne sont pas écrasés. Si le résultat est incertain, inspectez la sortie finale avant de réessayer vers une nouvelle destination.

Pour vérifier un export, rouvrez la sortie réellement terminée avec ses dépendances et comparez une modification connue. Ouvrir l'entrée d'archive originale ou reprendre l'éditeur actif ne relit pas les octets exportés. L'apparence de l'aperçu et la validation du paquet restent distinctes des essais en jeu.

- Exporter un fichier de maillage écrit un actif reconstruit distinct. Build Mod écrit un package de gestionnaire libre ou un package de groupe d'archives DMM.
- l'installation en tant que superposition nécessite un examen, une confirmation, un jeu fermé et une récupération vérifiée. La restauration de la dernière installation de superposition utilise le reçu enregistré.

Utilisez Textures pour modifier les textures ; Apparence des cheveux dispose aussi d’un transfert dédié à l’édition DDS. Utilisez Créer un nouvel objet pour une nouvelle identité d’équipement et Placement et animations pour placer l’équipement.

Mesh Editor suit la langue choisie pour l'interface. La disponibilité des outils dépend toujours du format source, du LOD sélectionné et de la méthode de sortie.

### Références

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/README.md)
- [SHADER_CONTROLS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/SHADER_CONTROLS.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-zh-Hant)
