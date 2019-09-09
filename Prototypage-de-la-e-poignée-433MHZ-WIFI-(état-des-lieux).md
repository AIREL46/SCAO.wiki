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
![Batterie LI-ON vide](https://github.com/AIREL46/SCAO/blob/master/wiki/bat-LI-ION-vide.png)