# Installer Sharemux 0.2.48 sur un NAS

Téléchargez [compose.yaml](https://github.com/Sharemux/releases/releases/download/v0.2.48/compose.yaml) dans un dossier dédié. Donnez au nouveau projet un nom distinct si un essai précédent a laissé un projet Sharemux inachevé.

Prévoyez un NAS ou un serveur Linux x86-64 avec Docker Compose, FUSE et un dossier de bibliothèque dédié. Le parcours a été testé sur Debian. L’import dans le gestionnaire Docker d’UGOS reste à tester sur le matériel.

## Réglages du projet

Indiquez ces valeurs dans les variables d’environnement du projet. En ligne de commande, créez un fichier `.env` à côté de `compose.yaml`.

| Variable | Valeur |
| --- | --- |
| `COMPOSE_PROJECT_NAME` | Nom du projet. Sur UGOS, utilisez aussi ce nom dans **Docker → Project → Create**. |
| `SHAREMUX_NAS_ADDRESS` | Adresse IPv4 locale du NAS. |
| `SHAREMUX_MEDIA_DIR` | Dossier du NAS qui contient les dossiers médias à partager. |
| `SHAREMUX_LIBRARY_DIR` | Dossier de destination dédié, distinct de vos dossiers médias. |
| `SMX_UID` et `SMX_GID` | Identifiants du compte NAS ordinaire qui possède le dossier média à partager. |

Pour retrouver le propriétaire et son groupe principal sur Linux, remplacez le chemin par celui du dossier que vous voulez partager.

```bash
proprietaire=$(stat -c '%U' -- "/chemin/vers/Films")
id -u "$proprietaire"
id -g "$proprietaire"
```

## Démarrer le projet et ouvrir l’assistant

Sur UGOS, importez le fichier dans **Docker → Project → Create**, démarrez le projet et ouvrez les journaux du service `assistant`. Sur Linux, ouvrez un terminal dans le dossier du YAML.

```bash
sudo docker compose up -d
sudo docker compose logs --tail 30 assistant
```

Ouvrez le lien affiché par l’assistant dans un navigateur sur le réseau local. Choisissez votre pseudo et les dossiers à partager, puis confirmez les réglages. Le tableau de bord s’ouvre et indique que l’inscription attend l’approbation. Vous pouvez fermer le navigateur et revenir ensuite à la même adresse.

## Si un dossier appartient à un autre compte

Vous pouvez choisir un dossier appartenant au compte configuré et poursuivre dans le même assistant. Si vous souhaitez partager le dossier refusé, utilisez le compte propriétaire indiqué pour régler `SMX_UID` et `SMX_GID`. Les dossiers de médias sélectionnés doivent appartenir à ce compte et être lisibles par lui. Si le dossier appartient à root ou est inscriptible par un groupe partagé, demandez à l’administrateur de régler les droits du dossier, ou choisissez un autre dossier.

Si vous êtes encore dans l’assistant initial, arrêtez le projet en cours. Sur Linux, depuis le dossier du YAML, utilisez cette commande.

```bash
sudo docker compose down
```

Indiquez les identifiants du bon compte, utilisez un nouveau nom de projet et un dossier de destination vide, puis reprenez à **Démarrer le projet et ouvrir l’assistant**. Vos dossiers médias sont montés en lecture seule.

## Bibliothèque dans Jellyfin ou Plex

Montez le dossier parent déclaré dans `SHAREMUX_LIBRARY_DIR` dans votre conteneur média, en lecture seule avec la propagation `rslave` sous Linux. Une fois Sharemux connecté, ajoutez les dossiers Films, Séries et Animés du montage aux bibliothèques correspondantes. Vérifiez le retour du montage avant de lancer le premier scan après un redémarrage.

## Mettre à jour ou revenir à la version précédente

Si Sharemux tourne déjà dans un projet Compose unique, attendez la fin des lectures et sauvegardez son fichier Compose et ses réglages. Remplacez le YAML dans ce même projet avec la même configuration et les mêmes volumes.

```sh
sudo docker compose pull
sudo docker compose up -d
```

Vérifiez que le tableau de bord retrouve la même inscription, puis ouvrez un média distant. Pour revenir au paquet précédent, réappliquez le YAML sauvegardé en conservant les volumes. Si une réservation était déjà bloquée sur une ancienne version, un redémarrage complet du NAS peut être nécessaire.

Pour une ancienne installation basée sur un lanceur ou un projet inachevé, utilisez un nouveau nom de projet et une destination de bibliothèque vide. Laissez l’ancien dossier de données en place.
