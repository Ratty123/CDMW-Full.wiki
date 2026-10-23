# Profil et paramètres

[⌂ Accueil](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [☰ Index de la documentation](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-fr) · [🌐 Langue](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Index de la documentation</summary>

- [Profil et paramètres](#profile_settings)
- [Fenêtre et disposition](#window_layout)

</details>

<a id="profile_settings"></a>

## Profil et paramètres

**Profil > Exporter le profil** écrit à la fois la configuration du flux de travail et un instantané complet des paramètres. Les profils actuels incluent les chemins, les règles/profils de flux de travail, les métadonnées du package de module, les contrôles actuels du navigateur d'archives, l'apparence, la langue, la restauration au démarrage, les performances, les préférences de cache/indexation des archives, les contrôles graphiques d'aperçu 3D, les options de remplacement de texture, les préférences de pinceau/outil de l'éditeur de texture, les invites de sécurité et la géométrie de la fenêtre enregistrée.

- Un profil d'application est un instantané à l'échelle de l'application, et non un profil distinct par onglet. Il inclut les préférences par outil et la disposition des fenêtres détachées à l'intérieur de ce fichier de profil.
- **Importer un profil** restaure d'abord la configuration du flux de travail, puis recharge les paramètres de l'application enregistrés. dans les contrôles en direct des paramètres, du remplacement de texture et de l'éditeur de texture.
- L'importation rejette un fichier qui ne contient ni champs de configuration ni instantané des paramètres, plutôt que de l'accepter et de réinitialiser discrètement votre configuration aux valeurs par défaut. Un profil dont l'instantané des paramètres est vide laisse les paramètres stockés seuls au lieu de les effacer.
- Les profils n'enregistrent pas les archives ouvertes, les documents actifs ou les sessions de projet par onglet.
- **Exporter les diagnostics** inclut la même charge utile de profil plus les journaux, les résumés de cache, l'analyse de chaîne, le contexte de crash lorsque disponible, un résumé du problème prêt à coller, un fichier README, une licence et des avis de tiers. Les rapports restent locaux jusqu'à ce que vous les exportiez et les partagiez.

Les paramètres comportent cinq pages dans la liste de gauche : **Configuration**, **Général**, **Chemins**, **Performances**, et **Apparence**.

- **Paramètres / Configuration** regroupe l’initialisation de l’espace de travail, la détection des outils externes et l’état des assistants de création de ressources.
- **Paramètres / Général** regroupe le chargement automatique des archives, la préférence de cache, la restauration du dernier onglet, les confirmations de nettoyage, le contexte de diagnostic, la journalisation détaillée du Navigateur d’archives et l’importation ou l’exportation directe des profils. Les filtres d’archives sont neutres au démarrage.
- **Paramètres / Chemins** regroupe les dossiers racines des flux de travail, les emplacements d’archives, les dossiers racines du jeu ou des packages et les dossiers d’extraction.
- **Paramètres / Performances** contrôle les préréglages de charge de travail, le traitement par lots de listes d'archives/l'utilisation de l'aide native, l'indexation facultative des fichiers associés au DDS, les caches d'aperçu et la mise en cache du package d'aperçu.
- **Paramètres / Apparence** contrôle la disposition, le thème partagé, la mémorisation de la taille des panneaux, les 14 langues intégrées de l’application ainsi que les fichiers de langue personnalisés importés, les polices, la densité, les couleurs du journal et de l’aperçu, et les réglages graphiques 3D par défaut. **Paramètres d’aperçu...** ouvre la fenêtre complète existante des paramètres d’aperçu et réutilise les mêmes commandes actives et valeurs enregistrées.

L'exportation de langue écrit un fichier JSON avec des clés anglaises et des valeurs traduites. Conservez les clés inchangées, modifiez uniquement les valeurs, puis importez le fichier depuis Paramètres/Apparence.

<a id="window_layout"></a>

## Fenêtre et disposition

Choisissez Compact ou Classique dans Paramètres > Apparence > Disposition, puis redémarrez.

Compact est le choix par défaut ; votre disposition enregistrée est conservée.

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-zh-Hant)
