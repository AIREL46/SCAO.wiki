* [Définition wikipédia](https://fr.wikipedia.org/wiki/Cahier_des_charges).
# Documents applicables :
* [Brevet](https://github.com/AIREL46/SCAO/blob/master/Brevet/SCAO/Fichier%20pdf%20INPI/FR2979440A1%20Copy.pdf)
* [SCAO](fablabo.net/wiki/SCAO)
* [Atelier logiciel](http://fablabo.net/wiki/Atelier_logiciel)
* [Prototypage de la e poignée 433MHZ V2 (e-p-433-v2)](https://github.com/AIREL46/SCAO/wiki/Prototypage-de-la-e-poign%C3%A9e-433MHZ-V2)
# Objet
L’objet de ce cahier des charges est d’énumérer les contraintes techniques avérées relatives à la modélisation et à la réalisation de la e-poignée wifi (**e-p-wifi**).
## Contraintes techniques avérées
Les contraintes techniques avérées sont :
* Concernant le choix du micro-contrôleur :
  * que ses dimensions soient compatibles aux dimensions de la e-poignée
  * qu’il intègre les fonctions wi-fi et [RTC](https://en.wikipedia.org/wiki/Real-time_clock)
  * qu'il comporte un nombre d'entrées/sorties suffisantes à la réalisation des fonctions électriques communes de la e-p-433-v2, en outre des entrées/sorties disponibles pour assurer des besoins futurs (dans la même proportion qu'avec le Teensy 3.2.
* Réaliser un wiki e-p-wifi, identifier les fonctions communes avec l'e-p-433-v2, modéliser les fonctions spécifiques. Les fonctions sont mécaniques, électriques, logicielles.
* Modéliser et réaliser l’IHM (HCI en anglais) selon le concept de l’[US (user experience)](https://en.wikipedia.org/wiki/User_experience)
* Que les paramètres de cuisson choisis par l'utilisateur sont : la Durée de Cuisson (DC) est exprimée en mn sur 3 digits, le gabarit (G) de cuisson est  de type int compris entre 1 et 9. Ces paramètres sont saisis par l'utilisateur lors du déroulement de la fonction setup().
* Que les paramètres de cuisson gérés par le système de cuisson sont : la durée restante jusqu'à la fin de la cuisson, la température T1 mesurée sur le couvercle de la casserole, le coût de la cuisson en €. Ces paramètres sont mis à jour lors du déroulement de la fonction loop().
* Que la durée itérative de la boucle principal (loop) est de 30 secondes, à l’intérieur de cette durée ou période, le temps de travail est d’environ 4 secondes, les 26 secondes restantes sont dédiées au mode sleep pour économiser l’énergie de la batterie. Ce mode sleep est contrôlable par une variable logique du même nom normalement à l’état « true ». Cette variable peut être mise à l’état « false » si besoin est.
* Modéliser et réaliser une application (appli) téléchargeable sur smartphone ou iphone. Cette appli comporte 2 fonctions : l'IHM et la communication wifi avec la e-p-wifi.
