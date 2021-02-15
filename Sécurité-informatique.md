En référence à Wikipédia, _la [sécurité informatique](https://fr.wikipedia.org/wiki/S%C3%A9curit%C3%A9_des_syst%C3%A8mes_d%27information), est l’ensemble des moyens techniques, organisationnels, juridiques et humains nécessaires à la mise en place de moyens visant à empêcher l'utilisation non autorisée, le mauvais usage, la modification ou le détournement du système d'information._

_De nombreux moyens techniques peuvent être mis en œuvre pour assurer cette sécurité._

Dans notre cas, il s'agit d'assurer la sécurité informatique d'ordinateurs de type PC dont le système d'exploitation est Linux Ubuntu.

Les moyens développés dans les paragraphes qui suivent sont principalement :
* Le site Cybernews
* Navigateur
* Firewall
* Messagerie
* anti-virus
* chiffrement
* VPN.

La rédaction de cet article s'appuie sur ceux de la revue [Planète Linux](https://www.journaux.fr/planete-linux_linux_informatique_89471.html) rédigé principalement par [Arnaud Faque](https://www.eyrolles.com/Accueil/Auteur/arnaud-faque-113997/) et Laurent Roux ainsi que d'un article Ouest France _"Si mon mail a été piraté que faire ?"_ du 15/02/2021.
# Le site Cybernews #
Le site Cybernews permet de vérifier si son adresse e-mail a été corrompue, selon la procédure suivante :
* accéder au site à l'aide du lien [Cybernews](https://cybernews.com/personal-data-leak-check/)
* taper l'adresse e-mail.
![Cybernews](https://github.com/AIREL46/SCAO/blob/master/wiki/cybernews.png)
# Le navigateur Firefox #
En référence à la revue [Planète linux](https://www.journaux.fr/planete-linux_linux_informatique_89471.html), plusieurs articles sont consacrés à [firefox](https://fr.wikipedia.org/wiki/Mozilla_Firefox), le n°109 en particulier. Cet article est intitulé "''Verrouiller Firefox''" explique comment configurer ce navigateur pour un meilleur respect de la vie privée en ligne. Dans le n°102, un autre article intitulé "''Les bons réflexes pour se rendre moins visible''" complète cette approche.

En résumé, les paramètres de cette configuration sont accessibles par 2 moyens :
* Menu - Préférences
* Saisir dans la zone URL : <code>about:config</code>.
Il est conseillé d'être prudent en modifiant ces paramètres, surtout avec le 2ème moyen qui donne accès à une liste impressionnante.

# Firewall #
En référence à Wikipédia.fr le [Firewall](https://fr.wikipedia.org/wiki/Pare-feu_(informatique)) est un logiciel permettant de faire respecter la politique de sécurité du réseau.

![Firewall](https://upload.wikimedia.org/wikipedia/commons/3/38/Firewall_%28networking%29.png)

Source : https://upload.wikimedia.org/wikipedia/commons/3/38/Firewall_%28networking%29.png

En référence à la revue _Planète Linux N°114_, à son article intitulé _"Le VPN pour protéger ses communications"_. Le paragraphe intitulé _"Les avantages du Firewall"_ préconise l'utilisation de l'outil gufw, l'interface graphique du pare-feu **UFW** (**U**ncomplicated **F**ire**W**all). Il permet de manipuler le par-feu "netfilter" du noyau. Cet outil est documenté sur le wiki [Ubuntu.fr](https://doc.ubuntu-fr.org/gufw). _"Gufw est livré avec trois profil (Homme, Public et Office), deux contrôles pour les paquets entrants/sortants et un grand interrupteur marche/arrêt."_ Après installation et lancement de gufw, le profil est unique et s'appelle "Dosier_personnel", par défaut l'interrupteur n'est pas actionné, en grisé : entrant=refuser et sortant=autoriser. J'actionne l'interrupteur le logo prends ses couleurs et les indications entrant et sortant ne sont plus grisées.

Tous les services sortants sont autorisés, par contre, les services entrants sont refusés. Pour attribuer l'exclusivité à l'un des services, Dropbox par exemple, _dans le panneau de configuration, cliquer sur règles, puis sur catégorie, choisissez Réseau, dans la sous-catégorie Transfert de fichiers et dans application Dropbox. Enfin cliquer sur le bouton ajouter._
En final, nous obtenons la fenêtre ci-dessous, _vous voyez non pas une règle mais deux règles ajoutées pour tenir compte des adresses ipv4 et ipv6._

![gufw](https://github.com/AIREL46/SCAO/blob/master/wiki/gufw.png)

Je quitte gufw en laissant le par-feu actionné.
# Virtual Private Network (VPN) #
En référence à Wikipédia, du site français, un [VPN](https://fr.wikipedia.org/wiki/R%C3%A9seau_priv%C3%A9_virtuel), est un système permettant de créer un lien direct entre des ordinateurs distants, qui isole leurs échanges du reste du trafic se déroulant sur des réseaux de télécommunication publics. 
![VPN](https://upload.wikimedia.org/wikipedia/commons/0/0f/VPN_site-to-site.jpg)
Source : https://upload.wikimedia.org/wikipedia/commons/0/0f/VPN_site-to-site.jpg

En référence à Wikipédia, du site anglais, un [VPN](https://en.wikipedia.org/wiki/Virtual_private_network) extends a private network across a public network and enables users to send and receive data across shared or public networks as if their computing devices were directly connected to the private network.
![VPN](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e8/VPN_overview-en.svg/1920px-VPN_overview-en.svg.png)
Source :
https://upload.wikimedia.org/wikipedia/commons/thumb/e/e8/VPN_overview-en.svg/1920px-VPN_overview-en.svg.png

En référence à la revue _Planète Linux N°114_, à son article intitulé _"Le VPN pour protéger ses communications"_ permet d'aborder, de comprendre les VPN et en final d'en choisir un.

Pour concrétiser ce VPN, j'ai contacté 1&1 Ionos, il propose pour 6€ par mois (2020) un **serveur** de 60 GO équipé de 512 MO de RAM. Sur ce serveur, il convient d'installer **OpenVPN** (ou un autre VPN), la même installation est à prévoir sur le PC concerné. Cette offre fait l'objet d'un contrat séparé qui s'additionne au contrat actuel **starter mutualisé** qui coûte 3.59 € par mois. Ce même serveur peut bien sûr être mis à contribution pour réaliser d'autres fonctionnalités comme le sauvegardes quotidiennes.