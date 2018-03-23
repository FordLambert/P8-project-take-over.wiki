# La passerelle entre utilisateur et données

Les actions du Contrôleur se situent entre le Modèle et le Vue, son rôle va en effet être d’interpréter les événements arrivants sur la page (l'utilisateur à appuyé sur la touche entrée pour ajouter un nouveau todo) pour pouvoir transmettre des instructions au Modèle ("ajoute ce todo à la liste").  

Le Contrôleur va ainsi avoir plusieurs méthodes lui permettant de créer ou de modifier un todo selon le texte rentré par l'utilisateur (récupéré par les événements de la Vue) et indiquer au Modèle de mettre à jour le stockage en conséquence.  
Il va également pouvoir mettre à jour le nombre de todos ou bien modifier quels todos doivent être afficher par la vue selon le mode d'affichage actuel (tous, actifs uniquement, validés uniquement).

De fait, le fichier "controler.js" est le cœur de notre application. C'est ici que les instructions seront données avant d'être exécutée par la Vue et le Modèle.

