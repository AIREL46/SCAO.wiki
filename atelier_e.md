# Atelier d'écriture
L'objet de l'atelier d'écriture est le regroupement chronologique des différents événements et documents écrits par Régis Leruste ainsi que tous les outils logiciels nécessaires à cet atelier.
## Masquer/Visualiser

<details>

<summary>🇫🇷 Cliquer ici pour lire la version française</summary>
"Texte de la version française".
</details>

## Pitivi
[Pitivi (wikipedia)](https://fr.wikipedia.org/wiki/Pitivi) est un [logiciel libre](https://fr.wikipedia.org/wiki/Logiciel_libre) de [montage vidéo](https://fr.wikipedia.org/wiki/Montage_vid%C3%A9o).
[Pitivi](https://fr.wikipedia.org/wiki/Pitivi) est utilisé par l'[atelier vidéo Arte](https://github.com/AIREL46/SCAO/wiki/atelier_arte_video#atelier-vid%C3%A9o-arte) pour réaliser la fusion des pistes vidéo et audio.
Une autre utilisation est la constitution d'extrait de vidéo. Un exemple est, le 08 octobtre 2026, la récupération de la vidéo du journal de 19h45 d'Arte, suivi de la constitution de l'extrait concernant l'exposition "all our paintings" du musée Kroller Müller d'Otterlo. Cette opération a été réalisée en suivant la procédure proposée par Chatgpt accessible par le fichier [pitivi.odt](https://github.com/AIREL46/SCAO/blob/master/atelier_e/voyages/otterlo/pitivi.odt). Le résultat est accessible par le lien [extrait_arte.webm](https://github.com/AIREL46/SCAO/blob/master/atelier_e/voyages/otterlo/extrait_arte.webm).

Le fonctionnement de Pitivi est fréquemment interrompu et donne une erreur : 

<code>_gst-stream-error-quark: Internal data stream error_</code>.

Une commande permet de lancer Pitivi tout en surveillant le déroulement de son process et en enregistrant les erreurs éventuelles :

<code>GST_DEBUG=3 GST_DEBUG_NO_COLOR=1 pitivi 2>&1 | tee ~/pitivi-debug.log</code>

Cette commande permet :
* d'activer la journalisation GStreamer au niveau 3 ;
* d'afficher les messages dans le terminal ;
* d'enregistrer les messages dans le fichier ~/pitivi-debug.log.

Pour extraire les messages pertinents, après avoir constaté l'erreur et fermé Pitivi, exécute :

<code>grep -iE -C 5 'ERROR|not-negotiated|Internal data stream|streaming stopped|failed|error' ~/pitivi-debug.log | tail -100</code>

## Note de bas de page dans un wiki Github
Editer le wiki, puis copier la syntaxe

<sub><a id="note1">Note 1 :</a> texte de la note.</sub>

## Couleurs rvb
[Couleurs rvb](https://www.toutes-les-couleurs.com/code-couleur-rvb.php)
## Gimp
Voir [Fablabo Atelier logiciel - Les_logiciels_applicatifs](https://fablabo.net/index.php/Atelier_logiciel#Les_logiciels_applicatifs)
## Github pages
Github pages est un service gratuit d'hébergement de sites statiques ou pages web statiques. Une page web statique est une [page web](https://fr.wikipedia.org/wiki/Page_web) dont le contenu ne varie pas en fonction des caractéristiques de la demande, c'est-à-dire qu'à un moment donné tous les internautes qui demandent la page reçoivent le même contenu. Elle n'est programmée qu'avec les langages de programmation de base : [HTML](https://fr.wikipedia.org/wiki/HTML) et [CSS](https://fr.wikipedia.org/wiki/Feuilles_de_style_en_cascade). Dans notre projet, nous nous limiterons à ces deux langages, le HTML qui contient le contenu ; texte et illustrations, le css, la feuille de style qui contient des informations telles que la couleur des caractères, leur police et leur taille, etc... 

La feuille de style (css) est la même pour tous les pages web en voie de création. Le fichier HTML est contruit à partir du fichier markdown, lui-même issu du wiki.

L'organisation des répertoires est la suivante :
* SCAO pour le ["Repo" (Dépôt informatique)](https://fr.wikipedia.org/wiki/D%C3%A9p%C3%B4t_(informatique))
* SCAO.wiki qui contient les fichiers markdown constitués à partir des wikis de la plateforme Github
* SCAO qui contient les fichiers HTML générés par le [logiciel de conversion pandoc](https://fr.wikipedia.org/wiki/Pandoc) à partir des fichiers markdown
* SCAO/css qui contient le fichier scao.css de la feuille de style.

J'ai installé Github pages avec l'aide de chatgpt avec lequel nous avons mis au point progressivement deux [scripts shell](https://fr.wikipedia.org/wiki/Script_shell). Ces scripts exécutent une succession de [blocs informatiques (Blocs de base)](https://fr.wikipedia.org/wiki/Bloc_de_base). Ces blocs sont : 

* pour le premier, la prise en compte du nom de la page à générer, la préparation du fichier markdown, la conversion avec pandoc. La préparation du fichier markdown corrige l'adresse des photos personnelles.
* pour le second, la publication et la mise à disposition de l'url de la page web. 

N.B. : 

* Lors l'édition du wiki, concernant les illustrations, ne pas créer deux lignes successives de légende.
* Ménager une ligne vide avant une liste.

L'exécution du **premier script** s'établit à partir de la commande : 

* <code>./genere_html.sh "nom du wiki"</code>
* par exemple : <code>./genere_html.sh atelier_vt_c_v_otterlo</code>
* l'accès au rendu : <code>firefox atelier_vt_c_v_otterlo.html</code>

L'exécution du **second script** s'établit à partir de la commande : 

* <code>./publie_html.sh "nom du wiki"</code>
* <code>./publie_html.sh atelier_vt_c_v_otterlo</code>
* l'accès à la page web est <code>https://airel46.github.io/SCAO/atelier_vt_c_v_otterlo.html</code>.

## Atelier Reconnaissance optique de caractères (OCR)
La [reconnaissance optique de caractères](https://fr.wikipedia.org/wiki/Reconnaissance_optique_de_caract%C3%A8res) désigne les procédés informatiques pour la transcription d'images de textes imprimés ou dactylographiés en fichiers de texte.
### OCR sous Ubuntu 24.04 LTS
#### Procédure pour scanner, plusieurs feuilles, et générer un PDF avec OCR fiable (langue anglaise), cette procédure a été mise au point en relation avec Chatgpt:
a) Une commande qui combine le scan des pages du chargeur de l'imprimante, regroupe les pages générées en un seul fichier et effectue la reconnaissance de caractère, en langue anglaise en générant le fichier scan_ocr.pdf :

<code>scanimage ... --batch=page-%03d.pnm img2pdf page-*.pnm -o scan.pdf ocrmypdf -l eng scan.pdf scan_ocr.pdf</code>

b) Extraire le texte brut avec pdftotext

<code>pdftotext scan_ocr.pdf scan_ocr.txt</code>

c) Nettoyer le fichier avec le script python nettoie_ocr.py

<code>python3 nettoie_ocr.py scan_ocr.txt scan_ocr_n.txt</code>

d) Ouvrir scan_ocr_n.txt dans Libreoffice Writer et utiliser le correcteur d’orthographe.
#### Procédure pour scanner, une seule feuille, et générer un PDF avec OCR fiable (langue française), cette procédure a été mise au point en relation avec Chatgpt.

a) Scanner en haute qualité (400 DPI, niveaux de gris, format TIFF)

<code>scanimage --device "escl:http://192.168.1.117:8080" --resolution 400 --mode Gray --format=tiff > scan.tiff</code>

    • --resolution 400 : meilleure reconnaissance de petits caractères
    • --mode Gray : bon contraste, poids réduit
    • --format=tiff : format sans perte, idéal pour OCR

b) Appliquer l’OCR en français avec ocrmypdf

<code>ocrmypdf -l fra scan.tiff scan_ocr.pdf</code>

    • -l fra : utilise le moteur OCR français (tesseract-ocr-fra)
    • scan_ocr.pdf : le fichier final, interrogeable et optimisé

c) Extraire le texte brut avec pdftotext

<code>pdftotext scan_ocr.pdf scan_ocr.txt</code>

d) Nettoyer le fichier avec le script python nettoie_ocr.py

<code>python3 nettoie_ocr.py scan_ocr.txt scan_ocr_n.txt</code>

e) Ouvrir scan_ocr_n.txt dans Libreoffice Writer et utiliser le correcteur d’orthographe.
### Traduction en ligne de commande avec le logiciel trans

<code>trans -b -no-ansi -no-color -t fr -i scan_test.txt > scan_fr.txt</code>

## Atelier numérique
Il s'agit d'un atelier numérique organisé par la mairie de Saint-Molf. Il se déroule à la mairie d'Asserac, le professeur est [Hervé Bard](https://www.monassistantnumerique.com/assistant-numerique/inclusion-numerique-saint-nazaire). Les cours sont axés sur l'utilisation de la tablette et du smartphone. C'est l'occasion pour moi de poser des questions à Hervé. En particulier, sur les éditeur de texte "intelligent", il m'oriente sur l'[auto-completion](https://fr.wikipedia.org/wiki/Auto-compl%C3%A9tion) qui me fait aboutir sur la suite bureautique KOffice remplacé par [Calligra Suite](https://fr.wikipedia.org/wiki/Calligra_Suite) dont le traitement de texte est [Calligra Words](https://fr.wikipedia.org/wiki/Calligra_Words).
## Livre numérique
### Définition de Wikipédia
Le livre numérique est un [livre](https://fr.wikipedia.org/wiki/Livre_(document)) édité et diffusé en version numérique, disponible sous la forme de [fichiers](https://fr.wikipedia.org/wiki/Fichier_informatique) qui peuvent être téléchargés et stockés pour être lus sur un écran[1](https://fr.wikipedia.org/wiki/Livre_num%C3%A9rique#cite_note-JORF-1),[2](https://fr.wikipedia.org/wiki/Livre_num%C3%A9rique#cite_note-GDT-2) ([ordinateur personnel](https://fr.wikipedia.org/wiki/Ordinateur_personnel), [téléphone portable](https://fr.wikipedia.org/wiki/T%C3%A9l%C3%A9phone_portable), [liseuse](https://fr.wikipedia.org/wiki/Liseuse), [tablette tactile](https://fr.wikipedia.org/wiki/Tablette_tactile)), sur une [plage braille](https://fr.wikipedia.org/wiki/Plage_braille), un dispositif de lecture de [livres audio](https://fr.wikipedia.org/wiki/Livre_audio), ou un [navigateur](https://fr.wikipedia.org/wiki/Navigateur_web).
### Liseuse
La [liseuse](https://fr.wikipedia.org/wiki/Liseuse) permet la lecture des livres numériques. J'ai acheté en septembre 2024 une liseuse française [Vivlio](https://fr.wikipedia.org/wiki/Vivlio)

### Format epub
Le [format epub](https://fr.wikipedia.org/wiki/EPUB_(format)) ([acronyme](https://fr.wikipedia.org/wiki/Acronymie)) d'electronic publication est le format utilisé pour les livres numériques. Les fichiers e-pub sont [zipés](https://fr.wikipedia.org/wiki/ZIP_(format_de_fichier)), ils englobent plusieurs fichiers. Il convient donc de les "déziper" pour avoir accès aux différents fichiers :
* Texte : titlepage.xhtml suivi d'une série de fichiers.xhtml correspondant à l'ensemble du texte du livre.
* Styles : pages_styles.css et stylesheet.css.
* Images : un fichier.jpg par image.
* Polices : aucun fichier.
* Mescellaneous (divers) : 1 fichier.pdf, calibre_bookmarks.txt, container.xhtml, content.opf, toc.ncx.
#### Fichiers texte
Les fichiers texte utilisent [Langage de balisage](https://fr.wikipedia.org/wiki/Langage_de_balisage) [xhtml](https://fr.wikipedia.org/wiki/Extensible_Hypertext_Markup_Language). Le XHTML se fonde sur la syntaxe définie par [XML](https://fr.wikipedia.org/wiki/Extensible_Markup_Language). Dans le cadre de l'édition du livre numérique "Souvenirs de jeunesse", un extrait du langage de balisage est donné ci-dessous :

![Extrait de titlepage.xhtml](https://github.com/AIREL46/SCAO/blob/master/atelier_e/souvenirs_de_jeunesse/memoires/titlepage.png)

[Extrait de titlepage.xhtml](https://github.com/AIREL46/SCAO/blob/master/atelier_e/souvenirs_de_jeunesse/memoires/titlepage.png)

[Vidéo la syntaxe de base du langage XML](https://www.youtube.com/watch?v=YAAElTfq6Is)
Texte de la vidéo :
Syntaxe de base du langage XML : (balise, élément, attribut.)
1. Balise :
Dans un document XML, on doit distinguer les balises et le contenu textuel. 
Les balises sont les composants fondamentaux permettant l'écriture de documents XML. Elles se distinguent du contenu en utilisant les caractères inférieur, slache et supérieur. 
Une balise est un texte commençant par le signe  (inférieur) suivi directement par le nom de la balise et se terminant par le signe (supérieur). Il existe trois types de balises en XML : 
* Les balises d’ouverture (ou les balises ouvrantes ou les balises de début) : elles commencent un élément ;
* Les balises de fermeture (ou les balises fermantes ou les balises de fin) : elles terminent un élément ;
* Les balises d’élément vide .
Attention : le nom de la balise ne commence ni par un point d’interrogation(?) ni par  un point d’exclamation(!).
2. Élément :
Un élément est en général un ensemble du texte borné par deux balises, une balise ouvrante et une autre balise fermante portant le même nom. On distingue entre un élément non-vide et un élément vide :
* Un élément non-vide : lorsqu’il y a un contenu entre ses deux balises  ;
* Un élément vide : lorsqu’il n’y a pas d’un contenu entre ses deux balises 
Rq : un élément non-vide est souvent représenté par une balise d’élément vide. 
NB : le contenu, compris entre les deux balises, peut-être du texte et/ou d'autres éléments, ou rien (élément vide).
3. Attribut :
Un attribut est une information supplémentaire attachée à un élément, on parle de métadonnée. Il est un couple nom/valeur ajouté à la balise ouvrante ou à une balise vide. La valeur est un texte indiqué entre apostrophes ou guillemets (au choix). Elle peut être vide , mais pas nulle .
Un élément peut porter un ou plusieurs attributs. Ces attributs sont uniques. La répétition d'un attribut de même nom sur le même élément provoquera une erreur de l'interpréteur XML. L'ordre des attributs n'est pas significatif, et peut ne pas être conservé dans certains traitements.
4. Conclusion :
En résumé, Chaque document XML contient un ou plusieurs éléments. Chaque élément a un type, identifié par son nom, parfois appelé son "identifiant générique" (GI), et peut avoir un ensemble d'attributs. Chaque attribut est composé d’un couple nom/valeur.


### Outils logiciels
Les livres numériques, sous la forme de fichiers au format epub, nécessitent des outils logiciels dédiés aux fonctions de validation, gestion, lecture, édition et conversion. J'ai opté pour le logiciel [calibre](https://fr.wikipedia.org/wiki/Calibre_(logiciel)). Un autre logiciel, réputé plus complet, est [Sigil](https://fr.wikipedia.org/wiki/Sigil_(logiciel)).
### Outils logiciels en ligne de commande
[Comment convertir des fichiers Markdown sous Linux](https://fr.linux-console.net/?p=15771)

[Pandoc User’s Guide](https://pandoc.org/MANUAL.html)
### Formation
[Editer son ebook en ePub sur PC, Mac et Linux avec Sigil ou Calibre](https://www.numipage.com/editer-un-fichier-epub-avec-sigil/)
### Correction des erreurs
La plateforme multiservices [Comeup](https://comeup.com/fr/), en la personne de Laurent Hentz, propose, le service payant mais abordable, [Erreurs-epubcheck](https://comeup.com/service/163739/corriger-vos-erreurs-epubcheck?affiliation=XsHUsW71) sur le logiciel [Sigil.](https://sigil-ebook.com/sigil/). J'ai envoyé une requête accompagnée d'un paiement de 10€ à Laurent Hentz. Le contenu de la requête explique que le [fichier e.pub accessible par le lien](https://github.com/AIREL46/SCAO/blob/master/atelier_e/souvenirs_de_jeunesse/memoires/memoires_a5_5.epub), de mon livre numérique "Souvenirs de jeunesse", pose problème sur ma liseuse. En effet la lecture se fait correctement jusqu'à la page 50, puis la liseuse force le retour au menu principal. La réponse de l'équipe Comeup est la suivante : _Bonjour Régis, à la lecture de votre demande, ce que je propose (la correction des erreurs epubcheck) ne semble pas correspondre à votre demande. Je préfère ne pas prendre votre commande plutôt que vous soyez déçu du résultat. Par contre, si vous souhaitez uniquement que j enlève les erreurs générées par epubcheck, reprenez moi la commande. Mais comme dit ça ne résoudra pas votre soucis technique actuel. Les erreurs epubcheck sont liés à l absence de balise de langue, ça va rien changer pour la table des matières_ . ma réponse est la suivante : Bonjour, merci de vos messages, je pense qu'il n'est pas nécessaire de maintenir cette commande. Par contre, je travaille actuellement sur Calibre dans un environnement Ubuntu et je suis intéressé par une assistance informatique pour installer Sigil et epubcheck. Cette requête restera sans réponse de la part de [Comeup](https://comeup.com/fr/).
### epubcheck
epubcheck n'est pas disponible dans le logiciel calibre, il est nécessaire de l'exécuter en ligne de commande. La version officielle d’EpubCheck se trouve[ sur Github](https://github.com/w3c/epubcheck).
## Regroupement chronologique :
### Fichier chronologique de la vie de Vincent Van Gogh
Le fichier chronologique de la vie de Vincent Van Gogh est un fichier de type tableur accessible par la commande :
* <code>libreoffice SCAO/atelier_e/vvg/chronologie_vvg.ods</code>
### Hommage à Vincent Van Gogh les 30 et 31 juillet 2022
* [Hommage à Vincent Van Gogh les 30 et 31 juillet 2022 Interview de Pascal TIERCE](https://youtu.be/hR8Rq2GxHJM)
* [Hommage à Vincent Van Gogh les 30 et 31 juillet 2022](https://dodoc.ecriredanslaville.net/_publications/marcasse-b)
### Pourquoi Van Gogh n’est pas classé parmi les réalistes ?
Cette question est posée à chatgpt le 3 mai 2026, voici sa réponse :

On pourrait croire que Van Gogh est réaliste parce qu’il peint des paysages, des paysans et des objets du quotidien.
Pourtant, il n’est pas classé dans le réalisme pour plusieurs raisons essentielles.

1) Le réalisme cherche à montrer le monde tel qu’il est
Le mouvement réaliste voulait représenter la réalité de façon objective, presque documentaire.
Les peintres réalistes cherchaient à peindre fidèlement la vie quotidienne, sans dramatisation ni effets émotionnels.

2) Van Gogh peint ce qu’il ressent, pas ce qu’il voit
Van Gogh transforme la réalité pour exprimer ses émotions et son état intérieur.
Il déforme volontairement les couleurs, les formes, la perspective et la lumière.

3) Des couleurs irréalistes et symboliques
Les réalistes utilisent des couleurs proches du réel.
Van Gogh utilise des couleurs expressives et symboliques : jaunes intenses, bleus profonds, contrastes forts.

4) Une peinture gestuelle et visible
Chez les réalistes, les coups de pinceau sont souvent discrets.
Chez Van Gogh, ils sont épais, visibles et chargés d’énergie.

5) Le post‑impressionnisme
Van Gogh appartient au [post‑impressionnisme](https://fr.wikipedia.org/wiki/Postimpressionnisme).
Ce mouvement dépasse l’observation pour exprimer le monde intérieur et ouvre la voie à l’art moderne.
![Affiche de Manet and the Post-Impressionists (1910), pour l'exposition londonienne montée par [Roger Fry](https://fr.wikipedia.org/wiki/Roger_Fry).](https://upload.wikimedia.org/wikipedia/commons/4/4f/Poster_Manet_and_the_Post-Impressionists%2C_Grafton_Galleries_1910.jpg)

[Affiche de Manet and the Post-Impressionists (1910), pour l'exposition londonienne montée par Roger Fry](https://upload.wikimedia.org/wikipedia/commons/4/4f/Poster_Manet_and_the_Post-Impressionists%2C_Grafton_Galleries_1910.jpg)

Résumé :
Le réalisme observe le réel. Van Gogh exprime l’émotion.
Il peint la réalité ressentie, pas la réalité visible.

### Un projet unique
* Saison 1 : Souvenirs de jeunesse
* Saison 2 : sans titre pour le moment, cette saison correspondra à ma période d'activité
* Saison 3 : Carnet de voyage
#### Saison 1 - Souvenirs de jeunesse
##### Organisation des répertoires et des fichiers
A partir du répertoire courant, les fichiers sont mémorisés dans le répertoire : 
* <code>SCAO/atelier_e/souvenirs_de_jeunesse</code>

Les principaux fichiers se trouvent dans le sous-répertoire : 
* <code>memoires</code>

Le fichier qui a servi à la première publication papier est : 
* <code>SCAO/atelier_e/souvenirs_de_jeunesse/memoires/memoires_a5_3.odt</code>

La version complétée en vue d'une nouvelle publication papier est donnée par le fichier :
* <code>SCAO/atelier_e/souvenirs_de_jeunesse/memoires/memoires_a5_4.odt</code> 

Un arbre généalogique de la famille Leruste-Delescluse au moment de la guerre est accessible par le fichier :
* <code>SCAO/atelier_e/genealogie/leruste_delescluse.dia</code>.
##### Publication des souvenirs de jeunesse
* [Publication des souvenirs de jeunesse](https://dodoc.ecriredanslaville.net/memoires-de-regis/media/memoires-a5-3-r-1*pdf*txt?display=standalone)
##### Atelier souvenirs de jeunesse - La guerre (version incomplète)
* [Atelier souvenirs de jeunesse la guerre](https://github.com/AIREL46/SCAO/wiki/atelier_souvenirs_de_jeunesse_la_guerre)
#### Saison 2 - Période d'activité
#### Saison 3 Carnet de voyage
[Voir atelier_v](https://github.com/AIREL46/SCAO/wiki/atelier_v)
## Outils logiciels
### Téléchargement sur Arte.tv, édition et lecture des vidéos
Pour installer les logiciels, il convient de se référencer au document [Téléchargement des vidéos sur Arte.tv](https://github.com/AIREL46/SCAO/blob/master/atelier_e/outils_logiciels/Livrable-TelechargementArte.pdf).

L'opération s'effectue selon trois phases :
* Le téléchargement est réalisé à partir  de l'extension du navigateur Firefox [Vidéo Downloader Pro](https://addons.mozilla.org/fr/firefox/addon/video-downloader-pro-firefox/?utm_source=addons.mozilla.org&utm_medium=referral&utm_content=search)
* L'édition est réalisée à partir du [logiciel de montage vidéo Pitivi](https://doc.ubuntu-fr.org/pitivi)
* La lecture est réalisée à partir de [VLC media player](https://www.videolan.org/vlc/index.fr.html).
### Importation d'une image stockée dans Wikimedia Commons
* Aller sur le site [commons.wikimedia.org](https://commons.wikimedia.org)
* A l'aide du moteur de recherche trouver le(s) image(s), par exemple "musée de Tournai"
* Sélectionner l'image souhaitée
* Faire un clic droit et choisir "ouvrir le lien dans un nouvel onglet"
* Refaire un clic droit et choisir "ouvrir le lien dans un nouvel onglet"
* Vérifier la structure de l'adresse de l'URL commence par **https://upload** 
* Pour afficher l'image dans le wiki, faire précéder de **!**, le dessin de Van Gogh s'affiche
* ![dessin de van Gogh](https://upload.wikimedia.org/wikipedia/commons/7/75/Gogh_-_Olive_Trees%2C_1889%2C_Fine_Art_Museum_%28Mus%C3%A9e_des_Beaux_Arts%29%2C_Tournai.jpg)

### Wikipédia
* [Charbonnage_de_Marcasse](https://fr.wikipedia.org/w/index.php?title=Charbonnage_de_Marcasse)