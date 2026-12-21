# Installer Sharemux

Sharemux s’installe sur un NAS ou un serveur x86-64 avec Docker Compose et FUSE.

## Installation

1. Téléchargez le fichier [compose.yaml](https://github.com/Sharemux/releases/releases/download/v0.2.56/compose.yaml).
2. Créez un dossier vide pour la bibliothèque Sharemux, distinct de celui de vos médias.
3. Dans le gestionnaire Docker de votre NAS, créez un projet, importez le fichier et renseignez l’adresse locale du NAS, les dossiers des médias et de la bibliothèque, ainsi que le compte utilisé. [Aide pour les paramètres](#paramètres-dinstallation).
4. Démarrez le projet. Docker télécharge l’image. Ouvrez le lien affiché dans le **Journal** du service `assistant` (gestionnaire Docker du NAS), suivez les étapes et attendez la validation de votre inscription.

Une fois connecté, lancez le test de débit depuis le dashboard pour permettre aux autres participants de lire vos médias. Le test de débit peut transférer jusqu’à 8 Go dans chaque sens. Le test de stockage peut être lancé lorsque vos médias sont présents.

## Première ouverture et renouvellement sécurisé du lien

Le premier lien est affiché dans le Journal du service `assistant`. Il est local, à usage unique et expire après consommation.

Pour obtenir un nouveau lien sans SSH :

1. Ouvrez le gestionnaire Docker du NAS, puis le conteneur `assistant`.
2. Ouvrez son terminal.
3. Exécutez la commande affichée par la page d’accès expirée :

   ```
   python3 -m sharesmux_installer.launch_console --renew
   ```

La commande affiche le nouveau lien lorsqu’un service Sharemux local est actif. Elle utilise automatiquement le compte renseigné lors de l’installation, y compris si le terminal du conteneur est ouvert avec les droits administrateur.


Ne recopiez jamais le lien ou le jeton dans un message, un journal supplémentaire ou une capture publique. Un client réseau, un cookie seul ou un jeton absent ou expiré ne permet pas le renouvellement. Aucun accès non authentifié n’est ouvert. En cas de message tel que « aucun service Sharemux local actif », vérifiez le service et le compte configuré ; le redémarrage du service n’est pas une solution normale.

## Mise à jour

Quand le dashboard signale une nouvelle version, terminez les lectures et les analyses en cours, puis préparez une sauvegarde vérifiée (voir [Sauvegarde et récupération](#sauvegarde-et-récupération)), et mettez à jour depuis le gestionnaire Docker. Conservez le projet, ses réglages et ses volumes. Vérifiez la version affichée après le redémarrage.

Pour le passage à la version 0.2.56, appliquez **une seule fois** le nouveau fichier Compose au projet existant en conservant son nom, ses réglages et ses volumes. Cette étape corrige le problème de recréation des services observé sur certains NAS. Les prochaines mises à jour compatibles pourront ensuite se faire directement dans le gestionnaire Docker. Si des fiches d’une ancienne version restent indisponibles à cause de chemins déjà modifiés, actualisez uniquement ces fiches après le remontage.

Le statut graphique peut afficher `4/5` après l’opération : le service ponctuel `prepare` a terminé avec le code `0`. La preuve attendue est la présence effective des quatre services permanents actifs et en bonne santé, un montage lisible, et un état de lecture réellement prêt. Attendez cette disponibilité de lecture réelle, pas seulement l’ouverture de l’interface ou du montage, avant de relancer une analyse de bibliothèque.

## Ajouter Sharemux à votre bibliothèque multimédia

Dans votre serveur ou lecteur multimédia, ajoutez les dossiers Films, Séries et Animés indiqués sur le dashboard Sharemux.

Pour améliorer la reconnaissance des médias, Sharemux recherche automatiquement les titres sans identifiant connu auprès de Wikidata. Les correspondances vérifiées sont conservées dans un cache local. Les chemins déjà attribués restent stables lorsque ces informations sont enrichies. Les nouveaux médias bénéficient de l’identification disponible lors de leur classement initial.

Si votre application multimédia fonctionne dans Docker, rendez le dossier de la bibliothèque Sharemux accessible en **lecture seule** dans son conteneur. Le dossier source est le même dossier hôte que `SHAREMUX_LIBRARY_DIR`. Activez la propagation pour que le remontage soit visible après une mise à jour, par exemple pour Plex :

```yaml
services:
  plex:
    volumes:
      - type: bind
        source: /chemin/vers/la/bibliotheque-sharemux
        target: /library
        read_only: true
        bind:
          propagation: rslave
```

Remplacez le chemin source par votre dossier de bibliothèque Sharemux et adaptez la cible à votre application. `rslave` reçoit les remontages du NAS ; `rshared` peut être conservé si votre configuration existante l’utilise déjà. Ne montez pas les médias sources dans l’application multimédia à la place de la bibliothèque Sharemux. Utilisez les chemins correspondants. Pendant une mise à jour, attendez le remontage de la bibliothèque et la disponibilité réelle de lecture avant de relancer une analyse. Désactivez la suppression automatique des éléments indisponibles si votre serveur multimédia propose cette option.

## Montage à froid et anciennes versions

Lors d’un premier montage à froid, ou après perte du cache, Sharemux attend une couverture complète des origines encore autorisées (catalogue v2 ou v3). Une origine exclusivement v1 ne peut pas fournir cette preuve de couverture complète : le montage doit afficher explicitement cette incompatibilité, rester sans faux état complet et ne rien analyser. Le pilote reste limité aux origines compatibles.


## Test de stockage sur volume NAS

Le test de stockage mesure la capacité réellement disponible pour le volume choisi. Sur un volume NAS simple ou RAID, le test utilise vos médias présents. Pour les autres types de stockage compatibles, le clip 4K UHD est proposé lorsque le kit est disponible. Suivez les indications affichées. Le clip de 30 s utilise environ 300 Mo pendant le test puis il est supprimé ; son dossier temporaire doit se trouver sur le même disque, en dehors des dossiers partagés. Ne lancez pas le test dans un dossier de médias partagé.

## Sauvegarde et récupération

Avant une maintenance, sauvegardez le fichier Compose et les cinq volumes persistants (état, origine, catalogue, sonde et VPN), y compris les bases SQLite cohérentes avec leur journal WAL, les témoins, les archives, les manifestes et les identités. Une copie de la seule version ne sauvegarde pas les volumes.

Après une activité, ne revenez pas simplement à l’ancienne version 0.2.55 ou à l’ancien Compose : cette version ignore les archives et les nouvelles preuves, peut perdre des révocations ou des témoins et recrée ses blocages. Privilégiez la correction en avant. Une restauration sûre utilise une copie froide complète vérifiée prise avant la migration, sans aucun écrivain ancien actif, puis rouvre les services avec les volumes restaurés. Ne remettez pas l’ancien écrivain en marche sur des volumes déjà migrés.

## Paramètres d’installation

<details>
<summary>Aide pour renseigner les paramètres Docker</summary>

| Paramètre | Valeur |
| --- | --- |
| `SHAREMUX_NAS_ADDRESS` | Adresse IPv4 locale du NAS |
| `SHAREMUX_MEDIA_DIR` | Dossier de vos médias, monté en lecture seule sur `/sources` |
| `SHAREMUX_LIBRARY_DIR` | Dossier créé pour la bibliothèque Sharemux, monté en lecture-écriture sur `/library` |
| `SMX_UID` et `SMX_GID` | Identifiants numériques du compte utilisé |

Le compte utilisé doit pouvoir lire les médias et posséder le dossier de bibliothèque. Pour connaître ses identifiants, exécutez `id -u` et `id -g` dans son terminal. Les deux dossiers doivent exister et être séparés, sans que l’un contienne l’autre. Dans l’assistant, sélectionnez `/sources` pour les médias en lecture seule et `/library` comme dossier de la bibliothèque virtuelle. Sur un serveur sans gestionnaire graphique, lancez `docker compose up -d` depuis le dossier du projet après avoir renseigné les paramètres.

</details>

## Assistance

<details>
<summary>Aide technique et anciennes installations</summary>

- [Aide technique, montage Docker et récupération du lien d’inscription](https://github.com/Sharemux/releases/blob/v0.2.53/docs/installation.md#réglages-du-projet-nas)
- [Installation classique 0.2.47](https://github.com/Sharemux/releases/blob/v0.2.53/docs/installation.md#installation-classique-windows-et-linux)
- [Vérification des fichiers](https://github.com/Sharemux/releases/raw/main/verification/nas-standard/0.2.56/verification-kit.zip)

</details>
