L'oncle agriculteur d'un membre de l'équipe puise dans un puits artésien pour alimenter sa ferme en eau. Seulement, lors de pics de consommation (lavage de la stabulation le matin par exemple) le puits ne fournit pas suffisamment d'eau, donc l'exploitation bascule au bout d'un moment sur le réseau civil, payant. Une description du système actuel est donnée sur la page [Système actuel](Système-actuel).

L'idée est alors de mettre en place un système de réservoir pour stocker de l'eau en période creuse, qu'on pourrait utiliser lors des pics de consommation. Par exemple la nuit, la consommation est faible, donc on peut remplir une cuve en même temps qu'alimenter la ferme. Ainsi, lors du lavage du matin par exemple, on a suffisamment d'eau à disposition et peut donc se passer du réseau civil. 

```
                      _______
              _______|       |
             |       |~~~~~~~| <- Cuve (5000L)          
         |~~~|~~~|   |       |
         |   |   |   |       |                          _______
         | Pompe |   |       |                         |       |
Puits -> |_______|   |_______|------------ Pompe ------|~~~~~~~| <- Ballon (200L)  
                                                       | C1 C2 | 
                                                       |_______|-------- Ferme
                                                                       |
                                                                       |
                                                                  Réseau civil
```

Ce projet comporte trois objectifs : 

* Mettre en place électroniquement le système décrit ci-dessus ;
* Fournir une interface à l'agriculteur, avec des boutons de commande, des statistiques de consommation, etc. ;
* Optimiser la commande de la pompe, pour réduire son usure, celle du puits, ainsi que la consommation d'énergie, et faire en sorte de puiser le moins possible dans le réseau civil.