Ce wiki à pour objet l'établissement de l'état des lieux du projet [Prototypage de la e poignée 433MHZ WIFI](https://github.com/AIREL46/SCAO/wiki/Prototypage-de-la-e-poign%C3%A9e-433MHZ-WIFI) conduit par [Baptiste Bouriau](https://www.baptistebouriau.fr/).

## Identification des fichiers.ino
[1] [e-p-wifi-v2.ino](https://github.com/AIREL46/SCAO/blob/master/wifi/arduino/e-p-wifi-v2/e-p-wifi-v2.ino) :
* Ce programme est une adaptation du programme [e-p-433-v2.ino](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-p-433-v2/e-p-433-v2.ino) il ne contient pas élément de la fonction IHM wifi.

[2] [IHM-wifi.ino](https://github.com/AIREL46/SCAO/blob/master/wifi/arduino/e-p-wifi-v2/IHM-wifi/IHM-wifi.ino) :
* Ce programme est une copie partielle du programme [e-p-433-v2.ino](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-p-433-v2/e-p-433-v2.ino), il ne contient pas d'élément de la fonction IHM wifi

[3] [IHM-wifi-serv.ino.ino](https://github.com/AIREL46/SCAO/blob/master/wifi/arduino/e-p-wifi-v2/IHM-wifi/IHM-wifi-serv.ino/IHM-wifi-serv.ino.ino) :
* Ce programme est une adaptation de l’exemple arduino : [« wifi web server LED blink »](https://www.arduino.cc/en/Tutorial/Wifi101SimpleWebServerWiFi).
* La bibliothèque <RTCZero.h> est ajoutée
* Il est complété de la saisie de DC, du choix du gabarit et de stsp
* il ne contient pas les fonctions de l'[e-p-433-v2.ino](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-p-433-v2/e-p-433-v2.ino).
## Les bibliothèques logicielles : 
* SPI : this library allows you to communicate with SPI (Serial Peripheral Interface) devices, with the Arduino as the master device. 
* WiFiNINA : this library allows you to use the Arduino MKR 1010 capabilities. 
* arduino_secrets.h
* RTCZero : allows to use the RTC functionalities for MKR1000.
## Tableau comparatif
Niv|Designation de la fonction | e-p-433-v2.ino | e-p-wifi-v2.ino | Lib1| Lib2 | Lib3
------------|------------|-------------|-------------|-------------|-------------|-------------
a|IHM wifi |vide|vide|||
b | IHM clavier|OK|modifié ||| 
c|Acquisition des températures T1 et T2 |OK| OK |    |   |
d|Mesures des tensions et calcul de ibat|OK|OK|   |    | 
e|Built In Test Equipment (BITE)|OK|OK|   |   | 
f|Transmission|OK| OK  |    |  |
••| Charger-Mini-USB ép=1.8|[SparkFun](https://www.sparkfun.com)|Achat| [PRT-10401](https://www.sparkfun.com/products/10401)|  3d  |  1 |
••|Rondelle isolante d=2.5 ep=1.3|[Bricovis](https://www.bricovis.fr/std/accueil.php)|Achat|   |  3e  |  1 |
••|Entretoise M2.5 X 4.8 - 6|[Bricovis](https://www.bricovis.fr/19std/accueil.php)|Achat|   |  3f  |  1 |
••|Plate-forme d'essais|[Blue Lab44](https://bluelab44.fr/)|IMP3D|[plateforme-essais.stl](https://github.com/AIREL46/SCAO/blob/master/Ping/openscad/plateforme-essais.stl)|  3g  |  1 |
••| Rondelle d=3 ep=0.5 |[Bricovis](https://www.bricovis.fr/std/accueil.php)| Achat |  | 3h | 1
••|Ecrou M2.5 - ep=1.6 |[Bricovis](https://www.bricovis.fr/std/accueil.php)|Achat|   |  3i  |  1 |
•| Lithium Ion Battery - 400mAh ép=5.6  | [Sparkfun](https://www.sparkfun.com) |Achat|[PRT-13851](https://www.sparkfun.com/products/13851 )|4|1
 •| Entretoise hexagonale M3X10 |[Bricovis](https://www.bricovis.fr/std/accueil.php)|Achat |  | 5 | 4
 •| Libre ||  |  | 6 | 
 •| thermomètre digital DS 18B 2O| [Conrad](http://www.conrad.fr) | Achat | [1123323 - 62](http://www.conrad.fr/ce/fr/product/1123323/CI-linaire-Capteur-de-temprature-Maxim-Integrated-DS18B20-Numrique-local-1-Wire-TO-92-3-1-pcs?queryFromSuggest=true) | 7 | 1
 •| Jupe |[Blue Lab44](https://bluelab44.fr/)| IMP3D | [jupe-433.stl](https://github.com/AIREL46/SCAO/blob/master/Ping/openscad/jupe-433.stl) | 8 | 1
 •| Entretoise M3X4.9-8-prof=4.6 |[Bricovis](https://www.bricovis.fr/std/accueil.php)| Achat |  | 9 | 4
 •| Vis à tête ronde fendue  M3-6 |[Bricovis](https://www.bricovis.fr/std/accueil.php)| Achat |  | 10 | 4
 •| Rondelle d=3 ep=0.5 |[Bricovis](https://www.bricovis.fr/std/accueil.php)| Achat |  | 11 | 4
 •| Isolateur ep=2 | [Blue Lab44](https://bluelab44.fr/)| IMP3D | [isolateur-433-v2.stl](https://github.com/AIREL46/SCAO/blob/master/Ping/openscad/isolateur-433-v2.stl) | 12 | 1
 •| Libre||  |  | 13 | 
 •| Vis à tête ronde fendue M3X6 |[Bricovis](https://www.bricovis.fr/std/accueil.php)| Achat |  | 14 | 4
 •| Entretoise M3X4.9-8-prof=4.6 |[Bricovis](https://www.bricovis.fr/std/accueil.php)| Achat |  | 15 | 4
 •| Entretoise de fixation ep=10| [Olivier](http://fablabo.net/wiki/Cahier_de_recettes) | [Usinage](http://fablabo.net/wiki/SCAO#Les_ateliers_de_prototypage) | [ent-fixation.dxf](https://github.com/AIREL46/SCAO/blob/master/Ping/LibreCAD/ent-fixation.dxf) | 16 | 1
 •| thermomètre digital DS 18B 2O| [Conrad](http://www.conrad.fr) | Achat | [1123323 - 62](http://www.conrad.fr/ce/fr/product/1123323/CI-linaire-Capteur-de-temprature-Maxim-Integrated-DS18B20-Numrique-local-1-Wire-TO-92-3-1-pcs?queryFromSuggest=true) | 17 | 1
 •| Vis à tête hexagonale creuse M4 - 4 (thermomètre digital) |[Bricovis](https://www.bricovis.fr/std/accueil.php)| Achat | [STHCPLA04/004NO](https://www.bricovis.fr/std/vis-sans-tete-empreinte-hexagonale-creuse-1.php#Grille) | 18 | 1
 •| Connexion "masse mécanique" |Magasin|  |  | 19 | 1
 •| Vis à tête hexagonale creuse M4 - 4 (masse mécanique) |[Bricovis](https://www.bricovis.fr/std/accueil.php)| Achat | [STHCPLA04/004NO](https://www.bricovis.fr/std/vis-sans-tete-empreinte-hexagonale-creuse-1.php#Grille) | 20 | 1
 •| Couvercle |  | Achat |  | 21 | 1

