Le plugin Fallen Kingdom possède une liste de fonctionnalités avancées décrites ci-dessous.

## Commande OP only

Pour cela il suffit d'activer la vérification des permissions avec `enable-permissions: true` dans le fichier `./plugins/FallenKingdom/config.yml`.
Plus précisément, les permissions sont :

-   `fallenkingdom.player` pour les commandes de joueurs (`default: true`)
-   `fallenkingdom.admin` pour celles qui éditent la partie (`default: op`)

## Activer le plugin seulement dans certains mondes

Par défaut, le plugin est activé dans tous les mondes du serveur. L'interdiction de poser des blocs est activée dès lors qu'une base est définie dans cette dimension.

Il est tout de même possible de n'activer le plugin que dans certaines dimensions : il ne se déclenchera pas dans les autres mondes (pas de règle du plugin, pas de scoreboard…).

Pour ce faire : il faut activer la vérification du monde avec `world-check: true` dans le fichier `./plugins/FallenKingdom/config.yml` et modifier la liste des mondes affectés dans la section `affected-worlds`.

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

> Ici, le plugin sera activé dans les trois dimensions de base (si leur nom n'a pas été modifié) ainsi que dans la dimension personnalisée `my_custom_dimension` mais pas dans des dimensions portant d'autre nom.

> ⚠️ Le plugin ne permet pas de créer des dimensions personnalisées : seulement de s'activer ou non dans certains mondes.

> Le plugin est aussi compatible avec les [dimensions personnalisées avec datapack](https://syldium.github.io/worldgen/) depuis Minecraft `1.16.2`.

## Déclencher des .mcfunction

Il est possible de déclencher des .mcfunction personnalisées lorsqu'un évènement particulier se produit -> [Les .mcfunction avec le plugin](https://github.com/Etrenak/FallenKingdom/wiki/Les-mcfunctions-avec-le-plugin)