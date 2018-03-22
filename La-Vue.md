# L'interaction avec l'utilisateur

La Vue est donc représentée dans l'application avec le fichier "view.js" mais également, d'une certaine manière, par "templates.js".  

Le fichier "templates.js" à en effet un rôle sur ce qui sera visible par l'utilisateur. Même si il n'influe pas directement dessus, il va, à la demande de la Vue ("view.js"), générer le code HTML qui sera ensuite ajouté à la page.  
En partant d'un modèle de base, des balises li (chaque todo étant en fait une puce dans une liste) et des div, "templates.js" va compléter ses informations avec les données reçues par la Vue (titre du todo, est-il complété ou pas...) et va retourner un morceau de DOM sous forme de chaîne de caractères correspondant à la liste actuelle.  
La Vue pourra ensuite ajouter ceci sur la page.

Le rôle de la Vue ("view.js") sera donc, dans un premier temps, de modifier l'apparence de la page.  
Pour ceci elle aura à sa disposition un certain nombre de méthodes, rajouter du HTML sur la page, en supprimer au contraire, modifier la class de certains éléments pour impacter leur affichage (texte barré par exemple) ou bien "décider" de rendre visible/invisible un élément (pas de bouton "clear completed" si aucun todo n'est terminé).  

Par ailleurs, la vue va cibler certains éléments du Dom (le bouton "clear completed" par exemple) en les associant à des objets auxquels elle à accès (this.$clearCompleted dans ce cas). Elle pourra ensuite créer un système de gestion événementiel souple qui s'adapte facilement à différents événements en ciblant l'objet concerné.