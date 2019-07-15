Plateforme Vidéo Rapsberry pi

## Objet
L'objet de la plateforme Vidéo Rapsberry pi est la réalisation des fonctions vidéos à partir d'une carte Rapsberry équipé d'un shield TV.
## Description
La réalisation de cette plateforme fait appel à :
* pour le matériel, d'une carte Raspberry Pi3 model B+ complétée d'une carte micro SD et d'un tuner TV DVB TV microHAT monté en shield sur le connecteur GPIO
* pour les OS, RAPSBIAN et LIBRELEC
* pour les applications, TVHEADEND et Kodi.
L'application TVHEADEND est installée dans l'environnement RASBIAN
## [Tutoriel "Premiere utilisation Raspberry Pi"](https://www.raspberrypi-france.fr/premiere-utilisation-raspberry-pi/)
## [how-to-stream-digital-tv-with-the-raspberry-pi-tv-hat](https://thepihut.com/blogs/raspberry-pi-tutorials/how-to-stream-digital-tv-with-the-raspberry-pi-tv-hat)
* New Out Of Box Software (NOOBS) is an easy operating system installation manager for the Raspberry Pi [NOOBS](https://www.raspberrypi.org/downloads/noobs/)
* Il est installé sur la carte micro-SD, 2 fichiers pose problème, recovery.img et recovery7.img, ils sont normalement exécutable, mais après les avoir copier ils ne sont plus et impossible de changer de statut avec la cde chmod.
## Carte SD
* Avec la commande lspci : 04:00.0 Unassigned class [ff00]: Realtek Semiconductor Co., Ltd. RTL8411B PCI Express Card Reader (rev 01)
* Avec carte SD "grand format" : impossible de l'identifier
* Avec carte micro-SD : miracle - l'identification est OK
* N.B. : la réponse à la commande lspci est la même dans les 2 cas (Unassigned class [ff00]).

## Récupération du wiki fablabo
Plate-forme vidéo
[capture vidéo](https://doc.ubuntu-fr.org/capture_video)
[capture video hdmi](https://doc.ubuntu-fr.org/capture_video_hdmi_sdi).
### Objectifs :
* récupérer les vidéos accumulées sur mon [lecteur-enregisteur](https://fr.wikipedia.org/wiki/Lecteur_enregistreur_de_DVD)
* récupérer les vidéos de mon [décodeur TNT](https://fr.wikipedia.org/wiki/D%C3%A9codeur_TNT) stockées sur une [clé USB](https://fr.wikipedia.org/wiki/Cl%C3%A9_USB)
* regrouper ces vidéos sur mon ordinateur portable qui fonctionne sous linux Ubuntu
* connecter l'ordinateur portable sur un écran à l'aide de la connectique [HDMI](https://fr.wikipedia.org/wiki/High-Definition_Multimedia_Interface)

### Constats :
* sur mon [lecteur-enregisteur](https://fr.wikipedia.org/wiki/Lecteur_enregistreur_de_DVD), j'ai copié 2 vidéos du [disque dur](https://fr.wikipedia.org/wiki/Disque_dur) vers le [lecteur](https://fr.wikipedia.org/wiki/Lecteur_de_disque_optique) et [graveur](https://fr.wikipedia.org/wiki/Graveur_de_disque_optique) de [DVD-RW](https://fr.wikipedia.org/wiki/DVD-RW), j'ai ensuite récupéré le DVD-RW pour essayer d'accéder à ses fichiers, sous Linux, puis sous windows. Résultats : rien, aucun fichier, etc...

Les caractéristiques du [lecteur-enregisteur](https://fr.wikipedia.org/wiki/Lecteur_enregistreur_de_DVD) Philips HDR3700 sont : 
* format d'enregistrement : +VR
* fréquence d'échantillonnage : 13.5 MHZ
* format de compression : [MPEG](https://fr.wikipedia.org/wiki/Moving_Picture_Experts_Group)
* Sortie vidéo analogique sur prise Péritel
* Sortie vidéo numérique sur prise HDMI

### Résultats :
* à partir du décodeur TNT, sur la clef USB, je récupère des fichiers [.mts](http://www.anymp4.fr/tutoriel/mts.html) que je peux lire avec totem ou VLC
* à partir du [lecteur-enregisteur](https://fr.wikipedia.org/wiki/Lecteur_enregistreur_de_DVD) Philips HDR3700, là c'est plutôt la catastrophe car je ne récupère rien d'intéressant pour le moment. J'ai connecté la sortie Vidéo analogique (péritel) à l'entrée de la [movie box deluxe](https://www.pinnaclesys.com/fr/). A partir du logiciel, il est possible d'effectuer une capture, le résultat est intelligible mais de très mauvaise qualité. Les réglages accessibles du format de capture sont :
* AVI ou MPEG, en qualité : bonne (M-JPEG normale), meilleure (M-JPEG Qualité plus, optimale (qualité DV supér., personnalisée (qualité définie par l'utilisateur) qui permet d'accéder à :
** compression : DV video encoder, PICVideo MJPEG Compressor, largeur et hauteur de l'image, etc...

### Recherches :
* [Capture video](https://doc.ubuntu-fr.org/capture_video)
* [capture HDMI](https://doc.ubuntu-fr.org/capture_video_hdmi_sdi)
* [matériels Blackmagic](https://www.blackmagicdesign.com/fr/products)
* [matériels AVerMedia DarkCrystal HD Driver for Linux](http://www.kernellabs.com/blog/?page_id=3895)
* [protection anticopie](https://fr.wikipedia.org/wiki/Protection_anticopie)
* [Macrovision](https://fr.wikipedia.org/wiki/Rovi_Corporation)

### Molotov : 
En référence à l'article de Planète Linux N°102, Molotov permet de regarder toutes les chaînes de la TNT sur un PC. Sous Linux, il n'y a pas d'installation, c'est un fichier [AppImage](https://fr.wikipedia.org/wiki/AppImage) qui fonctionne avec [libgconf](https://ubuntu.pkgs.org/16.04/ubuntu-main-i386/libgconf-2-4_3.2.6-3ubuntu6_i386.deb.html).