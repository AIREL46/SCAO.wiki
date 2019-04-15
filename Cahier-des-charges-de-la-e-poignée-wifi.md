* [Définition wikipédia](https://fr.wikipedia.org/wiki/Cahier_des_charges).
# Documents applicables :
* [Brevet](https://github.com/AIREL46/SCAO/blob/master/Brevet/SCAO/Fichier%20pdf%20INPI/FR2979440A1%20Copy.pdf)
* [SCAO](fablabo.net/wiki/SCAO)
* [Atelier logiciel](http://fablabo.net/wiki/Atelier_logiciel)
* [Prototypage de la e poignée 433MHZ V2 (e-p-433-v2)](https://github.com/AIREL46/SCAO/wiki/Prototypage-de-la-e-poign%C3%A9e-433MHZ-V2)
# Objet
L’objet de ce cahier des charges est d’énumérer les contraintes techniques avérées relatives à la modélisation et à la réalisation de la e-poignée wifi (**e-p-wifi**).
## Contraintes techniques avérées
En référence au [Prototypage de la e poignée 433MHZ V2
](https://github.com/AIREL46/SCAO/wiki/Prototypage-de-la-e-poign%C3%A9e-433MHZ-V2), les contraintes techniques avérées sont :
* pour le choix du micro-contrôleur :
  * que ses dimensions soient compatibles aux dimensions de la e-poignée
  * qu’il intègre les fonctions wi-fi et [RTC](https://en.wikipedia.org/wiki/Real-time_clock)
  * que ses tensions d’alimentation soient compatibles aux tensions : Vbat nominal = 3.7V et Vusb nominal = 5V
  * qu’il fournisse une tension de 3.3V – 250 mA
* la création d'un wiki intitulé "Prototypage de la e-poignée wifi" qui identifie les fonctions communes avec la e-p-433-v2 et modélise les fonctions spécifiques), ces fonctions sont mécaniques, électriques et logicielles.
* la réalisation des fonctions communes et spécifiques de la e-p-wifi :
* la modélisation et la réalisation d'une application, téléchargeable sur smartphone et iphone, qui comporte 2 fonctions : IHM et communication wifi.
* la modélisation de l’IHM,  en anglais [HCI](https://en.wikipedia.org/wiki/Human%E2%80%93computer_interaction) :
  *  l’ergonomie est abordée selon le concept de l’[US (user experience)](https://en.wikipedia.org/wiki/User_experience)
  * les paramètres de cuisson définis par l’appli sont : la Durée de Cuisson (DC) exprimée en mn sur 3 digits ;  le gabarit (G) de cuisson  de type int compris entre 1 et 9, la commande de validation et la commande logique de Start/stop
  * les paramètres de cuisson affichés par l’appli sont : le durée de cuisson restante, la température T1, le coût de la cuisson exprimé en €.
* la modélisation de la communication wifi tient compte de la durée itérative, de la boucle principale, effectuée par le micro-contrôleur qui est de 30 secondes, à l’intérieur de cette durée ou période, le temps de travail est d’environ de 4 secondes, les 26 secondes restantes sont dédiées au mode sleep pour économiser l’énergie de la batterie. Ce mode sleep est contrôlable par une variable logique du même nom normalement à l’état « true ». Cette variable peut être mise à l’état « false » si besoin est.
