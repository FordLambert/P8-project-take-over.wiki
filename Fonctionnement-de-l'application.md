# Modèle, Vue, Contrôleur

Dans les prochaines pages, j'appellerai par "todo(s)" les différentes taches à réaliser que nous pouvons rentrer dans l'application (ex: "écrire une documentation"), qu'elles soient terminées ou non.

Cette application fonctionne avec un ensemble de fichier en JavaScript "pur" (comprenez sans framework ou librairie) organisés selon le modèle MVC (Modèle, Vue, Controlleur).

Le modèle MVC consiste en la division de ses fichiers (ici JavaScript) selon le "travail" qu'ils auront à faire.  
Le Modèle s'occupe du stockage des données, la Vue s'occupe de ce qui à un impact visuel pour l'utilisateur et le Controlleur fait le lien entre les deux et organise leurs actions pour faire fonctionner l'application.  
Ce principe de division des tâches permet, de manière assez simple, d'obtenir un code organisé, lisible et donc plus facilement maintenable.


![mvc-schema](https://i.imgur.com/LqcqbUR.png)


Nous avons donc un Modèle ["model.js"](https://github.com/FordLambert/P8-project-take-over/blob/master/step2%20-%20testing/js/model.js) qui nous permettra de définir les méthodes de création et de mise à jour de nos todos en mémoire (dans ["store.js"](https://github.com/FordLambert/P8-project-take-over/blob/master/step2%20-%20testing/js/store.js)), une Vue ["view.js"](https://github.com/FordLambert/P8-project-take-over/blob/master/step2%20-%20testing/js/view.js) qui se chargera de surveiller les événements sur la page (clic sur un bouton, appui sur la touche entrée...), de transmettre ces nouvelles données et (via [templates.js](https://github.com/FordLambert/P8-project-take-over/blob/master/step2%20-%20testing/js/template.js)) de modifier le visuel de la page pour l'utilisateur.
Pour finir, le Contrôleur ["controller.js"](https://github.com/FordLambert/P8-project-take-over/blob/master/step2%20-%20testing/js/controller.js) aura pour rôle de faire le lien entre le modèle et la vue et d'organiser leurs actions pour faire fonctionner l'application.

L'ensemble des méthodes de ces fichiers est initialisé par ["app.js"](https://github.com/FordLambert/P8-project-take-over/blob/master/step2%20-%20testing/js/app.js) qui, à sa création, génère une instance de chaque.
On peut également constater que le code respectif de ces fichier est englobé dans une fonction anonyme appelée immédiatement. Le grand avantage de ceci étant de s'assurer que les méthodes concernées ne seront pas globales et ne pourront pas être appelées de "n'importe ou" sur la page.

Par ailleurs, dans le fichier ["helpers.js"](https://github.com/FordLambert/P8-project-take-over/blob/master/step2%20-%20testing/js/helpers.js), une liste de méthodes globales sont définies de manière à alléger le code des autres fichiers de méthodes récurrentes, par exemple, la méthode "$parent", peut être utilisée (dans la Vue) pour retourner le composant parent d'un élément en un mot au lieu de 9 lignes.

Dans les pages suivantes, nous verrons plus en détails les fichiers de Modèle, Vue et Contrôlleur.

