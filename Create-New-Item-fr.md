# Créer un nouvel objet

[⌂ Accueil](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [☰ Index de la documentation](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-fr) · [🌐 Langue](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Index de la documentation</summary>

- [Modèle](#new_item_studio-1)
- [Identité](#new_item_studio-2)
- [Modèle et emplacement](#new_item_studio-3)
- [Stats & Tarifs](#new_item_studio-4)
- [Effets et avantages](#new_item_studio-5)
- [Répartition](#new_item_studio-6)
- [Sortie](#new_item_studio-7)
- [Dépannage](#new_item_studio-8)

</details>

<a id="new_item_studio"></a>

**Créer un nouvel objet** crée une identité d'équipement distincte à partir d'un modèle expédié.

1. **Modèle**: recherchez des noms internes, des clés d'objet, des types d'équipement ou tout nom de langage de jeu disponible. Le tableau affiche les noms anglais lorsqu'ils sont disponibles.
1. **Identité**: conserver les ID attribués ou choisir Manuel. Les noms anglais sont requis ; les entrées de langue d'élément manquantes reviennent à l'anglais.
1. **Modèle et emplacement**: conserver le modèle ou importer un glTF, un GLB, un OBJ, un DAE, un FBX ou un ZIP. FBX a besoin du convertisseur configuré. Vérifiez l'emplacement, les matériaux, les variantes, les colorants et l'icône.
1. **Stats & Tarifs**: comparez les valeurs brutes du jeu avec le modèle. Les modifications avancées des statistiques restent expérimentales.
1. **Effets et avantages**: choisissez les avantages du gameplay séparément des effets visuels. Quatre avantages est le plafond par défaut ; cinq à huit nécessitent le mode expérimental. Appliquez un placement d’effet par étapes avant la planification.
1. **Répartition**: vérifiez les boutiques, les recettes de fabrication, les sources de récompenses prises en charge et les groupes d’objets. Les modes de distribution enregistrés sont inclus dans le plan final.
1. **Sortie**: Construire le plan est en lecture seule. Exportez un paquet de mod ou vérifiez et confirmez une installation en surcouche. Créer un nouvel objet n'installe rien dans les archives d'origine.

Les points d'attache valides du modèle sont conservés. Le transfert des poids d'armure nécessite un modèle compatible ou un corps donneur vérifié ; désactivez la physique du modèle et examinez les avertissements de Construire le plan. Chaque section de maillage est limitée à 65,535 sommets. Les teintures des modèles importés sont désactivées par défaut.

Surcouches installées supprime une installation CDMW sélectionnée tout en conservant les autres. Les conflits de fichiers partagés et les dépendances de recettes peuvent bloquer la suppression.

Fusionner les mods écrit un paquet DMM distinct à partir de dossiers de mods compatibles. Les conflits bloquent l'exportation. Utilisez le paquet fusionné à la place de ses paquets sources.

Vérifier les mods après une mise à jour du jeu compare les originaux enregistrés au jeu actuel. Examinez les conflits avant d'écrire un paquet DMM mis à jour distinct ; les mods sources et les fichiers du jeu restent inchangés.

Les effets sont des aperçus approximatifs et n’ajoutent pas de dégâts élémentaires. La création du mod ou le démarrage du jeu réussis ne confirment ni la possibilité d’équiper l’objet, ni son apparence, ses caractéristiques ou son comportement dans une partie sauvegardée.

<a id="new_item_studio-1"></a>

## Modèle

Commencez par un modèle de la même famille d'équipement. Gardez son modèle original pour un premier essai, attribuez un nom, choisissez une boutique prise en charge, puis créez un paquet distinct. Vous vérifiez ainsi l'identité et la distribution avant d'ajouter géométrie importée, matériaux ou effets.

<a id="new_item_studio-2"></a>

## Identité

Le nom et la description visibles définissent ce que voit le joueur. Les identifiants techniques automatiques évitent les collisions connues ; Manuel est une option avancée. Renommer le dossier du mod change les métadonnées du paquet, pas l'identité de l'objet. Mettre à jour un paquet indépendant existant exige de conserver explicitement l'identité du paquet choisi.

<a id="new_item_studio-3"></a>

## Modèle et emplacement

Importez le modèle avec les textures qu'il référence. FBX utilise l'exécutable Blender configuré. Inspectez chaque partie et variante ; les armures nécessitent des poids de déformation compatibles et un modèle ou corps donneur pris en charge. Une section ne peut pas dépasser 65 535 sommets. Un aperçu fonctionnel ne suffit pas à établir la compatibilité d'exportation.

Déplacer, Rotation et Échelle sélectionnent les poignées de l'aperçu. Les champs numériques permettent des valeurs exactes ; Échelle uniforme garde les proportions lors d'un changement d'axe. Vérifiez le personnage de référence, la taille et l'attache sous plusieurs angles. Choisissez Appliquer le placement avant Construire le plan, puis à nouveau après toute modification du modèle importé ou de son placement.

L'apparence appartient à la variante de modèle sélectionnée. Vérifiez séparément ses matériaux, textures, lueur, transparence et icône. Les teintures des modèles importés sont désactivées au départ. La transparence progressive et les découpes peintes ont des exigences de shader différentes ; les surfaces transparentes superposées et la transmission non prise en charge peuvent différer dans le jeu. Consultez les avertissements de matériaux du plan.

<a id="new_item_studio-4"></a>

## Stats & Tarifs

Comparez les valeurs brutes à celles du modèle avant de les modifier. Le prix et les données d'amélioration sont distincts de l'apparence. Les statistiques avancées, niveaux supplémentaires et bonus sont expérimentaux ; un nombre accepté par l'éditeur ne prouve pas que le jeu l'interprète comme prévu.

Rang, Niveau requis et Durabilité max. héritent du modèle jusqu’à leur modification. Réinitialiser rétablit l’héritage. Il s’agit de valeurs brutes du jeu ; les structures inconnues sont désactivées et les effets en jeu restent non vérifiés. Les modifications explicites utilisent .cditem v2 et nécessitent un lecteur compatible avec item.properties ; les recettes sans ces modifications restent compatibles avec v1.

<a id="new_item_studio-5"></a>

## Effets et avantages

Parcourez les effets, filtrez par catégorie ou comportement temporel et inspectez l'effet sélectionné dans l'aperçu positionné. Vérifiez les calques, émetteurs et points d'attache, puis appliquez les changements en attente avant la planification. Les effets visuels et les avantages de jeu sont distincts. Gardez la limite de quatre avantages par défaut sauf pour tester délibérément la limite supérieure expérimentale.

<a id="new_item_studio-6"></a>

## Répartition

Choisissez comment le joueur obtient l'objet : boutique, recette, récompense ou groupe d'objets pris en charge. Vérifiez quantités, prix, ingrédients et dépendances. Les modifications de recettes et de récompenses restent expérimentales. Un enregistrement d'objet valide sans méthode de distribution fonctionnelle peut ne jamais devenir accessible en jeu normal.

<a id="new_item_studio-7"></a>

## Sortie

Choisissez le gestionnaire, la destination et l'éventuel mod existant servant de base avant Construire le plan. Lisez les ajouts prévus, dépendances, avertissements et erreurs bloquantes. Modifier ces données invalide le plan. Construire le plan est en lecture seule ; exporter un dossier, écrire un paquet et installer une superposition sont des actions distinctes.

> [!WARNING]
> Dossier du mod prend en charge CDUMM, JMM et, selon la version, DMM, avec un ZIP facultatif. DMM a été réactivé pour des essais avec un gestionnaire mis à jour ; la conservation des nouveaux objets et textures doit encore être vérifiée en jeu. Les anciennes versions désactivent cette méthode. Vérifiez les versions installées et leurs notes avant de la choisir.

Ajouter à un mod existant étend volontairement un paquet sélectionné. Inclure les objets montés dans un nouveau mod copie les objets compatibles des superpositions installées dans un paquet distinct. Vérifiez tous les objets et archives inclus, puis suivez les instructions générées de remplacement et de restauration au lieu d'activer simultanément les paquets sources et le paquet combiné.

Independent item package écrit un paquet de création portable .cditem, pas une archive du jeu. Ajoutez-le dans Gestion des mods, vérifiez Appliquer les modifications et utilisez la méthode de lancement expérimentale documentée. L'installation physique est une action avancée distincte. Les conflits de propriété non résolus, dépendances manquantes et modules non pris en charge restent bloqués.

<a id="new_item_studio-8"></a>

## Dépannage

Si Construire le plan signale des changements non appliqués, revenez à l'étape du modèle ou de l'effet et appliquez-les. Pour des textures manquantes, inspectez les dépendances d'importation. Pour une sortie indisponible, consultez les exigences du gestionnaire choisi. Distinguez modèle original, fichiers de travail, paquet exporté et reçu d'installation afin que la récupération ne dépende pas de l'aperçu.

### Références

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-zh-Hant)
