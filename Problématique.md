L'oncle agriculteur d'un membre de l'équipe puise dans un puits artésien pour alimenter sa ferme en eau. Seulement, le débit du puits n'est pas suffisant lors de pics de consommation (lors du lavage du matin par exemple), donc l'exploitation bascule sur le réseau civil, payant. Une description du système actuel est donnée sur la page [Système actuel](Système-actuel).

L'idée est alors de mettre en place un système de réservoir pour stocker de l'eau en période creuse, qu'on pourrait utiliser lors des pics de consommation. Par exemple la nuit, la consommation est faible, donc on peut remplir une cuve en même temps qu'alimenter la ferme. Ainsi, lors du lavage du matin, lorsque le puits aura été vidé, plutôt que de puiser directement dans le réseau civil, on peut le faire d'abord dans la cuve. En pratique, on n'attendra pas que le puits soit vide : 

```
                     _______
             _______|       |
            |       |~~~~~~~| <- Cuve
        |~~~|~~~|   |       |    
        |   |   |   |_______|----------- Ferme                  
        | Pompe |                      |
Puis -> |_______|                      |
                                       |
                                  Réseau civil
```

Ce projet comporte trois objectifs : 

* Mettre en place électroniquement le système décrit ci-dessus ;
* Fournir une interface à l'agriculteur, avec des boutons de commande, des statistiques de consommation, etc. ;
* Optimiser la commande de la pompe, pour réduire son usure, celle du puits, ainsi que la consommation d'énergie, et faire en sorte de puiser le moins possible dans le réseau civil.