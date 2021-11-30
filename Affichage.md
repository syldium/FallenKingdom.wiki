Le texte et les supports d'affichage sont configurables dans le fichier `display.yml` et en jeu pour le *scoreboard* depuis la version **2.22.0** du plugin.

Placeholders
------------

Le plugin propose différentes valeurs de substitution - *placeholders* - pour afficher dynamiquement des valeurs :

|Clef|Rôle|
|----|----|
|`{D}`|Jours en jeu depuis le début de la partie|
|`{H}`|Heures en jeu selon le formatage sélectionné|
|`{M}`|Minutes en jeu selon le formatage sélectionné|
|`{TEAM}`|Nom de l'équipe du joueur|
|`{DEATHS}`|Nombre de morts du joueur|
|`{DEATHS_TEAM}`|Nombre de morts cumulées de l'équipe|
|`{KILLS}`|Nombre de morts du joueur|
|`{KILLS_TEAM}`|Nombre de joueurs tués cumulés de l'équipe|
|`{DIST}`|Distance entière entre le joueur et le centre de la base ou sinon le dernier portail|
|`{ARROW}`|Flèche directionnelle vers la base du joueur ou sinon le dernier portail|
|`{BASE_PORTAL}`|Texte *Base* ou *Portail* selon la dimension|
|`{ALLY}`|Nom de l'allié le plus proche|
|`{ALLY_DIR}`|Flèche directionnelle vers l'allié le plus proche|
|`{ALLY_DIST}`|Distance entière entre le joueur et l'allié le plus proche|
|`{ENEMY_BASE}`|Nom de l'équipe ennemie ayant la base la plus proche|
|`{ENEMY_DIR}`|Flèche directionnelle vers la base ennemie la plus proche|
|`{PVP?}`|Si les dégâts joueur contre joueur sont activés|
|`{TNT?}`|Si les assauts des bases peuvent commencer|
|`{NETHER?}`|Si le Nether est accessible|
|`{END?}`|Si l'End est accessible|

Supports d'affichage
--------------------

### Barre d'action

Clé de configuration : `actionbar`

Valeur : le texte affiché en jeu dès qu'un *placeholder* est mis à jour

Exemple :
```yaml
# FallenKingdom/display.yml
GlobalDisplayService:
  actionbar: '§fBase: §e{DIST} §l{ARROW} §fAllié: {ALLY} {ALLY_DIR} {ALLY_DIST}'
```

### Barre de boss

Clé de configuration : `bossbar`

Valeur : le style de la barre et le titre affiché

Exemple :
```yaml
# FallenKingdom/display.yml
GlobalDisplayService:
  bossbar:
    color: YELLOW # La couleur de la barre parmi https://papermc.io/javadocs/paper/1.17/org/bukkit/boss/BarColor.html#enum.constant.summary
    style: SOLID # Le style de la barre parmi https://papermc.io/javadocs/paper/1.17/org/bukkit/boss/BarStyle.html#enum.constant.summary
    title: '§2{H}h{M} §f- Base: §e{DIST} §l{ARROW}'
```

### Scoreboard

Clé de configuration : `scoreboard`

Valeur : le titre et les lignes affichées

Exemple :
```yaml
# FallenKingdom/display.yml
GlobalDisplayService:
  scoreboard:
    title: '§7[§5Fk§7] '
    sidebar:
    - §f§a§k§e
    - §6Jour {D} §2{H}h{M}
    - §m------------
    - 'Équipe : §e{TEAM}'
    - 'Morts : §e{DEATHS}'
    - 'Kills : §e{KILLS}'
    - 'Ennemi : {ENEMY_BASE} {ENEMY_DIR}'
    - Pvp {PVP?}
    - Assauts {TNT?}
    - Nether {NETHER?}
    - End {END?}
    - §m------------
    - §1§odevsylone
```

### Barres de progression

Lorsqu'un coffre est crocheté, une barre de progression entre 0 et 100% est affichée. En plus de contenir du texte, certaines peuvent faire varier un autre indicateur visuel.

Types existants :
- `actionbar` : L'avancée du crochetage est affichée dans la barre d'action.
- `bossbar` : Une barre de boss en haut de l'écran affiche la progression. Les mêmes paramètres qu'une barre de boss générique sont supportés.
- `hologram` : Une entité invisible est placée au niveau du coffre pour seulement le joueur en train de crocheter.

Deux *placeholders* existent dans le contexte d'une barre de progression :
- `{PROGRESS}` : la valeur entière de progression en pourcentage
- `{BARS}` : des barres verticales colorées marquant la progression. Ce *placeholder* a pour valeurs optionnelles le nombre total de barres, la couleur des complétées et la couleur des non complétées.

Exemple :
```yaml
# FallenKingdom/display.yml
GlobalDisplayService:
  progressbar:
    type: bossbar
    text: Ouverture… {BARS:15:rouge} §f{PROGRESS}%
    color: RED
    style: SOLID
```

Formats
-------

Différents éléments peuvent être formatés différemment selon leur configuration.

### Temps en partie

Par défaut, le temps est formaté pour correspondre à un cycle jour-nuit en jeu de 24 heures : il s'agit du formatage `cycle`.
Il accepte comme paramètres l'heure de début avec `start-time-day` et s'il s'agit d'un cycle de deux fois 12 heures avec `twelve-hours`.

Le temps passé peut aussi être affiché comme une durée écoulée à la manière d'un chronomètre en heure réelle : il s'agit du formatage `timer`.
Il peut être inversé avec la configuration de `countdown`.

Exemple d'un compte à rebours :
```yaml
# FallenKingdom/display.yml
GlobalDisplayService:
  tick-format:
    countdown: true # Décompte le temps
    type: timer # Basé sur l'heure réelle
```

### Sons

Les sons suivants sont configurables :
- démarrage d'une partie : `game-start-sound`
- mort d'un joueur après un évènement PvP : `death-sound`
- élimination d'un joueur : `elimination-sound`
- activation Nether/End/PvP/Assauts : `event-sound`

Le nom du son (`sound`), le volume (`volume`), la fréquence (`pitch`) et la catégorie (`category`, serveurs 1.9 et plus) sont configurables.

Exemple :
```yaml
# FallenKingdom/display.yml
GlobalDisplayService:
  death-sound:
    sound: entity.wither.spawn # Le nom du son joué au format du /playsound
    volume: 0.8 # Le volume entre 0 et 1
    pitch: 1.0 # La fréquence entre 0 et 1
    category: PLAYERS # La catégorie parmi https://papermc.io/javadocs/paper/1.17/org/bukkit/SoundCategory.html#enum.constant.summary
```
