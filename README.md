# Sulvania Launcher

Le launcher officiel de Sulvania pour Windows x64, développé en Rust.

## Télécharger

- [Installer Sulvania Launcher](https://github.com/SulvaniaGroup/launcher/releases/latest/download/Sulvania-Launcher-Setup.exe) pour ajouter les raccourcis du bureau et du menu Démarrer.
- [Télécharger le fichier portable](https://github.com/SulvaniaGroup/launcher/releases/latest/download/Sulvania-Launcher.exe) pour le lancer directement dans un dossier accessible en écriture.
- [Voir les versions et les empreintes SHA-256](https://github.com/SulvaniaGroup/launcher/releases)

## Première partie

Pendant le téléchargement de Java 8 ou du client, la barre violette affiche le pourcentage, les Mo traités et la vitesse de téléchargement. Les fichiers déjà disponibles ne sont pas comptés dans la vitesse. Les composants déjà installés sont ignorés.

Ouvre le launcher et clique sur **Jouer**. Depuis la version 0.0.2, le launcher installe automatiquement les composants manquants et démarre le jeu. Garde une connexion Internet pendant la première installation. En cas d’interruption, clique à nouveau sur **Jouer** pour reprendre.

Le launcher détecte les versions compatibles de Java 8 x64 et installe si nécessaire un JRE Eclipse Temurin privé sous `%LOCALAPPDATA%\Sulvania\runtime`. Il ne change ni le PATH ni le Java par défaut de Windows.

Le dossier de jeu automatique est `%LOCALAPPDATA%\Sulvania\client`. Les fichiers officiels proviennent des serveurs de distribution de Minecraft et des bibliothèques. Le paquet **Sulvania-Install.zip** contient le correctif d’installation de Sulvania. Le launcher le télécharge et le vérifie lui-même. Tu n’as pas à le décompresser.

Si tu disposes déjà du client dans un autre dossier, indique son chemin dans les paramètres avant de jouer. Les dossiers **launcher** et **client** côte à côte sont détectés automatiquement. Pour revenir à l’installation automatique, vide le champ et enregistre. Utilise une licence Minecraft Java valide.

## Mises à jour

À l’ouverture, le launcher vérifie la dernière version stable publiée ici. Si une version plus récente est disponible, il contrôle la taille et l’empreinte SHA-256 fournies par GitHub et remplace son exécutable. La nouvelle version s’ouvre au prochain démarrage. La rubrique **À propos** affiche l’état de la vérification.

Les [correctifs du jeu](https://github.com/SulvaniaGroup/client/releases) restent séparés. Une indisponibilité de GitHub laisse la version locale utilisable. Les préférences sont conservées dans `%LOCALAPPDATA%\Sulvania\launcher.json`.
