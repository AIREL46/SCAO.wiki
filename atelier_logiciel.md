# Atelier logiciel
Cet atelier logiciel complète celui édité sur Fablabo accessible par le lien [Atelier logiciel Fablabo](https://fablabo.net/index.php/Atelier_logiciel).
## Edition des étiquettes
suite à un problème avec glabels-3, avec l'aide de chatgpt, l'application est accessible avec la commande :

<code>flatpak run org.gnome.glabels-3</code>

## Version dégradé de mon projet sur Github
Suite à l'installation de Ubuntu 24.04 LTS, suivi du clonage de mon projet archivé sur la plateforme Github et d'une erreur de ma part lors
de ce clonage, je me retrouve avec une version dégradé de mon projet. Par contre, en remontant 2 commits en arrière, j'en retrouve la version
intégrale.

Les 2 numéros de commits successifs en date du 30/06/2025 qui ont induit cette dégradation sont : 
* **1 : 4095c99**
* **2 : ef8fcc6**

J'ai contacté Clément Ortiz qui m'a dépanné en me proposant la procédure suivante qui commence par l'installation de git-lfs que j'avais ommis de faire :
* <code>sudo apt update</code>
* <code>sudo apt install git-lfs</code>
* <code>mkdir SCAO_restore</code>
* <code>cd SCAO_restore</code>
* <code>git clone https://github.com/AIREL46/SCAO</code>
* <code>cd SCAO</code>
* <code>git revert ef8fcc6 --no-commit</code>
* <code>git commit -m "Revert suppression"</code>
* <code>git push origin master</code>
Les deux e-mails échangés avec Clément Ortiz sont :
* [1-Version dégradé de mon projet sur Github](https://github.com/AIREL46/SCAO/blob/master/atelier_logiciel/Version%20d%C3%A9grad%C3%A9%20de%20mon%20projet%20sur%20Github_1.pdf)
* [2-Version dégradé de mon projet sur Github](https://github.com/AIREL46/SCAO/blob/master/atelier_logiciel/Version%20d%C3%A9grad%C3%A9%20de%20mon%20projet%20sur%20Github_2.pdf)
## Restauration déjà-dup
[Voir la documentation Ubuntu](https://doc.ubuntu-fr.org/sauvegarde)

[Voir également sur Fablabo l'atelier logiciel](https://fablabo.net/index.php/Atelier_logiciel)

Lors de la restauration, il y a un risque (frauduleux) d'être orienté vers [google drive](https://fr.wikipedia.org/wiki/Google_Drive) qui consiste en un stockage sur le [cloud](https://fr.wikipedia.org/wiki/Cloud_computing). Pour l'éviter lors de la sauvegarde :
* choisir fichier local comme lieu de stockage
* désigner le répertoire : /media/airel/Elements
* sélectionner les répertoires et les fichiers
* lancer la sauvegarde.



