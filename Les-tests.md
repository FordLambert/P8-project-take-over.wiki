# Tests unitaires et fonctionnels  

Quelle que soit l'étape de développement, pour s'assurer que les fonctionnalités ou corrections apportées au code ne viennent pas en "briser" d'autres, avoir des tests unitaires et fonctionnels en place est très important.  

Ici, un [ensemble de tests](https://github.com/FordLambert/P8-project-take-over/blob/master/step2%20-%20testing/test/ControllerSpec.js) à été mis en place grâce à l'outil "Jasmine", ces tests vont vérifier un ensemble de situations lors du fonctionnement de l'application:  
- "Est ce que mon todo est bien supprimé du stockage lorsque je clique sur le bouton de suppression ?"
- "Est-ce que la Vue se met bien à jour après l'ajout d'un nouveau todo ?"
- etc.

Passé le temps de mise en place de ces tests, cela représente un gain important pour le développement car toute erreur de fonctionnement sera ainsi "pointée du doigt" par l'outil ["Jasmine"](https://jasmine.github.io/setup/nodejs.html).  

Plus l'implémentation des tests se fait tôt, plus leur apport est bénéfique car nous pouvons alors écrire le code pour réaliser les attentes fonctionnelles.

## Exemple de test

Notre test est le suivant: Lorsque la Vue est placée sur "active", les todos actifs doivent s'afficher.  
Dans Jasmine, ce test se traduit par ce morceau de code.  
Comme vous pouvez le constater, outre les commentaires, Jasmine nous permet d'écrire notre test d'une manière très claire.

``` javascript

describe('routing', function () {  
    it('should show active entries', function () {

	//--Create a fake todo to be the model and set it to be active  
        var todo = {title: 'my todo', active: true};  
	setUpModel([todo]);  
			
	//--If we tell the controller to set the view with the 'active' option  
	subject.setView('#/active');
            
        //-- We expect the model to call "read" with "completed: false" parameter to go fetch uncompleted todos in db  
	expect(model.read).  
	    toHaveBeenCalledWith({  
	        completed: false  
	    }, jasmine.any(Function)); //--we expect a function as second parameters (callback)  
            
        //--We expect the view to call "render" with the "showEntries" paramaters for displaying todos  
	expect(view.render).toHaveBeenCalledWith('showEntries', [todo]);  
    });  
}); 

```