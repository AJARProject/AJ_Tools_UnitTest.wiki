# New AJ_Tools_UT_describe

### Paramètres

* **description** : (texte) description du test.
* **méthode** : (texte) la méthode qui exécute le test (doit être " Current) method name ").
* **catégorie** : (texte) (optionnel) catégorie du test. Ceci est utilisé pour répartir plusieurs tests dans différentes catégories.

### Valeur de retour

retourne un objet de test unitaire avec la fonction membre "assert". Cet objet aura besoin de 4 paramètres ( given, should, expected, actual) avant de pouvoir appeler "assert".

### Description
 
Création d'un nouveau test. Un test peut alors faire des assertions multiples. Un seul test doit être créé par méthode.

# AJ_Tools_UT_runAll

### paramètres

* **méthodes** (collection) (optionnel) : collections de méthodes à tester.

### Valeur de retour

(objet) résultats de l'analyse.

### Description
 
Cette méthode permet d'effectuer tous les tests (ou seulement les méthodes données) et de renvoyer les résultats dans un objet. Elle enregistrera également les résultats dans un fichier situé à l'adresse : "<database_path>/Logs/UnitTestsResults.json".

# AJ_Tools_UT_LaunchMainWindow

### Paramètres

* **aucun**

### Valeur de retour

aucune

### Description
 
Cette méthode lancera une fenêtre qui énumérera toutes les catégories et descriptions (sur la base du fichier journal existant). Vous pourrez lancer tous les tests ou bien seulement pour une catégorie/description spécifique.

# AJ_Tools_UT_getInfo

### Paramètres

* **aucun**

### Valeur de retour

(texte) Numéro de version

### Description
 
Cette méthode renvoie le numéro de version du composant lorsqu'il a été compilé.

# AJ_Tools_UT_OnErrCall

Cette méthode n'est pas faite pour être utilisée, elle vous donne du code dans la section commentaire de la méthode. Le code vous montre comment un gestionnaire d'erreurs doit être écrit pour pouvoir tester pleinement la gestion des erreurs de vos tests unitaires.