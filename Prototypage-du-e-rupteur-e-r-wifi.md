Le présent wiki rédigé par Régis LERUSTE est publié sur le site GitHub sous licence Creative Commons CC-BY représenté par le symbole ci-dessous :

N.B. (CC-BY - extrait de wikipédia) : "l'œuvre peut être librement utilisée, à la condition de l'attribuer à l'auteur en citant son nom. Cela ne signifie pas que l'auteur est en accord avec l'utilisation qui est fait de ses œuvres."
# Interface Celduc
L'objet de l'interface Celduc est l'adaptation électrique du signal généré par le microcontrôleur Arduino MKR wifi 1010 et le circuit de commande du relais statique Celduc SUL 842070.
La spécification technique du microcontrôleur est :
* Circuit Operating Voltage 	3.3V
* DC Current per I/O Pin 	7 mA.

La spécification technique de l'entrée de commande du relais statique Celduc SUL 842070 est :
* tension de commande : 3V minimum
* courant minimun : 10 mA.

Des essais ont montré que :
* 3.3V est insuffisant
* pour le courant, il vaut mieux prévoir environ 15 mA.

Le schéma ci-dessous répond à ces exigences.

![Interface Celduc](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-r-wifi/int_celduc.png)
Quand le transistor est saturé, la tension  est d'environ 4,7 Volts et le courant est au environ des 15 mA.
# Interface P230V
![Interface P230V](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-r-wifi/interface_P230V.JPG)
![Interface P230V](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-r-wifi/interface_P230V.png)


