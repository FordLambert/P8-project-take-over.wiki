# L'importance des performances

Les performances doivent être une préoccupation même dans les premières étapes de développement.  
Même si notre application n'est pour le moment pas publique, faire en sorte d'avoir un fonctionnement fluide sur des appareils peu performants ou avec une connexion minimale nous permettra d'éviter des blocages ou des ralentissements gênants dans l'hypothèse souhaitable où l'application rencontrera du succès.  
Cela évitera de devoir retoucher le code pour l'optimiser afin d'éviter de perdre des utilisateurs déçus.  

Dans ce sens, voici à suivre un audit de performance réalisé sur l'application concurrente pour analyser les choses à ne pas faire lors du développement futur de notre application.

## Analyse des performances d'une application concurrente

En analysant le fonctionnement du site concurrent “todolistme.net”, nous avons pu constater  un certain nombre de problèmes liés aux performances.

Lors de l’utilisation de la liste de Todo, plusieurs problèmes de chargement se sont manifestés, des ralentissements surviennent en ajoutant et en supprimant des Todos de la liste et certains éléments tardent à être chargés, fragilisant l'expérience utilisateur.
Ces problèmes ont plusieurs causes que nous avons analysées ; en tenant compte des conseils ci-dessous, nous pourrons éviter un ralentissement de notre application lors de son utilisation future.

Dans un premier temps, nous pouvons constater qu’un nombre élevé de scripts sont chargés par la page, cela fait autant de requêtes http qui augmentent de fait le temps de chargement. Par ailleurs, les scripts sont présents aussi bien en bas de page que dans le corps de celle-ci. N’étant pas toujours asynchrones, le délai amené par leur chargement retarde d’autant le chargement de la page. C’est notamment le cas de la fenêtre de publicité.  
Dans la mesure du possible, il serait préférable de positionner ces derniers en bas de page,
il serait par ailleurs judicieux de les rassembler sous un seul fichier minifié pour réduire le poids de l’ensemble.

L’utilisation de JQuery, notamment pour les événements, est coûteuse en ressources (CPU fortement sollicité) ce qui entraîne un ralentissement de l’application (baisse des FPS).  
L’impact de cette librairie est trop important au vu du peu d’utilisation qui en est fait ici.  
Afin de pallier aux problèmes précédemment évoqués et au vu du scope fonctionnel de l’application, l’utilisation directe  du langage JavaScript (et non d’une librairie) serait à privilégier et constituerait une piste d’optimisation, comme c’est actuellement le cas dans notre application.  
Pour équilibrer un poids de script final hypothétiquement conséquent, compresser le fichier minifié permettrait également de gagner en temps de chargement.

Les boutons sociaux (pour partager l’application), sont inclus dans la page grâce à des balises iframes. Cette solution entraîne plusieurs problèmes, aussi bien de performance que de sécurité, les réseaux sociaux en question offrent désormais la possibilité d’ajouter ces boutons avec un simple lien cliquable et un script asynchrone bien plus léger.

En regardant les autres ressources, on peut également constater que de nombreuses images d’icônes sont chargées de manière séquentielle. 
Les rassembler sous forme de sprite permettrait d'alléger le poids total et réduirait le nombre de requêtes envoyées par la page. Par ailleurs, une planche de sprite est bien présente mais contient de nombreuses icônes non utilisées sur la page. Bien que légères, cela représente tout de même un poids de chargement inutile pour l’application.


Tout comme le JavaScript, les fichiers css pourraient êtres rassemblés sous une seule feuille de style minifiée.

Pour conclure, utiliser un CDN (content delivery network) permettrait à un utilisateur de récupérer la page et ses données  depuis le serveur le plus proche de lui et apporterait ainsi un nouveau gain important dans la vitesse de chargement de l’application.

 
