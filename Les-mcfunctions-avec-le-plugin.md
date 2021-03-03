Ce tutoriel vous expliquera comment utiliser les fonctions minecraft avec le plugin.
> ⚠️ Si votre serveur est dans une version antérieur à la 1.12 ce tutoriel ne fonctionnera pas !

### Une fonction ?

D'abord, qu'est-ce qu'une fonction dans (ou en anglais function) ?

Une fonction est une liste de commande/tâche qui s'exécute grâce à des déclencheurs (lors de la réalisation d'un progrès par exemple).


### Activer les fonctions avec le plugin ?

Il existe deux déclencheurs avec le plugin :
- `newday` → s'exécute quand un jour est passé.
- `win` → s'exécute quand une équipe capture la salle des coffres d'une équipe adverse.

Pour commencer, il faut activer les fonctions avec le plugin, donc rendez-vous dans `./plugins/FallenKingdom/config.yml`

Aperçu du fichier `config.yml` par défaut :

```yml
#Activer ou non la vérification des permissions lorsqu'une commande est exécutée
enable-permissions: false

#Activer ou non le support des .mcfunction personnalisées (à partir de la 1.12)
enable-mcfunction-support: false

#Fichier de langue chargé
lang: "unknown"

# Choisir si le plugin s'active seulement dans certains mondes
world-check: false
# Mondes affectés par le plugin
affected-worlds:
  - world
  - world_nether
  - world_the_end
```

Il suffit maintenant de mettre `true` à la place de `false` sur la ligne 5 !
À présent que nous avons activé le support des fonctions avec le plugin, avant de créer nos propres fonctions, on va voir où devons-nous les créer !


### Chemin d'accès de nos fonctions (1.12)

En `1.12` les fonctions sont stockés dans le dossier de la carte du serveur (par défaut nommé `world`) : `./world/data/functions`.

Désormais créons un sous dossier dans le dossier `functions`, nous devons l'appelé `fallenkingdom` et c'est dans ce dossier que nous créerons toutes nos fonctions.


### Chemin d'accès de nos fonctions (1.13+)

À partir de la `1.13`, les fonctions sont stockés dans les packs de données, ou `datapacks` en anglais : `./world/datapacks`.

Dans votre carte (par défaut nommé `world`), ouvrez à présent votre dossier datapacks et créez en un nouveau que vous pouvais par exemple nommé `fkdatapack`, ouvrez celui-ci et créez un fichier `pack.mcmeta` et mettez à l'intérieur :

```json
{
    "pack": {
        "description": "fk functions",
        "pack_format": 6
    }
}
```
La valeur `"pack_format"` est variable selon votre version de Minecraft, de la `1.13` à la `1.14.4` le `pack_format` est `4`, de la `1.15` à la `1.16.1` ce sera `5`, et de la `1.16.2` à la `1.16.5` ce sera `6` !

Maintenant que vous avez enregistré votre fichier `pack.mcmeta` créez un nouveau fichier `data`, à l'intérieur de ce dossier créez un nouveau fichier, nous allons l'appeler par exemple `fk` (si vous souhaitez l'appeler autrement, sachez que ce fichier peut uniquement contenir les symboles suivants : "0123456789", "abcdefghijklmnopqrstuvwxyz", et "_-").

Dans votre dossier `fk` nous allons encore créer un autre fichier que vous allez nommé `functions` et à l’intérieur de ce dossier `functions` on va encore une fois créer un nouveau fichier (promis c'est le dernier) que vous devez appelé `fallenkingdom`.

Et c'est dans ce dossier `fallenkingdom` que seront stockés toutes nos fonctions !


### Créer nos fonctions (1.12+)

Dans ce tutoriel, nous allons utiliser `newday` comme exemple, créez un fichier (dans le dossier `fallenkingdom`) et nommez-le `newday.mcfunction`.
Pour ouvrir ce type de fichiers, la plupart des logiciels de traitement de texte font l'affaire (bloc-notes, notepad++ etc).

[Comme dit plus haut](https://github.com/Etrenak/FallenKingdom/wiki/Les-mcfunctions-avec-le-plugin#activer-les-fonctions-avec-le-plugin-), la fonction `newday` s'exécutera à chaque nouveau jour.

Désormais, ouvrez votre fichier `newday.mcfunction` et écrivez la commande à exécuter sans le `/` (une commande par ligne), dans ce tutoriel nous allons utiliser les commandes `tellraw` & `title`.

J'ai envie qu'à chaque nouveau jour, il y ait écrit : "Bonjour !" avec la couleur verte dans le tchat et qu'un titre s'affiche sur l'écran avec écrit : "Un jour est passé !" de couleur jaune.
Pour faire cela notre fichier `newday.mcfunction` ressemblera à ça :

```mcfunction
tellraw @a {"text":"Bonjour !","color":"green"}
title @a title {"text":"Un jour est passé !","color":"yellow"}
```
Rendu en image :
![](https://cdn.discordapp.com/attachments/451786546878742538/737993892645044325/RnYn4H9Gdifgf0ZDXMwP8A3i4cPphf4tAAAAAASUVORK5CYII.png)

Si vous avez du mal avec le `JSON` le site [Minecraft Tools](https://minecraft.tools/fr/) peut vous aider à générer certaines commandes !