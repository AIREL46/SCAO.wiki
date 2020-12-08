Les fiches d'anomalies (N°1 à 29) traitées depuis le 26/09/2012 se trouvent dans le [répertoire](https://github.com/AIREL46/SCAO/tree/master/Projet_SCAO/Anomalies).
# Fiche d'anomalie N°30 - Onduleur
## Matériel concerné : Ordinateur fixe [ASUS](https://fablabo.net/wiki/Atelier_logiciel#ASUS)
## Constat
Après en moyenne 15mn de fonctionnement, l'ordinateur est brutalement mis en état de "**shutdown**".
Indifféremment, cette anomalie apparaît sous Ubuntu 18.04 ou sous Windows XP.

## Diagnostic
Je fais appel à PAN (Presqu'île Assistance Numérique - Cyril Lefur)
* SpeedFan 4.52
* Specy

Constat : tout est Ok.
Je précise à Cyril que l'ordinateur est connecté à un onduleur.
Cyril m'indique qu'il connait plusieurs cas où l'onduleur est cause de problème et qu'il a été amené à les supprimer.

De retour à St Molf, je remets l'ordinateur sous tension sans l'onduleur, le fonctionnement est correct.

15 jours plus tard, l'ordinateur est toujours sous tension sans l'onduleur, le problème réapparait.
## Analyse
Je me penche sur le problème de l'onduleur EATON Ellipse ECO 650 :
* Je mesure la tension avant l'onduleur : 238VAC, après l'onduleur : 238VAC.
* date d'achat 06/07/2016 (à ce jour approximativement 4 ans)
* la notice indique, Average battery life: 4 years typical, depending on temperature and amount of discharge cycles.
* visiblement la batterie est en fin de vie, par contre, aucune indication d'un mauvais fonctionnement, en face avant, la led verte est allumée et indique OK.
* En cas de mauvais fonctionnement, une led rouge doit clignoter pour indiquer que la batterie doit être remplacée.
* J'ai essayé d'ouvrir le compartiment batterie, impossible ! La notice indique que la batterie doit être changée par un professionnel.
## Solution 1
* Changer la batterie.
* J'ai envoyé un message chez Conrad pour leur demander comment faut-il procéder ?
* le problème de l'onduleur reste à régler.
## Solution 2
* changement de :
  * l'alimentation par [SEASONIC CORE GOLD GC 500 80+ GOLD](https://www.materiel.net/produit/201905270029.html)
  * la carte mère par [ASUS PRIME H310M-R](https://www.materiel.net/produit/201906210065.html)
  * de la barrette mémoire par [GSKILL DDR4 16GB F4-2400C15S-16GIS](https://www.materiel.net/recherche/GSKILL%20DDR4%2016GB%20F4-2400C15S-16GIS/)
  * du processeur par [Intel Core i5 8400](https://www.materiel.net/produit/201708180033.html).
## Conclusions
* l'onduleur n'est pas la cause de la panne, sa batterie est à changer
* l'ordinateur fonctionne correctement mais il reste un doute (cause de la panne) entre l'alimentation et la carte mère équipée. La présomption est plus forte sur la carte mère que sur l'alimentation.
# Fiche d'anomalie N°31 - BIOS - UEFI
## Matériel concerné : Ordinateur portable [LDLC](https://fablabo.net/wiki/Atelier_logiciel#LDLC)
## Constat
L'ordinateur ne boot pas.
## Analyse
L'entrée dans le [BIOS setup utility](https://en.wikipedia.org/wiki/BIOS#Setup_utility) est possible par l'appui sur F2.
## Solution
1) Tout à fait par hasard, dans le [BIOS setup utility](https://en.wikipedia.org/wiki/BIOS#Setup_utility), à l'onglet boot, j'ai opté pour UEFI Boot Enabled. Sans que je comprenne pourquoi, le choix de cette fonction a permis de débloquer la situation. Ensuite, automatiquement, l'option est redevenue : UEFI Boot Disabled.

2) Le problème étant réapparu j'ai :
* retirer le disque HDD
* installer Ubuntu 20.04 LTS sur le disque SSD
* formater le disque HDD et le désigner pour la sauvegarde
* le problème résiduel est que ce disque n'est pas monté automatiquement
* la sauvegarde automatique n'est pas opérationnelle.
3) L'ordinateur fonctionne correctement. Le problème était donc uniquement lié au logiciel.
# Fiche d'anomalie N°32 - Microconrôleur MKR wifi 1010
[voir tuto](https://forum.arduino.cc/index.php?topic=574627.0)

[voir SPI](https://www.arduino.cc/en/reference/SPI)

[Arduino 101](https://www.arduino.cc/en/guide/arduino101)
## Matériel concerné
2 X plateforme MKR wifi 1010
## Constat
La plateforme MKR wifi 1010 n'exécute plus le programme de son firmware. En outre, le téléversement d'un nouveau programme fait l'objet d'une erreur : "No new serial port detected".

The MKR wifi 1010 platform no longer executes its firmware program. Additionally, there is an error when uploading a new program: "No new serial port detected".
* Les 2 MKR wifi 1010 sont hors service.
* La led verte est allumée normalement.
* Les 2 leds jaunes s'allument faiblement et simulent un phénomène de pompage.
* Téléverser un nouveau firmware est devenu impossible
* avec le 2ème MKR wifi 1010, le niveau sonore du bip est très faible.
## In-circuit Serial Programmer (ISP)
L'ISP permet de téléverser un nouveau bootloader dans la plateforme MKR wifi 1010.
Pour se faire, il faut réaliser le montage ci-dessous st de suivre le [tuto Arduino](https://www.arduino.cc/en/Tutorial/BuiltInExamples/ArduinoISP)
![ISP](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-p-wifi/isp.JPG)
![ISP](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-p-wifi/isp.png)

## Analyse
### Mesures des tensions continues
* Vusb = 4.88 V stable
* Vbat = 3.963 V stable
* V33 = 3.274 V stable
### Commandes via la console
* lsusb

Bus 001 Device 009: ID 2341:0054 Arduino SA 

**La commande détecte correctement le MKR wifi 1010.**
* dmesg

[ 2631.860787] usb 1-3: new full-speed USB device number 7 using xhci_hcd
[ 2632.010014] usb 1-3: New USB device found, idVendor=2341, idProduct=0054
[ 2632.010018] usb 1-3: New USB device strings: Mfr=1, Product=2, SerialNumber=0
[ 2632.010022] usb 1-3: Product: Arduino MKR WiFi 1010
[ 2632.010025] usb 1-3: Manufacturer: Arduino LLC

**La commande détecte correctement le MKR wifi 1010.**
* ls -l /dev/ttyACM0

crw-rw---- 1 airel dialout 166, 0 nov.  29 12:14 /dev/ttyACM0

**La commande détecte correctement le port utilisé par le MKR wifi 1010.**
* arduino-cli upload -p /dev/ttyACM0 --fqbn arduino:samd:mkrwifi1010 SCAO/Arduino/e-p-wifi

No new serial port detected.

**La commande ne permet pas le téléversement d'un nouveau firmware.**
### Historique de la panne
La panne est apparue à la suite de l'installation de 3 interfaces, chronologiquement :
* [Interface speaker le 09/08/2020](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-p-wifi/b_speaker.png)
* [Interface Celduc le 23/10/2020](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-r-wifi/int_celduc.png)
* [Interface P230V le 05/11/2020](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-r-wifi/interface_P230V.png).

Ces 3 interfaces ont été installées pour limiter le courant sur les entrées/sorties du MKR wifi 1010, ce courant ne doit pas dépasser 7 mA.
## Vérification des interfaces
### Interface speaker
![Interface speaker le 09/08/2020](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-p-wifi/b_speaker.png)
* Déconnecter la sortie D10 du microcontrôleur (extrémité de la résistance de 470 Ohms)
* insérer un milliampéremètre entre le collecteur du transistor et le 3.3V
* simuler le signal avec le 3.3V et mesurer le courant = 59 mA
* un léger grésillement est entendu en provenance du speaker
* l'interface est OK.
### Interface Celduc
![Interface Celduc le 23/10/2020](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-r-wifi/int_celduc.png)
* Déconnecter la sortie D18 du microcontrôleur (extrémité de la résistance de 4.7 KOhms)
* simuler le signal avec le 3.3V et insérer un milliampéremètre
* vérifier l'excitation du relais Celduc (led jaune du relais allumée)
* mesurer le courant = 0.00 mA (bizare !)
* l'interface est OK.
### Interface P230V
![Interface P230V le 05/11/2020](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-r-wifi/interface_P230V.png).
1) Isolation galvanique (Ohmètre) :

 * sortie chargeur + par rapport à la phase et par rapport au neutre -> les deux OK 
 * sortie chargeur - par rapport à la phase et par rapport au neutre -> les deux OK
 * sortie chargeur + par rapport aux 3 points du connecteur de sortie 3.3V, P230V et GND les 3 OK
 * sortie chargeur - par rapport aux 3 points du connecteur de sortie 3.3V, P230V et GND les 3 OK
2) vérification du câblage : OK

3) essais et mesures :

a) mesures à l'entrée de l'optocoupleur :
* tension sortie chargeur : 5.34 V
* courant débité par le chargeur : 18.46 mA
* tension aux bornes de la diode de l'optocoupleur : 1.202 V

b) mesures en sortie de l'optocoupleur :
* tension V33 : 3.275
* courant V33 (chargeur connecté) : 1.39 mA
* courant V33 (chargeur déconnecté) : 0.03 mA
* tension sur le collecteur du transistor avec le chargeur non connecté :
  * P230V non appliqué sur D11 : 1.606 V
  * P230V appliqué sur D11 : 2.628 V
* tension sur le collecteur du transistor avec le chargeur connecté :
  * P230V non appliqué sur D11 : 0.066 V
  * P230V appliqué sur D11 : 0.079 V.

4) conclusion : la présence de la tension 230 volts (P230V) est exprimée en logique négative par une tension proche de zéro.
## Solution
* remplacer les transistors par des optocoupleurs.
