# Gestion des mods

[⌂ Accueil](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [☰ Index de la documentation](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-fr) · [🌐 Langue](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Index de la documentation</summary>

- [Gestion des mods](#mod_management)
- [Retrofit/Repackage](#mod_package_retrofit)
- [Emballage et sortie du module](#mod_packaging)

</details>

<a id="mod_management"></a>

## Gestion des mods

Ouvert **Utilitaires > Gestion des modules** sans créer d'élément ni lire au préalable les archives Créer un nouvel élément.

- **Aperçu** affiche l’état des installations, les dossiers d’archives manquants et les raccourcis. **Mods installés** répertorie les installations CDMW avec un aperçu des modèles. **Objets indépendants** installe les paquets expérimentaux .cditem.
- **Reconditionner** convertit les dossiers ou ZIP de mods pour un gestionnaire pris en charge et affiche les résultats sur la même page.
- **Fusionner des mods** combine les dossiers mod compatibles dans un package séparé. **Vérifier les mods après une mise à jour du jeu** compare les données sources enregistrées avec le jeu en cours.
- **Récupération** permet de reconstruire, réappliquer ou repartir de zéro, et d’examiner les modifications des archives d’origine avant leur transfert vers un overlay.
- La suppression et la récupération nécessitent un examen et une confirmation, puis préservent le flux de travail de sauvegarde et de restauration existant. La prévisualisation n'écrit pas dans les archives du jeu.

<a id="mod_package_retrofit"></a>

## Retrofit/Repackage

Ouvert **Utilitaires > Gestion des mods > Reconditionner** pour examiner et convertir des dossiers ou ZIP de mods existants pour un gestionnaire pris en charge.

- Ouvrir le mod existant, examiner les fichiers et métadonnées détectés, puis choisir la disposition cible souhaitée.
- Écrivez le résultat reconditionné dans un fichier de sortie séparé au lieu de modifier les archives du jeu.
- Utilisez les métadonnées du gestionnaire et le rapport de dossier générés pour examiner le résultat avant l'installation.

<a id="mod_packaging"></a>

## Emballage et sortie du module

L'application conserve la sortie normale du flux de travail et l'emballage prêt à être modifié afin que vous puissiez examiner les résultats avant de les placer dans un gestionnaire de mods.

- **Racine de sortie** est le dossier de résultats DDS normal pour Texture Workflow.
- **Exportation prête à être modifiée** écrit une arborescence lâche préfixée par un package avec `manifest.json` et les métadonnées facultatives du gestionnaire lorsque ce mode d'exportation est activé.
- **Gestionnaires de modules cibles**: choisissez un profil pris en charge par l'outil qui produit le paquet. Les paquets de maillages, de textures et de nouveaux objets ont des structures et des limites de compatibilité différentes. Conservez la structure des dossiers et les descripteurs générés ; ne transposez pas les règles de métadonnées d'un autre flux de travail.
- **Remplaceur de texture** est généralement le chemin le plus propre pour une sortie de texture unique prête à être modifiée, car elle démarre à partir du fichier modifié et correspond à celle-ci. original.
- **Navigateur d'archives** les workflows de correctifs sont des opérations explicites et confirmées avec prise en charge de sauvegarde/restauration lorsqu'elles sont implémentées. Ils ne font pas partie de la navigation ordinaire.

Pratique recommandée : créez dans un dossier de révision, inspectez dans Compare ou dans une visionneuse externe, puis copiez ou pointez votre gestionnaire de mods vers le dossier final prêt à être modifié.

### Références

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md#output-review-and-mod-management)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-zh-Hant)
