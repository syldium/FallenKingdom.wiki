Cette page a pour but d'expliquer comment le plugin gère la déroulement d'une partie, et les actions que vous pouvez effectuez durant celle-ci.

Pour lancer la partie une fois que vous avez [configuré le plugin](https://github.com/Etrenak/FallenKingdom/wiki/Configurer-son-FK-rapidement),  utilisez la commande `/fk game start`.

### Gestion du temps
La partie démarre au jour 1 à 06h00 du matin. Les journées durent 20 minutes par défaut ([En savoir plus](#)). Lorsque l'heure du scoreboard atteint de nouveau 06h00 du matin, on passe au jour suivant.

### Coffres à crocheter
Si vous avez configuré des [coffres à crocheter](#), le plugin annonce au jour prévu lorsqu'un coffre est crochetable.

### Mise en pause
Si vous souhaitez mettre en pause votre partie, utilisez la commande `/fk game pause`. Le temps s'arrête, et l'état des joueurs est sauvegardé.
Si vous souhaitez restaurer l'état des joueurs comme au début de la pause, utilisez la commande `/fk game restore <numéro de la pause>`
Lorsque vous voulez reprendre la partie, utilisez la commande `/fk game resume`. 

### Capture d'une salle des coffre
Lorsqu'une salle des coffres est capturée, la capture est annoncée à tous les joueurs du serveur et la partie est mise en pause. 

Si vous souhaitez réattribuer une équipe à certains joueurs, vous devez le faire manuellement avec les commandes `/fk team removePlayer` et `/fk team addPlayer`.

Le plugin ne considère pas l'équipe comme "éliminée". Pour que tout le monde puisse casser les blocs dans la base d'une équipe qui aurait vu sa salle des coffre capturée et ses joueurs répartis dans d'autres équipes, vous devez utiliser la commande `/fk team remove` qui va supprimer l'équipe et la configuration de sa base.

Si il ne restait plus que 2 équipes, la partie devrait être terminée, cependant le plugin se contente de mettre la partie en pause. C'est donc à vous de [stopper la partie](https://github.com/Etrenak/FallenKingdom/wiki/Gestion-de-la-partie#arr%C3%AAter-la-partie) si vous le souhaitez.

### Arrêter la partie
Pour arrêter une partie, utilisez la commande `/fk game stop`
Lorsqu'une partie s'arrête, le temps reviens à 0 et il n'est plus possible de revenir en arrière.
Cependant, le plugin ne modifie pas :
 - L'état des joueurs (Vie, position, inventaire, etc...)
 - L'état de la map (Blocs cassés, posés, etc...)
 - Les paramètres du plugin (Règles, équipes, inventaire de départ)
 - La configuration des coffres à crocheter ni leur contenu

### Réinitialiser les paramètres du plugin
Lorsque vous réinitialisez les paramètres avec la commande `/fk game reset`, le plugin [stoppe d'abord la partie](https://github.com/Etrenak/FallenKingdom/wiki/Gestion-de-la-partie#arr%C3%AAter-la-partie). Après cela, toutes les commandes du plugin qui ont été utilisées perdent leurs effets. C'est à dire que :
 - Toutes les équipes sont supprimées
 - Les règles sont remises à leur valeur par défaut
 - L'inventaire de départ est vidé
 - La configuration des coffres à crocheter est supprimée
Cependant, le plugin ne modifie pas :
 - L'état des joueurs (Vie, position, inventaire, etc...)
 - L'état de la map (Blocs cassés, posés, etc...)
 - Le contenu des coffres, qu'ils soient à crocheter ou non	