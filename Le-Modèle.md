# Interaction avec le "stockage"

Le fichier "model.js" est donc le modèle de notre application, c'est lui qui aura pour rôle de gérer les actions conncernant le stockage de no todos.
En l’occurrence, sur cette application, le stockage ne se fait pas grâce à une base de données mais grâce au stockage local, le fichier représentant ceci est "store.js". Son rôle est assez restreint et ses méthodes sont comparables à ce qu'une base de données classique effectuerait (sauvegarder, supprimer, attribuer un id unique...).

Notre Modèle va quand à lui simplement appliquer les demandes du Controlleur sur le stockage avec une suite de méthode assez classique : C.R.U.D. (create, read, update, delete). On peut néanmoins noter en plus la présence d'une méthode ayant pour but de retourner le nombre de todos présents dans le stockage.