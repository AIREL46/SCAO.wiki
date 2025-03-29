# Récupération des données de l'iPhone

Résultat de la commande lsusb avec l’Iphone connecté sur une entrée USB :
Bus 001 Device 006: ID 05ac:12a8 Apple, Inc. iPhone5/5C/5S/6

Ubuntu 20.04.6 LTS

Ubuntu 20.04.6 LTS et récupération de données iPhone
Des informations manquent sur la récupération de données iPhone spécifiquement pour Ubuntu 20.04.6 LTS. Cependant, en général, pour récupérer des données d'un iPhone sur Ubuntu, vous pouvez envisager d'utiliser des outils comme libimobiledevice, qui permet de gérer les appareils iOS sans avoir besoin d'iTunes. Voici quelques étapes générales :
    • Installer libimobiledevice : Cela peut être fait via le terminal avec la commande suivante :
      sudo apt install libimobiledevice-utils
    • Connecter l'iPhone : Branchez votre iPhone à l'ordinateur Ubuntu.
    • Accéder aux fichiers : Utilisez des commandes comme ifuse pour monter le système de fichiers de l'iPhone et accéder aux photos et vidéos.
Pour des fonctionnalités avancées de récupération de données, des logiciels tiers peuvent être nécessaires, mais leur compatibilité avec Ubuntu peut varier.

https://docs.libimobiledevice.org/libimobiledevice/latest/

En ligne de commande
Il faut, après avoir pensé à déverrouiller l'iphone (si oubli, il suffit de recommencer la commande) : 
idevicepair pair
Il faut aussi accepter sur le lecteur le message de confiance en votre propre PC et recommencer encore l'instruction ci-dessus. Enfin : 
sudo mkdir /media/$USER/ipod
sudo chown -R $USER /media/$USER/ipod
ifuse /media/$USER/ipod/
Dans ce dossier ipod (/media/$USER/ipod), se trouve ce qui est présent dans l'appareil. L'ipod est maintenant accessible comme un lecteur usb quelconque. 
Pour démonter correctement votre Iphone : 
fusermount -u /media/$USER/ipod/
