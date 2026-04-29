# Prototypage de la e-poignée filaire
## Objet
Dans le cadre du projet d'invention du Système de Cuisson Intelligente (SCI), l'objet du prototypage de la e-poignée filaire est la finalisation du prototype.
## Constitution
Elle reprend les éléments constitutifs du [Dossier de modification de la e-p-wifi](https://github.com/AIREL46/SCAO/wiki/Dossier-de-modification-de-la-e-p-wifi) en abandonnant la fonction de communication wifi ainsi que la batterie LI-ON.
## Plan d'actions :
* Refaire le circuit imprimé "Shield du MKR wifi 1010" en supprimant la batterie LI-ON et en intégrant l'interface de communication filaire (précédemmment monté sur un shield en empilement de celui du MKR wifi 1010). Voir également à la suppression des deux micro-switchs, du bouton poussoir et de l'interrupteur de mise en route.
* Installer le top.
* Refaire les pièces produites en impression 3D avec finition peinture et laque.
### Refaire le circuit imprimé "Shield du MKR wifi 1010"
La réalisation est confiée à Atexa Electronique atexa@wanadoo.fr, le dossier qui accompagne est constitué de : 
#### Le schéma électrique ci-dessous :

![Schéma électrique du shield mkr_wifi_1010 - version filaire](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-filaire/e-p-filaire.png)

[Schéma électrique du shield mkr_wifi_1010 - version filaire](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-filaire/e-p-filaire.png)

#### Une esquisse du CI qui indique ses dimensions ainsi que l'implantation des principaux composants :

![Esquisse du CI](https://github.com/AIREL46/SCAO/blob/master/Ping/LibreCAD/MKR1010-shield.png)

Cette esquise est réalisée à partir des fichiers suivants :
  * [La datasheet du MKR wifi 1010](https://docs.arduino.cc/resources/datasheets/ABX00023-datasheet.pdf), cette datasheet est donnée ici pour information. les schémas mécaniques des pages 10 et 11 ne sont pas fiables (manque de précision des dimensions) et je préfère garder et compléter les schémas mis en place initialement par mes soins.
  * <code>SCAO/Ping/LibreCAD/MKR1010.dxf</code>
  * <code>SCAO/Ping/LibreCAD/MKR1010-shield.dxf</code>
  * <code>SCAO/kicad/e-p-wifi-shield/e-p-wifi.kicad_pro</code>

#### une nomemclature :

![Nomemclature](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-filaire/nono_shield_mkr_wifi_1010_filaire.png)

[Nomemclature](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-filaire/nono_shield_mkr_wifi_1010_filaire.png)

#### L'interface speaker

![Interface speaker](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-p-wifi/b_speaker.png)
[Interface speaker](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-p-wifi/b_speaker.png)

### Réalisation et test du Shield du MKR wifi 1010
#### Réalisation par Atexa électronique
![Crédit photo : Régis Leruste - Shield du MKR wifi 1010 - Version filaire](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-filaire/shield_mkr_wifi_1010.JPG)

[Crédit photo : Régis Leruste - Shield du MKR wifi 1010 - Version filaire](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-filaire/shield_mkr_wifi_1010.JPG)

#### Tests du shield MKR wifi 1010
Je connecte la plateforme MKR wifi 1010 montée sur le shield. C'est là que je m'aperçois d'une erreur concernant l'orientation de la plateforme. Pour fonctionner correctement, elle nécessite une rotation de 180°. cette erreur devra être corrigée, par contre, les tests peuvent continuer en montant correctement la plateforme.

##### Tests des leds :
* Appliquer 3.3V en D5 → Allumage de la diode D1 verte → OK
* Appliquer 3.3V en D6 → Allumage de la diode D4 jaune → OK
* Appliquer 3.3V en D7 → Allumage de la diode D3 rouge → OK
* Appliquer 3.3V en A4 → Allumage de la diode D2 bleue → OK
##### Tests de la connectique Ethernet (Prise RJ45 câblée en T568B)
* 1 GND (blanc-orange) → OK
* 2 VCC → 3.3V (orange) → OK
* 3 GND (blanc-vert) → OK
* 4 Reset → Reset (bleu) → OK
* 5 5V → 5V (blanc-bleu) → OK
* 6 P230V → A6 (vert) → OK
* 7 itc → A5 (blanc-marron) → OK
* 8 cde relais  → A3 (marron) → OK

##### Tests de l'interface thermomêtre
* Vérifier la continuité entre le 2 de J1 et D3 → OK
* Mesurer entre le 2 et le 3 de J1 la présence d'une résistance de 4.7 Kohms  → 4.671 kohms
##### Tests du 5V
* Appliquer 5V 
* mesurer la tension sur A1 → 2.491 V (pour une valeur théorique de 2.5 V)
##### Tests du 3.3V
* Appliquer 3.3V 
* mesurer la tension sur A0 → 1.649 V (pour une valeur théorique de 1.65 V)
* mesurer la tension sur le 3 de J1. → 3.291 V (pour une valeur théorique de 3.3 V).
* tester la mesure de température à l'aide du programme de test ?.ino téléveré dans le MKr wifi 1010, le résultat est OK.
##### Test du speaker
* téléverser le programme [test_speaker.ino](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-p-wifi/test_speaker/test_speaker.ino). Résultat : le speaker fonctionne correctement.
#### Nouvelle commande Atexa
* le schéma électrique reste identique :

![Schéma électrique du shield MKR wifi 1010 en version filaire - Régis Leruste](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-filaire/e-p-filaire.png)

[Schéma électrique du shield MKR wifi 1010 en version filaire - Régis Leruste](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-filaire/e-p-filaire.png)

* l'esquisse (schéma mécanique) est modifié pour indiquer la position de la pin AREF par rapport au shield MKR wifi 1010

![Esquisse du shield MKR wifi 1010 en version filaire - Régis Leruste](https://github.com/AIREL46/SCAO/blob/master/Ping/LibreCAD/MKR1010-shield.png)

[Esquisse du shield MKR wifi 1010 en version filaire - Régis Leruste](https://github.com/AIREL46/SCAO/blob/master/Ping/LibreCAD/MKR1010-shield.png)

* la nomenclature reste inchangée :

![Nomenclature du shield MKR wifi 1010 en version filaire - Régis Leruste](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-filaire/nono_shield_mkr_wifi_1010_filaire.png)

[Nomenclature du shield MKR wifi 1010 en version filaire - Régis Leruste](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-filaire/nono_shield_mkr_wifi_1010_filaire.png)

* l'implantation TOP fournie par Atexa :

![Implantation TOP du shield MKR wifi 1010 en version filaire - Atexa électronique](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-filaire/implantation_TOP.png)

[Implantation TOP du shield MKR wifi 1010 en version filaire - Atexa électronique](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-filaire/implantation_TOP.png)
#### Nouvelle commande LNA
##### Emboîtement des 4 plots du logo dans les 4 cylindres du top
La problématique est l'ajustement des différents rayons afin d'obtenir un assemblage correct. Le représentation ci-dessous met en évidence ces différents rayons :

![Emboîtement du plot dans le cylindre - Régis Leruste - Openscad](https://github.com/AIREL46/SCAO/blob/master/Ping/openscad/willy/plot_cylindre.png)

[Emboîtement du plot dans le cylindre - Régis Leruste - Openscad](https://github.com/AIREL46/SCAO/blob/master/Ping/openscad/willy/plot_cylindre.png)
##### La couleur et les quantités:
La couleur proposée est le rouge groseille pour toutes les pièces, les exeptions :
* les 4 plots du top
* l'intérieur des cylindres verticaux de la jupe
* les entretoises.
* La composition **RVB** du rouge groseille est : **207,10,29**.
Suite aux échanges avec LNA, le rouge groseille n'est pas retenu et il est remplacé par le **rouge trafic** correspondant au **RAL 3020**, voir le [nuancier RAL](https://www.toutes-les-couleurs.com/nuancier-ral.php).
* Les quantités sont : unitaires pour la jupe, le top et le logo, huit pour les entretoises.
##### Fichiers .stl communiqués à LNA :
* fichier de la jupe : [SCAO/Ping/openscad/willy/jupe_wifi.stl](https://github.com/AIREL46/SCAO/blob/master/Ping/openscad/willy/jupe_wifi.stl), un fichier.png permet la visualisation de ce fichier :

![La jupe - Régis Leruste](https://github.com/AIREL46/SCAO/blob/master/Ping/openscad/willy/jupe_wifi.png)

[La jupe - Régis Leruste](https://github.com/AIREL46/SCAO/blob/master/Ping/openscad/willy/jupe_wifi.png)

* fichier du top : [Le top - Régis Leruste](https://github.com/AIREL46/SCAO/blob/master/Ping/openscad/willy/top.stl), un fichier.png permet la visualisation de ce fichier :

![Le top - Régis Leruste](https://github.com/AIREL46/SCAO/blob/master/Ping/openscad/willy/top.png)

[Le top - Régis Leruste](https://github.com/AIREL46/SCAO/blob/master/Ping/openscad/willy/top.png)

* fichier du logo : [SCAO/Ping/openscad/willy/Logo.stl](https://github.com/AIREL46/SCAO/blob/master/Ping/openscad/willy/Logo.stl), un fichier.png permet la visualisation de ce fichier :

![Le logo - Régis Leruste](https://github.com/AIREL46/SCAO/blob/master/Ping/openscad/willy/Logo.png)

[Le logo - Régis Leruste](https://github.com/AIREL46/SCAO/blob/master/Ping/openscad/willy/Logo.png)

* fichier de l'entretoise : [SCAO/Ping/openscad/willy/ent_R.stl](https://github.com/AIREL46/SCAO/blob/master/Ping/openscad/willy/ent_R.stl), un fichier.png permet la visualisation de ce fichier :

![L'entretoise - Régis Leruste](https://github.com/AIREL46/SCAO/blob/master/Ping/openscad/willy/ent_R.png)

[L'entretoise - Régis Leruste](https://github.com/AIREL46/SCAO/blob/master/Ping/openscad/willy/ent_R.png)

### Assemblage de la e-poignée filaire

![Assemblage de la e-poignée filaire - Crédit photo : Régis Leruste](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-filaire/e-p-filaire.JPG)

[Assemblage de la e-poignée filaire - Crédit photo : Régis Leruste](https://github.com/AIREL46/SCAO/blob/master/kicad/e-p-filaire/e-p-filaire.JPG)
### Etat des lieux du logiciel e-p-wifi.ino et de ses fichiers associés
Ensemble des fichiers et sous-répertoires du répertoire SCAO/Arduino/e-p-wifi :

**Programme principal : <code>e-p-wifi.ino</code>**

**Librairies locales :**

<code>1_communs.h
1_def_mat.h
a_ihm.h
arduino_secrets.h
b_speaker.h
c_acq_temp.h
d_mes_tensions.h
e_bite.h
f_communication.h
g_horo_chrono.h
g_wifi_rtc.h
h_bilan_eng.h
i_reg_temp.h
j_visu_ech.h
k_sleep.h</code>

**Fichiers .bin et elf :**

<code>e-p-wifi.arduino.samd.mkrwifi1010.bin
e-p-wifi.arduino.samd.mkrwifi1010.elf</code>

**Tutoriel :**

<code>tutoriel.txt</code>

**Autres fichiers :**

<code>b_speaker.pdf
b_speaker.png
isp.png
e-p-wifi.csv
e-p-wifi.ods
isp.JPG
stsp.odt</code>

**Répertoires :**

<code>dia
flash_from_SD
test_led
test_speaker
test_temp</code>

### Création du logiciel e-p-filaire.ino et de ses fichiers associés

![Synoptique du SCI filaire](https://github.com/AIREL46/SCAO/blob/master/wiki/sci_filaire.png)

[Synoptique du SCI filaire](https://github.com/AIREL46/SCAO/blob/master/wiki/sci_filaire.png)

Les étapes de cette création sont :
* Création d'un nouveau répertoire : <code>SCAO/Arduino/e-p-filaire</code>
* Dans ce répertoire, copier le contenu : <code>SCAO/Arduino/e-p-wifi</code>
* Supprimer les fichiers inutiles
* Modification des fichiers.

L'organisation du logiciel du SCI repose sur ****trois principes****. ****Le premier**** est une bonne pratique de programmation, quand les programmes deviennent longs et que des parties de programmes sont utilisables dans différents programmes, est de mettre les définitions, fonctions, modules dans des fichiers séparés et les appeler avec l'ordre <code>#include</code>. Le mécanisme est bien connu pour les librairies Arduino, qui sont dans une zone mémoire réservée et connue du compilateur. Dans notre cas, on parlera alors de programme principal, e-p-filaire.ino, et de plusieurs programmes élémentaires (ou fonctions élémentaires, ou librairies locales, ou modules logiciels) qui ont pour extension .h (voir le diagramme d'organisation des logiciels Arduino). ****Le second**** est l'édition en cinq parties de ces deux catégories de programmes intitulées (voir :
* **1 Introduction** qui comporte uniquement un texte de présentation du programme. Cette introduction est précédée par la citation de son auteur et de ses droits.
* **2 Initialisation** des paramêtres qui comme son nom l'indique initialize les différents paramêtres nécessaires au programme, il s'agit d'une série d'instructions exécutées une seule fois.
* **3 Fonctions spécifiques** qui comme son nom l'indique correspond à des fonctions spécifiques contenant une séries d'instructions exécutées à chaque fois que la fonction est appellée. N.B. : les fonctions spécifiques peuvent être inclues dans le programme principal quand elles sont courtes où dans d'autres fichiers comme expliqué ci-dessus.
* **4 Setup** qui comporte une série d'instructions exécutées une seule fois.
* **5 Loop** qui comporte une série d'instructions exécutées à chaque itération (30 secondes pour le SCI).

**Le troisième** est spécifique de ce projet et consiste en l'enchaînement des modules logiciels de l'<code>e-p-filaire.ino</code>.

#### Organisation des logiciels Arduino
![Organisation des logiciels Arduino](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-p-filaire/dia/organisation_arduino_files.png)

[Organisation des logiciels Arduino](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-p-filaire/dia/organisation_arduino_files.png)

#### Edition des logiciels Arduino
![Edition des logiciels Arduino](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-p-filaire/dia/edition_logiciel_arduino.png)

[Edition des logiciels Arduino](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-p-filaire/dia/edition_logiciel_arduino.png)

#### Enchainement des modules logiciels e-p-filaire
![Enchainement des modules logiciels](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-p-filaire/dia/modules_logiciel.png)

[Enchainement des modules logiciels](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-p-filaire/dia/modules_logiciel.png)
##### e-p-filaire.ino
Lien d'accès Github au fichier : [e-p-filaire.ino](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-p-filaire/e-p-filaire.ino)

Lien d'accès local au fichier : <code>SCAO/Arduino/e-p-filaire/e-p-filaire.ino</code>
##### communs.h
Lien d'accès Github au fichier : [communs.h](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-p-filaire/communs.h)

Lien d'accès local au fichier : <code>SCAO/Arduino/e-p-filaire/communs.h</code>
##### def_mat.h
Lien d'accès Github au fichier : [def_mat.h](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-p-filaire/def_mat.h)

Lien d'accès local au fichier : <code>SCAO/Arduino/e-p-filaire/def_mat.h</code>
##### a_ihm.h
Lien d'accès Github au fichier : [a_ihm.h](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-p-filaire/a_ihm.h)

Lien d'accès local au fichier : <code>SCAO/Arduino/e-p-filaire/a_ihm.h</code>
##### b_speaker.h
Lien d'accès Github au fichier : [b_speaker.h](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-p-filaire/b_speaker.h)

Lien d'accès local au fichier : <code>SCAO/Arduino/e-p-filaire/b_speaker.h</code>
##### c_acq_temp.h
Lien d'accès Github au fichier : [c_acq_temp.h](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-p-filaire/c_acq_temp.h)

Lien d'accès local au fichier : <code>SCAO/Arduino/e-p-filaire/c_acq_temp.h</code>
##### d_mes_tensions.h
Lien d'accès Github au fichier : [d_mes_tensions.h](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-p-filaire/d_mes_tensions.h)

Lien d'accès local au fichier : <code>SCAO/Arduino/e-p-filaire/d_mes_tensions.h</code>
##### e_bite.h
Lien d'accès Github au fichier : [e_bite.h](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-p-filaire/e_bite.h)

Lien d'accès local au fichier : <code>SCAO/Arduino/e-p-filaire/e_bite.h</code>
##### f_communication.h
Lien d'accès Github au fichier : [f_communication.h](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-p-filaire/f_communication.h)

Lien d'accès local au fichier : <code>SCAO/Arduino/e-p-filaire/f_communication.h</code>

##### g_horo_chrono.h
Lien d'accès Github au fichier : [g_horo_chrono.h](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-p-filaire/g_horo_chrono.h)

Lien d'accès local au fichier : <code>SCAO/Arduino/e-p-filaire/g_horo_chrono.h</code>

##### h_bilan_eng.h
Lien d'accès Github au fichier : [h_bilan_eng.h](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-p-filaire/h_bilan_eng.h)

Lien d'accès local au fichier : <code>SCAO/Arduino/e-p-filaire/h_bilan_eng.h</code>
##### i_reg_temp.h
Lien d'accès Github au fichier : [i_reg_temp.h](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-p-filaire/i_reg_temp.h)

Lien d'accès local au fichier : <code>SCAO/Arduino/e-p-filaire/i_reg_temp.h</code>
##### j_visu_ech.h
Lien d'accès Github au fichier : [j_visu_ech.h](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-p-filaire/j_visu_ech.h)

Lien d'accès local au fichier : <code>SCAO/Arduino/e-p-filaire/j_visu_ech.h</code>
##### k_sleep.h
Lien d'accès Github au fichier : [k_sleep.h](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-p-filaire/k_sleep.h)

Lien d'accès local au fichier : <code>SCAO/Arduino/e-p-filaire/k_sleep.h</code>

#### Organigramme de programmation
Un [Organigramme de programmation](https://fr.wikipedia.org/wiki/Organigramme_de_programmation) (parfois appelé algorigramme, logigramme ou plus rarement ordinogramme) est une représentation graphique normalisée de l'enchaînement des opérations et des décisions effectuées par un [programme d'ordinateur](https://fr.wikipedia.org/wiki/Programme_informatique).

[Définition Wikipédia d'algorithme](https://fr.wikipedia.org/wiki/Algorithme)

[Cours sur l'algorithmie](https://www.mytopschool.net/mysti2d/activites/polynesie2/ETT/C043/23/algo/index.html?Cours.html)

{Définition Wikipédia de ISO 5807](https://fr.wikipedia.org/wiki/ISO_5807)

[Logiciel Algobox](https://www.useworkspace.dk/en/docs/getting-started/introduction)
#### Migration
Il est d'usage de séparer prototype (déclaration) et implémentation (définition) de classe dans deux fichiers : la déclaration se fait dans un **fichier header** (dont l'extension est **.h**) alors que la définition se fait dans un **fichier source** (d'extension : **cpp**). 
Cette migration passe par une réorganisation des fichiers. Les fichiers de type header de l'ancienne version garde uniquement la déclaration et un nouveau fichier .cpp est créé dans lequel est inclus l'implémentation.
Dans l'exemple du fichier e-p-filaire.ino, la fonction IHM est incluse par l'instruction : 

<code>**#include "a_ihm.h"**</code>

Dans le fichier a_ihm.h, le code est encadré par les instructions, au début : <code>#ifndef A_IHM_H, #define A_IHM_H, #include <Arduino.h> et se termine par #endif</code>. A l'intérieur, les variables sont déclarées par <code>extern</code> et ne sont pas définies. Les fonctions sont déclarées et ne sont pas implémentées.

![Extrait du fichier a_ihm.h](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-p-filaire/a_ihm.png)
[Extrait du fichier a_ihm.h](https://github.com/AIREL46/SCAO/blob/master/Arduino/e-p-filaire/a_ihm.png)
<code>#ifndef A_IHM_H
#define A_IHM_H
#include <Arduino.h>
extern float Gabarit1[];
extern float Gabarit2[];
extern float Gabarit3[];
extern float Gabarit4[];
extern float Gabarit5[];
extern float Gabarit6[];
extern float Gabarit7[];
extern float Gabarit8[];
extern float Gabarit9[];
extern int p;//période
extern float G;//Gain
extern float I;//Intensité
extern float Tu;//Température d'utilisation
extern double Tm;//Temps de montée
extern int Tau;//Tau
extern float Vc;//Vitesse de consigne
extern float A_c;//Accélération de consigne
extern int ta;//temps d'anticipation
extern long DC1;//Création de la variable Durée de Chauffe (DC1)
extern long DC2;//Création de la variable Durée de Cuisson (DC2)
extern bool FC1;//Création de la variable Fin de Chauffe (FC1)
extern bool FC2;//variable Fin de Cuisson (FC2)
extern int Gabarit;//variable Gabarit
void visu_DC_G();
void cli_4leds();
void saisie();
void setup_a ();
#endif</code>
