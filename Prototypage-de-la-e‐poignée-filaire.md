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
* Appliquer 3.3V en D5 → Allumage de la diode D1 verte → OK
* Appliquer 3.3V en D6 → Allumage de la diode D4 jaune → OK
* Appliquer 3.3V en D7 → Allumage de la diode D3 rouge → OK
* Appliquer 3.3V en A4 → Allumage de la diode D2 bleue → OK
##### Tests de la connectique Ethernet (Prise RJ45 câblée en T568B)
* 1 GND (blanc-orange) → OK
* 2 VCC → 3.3V (orange) → OK
* 3 GND (blanc-vert) → OK
* 4 Reset → Reset (bleu) → OK
* 5 5V → 5V (blanc-bleu) → OK
* 6 P230V → A6 (vert) → OK
* 7 itc → A5 (blanc-marron) → OK
* 8 cde relais  → A3 (marron) → OK

##### Tests de l'interface thermomêtre
* Vérifier la continuité entre le 2 de J1 et D3 → OK
* Mesurer entre le 2 et le 3 de J1 la présence d'une résistance de 4.7 Kohms  → 4.671 kohms
##### Tests du 5V
* Appliquer 5V 
* mesurer la tension sur A1 → 2.491 V (pour une valeur théorique de 2.5 V)
##### Tests du 3.3V
* Appliquer 3.3V 
* mesurer la tension sur A0 → 1.649 V (pour une valeur théorique de 1.65 V)
* mesurer la tension sur le 3 de J1. → 3.291 V (pour une valeur théorique de 3.3 V).
### Assemblage de la e-poignée filaire

![Assemblage de la e-poignée filaire - Crédit photo : Régis Leruste](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-filaire/e-p-filaire.JPG)

[Assemblage de la e-poignée filaire - Crédit photo : Régis Leruste](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-filaire/e-p-filaire.JPG)

Avant de tester l'assemblage, je fais la [Mise à niveau d'Ubuntu de la 20.04 LTS la 24.04 LTS](https://archive.fablabo.net/wiki/Atelier_logiciel#Mise_.C3.A0_niveau_d.27Ubuntu_de_la_version_20.04_LTS_.C3.A0_la_version_24.04_LTS) ainsi que l'installation des logiciels dont l'Arduino IDE sur l'ordinateur de l'atelier salon. Ensuite, je connecte la plateforme MKR wifi 1010 montée sur le shield. C'est là que je m'aperçois d'une erreur de ma part concernant l'orientation de la plateforme. Pour fonctionner correctement, elle nécessite une rotation de 180°. cette erreur devra être corrigée, par contre, les tests peuvent continuer en montant correctement la plateforme. L'étape suivante est le test du [thermomètre digital D18B20](https://arduino-france.site/ds18b20-arduino/). Avant d'effectuer le test, il convient de consulter [capture de la température](https://github.com/AIREL46/SCAO/wiki/Prototypage-de-la-e-poign%C3%A9e-433MHZ-V2#a-capture-de-la-temp%C3%A9rature-thermom%C3%A8tres-digitaux).
