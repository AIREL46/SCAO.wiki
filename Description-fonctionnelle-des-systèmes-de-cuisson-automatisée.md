La description fonctionnelle des systèmes de cuisson automatisée ([SCAO](http://fablabo.net/wiki/SCC) et [SCI](http://fablabo.net/wiki/SCC)) décline 3 fonctions distinctes :
* la mesure de la température sur le couvercle de la casserole
* la [régulation automatique](https://fr.wikipedia.org/wiki/R%C3%A9gulation_automatique) de la température
* le réglage du flux thermique. 

Ces trois fonctions sont complétées d'une fonction d'[IHM](https://fr.wikipedia.org/wiki/Interactions_homme-machine).

N.B. : les abréviations utilisées se réfèrent à la [liste des abréviations](https://github.com/AIREL46/SCAO/blob/master/Brevet/SCAO/Gestion_des_figures/Reperes_des_figures.ods).
# IHM
L’IHM permet, avant le lancement du processus, de choisir un gabarit de cuisson parmi les 9 disponibles, de fixer la durée de chauffe DC1, après le lancement du processus, de connaître la durée restante jusqu’à la fin de chauffe et d’interrompre le déroulement du processus en utilisant le bouton poussoir ON/OFF en cas d’anomalie.
# Mesure de la température
Dans le domaine de la [mesure physique](http://fr.wikipedia.org/wiki/Mesure_physique), la [thermométrie](http://fr.wikipedia.org/wiki/Thermom%C3%A9trie) est le domaine de la physique concernant la mesure de la température. Une illustration de la problématique liée à cette mesure est fréquemment observée dans nos villes. L'affichage de la température sur des panneaux électroniques est rarement précis ! A la vitrine des opticiens qui commercialisent des thermomètres électroniques et des stations météo, observez et comparez les valeurs des températures affichées, vous trouverez des écarts très significatifs, dans certains cas, jusqu'à plus ou moins 2 degrés Celsius. En résumé, cette mesure qui nous semble, à priori, relativement simple, a besoin d'être réalisée avec beaucoup de rigueur.

La mesure de la température fait traditionnellement l'objet de 3 sous fonctions, la capture, le traitement du signal et la transmission de la valeur mesurée.
* La capture selon deux méthodes distinctes, avec contact et sans contact.
  * La capture de la température avec contact à l'aide d'une [sonde de température](http://fr.wikipedia.org/wiki/Sonde_de_temp%C3%A9rature), par exemple un [thermocouple](http://fr.wikipedia.org/wiki/Thermocouple) placé en contact intime avec l'élément à mesurer.
  * La capture de la température sans contact à l'aide d'une sonde infra rouge, une [thermopile](http://fr.wikipedia.org/wiki/Thermopile) par exemple.
* Le traitement du signal : la sonde est connectée à un dispositif électronique qui va effectuer une amplification, un filtrage et une conversion analogique / digitale.

* La transmission de la valeur mesurée s'établit selon l'un des modes de communication :
  * Filaire : [Ethernet](http://fr.wikipedia.org/wiki/Ethernet), [USB](http://fr.wikipedia.org/wiki/Universal_Serial_Bus).
  * Sans fil, en anglais [Wireless](https://en.wikipedia.org/wiki/Wireless) : [http://fr.wikipedia.org/wiki/Wi-Fi WI-FI], [Bluetooth](https://en.wikipedia.org/wiki/Bluetooth), [Module RF 433 MHZ](https://en.wikipedia.org/wiki/RF_module).

L'apparition des thermomètres digitaux apporte une organisation différente des 3 sous-fonctions décrites ci-dessus. Un exemple de thermomètre digital est le [DS18B20](https://datasheets.maximintegrated.com/en/ds/DS18B20.pdf) fabriqué par [Maxim integrated](https://www.maximintegrated.com/en.html).
# Régulation automatique de la température
En référence à Wikipédia, _la [régulation automatique](https://fr.wikipedia.org/wiki/R%C3%A9gulation_automatique) est l'ensemble des techniques qui permettent de contrôler une grandeur physique (ex. : **température**, vitesse, pression), sans intervention humaine, pour la maintenir à une valeur donnée, appelée consigne. C'est une branche de l'[automatique](https://fr.wikipedia.org/wiki/Automatique) qui,_ dans le contexte de notre application, fait appel à un _[asservissement en boucle fermée](https://fr.wikipedia.org/wiki/Automatique#Asservissement)._

![](https://github.com/AIREL46/SCAO/blob/master/Ping/LibreCAD/regulation_automatique.png)
Le schéma simplifié de la régulation automatique ci-dessus donne un premier aperçu du fonctionnement de cet asservissement en boucle fermée. La variable utilisée est la durée de chauffe.
La boucle se répéte selon des itérations dont la durée est contante et égale à 30 secondes. Lors du déroulement de chaque itération les tâches suivantes sont exécutées :
* mesure de la température sur le couvercle de la casserole
* calcul de la **D**urée **I**térative de **ch**auffe (**Dich**)
* actionner le relai pour appliquer la phase au début de la Dich
* relacher le relai pour déconnecter la phase à la fin de la Dich.

N.B. : Les valeurs de la Dich vont varier d'une itération sur l'autre et ce sont ces variations qui vont permettre la régulation de température.
## Définitions préliminaires
### Les gabarits de cuisson
Neuf gabarits de cuisson sont à la disposition de l'utilisateur. Ils sont repérés de 1 à 9 à l'image de la graduation d'un bouton de réglage d'une table de cuisson traditionnelle. A chaque numéro de gabarit **SEL**ecté (1 à 9) correspond 9 paramères :
* **p** : la **p**ériode ou durée de l'itération exprimée en seconde
* **G** : le **G**ain exprimé sans unité (0<G<1)
* **I** : l'**I**ntensité exprimé sans unité (0<I<1)
* **Tu** : **T**empérature d'**u**tilisation exprimée en degrés Celsius (°C)
* **Tm** : le **T**emps de **m**ontée exprimé en minute (mn)
* **Tau** : lettre grecque qui exprime la constante de temps en minute (mn)
* **Vc** : la **V**itesse de **c**onsigne exprimée en degrés Celsius par minute (°C/mn)
* **Ac** : l'**A**ccélération de **c**onsigne exprimée en degrés Celsius par minute au carré (°C/mn2)
* **ta** : le nombre d'i**t**érations **a**nticipées.

Pour chaque valeur de gabarit **SEL**ectionnée, le tableau ci-dessous donne les valeurs correspondantes des 9 paramètres.
Fig. 31![Tableau des gabarits](https://github.com/AIREL46/SCAO/blob/master/wiki/tablo-gabarits.png)
Ces paramètres sont mémorisés sous la forme d'un tableau dans le programme informatique de l'application. L'avantage de cette organisation est de pouvoir les modifier facilement lors de l'expérimentation.
### Les durées
**a)** **DC1** la **D**urée de **C**uisson est saisie par l'utilisateur (voir la fonction IHM) :
* elle est prise en compte à partir du point D, elle est ensuite décrémentée à chaque itération
* quand elle est égale à zéro, elle déclenche FC1.

**b)** **DC2** la **D**urée de **C**uisson globale, elle est la somme de DC1 et de la durée de la post cuisson.

**c)** La **durée restante**, elle correspond au démarrage à la durée cumulée des phases 1, 2 et 3, elle est ensuite décrémentée à chaque itération, c'est elle qui est affichée à l'usage de l'utilisateur. Elle tient compte des laps de temps où la température est encore trop faible pour assurer une cuisson effective. 
### Les trajectoires
La [trajectoire](https://fr.wikipedia.org/wiki/Trajectoire#Math%C3%A9matiques) est définie par une [fonction (mathematiques)](https://fr.wikipedia.org/wiki/Fonction_(math%C3%A9matiques)) qui associe la température au temps.
Il y a 2 types de trajectoire qui se distiguent par la méthode utilisée pour associer la température et le temps, pour :
* la trajectoire de référence, avec une relation mathémathique
* la trajectoire réelle, avec la mesure physique de la température.

**a) La trajectoire de référence**

Fig. 4 - Gabarit **SEL**ecté = 5![Trajectoire](https://github.com/AIREL46/SCAO/blob/master/wiki/trajectoire.png)
La courbe de la figure ci-dessus représente la trajectoire de température en fonction du temps. Elle est composée de deux segments :
* le premier (phase 1) est une droite dont la pente est **(T10%-Ti)/Tm**
* le second (phase 2 et 3) est une courbe dont l'équation est :

**Tc23 = T10% + (Tu - T10%).(1 – e – t/tau)**.

**b) Les trajectoires de référence**

Fig. 12![Trajectoires](https://github.com/AIREL46/SCAO/blob/master/wiki/trajectoires.png)
Les courbes de la figure ci-dessus représentent les 9 trajectoires de température.

**c) La trajectoire réelle T=f(t)**

Fig. 30![Définitions préliminaires du SCAO](https://github.com/AIREL46/SCAO/blob/master/wiki/definition_preliminaire.png)
En référence à la figure ci-dessus, les définitions préliminaires sont établies à l’aide de la trajectoire réelle T=f(t), selon l’axe des abscisses t, le déroulement du processus de cuisson est décomposé en quatre phases successives : la phase 1 dite inertielle, la phase 2 dite ascendante, la phase 3 dite de maintien, la phase 4  dite de post cuisson. L’axe des ordonnées T est jalonné de points caractéristiques, la température initiale Ti, trois températures intermédiaires : T10%, 55°C, T90% et la température imposée par l’utilisateur Tu. De ces premières définitions découlent implicitement celles du début et de la fin de chacune des quatre phases, de la durée de cuisson DC1, de la fin de chauffe FC1, de la durée de cuisson DC2 et de la fin de cuisson FC2. Ces définitions permettent la mise en place d’une organisation structurelle. Dans les faits, elles sont adaptées ou simplifiées au fur et à mesure de la réalisation de l’invention.
### L'auto compensateur
L'auto compensateur consiste à calculer l'écart e, appliqué au correcteur, entre la rajectoire de référence et la trajectoire réelle.
Fig. 8![Auto compensateur](https://github.com/AIREL46/SCAO/blob/master/wiki/auto-compensateur.png)

### Le correcteur
Fig. 6 Gabarit SELecté=5![Dich](https://github.com/AIREL46/SCAO/blob/master/wiki/Dich.png)
En référence à la figure ci-dessus, le correcteur, à partir de l'écart e fourni par l'auto-compensateur, calcule à chaque itération, la correction (C=G.e), et la **D**urée **i**térative de **ch**auffe (**Dich**) selon la formule indiquée sur la figure, où :
* **p** est la **p**ériode ou la durée de l'itération, paramètre issu du gabarit
* **I** est l'**I**ntenstité, paramètre issu du gabarit
* **G** est le **G**ain, paramètre issu du gabarit
* **e** est l'**é**cart, valeur calculée par l'autocompensateur

Pour le gabarit **SEL**ecté égal à **5**, les valeurs que peut prendre **Dich** sont comprises entre :
* **zéro**
* et au maximun quand le produit **G.e** est supérieur à 1, soit Dich=P.I=30X0.275=**8.25 secondes**.
### Autorisation de chauffe
L'**A**utorisation de **ch**auffe **Ach** est un variable booléenne qui prend la valeur vraie si les 4 conditions suivantes sont remplies :
* la Correction C>=0 avec C=e.G
* la Vitesse future Vf<Vc
* l'Accélération mesurée Am<=Ac
* l'ébulition n'est pas détectée.
### Réglage du flux thermique
Le réglage du flux thermique **Rfth** élabore la commande du relais statique qui va commuté l'alimentation en 230V de la table de cuisson. Cette commande est élaboré à partir de la Dich et de l'Ach.
### Les phases
Le déroulement du processus de cuisson est décomposé en quatre phases successives : 
* la phase 1 (ph1) dite inertielle, la trajectoire de référence est une droite dont la pente est faible.
* la phase 2 (ph2) dite ascendante, la trajectoire de référence est d'abord énergique puis s'infléchie progressivement, la phase 2 se termine quand la température T atteint T98%
* la phase 3 (ph3) dite de maintien, la trajectoire de référence est progressivement assymptotique par rapport à Tu, la phase 3 se termine quand la FC1 est effective
* la phase 4 (ph4)  dite de post cuisson, la source de chaleur n'est plus sollicitée, le température T va décroitre progressiment jusquà atteindre T85% qui déclenche FC2.
### Les points caractéristiques
Sur l'axe des ordonnées jalonné par :
* La température initiale Ti
* la température T10% qui déclenche la fin de la phase 1
* la température T=55°C correspondant au point D (démarrage de la cuisson)
* la température T90% correspondant à la fin d la phase 2
Sur la courbe T=f(t) :
* D correspond au démarrage de la cuisson.
### Les vitesses
* Vm est la vitesse de variation de la température mesurée obtenue en calculant la dérivée première de la fonction T=f(t), 
* Vc est la vitesse de consigne à ne pas dépassée, elle est issue du gabarit SELectionné par l'utilisateur.
### Les accélérations
* Am l’accélération est obtenue en calculant la dérivée de la fonction Vm=f(t)
* Ac est l'accélération de consigne à ne pas dépassée, elle est issue du gabarit SELectionné par l'utilisateur.
## Principe de fonctionnement
Le principe de fonctionnement de la régulation en température est basé un [asservissement en boucle fermée](https://fr.wikipedia.org/wiki/Automatique#Asservissement) selon le schéma synoptique suivant :

![Schéma synoptique](https://upload.wikimedia.org/wikipedia/commons/5/57/Schema_boucle_regulation_correcteur.JPG)
[Source Wikipédia](https://fr.wikipedia.org/wiki/Automatique#Asservissement)

Pour lequel :
* la consigne de température est donnée par la trajectoire de référence corrigée par calcul pour tenir compte de l'anticipation dans le futur
* la mesure de la température est celle mesurée sur le couvercle de la casserole puis corrigée par calcul pour tenir compte de l'anticipation dans le futur
* l'erreur (ou écart) est la différence de température entre les 2 valeus ci-dessus
* le correcteur calcule la Durée Itérative de chauffe (Dich)
* la commande, parmi les [différentes techniques](https://fr.wikipedia.org/wiki/Automatique#Les_diff%C3%A9rentes_techniques) existantes, la [commande prédictive](https://fr.wikipedia.org/wiki/Commande_pr%C3%A9dictive) est celle retenue ; elle se basent sur l'utilisation d'un modèle dynamique du système pour anticiper son comportement futur.
* la fonction de transfert du procédé concrétise le Réglage du flux thermique (Rfth).
Fig. 15![Principe de fonctionnement](https://github.com/AIREL46/SCAO/blob/master/Brevet/SCAO/Power-point/Schema-fonctionnel.png)
Dans notre cas le modèle dynamique du processus est l'évolution de la température mesurée.
En référence au brevet, pour calculer la température future Tf, comparons l’évolution dans le temps des variations de la température mesurée au déplacement d’une automobile, pour connaître par anticipation sa position future, en connaissant à l’instant t=0 sa position x0, sa vitesse V0 et son accélération A, il suffit d’appliquer la formule du Mouvement Rectiligne Uniformément Accéléré (MRUA) :

<code><center>**x(t) = x0 + V0.ta + 1/2A.ta2**</center></code>

En transposant cette équation à celle de Tf, elle devient :
es
<code><center>**Tf = T + Vm.ta + 1/2.Am.ta2**</center></code>

Où Vm est la vitesse de variation de la température mesurée obtenue en calculant la dérivée première de la fonction T=f(t), l’accélération Am est obtenue en calculant la dérivée de la fonction Vm=f(t) , les deux équations sont donc successivement :

<code><center>**Vm = 60.dT / p.dt**</center></code>

<code><center>**Am = 60.dVm / p.dt**</center></code>

où p est la période (durée d'une itération).

# Réglage du flux thermique
Fig. 6![Réglage du flux thermique](https://github.com/AIREL46/SCAO/blob/master/Brevet/SCAO/Power-point/Reglage-du-flux-thermique.png)
