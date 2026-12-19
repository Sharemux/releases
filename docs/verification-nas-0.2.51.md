# Vérifier les fichiers ShareMux 0.2.51

Le Compose de la release officielle suffit à la procédure d’installation standard. Cette page permet aux participants qui souhaitent vérifier indépendamment les signatures du projet de le faire. Le kit contient le Compose identique à celui de la release et les outils de vérification d’origine. Une fois le kit authentifié, comparez le Compose téléchargé séparément avec celui du kit avant import, ou utilisez directement le Compose vérifié.

## Vérification cryptographique


Obtenir la clé publique du projet par un canal de confiance préexistant. Télécharger le [kit de vérification signé](https://raw.githubusercontent.com/Sharemux/releases/v0.2.51-docker-r2/verification/nas-standard/0.2.51/verification-kit.zip). Extraire ses onze fichiers dans un dossier neuf sur un poste Linux de confiance. Conserver la clé de confiance en dehors de ce dossier. Exécuter les commandes du système suivant avant tout programme téléchargé. Le contenu du dossier doit correspondre exactement aux onze fichiers du kit, sans sous-répertoire ni lien symbolique.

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
