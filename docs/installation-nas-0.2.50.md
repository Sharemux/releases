# Installer Sharemux sur un NAS ou un serveur Linux

Téléchargez [compose.yaml](https://github.com/Sharemux/releases/download/v0.2.50/compose.yaml) et importez-le dans un projet Docker Compose sur votre NAS. Gardez le profil interne `sharemux-runtime` désactivé. Le service `update-manager` démarre automatiquement l’assistant et les services Sharemux du projet.

Pour ouvrir l’assistant depuis un autre appareil du réseau local, réglez `SHAREMUX_NAS_ADDRESS` sur l’adresse IPv4 privée du NAS. Par défaut, le projet publie l’assistant sur le port 19371 et le tableau de bord sur le port 19372 de la boucle locale. Le lien d’inscription s’affiche dans les logs du service `assistant`. Configurez l’emplacement des médias avec `SHAREMUX_MEDIA_DIR` et celui de la bibliothèque avec `SHAREMUX_LIBRARY_DIR`. `SMX_UID` et `SMX_GID` doivent correspondre au compte qui a accès aux dossiers.

Le bouton « Mettre à jour » s’affiche lorsqu’une version signée est disponible. Le service dédié conserve le projet et les volumes, attend la fin des lectures suivies par Sharemux et rétablit la version précédente si la mise à jour échoue. Le service de mise à jour utilise l’accès Docker déclaré dans le Compose. Le tableau de bord communique avec lui par un socket local et ses propres contrôles d’authentification continuent de s’appliquer.

Ce Compose est prévu pour une nouvelle installation. Si vous avez un projet existant avec le compagnon de la 0.2.49, conservez son fichier et son compagnon pour les mises à jour du moteur. Le nouveau Compose refuse d’adopter des volumes ou des conteneurs d’une installation non reconnue.

Le parcours est testé sur Debian x86-64. L’essai sur le NAS UGOS reste à faire.
