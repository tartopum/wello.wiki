La partie logicielle du projet est constituée de deux composants : 

* Une carte électronique, en l'occurrence une Arduino UNO, pour récupérer les signaux des capteurs et commander la pompe ;
* Un (mini-)PC hébergeant l'interface web, la base de données et exécutant l'algorithme de commande de la pompe.

Les deux composants communiquent par une liaison série.

## Architecture du code

Le code de la carte électronique est un simple programme Arduino, présent dans le dossier `arduino`.

Le code sur le PC est un package Python nommé `wello`. L'application se lance à partir du fichier `run.py`. Le package est constitué de quatre sous-modules : 

* `models` : gère les données et leur stockage ;
* `io` : gère la communication avec l'Arduino ;
* `ui` : interface web ;
* `controllers` : algorithme de commande.

Le fichier `wello/__init__.py` lance les modules `io`, `ui` et `controllers` dans des threads différents.