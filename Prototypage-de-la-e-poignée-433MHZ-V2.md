La version V2 utilise des capteurs de température, LM35 ou DS18B20, à la place des thermocouples.

Sur le site [Carnet du maker](https://www.carnetdumaker.net) :
* [Interfacer le capteur LM35 avec une carte Arduino](https://www.carnetdumaker.net/articles/mesurer-une-temperature-avec-un-capteur-lm35-et-une-carte-arduino-genuino/)
  * [datasheet](http://www.ti.com/lit/ds/symlink/lm35.pdf)
  * [dimensions du boîtier TO-92](http://eesemi.com/to92.htm)
* [Interfacer le capteur DS18B20 avec une carte Arduino](https://www.carnetdumaker.net/articles/mesurer-une-temperature-avec-un-capteur-1-wire-ds18b20-et-une-carte-arduino-genuino/)
  *  [datasheet](https://datasheets.maximintegrated.com/en/ds/DS18B20-PAR.pdf)
  *  [dimensions du boîtier TO-92](http://eesemi.com/to92.htm)

Comparaison :
* Le capteur LM35 est une capteur analogique qui délivre une tension proportionnelle à la température (-55°C à +150°C). Chaque degré Celsius correspond à une tension de +10mV. La précision garantie par le fabricant est de +/-1°C à 25°C et +/-1.5°C à -55°C ou +150°C pour la version la moins précise, ce qui est largement suffisant pour la plupart des applications. La version plus précise du LM35 (nommée "LM35A") a une précision garantie de +/-0.5°C à 25°C et +/-1°C à -55°C ou +150°C.
* le capteur DS18B20 est un capteur de température numérique intégrant tout le nécessaire requis pour faire la mesure : capteur analogique, convertisseur analogique / numérique, électronique de communication et alimentation. Il communique via un bus 1-Wire et possède une résolution numérique de 12 bits (programmable, voir chapitre bonus) avec une plage de mesure de -55°C à +125°C. La précision analogique du capteur est de 0,5°C entre -10°C et +85°C. 
# Description physique
![Assemblage de la e-p-433](https://github.com/AIREL46/SCAO/blob/master/Ping/openscad/Assemblage_f.png)

La e-p-433 communique avec le e-rupteur par radio.
Elle est équipé de 2 entrées de sonde de température, une batterie LI-ION, un chargeur de batterie, d'un microcontrôleur Teensy 3.2 et un émetteur 433 MHZ. Dans un effort de miniaturisation, un circuit imprimé regroupe ces composants (CMS et traversants).
# Nomenclature
Une nomenclature permet de répertorier les éléments de la e-poignée 433, la première colonne indique le niveau de décomposition :

Niv|Designation | Founisseur | Type | Reference| Rep | Qty
------------|------------|-------------|-------------|-------------|-------------|-------------
•|Vis M3 X 4 |[Bricovis](https://www.bricovis.fr/std/accueil.php)|Achat|[TCL03/004ZN](https://www.bricovis.fr/std/vis-tete-cylindrique-7.php#Grille)|1|4
• | Rondelles M3 - ep=0.4 |[Bricovis](https://www.bricovis.fr/std/accueil.php) |Achat ||2| 4
•|Plate-forme d'essais équipée e-p-433 |[RL](http://fablabo.net/wiki/Utilisateur:LERUSTE_REGIS)|Management|   |  3  |  1 |
••| Charger-Mini-USB|[SparkFun](https://www.sparkfun.com)|Achat| [PRT-10401](https://www.sparkfun.com/products/10401)|  3a  |  1 |
••|Vis M2.5 X 6.7|[Bricovis](https://www.bricovis.fr/std/accueil.php)|Achat|   |  3b  |  1 |
••|Rondelle isolante M2.5 ep=1.3|[Bricovis](https://www.bricovis.fr/std/accueil.php)|Achat|   |  3c  |  1 |
••|Entretoise M2.5 X 4.8 - 6|[Bricovis](https://www.bricovis.fr/std/accueil.php)|Achat|   |  3d  |  1 |
••|Rondelle isolante M2.5 ep=1.3|[Bricovis](https://www.bricovis.fr/std/accueil.php)|Achat|   |  3e  |  1 |
••|Ecrou M2.5 - ep=1.6 |[Bricovis](https://www.bricovis.fr/std/accueil.php)|Achat|   |  3f  |  1 |
••|Bread board|[Conrad](http://www.conrad.fr)|Achat|[1572787 - 62](http://www.conrad.fr/ce/fr/product/1572787/Platine-enfichable-TRU-COMPONENTS-0165-40-8-8010-1398700-transparent-Nbr-total-de-poles-400-L-x-l-x-h-84-x-543-x-9-m/?ref=detview1&rt=detview1&rb=2)|  3g  |  1 |
••|Plate-forme d'essais|[LNA Prototypes](http://www.lna-proto.com/)|Achat|[plateforme-essais.stl](https://github.com/AIREL46/SCAO/blob/master/Ping/openscad/plateforme-essais.stl)|  3h  |  1 |
•| Lithium Ion Battery - 400mAh  | [Sparkfun](https://www.sparkfun.com) |Achat|[PRT-13851](https://www.sparkfun.com/products/13851 )|4|1
 •| Entretoises M3X8 |[Bricovis](https://www.bricovis.fr/std/accueil.php)|Achat |  | 5 | 4
 •| Libre ||  |  | 6 | 
 •| Capteur de température DS 18B 2O| [Conrad](http://www.conrad.fr) | Achat | [1123323 - 62](http://www.conrad.fr/ce/fr/product/1123323/CI-linaire-Capteur-de-temprature-Maxim-Integrated-DS18B20-Numrique-local-1-Wire-TO-92-3-1-pcs?queryFromSuggest=true) | 7 | 1
 •| Jupe |[LNA Prototypes](http://www.lna-proto.com/)| IMP3D | [jupe-433.stl](https://github.com/AIREL46/SCAO/blob/master/Ping/openscad/jupe-433.stl) | 8 | 1
 •| Entretoises M3X5-8 |[Bricovis](https://www.bricovis.fr/std/accueil.php)| Achat |  | 9 | 4
 •| Vis M3 |[Bricovis](https://www.bricovis.fr/std/accueil.php)| Achat |  | 10 | 4
 •| Rondelles M3 ep=0.4 |[Bricovis](https://www.bricovis.fr/std/accueil.php)| Achat |  | 11 | 4
 •| Isolateur ep=2.54| [LNA Prototypes](http://www.lna-proto.com/)| Découpe laser | [isolateur-bruno.stl](https://github.com/AIREL46/SCAO/blob/master/Ping/openscad/isolateur-bruno.stl) | 12 | 1
 •| Rondelles M3-ep=0.4|[Bricovis](https://www.bricovis.fr/std/accueil.php)| Achat |  | 13 | 4
 •| Vis M3X4 |[Bricovis](https://www.bricovis.fr/std/accueil.php)| Achat |  | 14 | 4
 •| Entretoises M3X4.7/8.1 |[Bricovis](https://www.bricovis.fr/std/accueil.php)| Achat |  | 15 | 4
 •| Entretoise de fixation ep=10|  https://github.com/AIREL46/SCAO/blob/master/wiki/ent-alu-dessus.png| Atelier | [ent-alu.png](https://github.com/AIREL46/SCAO/blob/master/Ping/LibreCAD/ent-alu.png) | 16 | 1
 •| Capteur de température DS 18B 2O| [Conrad](http://www.conrad.fr) | Achat | [1123323 - 62](http://www.conrad.fr/ce/fr/product/1123323/CI-linaire-Capteur-de-temprature-Maxim-Integrated-DS18B20-Numrique-local-1-Wire-TO-92-3-1-pcs?queryFromSuggest=true) | 17 | 1
 •| Vis M4 - 4 (capteur) |[Bricovis](https://www.bricovis.fr/std/accueil.php)| Achat |  | 18 | 1
 •| Couvercle |  | Achat |  | 19 | 1

La modélisation des différents sous-ensembles fait appel principalement à deux logiciels :
* [Openscad](http://www.openscad.org/) pour les pièces fabriquées en impression 3D.
* [kicad](http://www.kicad-pcb.org/) pour le CI CMS e-p-433.
https://github.com/AIREL46/SCAO/blob/master/wiki/ent-alu-dessus.png
# Description fonctionnelle
![Schéma fonctionnel de la e-poignée 433 MHZ](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-433/e-p-433-v2.png)
La fonction globale e-p-433 est la [mesure de la température](http://fablabo.net/wiki/SCAO#Mesure_de_la_temp.C3.A9rature) sur l'entretoise de fixation [16] et sa transmission en mode radio au e-rupteur [e-r-433](http://fablabo.net/wiki/E-rupteur-433). Cette fonction se décline par :
* La capture avec contact de la température sur l'entretoise de fixation [16] à l'aide d'un capteur de température [17]
* Le traitement du signal délivré par le thermocouple (filtrage, amplification, conversion analogique digitale)
* La transmission radio vers le e-r-433
* Des fonctions secondaires : Battery manager, calibration et [IHM](https://fr.wikipedia.org/wiki/Interactions_homme-machine). 
# Description détaillée
Ce paragraphe est structuré selon les articles de la nomenclature de la e-poignée 433MHZ.

Les articles de visserie repérés [1], [2], [5], [6], [10], [11], [12], [14], [15], ne font pas l'objet de paragraphes spécifiques.

Les autres repérés [3], [4], [9], [13], [16] et [17], font l'objet de paragraphes spécifiques.
## Entretoise de fixation [16]
### Objet
L'objet de l'entretoise de fixation [16] est de :
* constituer la fixation mécanique de la e-p-433 sur le couvercle [18]. 
* En complément, de prévoir le logement du capteur de température [17] pour qu'il puisse être correctement maintenu et positionner.
### Conception et réalisation
Le couvercle de la casserole [18] est représenté sur la photo ci-dessous :

![Vue de dessus du couvercle](https://github.com/AIREL46/SCAO/blob/master/wiki/couv-dessus.png)

Sur ce couvercle :
* au centre, une tige filetée M5 soudée, prévue par le constructeur pour fixer sa poignée, dans notre cas la e-p-433,
* sur la photo ci-dessous, une surface circulaire plane, d'un diamêtre d'environ 38 mm. Après serrage de l'entretoise, sur cette surface, nous pouvons imaginer :
  * une fixation correcte de l'ensemble e-p-443,
  * un contact thermique dont la qualité va dépendre de 2 paramêtres :
     * l'intimité de contact des deux pièces,
     * de l'importance de leur surface commune.

![Partie plate du couvercle](https://github.com/AIREL46/SCAO/blob/master/wiki/couv-plat.png) 

Sur la photo ci-dessous, le détail de la tige filetée M5 :

![Tige filletée M3](https://github.com/AIREL46/SCAO/blob/master/wiki/couv-M3.png)

#### Version 1
L'entretoise de fixation [16] est constituée d'une entretoise M5.
![Entretoise standard M5](https://github.com/AIREL46/SCAO/blob/master/wiki/ent-standard.png)

Elle est modifiée en atelier selon les indications suivantes :
* [Usinage d'une fraisure](http://fablabo.net/wiki/20170409091838)
![Entretoise M5](http://fablabo.net/mediawiki/images/b/b0/Ent-M5.png)
* Perçage d'un trou, de 1mm de diamêtre, à mi-hauteur de la partie hexagonale, pour permettre l'introduction du thermocouple.
#### Version 2
L'entretoise de fixation [16] est constituée d'une entretoise spécifique en aluminium :
* Le dessin de l'entretoise :
![Dessin de l'entretoise aluminium de la e-p-433](https://github.com/AIREL46/SCAO/blob/master/Ping/LibreCAD/ent-alu.png)
* La photo de l'entretoise vue de dessus :

![Vue de dessus de l'entretoise alu](https://github.com/AIREL46/SCAO/blob/master/wiki/ent-alu-dessus.png)

* La photo de l'entretoise vue de dessous :

![Vue de dessus de l'entretoise alu](https://github.com/AIREL46/SCAO/blob/master/wiki/ent-alu-dessous.png)

* La photo de l'entretoise avec ses 3 entretoises M3 :

![Entretoise avec ses 3 entretoises M3](https://github.com/AIREL46/SCAO/blob/master/wiki/ent-alu-dessus-3ent.png)
## Capteur de température [17]
### Objet
L'objet du capteur de température est la mise à disposition d'une valeur électrique proportionnelle à la température du couvercle [18] de la casserole.
### Conception et réalisation
Le capteur de température [17] est conçu et réalisé à partir d'un thermocouple de type K qui utilise une jonction **chromel** (nickel + chrome) **/ alumel** (nickel + aluminium).

Un article de la revue Mesures atteste que [les thermocouples devraient représenter la plus grande part du marché en 2023](http://www.mesures.com/component/k2/item/14381-les-capteurs-de-temperature-a-la-fete).

La photo ci-contre  montre la [soudure chaude](https://fr.wikipedia.org/wiki/Thermocouple)
![Thermocouple soudure](https://github.com/AIREL46/SCAO/blob/master/wiki/thermo-soud.png) d'un thermocouple de type K.

En principe, un thermocouple peut être  fabriquer soi-même de  [manière "artisanal"](http://forums.futura-sciences.com/electronique/173470-fabrication-dun-thermocouple.html), j'ai moi-même essayé mais sans succès pour le moment. La difficulté est de réaliser la soudure du chromel et de l'alumel. Il faut faire appel à une source de chaleur qui permette d'atteindre la fusion des 2 alliages. De mon expérience, la température atteinte à l'aide d'un briquet, de la gazinière ou d'une lampe à souder de type "camping gaz" est insuffisante. Dans le meilleur des cas, l'intensité de la source de chaleur permet aux 2 alliages de prendre la couleur rouge clair. En conclusion, un poste de soudure de type [chalumeau](https://fr.wikipedia.org/wiki/Chalumeau_(outil)) est nécessaire. Par exemple le [micro chalumeau](https://www.multirex.net/micro-chalumeau-2800,fr,4,200024.cfm).

Un exemple de câble de thermocouple est montré ci-dessous :

![Câble du thermocouple](https://github.com/AIREL46/SCAO/blob/master/wiki/thermo-cable.png)

Il provient d'un thermocouple de [type K](https://fr.wikipedia.org/wiki/Thermocouple#Type_K), à l'origine, le câble était trop long, il a donc été coupé, ce câble :
* longueur = 90 mm
* la gaine est blanche/verte
* les 2 fils :
  * vert (recouvert d'une gaine thermorétractable bleue)
  * blanc (recouvert d'une gaine thermorétractable blanche)

Les mesures à l'Ohmêtre des 2 fils donnent :
* R(vert) = 8 Ohms
* R(blanc) = 3,5 Ohms.

Ces mesures mettent en évidence les valeurs non négligeables des résistances des 2 fils constituants du thermocouple.
#### Version 1
* Introduction du thermocouple dans le trou de l'entretoise. Sont maintien est assuré par :
  * une goutte de super glu introduite dans le trou
  * une gaine thermorétractable pour envelopper l'ensemble entretoise/thermocouple.
#### Version 2
![Thermocouple équipé](https://github.com/AIREL46/SCAO/blob/master/wiki/thermo-equ.png)

* La photo de l'entretoise avec le capteur de température :

![Entretoise aluminium de la e-poignée 433 MHZ](https://github.com/AIREL46/SCAO/blob/master/wiki/ent-alu-photo.png)

Le capteur de température équipé de son thermocouple est introduit dans le trou prévu à cet effet. La vis de serrage noire (visible sur la photo) assure le maintien du capteur. Son serrage est effectuer avec une clé [Allen](https://fr.wikipedia.org/wiki/Cl%C3%A9_Allen) de 2.

Les 3 entretoises M3 sont prévues pour assurer la fixation de l'isolateur [13].
## La jupe [9]
### Objet
La jupe [9] habille la partie inférieure de la e-p-433.
### Conception
![jupe-433](https://github.com/AIREL46/SCAO/blob/master/Ping/openscad/jupe-433.png)
### Réalisationson
IMP3D
## L'isolateur [13]
### Objet
L'objet de l'isolateur est de réaliser une isolation thermique entre l'entretoise [16] et la jupe [9].
### Conceptionson
![Isolateur de la e-poignée 433 MHZ](https://github.com/AIREL46/SCAO/blob/master/Ping/LibreCAD/isolateur-433.png)
### Réalisation
Découpe laser
## Batterie LI-ION [4]
### Objet
L'objet de la batterie LI-ION est l'alimentation en tension continue des circuits électroniques du CI CMS e-p-433 [3].
### Conception 
La [Lithium Ion Battery - 400mAh](https://www.sparkfun.com/products/13851) est décrite sur les sites Wikipédia français et anglais :
* [Accumulateur lithium-ion](https://fr.wikipedia.org/wiki/Accumulateur_lithium-ion)
* [Lithium-ion battery](https://en.wikipedia.org/wiki/Lithium-ion_battery).

Son utilisation nécessite :
*  un chargeur adapté à ce type de technologie [SparkFun LiPo Charger Basic - Micro-USB](https://www.sparkfun.com/products/10217)
* une attention particulière à la température en fonctionnement conduisant au strict respect des recommandations du constructeur. La [datasheet](https://cdn.sparkfun.com/datasheets/Prototyping/spe-00-502535-400mah-en-1.0ver.pdf) du constructeur, concernant "Operating Temperature Range", en fonction du mode de fonctionnement, indique :
** Charge 0 ~ 45°C
** Discharge –20 ~ 60°C.
### Réalisation
Approvisionnement.
## CI CMS e-p-433 [3]
### Objet
L'objet du CI CMS e-p-433 [3] est de grouper toutes les composants électroniques de l'e-p-433 à l'exception du thermocouple.
### Conception
![Schéma du circuit CMS e-p-433](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-433/e-p-433.png)
#### Conception des fonctions
##### Amplificateur de thermocouple
L'amplificateur de thermocouple est conçu à partir du circuit intégré [CMS](https://fr.wikipedia.org/wiki/Composant_mont%C3%A9_en_surface) [ANALOG DEVICES](http://www.analog.com/en/index.html) [AD8495](http://pdf.datasheetcatalog.com/datasheet/analogdevices2/AD8494_8495_8496_8497.pdf). Son schéma électrique :
![Schéma de l'amplificateur de thermocouple](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-433/e-p-433-amp.png)
##### Microcontrôleur
![Schéma du microcontrôleur](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-433/e-p-433-mic.png)
##### Calibration
![Schéma du circuit calibration](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-433/e-p-433-cal.png)
##### Battery manager
![Schéma Battery manager](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-433/e-p-433-bm.png)
##### 3XLEDS
![Schéma du circuit LEDS](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-433/e-p-433-led.png)
##### Emetteur 433MHZ
![Schéma du circuit Emetteur](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-433/e-p-433-tr.png)
### Réalisation (WBS)
La réalisation du CI CMS e-p-433 [3] est traitée en un projet séparé. Il fait appel à un ["Work Breakdown Structure" (WBS)](https://en.wikipedia.org/wiki/Work_breakdown_structure). Le principe du WBS consiste à décomposer le projet en tâches élémentaires. Ces tâches sont représentées par le tableau ci-dessous :

Designation de la tâche | Founisseur | Type | Ref1| Ref2 | Note
------------|------------|-------------|-------------|-------------|-------------
 Projet |[Kicad](http://kicad-pcb.org/) |  | [e-p-433.pro](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-433/e-p-433.pro) || |
 Schéma électrique | [Kicad](http://kicad-pcb.org/) | [Eeschema](http://kicad-pcb.org/discover/eeschema/) | [e-p-433.sch](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-433/e-p-433.sch) |  | 
 Génération netlist | [Kicad](http://kicad-pcb.org/) | [Eeschema](http://kicad-pcb.org/discover/eeschema/) | [e-p-433.net](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-433/e-p-433.net) |  | 
 Génération BOM | [Kicad](http://kicad-pcb.org/) | [Eeschema](http://kicad-pcb.org/discover/eeschema/) | e-p-433 | [e-p-433.ods](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-433/e-p-433.ods) | LibreOffice Calc
  Edition PCB | [Kicad](http://kicad-pcb.org/) | [Pcbnew](http://kicad-pcb.org/discover/pcbnew/) | e-p-433.kicad_pcb | e-p-433.net |
  Génération fichiers GERBER | [Kicad](http://kicad-pcb.org/) | [Pcbnew](http://kicad-pcb.org/discover/pcbnew/) | [e-p-433.kicad_pcb](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-433/e-p-433.kicad_pcb) | Gerber | 
  Génération plan de perçage | [Kicad](http://kicad-pcb.org/) | [Pcbnew](http://kicad-pcb.org/discover/pcbnew/) | e-p-433.kicad_pcb |[e-p-433.drl](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-433/e-p-433.drl) | 
  CI nu et stencil | A définir | Achat | Fichiers Gerber |  | 
  Lot de composants | A définir | Achat | BOM |  | 
  CI - CMS | [Iot city](http://www.citedelobjetconnecte.com/) | Fabrication | BOM + schémas |  | 
  CI - Composants traversants | [RL](http://fablabo.net/wiki/Utilisateur:LERUSTE_REGIS) | Fabrication | BOM + schémas |  

