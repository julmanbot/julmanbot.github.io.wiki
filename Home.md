# Bienvenue dans le wiki de JulManBOT !

## Commandes

> **⚠ Toutes les commandes listés ici peuvent être exécuter en messages privés _sauf les commandes nécessitant des permissions_**

 - ### `autokick <info/edit>` *Permission nécessaire : gérer les salons*
   Une commande pour auto-exclure les membres inactifs

    - Argumment n°1
       - `info`, affiche la configuration du plugin.
       - `edit`, modifie la configuration du plugin.

 - ### `avatar [utilisateur]` *Permission nécessaire : aucune*
   Kidnappe son avatar ou celui d'un autre...

   ![Image d'exemple](https://i.imgur.com/hnE6SGI.png)

    - Argument n°1
       - `<non donné>`, affiche votre avatar.
       - `utilisateur donné`, affiche l'avatar de l'utilisateur demandé.

 - ### `ban <utilisateur>` *Permission nécessaire : bannir des membres*
   Banni des membres, à utiliser qu'en cas d'extrème urgence !

    - Argument n°1
       - `utilisateur donné`, banni l'utilisateur donné si il n'a pas la permission de gérer les salons et si ce n'est pas vous.

 - ### `beauti [utilisateur]` *Permission nécessaire : aucune*
   Vous êtes magnifique dans l'espace, non ?

   ![Image d'exemple](https://i.imgur.com/DWd0asl.png)

    - Argument n°1
       - `<non donné>`, vous affiche dans l'espace.
       - `utilisateur donné`, affiche l'utilisateur donné dans l'espace.

 - ### `cat` *Permission nécessaire : aucune*
   Il est mignon...

   ![Image d'exemple](https://i.imgur.com/fC3RAP9.png)

   Action : Affiche une image de chat.

 - ### `cheh <utilisateur>` *Permission nécessaire : aucune*
   CHEH !

    - Argument n°1
       - `utilisateur donné`, envoie un message mentionnant l'utilisateur.

 - ### `clear [nombre]` *Permission nécessaire : gérer les messages*
   Tous ces messages, direction la poubelle !

    - Argument n°1
       - `nombre donné entre 1 et 100`, supprime tous les messages datant de moins 2 semaines du salon dans la plage donné.

 - ### `config [clé] <[valeur]>` *Permission nécessaire : administrateur*
   Affiche ou change la configuration du serveur !

    - Argument n°1
       - `<non donné>`, affiche la configuration du bot.
       - `clé`, modifie la valeur de la clé, argument n°2 obligatoire si donné.
    - Argument n°2
       - `valeur`, modifie la clé avec la valeur.

 - ### `de` *Permission nécessaire : aucune*
   Vous n'en avez pas ? Je peux le remplacer !

   ![Image d'exemple](https://i.imgur.com/WvupjcN.png)

   Action : Lance un dé de 6 faces et affiche le résultat.

 - ### `dog` *Permission nécessaire : aucune* 
   Il est mignon !

   Action : Affiche une image de chien.

 - ### `filter [on/off/list/add/remove]` *Permission nécessaire : pas encore définie*
   Active/Désactive la liste de mots interdits...

   > **🚧 Commande en cours de développement.**

 - ### `help [commande]` *Permission nécessaire : aucune*
   Une aide global ou sur une commande.

    - Argument n°1
       - `<non donné>`, affiche la liste des commandes sans explication.
       - `commande existante`, affiche les détails et l'utilisation de la commande.

 - ### `heure [décalage en heure]` *Permission nécessaire : aucune*
   Il est quel heure ?

   Action : Affiche l'heure (UTC) avec le décalage horaire en heure si donné.

 - ### `info` *Permission nécessaire : aucune*
   Quelques informations sur moi.

   Action : Affiche les information sur le bot et l'uptime.

 - ### `joke <categorie>` *Permission nécessaire : aucune*
   Une blague ? C'est partie ! 🤣

   Action : Affiche une blague dans la catégorie demandée. 

 - ### `kick <utilisateur>` *Permission nécessaire : exclure des membres*
   Et hop, ça dégage !

   Action : Exclu l'utilisateur avec les même conditions que pour la commande `ban`.

 - ### `level [utilisateur]` *Permission nécessaire : aucune*
   Regarder votre niveau ou celui de quelqu'un...

   ![Image d'exemple](https://i.imgur.com/JrNfOYp.png)

   Action : Affiche votre niveaux sur le serveur ou d'un utilisateur.

 - ### `list` *Permission nécessaire : aucune*
   Fait la liste des membres connectés sur le serveur.

 - ### `mute <utilisateur>` *Permission nécessaire : gérer les messages*
   Toi, tu ne parle plus !

   Action : rend muet un membre.

 - ### `news` *Permission nécessaire : aucune*
   Voici les news !

 - ### `patchnote` *Permission nécessaire : aucune*
   Ils ont ajouté quoi dans la dernières mise à jour ?

   Action : affiche le dernier patch-note.

 - ### `pileface` *Permission nécessaire : aucune*
   Pile ou face !

   Action : Lance un pile ou face.

 - ### `ping` *Permission nécessaire : aucune*
   Pong !

   Action : donne le ping du bot.

 - ### `poll <question>` *Permission nécessaire : gérer les messages*
   Question !

   Action : pose une question avec 3 réponses possibles, oui, peut-être ou non.

 - ### `prefix [prefixe]`
   Et hop, le prefixe !

   - Argument n°1
      - `<no donné>`, donne le préfixe actuel. *Permission nécessaire : aucune*
      - `prefixe`, modifie le préfixe actuel. *Permission nécessaire : gérer le serveur*

 - ### `qr <valeur>` *Permission nécessaire : aucune*
   Créer un QR code !

 - ### `rip` *Permission nécessaire : aucune*
   Coup dur !

   Action : envoie une image.

 - ### `send <message>` *Permission nécessaire : administrateur*
   Envoie un message via le bot.

 - ### `stoppoll <poll id>` *Permission nécessaire : gérer les salons*
   Supprime un poll du serveur !

 - ### `suggest <suggestion>` *Permission nécessaire : aucune*
   Fait une suggestion !

   Action : envoie la suggestion au salon configuré dans la configuration (`config`).

 - ### `unmute <utilisateur muté>` *Permission nécessaire : gérer les messages*
   Rétabli le droit à la parole !

   Action : redonne la parole à l'utilisateur muté.

 - ### `upmsg <message url>` *Permission nécessaire : gérer les messages*
   Fait remonter un message !

 - ### `user-info <utilisateur>` *Permission nécessaire : gérer les rôles*
   Voir les infos sur un mec, c'est possible

 - ### `warn <utilisateur> <action>` *Permission nécessaire : gérer les rôles ou les permissions*
   Averti un pello.

   Actions disponibles : `add`, `remove`, `clear-all`, `list`

   Action : gére les avertisements d'un utilisateur.

 - ### `weather <ville ou lieu>` *Permission nécessaire : aucune*
   Quel temps fait-il ici ?

   Action : affiche la météo d'un lieu.

 - ### `youtube <recherche>` *Permission nécessaire : aucune*)
   Fait des recherches sur YouTube.

## API

> Le point d'interaction avec le bot : **`http://45.92.108.156:2555/api`**

 - ### `GET /status`
Donne le statut du bot

> Réponse : 

Codes possibles : **200**

```json
{
    "bot": {
        "name": "texte"
    },
    "guilds_count": "nombre",
    "users_count": "nombre",
    "tag": "texte",
    "ping": "nombre",
    "uptime": "nombre",
    "uptime_format": {
        "days": "nombre",
        "hours": "nombre",
        "minutes": "nombre",
        "seconds": "nombre",
    },
    "readyAt": "date en texte"
}
```

 - ### `GET /server/{serveur id}`
Retourne la configuration global du serveur.

> Réponse : 

Codes possibles : **200**, **404**

Si **200**, 
```json
{
    "prefix": "texte",
    "remove_commands": "booléen",
    "suggest": "salon textuel en id"
}
```

Si **404**,
```json
{
    "code": 404,
    "message": "Guild not found"
}
```