# Préliminaire

Le présent [wiki](https://fr.wikipedia.org/wiki/Wiki) est rédigé par [Baptiste BOURIAU](https://www.baptistebouriau.fr/) et vérifié par [Régis LERUSTE](http://fablabo.net/wiki/Utilisateur:LERUSTE_REGIS). Il est publié sur le site [GitHub](https://fr.wikipedia.org/wiki/GitHub) sous [licence Creative Commons](https://fr.wikipedia.org/wiki/Licence_Creative_Commons) **CC-BY** représenté par le symbole ci-dessous :

![](https://upload.wikimedia.org/wikipedia/commons/thumb/1/16/CC-BY_icon.svg/88px-CC-BY_icon.svg.png)

**N.B.** (**CC-BY** - extrait de wikipédia) : _"l'œuvre peut être librement utilisée, à la condition de l'attribuer à l'auteur en citant son nom. Cela ne signifie pas que l'auteur est en accord avec l'utilisation qui est fait de ses œuvres."_ 

Ici sera détaillé et explicité toutes les différences par rapport à la [[e-poignée 433MHZ V2| Prototypage de la e poignée 433MHZ V2]].

# Objet

La e poignée 433MHZ WIFI est la version sans fil de la [[e poignée 433MHZ V2| Prototypage de la e poignée 433MHZ V2]]. Elle reprend les même principes et est pilotée via une application mobile.

# Description physique

![Assemblage de la e-p-433-wifi](https://github.com/AIREL46/SCAO/blob/master/Ping/openscad/Assemblage_f_wifi.png)

La e-p-433-wifi communique avec le e-rupteur par radio et avec un smartphone par wifi. Elle est équipé de 2 thermomètres digitaux, une batterie Li-ion 1200mA/h, d'un microcontrôleur Arduino MKR wifi 1010 et un émetteur 433 MHZ. Les composants électroniques sont regroupés sur une breadboard Arduino.

# Nomenclature

Fait référence à la [[Description physique| Prototypage de la e poignée 433MHZ V2]] de la "e-poignée 433MHZ V2".

Seule les pièces changeantes seront répertoriée sur cette page.

Niv|Designation | Founisseur | Type | Reference| Rep | Qty
------------|------------|-------------|-------------|-------------|-------------|-------------
•| Vis à tête hexagonale M3 X 6 | [Bricovis](https://www.bricovis.fr/std/accueil.php) | Achat | [TH03/006A2](https://www.bricovis.fr/std/vis-tete-cylindrique-7.php#Grille) | 1 | 4 |
•| MKR WiFi 1010 | [Arduino](https://store.arduino.cc/) |Achat|[Arduino MKR WiFi 1010](https://store.arduino.cc/mkr-wifi-1010)| 3a | 1 |
•| Breadboard   | []() |Achat|[]()| 3b | 1 |
••|Plate-forme d'essais wifi|[Blue Lab44](https://bluelab44.fr/)|IMP3D|[plateforme-essais-wifi.stl](https://github.com/AIREL46/SCAO/blob/master/Ping/openscad/plateforme-essais-wifi.stl)|  3c  |  1 |
•| Vis à tête Hexagonale M2x20  | []() |Achat|[]()| 3d | 4 |
•| Entretoise plastique 10mm   | []() |Magasin|[]()| 3e | 4 |
•| Écrou plastique 4mm   | []() |Achat|[]()| 3f | 4 |
•| LiPo 3.7 V 1000 mAh   | [Conrad](https://www.conrad.fr/) |Achat|[209254](https://www.conrad.fr/p/pack-daccus-de-modelisme-lipo-37-v-1000-mah-conrad-energy-209254-10-c-fiche-bec-femelle-209254?searchSuggest=product&searchTerm=209254&searchType=suggest)| 4 | 1 |
•| Entretoise hexagonale M3X10 | [Bricovis](https://www.bricovis.fr/std/accueil.php) | Achat |  | 5 | 4 |
•| Thermomètre digital   | []() |Achat|[DS18B20]()| 7 | 1 |
•| Jupe |[Blue Lab44](https://bluelab44.fr/)| IMP3D | [jupe_wifi.stl](https://github.com/AIREL46/SCAO/blob/master/Ping/openscad/jupe_wifi.stl) | 8 | 1 |
 •| Entretoise M3X4.9-8-prof=4.6 | [Bricovis](https://www.bricovis.fr/std/accueil.php) | Achat |  | 9 | 4 |
 •| Vis à tête ronde fendue  M3-6 | [Bricovis](https://www.bricovis.fr/std/accueil.php) | Achat |  | 10 | 4 |
 •| Rondelle d=3 ep=0.5 | [Bricovis](https://www.bricovis.fr/std/accueil.php)| Achat |  | 11 | 4 |
 •| Isolateur ep=2 | [Blue Lab44](https://bluelab44.fr/)| IMP3D | [isolateur-433-v2.stl](https://github.com/AIREL46/SCAO/blob/master/Ping/openscad/isolateur-433-v2.stl) | 12 | 1 |
 •| Libre||  |  | 13 | |
 •| Vis à tête ronde fendue M3X6 | [Bricovis](https://www.bricovis.fr/std/accueil.php) | Achat |  | 14 | 4 |
 •| Entretoise M3X4.9-8-prof=4.6 | [Bricovis](https://www.bricovis.fr/std/accueil.php) | Achat |  | 15 | 4 |
 •| Entretoise de fixation ep=10| [Olivier](http://fablabo.net/wiki/Cahier_de_recettes) | [Usinage](http://fablabo.net/wiki/SCAO#Les_ateliers_de_prototypage) | [ent-fixation.dxf](https://github.com/AIREL46/SCAO/blob/master/Ping/LibreCAD/ent-fixation.dxf) | 16 | 1 |
 •| thermomètre digital DS 18B 2O| [Conrad](http://www.conrad.fr) | Achat | [1123323 - 62](http://www.conrad.fr/ce/fr/product/1123323/CI-linaire-Capteur-de-temprature-Maxim-Integrated-DS18B20-Numrique-local-1-Wire-TO-92-3-1-pcs?queryFromSuggest=true) | 17 | 1 |
 •| Vis à tête hexagonale creuse M4 - 4 (thermomètre digital) | [Bricovis](https://www.bricovis.fr/std/accueil.php)| Achat | [STHCPLA04/004NO](https://www.bricovis.fr/std/vis-sans-tete-empreinte-hexagonale-creuse-1.php#Grille) | 18 | 1 |
 •| Connexion "masse mécanique" | Magasin|  |  | 19 | 1 |
 •| Vis à tête hexagonale creuse M4 - 4 (masse mécanique) | [Bricovis](https://www.bricovis.fr/std/accueil.php) | Achat | [STHCPLA04/004NO](https://www.bricovis.fr/std/vis-sans-tete-empreinte-hexagonale-creuse-1.php#Grille) | 20 | 1 |
 •| Couvercle |  | Achat |  | 21 | 1 |



# Description fonctionnelle

![Schéma fonctionnel de la e-p-433-wifi](https://github.com/AIREL46/SCAO/blob/master/wifi/inkscape/e-p-433-wifi.png)

La e-p-433-wifi reprend la fonction de base de la e-p-433-v2 avec, en plus, une fonction wifi, le but étant d'améliorer l'IHM et de communiquer avec la poignée à distance grâce à son smartphone.

# Description matériel

## A) [Constitution du couvercle [19]](https://github.com/AIREL46/SCAO/wiki/Prototypage-de-la-e-poignée-433MHZ-V2)

## B) [Entretoise de fixation [16]](https://github.com/AIREL46/SCAO/wiki/Prototypage-de-la-e-poignée-433MHZ-V2)

## C) [Thermomètres digitaux [17] et [7]](https://github.com/AIREL46/SCAO/wiki/Prototypage-de-la-e-poignée-433MHZ-V2)

## D) La jupe

#### Objet

La jupe habille la partie inférieur de ma e-p-433-wifi. Elle garde les mêmes caractéristiques que celle de la e-p-433-v2.

#### Spécificité

La jupe n’accueille pas la batterie sur son niveau supérieur. La batterie se trouve sur la plate-forme d'essai, de plus l'inscription "433"a été modifié par "WIFI".

#### Modélisation 3D

![Modélisation 3D](https://user-images.githubusercontent.com/47318623/58181634-70c9c000-7cac-11e9-9ef9-1d51465d173d.png)

#### Réalisation

Elle est réalisée à partir d'un fichier .stl disponible dans la nomenclature, en impression 3D au [BlueLab44](https://github.com/AIREL46/SCAO/blob/master/wifi/kicad/schema_electrique_e-p-433-wifi.png)

## E) [L'isolateur [12]](https://github.com/AIREL46/SCAO/wiki/Prototypage-de-la-e-poignée-433MHZ-V2)

## F) Batterie Li-ion

#### Objet
La batterie [B00J2QET64](https://www.amazon.com/Battery-Packs-Lithium-Polymer-1200mAh/dp/B00J2QET64) répond au principe de "[Lithium-ion battery](https://en.wikipedia.org/wiki/Lithium_polymer_battery)" en français "[accumulateurs lithium-ion-polymère](https://fr.wikipedia.org/wiki/Accumulateur_lithium#Accumulateur_lithium-ion_polym%C3%A8re_(Li-Po))" décrit sur le site Wikipédia

Son utilisation nécessite  un chargeur adapté comme sur le [MKR WiFi 1010](https://store.arduino.cc/mkr-wifi-1010).

![batterie_li-ion](https://user-images.githubusercontent.com/47318623/59257576-82144580-8c36-11e9-9b31-a2e7cfc0a8f7.png)


## G) Plate-forme d'essais équipée e-p-433-wifi [3]

#### Objet
 L'objet de la plate-forme d'essais équipée e-p-433-wifi [3] est de grouper touts les composants électroniques à l’exception du thermomètre digital [17]. 

#### Modélisation 2D
Le cadre bleu désigne l'emplacement de la breadboard, le vert celui du MKR WiFi 1010 et le rouge l'emplacement de la batterie.

![Modélisation 2D](https://github.com/AIREL46/SCAO/blob/master/Ping/LibreCAD/plateforme-essais-wifi.png)

#### Modélisation 3D
![Modélisation 3D](https://github.com/AIREL46/SCAO/blob/master/Ping/openscad/plateforme-essais-wifi.png)

#### Réalisation
La plate-forme est d'abord dimensionner et dessiné sur papier ensuite l'on vient la réaliser un plan en 2D de la pièce sur LibreCAD. La réalisation 3D se fait sur OpenSCAD qui par sur la base du fichier 2D. Pour l'impression l'on récupère le fichier .stl généré par OpenSCAD pour l'ouvrir dans CURA et lancer l'impression.

### Schéma électrique

![schéma électrique e-p-433-wifi](https://github.com/AIREL46/SCAO/blob/master/wifi/kicad/schema_electrique_e-p-433-wifi.png)

## H) Arduino [MKR WiFi 1010](https://store.arduino.cc/mkr-wifi-1010)

### Introduction

Le MKR WIFI 1010 est une amélioration significative du MKR 1000 WIFI. Il est équipé d'un module ESP32 fabriqué par U-BLOX. Cette carte a pour objectif d’accélérer et de simplifier le prototypage des applications IoT basées sur le WiFi grâce à la flexibilité du module ESP32 et à sa faible consommation d’énergie.

![mkr_wifi_1010](https://user-images.githubusercontent.com/47318623/59258160-b3d9dc00-8c37-11e9-8744-bbab05791971.png)

### Description

Le MKR WiFi 1010 inclut une puissance de calcul de 32 bits et une mémoire flash de 256 Kb. Il possède de nombreuses entrées/sorties mais aussi un réseau WiFi sécurisé.

Son port USB est utilisé pour alimenter la carte. Il possède un circuit de charge Li-Po qui permet à l'Arduino MKR WiFi 1010 de fonctionner avec une alimentation par batterie. Pour recharger la batterie il suffit d'utiliser une alimentation de 5 Volts. De plus le passage d'une source à l'autre est automatiquement gérer par le microcontrôleur.

Le MKR WiFi 1010 fonctionne à 3,3 Volts. La tension maximale supportés par les entrées/sorties est de 3,3 Volts. Une tension supérieur sur n'importe qu'elle des E/S peut endommager la carte.

### Spécifications importantes

|  Microcontrôleur| MCU ARM SAMD21 Cortex-M0 + 32 bits basse consommation  |
|---|---|
|  Batterie prise en charge (*) | Li-Po Single Cell, 3.7V, 700mAh minimum  |
|  Tension de fonctionnement du circuit | 3,3V  |
|  Broches d'E / S numériques | 8  |
|  Pins PWM | 12 (0, 1, 2, 3, 4, 5, 6, 7, 8, 10, A3 - ou 18 -, A4 ou 19)  |
|  Connectivité | Wifi  |
|  Broches d'entrée analogiques | 7 (ADC 8/10/12 bit)  |
|  Mémoire flash | 	256 Ko  |
|  SRAM | 32 Ko  |
|  Vitesse de l'horloge | 	32,768 kHz (RTC), 48 MHz  |

### [PinOut](https://www.henschke-geraetebau.de/dr/pic/MKR_WiFi_1010_Pinout.jpg)

![PinOut du MKR WiFi 1010](https://user-images.githubusercontent.com/47318623/58159942-c6d33f00-7c7d-11e9-9275-698b8d6d5943.png)

### Schéma fonctionnel

![mkr_wifi_1010_inkscape](https://user-images.githubusercontent.com/47318623/59258684-b6890100-8c38-11e9-81ef-2eee389197ec.png)

Le MKR WiFi 1010 regroupe un certain nombre de fonction. Si l'on décompose la plate-forme, on y trouve un microcontrôleur, un module WiFi, une partie alimentation avec plusieurs éléments, un système de sécurité et une partie Reset avec un bouton poussoir.

Le microcontrôleur de MKR WiFi 1010 est un [D21G18](https://www.microchip.com/wwwproducts/en/ATsamd21g18) de chez [Atmel](https://fr.wikipedia.org/wiki/Atmel). Il possède un processeur allant jusqu'à 48 MHz, une SRAM de 32 Kb et une mémoire flash de 256 Kb. Il fonctionne avec une alimentation de 1.63 V à 3.63 V.

Pour le WiFi le MKR WiFi 1010 est équipé du modèle [NINA-W102](https://www.u-blox.com/en/product/nina-w10-series) de chez [u-blox](https://www.u-blox.com/en). Il prend en charge le wifi, il est conforme à la norme IEEE 802.11 b/g/n et fonctionnent sur une bande unique de 2.4 GHz.

Pour la partie alimentation le MKR WiFi 1010 possède un port USB supportant une alimentation de 5 Volts et port permettant d'accueillir une batterie Li-Po de 3.7V de 700 mAh minimum. Il possède aussi un charger de batterie [BQ24195C](http://www.ti.com/product/BQ24195?keyMatch=BQ24195C&tisearch=Search-EN-Everything) de chez [Texas Instrument](http://www.ti.com/).

Le MKR WiFi 1010 est aussi équipée d'une puce [ECC508](https://www.microchip.com/wwwproducts/en/ATECC508A). Elle intègre le protocole de sécurité ECDH (Elliptic Curve Diffie Hellman), une méthode ultra-sécurisée pour fournir un accord de clé pour le cryptage / décryptage, ainsi que l'authentification par signature ECDSA pour le marché de l'Internet des objets (IoT). 

# Description logicielle

//TODO

# Mesures

//TODO
