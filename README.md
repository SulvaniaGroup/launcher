# Sulvania Launcher

Le launcher officiel de Sulvania pour Windows x64, développé en Rust.

## Télécharger

- [Installer Sulvania Launcher](https://github.com/SulvaniaGroup/launcher/releases/latest/download/Sulvania-Launcher-Setup.exe) pour ajouter les raccourcis du bureau et du menu Démarrer.
- [Télécharger le fichier portable](https://github.com/SulvaniaGroup/launcher/releases/latest/download/Sulvania-Launcher.exe) pour le lancer directement dans un dossier accessible en écriture.
- [Voir les versions et les empreintes SHA-256](https://github.com/SulvaniaGroup/launcher/releases)

## Première partie

Prévois une installation existante du client Sulvania et de Java 8 x64 (Temurin 8 ou JAVA8_HOME). Ces téléchargements contiennent uniquement le launcher.

Ouvre la roue dentée, indique le chemin complet du dossier **client** contenant `1.9.4.json`, `libraries`, `assets` et `versions`, puis enregistre. La version portable détecte aussi le client automatiquement si les dossiers `launcher` et `client` sont côte à côte. Clique sur **Jouer** et choisis ton profil dans le jeu.

## Mises à jour

À l’ouverture, le launcher vérifie la dernière version stable publiée ici. Si une version plus récente est disponible, il contrôle la taille et l’empreinte SHA-256 fournies par GitHub et remplace son exécutable. La nouvelle version s’ouvre au prochain démarrage. La rubrique **À propos** affiche l’état de la vérification.

Les [correctifs du jeu](https://github.com/SulvaniaGroup/client/releases) restent séparés. Une indisponibilité de GitHub laisse la version locale utilisable. Les préférences sont conservées dans `%LOCALAPPDATA%\Sulvania\launcher.json`.
