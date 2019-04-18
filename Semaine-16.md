* Comprendre les [Microcontroleurs](https://www.coursera.org/learn/microcontroleurs/)
  * Concernant le MOOC: faire en détail les exercices, le câblage sur la breadboard et les quiz.
* Impression 3D de la jupe_wifi Ultimaker Cura
1. Ouvrir Cura;
2. Importer la pièce (fichier.stl);
3. Choisir l'imprimante (Ultimaker-S5).
4. Paramétrer les 2 buses: Matériau (n°1, White PLA; n°2, Natural PVA), Print core (n°1, AA 0.4; n°2, BB 0.4);
5. Surélévaion de la pièce de 1 milimètre grace à l'outils "Déplacer (T)":

Il est possible que la pièce s'abaisse automatiquement sur le plateau rendent la surélévation impossible 
pour cela aller dans "Préférences>Configurer Cura..." puis dans sur la page "Génaral" dans la catégorie
"Comportement Viewport" décocher la case "Abaisser automatiquement les modèles sur le plateau";

6. Paramétrer l'impression: Hauteur de la couche (2 mm), Remplissage (20%), Support (Extruder 2), Adhérence (Oui);
7. Ensuite cliquer sur "Découper" en bas à droite de Cura;
8. Pour finir: 
    *Si l'imprimante n'est pas connecté au réseau:
        * Cliquer sur "Enregistrer sous fichier" (sur une clé usb) puis brancher la clé usb à l'imprimante;
    *Si l'imprimante est connecté au réseau:
        * Cliquer sur "Envoyer sur l'imprimante";