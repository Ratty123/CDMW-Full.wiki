# FAQ

[⌂ Accueil](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [☰ Index de la documentation](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-fr) · [🌐 Langue](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<a id="faq"></a>

**Dois-je installer un convertisseur DDS ?** Non. Offres groupées CDMW **cd-texture-dx.exe** et l'utilise pour tous les flux de travail de prévisualisation et de reconstruction DDS.

**Dois-je mettre à l'échelle chaque texture ?** Non. Commencez par des couleurs visibles, une interface utilisateur ou des textures émissives. Les normales, les masques compressés, les vecteurs, les cartes de hauteur et les cartes de déplacement doivent généralement rester préservés en premier, sauf si vous connaissez la famille.

**Quand dois-je utiliser Texture Replacer ?** Utilisez-le pour des remplacements PNG/DDS modifiés ponctuels. Utilisez Texture Workflow pour la reconstruction par lots ou la mise à niveau par lots d'une arborescence DDS lâche.

**Quel est le premier backend le plus sûr ?** Utilisez **Désactivé** d'abord pour prouver les chemins et le comportement de reconstruction DDS. Ensuite, testez directement **Real-ESRGAN NCNN** ou une extraction connue **chaiNNer** chaîne sur un petit sous-ensemble.

**Pourquoi la luminosité ou les détails de sortie ont-ils changé ?** Amélioration des modèles et des modes de correction peuvent modifier la luminance, le contraste, l'alpha ou les détails. Comparez avec l'original, testez un modèle différent, réduisez les paramètres agressifs ou essayez la correction Source Match pour les textures visibles.

**Le correctif de l'application peut-il être archivé directement ?** Uniquement pour les workflows pris en charge. La navigation, l'aperçu et l'extraction ordinaires sont en lecture seule ; Les actions de correctif nécessitent une confirmation explicite et utilisent la prise en charge de la sauvegarde/restauration lorsqu'elles sont mises en œuvre.

**Où sont stockés les paramètres ?** Le fichier de configuration et le cache sont stockés à côté de l'exécutable ou de l'extraction de la source locale. Voir [Paramètres, fichiers et dépendances](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-fr#profile_settings).

**Pourquoi la recherche ne trouve-t-elle pas mon sujet ?** Essayez les noms de fonctionnalités, les noms d'onglets, les types de fichiers, les étiquettes de champs ou les symptômes tels que `DDS natif`, `Luminosité`, `Normal`, `archiver`, `profil`, ou `prêt pour le mod`.

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/FAQ) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-zh-Hant)
