# Installer ShareMux sur un NAS ou un serveur Linux

ShareMux fonctionne avec Docker Compose sur NAS et Linux x86-64. Le montage de bibliothèque requiert FUSE.

## Nouvelle installation

1. Téléchargez [compose.yaml](https://github.com/Sharemux/releases/download/v0.2.51-docker-r2/compose.yaml).
2. Créez ou identifiez le dossier de vos médias et créez un dossier dédié à la bibliothèque ShareMux. Utilisez deux chemins distincts non système, sans lien symbolique. Le dossier de bibliothèque doit appartenir au compte configuré, être réservé à ce montage et accessible en écriture à son propriétaire uniquement (droits 0755 ou 0700). Évitez les montages inscriptibles imbriqués sous les dossiers médias, qui seront montés en lecture seule.
3. Dans le gestionnaire Docker du NAS, créez un projet Compose et importez le fichier. Renseignez l'adresse IPv4 locale du NAS (`SHAREMUX_NAS_ADDRESS`), les chemins des médias (`SHAREMUX_MEDIA_DIR`) et de la bibliothèque (`SHAREMUX_LIBRARY_DIR`), ainsi que les identifiants du compte propriétaire (`SMX_UID`, `SMX_GID`).
4. Démarrez le projet. Ouvrez le lien d'inscription affiché dans les logs du service `assistant`. Par défaut, l'assistant utilise le port 19371 et le dashboard le port 19372.

Sous Linux, vous pouvez aussi démarrer le projet avec `docker compose up -d` depuis le dossier du projet. Le fichier Compose référence une image par son empreinte exacte.

## Mises à jour

Lorsque la ligne « Mise à jour » du dashboard indique une nouvelle version, terminez les lectures en cours et sauvegardez le projet et ses données. Téléchargez le Compose de la nouvelle version et appliquez-le au projet existant depuis le gestionnaire Docker, avec le même nom, les mêmes réglages et les mêmes volumes. Vérifiez ensuite la version, le montage de la bibliothèque et la lecture.

Si votre gestionnaire Docker prend correctement en charge la mise à jour d'un projet avec une balise mobile, le canal `nas-v2` offre aussi ce parcours. Consultez le [guide technique](installation-nas-0.2.51-technical.md#mise-à-jour-courante) pour le configurer et comprendre le contrôle de l'empreinte.

## Installation ShareMux existante

Le passage depuis la 0.2.50 nécessite de retirer son ancien gestionnaire de mises à jour et de préserver les volumes existants. Suivez la [procédure de transition](installation-nas-0.2.51-technical.md#transition-dune-installation-0250-avec-gestionnaire) avant d'appliquer le nouveau Compose. Le guide couvre aussi les versions 0.2.48 et 0.2.49, la sauvegarde et le retour arrière.

Le parcours a été testé sur Debian x86-64. Les interfaces UGreen et Synology restent à qualifier sur le matériel.

Pour une vérification cryptographique indépendante du Compose, consultez le [guide de vérification des fichiers](verification-nas-0.2.51.md). Il contient le kit signé et les commandes de contrôle.
