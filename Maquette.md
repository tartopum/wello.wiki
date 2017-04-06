# Objectifs

La maquette a pour but de nous donner une idée du comportement physique du système réel ainsi que de l'implémentation électronique. 

# Composition

Le système réel à implémenter est décrit sur la page [Implémentation physique](Implémentation-physique). Nous modélisons uniquement les éléments situés entre le puits (inclus) et le débimètre en sortie de cuve (inclus). En pratique, le reste existe déjà et est commandé mécaniquement via des mano-contacts.

La maquette doit rester suffisamment petite pour limiter l'encombrement mais être à une échelle permettant de modéliser assez fidèlement la réalité.

Système réel | Maquette | Commentaires
-------------|----------|----------------
Puits | Récipient | Suffisamment grand pour ne pas être vidé en deux secondes, un seau de 10L par exemple
Pompe | Pompe ([exemple](http://www.conrad.fr/ce/fr/product/539082/Pompe-submersible-basse-tension-Barwig-0333?ref=list)) | Débit d'environ 10L/min pour que les simulations ne durent pas trop longtemps
Tuyaux | Tuyaux 1/2" | Bon compromis entre petite taille de maquette et débit important. 1/2" est le diamètre standard (tuyau d'arrosage)
Débimètres | Débimètres ([exemple](http://www.gotronic.fr/art-capteur-de-debit-yfs201-18979.htm)) | Compatible avec le débit de la pompe, suffisamment précis pour que les données soient exploitables
Capteur de hauteur d'eau | Ultrason | Bon compromis entre précision et coût
Cuve | Bidon avec robinet | Doit être suffisamment grande pour permettre le bon fonctionnement des ultrasons et doit pouvoir se relier facilement au débimètre de sortie
Robinet en sortie de cuve | Electrovanne ([exemple](http://www.gotronic.fr/art-electrovanne-12-vcc-droite-ev12v-19587.htm)) | Permet de commander le robinet électroniquement, pratique pour les simulations

# Evolution 

## Schéma initial

![](https://github.com/Vayel/wello/blob/maquette/maquette/Sch%C3%A9ma.jpg)

## Premier test sur le capteur à ultrasons

![Premiers tests pour le capteur à ultrason actionnant la commande de la pompe](https://github.com/Vayel/wello/blob/maquette/maquette/first_est_ultrasound.png)

Le capteur à ultrason permet de connaitre la distance à l'eau et donc la hauteur et le volume d'eau dans la cuve. La commande la pompe (ici une led) est determinée par la distance mesure par le capteur.

## Premier tests avec de l'eau

![Premiers tests de la maquette utilisant la pompe](https://github.com/Vayel/wello/blob/maquette/maquette/first_test_system.png)
