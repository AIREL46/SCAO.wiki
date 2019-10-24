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
Les bibliothèques logicielles doivent être compatibles au monde de l'Arduino. Il convient de faire attention car sous le même nom, il en existe plusieures. Si une bibliothèque n'est pas la bonne, lors de la phase de vérification, le compilateur génère une erreur.
* ArduinoLowPower https://github.com/arduino-libraries/ArduinoLowPower.git
* arduino_secrets.h
* Chrono
* digitalWriteFast :
  * https://github.com/watterott/Arduino-Libs.git
  * ce clonage va installer plusieures bibliothèques logicielles sous le répertoire Arduino-Libs
  * il convient de créer un répertoire digitalWriteFast puis avec la commande mv de déplacer le contenu de Arduino-Libs/digitalWriteFast
* OneWire
* RTCZero : allows to use the RTC functionalities for MKR1000
* Time (TimeLib.h)
* SPI : this library allows you to communicate with SPI (Serial Peripheral Interface) devices, with the Arduino as the master device.
* VirtualWire :
  * sudo git clone https://github.com/sparkfun/RF_Links.git
  * ce clonage va générer des répertoires intermédiaires qu'il convient de supprimer
* WiFiNINA : this library allows you to use the Arduino MKR 1010 capabilities.
## Tableau comparatif
Niv|Designation de la fonction | e-p-433-v2.ino | e-p-wifi-v2.ino | Remarque
------------|------------|-------------|-------------|-------------
a|IHM wifi |vide|vide|
b | IHM clavier|OK|modifié | 
c|Acquisition des températures T1 et T2 |OK| OK |    
d|Mesures des tensions et calcul de ibat|OK|OK|    
e|Built In Test Equipment (BITE)|OK|OK|    
f|Transmission|OK| OK  |    
g| Horodatage et chronomètre| ||   
g-a|Horodatage|OK| Inhibé  |   
g-b|chronomètre|OK|  OK |   
h|Bilan énergétique de la batterie|OK|  OK  |  
i| Calcul |Vide| Vide |   
j|Visualisation du contenu des échantillons|OK| Modifié  |    
k| Mode sleep  | OK|Modifié|

## Battery LI-ON vide
Dans le but de mesurer le courant ibat, le schéma électrique initial prévoit une résistance de 1 Ohm montée en série entre le + de la batterie et l'entrée correspondante sur l'embase du microcontrôleur MKR wifi 1010. Hors l'expérience a montré que la présence de cette résistance est incompatible avec le fonctionnement du chargeur (BQ24195L) embarqué dans le microcontrôleur. De ce fait cette résistance est supprimée.

L'inconvénient de ce mauvais montage est que la batterie n'a fait que se décharger jusqu'à passer en dessous de la tension de cut-off. Une mesure avec le multimètre affiche une tension nulle.

Conclusion, après avoir supprimé la résistance, le chargeur n'a pas fonctionné car il n'est pas prévu pour gérer ce genre de situation. [En effet ce type de batterie ne tolère pas la décharge compléte](https://www.masolise.com/PBFAQ.asp?Question=J%27ai+compl%E8tement+vid%E9+ma+batterie+moto+en+ayant+laiss%E9+allum%E9+mes+feux+est%2Delle+morte+%3F&ItmID=215220). Voici
[une ébauche de solution](https://www.masolise.com/PBFAQ.asp?Question=J%27ai+compl%E8tement+vid%E9+ma+batterie+moto+en+ayant+laiss%E9+allum%E9+mes+feux+est%2Delle+morte+%3F&ItmID=215220), mais par précaution, je m'oriente vers une charge lente selon le schéma ci-dessous :
![Batterie LI-ON vide](https://github.com/AIREL46/SCAO/blob/master/wiki/bat-LI-ION-vide.png)
Ce montage utilise un chargeur de marque Apple, une résistance de 10 Ohms et un multimètre qui réalise la mesure de la tension continue aux bornes de la batterie. La résistance permet de limiter le courant, elle est calculée avec l'hypotèse que la batterie est en court-circuit (le pire des cas) et en respectant le courant maximal que le chargeur peut débité, ce qui donne :

<code>ibat = 5/0.5 = 10 Ohms</code>

Deux minutes après la mise sous tension, la valeur de Vbat atteint 3.232 Volts, 30 minutes plus tard, elle est de 3.417 Volts.

Ensuite, la batterie est reconnectée au microcontrôleur et le chargeur de ce dernier continue la charge normalement.
## Câblage sur la breadboard
![breadboard](https://github.com/AIREL46/SCAO/blob/master/Ping/LibreCAD/breadboard.png)
## SCI
![SCI](https://github.com/AIREL46/SCAO/blob/master/wiki/sci.png)
## MKR WIFI 1010
### Modélisation 2D
![MKR wifi 1010 2D](https://github.com/AIREL46/SCAO/blob/master/Ping/LibreCAD/MKR1010.png)
### Modélisation 3D
![MKR wifi 1010 3D](https://github.com/AIREL46/SCAO/blob/master/Ping/openscad/MKR1010.png)