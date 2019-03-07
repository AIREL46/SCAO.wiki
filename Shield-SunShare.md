# Etat des lieux
## Croquis de l'installation
![Croquis de l'intallation](https://github.com/AIREL46/SCAO/blob/master/wiki/croquis-sunshare.png)
## RS 485
* La norme RS-485 ne précise et ne recommande aucun protocole de communication.
*  La transmission se fait sur une ligne électrique, en pratique une paire torsadée, par des variations de tension en mode différentiel.
* J'en déduis que l'onduleur doit transmettre périodiquement des informations de manière similaire au compteur linky.
* L'onduleur met à disposition 3 sorties (+T/R, -T/R et RTN).
* A priori le [module PiTinfo V1.2](http://hallard.me/category/tinfo/) conviendrait pour interfacer les 2 signaux (+T/R et -T/R) la sortie RTN serait soit, non utilisée, soit relié à la masse du module PiTinfo.
* [RS 485 Wikipédia (en)](https://en.wikipedia.org/wiki/RS-485)
* [RS 485 Wikipédia (fr)](https://fr.wikipedia.org/wiki/EIA-485)
## Liste des liens :
* [Projet SunShare](https://pad.lamyne.org/s/H1AyUjmI7#)
* [Wikipédia Linky](https://fr.wikipedia.org/wiki/Linky)
* [Compeur Linky](https://particuliers.engie.fr)
* [Schéma d’un système photovoltaïque d’autoconsommation relié au réseau](https://particuliers.engie.fr/electricite/conseils-electricite/photovoltaique/schema-panneau-photovoltaique.html)
* [Module Téléinfo USB](http://gce-electronics.com/fr/usb/655-module-teleinfo-usb.html)
* [Compteur KE3201](https://www.gotronic.fr/art-compteur-electrique-monophase-ke3201-385.htm)
* [Raspberry](https://www.raspberrypi.org/)
* [Raspberry electrical-specifications](http://www.mosaic-industries.com/embedded-systems/microcontroller-projects/raspberry-pi/gpio-pin-electrical-specifications)
* [ABB](https://new.abb.com/power-converters-inverters/fr/solar)
* [Onduleur ABB PVI3.0](https://www.alma-solarshop.fr/154-onduleur-abb?gclid=EAIaIQobChMI1_7D_LSV3wIVrQrTCh38DAH5EAAYAyAAEgLjAPD_BwE#/)
* [Module PiTinfo V1.2](http://hallard.me/category/tinfo/)
* [PiTinfo V1.2 - Electrical drawing](https://raw.githubusercontent.com/hallard/teleinfo/master/PiTInfo/PiTlnfo-V1.2-smd-sch.png)
* [Périmêtre d'équilibre](https://www.rte-france.com/sites/default/files/plaquette_dispositif_re_2.pdf)
## Test du pit info :
* [pitinfo-de-ch2i](https://pad.lamyne.org/s/H1AyUjmI7#pitinfo-de-ch2i-charles-hallard)