# Installer Sharemux

Pour une nouvelle installation sur NAS ou Linux, utilisez la version NAS actuelle. Pour Windows ou une installation classique, consultez la section correspondante ci-dessous.

## Installation sur NAS ou Linux

1. Téléchargez [compose.yaml](https://github.com/Sharemux/releases/releases/download/v0.2.53/compose.yaml).
2. Dans le gestionnaire de fichiers de votre NAS, créez un dossier vide « Bibliothèque ShareMux ». Vos films et séries restent dans leur dossier habituel.
3. Ouvrez le gestionnaire Docker de votre NAS. Créez un projet et importez le fichier Compose. Indiquez l'adresse de votre NAS, le dossier de vos médias, le dossier de la bibliothèque et le compte qui possède le dossier de bibliothèque. [Aide pour renseigner ces réglages](#réglages-du-projet-nas).
4. Démarrez le projet. Dans les journaux (Logs) du service assistant, ouvrez le lien d'inscription et suivez les étapes affichées à l'écran.

Une fois votre inscription approuvée, vous pouvez utiliser votre bibliothèque. Si votre NAS utilise un RAID, ShareMux peut tester le volume à partir des médias partagés.

## Mises à jour NAS

Le tableau de bord vous informe lorsqu'une nouvelle version est disponible. Terminez vos lectures, sauvegardez vos données et lancez la mise à jour du projet depuis le gestionnaire Docker de votre NAS. Conservez son nom, ses réglages et ses données.

Si le bouton n’apparaît pas, consultez la [configuration des mises à jour Docker](#mise-à-jour-nas--détails).

Pour une installation d’une version antérieure, consultez les [consignes de migration](https://github.com/Sharemux/releases/blob/v0.2.51-docker-r2/docs/installation-nas-0.2.51-technical.md#transition-dune-installation-0250-avec-gestionnaire).

ShareMux est prévu pour les NAS et serveurs Linux x86-64 compatibles. Le parcours est testé sur Debian. La validation sur les NAS UGreen et Synology reste à réaliser.


## Installation classique Windows et Linux

<details>
<summary>Voir les instructions pour ShareMux 0.2.47</summary>

Téléchargez le [fichier Compose de ShareMux 0.2.47](https://github.com/Sharemux/releases/releases/download/v0.2.45-docker-r2/compose.yaml) dans un dossier, puis ouvrez un terminal dans ce dossier. Ces instructions concernent le lanceur classique.

### Windows avec Docker Desktop

Windows x64, Docker Desktop en mode **Linux containers**, avec une distribution WSL 2 intégrée. [Configurer Docker Desktop et WSL 2](#prérequis-et-assistance-classiques).

Dans PowerShell, exécutez cette ligne.

```powershell
cmd.exe /d /c "docker compose create installation && docker compose cp installation:/opt/sharemux/installation . && powershell.exe -NoProfile -ExecutionPolicy RemoteSigned -File .\installation\installer.ps1"
```

### Linux avec accès à Docker

Linux x86-64 avec Docker Compose et FUSE 3. Depuis votre compte habituel avec accès à Docker, exécutez cette ligne.

```sh
docker compose create installation && docker compose cp installation:/opt/sharemux/installation . && sh installation/installer.sh
```

### Installation classique déjà utilisée sur un NAS

Cette procédure concerne le paquet classique 0.2.47. Pour un nouveau projet NAS, suivez les quatre étapes en haut du guide.

Hôte x86-64 avec Docker Compose et FUSE 3. Ouvrez un [terminal sur le NAS](#prérequis-et-assistance-classiques) avec votre compte habituel autorisé à utiliser `sudo`. Placez-vous dans le dossier du YAML et exécutez cette ligne.

```sh
sudo docker compose create installation && sudo docker compose cp installation:/opt/sharemux/installation . && sh installation/installer.sh --nas --no-browser
```

`sudo` sert à préparer le paquet avec Docker. L’assistant tourne sous le compte de la session. [Si l’installation signale un problème de droits](#prérequis-et-assistance-classiques).

Terminez l’assistant, puis importez le `compose-nas.yaml` généré dans **Docker → Project → Create** sur UGOS avec le nom de projet indiqué. Sur Linux, démarrez le projet avec `sudo docker compose -f /chemin/compose-nas.yaml up -d`. Gardez l’assistant ouvert.

Le parcours NAS a été testé sur Debian. L’essai de bout en bout sur UGOS reste à faire.

### Après l’installation

Suivez l’état de votre demande dans le tableau de bord jusqu’à l’approbation. Si vous partagez des médias, renseignez le budget d’envoi dans le tableau de bord.

[Retrouver le tableau de bord, configurer Jellyfin ou mettre Sharemux à jour](#prérequis-et-assistance-classiques).

</details>


## Réglages du projet NAS

<details>
<summary>Afficher les réglages, les droits des dossiers et le démarrage sous Linux</summary>

Prérequis : NAS ou serveur Linux x86-64 avec Docker Compose compatible, FUSE fonctionnel, compte ordinaire propriétaire des dossiers médias et dossier de bibliothèque dédié. Les données se trouvent dans les volumes persistants du projet. Le participant administre Docker depuis son NAS ou son terminal. Les cinq services sont créés directement par Compose.

Dans les paramètres du projet Docker ou dans le fichier Compose, renseignez les valeurs suivantes avant de démarrer. Les noms des réglages correspondent aux variables utilisées dans le fichier.

| Réglage | Valeur à renseigner |
| --- | --- |
| SHAREMUX_NAS_ADDRESS | Adresse IPv4 locale de votre NAS. |
| SHAREMUX_MEDIA_DIR | Emplacement du dossier où se trouvent vos médias. |
| SHAREMUX_LIBRARY_DIR | Emplacement d'un dossier vide créé pour la bibliothèque ShareMux. |
| SMX_UID et SMX_GID | Identifiants numériques du compte qui possède les dossiers. |

Pour les deux identifiants numériques, ouvrez une session de terminal sur le NAS avec le compte concerné et exécutez `id -u` puis `id -g`. Si vous ne disposez pas d'un accès au terminal, demandez ces valeurs à l'administrateur du NAS. Les valeurs par défaut sont 1000 et 1000 et ne conviennent que si elles correspondent au compte choisi.

Le dossier de bibliothèque doit appartenir à ce compte, avec des droits 0755 ou 0700. Configurez deux dossiers distincts et existants, sans lien symbolique, hors des dossiers système. Consultez les conditions de montage ci-dessous pour les autres cas.

Si le lien d'accès a déjà été utilisé ou si vous changez de navigateur, ouvrez le terminal du conteneur `assistant` et exécutez `python3 -m sharesmux_installer.launch_console --renew`. Ouvrez le nouveau lien affiché. Le projet reste en fonctionnement.

Pour effectuer les contrôles indépendants ou utiliser les outils techniques, télécharger le [kit de vérification signé](#vérification-des-fichiers) dans un dossier neuf. Suivre les instructions OpenSSL des sommes signées à l'aide de la clé publique de confiance préexistante. Après authentification des outils, vérifier le manifeste signé et l’empreinte du Compose. Créer avant l’import les deux dossiers dédiés et vérifier leurs chemins canoniques sur le NAS. Le Compose refuse de créer automatiquement un chemin hôte manquant. Sur Linux, exécuter l’outil de contrôle déjà authentifié avec python3 -I -B nas_standard_paths.py --project-dir <dossier-du-projet> --library <dossier-bibliothèque> --media <dossier-médias>. Indiquer des chemins absolus ou relatifs au projet. Pour un gestionnaire graphique, confirmer ces mêmes conditions dans la gestion des dossiers du NAS avant l’import. Importer le YAML dans un nouveau projet Docker sur le NAS. Ne modifier que les paramètres d'installation (adresse locale du NAS, UID/GID, dossier des médias et dossier de bibliothèque). Choisir des chemins canoniques distincts, appartenant au compte défini, sans lien symbolique, dossier système ni montage imbriqué inscriptible sous les sources. Garder le dossier de bibliothèque dédié, appartenant à l’UID/GID configuré, avec des droits sans écriture pour le groupe ou les autres (0755 ou 0700 sous Linux) ; monter les médias en lecture seule. Ouvrir l'adresse affichée dans les journaux de l'assistant et terminer l'inscription. Sur Linux, dans le dossier du projet, `docker compose up -d`. Sur UGOS ouvrir Docker → Project → Create. Sur Synology utiliser Container Manager → Project. Vérifier les prérequis de chaque modèle/version. Utiliser le parcours par digest ci-dessous si le gestionnaire ne sait pas appliquer correctement le projet complet.

</details>


## Mise à jour NAS — détails

<details>
<summary>Afficher les commandes, le canal natif et le retour arrière</summary>

Le dashboard affiche « À jour », « Version X disponible — Mettre à jour depuis le gestionnaire Docker » ou « Vérification indisponible ». L'annonce est vérifiée cryptographiquement. Le gestionnaire Docker du NAS est responsable de l'installation. L’état « À jour » concerne la version du paquet ; la santé des services se contrôle dans le gestionnaire Docker. Attendre la fin des lectures, vérifier la version publiée, sauvegarder configuration et volumes et garder une copie du Compose/digest précédent. Préparer une fenêtre d'arrêt du projet ; une mise à jour peut interrompre une lecture commencée après le contrôle. Éviter les scans de bibliothèque pendant l'arrêt et la restauration du montage.

Parcours de référence : utiliser le nouveau Compose épinglé au digest vérifié, dans le même projet et avec les mêmes variables et dossiers de données. Le contrôle de signature et d'empreinte du Compose s'effectue sur un poste de confiance avant l'import. Le gestionnaire natif applique cette définition au projet existant ; en CLI `docker compose pull` puis `docker compose up -d` (recréer explicitement l'ensemble du projet si certains services restent sur l'ancienne image ou si le rôle ShareMux s’est arrêté, même à version inchangée, après un redémarrage isolé de l’assistant, par `docker compose up -d --force-recreate`, après fin de lecture). Ne pas recréer sous un autre nom de projet, car les volumes nommés en dépendent. Une fois prepare terminé avec code 0 et les quatre services actifs et sains, vérifier la version dans le dashboard, l'identité, la présence du montage et la lecture. Le retour arrière utilise le dernier Compose épinglé autonome et sa sauvegarde de données compatible.

Pour activer les mises à jour directement dans Docker sur un projet existant qui référence une empreinte fixe (`@sha256:…`), ouvrez une seule fois l’éditeur de configuration du projet et remplacez la référence d’image sur la ligne `x-image: &image` par `ghcr.io/sharemux/runtime:nas-v2`. Appliquez au même projet, en conservant les réglages et les volumes. Ensuite, lancez les mises à jour du projet depuis le gestionnaire Docker. Cette procédure utilise la confiance dans le registre Docker ; la vérification indépendante par Compose épinglé reste disponible. Les variantes avec changement de topologie nécessitent une nouvelle procédure documentée. UGOS documente Docker → Project → Update ; les versions DSM diffèrent, notamment détection de latest et support des attributs Compose. La compatibilité effective est limitée aux versions testées dans le rapport de recette.

</details>

## Prérequis et assistance classiques

<details>
<summary>Afficher les prérequis Windows, les droits, le tableau de bord et les mises à jour du lanceur classique</summary>

Les commandes et réglages suivants concernent le lanceur classique 0.2.47.

### Préparer Windows et WSL 2

Utilisez Windows x64, Docker Desktop en mode **Linux containers** et le moteur **Use WSL 2 based engine** dans **Settings → General**. Installez une distribution WSL 2, comme Ubuntu ou Debian. Ouvrez-la une première fois pour créer votre compte Linux, puis activez son accès dans **Settings → Resources → WSL Integration**. [Configuration de Docker Desktop avec WSL 2](https://docs.docker.com/desktop/features/wsl/)

Si WinFsp est absent, le lanceur l’installe pour monter la bibliothèque sous Windows. Validez la demande d’autorisation de Windows. Si le lanceur indique qu’un redémarrage est nécessaire, redémarrez Windows puis relancez la commande d’installation.

### Linux avec Docker local

Votre compte doit avoir accès au moteur Docker via le socket système. Le parcours NAS s’applique si Docker demande `sudo` ou relève d’un autre compte.

### Préparer le NAS

Sur UGOS, Docker s’installe depuis **App Center**. Le mode NAS utilise la même interface Docker pour démarrer le projet généré par l’assistant. [Mode d’emploi Docker d’UGREEN](https://ai.ugreen.com/blogs/knowledge/docker-docker-compose-ugreen-nas)

### Si le montage signale un problème de droits

Faites les vérifications ci-dessous si le lanceur ou l’assistant signale un blocage. Une configuration FUSE déjà opérationnelle et des dossiers accessibles permettent de passer directement à l’installation.

L’administrateur prépare FUSE et active `user_allow_other` dans `/etc/fuse.conf`. Le compte Sharemux doit pouvoir ouvrir `/dev/fuse`, traverser le chemin jusqu’au paquet extrait, écrire dans le dossier parent choisi pour la bibliothèque et lire ses dossiers partagés. Le service média doit pouvoir traverser le chemin du montage et lire les fichiers qui y sont présentés.

Si Sharemux utilise un compte dédié qui n’a pas accès à `sudo`, l’administrateur exécute les deux commandes Docker dans un dossier accessible à ce compte. Il peut ensuite y lancer l’assistant avec `sudo -H -u compte-sharemux -- sh installation/installer.sh --nas --no-browser`.

### Accéder à l’assistant à distance

Depuis votre ordinateur, cette connexion ouvre le terminal du NAS et rend l’assistant accessible dans votre navigateur. Remplacez `utilisateur@adresse-du-nas` et adaptez le port SSH `22` si nécessaire. Exécutez la commande d’installation dans ce terminal et ouvrez le lien qu’elle affiche. Gardez la session ouverte pendant la configuration. [Accès SSH sur UGOS](https://ai.ugreen.com/blogs/how-to/connect-nas-ssh-root-access)

```sh
ssh -p 22 -L 127.0.0.1:18765:127.0.0.1:18765 -L 127.0.0.1:18766:127.0.0.1:18766 utilisateur@adresse-du-nas
```

Dans l’assistant, choisissez la destination de la bibliothèque et vos éventuels partages. L’administrateur vérifie les images et les montages dans `compose-nas.yaml` avant de l’appliquer.

Pour une reprise après redémarrage, configurez le lancement automatique de l’assistant sous le même compte dans le gestionnaire de services du NAS ou du serveur. Après un changement de partage qui modifie les montages Docker, l’administrateur relit et réimporte le YAML dans le même projet. Conservez les dossiers de données persistants.

### Retrouver le tableau de bord

Pour retrouver l’adresse du tableau de bord, exécutez la commande correspondant à votre installation depuis le dossier utilisé pour installer Sharemux.

- **Windows**  
  `powershell.exe -NoProfile -ExecutionPolicy RemoteSigned -File .\installation\installer.ps1 -Dashboard`
- **Linux**  
  `sh installation/installer.sh --dashboard`
- **NAS**  
  `sh installation/installer.sh --nas --dashboard --no-browser`, depuis le même compte et avec le même dossier de données.

### Mettre Sharemux à jour

Consultez les notes de la version cible. Fermez proprement le lanceur et remplacez le `compose.yaml` de téléchargement par celui de la nouvelle release. Rejouez les commandes d’extraction de votre parcours depuis ce dossier. Relancez sous le même compte, avec le même dossier de données et, sous Windows, la même distribution WSL. En mode NAS, l’administrateur suit les consignes de la version pour appliquer le nouveau projet Compose en conservant les données persistantes.

</details>


## Bibliothèque et serveur média

<details>
<summary>Afficher les conseils pour connecter Jellyfin ou Plex à la bibliothèque</summary>

Ajoutez à Jellyfin les dossiers de la bibliothèque commune indiqués par Sharemux. Pour un serveur Jellyfin en conteneur, rendez le montage Sharemux visible dans le conteneur avec les droits nécessaires à la lecture.

Pour un projet NAS Docker, montez le dossier parent déclaré dans SHAREMUX_LIBRARY_DIR en lecture seule dans le serveur média, avec la propagation rslave sous Linux si nécessaire. Vérifiez le montage avant de lancer l’indexation. Consultez les réglages du serveur média si votre NAS gère les montages différemment.

Lors d’une maintenance qui démonte la bibliothèque, arrêtez Jellyfin avant le démontage. Vérifiez que le montage, les titres attendus et la lecture sont revenus avant de redémarrer Jellyfin et de reprendre l’indexation.

### Protection automatique de l’index sous Linux (lanceur classique 0.2.47)

Dans le dossier qui contient le fichier `installation.json` de Sharemux, créez `jellyfin-mount-guard.json` sous le compte qui exécute Sharemux et réglez les permissions du fichier sur `600`. Utilisez la configuration correspondant à Jellyfin.

| Installation de Jellyfin | Contenu de `jellyfin-mount-guard.json` |
| --- | --- |
| Service système `jellyfin.service` | `{"backend":"systemd"}` |
| Service utilisateur `jellyfin.service` dans la même session systemd | `{"backend":"systemd-user"}` |
| Conteneur sur le contexte Docker local `default`, avec lanceur Sharemux classique | `{"backend":"docker","container":"jellyfin"}` |

Pour un service système, l’administrateur doit autoriser le compte Sharemux à démarrer et arrêter cette unité. Pour un conteneur, précisez son nom exact. En mode NAS avec Docker géré par un administrateur, appliquez la procédure manuelle aux conteneurs Jellyfin.

La protection arrête Jellyfin pendant un démontage géré par Sharemux. Les autres bibliothèques hébergées par le même Jellyfin sont momentanément indisponibles. Sharemux relance le service lorsque le montage et les sources précédemment visibles qui restent autorisées sont revenus.

</details>


## Vérification des fichiers

<details>
<summary>Afficher le kit signé et les commandes de vérification</summary>

Le Compose de la release officielle suffit à la procédure d’installation standard. Cette page permet aux participants qui souhaitent vérifier indépendamment les signatures du projet de le faire. Le kit contient le Compose identique à celui de la release et les outils de vérification d’origine. Une fois le kit authentifié, comparez le Compose téléchargé séparément avec celui du kit avant import, ou utilisez directement le Compose vérifié.

### Vérification cryptographique


Obtenir la clé publique du projet par un canal de confiance préexistant. Télécharger le [kit de vérification signé](https://raw.githubusercontent.com/Sharemux/releases/v0.2.53/verification/nas-standard/0.2.53/verification-kit.zip). Extraire ses onze fichiers dans un dossier neuf sur un poste Linux de confiance. Conserver la clé de confiance en dehors de ce dossier. Exécuter les commandes du système suivant avant tout programme téléchargé. Le contenu du dossier doit correspondre exactement aux onze fichiers du kit, sans sous-répertoire ni lien symbolique.

```sh
set -eu
for f in .[^.]* ..?* *; do
  [ -e "$f" ] || [ -L "$f" ] || continue
  case "$f" in
    compose.yaml|manifest.json|manifest.json.sig|release-public.pem|release-tool.py|nas_standard_manifest.py|nas_standard_paths.py|GUIDE.md|NOTES.md|SHA256SUMS.txt|SHA256SUMS.txt.sig)
      [ -f "$f" ] && [ ! -L "$f" ] || exit 1 ;;
    *) exit 1 ;;
  esac
done
openssl dgst -sha256 -verify /chemin/cle-publique-de-confiance.pem -signature SHA256SUMS.txt.sig SHA256SUMS.txt
sha256sum --strict --check SHA256SUMS.txt
python3 -I -B release-tool.py verify --artifact-dir . --public-key /chemin/cle-publique-de-confiance.pem
```

Si une commande échoue, interrompre l'installation. Ces contrôles authentifient aussi le programme de vérification et le contrôle des dossiers NAS, avant leur exécution. L'archive OCI de construction n'est pas nécessaire au participant.


Si le manifeste de la release immuable est arrivé à expiration et que cette version demeure la version courante, les sommes signées des fichiers historiques restent vérifiables. Après réussite des deux contrôles OpenSSL et sha256sum, télécharger le manifeste renouvelé et sa signature depuis le canal officiel dans un dossier temporaire distinct, avec une copie du Compose authentifié. Vérifier ces fichiers avec le programme déjà authentifié et la clé de confiance. Si le canal propose une autre version ou si les empreintes ne correspondent pas, télécharger la release proposée avant de l'installer.

```sh
dossier=$(mktemp -d)
cp compose.yaml "$dossier/"
curl -fLsS https://raw.githubusercontent.com/Sharemux/releases/main/updates/nas-standard/linux/amd64/manifest.json -o "$dossier/manifest.json"
curl -fLsS https://raw.githubusercontent.com/Sharemux/releases/main/updates/nas-standard/linux/amd64/manifest.json.sig -o "$dossier/manifest.json.sig"
python3 -I -B release-tool.py verify --artifact-dir "$dossier" --public-key /chemin/cle-publique-de-confiance.pem
```

</details>
