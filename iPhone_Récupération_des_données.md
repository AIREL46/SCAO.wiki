# Récupération des données de l'iPhone :
* Connecter l'iPhone sur l'une des entrées USB de l'ordinateur
* Exécuter la commande <code>lsusb</code>
* Parmi les différents résultats, celui de l'iPhone est : <code>Bus 001 Device 006: ID 05ac:12a8 Apple, Inc. iPhone5/5C/5S/6</code>
* Pour connaitre la version Ubuntu, exécuter la commande <code>lsb_release -d</code>
* Le résultat est : <code>Ubuntu 20.04.6 LTS</code>
* Sur Internet, établir la requête suivante : <code>Ubuntu 20.04.6 LTS et récupération de données iPhone</code>
* Le résultat est le suivant : Des informations manquent sur la récupération de données iPhone spécifiquement pour Ubuntu 20.04.6 LTS. Cependant, en général, pour récupérer des données d'un iPhone sur Ubuntu, vous pouvez envisager d'utiliser des outils comme libimobiledevice, qui permet de gérer les appareils iOS sans avoir besoin d'iTunes. Voici quelques étapes générales :
    * Installer libimobiledevice : Cela peut être fait via le terminal avec la commande suivante :
      <code>sudo apt install libimobiledevice-utils</code>
    * Connecter l'iPhone : Branchez votre iPhone à l'ordinateur Ubuntu.
    * Accéder aux fichiers : Utilisez des commandes comme <code>ifuse</code> pour monter le système de fichiers de l'iPhone et accéder aux photos et vidéos.
Pour des fonctionnalités avancées de récupération de données, des logiciels tiers peuvent être nécessaires, mais leur compatibilité avec Ubuntu peut varier.
* Pour plus de détails, accéder au site : <code>https://docs.libimobiledevice.org/libimobiledevice/latest/</code>
* En ligne de commande, il faut, après avoir pensé à déverrouiller l'iphone (si oubli, il suffit de recommencer la commande) : <code>idevicepair pair</code>, Il faut aussi accepter sur le lecteur le message de confiance en votre propre PC et recommencer encore l'instruction ci-dessus.
* Enfin, créer un nouveau répertoire ipod avec la commande <code>sudo mkdir /media/$USER/ipod</code>
* Si le propriétaire est sudo, exécuter la commande : <code>sudo chown -R $USER /media/$USER/ipod</code>
* Pour monter le système de fichiers de l'iPhone, exécuter la commande : <code>ifuse /media/$USER/ipod/</code>
* Dans ce dossier ipod (/media/$USER/ipod), se trouve ce qui est présent dans l'appareil. L'ipod est maintenant accessible comme un lecteur usb quelconque. Pour démonter correctement votre Iphone, exécuter la commande : <code>fusermount -u /media/$USER/ipod/</code>.
