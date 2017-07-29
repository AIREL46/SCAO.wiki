# e-p-433
# Objet
L'objet de la e-poignée 433 MHZ est double :
* la mesure de la température sur le couvercle de la casserole
* la transmission de la valeur mesurée au e-rupteur 433 MHZ.
# Description
![Assemblage de la e-poignée 433 MHZ](https://github.com/AIREL46/SCAO/blob/master/Ping/openscad/Assemblage_d.png)

La e-poignée 433 MHZ communique avec le e-rupteur par  radio.
Elle est équipé de 2 amplificateurs de thermocouple, une batterie LI-ION, un chargeur de batterie, d'un microcontrôleur Teensy 3.2 et un émetteur 433 MHZ. Dans un effort de miniaturisation, un circuit imprimé regroupe ces composants (CMS et traversants).
# Nomenclature
Une nomenclature permet de répertorier les éléments de la e-poignée 433, la première colonne indique le niveau de décomposition :

Niv|Designation | Founisseur | Type | Reference| Rep | Qty
------------|------------|-------------|-------------|-------------|-------------|-------------
•|Vis M3 | |Achat||1|4
• | Rondelles M3 | |Achat ||2| 4
•|CI CMS e-p-433 |[RL](http://fablabo.net/wiki/Utilisateur:LERUSTE_REGIS)|Management|     |  3  |  1 |
•| Lithium Ion Battery - 400mAh  | [Sparkfun](https://www.sparkfun.com) |Achat|[PRT-13851](https://www.sparkfun.com/products/13851 )|4|1
 •| Entretoises M3 | |Achat |  | 5 | 4
 •| Rondelles |  | Achat |  | 6 | 4
 •| Jupe |[Iot city](http://www.citedelobjetconnecte.com/) | IMP3D | [jupe-433.gcode](https://github.com/AIREL46/SCAO/blob/master/Ping/openscad/jupe-433.gcode) | 9 | 1
 •| Ecrou M5 |  | Achat |  | 10 | 1
 •| Entretoises M3 |  | Achat |  | 11 | 4
 •| Rondelle M5 |  | Achat |  | 12 | 1
 •| Isolateur | [Iot city](http://www.citedelobjetconnecte.com/) | Découpe laser | [Isolateur_a.dxf](https://github.com/AIREL46/SCAO/blob/master/Ping/LibreCAD/Isolateur_a.dxf) | 13 | 1
 •| Rondelles M3 |  | Achat |  | 14 | 4
 •| Vis M3 |  | Achat |  | 15 | 4
 •| Entretoise M5 |  | Achat |  | 16 | 4

La modélisation des différents sous-ensembles fait appel principalement à deux logiciels :
* [Openscad](http://www.openscad.org/) pour les pièces fabriquées en impression 3D.
* [kicad](http://www.kicad-pcb.org/) pour le CI CMS e-p-433.

# WBS
Le ["Work Breakdown Structure" (WBS)](https://en.wikipedia.org/wiki/Work_breakdown_structure) représenté par le tableau ci-dessous permet de structurer le projet principal en plusieurs projets éléméntaires.
{| class="wikitable alternance centre"
 |+ WBS CI CMS e-p-433 (Rep : 3)
 |-
 |
 ! scope="col" | Désignation
 ! scope="col" | Fournisseur
 ! scope="col" | Type
 ! scope="col" | Réf1
 ! scope="col" | Réf2
 ! scope="col" | Note
 |-
 ! scope="row" | 
 | Projet
 | <center>[http://kicad-pcb.org/ Kicad]</center>
 | <center></center>
 | <center>[https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-433/e-p-433.pro e-p-433.pro]</center>
 | <center></center>
 | <center></center>
 |-
 ! scope="row" | •
 | Schéma électrique
 | <center>[http://kicad-pcb.org/ Kicad]</center>
 | <center>[http://kicad-pcb.org/discover/eeschema/ Eeschema]</center>
 | <center>[https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-433/e-p-433.sch e-p-433.sch]</center>
 | <center></center>
 | <center></center>
 |-
 ! scope="row" | •
 | Génération netlist
 | <center>[http://kicad-pcb.org/ Kicad]</center>
 | <center>[http://kicad-pcb.org/discover/eeschema/ Eeschema]</center>
 | <center>[https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-433/e-p-433.net e-p-433.net]</center>
 | <center></center>
 | <center></center>
 |-
 ! scope="row" | •
 | Génération BOM
 | <center>[http://kicad-pcb.org/ Kicad]</center>
 | <center>[http://kicad-pcb.org/discover/eeschema/ Eeschema]</center>
 | <center>e-p-433</center>
 | <center>[https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-433/e-p-433.ods e-p-433.ods]</center>
 | <center>LibreOffice Calc</center>
 |-
 ! scope="row" | •
 | Edition PCB
 | <center>[http://kicad-pcb.org/ Kicad]</center>
 | <center>[http://kicad-pcb.org/discover/pcbnew/ Pcbnew]</center>
 | <center>e-p-433.kicad_pcb</center>
 | <center>e-p-433.net</center>
 | <center></center>
 |-
 ! scope="row" | •
 | Génération fichiers GERBER
 | <center>[http://kicad-pcb.org/ Kicad]</center>
 | <center>[http://kicad-pcb.org/discover/pcbnew/ Pcbnew]</center>
 | <center>[https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-433/e-p-433.kicad_pcb e-p-433.kicad_pcb]</center>
 | <center>Gerber</center>
 | <center></center>
 |-
 ! scope="row" | •
 | Génération plan de perçage
 | <center>[http://kicad-pcb.org/ Kicad]</center>
 | <center>[http://kicad-pcb.org/discover/pcbnew/ Pcbnew]</center>
 | <center>e-p-433.kicad_pcb</center>
 | <center>[https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-433/e-p-433.drl e-p-433.drl]</center>
 | <center></center>
 |-
 ! scope="row" | •
 | CI nu et stencil
 | <center>A définir</center>
 | <center>Achat</center>
 | <center>Fichiers Gerber</center>
 | <center></center>
 | <center></center>
 |-
 ! scope="row" | •
 | Lot de composants
 | <center>A définir</center>
 | <center>Achat</center>
 | <center>BOM</center>
 | <center></center>
 | <center></center>
 |-
 ! scope="row" | •
 | CI - CMS
 | <center>[http://www.citedelobjetconnecte.com/ Iot city]</center>
 | <center>Fabrication</center>
 | <center>BOM + schémas</center>
 | <center></center>
 | <center></center>
 |-
 ! scope="row" | •
 | CI - Composants traversants
 | <center>[http://fablabo.net/wiki/Utilisateur:LERUSTE_REGIS RL]</center>
 | <center>Fabrication</center>
 | <center>BOM + schémas</center>
 | <center></center>
 | <center></center>
 |-
 |}

# Description fonctionnelle
![Schéma fonctionnel de la e-poignée 433 MHZ](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-433/e-p-433.png)
# Description matérielle
La structure de ce paragraphe suit les articles de la nomenclature de la e-poignée 433MHZ.

Les articles de visserie repérés [1], [2], [5], [6], [10], [11], [12], [14], [15], ne font pas l'objet de paragraphes spécifiques.

Les autres repérés [3], [4], [9], [13], [16], font l'objet de paragraphes spécifiques.
##Batterie LI-ION [4] ===
La [Lithium Ion Battery - 400mAh](https://www.sparkfun.com/products/13851) est décrite sur les sites Wikipédia français et anglais :
* [Accumulateur lithium-ion](https://fr.wikipedia.org/wiki/Accumulateur_lithium-ion)
* [Lithium-ion battery](https://en.wikipedia.org/wiki/Lithium-ion_battery).

Son utilisation nécessite :
*  un chargeur adapté à ce type de technologie [SparkFun LiPo Charger Basic - Micro-USB](https://www.sparkfun.com/products/10217)
* une attention particulière à la température en fonctionnement conduisant au strict respect des recommandations du constructeur. La [datasheet](https://cdn.sparkfun.com/datasheets/Prototyping/spe-00-502535-400mah-en-1.0ver.pdf) du constructeur, concernant "Operating Temperature Range", en fonction du mode de fonctionnement, indique :
** Charge 0 ~ 45°C
** Discharge –20 ~ 60°C.

## CI CMS e-p-433 [3]
[Schéma du circuit CMS e-p-433](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-433/e-p-433-a.png)
### Amplificateur de thermocouple
### Microcontrôleur
### Calibration
### Battery manager
### 3XLEDS
### Emetteur 433MHZ

## La jupe [9]
## L'isolateur [13]
## Entretoise M5 [16]

# Description logicielle
