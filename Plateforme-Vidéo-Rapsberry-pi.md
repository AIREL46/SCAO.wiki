Plateforme Vidéo Rapsberry pi

## Objet
L'objet de la plateforme Vidéo Rapsberry pi est la réalisation des fonctions vidéos à partir d'une carte Rapsberry équipé d'un shield TV
## [Tutoriel "Premiere utilisation Raspberry Pi"](https://www.raspberrypi-france.fr/premiere-utilisation-raspberry-pi/)
## [Tutoriel "Installer Ubuntu Mate sur Raspberry Pi"](https://www.raspberrypi-france.fr/installer-ubuntu-mate-sur-raspberry-pi/)
## Carte SD
Avec la commande lspci :
04:00.0 Unassigned class [ff00]: Realtek Semiconductor Co., Ltd. RTL8411B PCI Express Card Reader (rev 01)
Sur Internet :
[Bug](https://bugs.launchpad.net/ubuntu/+source/linux/+bug/1746837)
Bug Description : The latest kernel upgrade seems to break the driver (Ubuntu 4.4.0-112.135-generic 4.4.98).
Sur ordinateur ASUS :+1: 
* avec la command uname -r la version du kernel est : 4.15.0-45-generic
* avec la command uname -a Linux airel-System-Product-Name 4.15.0-45-generic #48-Ubuntu SMP Tue Jan 29 16:28:13 UTC 2019 x86_64 x86_64 x86_64 GNU/Linux

L'exécution de la commande apport-collect 1746837

amène au [launchpad.net](Linux airel-System-Product-Name 4.15.0-45-generic #48-Ubuntu SMP Tue Jan 29 16:28:13 UTC 2019 x86_64 x86_64 x86_64 GNU/Linuxhttps://launchpad.net/+authorize-token?oauth_token=GZRm8FfRcgl2PlCCHtxk&allow_permission=DESKTOP_INTEGRATION)