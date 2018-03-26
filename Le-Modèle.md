# Interaction avec le "stockage"

Le fichier "model.js" est donc le modèle de notre application, c'est lui qui aura pour rôle de gérer les actions conncernant le stockage de no todos.
En l’occurrence, sur cette application, le stockage ne se fait pas grâce à une base de données mais grâce au stockage local, le fichier représentant ceci est "store.js". Son rôle est assez restreint et ses méthodes sont comparables à ce qu'une base de données classique effectuerait (sauvegarder, supprimer, attribuer un id unique...).

Notre Modèle va quand à lui simplement appliquer les demandes du Controlleur sur le stockage avec une suite de méthode assez classique : C.R.U.D. (create, read, update, delete). On peut néanmoins noter en plus la présence d'une méthode ayant pour but de retourner le nombre de todos présents dans le stockage.

## API publique  
### [model.js](https://github.com/FordLambert/P8-project-take-over/blob/master/step2%20-%20testing/js/model.js)

|méthode|visibilité|description|
|-------|----------|-----------|
|create|publique|créé un todo avec un titre (ex: "Faire des pâtes")|
|read|publique|retourne un todo grâce à son id|
|update|publique|met à jour un todos grâce à son id, nécessite également les données à mettre à jour|
|remove|publique|supprime un todo grâce à son id|
|removeAll|publique|supprime tout les todos du stockage|
|getCount|publique|Retourne le nombre de todos actuellement stocké|

### [store.js](https://github.com/FordLambert/P8-project-take-over/blob/master/step2%20-%20testing/js/store.js)

|méthode|visibilité|description|
|-------|----------|-----------|
|find|publique|retourne un todo|
|findAll|publique|retourne la liste des todos actuellement stockée|
|createRandomId|publique|retourne un id aléatoire à la condition que celui-ci ne soit utilisé par aucun autre todo|
|save|publique|met à jour un todo selon le data passé en paramètre. Si aucun id n'est précisé un nouveau todo sera créé avec ce data|
|remove|publique|supprime un todo identifié grâce à son id|
|drop|publique|supprime le stockage local pour en recréer un nouveau|

