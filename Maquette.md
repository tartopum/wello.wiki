# Objectifs

La maquette a laquelle nous avons [aboutit](Evolution-de-la-maquette) pour but de nous donner une idée du comportement physique du système réel ainsi que de l'implémentation électronique. 

Un schéma global du système réel à mettre en place est disponible sur la page [problématique](Problématique).

# Composition

Nous modélisons uniquement les éléments situés entre le puits (inclus) et le débtimètre en sortie de cuve (inclus). En pratique, le reste existe déjà et est commandé mécaniquement via des mano-contacts.

La maquette doit rester suffisamment petite pour limiter l'encombrement mais être à une échelle permettant de modéliser assez fidèlement la réalité.

Système réel | Maquette | Commentaires
-------------|----------|----------------
Puits | cuve plexiglass | La capacité de notre cuve est d'environ 10L.
Pompe | [pompe](Pompe) | Débit d'environ 10L/min pour que les simulations ne durent pas trop longtemps
Tuyaux | tuyaux 1/2" | Bon compromis entre petite taille de maquette et débit important. 1/2" est le diamètre standard (tuyau d'arrosage)
Débimètres | [débimètres](Débitmètre) | Compatible avec le débit de la pompe, suffisamment précis pour que les données soient exploitables
Capteur de hauteur d'eau | [ultrason](Capteur-Ultrason) | Bon compromis entre précision et coût
Cuve | cuve plexiglass | Doit être suffisamment grande pour permettre le bon fonctionnement des ultrasons et doit pouvoir se relier facilement au débitmètre de sortie
Robinet en sortie de cuve | [électrovanne](Electrovanne) | Permet de commander le robinet électroniquement, pratique pour les simulations. _Le composant ne fonctionnant pas, nous avons utilisé un simple robinet à la place_
Contrôleur | [arduino](Carte-Arduino) | Permet d'interagir directement avec les composants d'après les commandes envoyées par le programme tournant sur ordinateur 

Le tout étant contrôlé via le bus série de l'arduino par une Raspberry Pi ou un autre ordinateur sur lequel tourne le programme de contrôle et l'interface web utilisateur.

# Tests

Une fois terminée, la maquette a été testée : 

<img src="https://github.com/Vayel/wello/blob/maquette/maquette/maquette_termin%C3%A9e.jpg" width="400"  />
