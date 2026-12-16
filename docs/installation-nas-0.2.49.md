# Installer Sharemux 0.2.49 sur un NAS ou un serveur Linux

## Premier démarrage

Téléchargez [le fichier Compose de Sharemux 0.2.49](https://github.com/Sharemux/releases/download/v0.2.49/compose.yaml). Créez un projet Docker Compose et démarrez-le. Placez les dossiers partagés sous `Medias` ou indiquez leur emplacement avec `SHAREMUX_MEDIA_DIR`. Donnez au compte indiqué par `SMX_UID` et `SMX_GID` accès aux médias et le droit d’écrire dans `Bibliotheque`. Configurez `SHAREMUX_NAS_ADDRESS` avec l’adresse du NAS si vous utilisez un autre ordinateur sur le réseau local.

Ouvrez l’assistant sur le port 19371, puis le tableau de bord sur le port 19372, sauf si vous avez changé les ports. Terminez l’inscription et vérifiez que la bibliothèque s’ouvre.

## Activer le bouton de mise à jour une seule fois

Le kit nécessite un hôte Linux x86-64 avec Docker Compose v2, Python 3, OpenSSL et systemd. Il intervient sur un projet unique, déjà démarré et inscrit, créé avec le fichier Compose publié en 0.2.48 ou 0.2.49. La recette a été effectuée sur Debian. L’essai sur UGOS reste à faire.

1. Attendez la fin des lectures. Téléchargez [le kit NAS](https://github.com/Sharemux/releases/download/v0.2.49/sharemux-nas-update-0.2.49.tar.gz) et [les empreintes SHA-256](https://github.com/Sharemux/releases/download/v0.2.49/SHA256SUMS.txt). Vérifiez l’empreinte du kit, puis extrayez-le sur le NAS.
2. Retrouvez le nom du projet avec `sudo docker compose ls`. Repérez le fichier Compose réellement utilisé par le projet et le dossier qui le contient. Le kit garde le projet et les volumes existants. Il doit pouvoir remplacer ce fichier pour le premier raccordement.
3. Pour une installation 0.2.48, utilisez `profiles/compose.0.2.48.yaml` du kit comme copie de référence. Pour une installation 0.2.49, utilisez une seconde copie intacte du fichier Compose téléchargé.
4. Exécutez cette commande sur le NAS. Remplacez les chemins entre chevrons par des chemins absolus et indiquez le nom exact du projet.

```bash
sudo python3 "<dossier du kit>/nas_update_install.py" \
  --project "<nom du projet>" \
  --original-compose-file "<copie de référence intacte>" \
  --local-compose-file "<fichier Compose du projet>" \
  --compose-workdir "<dossier du projet>" \
  --manifest-url https://raw.githubusercontent.com/Sharemux/releases/main/updates/nas/linux/amd64/manifest.json \
  --release-public-key "<dossier du kit>/release-public.pem" \
  --release-digest sha256:8f0bc321f22037315ae72d722f3324aea84fee6d1a54f7bd3615f2056ebe8ae0 \
  --release-version 0.2.49
```

Quand l’installation renvoie `"ok":true`, reconnectez-vous au tableau de bord. Le bouton « Mettre à jour » s’affiche quand le canal propose une version signée plus récente. Un clic suffit pour les mises à jour suivantes. Le service attend jusqu’à une minute la fin des lectures suivies par Sharemux. Si ce délai expire, le tableau de bord permet de relancer la mise à jour après la lecture. Si la nouvelle image échoue au démarrage, le service rétablit la version précédente.

La version affichée dans le tableau de bord est celle du paquet NAS. Le moteur embarqué conserve son identifiant interne.
