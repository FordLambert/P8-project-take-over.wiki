# L'interaction avec l'utilisateur

La Vue est donc représentée dans l'application avec le fichier "view.js" mais également, d'une certaine manière, par "templates.js".  

Le fichier "templates.js" à en effet un rôle sur ce qui sera visible par l'utilisateur. Même s'il n'influe pas directement dessus, il va, à la demande de la Vue ("view.js"), générer le code HTML qui sera ensuite ajouté à la page.  
En partant d'un modèle de base, des balises li (chaque todo étant en fait une puce dans une liste) et des div, "templates.js" va compléter ses informations avec les données reçues par la Vue (titre du todo, est-il complété ou pas...) et va retourner un morceau de DOM sous forme de chaîne de caractères correspondant à la liste actuelle.  
La Vue pourra ensuite ajouter ceci sur la page.

Le rôle de la Vue ("view.js") sera donc, dans un premier temps, de modifier l'apparence de la page.  
Pour ceci elle aura à sa disposition un certain nombre de méthodes: rajouter du HTML sur la page, en supprimer au contraire, modifier la class de certains éléments pour impacter leur affichage (texte barré par exemple) ou bien "décider" de rendre visible/invisible un élément (pas de bouton "clear completed" si aucun todo n'est terminé).  

Par ailleurs, la vue va cibler certains éléments du Dom (le bouton "clear completed" par exemple) en les associant à des objets auxquels elle a accès (this.$clearCompleted dans ce cas). Elle pourra ensuite créer un système de gestion événementielle souple qui s'adapte facilement à différents événements en ciblant l'objet concerné.

## API
### [view.js](https://github.com/FordLambert/P8-project-take-over/blob/master/step2%20-%20testing/js/view.js)

|méthode|visibilité|description|
|-------|----------|-----------|
|bind|publique|lie une liste d’événements (clic, double clic...) à une méthode servant de callback (souvent render) |
|render|publique|exécute la commande passée en paramètre en appelant sa méthode privée correspondante|
|_removeItem|privée|supprime un todo grâce à son id|
|_clearCompletedButton|privée|rend visible ou cache le bouton "clear completed"|
|_setFilter|privée|sélectionne les éléments du Dom selon le chemin actuel (tous, actifs uniquement, complétés uniquement)|
|_elementComplete|privée|selon le statut (terminé ou non) du todo, attribue un nom de class "completed" ou vide|
|_editItem|privée|modifie un todo en input de manière à permettre la modification du titre par l'utilisateur|
|_editItemDone|privée|remet un todo à son visuel de base quand l'édition du titre est terminée|
|_itemId|privée|retourne l'id d'un élément du Dom sous forme de chaîne de caractères|
|_bindItemEditDone|privée|quitte le mode édition si l'on clique en dehors de la zone|
|_bindItemEditCancel|privée|quitte le mode édition si l'on appuie sur la touche echap|

### [templates.js](https://github.com/FordLambert/P8-project-take-over/blob/master/step2%20-%20testing/js/template.js)

|méthode|visibilité|description|
|-------|----------|-----------|
|show|publique|retourne un ensemble d'éléments HTML sous forme de chaîne de caractères, les balises sont complétées avec le data passé en paramètre (titre, nom de classe...)|
|itemCounter|publique|retourne la chaîne de caractères "x item(s) left" en conjuguant "item" correctement selon le nombre de todos actifs|
|clearCompletedButton|publique|retourne une chaîne de caractères pour le bouton de suppression de todos terminés. Selon le cas (si nous avons des todos complets), la chaîne est soit vide soit contient le texte "clear completed"|