Depuis la version 18 R3 de 4D, il est possible d'utiliser des classes dans 4D

La classe `AJ_UnitTest` est exposée et peut être utilisée en remplacement de la méthode `New AJ_Tools_UT_describe`.

Voici un exemple :
```
  // __UNIT_TEST

$test:=AJ_UnitTest .new("Sum()";Current method name;"Math")

$test.given:="no parameters"
$test.should:="return 0"
$test.expected:=0
$test.actual:=zz_sum
$test.assert()

$test.given:="1 parameter (here 5)"
$test.should:="return 10 (addition itself)"
$test.expected:=10
$test.actual:=zz_sum (5)
$test.assert()

$test.given:="3 and 3"
$test.should:="return 6"
$test.expected:=6
$test.actual:=zz_sum (3;3)
$test.assert()
```
_(Disponible depuis la version 2.0.0 du composant)_