utilisation de Unity 2017.2

## 1) Prototyping
Un prototype répond à 1 question : est-ce que un casse-brique-rogue-like c'est fun? Est-ce que Android sait faire tourner ça?

Le code et les assets du prototype ne doivent pas être gardés, parce que en général ils sont tout pourri.
Toute idée doit être prototypée pour vérifier qu'elle est bonne.

## 2) Implémenter des tests
Une fois qu'on code sérieusement, on commence a implémenter des tests: les tests unitaire et les tests système.
### Unit test (test unitaire)
Va tester 1 comportement de 1 méthode.

En python il existe la méthode `assert`, dans la libraire `pytest`.
```
import pytest

def factoriel(n):
    r=1
    for n in range (1, n+1):
        r *= f
    return r

def test_factoriel():
    assert factoriel(4) == 24
```

### System test

