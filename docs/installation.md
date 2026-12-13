# Installer Sharemux

[Téléchargez le fichier `compose.yaml` de la version recommandée](../README.md#installer-sharemux) ou choisissez une version précise dans les [releases](https://github.com/Sharemux/releases/releases). Placez le fichier dans un dossier dédié et ouvrez un terminal dans ce dossier. Chaque release indique ses changements et les éventuelles consignes de mise à jour.

## Windows avec Docker Desktop

Utilisez Docker Desktop en mode **Linux containers**. Installez une distribution WSL 2, comme Ubuntu ou Debian, puis activez son accès dans **Settings → Resources → WSL Integration**.

Dans PowerShell, exécutez les commandes suivantes dans l’ordre.

```powershell
docker compose create installation
docker compose cp installation:/opt/sharemux/installation .
powershell.exe -NoProfile -ExecutionPolicy RemoteSigned -File .\installation\installer.ps1
```

## Linux avec accès à Docker

Installez Docker Compose et FUSE 3 sur un hôte x86-64. Lancez l’assistant sous votre compte habituel, avec accès à Docker.

```sh
docker compose create installation
docker compose cp installation:/opt/sharemux/installation .
sh installation/installer.sh
```

## NAS ou Linux avec Docker géré par un administrateur

Ce parcours utilise Docker Compose, FUSE 3 et un hôte x86-64. Il a été testé sur Debian. L’essai dans le gestionnaire graphique d’UGOS reste à faire.

1. L’administrateur extrait le paquet depuis le dossier de téléchargement. Les commandes ci-dessous correspondent à un NAS où Docker requiert `sudo`.

   ```sh
   sudo docker compose create installation
   sudo docker compose cp installation:/opt/sharemux/installation .
   ```

2. L’administrateur prépare FUSE et active `user_allow_other` dans `/etc/fuse.conf`. Le compte Sharemux doit pouvoir écrire dans le dossier parent choisi pour la bibliothèque et lire ses dossiers partagés. Le service média doit pouvoir traverser le chemin du montage et lire les fichiers qui y sont présentés.
3. Depuis le même dossier, le compte ordinaire lance l’assistant.

   ```sh
   sh installation/installer.sh --nas --no-browser
   ```

4. Ouvrez l’adresse affichée dans le terminal. Depuis un autre ordinateur, utilisez un tunnel SSH vers les ports locaux de l’assistant et du tableau de bord, puis ouvrez cette même adresse sur votre ordinateur. Remplacez `utilisateur@adresse-du-nas` par votre accès SSH.

   ```sh
   ssh -N -L 18765:127.0.0.1:18765 -L 18766:127.0.0.1:18766 utilisateur@adresse-du-nas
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

Consultez les notes de la version cible, puis téléchargez le YAML de cette release. Fermez proprement le lanceur, actualisez le paquet d’installation depuis le nouveau YAML et relancez sous le même compte, avec le même dossier de données. En mode NAS, l’administrateur suit les consignes de la version et applique le projet Compose à mettre à jour en conservant les données persistantes.
