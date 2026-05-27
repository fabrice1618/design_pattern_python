## F. Patterns “Pythonic” avancés & Bonnes pratiques

### 1. Utilisation des décorateurs, générateurs, context managers, etc.

Python offre des fonctionnalités avancées qui permettent d'écrire du code plus expressif, concis et maintenable. Parmi ces fonctionnalités, les décorateurs, les générateurs et les gestionnaires de contexte sont particulièrement puissants.

#### Décorateurs

Les décorateurs sont des fonctions qui modifient le comportement d'autres fonctions ou classes. Ils sont souvent utilisés pour la journalisation, la validation ou la gestion des autorisations.

**Exemple** :


```python
def decorateur(fonction):
    def wrapper(*args, **kwargs):
        print(f"Appel de {fonction.__name__}")
        return fonction(*args, **kwargs)
    return wrapper

@decorateur
def dire_bonjour():
    print("Bonjour!")

dire_bonjour()
# Sortie :
# Appel de dire_bonjour
# Bonjour!
```


#### Générateurs

Les générateurs permettent de créer des itérateurs de manière simple et efficace, en utilisant le mot-clé `yield`. Ils sont utiles pour traiter de grandes quantités de données sans charger tout en mémoire.

**Exemple** :


```python
def generateur():
    for i in range(5):
        yield i

for nombre in generateur():
    print(nombre)
# Sortie :
# 0
# 1
# 2
# 3
# 4
```


#### Gestionnaires de contexte

Les gestionnaires de contexte, implémentés avec le mot-clé `with`, assurent que certaines ressources sont correctement acquises et libérées, même en cas d'erreur.

**Exemple** :


```python
with open('fichier.txt', 'r') as fichier:
    contenu = fichier.read()
    print(contenu)
# Le fichier est automatiquement fermé après le bloc `with`
```


### 2. Compatibilité avec les nouveaux outils Python (dataclasses, typing, etc.)

Les versions récentes de Python ont introduit des outils tels que les `dataclasses` et le module `typing` pour améliorer la lisibilité, la maintenabilité et la robustesse du code.

#### Dataclasses

Introduites dans Python 3.7, les `dataclasses` simplifient la création de classes destinées principalement à stocker des données, en générant automatiquement des méthodes spéciales comme `__init__`, `__repr__` et `__eq__`.

**Exemple** :


```python
from dataclasses import dataclass

@dataclass
class Point:
    x: float
    y: float

p = Point(1.0, 2.0)
print(p)  # Sortie : Point(x=1.0, y=2.0)
```


Les `dataclasses` offrent également des options pour créer des classes immuables en utilisant le paramètre `frozen=True`, empêchant ainsi toute modification des instances après leur création.

**Exemple** :


```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Configuration:
    api_key: str
    timeout: int = 30

config = Configuration(api_key="abc123")
# config.api_key = "def456"  # Provoque une erreur car l'instance est immuable
```


Il est important de noter que les `dataclasses` nécessitent l'utilisation d'annotations de type pour définir les champs. Bien que ces annotations ne soient pas utilisées pour la validation au moment de l'exécution, elles améliorent la lisibilité du code et facilitent l'utilisation d'outils de vérification statique.

#### Typing

Le module `typing` introduit des annotations de type pour améliorer la lisibilité et la maintenabilité du code, ainsi que pour faciliter la détection d'erreurs potentielles par des outils de vérification statique.

**Exemple** :


```python
from typing import List, Optional

def somme(liste: List[int]) -> int:
    return sum(liste)

resultat = somme([1, 2, 3])
print(resultat)  # Sortie : 6
```


L'utilisation de `Optional` indique qu'une variable peut être de type `None`, ce qui est utile pour les valeurs facultatives.

**Exemple** :


```python
from typing import Optional

def saluer(nom: Optional[str] = None) -> str:
    if nom:
        return f"Bonjour, {nom}!"
    return "Bonjour!"

print(saluer("Alice"))  # Sortie : Bonjour, Alice!
print(saluer())         # Sortie : Bonjour!
```


En combinant les `dataclasses` et le module `typing`, il est possible de créer des classes de données robustes et bien typées, facilitant ainsi le développement et la maintenance du code.

**Exemple** :


```python
from dataclasses import dataclass
from typing import List

@dataclass
class Personne:
    nom: str
    age: int
    amis: List[str]

p = Personne(nom="Jean", age=30, amis=["Alice", "Bob"])
print(p)  # Sortie : Personne(nom='Jean', age=30, amis=['Alice', 'Bob'])
```

