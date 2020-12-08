Les fiches d'anomalies (N°1 à 29) traitées depuis le 26/09/2012 se trouvent dans le [répertoire](https://github.com/AIREL46/SCAO/tree/master/Projet_SCAO/Anomalies).
# Fiche d'anomalie N°30 - Onduleur
## Matériel concerné : Ordinateur fixe [ASUS](https://fablabo.net/wiki/Atelier_logiciel#ASUS)
## Constat
Après en moyenne 15mn de fonctionnement, l'ordinateur est brutalement mis en état de "**shutdown**".
Indifféremment, cette anomalie apparaît sous Ubuntu 18.04 ou sous Windows XP.

## Diagnostic
Je fais appel à PAN (Presqu'île Assistance Numérique - Cyril Lefur)
* SpeedFan 4.52
* Specy

Constat : tout est Ok.
Je précise à Cyril que l'ordinateur est connecté à un onduleur.
Cyril m'indique qu'il connait plusieurs cas où l'onduleur est cause de problème et qu'il a été amené à les supprimer.

De retour à St Molf, je remets l'ordinateur sous tension sans l'onduleur, le fonctionnement est correct.

15 jours plus tard, l'ordinateur est toujours sous tension sans l'onduleur, le problème réapparait.
## Analyse
Je me penche sur le problème de l'onduleur EATON Ellipse ECO 650 :
* Je mesure la tension avant l'onduleur : 238VAC, après l'onduleur : 238VAC.
* date d'achat 06/07/2016 (à ce jour approximativement 4 ans)
* la notice indique, Average battery life: 4 years typical, depending on temperature and amount of discharge cycles.
* visiblement la batterie est en fin de vie, par contre, aucune indication d'un mauvais fonctionnement, en face avant, la led verte est allumée et indique OK.
* En cas de mauvais fonctionnement, une led rouge doit clignoter pour indiquer que la batterie doit être remplacée.
* J'ai essayé d'ouvrir le compartiment batterie, impossible ! La notice indique que la batterie doit être changée par un professionnel.
## Solution 1
* Changer la batterie.
* J'ai envoyé un message chez Conrad pour leur demander comment faut-il procéder ?
* le problème de l'onduleur reste à régler.
## Solution 2
* changement de :
  * l'alimentation par [SEASONIC CORE GOLD GC 500 80+ GOLD](https://www.materiel.net/produit/201905270029.html)
  * la carte mère par [ASUS PRIME H310M-R](https://www.materiel.net/produit/201906210065.html)
  * de la barrette mémoire par [GSKILL DDR4 16GB F4-2400C15S-16GIS](https://www.materiel.net/recherche/GSKILL%20DDR4%2016GB%20F4-2400C15S-16GIS/)
  * du processeur par [Intel Core i5 8400](https://www.materiel.net/produit/201708180033.html).
## Conclusions
* l'onduleur n'est pas la cause de la panne, sa batterie est à changer
* l'ordinateur fonctionne correctement mais il reste un doute (cause de la panne) entre l'alimentation et la carte mère équipée. La présomption est plus forte sur la carte mère que sur l'alimentation.
