# Description

L'eau du puits est transportée jusqu'à la cuve à l'aide d'une pompe. Nous utilisons une pompe submersible de la marque Barwig, acheté par le FabLab pour notre projet

[Fiche technique](http://www.conrad.fr/ce/fr/product/539082/Pompe-submersible-basse-tension-Barwig-0333?ref=list)

# Fonctionnement

<img src="https://github.com/Vayel/wello/blob/maquette/maquette/pompe.jpg" width="400"  />* 

La pompe doit être alimentée en 12V, nous utilisons donc un relais pour pouvoir la commander avec un signal 5V. Ce signal est envoyé par la Rasberry Pi, qui le transmet ensuite à l'Arduino pour commander le relais.
