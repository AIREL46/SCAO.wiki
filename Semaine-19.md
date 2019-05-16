### A propos de la description MOOC "[Comprendre les microcontrôleurs](https://www.coursera.org/learn/microcontroleurs)"

#### Description
Revoir la partie "Développement" et la partie "Conclusion".


#### Soutenance
Globalement à l'aise, elle fut un bon entrainement.

### Description du principe de mesure de température

//TODO

#### Introduction

La température est une grandeur physique mesurée à l'aide d'un thermomètre et étudiée en thermométrie. La thermométrie est le domaine de la physique concernant la mesure de température. Cette mesure passe par 3 étapes: la capture, le traitement digital et la transmission de la valeur mesurée.

#### Développement

La capture selon deux méthodes, avec contact ou sans contact. Selon le besoin et la méthodes choisie nous pouvons utilisées utilisées divers capteurs comme, une sonde de température, une sonde infra-rouge, une thermopile, une thermistance, etc. Ces capteurs utilise un principe similaire, ils mesurent une grandeur physique en la comparent à une autre grandeur de même espèce prise comme unité (référence). La différence entre ces capteurs est la grandeur physique qu'ils utilisent comme référence.

Pour le traitement du signal, la sonde est connecté à un dispositif électronique qui vas effectuer une amplification, un filtrage et une conversion du signal analogique en un signal numérique.

La transmission de la valeur mesurée s’effectue en filaire ou sans fil. Pour la transmission filaire l'on utilise un câble Ethernet ou un câble USB. Pour la transmission sans fil on utilise le WIFI, le bluetooth, Le module RF 433MHz.

Dans le cas du projet "QuietCook" nous utilisons un thermomètre digital, le "DS18B20" fabriqué par Maxim integrated. Il apporte une organisation différente des 3 sous - fonctions.

#### Conclusion

La mesure de température se résume à la comparaison de 2 grandeurs physiques de même type. Une grandeur constante, qui sert de référence, que l'on vient comparé à une grandeur variable.