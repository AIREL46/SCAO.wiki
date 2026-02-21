# Prototypage du e‐rupteur filaire
## Objet
Dans le cadre du projet d'invention du Système de Cuisson Intelligente (SCI), l'objet du prototypage du e-rupteur filaire est la finalisation du prototype (2025).
## Constitution
Il reprend les éléments constitutifs de l'[e-r-wifi](https://github.com/AIREL46/SCAO/wiki/Prototypage-du-e-rupteur-e-r-wifi) ainsi que ceux [Dossier-de-modification-de-la-e-p-wifi](https://github.com/AIREL46/SCAO/wiki/Dossier-de-modification-de-la-e-p-wifi)
## Plan d'actions :
* Intégration dans le coffret électronique Transrack l'ensemble des sous-ensembles constituants sur : la platine, la face avant, à l'arrière du coffret.
## Coffret Transrack
### Face avant :
* 4 leds : verte pour 230V, verte pour le 230V secouru (230VS), orange pour la Dich, rouge pour failure.
* 1 bouton poussoir pour le Reset.
* une embase USB traversanteen magasin.
* une embase Ethernet traversante : TRU COMPONENTS - [Conrad 2388661 - 62](https://www.conrad.fr/fr/p/tru-components-tc-9554644-embase-femelle-rj45-a-montage-sur-panneau-d-forme-6-femelle-droit-nombre-de-poles-8p8c-noir-2388661.html?experience=b2c&qwer=Cj0KCQiA49XMBhDRARIsAOOKJHYUKqEAbFq09C1sLhXqh4KswVne5mN1sfxwgJpv73M5IgKugqPkTVMaAih1EALw_wcB&utm_source=google&utm_medium=cpc&utm_campaign=SH+-+FR+-+Performance+max+-+High&utm_id=17690685297&gad_source=1&gad_campaignid=22006254941&gclid=Cj0KCQiA49XMBhDRARIsAOOKJHYUKqEAbFq09C1sLhXqh4KswVne5mN1sfxwgJpv73M5IgKugqPkTVMaAih1EALw_wcB)
* un interrupteur double pour 230V et 230VS en magasin.
* 1 câble Ethernet 30 cm : [Conrad 1916907 - 62](https://www.conrad.fr/fr/p/lindy-47730-rj45-cable-reseau-cable-patch-cat-6-s-ftp-0-30-m-rouge-1-pc-s-1916907.html)
### Face arrière
### Regroupement sur un CI unique des fonctions suivantes :
* carte commande relais selon le projet kicad
[Carte commande relais Celduc](https://github.com/AIREL46/SCAO/blob/master/kicad/e-r-wifi/e-r-wifi.pro)
Accessible localement avec la commande :

<code>kicad SCAO/kicad/e-r-wifi/e-r-wifi.pro</code>
* liaison filaire
[Liaison filaire](https://github.com/AIREL46/SCAO/blob/master/kicad/e-r-wifi/e-r-wifi-lf/e-r-wifi-lf.pro)
Accessible localement avec la commande :

<code>kicad SCAO/kicad/e-r-wifi/e-r-wifi-lf/e-r-wifi-lf.pro</code>
* interface P230V selon le schéma 
![Interface P230V](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-r-wifi/interface_P230V.png)

[Interface P230V](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-r-wifi/interface_P230V.png)

* mesure de courant à l'aide du module [Phidgets 1122](https://www.phidgets.com/?tier=3&catid=3&pcid=14&prodid=93), il est alimenté par une tension de 5V (+ fil rouge, - fil noir), il délivre (fil blanc) une tension itc (intensité table cuisson) proportionnelle au courant traversé dans les deux foyers rayonnants de la table de cuisson. itc est appliqué sur l'entrée A5 du microcontrôleur MKR wifi 1010 qui effectue une conversion analogique-digitale.
Le [Mechanical drawing](https://www.phidgets.com/productfiles/1122/1122_0/Documentation/1122_0_Mechanical.pdf).

