Pour construire un [ordinateur personnel](https://fr.wikipedia.org/wiki/Ordinateur_personnel), il est nécessaire d'en comprendre le fonctionnement global.
## Schéma synoptique d'un PC
![Schéma synoptique d'un PC](http://www.electronique-et-informatique.fr/Electronique-et-Informatique/Digit/Proc_ordi/Images/Schema_synoptique_d_un_Micro_ordinateur.GIF)
## Schéma synoptique de la carte mère
![Synoptique de la carte mère](https://langlade.pagesperso-orange.fr/presenter/technics/images/synoptic1.gif)

## Réparation de l'ordinateur ASUS
![Carte mère P5Q installée dans l'ordinateur ASUS](https://github.com/AIREL46/SCAO/blob/master/wiki/p5q.JPG)
### Comparaison entre la P5Q et la P5Q Pro
[Carte mère ASUS P5Q](https://www.asus.com/Motherboards/P5Q/)

[Carte mère ASUS P5Q Pro](https://www.asus.com/fr/Motherboards/P5Q_PRO/)

La comparaison des spécifications des 2 cartes mères :
* les radiateurs qui équipent les circuits périphériques sont de conception différente
* les 2 cartes semblent compatibles sur le plan fonctionnel
* les 2 cartes ont des dimensions différentes (facteur de forme), en pouces : 12X8.8 (P5Q) et 12X9.6 (P5Q Pro).

[Acheter la carte mère P5Q](https://www.ebay.fr/itm/ASUS-P5Q-Pro-Intel-P45-Mainboard-ATX-Sockel-775-6618/113167561891?hash=item1a594ff4a3:g:D5YAAOSwv5Nc3orS)

[Guide d’installation de la carte mère](https://www.asus.com/Motherboards/P5Q/HelpDesk_Manual/)

Finalement la carte mère P5Q est remplacée par la PTS73

[CARTE MERE IMEDIA PTS73 + INTEL CORE 2 QUAD Q6600 @ 4 X 2,40 GHZ + 4 GO DDR2](https://www.ebay.fr/itm/CARTE-MERE-IMEDIA-PTS73-INTEL-CORE-2-QUAD-Q6600-4-X-2-40-GHZ-4-GO-DDR2-/153649343875)
### Installer Windows XP sur un disque dur Sata
[installer-windows-xp](https://lecrabeinfo.net/comment-installer-windows-xp-cd-cle-usb-disque-sata-ahci.html#installer-windows-xp-avec-le-mode-ahci)
#### Activer le mode AHCI
* Appuyer sur le bouton poussoir de mise en route de l'ordinateur
* Appuyer sur la touche **F2 **pour entrer dans le **BIOS**
* Se déplacer sur Integrated peripherals et valider
* Choisir MCP storage configuration [Press enter]
* Choisir SATA Operation Mode [AHCI].
#### Installer Windows XP avec le mode AHCI
* Intégrer les drivers SATA dans Windows XP
* Extraire l’ISO ou le CD de Windows XP
Créer un nouveau répertoire winxp et copier dedans le contenu du CDROM.
* Télécharger les drivers SATA
Asus PTS73 Packard Bell Stingray Socket LGA775 Core 2 Quad Motherboard
## L'achat des composants
### Materiels.net
[Materiel.net](https://secure.materiel.net/Cart)

[Manuel d'utilisation de la carte mère Asus PRIME_H270-PLUS ](https://dlcdnets.asus.com/pub/ASUS/mb/LGA1151/PRIME_H270-PLUS/F12007_PRIME_H270-PLUS_UM_WEB.pdf)
### 19-inch rack
[19-inch rack](https://en.wikipedia.org/wiki/19-inch_rack)

[Rack 19 pouces](https://fr.wikipedia.org/wiki/Rack_19_pouces)
### Radio spares
[Baie informatique pour serveur](https://fr.rs-online.com/web/p/baies-informatiques-pour-serveur/8020336/)
### Conrad
[Conrad](https://www.conrad.fr/panier)
### [Gigamedia](https://www.gigamedia.net/#)

Questions envoyées chez Conrad :
* 1) Les tablettes (plaques de sol) Intellinet sont montées et fixées en face avant. Sont-elles maintenues latéralement ? Quels sont les accessoires fournis ?
* 2) Concernant le boîtier mural 19" Digitus, quel est le contenu du kit d'installation ? et existe-t-il un guide utilisateur ?
* 3) Est-il possible d'être contacté par un technicien ?

[Documentation Digitus](https://www.digitus.info/en/products/network-and-server-racks/wall-mount-cabinets/mounted-wall-mouting-cabinets/dn-19-12-u/)

[intellinetsolutions.com](https://intellinetsolutions.com/racks-cabinets-and-accessories.html)
### Front panel
Le front panel a pour objet de mettre à disposition de l'utilisateur : 
* 2 boutons poussoir (ON/OFF et reset), 2 leds (témoin de mise sous tension et accès au disque dur) inclus dans le "front panel connectors"
* 2 embases USB complémentaires inclus dans le "front panel USB ports"
* 1 embase firewire
* des connecteurs audio.

 Ces accessoires sont généralement compris avec la fourniture du boîtier, par exemple [Antec-sonata-solo-white](http://www.manualsdir.com/manuals/46555/antec-sonata-solo-white.html?page=3).

Cette fonction "front panel" se concrétise par des sous-ensembles séparés :
* Front panel connectors
* Front panel USB ports
* et autres front panel pour le fire wire, audio, etc...

Ces sous-ensembles sont connectés à des embases spécifiques de la carte mère. Il est donc essentiel de vérifier au préalable la compatibilté de leur connectique.
#### Front panel connectors
Pour réaliser cette fonction la compatibilité de la connectique des connecteurs vis à vis de l'embase de la carte mère est essentiel. Pour cette raison l'approvisionnement du câble ci-dessous me semble adéquat :

[Nanoxia Front-Panel Extension, 30 cm, Single Sleeves](https://www.quietpc.com/na-front-panel-ss)

Par contre :
* la nature des câbles supplémentaires (vers le pupitre) n'est pas critique puisqu'ils ne véhiculent que des courants continus.
* l'approvisionnement des composants (boutons poussoir, leds) peut se faire librement en prêtant attention au courant traversé par les leds.( voir le [Lien fablabo](https://fablabo.net/wiki/Atelier_logiciel#How_to_connect_Front_Panel_Connectors_to_the_Motherboard)).
#### Front panel USB ports
Dans ce cas la connectique et la nature du câble sont essentiels car le flux d'informations circule à grande vitesse.
[Front panel USB ports](https://i-tec.cz/fr/produkt/u3extend-4/#detail)
## Guide d'installation
Le [Guide de montage PC, Monter soi-même son PC](https://www.config-gamer.fr/les-guides/guide-installation/guide-de-montage-pc-monter-soi-meme-son-pc.html)
## Comment monter votre propre PC
[tuto comment monter votre propre PC](https://www.config-gamer.fr/Videos/%E2%96%BA-Tuto-Comment-monter-votre-propre-PC.html)