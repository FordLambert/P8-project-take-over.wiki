# La passerelle entre utilisateur et données

Les actions du Contrôleur se situent entre le Modèle et le Vue, son rôle va en effet être d’interpréter les événements arrivants sur la page (l'utilisateur à appuyé sur la touche entrée pour ajouter un nouveau todo) pour pouvoir transmettre des instructions au Modèle ("ajoute ce todo à la liste").  

Le Contrôleur va ainsi avoir plusieurs méthodes lui permettant de créer ou de modifier un todo selon le texte rentré par l'utilisateur (récupéré par les événements de la Vue) et indiquer au Modèle de mettre à jour le stockage en conséquence.  
Il va également pouvoir mettre à jour le nombre de todos ou bien modifier quels todos doivent être afficher par la vue selon le mode d'affichage actuel (tous, actifs uniquement, validés uniquement).

De fait, le fichier "controler.js" est le cœur de notre application. C'est ici que les instructions seront données avant d'être exécutée par la Vue et le Modèle.

## API  
[controller.js](https://github.com/FordLambert/P8-project-take-over/blob/master/step2%20-%20testing/js/controller.js)

|méthode|visibilité|description|
|-------|----------|-----------|
|setView|publique|initialise la vue|
|showAll|publique|récupère tout les todos via le Modèle et demande leur affichage par la Vue|
|showActive|publique|récupère les todos actifs via le Modèle et demande leur affichage par la Vue|
|showCompleted|publique|récupère les todos complétés via le Modèle et demande leur affichage par la Vue|
|addItem|publique|demander au Modèle l'ajout d'un nouveau todo|
|editItem|publique|fait passer la Vue en mode édition en ciblant un todo récupéré par le Modèle|
|editItemSave|publique|fait sortir la Vue du mode édition et demande au Modèle la mise à jour du todo correspondant|
|editItemCancel|publique|annule le mode edition|
|removeItem|publique|demande au Modèle la suppression d'un todo|
|removeCompletedItems|publique|demande au Modèle la suppression de tout les todos complétés|
|toggleComplete|publique|demande au Modèle de modifier un todo en "complété" ou "non complété" puis demande la mise à jour de la Vue|
|toggleAll|publique|demande au Modèle la mise à jour de tout les todos en "complétés ou "non complétés"|
|_updateCount|privée|demande le nombre de todos au Modèle puis demande à la Vue la mise à jour des éléments de la page que cela impact|
|_updateFilterState|privée|met à jour le filtre des todos lors de la modifications de ceux-ci (puis apelle _filter)|
|_filter|privée|filtre les todos en fonction de la selection actuelle (tous, actifs uniquement, complétés uniquement)|

