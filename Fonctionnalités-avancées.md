Le plugin Fallen Kingdom possède une liste de fonctionnalités avancées décrite ci-dessous.

## Commande OP only

Pour cela il suffit d'activer la vérification des permissions avec `enable-permissions: true` dans le fichier `./plugins/FallenKingdom/config.yml`.
Plus précisément, les permissions sont :

-   `fallenkingdom.player` pour les commandes de joueurs (`default: true`)
-   `fallenkingdom.admin` pour celles qui éditent la partie (`default: op`)

## Activé le plugin selement dans certains monde

Par default, le plugin est activé dans tous les mondes du serveur et l'interdiction de posé des blocs est activé à partir du moment qu'il y a au moins une base dans la dimention. Le scoreboard est quant à lui visible dans toutes les dimensions.

Il est tous de même possible de désactivé le plugin dans certaines dimensions : dans ce cas là, il se comportera comme si le plugin n'était pas présent dans ces dimensions (pas de règle du plugin, pas de scoreboard, ...)

Pour ce faire : il faut activé la vérification du monde avec `world-check: true` dans le fichier `./plugins/FallenKingdom/config.yml`. Ainsi que de modifié les valeurs de `affected-worlds` avec la liste des dimensions qui doivent être affecté.

Exemple :

```yml
# Choisir si le plugin s'active seulement dans certains mondes
world-check: true
# Mondes affectés par le plugin
affected-worlds:
    - world
    - world_nether
    - world_the_end
    - my_custom_dimension
```

> Ici, le plugin sera activé dans les trois dimensions de base ainsi que dans la dimension personnalisé `my_custom_dimension` mais pas dans des dimensions portant d'autre nom.

> ⚠️ Le plugin ne permet pas de créer des dimensions personnalisées : selement de s'activé ou non dans certain monde.

> Le plugin est aussi compatible avec les [dimensions datapack](https://syldium.github.io/worldgen/).

## MCFunction personnalisées

Il est possible de déclancher des MCFunctions personnalisées directement à l'aide d'évenement du plugin -> [Les MCfunctions avec le plugin](https://github.com/Etrenak/FallenKingdom/wiki/Les-mcfunctions-avec-le-plugin)
