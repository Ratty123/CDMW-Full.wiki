# Dépannage et limites

[⌂ Accueil](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [☰ Index de la documentation](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-fr) · [🌐 Langue](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<a id="troubleshooting"></a>

- **Aide DDS native manquante**: l'aperçu DDS et l'arrêt de la reconstruction avec un explicite erreur du backend natif. Vérifiez que `cd-texture-dx.exe` a été intégré à côté de l'application.
- **Modèles NCNN manquants**: NCNN direct nécessite un exécutable valide et une correspondance `.param` / `.bin` modèles.
- **Aucune sortie PNG correspondante**: si le backend sélectionné ne produit aucune sortie PNG utilisable, la reconstruction DDS n'a rien à convertir.
- **Chemins de chaîne incorrects**: les chemins de chaîne codés en dur peuvent obliger la chaîne à lire ou à écrire dans le mauvais répertoire.
- **Dérive de luminosité ou de détail**: comparez soigneusement les sorties, testez un autre modèle ou modifiez la post-correction directe-NCNN.
- **Limites d'aperçu d'archive**: les mises en page DDS inhabituelles et les analyses d'archives très volumineuses restent des cas de meilleure qualité.
- **Textures techniques**: la gestion de la préservation en premier est toujours la valeur par défaut la plus sûre pour les normales, les masques, les canaux compressés, les vecteurs et autres cartes sensibles à la précision.

## Report a Problem

Report a Problem se trouve sous Soutenez-moi dans la barre latérale et également dans Aide. Indiquez la version installée, l'action exacte, les étapes de reproduction, le résultat attendu et réel ainsi que la configuration pertinente du jeu ou du gestionnaire. Préparez et vérifiez le brouillon de diagnostic et les captures avant l'envoi. Les rapports vont dans une boîte privée distincte ; gardez leurs liens de preuves privés.

### Références

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#privacy-and-support)
- [SECURITY.md](https://github.com/Ratty123/CDMW-Full/blob/main/SECURITY.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-zh-Hant)
