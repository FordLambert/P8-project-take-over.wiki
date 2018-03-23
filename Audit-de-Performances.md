# L'importance des performances

Les performances doivent être une préoccupation même dans les premières étapes de développement.  
Même si notre application n'est pour le moment pas publique, faire en sorte d'avoir un fonctionnement fluide sur des appareils peu performants ou avec une connexion minimale nous permettra d'éviter des blocages ou des ralentissements gênants dans l'hypothèse souhaitable ou l'application rencontrera du succès.  
Cela évitera de devoir retoucher le code pour l'optimiser afin d'éviter de perdre des utilisateurs déçus.  

Dans ce sens, voici à suivre un audit de performance réalisé sur l'application concurrente pour analyser les choses à ne pas faire lors du développement futur de notre application.

## Analyse des performances d'une application concurrente

En analysant le fonctionnement du site concurrent “todolistme.net”, nous avons pu constater  un certain nombre de problèmes liés au performances.  

Lors de l’utilisation de la liste de Todo, plusieurs problèmes de chargement se sont manifestés, des ralentissements surviennent en ajoutant et en supprimant des Todos de la liste, certains éléments tardent à être chargés fragilisant l'esthétique de la page et retardant l’utilisation de ses fonctionnalités.
Ces problèmes ont plusieurs causes que nous avons analysés, en tenant compte des conseils ci-dessous, nous pourrons éviter un ralentissement de notre application lors de son utilisation future.  

Dans un premier temps, nous pouvons constater qu’un nombre élevé de scripts sont chargés par la page (28), cela fait autant de requêtes http qui augmentent de fait le temps de chargement. Par ailleurs, les scripts sont présents aussi bien en bas de page que dans le corps de celle-ci. N’étant pas toujours asynchrones, le délai amené par leur chargement retarde d’autant le chargement de la page, c’est notamment le cas de la fenêtre de publicité.
Quel que soit le nombre de scripts nécessaires, il serait judicieux de les rassembler sous un seul fichier minifié pour réduire le poid de l’ensemble.  

L’utilisation de JQuery, notamment pour les événements, entraîne une certaine “lourdeur” et un ralentissement de l’application, étant donné le peu d’utilisation fait de cet outil, on peut en conclure que son apport  ne permet pas de contrebalancer le manque de fluidité qu’il entraîne. Pour rester dans le cadre d’une application légère et fluide, rester sur du Javascript “pur” est conseillé, comme c’est actuellement le cas dans notre application.
Pour équilibrer un poid de script final hypothétiquement conséquent, compresser le fichier minifié permet de gagner en temps de chargement.  

Les boutons sociaux (pour partager l’application), sont inclus dans la page grâce à des balises iframes. Cette solution entraîne plusieurs problèmes, aussi bien de performance que de sécurité, les réseaux sociaux en question offrent désormais la possibilité d’ajouter ces boutons avec un simple lien cliquable et un script asynchrone bien plus léger.  

En regardant les autres ressources, on peut également constater que de nombreuses images d’icônes sont chargées de manière indépendantes, les rassembler sous forme de sprites permettrait d'alléger le poid total. Par ailleurs, une planche de sprites est bien présente mais contient de nombreuses icônes non utilisés sur la page, bien que léger, cela représente un poid de chargement inutile pour l’application.  


Tout comme le javascript, les fichiers css pourraient êtres rassemblés sous une seule feuille de style minifiée.  

Autoriser la mise en cache par le navigateur permettrait par ailleurs à un utilisateur d’éviter le rechargement d’une grande quantitée de ressources lors de ses futures visites.  
