# Visioconférence du 27 février 2020
1) Présentation des participants

2) [Présentation du site internet](http://quiet-cook.com)

[Convention de mécénat de compétences](https://kolabee.eversign.com/document/dc9f29631b03484697e76f7d6d438df2-d6d861ac028b48309bb9ac2a208bbdcf/status)

3) SCC![Système de Cuisson Culinaire](https://github.com/AIREL46/SCAO/blob/master/wiki/SCC.png)

4) SCA![Système de Cuisson Automatisée](https://github.com/AIREL46/SCAO/blob/master/wiki/SCA.png)

5) SCI![Présentation du SCI](https://raw.githubusercontent.com/AIREL46/SCAO/master/wiki/sci.png)

6) Mickaël et Willy -> [A3C Presqu'île](https://fablabo.net/wiki/SCC#A3C_Presqu.27.C3.AEle)

7) La e-poignée![Assemblage de la e-p-wifi](https://raw.githubusercontent.com/willypmt/SCI/master/Images/Nomenclature1.png)

8) [Wiki et Procédure de récupération de la trame depuis Ubuntu](https://github.com/ClementOrtiz/meross-mkr1010/wiki)
# Visioconférence du 16 mars 2020

0) Impacts du coronavirus dans la vie quotidienne

1) Compte rendu hebdomadaire
* CR du 16 au 20/03/2020
* les faits marquants
* les liens vers wiki, tasks board,...
* nouvelles orientations, stratégie, points bloquants,...

2) Régulation automatique
![](https://github.com/AIREL46/SCAO/blob/master/Ping/LibreCAD/regulation_automatique.png)

3) [Tasks board](https://kolabee.eu.teamwork.com/#/projects/485617/tasks/board)
4) [Wiki](https://github.com/ClementOrtiz/meross-mkr1010/wiki)
# Visioconférence du 30 mars 2020
0) Coronavirus

1) Modifications du tutoriel : [Wiki](https://github.com/ClementOrtiz/meross-mkr1010/wiki)
* Personnaliser le schéma MITM avec la prise meross et la box
* Harmoniser le texte par rapport au nouveau schéma 
* Ettercap : modifier le cadre rouge pour le centrer sur Unified et non sur Bridged sniffing
* Select your network : indiquer qu'il ne s'agit pas forcément de eth0
* tcpdump --nn : supprimer le premier tiret de l'option
* Record frames : expliquer comment on récupère la trame et comment on l'insère dans le programme SCS.ino.

2) Schéma électrique du shield
![Schéma électrique](https://github.com/AIREL46/SCAO/raw/master/kicad/e-p-wifi-shield/e-p-wifi.png)

Le code SCS.ino doit être compatible à ce schéma.

3) Organisation des librairies :
* Les librairies communes sont déclarées par #include <_"nom de la librairie commune"_>, elles sont localisées dans le répertoire **/root/Arduino/libraries**
* les librairies locales sont déclarées par #include "_"nom de la librairie locale"_", elles sont localisées dans le même répertoire que le fichier code **.ino**, de plus le fichier .cpp se trouve dans ce même répertoire.

Cette organisation pose problème :

![organisation_librairies_locales](https://github.com/AIREL46/SCAO/blob/master/wiki/organisation_librairies_locales.png)
# Visioconférence du 6 avril 2020

0) Impacts du coronavirus dans la vie quotidienne

1) Optimisation du nombre d'heures hebdomadaire + récapitulatif depuis le début de la mission

2) Compte-rendu hebdomadaire
[CR](https://github.com/AIREL46/SCAO/blob/master/association/decasoft/cr_clement.pdf)

3) Task board :
* EDI
* Shield
* Sniffer
* Anti-rebond
# Visioconférence du 15 avril 2020
0) Impacts du coronavirus dans la vie quotidienne

1) [CR (ajouter les liens) + pointage horaire](https://github.com/AIREL46/SCAO/blob/master/association/decasoft/cr_pointage.pdf)

2) Task board :

3) [Modification du shield MKR wifi 1010](https://github.com/AIREL46/SCAO/wiki/Dossier-de-modification-de-la-e-p-wifi)
# Visioconférence du 20 avril 2020
0) Impacts du coronavirus dans la vie quotidienne

1) CR

2) Task board :

3) [Dossier de modification de la e-p-wifi](https://github.com/AIREL46/SCAO/wiki/Dossier-de-modification-de-la-e-p-wifi)
# Visioconférence du 27 avril 2020
0) Impacts du coronavirus dans la vie quotidienne

1) [Reçu au titre des dons](https://kolabee.eversign.com/document/80048c48b6204eb6ae6556adfacc6e8c-5a4b2e5d68b44eb1bfad45df90296397/status) Numéro d'ordre du reçu ?

2) [Sécurité informatique](https://github.com/AIREL46/SCAO/wiki/S%C3%A9curit%C3%A9-informatique)

3) [CR](https://github.com/AIREL46/SCAO/blob/master/association/decasoft/cr_s_20_24_avril.pdf)

4) [tasks](https://kolabee.eu.teamwork.com/#/projects/485617/tasks)

5) [wiki](https://github.com/ClementOrtiz/meross-mkr1010/wiki)

# Visioconférence du 04 mai 2020
a) Impacts du coronavirus dans la vie quotidienne


b) [CR](https://github.com/AIREL46/SCAO/blob/master/association/decasoft/cr_s_27_30_avril.pdf)

c) Intégration dans le programme e-p-wifi.ino (514 lignes) d'un programme.ino (SCS.ino - 210 lignes) dévelloppé par une tiers personne (Clément), dans l'exemple de SCS.ino, la répartition de ces lignes dans les chapitres  :
 * 1 - Introduction (header)
 * 2 - Initialisation des paramètres (global declarations)
 * 3 - Fonctions spécifiques
 * 4 - Fonction setup
 * 5 - Fonction loop

pose problème en terme de quantité de lignes à intégrer.

Une solution est proposée par l'[EPFL](http://www.didel.com/C/FichiersImportes.pdf).

Cette solution est-elle applicable ?

d) [tasks](https://kolabee.eu.teamwork.com/#/projects/485617/tasks)

e) [wiki](https://github.com/ClementOrtiz/meross-mkr1010/wiki)

# Visioconférence du 06 mai 2020
a) Impacts du coronavirus dans la vie quotidienne

b) Réponse (chômage partiel) de **Marie-Sarah Laroche** (Master 1 de droit privé à Paris) : 
"Il me semble en effet que le **préavis de 48h prévu par le n°2 de l’article 3 de la Convention de Mécénat n’a pas été respecté par Décasoft lorsque celle-ci a interrompu la mission par la mise au chômage partiel de Monsieur Ortiz.** La situation est exceptionnelle, en témoigne les décrets publiés les 16 et 25 mars sur l’activité partielle.

Outre ces mesures exceptionnelles j’ai également remarqué à l’article 6 de la Convention de mécénat (Obligation des parties), que les parties se sont engagées expressément (au numéro 3) à une obligation de moyen. L’article 1137 du code civil la définit comme l’obligation juridique en vertu de laquelle la partie s'engage à fournir tous les efforts nécessaires pour essayer d'atteindre l'objectif fixé. Par conséquent, le fait de ne pas atteindre un résultat précis n'engagera pas automatiquement la responsabilité du débiteur d'une obligation de moyen. **J’ai peur que cette mention d’obligation de moyen ne joue en la faveur de l’entreprise.**

De plus l’article 18 de la convention qui prévoit la juridiction compétente précise qu’en cas de différend, celui-ci devra faire l’objet d’une conciliation amiable.

Ainsi, peut-être devriez-vous contacter la société Kolabee, partie à la convention de mécénat, qui a notamment en vertu de l’article 5 un devoir d’assistance (article 5 de la convention) pour toute question relative à l’exécution de cette même convention."

c) [tasks](https://kolabee.eu.teamwork.com/#/projects/485617/tasks)

e) [wiki](https://github.com/ClementOrtiz/meross-mkr1010/wiki)
