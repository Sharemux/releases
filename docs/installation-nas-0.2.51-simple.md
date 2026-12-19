# Installer ShareMux sur votre NAS

## Installation

1. Téléchargez [compose.yaml](https://github.com/Sharemux/releases/download/v0.2.51-docker-r2/compose.yaml).
2. Dans le gestionnaire de fichiers de votre NAS, créez un dossier vide « Bibliothèque ShareMux ». Vos films et séries restent dans leur dossier habituel.
3. Ouvrez le gestionnaire Docker de votre NAS. Créez un projet et importez le fichier Compose. Indiquez l'adresse de votre NAS, le dossier de vos médias, le dossier de la bibliothèque et le compte qui possède le dossier de bibliothèque. [Aide pour renseigner ces réglages](installation-nas-0.2.51-technical.md#réglages-du-projet).
4. Démarrez le projet. Dans les journaux (Logs) du service assistant, ouvrez le lien d'inscription et suivez les étapes affichées à l'écran.

Une fois votre inscription approuvée, vous pouvez accéder au tableau de bord et utiliser votre bibliothèque.

## Mises à jour

Le tableau de bord vous informe lorsqu'une nouvelle version est disponible. Terminez vos lectures, sauvegardez vos données, puis téléchargez le nouveau Compose et appliquez-le au projet existant dans le gestionnaire Docker. Conservez son nom, ses réglages et ses données. [Aide pour les mises à jour](installation-nas-0.2.51-technical.md#mise-à-jour-courante).

Si ShareMux est déjà installé en version 0.2.48, 0.2.49 ou 0.2.50, suivez la [procédure de transition](installation-nas-0.2.51-technical.md#transition-dune-installation-0250-avec-gestionnaire) pour conserver vos données.

ShareMux est prévu pour les NAS et serveurs Linux x86-64 compatibles. Le parcours est testé sur Debian. La validation sur les NAS UGreen et Synology reste à réaliser.

[Guide technique et installation sous Linux](installation-nas-0.2.51-technical.md) · [Vérification des fichiers](verification-nas-0.2.51.md)
