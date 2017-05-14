# Description

La sortie de la cuve est commandée par une électrovanne normalement fermée. La cuve se vide seulement si la vanne est ouverte, sinon la vanne fait office de bouchon. Nous utilisons cet électrovanne pour simuler une demande d'eau de l'utilisateur.

[Fiche technique](https://www.gotronic.fr/art-electrovanne-12-vcc-droite-ev12v-19587.htm)

# Fonctionnement

<img src="https://github.com/Vayel/wello/blob/maquette/maquette/electrovanne.jpg" width="400"  />* 

L'électrovanne doit être alimentée en 12V, nous utilisons donc un relais pour pouvoir la commander avec un signal 5V. Ce signal est envoyé par la Rasberry Pi, qui le transmet ensuite à l'Arduino pour commander le relais.

# Intégration à la maquette

Lorsque nous avons intégré l'électrovanne à la maquette, nous avons rencontré le problème suivant : lorsqu'elle est ouverte, le débit qu'elle laisse passer ne permet que le goûte à goûte. Nous l'avons donc remplacé par un simple robinet.