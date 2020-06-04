# Test unitaire

Propriétés de l'objet de test unitaire (toutes obligatoires) :

| Nom | Type | Description | Par défaut |
| --- | --- | --- | --- |
| given | texte | Doit décrire l'unité testée (une méthode, un composant, quoi que ce soit...). | null |
| should | texte | Doit décrire ce que le test doit faire. | null |
| expected | n'importe lequel | La valeur attendue. | null |
| actual | n'importe lequel | La valeur réelle qui sera comparée à la valeur attendue pour savoir si le test est réussi ou échoué. | null |

formule du test unitaire :

| Nom de formule | Paramètre(s) | Description |
| --- | --- | --- |
| assert | aucun | Cette formule permettra d'exécuter le test. Après l'exécution du test, toutes les propriétés de l'objet de test unitaire sont supprimées afin d'être prêt pour le test suivant. |