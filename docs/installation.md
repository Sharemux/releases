# Installer Sharemux

[Téléchargez le fichier `compose.yaml` de la version recommandée](../README.md#installer-sharemux) ou choisissez une version précise dans les [releases](https://github.com/Sharemux/releases/releases). Placez le fichier dans un dossier dédié et ouvrez un terminal dans ce dossier. Chaque release indique ses changements et les éventuelles consignes de mise à jour.

## Windows avec Docker Desktop

Utilisez Windows x64, Docker Desktop en mode **Linux containers** et le moteur **Use WSL 2 based engine** dans **Settings → General**. Installez une distribution WSL 2, comme Ubuntu ou Debian. Ouvrez-la une première fois pour créer votre compte Linux, puis activez son accès dans **Settings → Resources → WSL Integration**. [Configuration de Docker Desktop avec WSL 2](https://docs.docker.com/desktop/features/wsl/)

Dans PowerShell, exécutez les commandes suivantes dans l’ordre.

```powershell
docker compose create installation
docker compose cp installation:/opt/sharemux/installation .
powershell.exe -NoProfile -ExecutionPolicy RemoteSigned -File .\installation\installer.ps1
```

Si WinFsp est absent, le lanceur l’installe pour monter la bibliothèque sous Windows. Validez la demande d’autorisation de Windows. Si le lanceur indique qu’un redémarrage est nécessaire, redémarrez Windows puis relancez la dernière commande.

## Linux avec accès à Docker

Sur Linux x86-64, installez Docker Compose et FUSE 3. Votre compte habituel doit pouvoir utiliser le moteur Docker local via son socket système. Si Docker est administré par un autre compte ou demande `sudo`, suivez le parcours NAS ci-dessous.

```sh
docker compose create installation
docker compose cp installation:/opt/sharemux/installation .
sh installation/installer.sh
```

## NAS ou Linux avec Docker géré par un administrateur

Ce parcours utilise Docker Compose, FUSE 3 et un hôte x86-64. Il a été testé sur Debian. L’essai de bout en bout sur UGOS reste à faire.

1. L’administrateur extrait le paquet depuis un dossier accessible au compte Sharemux. Les commandes ci-dessous correspondent à un NAS où Docker requiert `sudo`. Sur UGOS, l’application Docker s’installe depuis **App Center**. [Mode d’emploi Docker d’UGREEN](https://ai.ugreen.com/blogs/knowledge/docker-docker-compose-ugreen-nas)

   ```sh
   sudo docker compose create installation
   sudo docker compose cp installation:/opt/sharemux/installation .
   ```

2. L’administrateur prépare FUSE et active `user_allow_other` dans `/etc/fuse.conf`. Le compte Sharemux doit pouvoir ouvrir `/dev/fuse`, traverser le chemin jusqu’au paquet extrait, écrire dans le dossier parent choisi pour la bibliothèque et lire ses dossiers partagés. Le service média doit pouvoir traverser le chemin du montage et lire les fichiers qui y sont présentés.
3. Depuis le même dossier, le compte ordinaire lance l’assistant.

   ```sh
   sh installation/installer.sh --nas --no-browser
   ```

   Si seul l’administrateur a accès au terminal du NAS, il peut lancer cette même commande sous le compte Sharemux avec `sudo -H -u compte-sharemux -- sh installation/installer.sh --nas --no-browser`.

4. Gardez le lanceur actif. Depuis un autre ordinateur, ouvrez un deuxième terminal et établissez un tunnel SSH avec un compte autorisé à se connecter au NAS. Le tunnel transmet les ports locaux de l’assistant et du tableau de bord. Remplacez `utilisateur@adresse-du-nas` et, si besoin, adaptez le port SSH `22`. Laissez ce terminal ouvert puis utilisez dans votre navigateur l’adresse affichée par le lanceur. [Accès SSH sur UGOS](https://ai.ugreen.com/blogs/how-to/connect-nas-ssh-root-access)

   ```sh
   ssh -p 22 -N -L 127.0.0.1:18765:127.0.0.1:18765 -L 127.0.0.1:18766:127.0.0.1:18766 utilisateur@adresse-du-nas
   ```

5. Dans l’assistant, choisissez la destination de la bibliothèque et vos éventuels partages. Le tableau de bord affiche le nom du projet et le chemin du fichier `compose-nas.yaml`. L’administrateur vérifie les images et les montages déclarés, puis importe le YAML en utilisant le nom proposé dans **Docker → Project → Create** sur UGOS. Sur Linux, il peut appliquer sa copie avec Docker Compose.

   ```sh
   sudo docker compose -f /chemin/compose-nas.yaml up -d
   ```

6. Sharemux poursuit l’inscription quand les conteneurs démarrent. Pour le fonctionnement quotidien, gardez l’assistant actif sous le même compte. Configurez son démarrage automatique dans le gestionnaire de services du NAS ou du serveur si vous voulez qu’il reprenne après un redémarrage.

En cas de changement de partage qui modifie les montages Docker, l’administrateur relit et réimporte le YAML généré dans le même projet. Les dossiers de données persistants sont à conserver.

## Inscription et partage

Après la configuration initiale, attendez que le responsable du réseau approuve la demande. Pour partager des médias, enregistrez aussi le budget d’envoi adapté à votre connexion dans le tableau de bord. Un média dont le budget d’envoi est resté vide chez sa source peut apparaître dans la bibliothèque sans être lisible.

Pour retrouver l’adresse du tableau de bord, exécutez la commande correspondant à votre installation depuis le dossier utilisé pour installer Sharemux.

- **Windows**  
  `powershell.exe -NoProfile -ExecutionPolicy RemoteSigned -File .\installation\installer.ps1 -Dashboard`
- **Linux**  
  `sh installation/installer.sh --dashboard`
- **NAS**  
  `sh installation/installer.sh --nas --dashboard --no-browser`, depuis le même compte et avec le même dossier de données.

## Brancher Jellyfin sur la bibliothèque commune

Ajoutez à Jellyfin les dossiers de la bibliothèque commune indiqués par Sharemux. Pour un serveur Jellyfin en conteneur, rendez le montage Sharemux visible dans le conteneur avec les droits nécessaires à la lecture.

Lors d’une maintenance qui démonte la bibliothèque, arrêtez Jellyfin avant le démontage. Vérifiez que le montage, les titres attendus et la lecture sont revenus avant de redémarrer Jellyfin et de reprendre l’indexation.

### Protection automatique de l’index sous Linux

Dans le dossier qui contient le fichier `installation.json` de Sharemux, créez `jellyfin-mount-guard.json` sous le compte qui exécute Sharemux et réglez les permissions du fichier sur `600`. Utilisez la configuration correspondant à Jellyfin.

| Installation de Jellyfin | Contenu de `jellyfin-mount-guard.json` |
| --- | --- |
| Service système `jellyfin.service` | `{"backend":"systemd"}` |
| Service utilisateur `jellyfin.service` dans la même session systemd | `{"backend":"systemd-user"}` |
| Conteneur sur le contexte Docker local `default`, avec lanceur Sharemux classique | `{"backend":"docker","container":"jellyfin"}` |

Pour un service système, l’administrateur doit autoriser le compte Sharemux à démarrer et arrêter cette unité. Pour un conteneur, précisez son nom exact. En mode NAS avec Docker géré par un administrateur, appliquez la procédure manuelle aux conteneurs Jellyfin.

La protection arrête Jellyfin pendant un démontage géré par Sharemux. Les autres bibliothèques hébergées par le même Jellyfin sont momentanément indisponibles. Sharemux relance le service lorsque le montage et les sources précédemment visibles qui restent autorisées sont revenus.

## Mettre Sharemux à jour

Consultez les notes de la version cible. Fermez proprement le lanceur et remplacez le `compose.yaml` de téléchargement par celui de la nouvelle release. Rejouez les commandes d’extraction de votre parcours depuis ce dossier. Relancez sous le même compte, avec le même dossier de données et, sous Windows, la même distribution WSL. En mode NAS, l’administrateur suit les consignes de la version pour appliquer le nouveau projet Compose en conservant les données persistantes.
