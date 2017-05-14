# Description

La carte Arduino relie et contrôle tout les composants de la maquette. Elle récupère les informations données par les capteurs, contrôle la pompe et l'électrovanne, et communique avec la Rasberry Pi. Notre carte Arduino est une MCU DIP Arduino UNO, version 715-4081.

[Fiche technique](http://fr.rs-online.com/web/p/kits-de-developpement-pour-processeurs-et-microcontroleurs/7154081/)

# Fonctionnement

<img src="https://github.com/Vayel/wello/blob/maquette/maquette/arduino.jpg" width="400"  />* 

La carte a de nombreux signaux sur ses entrées/sorties:
* Les signaux du capteur ultrasons
* Un signal pour chaque débitmètre
* Des signaux de contrôle,reliés à un relais, qui gèrent la pompe et l'électrovanne

De plus, la Arduino est connecté à une Rasberry Pi, par cable série. La carte communique ses informations sur le bus série, et exécute les ordres transmis par la Rasberry.

Dans le système réel, s'il s'avère que la carte n'est pas assez performante, nous pourrions nous orienter vers [Controllino](https://controllino.biz/) par exemple, ce qui nous permettrait de réutiliser notre code.