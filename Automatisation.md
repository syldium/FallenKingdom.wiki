Le plugin se focalise d'abord sur la gestion de parties de Fallen Kingdom traditionnelles.
Il intègre toutefois certaines fonctionnalités rudimentaires pour automatiser certaines tâches au-delà du respect des règles de base du jeu.

Nexus
-----

Chaque base est capturable par les joueurs d'une autre équipe afin de remporter la partie.
La capture d'une base peut être détectée par automatiquement par le plugin selon la préférence de l'administrateur du serveur.
Pour ce faire, le plugin traque les centres des bases, appelés nexus, qui peuvent être définis de deux façons :

- Par défaut, le plugin répertorie automatiquement les coffres et tonneaux posés dans une base au long de la partie. Une zone de capture est alors définie autour de ces coffres dans laquelle les joueurs ennemis doivent rester un certain temps pour capturer la base.
- L'administrateur peut autrement choisir d'utiliser un système de cœur que les ennemis doivent frapper pour capturer la base.

Dans ce dernier cas, un cristal de l'End doit être placé dans chaque base en exécutant la commande `/fk team chestsRoom spawn <équipe>`.
Si un cristal de l'End était déjà placé manuellement, il est nécessaire de le retirer à la main au préalable.

Le cristal de chaque équipe dispose de 500 points de vie par défaut.
Pour changer ce nombre, utiliser la commande `/fk team chestsRoom health <valeur>`.

Les cristaux se régénèrent automatiquement de 20 points de vie dès qu'un allié de l'équipe se trouve à proximité et que le cristal n'est pas en train d'être attaqué.
Chaque allié supplémentaire à proximité augmente la vitesse de régénération du cristal de 10 points par minute par défaut.
Pour changer ces valeurs, utiliser la commande `/fk team chestsRoom regen <pointsParMinutePremierAllié> <pointsParMinuteAlliéSupplémentaire>`.

Coffres à crocheter
-------------------

Un coffre à crocheter est un coffre placé par l'administrateur du serveur.
Il est verrouillé jusqu'à un jour fixé, et son contenu n'est débloqué qu'après avoir été crocheté pendant un certain temps par un joueur.
Le crochetage consiste à fixer le coffre et en cliquant dessus en continu comme pour ouvrir un coffre normal.

La commande `/fk chests add <jour> <tempsDeCrochetageEnSecondes> [nom]` permet de rendre un coffre regardé comme un coffre à crocheter.
Par exemple, la commande suivante crée un coffre à crocheter nommé "bonus" qui sera débloqué le 5ᵉ jour de la partie après 20 secondes de crochetage :

```
/fk chests add 5 20 bonus
```

Le coffre à crocheter est alors verrouillé jusqu'au 5ᵉ jour de la partie.

En plus du jour de déverrouillage, il est possible de définir un succès du jeu à avoir pour crocheter le coffre.
La commande `/fk chests lock [succès]` permet d'indiquer ce prérequis pour le coffre actuellement regardé.
Pour par exemple exiger que le joueur ait récupéré l'œuf de dragon, il faut exécuter la commande suivante :

```
/fk chests lock minecraft:end/dragon_egg
```

Le succès peut également être sélectionné via une interface en exécutant la commande `/fk chests lock` sans argument.
