# Installer Sharemux

[Téléchargez `compose.yaml`](../README.md#installer-sharemux) dans un dossier, puis ouvrez un terminal dans ce dossier. Suivez la section qui correspond à votre machine.

## Windows avec Docker Desktop

Windows x64, Docker Desktop en mode **Linux containers**, avec une distribution WSL 2 intégrée. [Configurer Docker Desktop et WSL 2](installation-avancee.md#pr%C3%A9parer-windows-et-wsl-2).

Dans PowerShell, exécutez cette ligne.

```powershell
cmd.exe /d /c "docker compose create installation && docker compose cp installation:/opt/sharemux/installation . && powershell.exe -NoProfile -ExecutionPolicy RemoteSigned -File .\installation\installer.ps1"
```

## Linux avec accès à Docker

Linux x86-64 avec Docker Compose et FUSE 3. Depuis votre compte habituel avec accès à Docker, exécutez cette ligne.

```sh
docker compose create installation && docker compose cp installation:/opt/sharemux/installation . && sh installation/installer.sh
```

## NAS ou Linux avec Docker géré par un administrateur

Hôte x86-64 avec Docker Compose et FUSE 3. Ouvrez un [terminal sur le NAS](installation-avancee.md#acc%C3%A9der-%C3%A0-lassistant-%C3%A0-distance) avec votre compte habituel autorisé à utiliser `sudo`. Placez-vous dans le dossier du YAML et exécutez cette ligne.

```sh
sudo docker compose create installation && sudo docker compose cp installation:/opt/sharemux/installation . && sh installation/installer.sh --nas --no-browser
```

`sudo` sert à préparer le paquet avec Docker. L’assistant tourne sous le compte de la session. [Si l’installation signale un problème de droits](installation-avancee.md#si-le-montage-signale-un-probl%C3%A8me-de-droits).

Terminez l’assistant, puis importez le `compose-nas.yaml` généré dans **Docker → Project → Create** sur UGOS avec le nom de projet indiqué. Sur Linux, démarrez le projet avec `sudo docker compose -f /chemin/compose-nas.yaml up -d`. Gardez l’assistant ouvert.

Le parcours NAS a été testé sur Debian. L’essai de bout en bout sur UGOS reste à faire.

## Après l’installation

Suivez l’état de votre demande dans le tableau de bord jusqu’à l’approbation. Si vous partagez des médias, renseignez le budget d’envoi dans le tableau de bord.

[Retrouver le tableau de bord, configurer Jellyfin ou mettre Sharemux à jour](installation-avancee.md).
