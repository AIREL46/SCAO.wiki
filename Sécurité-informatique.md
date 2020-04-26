# Firewall #
En référence à Wikipédia.fr le [Firewall](https://fr.wikipedia.org/wiki/Pare-feu_(informatique)) est un logiciel permettant de faire respecter la politique de sécurité du réseau.

![Firewall](https://upload.wikimedia.org/wikipedia/commons/3/38/Firewall_%28networking%29.png)

Source : https://upload.wikimedia.org/wikipedia/commons/3/38/Firewall_%28networking%29.png

En référence à la revue _Planète Linux N°114_, à son article intitulé _"Le VPN pour protéger ses communications"_. Le paragraphe intitulé _"Les avantages du Firewall"_ préconise l'utilisation de l'outil gufw, l'interface graphique du pare-feu **UFW** (**U**ncomplicated **F**ire**W**all). Il permet de manipuler le par-feu "netfilter" du noyau. Cet outil est documenté sur le wiki [Ubuntu.fr](https://doc.ubuntu-fr.org/gufw). _"Gufw est livré avec trois profil (Homme, Public et Office), deux contrôles pour les paquets entrants/sortants et un grand interrupteur marche/arrêt."_ Après installation et lancement de gufw, le profil est unique et s'appelle "Dosier_personnel", par défaut l'interrupteur n'est pas actionné, en grisé : entrant=refuser et sortant=autoriser. J'actionne l'interrupteur le logo prends ses couleurs et les indications entrant et sortant ne sont plus grisées. Je quitte gufw en laissant le par-feu actionné.
# Virtual Private Network (VPN) #
En référence à Wikipédia, du site français, un [VPN](https://fr.wikipedia.org/wiki/R%C3%A9seau_priv%C3%A9_virtuel), est un système permettant de créer un lien direct entre des ordinateurs distants, qui isole leurs échanges du reste du trafic se déroulant sur des réseaux de télécommunication publics. 
![VPN](https://upload.wikimedia.org/wikipedia/commons/0/0f/VPN_site-to-site.jpg)
Source : https://upload.wikimedia.org/wikipedia/commons/0/0f/VPN_site-to-site.jpg

En référence à Wikipédia, du site anglais, un [VPN](https://en.wikipedia.org/wiki/Virtual_private_network) extends a private network across a public network and enables users to send and receive data across shared or public networks as if their computing devices were directly connected to the private network.
![VPN](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e8/VPN_overview-en.svg/1920px-VPN_overview-en.svg.png)
Source :
https://upload.wikimedia.org/wikipedia/commons/thumb/e/e8/VPN_overview-en.svg/1920px-VPN_overview-en.svg.png