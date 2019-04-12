# 2019
Les comptes rendus sont hebdomadaires, ils sont rédigés en regard de l'[emploi du temps](https://docs.google.com/spreadsheets/d/1TQuAG1ewuCHJlyscYGkUV8Z-z0TTrNZM7LpGFaUi7co/edit?ts=5ca1cdc5#gid=0).
## Semaine 14
Mise en place du poste de travail :
* Ubuntu 18.04 LTS :

Installation à partir d'une clé usb:
1. Télécharger l'iso de ubuntu 18.04.2 LTS: [UBUNTU 18.04.2 LTS](https://www.ubuntu.com/download/desktop)
2. Installer UNetbootin et suivre les étapes sur le site: [UNetbootin](https://unetbootin.github.io/)
3. Booter sur la clé usb (réglage dans le BIOS);
4. Installation de [Ubuntu](https://doc.ubuntu-fr.org/tutoriel/installer_ubuntu_avec_le_live_cd)
* Commandes linux : ls, cp, mv, mkdir, ... :

1. [Commande Ubuntu de base](https://doc.ubuntu-fr.org/tutoriel/console_commandes_de_base)
* Utilisation de rsync : paramétrer la sauvegarde automatique et journalière sur une clé USB
1. Programmer votre sauvegarde avec [rsync](https://doc.ubuntu-fr.org/tutoriel/sauvegarder_home_avec_rsync)
2. Planifier votre sauvegarde avec [gnome-schedule](https://doc.ubuntu-fr.org/gnome-schedule) 
* Installation de git
1. Ouvrir un terminal dans Ubuntu
2. Exécuter la commande [suivante](https://git-scm.com/download/linux) : sudo apt-get install git

* Clonage SCAO
1. Ouvrir un terminal
2. Lancer la commande suivante: "git clone https://github.com/AIREL46/SCAO.git"
* Création d’un répertoire de travail « wifi »
* Arduino IDE + connection d’une Arduino Uno

Pour l'installation de [Arduino IDE](https://www.arduino.cc/en/guide/linux)
1. Installation via le terminal: impossible de connecter l'arduino uno;
2. Installation via Logithèque Ubuntu: impossible de connecter l'arduino uno;
3. Solution trouvé, suivre les étapes sur le lien donné au dessus.

Connection d'une Arduino Uno:

1. Ouvrir Arduino IDE;
2. Trouver le sketch d'exemple "Blink": FICHIER->EXEMPLES->01.BASICS->Blink;
3. Dans le fenêtre qui s'ouvre, sélectionnez votre carte (Ici Arduino UNO): OUTILS->TYPE DE CARTE;
4. Choisissez le port série auquel est branché votre Arduino: OUTILS->PORT SERIE;
5. Pour mettre le sketch Blink dans votre Arduino, cliquez sur le bouton "TELEVERSER" en à gauche (on peut voir une flèche sur le bouton);
6. Une fois le téléversement fini vous devriez voir la LED jaune, avec un "L", clignoter.

* Installation de [Cura](https://ultimaker.com/en/products/ultimaker-cura-software/list) (Prendre la dernière version pour Linux)

Si le fihcier ne s'exécute pas:
1. Faites un clic droit puis dans "propriétés" sur le fichier que vous venez de télécharger
2. Aller dans permissions
3. Dans accès propriétaire remplacer "Lecture seule" par "Lecture et écriture"
4. Puis cocher la case en face "exécution:"
5. Fermer la fenêtre et lancer l'application Cura 
* Création d’un compte [GitHub](https://github.com/join?source=header)

## Semaine 15
* Comprendre les [Microcontroleurs](https://www.coursera.org/learn/microcontroleurs/)
  * Concernant le MOOC: faire en détail les exercices, le câblage sur la breadboard et les quiz.
* Arduino [Starter Kit](https://store.arduino.cc/genuino-starter-kit

Projet du livre fournie réalisés:
1. Projet n°2: Journal du vaisseau spatial;
2. Projet n°3: Love-o-Meter;
3. Projet n°4: Lampe d'ambiance;
4. Projet n°5: Indicateur d'humeur;
5. Projet n°6: Thérémine lumineux;
6. Projet n°7: Clavier Musical;
7. Projet n°8: Sablier numérique;
8. Projet n°11: Boule de cristal; 
* Installation d'[openscad](http://www.openscad.org/downloads.html)
* Réaliser en impression 3D la jupe de la e-pognée en modifiant le marquage : 433 est remplacé par wifi
  * Pour l'impression 3D: maîtriser le processus à partir d'openscad, cura et l'imprimante Ultimaker.