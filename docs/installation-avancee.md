# Prérequis et utilisation de Sharemux

[Retour à l’installation rapide](installation.md).

## Préparer Windows et WSL 2

Utilisez Windows x64, Docker Desktop en mode **Linux containers** et le moteur **Use WSL 2 based engine** dans **Settings → General**. Installez une distribution WSL 2, comme Ubuntu ou Debian. Ouvrez-la une première fois pour créer votre compte Linux, puis activez son accès dans **Settings → Resources → WSL Integration**. [Configuration de Docker Desktop avec WSL 2](https://docs.docker.com/desktop/features/wsl/)

Si WinFsp est absent, le lanceur l’installe pour monter la bibliothèque sous Windows. Validez la demande d’autorisation de Windows. Si le lanceur indique qu’un redémarrage est nécessaire, redémarrez Windows puis relancez la commande d’installation.

## Linux avec Docker local

Votre compte doit avoir accès au moteur Docker via le socket système. Le parcours NAS s’applique si Docker demande `sudo` ou relève d’un autre compte.

## Préparer le NAS

L’administrateur prépare FUSE et active `user_allow_other` dans `/etc/fuse.conf`. Le compte Sharemux doit pouvoir ouvrir `/dev/fuse`, traverser le chemin jusqu’au paquet extrait, écrire dans le dossier parent choisi pour la bibliothèque et lire ses dossiers partagés. Le service média doit pouvoir traverser le chemin du montage et lire les fichiers qui y sont présentés.

Si seul l’administrateur a accès au terminal du NAS, il peut lancer cette même commande sous le compte Sharemux avec `sudo -H -u compte-sharemux -- sh installation/installer.sh --nas --no-browser`.

Gardez le lanceur actif. Depuis un autre ordinateur, ouvrez un deuxième terminal et établissez un tunnel SSH avec un compte autorisé à se connecter au NAS. Le tunnel transmet les ports locaux de l’assistant et du tableau de bord. Remplacez `utilisateur@adresse-du-nas` et, si besoin, adaptez le port SSH `22`. Laissez ce terminal ouvert puis utilisez dans votre navigateur l’adresse affichée par le lanceur. [Accès SSH sur UGOS](https://ai.ugreen.com/blogs/how-to/connect-nas-ssh-root-access)

```sh
ssh -p 22 -N -L 127.0.0.1:18765:127.0.0.1:18765 -L 127.0.0.1:18766:127.0.0.1:18766 utilisateur@adresse-du-nas
```

Dans l’assistant, choisissez la destination de la bibliothèque et vos éventuels partages. L’administrateur vérifie les images et les montages dans `compose-nas.yaml` avant de l’appliquer. Sur UGOS, Docker s’installe depuis **App Center**. [Mode d’emploi Docker d’UGREEN](https://ai.ugreen.com/blogs/knowledge/docker-docker-compose-ugreen-nas)

Pour une reprise après redémarrage, configurez le lancement automatique de l’assistant sous le même compte dans le gestionnaire de services du NAS ou du serveur. Après un changement de partage qui modifie les montages Docker, l’administrateur relit et réimporte le YAML dans le même projet. Conservez les dossiers de données persistants.

## Retrouver le tableau de bord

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
