# Description

La détection du volume d'eau dans la cuve est effectué avec un capteur à ultrason. Ce capteur efficace et peu cher nous permet d'obtenir la hauteur dans la cuve sans problèmes.
La capteur utilisé est un HC-SR04, matériel déja disponible au FabLab.

[Fiche technique](https://www.gotronic.fr/art-module-de-detection-us-hc-sr04-20912.htm)

# Fonctionnement

<img src="https://github.com/Vayel/wello/blob/maquette/maquette/capteur.jpg" width="400"  />* 

Le capteur fonctionne avec deux signaux :
* Le signal Trigger Input, qui émet une onde quand le signal est High
* Le signal Echo Output, qui passe en High à la reception, d'une durée proportionnelle à la distance parcourue par l'onde

Le composant est relié et contrôlé par notre Arduino, qui après activation du signal Trigger, traduit le signal Echo en evoie la hauteur mesurée (en mm) à la Rasberry Pi.
