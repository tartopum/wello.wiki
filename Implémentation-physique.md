Un schéma global du système à mettre en place est disponible sur la page [Problématique](Problématique). Nous décrivons ici plus en détail les éléments électroniques à intégrer.

## Les capteurs

Les capteurs nous fournissent des données sur les composants du système (puits, cuve, etc.) et nous permettent de le commander de manière appropriée.

### Présence d'eau dans le puits

### Niveau de la cuve

## Les cartes électroniques

Nous aurons à lire et stocker les données des capteurs, puis devrons être en mesure de les analyser et de commander le système en conséquence.

Un mini-PC du type Raspberry Pi nous offre la possibilité de gérer la base de données et de mettre à disposition une interface web, mais ce type de carte n'est pas fait pour lire avec précision des mesures électriques. À l'inverse, une carte électronique comme Arduino n'est pas dédiée au logiciel.

L'idée est donc d'avoir deux cartes, un mini-PC et une carte électronique, communiquant par exemple via une liaison série. Nous obtenons ainsi un projet modulaire : si le mini-PC n'est plus assez puissant, on peut le remplacer par un super-calculateur, même si ce dernier ne fait pas carte électronique (à condition tout de même qu'il permette de communiquer avec une carte) ; si la carte électronique n'est pas assez précise, on peut opter pour une carte plus industrielle, qui ne fera probablement pas mini-PC.

Pour le mini-PC, nous utiliserons une Raspberry Pi, relativement puissante et surtout très populaire. Pour la carte électronique, la piste privilégiée est l'Arduino. Dans le cas où les capteurs nécessiteraient un composant plus industriel, nous pourrions nous orienter vers [Controllino](https://controllino.biz/) par exemple, ce qui nous permettrait de réutiliser notre code.