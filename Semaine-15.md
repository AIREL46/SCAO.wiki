* Comprendre les [Microcontroleurs](https://www.coursera.org/learn/microcontroleurs/)
  * Concernant le MOOC: faire en détail les exercices, le câblage sur la breadboard et les quiz.
* Arduino [Starter Kit](https://store.arduino.cc/genuino-starter-kit)

Projet du livre réalisés:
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
* Git étapes:
1. Fork projet sur GitHub
2. git config --global user.name "Baptiste Bouriau"
3. git config --global user.email "bouriau.compte@gmail.com"
4. git clone https://github.com/BouriauB/SCAO
5. git remote add upstream https://github.com/AIREL46/SCAO

Récupération de nouveaux changements via AIREL46/SCAO:
1. git fetch upstream
2. git merge upstream/master origin/master #(merge de AIREL46/SCAO vers le repository local)

Récupération de nouveaux changements via BouriauB/SCAO:
1. git fetch origin
2. git merge origin/master

Modification ou création de nouveaux fichiers:
1. git add fichier/dossier
2. git commit -a -m "raison du commit"
3. git push origin master
4. (pull request sur github)

---
1. Acceptation du pull request sur GitHub
2. git fetch origin master
3. git merge origin/master

![Schéma-git](https://user-images.githubusercontent.com/47318623/56029889-c6a96080-5d1b-11e9-8510-bfcb9a41da8b.png)