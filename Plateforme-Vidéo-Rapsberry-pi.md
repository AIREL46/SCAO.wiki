Plateforme Vidéo Rapsberry pi

## Objet
L'objet de la plateforme Vidéo Rapsberry pi est la réalisation des fonctions vidéos à partir d'une carte Rapsberry équipé d'un shield TV
## [Tutoriel "Premiere utilisation Raspberry Pi"](https://www.raspberrypi-france.fr/premiere-utilisation-raspberry-pi/)
## [TVHAT pour regarder et enregistrer la TNT avec le Raspberry Pi](https://www.framboise314.fr/tvhat-pour-regarder-et-enregistrer-la-tnt-avec-le-raspberry-pi/)
## Carte SD
* Avec la commande lspci : 04:00.0 Unassigned class [ff00]: Realtek Semiconductor Co., Ltd. RTL8411B PCI Express Card Reader (rev 01)
* Avec carte SD "grand format" : impossible de l'identifier
* Avec carte micro-SD : miracle - l'identification est OK
* N.B. : la réponse à la commande lspci est la même dans les 2 cas (Unassigned class [ff00]).

## Objectifs :
* récupérer les vidéos accumulées sur mon [lecteur-enregisteur](https://fr.wikipedia.org/wiki/Lecteur_enregistreur_de_DVD)
* récupérer les vidéos de mon [décodeur TNT](https://fr.wikipedia.org/wiki/D%C3%A9codeur_TNT) stockées sur une [clé USB](https://fr.wikipedia.org/wiki/Cl%C3%A9_USB)
* regrouper ces vidéos sur mon ordinateur portable qui fonctionne sous linux Ubuntu
* connecter l'ordinateur portable sur un écran à l'aide de la connectique [HDMI](https://fr.wikipedia.org/wiki/High-Definition_Multimedia_Interface)