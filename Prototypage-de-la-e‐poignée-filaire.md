# Prototypage de la e-poignée filaire
## Objet
Dans le cadre du projet d'invention du Système de Cuisson Intelligente (SCI), l'objet du prototypage de la e-poignée filaire est la finalisation du prototype.
## Constitution
Elle reprend les éléments constitutifs du [Dossier de modification de la e-p-wifi](https://github.com/AIREL46/SCAO/wiki/Dossier-de-modification-de-la-e-p-wifi) en abandonnant la fonction de communication wifi ainsi que la batterie LI-ON.
## Plan d'actions :
* Refaire le circuit imprimé "Shield du MKR wifi 1010" en supprimant la batterie LI-ON et en intégrant l'interface de communication filaire (précédemmment monté sur un shield en empilement de celui du MKR wifi 1010). Voir également à la suppression des deux micro-switchs, du bouton poussoir et de l'interrupteur de mise en route.
* Installer le top.
* Refaire les pièces produites en impression 3D avec finition peinture et laque.
### Refaire le circuit imprimé "Shield du MKR wifi 1010"
La réalisation est confiée à Atexa Electronique atexa@wanadoo.fr, le dossier qui accompagne est constitué de : 
#### Le schéma électrique ci-dessous :

![Schéma electrique du shield mkr_wifi_1010](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-filaire/e-p-wifi.png)

[schema_electrique_shield_mkr_wifi_1010.png](SCAO/kicad/e-p-filaire/schema_electrique_shield_mkr_wifi_1010.png)

#### Une esquisse du CI qui indique ses dimensions ainsi que l'implantation des principaux composants :

![Esquisse du CI](https://github.com/AIREL46/SCAO/blob/master/Ping/LibreCAD/MKR1010-shield.png)

Cette esquise est réalisée à partir des fichiers suivants :
  * [La datasheet du MKR wifi 1010](https://docs.arduino.cc/resources/datasheets/ABX00023-datasheet.pdf), cette datasheet est donnée ici pour information. les schémas mécaniques des pages 10 et 11 ne sont pas fiables (manque de précision des dimensions) et je préfère garder et compléter les schémas mis en place initialement par mes soins.
  * <code>SCAO/Ping/LibreCAD/MKR1010.dxf</code>
  * <code>SCAO/Ping/LibreCAD/MKR1010-shield.dxf</code>
  * <code>SCAO/kicad/e-p-wifi-shield/e-p-wifi.kicad_pro</code>

#### une nomemclature :

![Nomemclature](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-filaire/nono_shield_mkr_wifi_1010_filaire.png)

[Nomemclature](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-filaire/nono_shield_mkr_wifi_1010_filaire.png)

#### L'interface speaker

![Interface speaker](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-p-wifi/b_speaker.png)
[Interface speaker](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-p-wifi/b_speaker.png)

### Réalisation et test du Shield du MKR wifi 1010
#### Réalisation par Atexa électronique
![Crédit photo : Régis Leruste - Shield du MKR wifi 1010 - Version filaire](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-filaire/shield_mkr_wifi_1010.JPG)

[Crédit photo : Régis Leruste - Shield du MKR wifi 1010 - Version filaire](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-filaire/shield_mkr_wifi_1010.JPG)

#### Tests du circuit nu :
##### Tests des leds :
* Appliquer 3.3V en D5 -> Allumage de la diode D1 verte
* Appliquer 3.3V en D6 -> Allumage de la diode D4 jaune
* Appliquer 3.3V en D7 -> Allumage de la diode D3 rouge
* Appliquer 3.3V en A4 -> Allumage de la diode D2 bleue
##### Tests de la connectique Ethernet
* itc en 7 -> A5
* cde relais en 8 -> A3
* P230V en 6 -> A6
* 5V en 5 -> 5V
* Reset en 4 -> Reset
* GND en 3 -> 
* VCC en 2 -> 3.3V
* GND en 1
##### Tests de l'interface thermomêtre
* Vérifier la continuité entre le 2 de J1 et D3
* Mesurer entre le 2 et le 3 de J1 la présence d'une résistance de 4.7 Kohms
##### Tests du 5V
* Appliquer 5V
* mesurer la tension sur A1
##### Tests du 3.3V
* Appliquer 3.3V
* mesurer la tension sur A0
* mesurer la tension sur le 3 de J1.
