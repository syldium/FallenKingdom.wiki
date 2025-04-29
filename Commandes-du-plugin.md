Cette page du wiki répertorie la quasi-totalité des commandes du plugin !


### Équipes

- `/fk team Create` --------- Crée une équipe.
- `/fk team Remove` --------- Supprime l'équipe.
- `/fk team AddPlayer` ------ Ajoute un joueur dans une équipe.
- `/fk team RemovePlayer` --- Retire le joueur de son équipe.
- `/fk team Random` --------- Réparti aléatoirement les joueurs.
- `/fk team SetColor` ------- Modifie la couleur d'affichage d'une équipe.
- `/fk team ChestsRoom` ----- Gérer le système de salle des coffres.
- `/fk team SetBase` -------- Crée la base de l'équipe. Le contour sera de la matière du bloc dans votre main, ou alors celui précisé juste après le rayon.
- `/fk team List` ----------- Donne le détail de toutes les équipes.
- `/fk team Tp` ------------- Téléporte dans la base d'une équipe.


### Règles

__➥ A/D = "Active ou désactive"__

__➥ La *blocklist* est la liste de blocs qui peuvent être posés en dehors de sa base et dans les bases adverses.__

- `/fk rules DeepPause` ----------- A/D La pause profonde (Arrêt des mobs, etc...).
- `/fk rules AutoPause` ----------- A/D Pause à la fin de chaque jour et/ou capture de base.
- `/fk rules EternalDay` ---------- A/D La nuit.
- `/fk rules FriendlyFire` -------- A/D Le pvp entre coéquipiers.
- `/fk rules RespawnAtHome` ------- A/D Si le joueur n'a pas de lit, true=respawn dans sa base, false=respawn au spawn du monde.
- `/fk rules HealthBelowName` ----- A/D Permet de voir/ne plus voir la vie des joueurs sous leur pseudo.
- `/fk rules TntJump` ------------- A/D Possibilité de tower/sauter sur des tnt pour entrer dans une base.
- `/fk rules EnderPearlAssault` --- A/D Autorise ou non d'entrer dans une base ennemie en se téléportant.
- `/fk rules DayDuration` --------- Modifie la durée en minute d'un jour.
- `/fk rules AllowBlock` ---------- Ajoute un bloc à la *blocklist*.
- `/fk rules DenyBlock` ----------- Retire un bloc de la *blocklist*.
- `/fk rules DisabledPotions` ----- Retirer certaines potions du jeu.
- `/fk rules ChargedCreepers` ----- Paramétrage des creepers chargés (Taux de spawn - Nombre de tnt - Probabilité de drop).
- `/fk rules ChestLimit` ---------- Limite de profondeur des coffres (0 = désactivé).
- `/fk rules DeathLimit` ---------- Nombre de morts maximal (0 = désactivé).
- `/fk rules PlaceBlockInCave` ---- Modifier le nombre de blocs de roche nécessaire au dessus de la tête d'un joueur pour qu'il puisse poser des blocs en dehors de sa base (0 = jamais).
- `/fk rules TntCap` -------------- Définit le jour auquel les assauts peuvent commencer.
- `/fk rules PvpCap` -------------- Définit le jour auquel le pvp est activé.
- `/fk rules NetherCap` ----------- Définit le jour auquel le nether devient accessible.
- `/fk rules Endcap` -------------- Définit le jour auquel l'end devient accessible.
- `/fk rules List` ---------------- Donne la liste des règles activées.
- `/fk rules GlobalChatPrefix` ---- Modifier le préfixe pour parler dans le chat global.


### Partie

- `/fk game StarterInv` --- Modifier l'inventaire de départ.
- `/fk game Start` -------- Lance la partie.
- `/fk game Pause` -------- Met en pause.
- `/fk game Restore` ------ Restaure l'état complet des joueurs au moment de la pause.
- `/fk game Resume` ------- Reprend la partie après une pause.
- `/fk game Stop` --------- Arrête complètement la partie.
- `/fk game Reset` -------- Supprime toute la configuration actuelle du plugin.


### Scoreboard

- `/fk scoreboard Edit` --------- Ouvre l'interface de configuration du scoreboard.
- `/fk scoreboard SetLine` ------ Modifie une ligne du scoreboard.
- `/fk scoreboard RemoveLine` --- Retire une ligne du scoreboard.
- `/fk scoreboard Undo` --------- Annule la dernière opération effectuée sur le scoreboard.
- `/fk scoreboard SetName` ------ Modifie le nom (En haut du scoreboard).
- `/fk scoreboard LeaveEdit` ---- Quitte l'interface de configuration du scoreboard.
- `/fk scoreboard Reset` -------- Réinitialise l'agencement du scoreboard.


### Coffres à crocheter

- `/fk chests Add` ------ Le coffre devant vous devient un coffre à crocheter.
- `/fk chests Remove` --- Le coffre à crocheter devant vous redevient normal.
- `/fk chests Lock` ----- Verrouille le coffre tant que le joueur n'a pas un succès, en plus du jour d'ouverture.
- `/fk chests Unlock` --- Retire à un coffre le succès nécessaire pour l'ouvrir.
- `/fk chests List` ----- Affiche la liste des coffres à crocheter.


### Langues

__➥ Les langues disponibles sont le Français (`fr`) et l'Anglais (`en`).__

- `/fk lang Set` ------- Charge un fichier de langue.
- `/fk lang TryLoad` --- Vérifie les fichiers de traduction.