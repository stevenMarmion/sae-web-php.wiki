# Projet SAE WEB PHP - Musics 2024

Ce projet consiste à créer une application web PHP pour présenter et gérer une base de données d'albums de musique à partir des données fournies dans le fichier fixtures.zip dans Celene.

## Présentation

Le fichier fixtures.zip contient des informations sur plusieurs albums et artistes, y compris des pochettes d'albums. L'objectif est de développer une application web permettant de visualiser le contenu de cette base de données de manière conviviale.

## Fonctionnalités attendues

- Modèle de la base de données de musiques
- Affichage des albums
- Détail des albums
- Détail d'un artiste avec ses albums
- Edition d'un album
- Recherche avancée dans les albums (par artiste, année, genre, etc.)

## Fonctionnalités souhaitées

- Edition/Suppression/Update des Albums

## Fonctionnalités possibles

- Système de login/utilisateurs
- Création de playlists par utilisateur
- Possibilité de noter les albums

## Organisation et délais

Le projet est réalisé par groupes de 3 personnes. Il est nécessaire d'organiser le code de manière cohérente en utilisant des objets, des namespaces, et un autoloader. La base de données doit être gérée avec PDO et une base de données SQLite. Le dépôt du projet doit être hébergé sur GitLab ou GitHub avec les enseignants SAé ajoutés en tant que collaborateurs. Les soutenances seront programmées avec le chargé de SAE.

## Membres du groupe

- MARMION Steven
- SIMON Gael
- DEPONT Samuel

## Déploiement

Pour déployer l'application, veuillez suivre les étapes suivantes :

1. Clonez le projet sur votre machine locale.
2. Assurez-vous que PHP est installé sur votre machine en exécutant la commande `php --version`. Si PHP n'est pas installé, suivez les instructions pour l'installer depuis [ici](https://www.php.net/manual/fr/install.php).
3. Vérifiez l'existence d'un fichier .sqlite3 dans le chemin : `Database/DatabaseScripts/`. Si aucun fichier n'est présent, exécutez le script `bash_insertion.sh` dans le répertoire `Bash`.
4. Lancez le serveur en exécutant la commande `bash serveur.php` depuis le répertoire `Bash`.
5. Ouvrez l'URL proposée dans votre navigateur et ajoutez `/Public` à la fin de l'URL.
6. Explorez l'application et profitez-en!

Bonne découverte! 🎶
