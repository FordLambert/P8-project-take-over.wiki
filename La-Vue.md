# L'interaction avec l'utilisateur

La Vue est donc représentée dans l'application avec le fichier "view.js" mais également, d'une certaine manière, par "templates.js".  

Le fichier "templates.js" à en effet un rôle sur ce qui sera visible par l'utilisateur. Même si il n'influe pas directement dessus, il va, à la demande de la Vue ("view.js"), générer le code HTML qui sera ensuite ajouté à la page.  
En partant d'un modèle de base, des balises li (chaque todo étant en fait une puce dans une liste) et des div, "templates.js" va compléter ses informations avec les données reçues par la Vue (titre du todo, est-il complété ou pas...) et va retourner un morceau de DOM sous forme de chaîne de caractères correspondant à la liste actuelle.  
La Vue pourra ensuite ajouter ceci sur la page.

Le rôle de la Vue ("view.js") sera donc, dans un premier temps, de modifier l'apparence de la page.  
Pour ceci elle aura à sa disposition un certain nombre de méthodes, rajouter du HTML sur la page, en supprimer au contraire, modifier la class de certains éléments pour impacter leur affichage (texte barré par exemple) ou bien "décider" de rendre visible/invisible un élément (pas de bouton "clear completed" si aucun todo n'est terminé).  

Par ailleurs, la vue va cibler certains éléments du Dom (le bouton "clear completed" par exemple) en les associant à des objets auxquels elle à accès (this.$clearCompleted dans ce cas). Elle pourra ensuite créer un système de gestion événementiel souple qui s'adapte facilement à différents événements en ciblant l'objet concerné.

## API publique  
### [view.js](https://github.com/FordLambert/P8-project-take-over/blob/master/step2%20-%20testing/js/view.js)

|méthode|description|
|-------|-----------|
|bind|lie une liste d’événements (clic, double clic...) à une méthode servant de callback (souvent render) |
|render|execute la commande passée en paramètre en appelant sa méthode privée correspondante|
|_removeItem|surprime un todo grâce à son id|
|_clearCompletedButton|rend visible ou cache le bouton "clear completed"|
|_setFilter||
|_elementComplete|selon le status (terminé ou non) du todo, attribue un nom de classe "completed" ou vide|
|_editItem|modifie un todo en input de manière à permettre la modification du titre par l'utilisateur|
|_editItemDone|remet un todo à son visuel de base quand l'édition du titre est terminée|
|_itemId|parse a DOM element's id and return it|
|_bindItemEditDone|quitte le mode édition si l'on clique en dehors de la zone|
|_bindItemEditCancel|quitte le mode édition si l'on appuie sur la touche echap|

### [templates.js](https://github.com/FordLambert/P8-project-take-over/blob/master/step2%20-%20testing/js/template.js)

|méthode|description|
|-------|-----------|
|show|retourne un ensemble d'éléments HTML sous forme de chaîne de caractère, les balises sont complétées avec le data passé en paramètre (titre, nom de classe...)|
|itemCounter|retourne la chaîne de caractère "x item(s) left" en conjuguant item correctement selon le nombre de todos actifs|
|clearCompletedButton|retourne une chaîne de caractères pour le bouton de suppression de todos terminés. Selon le cas (si nous avons des todos complets), la chaîne est soit vide soit contient le texte "clear completed"|