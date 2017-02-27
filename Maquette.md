# Objectifs

La maquette a pour but de nous donner une idée du comportement physique du système réel ainsi que de l'implémentation électronique. 

# Composition

Le système réel à implémenter est décrit sur la page [Système à mettre en place](Système-à-mettre-en-place). Nous modélisons uniquement les éléments situés entre le puits (inclus) et le débimètre en sortie de cuve (inclus). En pratique, le reste existe déjà et est commandé mécaniquement via des mano-contacts.

La maquette doit rester suffisamment petite pour limiter l'encombrement mais être à une échelle permettant de modéliser assez fidèlement la réalité.

Système réel | Maquette | Commentaires
-------------|----------|----------------
Puits | Récipient | Suffisamment grand pour ne pas être vidé en deux secondes, un seau de 10L par exemple
Pompe | Pompe ([exemple](https://www.amazon.fr/MISOL-Circulation-Brushless-syst%C2%A8%C2%A8me-circulation/dp/B00NATVFYS/ref=sr_1_3?ie=UTF8&qid=1487260368&sr=8-3&keywords=pompe+eau+1%2F2%22)) | Débit d'environ 10L/min pour que les simulations ne durent pas trop longtemps
Tuyaux | Tuyaux 1/2" | Bon compromis entre petite taille de maquette et débit important. 1/2" est le diamètre standard (tuyau d'arrosage)
Débimètres | Débimètres ([exemple](https://www.amazon.fr/SODIAL-Capteur-Debitmetre-controle-2-0MPa/dp/B00K67YL98/ref=sr_1_3?ie=UTF8&qid=1487262020&sr=8-3&keywords=debimetre)) | Compatible avec le débit de la pompe, suffisamment précis pour que les données soient exploitables
Capteur de hauteur d'eau | Ultrason | Bon compromis entre précision et coût
Cuve | Bidon avec robinet | Doit être suffisamment grande pour permettre le bon fonctionnement des ultrasons et doit pouvoir se relier facilement au débimètre de sortie
Robinet en sortie de cuve | Electrovanne ([exemple](https://www.amazon.fr/pouce-Electrovanne-Electrique-Carburants-Normalement/dp/B00R2J9HCY/ref=pd_cp_60_1?_encoding=UTF8&psc=1&refRID=FHX8EMYEGM596F2VGQCW)) | Permet de commander le robinet électroniquement, pratique pour les simulations

# Schéma

![](https://github.com/Vayel/wello/blob/maquette/maquette/Sch%C3%A9ma.jpg)

