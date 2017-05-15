Cette page présente le système en place à l'heure où ces lignes sont écrites.

Le système actuel comporte cinq éléments : 

* [Le puits](Le-puits)
* Un ballon d'eau (200 L)
* Une pompe **P** acheminant l'eau du puits vers le ballon
* Un mano-contact **C1** se déclenchant à 3 bars
* Un mano-contact **C2** se déclenchant à 4 bars

```
                     _______
             _______|       |
            |       |~~~~~~~| <- Ballon
        |~~~|~~~|   | C1 C2 |    
        |   |   |   |_______|---- Ferme                  
        | Pompe |              |
Puit -> |_______|              |
                          Réseau civil
```

Le ballon offre une réserve d'eau, ce qui évite d'avoir à en puiser dans le puits à chaque consommation. Allumer la pompe à chaque fois qu'on se lave les mains ne serait pas très économique.

Les mano-contacts sont placés dans le ballon. Ils mesurent la pression de l'eau dans le système. Le fonctionnement est le suivant : 

1. Ballon rempli (pression > 4 bars), **C2** éteint **P**
2. De l'eau est consommée, la pression descend sous 4 bars, **C2** allume **P**
3. Le débit de consommation est supérieur à celui de production, donc le ballon se vide, la pompe fonctionne
4. Tant que le puits n'est pas vide, **P** induit une pression supérieure à 3 bars, donc **C1** n'est pas déclenché
5. Au moment où le puits est vide, **P** pompe dans le vide et le volume contenu dans le ballon diminue avec la consommation. Au bout d'un moment, la pression descend sous les 3 bars : **C1** se déclenche, éteint **P** et ouvre le réseau civil
6. Un minuteur est mis en route : dans X minutes, on coupe le réseau civil et revient en 4

On remarquera que si le puis est vide et le ballon presque plein (ni **C1** ni **C2** n'éteignent **P**), la pompe tourne dans le vide jusqu'à ce que le ballon se vide et que **C1** s'actionne.

Sous forme d'algorithme : 

```python
PRESSION_HAUTE = 4
PRESSION_BASSE = 3

while True:
    civil.fermer()
    
    if pression > PRESSION_HAUTE:  # Le ballon est plein, C2 se déclenche
        pompe.eteindre()
    else:
        pompe.allumer()
        
        if pression < PRESSION_BASSE:  # Le ballon est vide et on pompe dans le vide, C1 se déclenche
            pompe.eteindre()
            civil.ouvrir()
            attendre(60)  # On attend 1h, par exemple, que le puits se remplisse
```