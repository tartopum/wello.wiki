# Description

Le débit en entrée de cuve et en sortie de cuve est mesuré avec un débitmètre, ce qui nous permet de connaitre la consommation d'eau et de savoir si le puits est vide. 

[Fiche technique](https://www.gotronic.fr/art-capteur-de-debit-yfs201-18979.htm)

# Fonctionnement

<img src="https://github.com/Vayel/wello/blob/maquette/maquette/debitmetre.jpg" width="400"  />* 

Le débitmètre contient un signal, qui émet un tic quand un certain volume d'eau passe

Le composant est relié et contrôlé par notre Arduino, qui récupère le signal du débitmètre, et transmet le débit mesuré (mm³/s) à la Rasberry Pi.
