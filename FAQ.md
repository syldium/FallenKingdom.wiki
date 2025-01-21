Bienvenue dans la FAQ du plugin, si vous ne trouvez la réponse à vos questions, cliquez [ici](https://github.com/syldium/FallenKingdom/wiki/FAQ#tu-as-toujours-un-soucis--thinking).

Vous pouvez aussi jeter un œil aux [autres pages du wiki](https://github.com/syldium/FallenKingdom/wiki#diff%C3%A9rentes-page-du-wiki--index-%EF%B8%8F) ! 

### Comment puis-je installer le plugin ? :thinking:

Pour installer le plugin c'est très simple !
À partir de [la page du plugin](https://modrinth.com/plugin/fallenkingdom/versions), cliquez sur le bouton de téléchargement de la dernière version et placez le *.jar* téléchargé dans le dossier `plugins` situé à la racine de ton serveur !  
> :warning: Un serveur basé sur Spigot (comme Spigot/Paper) est nécessaire pour que le plugin fonctionne ! Souvent, les hébergeurs proposent une installation automatique des plugins, il faut donc chercher `FallenKingdom` dans la barre de recherche et installer la dernière version !

### Comment puis-je créer un serveur Minecraft ? :thinking:

Voici quelques ressources expliquant comment mettre en place un serveur Minecraft supportant les plugins :
- [:fr: Installer un serveur Spigot](https://bit.ly/3dxpzUc)
- [:gb: Commencer avec un serveur Paper](https://docs.papermc.io/paper/getting-started)
> :warning: Note : Les hébergeurs Minecraft proposent souvent un installateur automatique permettant de créer directement un serveur Spigot ou Paper.

### Comment puis-je configurer le plugin ? :thinking:

 Configure le plugin à ta guise en utilisant les commandes dans le jeu :
`/fk help` !

### Quelles sont les versions de Minecraft où je peux jouer ? :thinking:

Les versions de Minecraft __Java Édition__ prises en charge par le plugin sont toutes celles supérieures à la **1.8.3** !
> :warning: Le plugin ne supporte pas les Snapshots !

### Comment je place une base ? :thinking:

Pour mettre une base c'est très simple !
`/fk team setBase <équipe> <radius> [bloc]`

*La valeur `[bloc]` est facultative, elle permet seulement de définir un début de contour autour de la base avec le bloc de votre choix (comme de la pierre taillée `minecraft:cobblestone`)*

Le radius (ou rayon en français) de la base est le nombre de blocs entre le centre de la base et un de ses côtés (pour le trouver : côté de la base divisé par 2 moins 0,5 ; donc si votre base fait du 21×21 il faudra faire : `21 ÷ 2 - 0,5` ce qui donne 10. Donc si votre base fait du 21 sur 21 le radius sera égal à 10 !). La valeur `[bloc]` indique quel bloc va entourer votre base (à la place d'utiliser `minecraft:<votre bloc>`, vous pouvez tout simplement mettre le bloc que vous voulez dans votre main quand vous tapez la commande !)
> :warning: Vous devez être au centre de là où vous voulez définir votre base; les dimensions de votre base doivent être un nombre impair pour que la base ait un centre (exemple : ~~20×20~~ → 21×21) !

### Quelles sont les couleurs d'équipes prises en charge par le plugin ? :thinking:

Le plugin prend en charge la plupart des couleurs de Minecraft.
- Les couleurs pour les équipes sont listées en utilisant l'auto-complétion (avec la touche tabulation) de la commande `/fk team setColor`.
- Dans le scoreboard, tous les codes couleurs sont supportés ([Liste complète](https://minecraft.tools/fr/color-code.php) - remplacer le caractère `§` par `&` dans le chat).
- À partir de la **1.16**, toutes les couleurs d'équipe au format RGB (hexadécimal) (exemple : `#a7375f`) sont supportées.

### Comment déplacer les messages d'entrée/sortie de base en dehors du chat ? :thinking:

La plupart des messages affichés par le plugin sont modifiables, et leur [emplacement](https://github.com/syldium/FallenKingdom/wiki/Affichage) peut, selon les cas, être changé.
C'est le cas des messages d'entrée/sortie de base et de salle des coffres.
Pour les déplacer vers la barre d'action, désactiver premièrement leur apparition dans le chat en éditant le fichier `plugin/FallenKingdom/display.yml` :

```yml
  # ...
  notification:
    region-change: dummy # Remplacer depuis "chat"
```

Puis, dans ce même fichier `display.yml`, définissez un texte à afficher dans la barre d'action. Dans cet exemple, nous affichons le message de changement de base :

```yml
  # À insérer, sauf si déjà présent
  actionbar: '{REGION_CHANGE}'
```

Pour afficher davantage d'informations, consultez la [page dédiée à l'affichage](https://github.com/syldium/FallenKingdom/wiki/Affichage).

### Comment retirer définitivement les tips ? :thinking:

**Sachez qu'avant tout, les `tips` sont automatiquement désactivés au lancement de la partie !**
Pour les désactiver, il faut les retirer de votre fichier de traduction : `plugins/FallenKingdom/locales/messages_fr.properties`.

Aperçu des lignes 435 à 450 (lignes où sont présents les `tips`) du fichier de traduction `messages_fr.properties` :

```properties
tip.bug=Un problème ? Alertez l'équipe de développement !
tip.chargedCreepers=Gérer les creepers chargés qui donnent de la &cTNT&b !
tip.dayDuration=Changer la durée d'un jour !
tip.disabledPotions=Désactivez certaines potions de la partie !
tip.discord=Notre discord : &e&lhttps://discord.gg/NwqFNa6 &b!
tip.autoPause=Programmer des pauses automatiques !
tip.lockedChest=Créez des coffres à crocheter !
tip.placeBlockInCave=Pour poser des blocs en caverne !
tip.restore=À utiliser après une pause !
tip.scoreboardEdit=Modifier le scoreboard à votre guise !
tip.starterInv=Personnalisez le stuff de départ !
tip.tabCompletion=Faites &l[tab] &ben écrivant votre commande, elle s'écrira toute seule &b!
tip.tntJump=Empêcher les tours en &cTNT&b !
tip.waterNextToBase=Les seaux ne peuvent être posés contre une muraille adverse !
tip.chestLock=Verrouille un coffre à crocheter jusqu'à l'obtention d'un progrès !
tip.fkAdvertisements=Faites la publicité de &b&lvotre &bFallen Kingdom sur notre serveur Discord !
```

En retirant, les lignes ci-dessus __**(seulement ce qu'il y a après les `=`)**__ de votre fichier de traduction (sans oublier d'enregistrer les modifications) puis en redémarrant votre serveur, les `tips` n’apparaîtront plus !
> :warning: Les `tips` sont des conseils (littéralement), il est donc conseillé de les laisser pour une configuration optimale !

### Comment ajouter une map personnalisée sur mon serveur ? :thinking:

Commencez par éteindre votre serveur, (il vous faut un accès FTP à votre serveur pour les prochaines manipulations) ensuite supprimez le dossier `world` situé dans la racine de votre serveur. Uploadez le __dossier__ (pas l'archive) de votre map puis renommez-le `world`. Redémarrez votre serveur, et c'est dans la poche !
> :warning: Souvent les hébergeurs proposent un installateur automatique pour les maps, dans ce cas-là c'est encore plus simple ! :wink:

### Tu as toujours un soucis ? :thinking:

Si tu rencontres un soucis, un bug ou que tu souhaites nous donner une idée d'amélioration au plugin :

→ Rejoins [notre serveur Discord](https://discordapp.com/invite/SmAAFxh) ! ← 