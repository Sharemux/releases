# Installer Sharemux

Sharemux s’installe sur un NAS ou un serveur x86-64 avec Docker Compose et FUSE.

## Installation

1. Téléchargez le fichier [compose.yaml](https://github.com/Sharemux/releases/releases/download/v0.2.53/compose.yaml).
2. Créez un dossier vide pour la bibliothèque Sharemux, distinct de celui de vos médias.
3. Dans le gestionnaire Docker de votre NAS, créez un projet, importez le fichier et renseignez l’adresse locale du NAS, les dossiers des médias et de la bibliothèque, ainsi que le compte utilisé. [Aide pour les paramètres](#paramètres-dinstallation).
4. Démarrez le projet. Docker télécharge l’image. Ouvrez le lien affiché dans les journaux du service `assistant`, suivez les étapes et attendez la validation de votre inscription.

Une fois connecté, lancez le test de débit depuis le dashboard pour permettre aux autres participants de lire vos médias. Le test de stockage peut être lancé lorsqu’ils sont présents.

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
- [Mettre à jour une installation existante](https://github.com/Sharemux/releases/blob/v0.2.53/docs/installation.md#mise-à-jour-nas--détails)
- [Transition depuis les anciennes versions NAS](https://github.com/Sharemux/releases/blob/v0.2.51-docker-r2/docs/installation-nas-0.2.51-technical.md#transition-dune-installation-0250-avec-gestionnaire)
- [Installation classique 0.2.47](https://github.com/Sharemux/releases/blob/v0.2.53/docs/installation.md#installation-classique-windows-et-linux)
- [Vérification des fichiers](https://github.com/Sharemux/releases/blob/v0.2.53/docs/installation.md#vérification-des-fichiers)

</details>
