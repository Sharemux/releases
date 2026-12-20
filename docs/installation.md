# Installer Sharemux

Sharemux s’installe sur un NAS ou un serveur x86-64 avec Docker Compose et FUSE.

## Installation

1. Téléchargez le fichier [compose.yaml](https://github.com/Sharemux/releases/releases/download/v0.2.54/compose.yaml).
2. Créez un dossier vide pour la bibliothèque Sharemux, distinct de celui de vos médias.
3. Dans le gestionnaire Docker de votre NAS, créez un projet, importez le fichier et renseignez l’adresse locale du NAS, les dossiers des médias et de la bibliothèque, ainsi que le compte utilisé. [Aide pour les paramètres](#paramètres-dinstallation).
4. Démarrez le projet. Docker télécharge l’image. Ouvrez le lien affiché dans les journaux du service `assistant`, suivez les étapes et attendez la validation de votre inscription.

Une fois connecté, lancez le test de débit depuis le dashboard pour permettre aux autres participants de lire vos médias. Le test de stockage peut être lancé lorsqu’ils sont présents.

## Mise à jour

Quand le dashboard signale une nouvelle version, terminez les lectures en cours, puis ouvrez le projet Sharemux dans votre gestionnaire Docker et lancez sa mise à jour. Conservez le projet et ses données. Vérifiez la version affichée après le redémarrage.

Si votre installation date d’avant la version 0.2.54, téléchargez une dernière fois le nouveau Compose depuis la release. Appliquez-le au projet existant en reprenant ses réglages et en conservant ses volumes.

## Ajouter Sharemux à votre bibliothèque multimédia

Dans votre serveur ou lecteur multimédia, ajoutez les dossiers Films, Séries et Animés indiqués sur le dashboard Sharemux.

Si votre application multimédia fonctionne dans Docker, rendez le dossier de la bibliothèque Sharemux accessible en lecture seule dans son conteneur. Utilisez ensuite les chemins correspondants.

## Paramètres d’installation

<details>
<summary>Aide pour renseigner les paramètres Docker</summary>

| Paramètre | Valeur |
| --- | --- |
| `SHAREMUX_NAS_ADDRESS` | Adresse IPv4 locale du NAS |
| `SHAREMUX_MEDIA_DIR` | Dossier de vos médias |
| `SHAREMUX_LIBRARY_DIR` | Dossier créé pour la bibliothèque Sharemux |
| `SMX_UID` et `SMX_GID` | Identifiants numériques du compte utilisé |

Le compte utilisé doit pouvoir lire les médias et posséder le dossier de bibliothèque. Pour connaître ses identifiants, exécutez `id -u` et `id -g` dans son terminal. Les deux dossiers doivent exister et être séparés, sans que l’un contienne l’autre. Sur un serveur sans gestionnaire graphique, lancez `docker compose up -d` depuis le dossier du projet après avoir renseigné les paramètres.

</details>

## Assistance

<details>
<summary>Aide technique et anciennes installations</summary>

- [Aide technique, montage Docker et récupération du lien d’inscription](https://github.com/Sharemux/releases/blob/v0.2.53/docs/installation.md#réglages-du-projet-nas)
- [Installation classique 0.2.47](https://github.com/Sharemux/releases/blob/v0.2.53/docs/installation.md#installation-classique-windows-et-linux)
- [Vérification des fichiers](https://github.com/Sharemux/releases/raw/main/verification/nas-standard/0.2.54/verification-kit.zip)

</details>
