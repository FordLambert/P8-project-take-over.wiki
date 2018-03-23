# La passerelle entre utilisateur et données

Les actions du Contrôleur se situent entre le Modèle et le Vue, son rôle va en effet être d’interpréter les événements arrivants sur la page (l'utilisateur à appuyé sur la touche entrée pour ajouter un nouveau todo) pour pouvoir transmettre des instructions au Modèle ("ajoute ce todo à la liste").  

Le Contrôleur va ainsi avoir plusieurs méthodes lui permettant de créer ou de modifier un todo selon le texte rentré par l'utilisateur (récupéré par les événements de la Vue) et indiquer au Modèle de mettre à jour le stockage en conséquence.

