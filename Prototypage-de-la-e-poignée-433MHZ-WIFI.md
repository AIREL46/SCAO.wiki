Le présent [wiki](https://fr.wikipedia.org/wiki/Wiki) rédigé par [Baptiste BOURIAU](https://www.baptistebouriau.fr/) est publié sur le site [GitHub](https://fr.wikipedia.org/wiki/GitHub) et est vérifié par [Régis LERUSTE](http://fablabo.net/wiki/Utilisateur:LERUSTE_REGIS) sous [licence Creative Commons](https://fr.wikipedia.org/wiki/Licence_Creative_Commons) **CC-BY** représenté par le symbole ci-dessous :

![](https://upload.wikimedia.org/wikipedia/commons/thumb/1/16/CC-BY_icon.svg/88px-CC-BY_icon.svg.png)

**N.B.** (**CC-BY** - extrait de wikipédia) : _"l'œuvre peut être librement utilisée, à la condition de l'attribuer à l'auteur en citant son nom. Cela ne signifie pas que l'auteur est en accord avec l'utilisation qui est fait de ses œuvres."_ 

# Objet

La e poignée 433MHZ WIFI est la version sans fil de la [[e poignée 433MHZ V2| Prototypage de la e poignée 433MHZ V2]] et devra être pilotée via une application mobile. Elle reprend donc les même principes.

Ici sera détaillé et explicité toutes les différences par rapport à la [[e-poignée 433MHZ V2| Prototypage de la e poignée 433MHZ V2]].

# Description physique

La e-p-433-wifi communique avec le e-rupteur par radio et avec un smartphone par wifi. Elle est équipé de 2 thermomètres digitaux, une batterie LI-ON 1000mA/h, d'un microcontrôleur Arduino MKR wifi 1010 et un émetteur 433 MHZ. Les composants électroniques sont regroupés sur une breadboard Arduino.

# Nomenclature

Fait référence à la [[Description physique| Prototypage de la e poignée 433MHZ V2]] de la "e-poignée 433MHZ V2".

Seule les pièces changeantes seront répertoriée sur cette page.

Niv|Designation | Founisseur | Type | Reference| Rep | Qty
------------|------------|-------------|-------------|-------------|-------------|-------------
 •| Jupe |[Blue Lab44](https://bluelab44.fr/)| IMP3D | [jupe_wifi.stl](https://github.com/AIREL46/SCAO/blob/master/Ping/openscad/jupe_wifi.stl) | 8 | 1
•| Lithium Ion Battery - 1000mAh  | [Sparkfun](https://www.sparkfun.com) |Achat|[PRT-13813](https://www.sparkfun.com/products/13813)|4|1

# Description fonctionnelle

//TODO

# Description matériel

Ce paragraphe traite les sous-ensembles principaux de la e-p-433-v2, il aborde leur modélisation et leur réalisation. 

En fonction de la spécificité de chacun de ces sous-ensembles, la réalisation se concrétise soit :
* par l'achat
* par la sous-traitance
* au [Blue Lab44](https://bluelab44.fr/) de St Nazaire par impression 3D sur des machines comme : 
  * [Ultimaker 3 Extended](https://ultimaker.com/)
  * [Utimaker S5](https://ultimaker.com/)
  * [Mark Forged Mark two](https://markforged.com/) qui utilise les matériaux suivants : onyx, fibre de carbone, fibre de verre, nylon et kevlar.
* dans l'[atelier salon](http://fablabo.net/wiki/SCAO#Les_ateliers_de_prototypage) de St Molf.

Il est structuré selon les articles de la nomenclature de la e-p-433-v2.

Les articles de visserie repérés [1], [5], [10], [11], [14], [15], [18], ne font pas l'objet de paragraphes spécifiques.

Les autres repérés [3], [4], [7], [8], [12], [16], [17], et [19], font l'objet de paragraphes spécifiques.

## A) Constitution du couvercle [19]
Similaire à la [[e-poignée 433MHZ V2| Prototypage de la e poignée 433MHZ V2]].

## B) Entretoise de fixation [16]
Similaire à la [[e-poignée 433MHZ V2| Prototypage de la e poignée 433MHZ V2]].

## C) Thermomètres digitaux [17] et [7]
Similaire à la [[e-poignée 433MHZ V2| Prototypage de la e poignée 433MHZ V2]].

## D) La jupe [8]

## E) L'isolateur [12]
Similaire à la [[e-poignée 433MHZ V2| Prototypage de la e poignée 433MHZ V2]].

## F) Batterie LI-ION [4]

## G) Plate-forme d'essais équipée e-p-433-v2 [3]

# Description logicielle

//TODO

# Mesures

Les mesures reprennent les mêmes procédés que dans la description de la [[e-poignée 433MHZ V2| Prototypage de la e poignée 433MHZ V2]] 