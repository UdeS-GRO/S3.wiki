L’environnement de programmation PlatformIO est un module des logiciels Visual Studio Code et ATOM qui intègre tous les éléments nécessaires à la programmation de l’arduino mega 2560. Visual Studio code est un éditeur de texte qui permet de travailler avec plusieurs langages de programmation sous plusieurs systèmes d’opération (Windows, Mac OSx, Linux, etc.). PlatformIO est un module qui s’intègre à ce logiciel pour créer un environnement de développement pour différentes cartes de développement tel que les cartes arduino. PlatformeIO sera votre environnement de travail. Le langage utilisé pour la programmation de l’arduino mega 2560 sera le C++, il est à noter que la programmation-objet ne sera toutefois pas abordée dans le cadre du projet.

# Installation PlatformIO - Ordinateur personnel

Cette sous-section présente l'installation de platformIO sur votre propre ordinateur. Dans ce guide nous présentons les instructions qui sont disponibles à l’adresse suivante : [https://platformio.org/install/ide?install=vscode](https://platformio.org/install/ide?install=vscode).

1. Télécharger l'application Visual Studio Code : [https://code.visualstudio.com/](https://code.visualstudio.com/).
2. Lancer l'application VSCode (accepter d'ouvrir l'application)
3. Ouvrir l'onglet "Extensions" dans la barre menu de VSCode, rechercher le module "platform-ide".
4. Sélectionner le module "platform-ide" et installez-le.
5. Lorsque l'installation est terminée, appuyer sur "Reload" pour redémarrer l'environnement de VSCode.
Voilà, PlatformIO est installé !

## Utilisation
Maintenant que platformIO est fonctionnel sur votre poste informatique, cette section vous présentera comment utiliser PlatformIO pour faire la [création d'un projet](https://github.com/UdeS-GRO/LibRobus/wiki/Environnement-de-d%C3%A9veloppement-logiciel-PlatformIO#cr%C3%A9ation-dun-projet) et [programmer votre Arduino](https://github.com/UdeS-GRO/LibRobus/wiki/Environnement-de-d%C3%A9veloppement-logiciel-PlatformIO#programmation-de-larduino-mega-2560). Un sommaire des [fonctionnalités de platformIO](https://github.com/UdeS-GRO/LibRobus/wiki/Environnement-de-d%C3%A9veloppement-logiciel-PlatformIO#fonctionnalit%C3%A9s-de-PlatformIO) est également présenté par la suite.

### Création d'un projet
1. Sélectionner l'icône "Home" dans la barre d'outils.
2. Sélectionner "New project" ainsi que le type de votre carte (Arduino 2560), puis créer le projet.
3. Ouvrir le fichier main.cpp qui ce situe dans le répertoire src et y ajouter ce texte :

### Utilisation la librairie libRobus
1. Télécharger la librairie [libS3GRO](https://github.com/UdeS-GRO/LibS3GRO)
2. Décompresser le fichier téléchargé
3. Copier le répertoire LibS3GRO dans le répertoire lib de votre projet (vous pouvez simplement faire un "drag and drop").
Voilà, vous pouvez vous référer à la section [librairie](https://github.com/UdeS-GRO/LibRobus/wiki/Librairie-libRobus) pour plus d'information sur les fonctions de la libraire.
