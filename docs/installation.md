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

Hôte x86-64 avec Docker Compose et FUSE 3. [Préparer les droits et ouvrir l’assistant à distance](installation-avancee.md#pr%C3%A9parer-le-nas).

1. L’administrateur extrait le paquet dans un dossier accessible au compte Sharemux.

   ```sh
   sudo docker compose create installation && sudo docker compose cp installation:/opt/sharemux/installation .
   ```

2. Dans le même dossier, lancez l’assistant sous le compte Sharemux.

   ```sh
   sh installation/installer.sh --nas --no-browser
   ```

3. Ouvrez le lien affiché et terminez l’assistant. L’administrateur importe ensuite le `compose-nas.yaml` généré, avec le nom de projet indiqué, dans **Docker → Project → Create** sur UGOS. Sur un serveur Linux, il lance `sudo docker compose -f /chemin/compose-nas.yaml up -d`. Gardez l’assistant actif.

Le parcours NAS a été testé sur Debian. L’essai de bout en bout sur UGOS reste à faire.

## Après l’installation

Suivez l’état de votre demande dans le tableau de bord jusqu’à l’approbation. Si vous partagez des médias, renseignez le budget d’envoi dans le tableau de bord.

[Retrouver le tableau de bord, configurer Jellyfin ou mettre Sharemux à jour](installation-avancee.md).
