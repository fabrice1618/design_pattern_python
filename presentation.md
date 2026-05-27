---
marp: true
theme: default
class: invert
paginate: true
---

# Les Design Patterns en Python

## Une introduction aux 23 patrons de conception du Gang of Four

---

## Agenda

1. **Introduction** – Définition et importance
2. **Classification** – Les trois catégories
3. **Tableau récapitulatif** – Vue d'ensemble
4. **Patterns détaillés** – Explications théoriques
5. **Focus pratique** – Implémentations Python
6. **Pythonic patterns** – Idiomes avancés
7. **Exercices** – Mise en pratique

---

## Qu'est-ce qu'un Design Pattern ?

> "A design pattern systematically names, motivates, and explains a general design that addresses a recurring design problem in object-oriented systems."

**Gang of Four** (1994)
- Erich Gamma
- Richard Helm
- Ralph Johnson
- John Vlissides

---

## Pourquoi les Design Patterns ?

✅ **Résolution de problèmes récurrents**
- Solutions éprouvées et testées

✅ **Amélioration de la qualité**
- Réutilisabilité
- Maintenabilité
- Robustesse

✅ **Communication normalisée**
- Vocabulaire commun entre développeurs
- Architecture prévisible

---

## Concepts clés

### Couplage faible, haute cohésion
Minimiser les dépendances, maximiser la spécialisation

### Principes SOLID
- **S**ingle Responsibility
- **O**pen/Closed
- **L**iskov Substitution
- **I**nterface Segregation
- **D**ependency Inversion

### Patterns vs Antipatterns
Bonnes solutions vs solutions apparentes

---

## Standards Python

### PEP 8
Style et conventions de codage

### Type Hints (PEP 484)
```python
def create_document(title: str, author: str) -> Document:
    pass
```

### Docstrings
Documentation intégrée au code

### Duck Typing
"If it walks like a duck and quacks like a duck..."

---

# Classification des Design Patterns

---

## 🏗️ Patterns de Création (5)

Contrôler la création d'objets

- **Singleton** – Instance unique
- **Factory Method** – Création flexible
- **Abstract Factory** – Familles cohérentes
- **Builder** – Construction complexe
- **Prototype** – Clonage efficace

---

## 🔗 Patterns Structurels (7)

Organiser les relations entre objets

- **Adapter** – Compatibilité d'interfaces
- **Bridge** – Séparer abstraction/implémentation
- **Composite** – Structures arborescentes
- **Decorator** – Ajouter des responsabilités
- **Facade** – Interface simplifiée
- **Flyweight** – Partage d'objets légers
- **Proxy** – Contrôle d'accès

---

## 🎭 Patterns de Comportement (11)

Définir les interactions et responsabilités

- **Chain of Responsibility** – Chaîne de responsables
- **Command** – Encapsuler les requêtes
- **Interpreter** – Langage spécialisé
- **Iterator** – Accès séquentiel
- **Mediator** – Orchestration
- **Memento** – Sauvegarder l'état
- **Observer** – Notifications
- **State** – Comportement selon l'état
- **Strategy** – Familles d'algorithmes
- **Template Method** – Algorithme générique
- **Visitor** – Opérations sur structures

---

# Tableau Récapitulatif

---

## Patterns de Création – Part 1

| Pattern | Problème | Solution |
|---------|----------|----------|
| **Singleton** | Une seule instance | Instance unique, contrôlée |
| **Factory Method** | Création flexible | Sous-classes décident du type |
| **Abstract Factory** | Familles de produits | Interface pour créer des familles |

---

## Patterns de Création – Part 2

| Pattern | Problème | Solution |
|---------|----------|----------|
| **Builder** | Construction complexe | Étapes de construction séparées |
| **Prototype** | Clonage d'objets | Copie profonde d'un prototype |

---

## Patterns Structurels – Part 1

| Pattern | Problème | Solution |
|---------|----------|----------|
| **Adapter** | Interfaces incompatibles | Adapter entre deux interfaces |
| **Bridge** | Abstraction/Implémentation | Séparer les deux dimensions |
| **Composite** | Structures arborescentes | Traiter feuilles et branches uniformément |
| **Decorator** | Ajouter des responsabilités | Wrapper qui ajoute des fonctionnalités |

---

## Patterns Structurels – Part 2

| Pattern | Problème | Solution |
|---------|----------|----------|
| **Facade** | Interface complexe | Interface unifiée simple |
| **Flyweight** | Trop d'objets légers | Partager les données communes |
| **Proxy** | Accès contrôlé | Remplaçant qui contrôle l'accès |

---

## Patterns de Comportement – Part 1

| Pattern | Problème | Solution |
|---------|----------|----------|
| **Chain of Resp.** | Processeurs multiples | Chaîne de responsables |
| **Command** | Encapsuler des requêtes | Objet requête avec undo/redo |
| **Interpreter** | Langage spécialisé | Arbre syntaxique |
| **Iterator** | Accès séquentiel | Parcourir sans exposer structure |
| **Mediator** | Interactions complexes | Médiateur qui orchestre |

---

## Patterns de Comportement – Part 2

| Pattern | Problème | Solution |
|---------|----------|----------|
| **Memento** | Sauvegarder l'état | Snapshot sans briser l'encapsulation |
| **Observer** | Notifications | Abonnement aux changements |
| **State** | Comportement selon l'état | Objet État change le comportement |
| **Strategy** | Familles d'algorithmes | Encapsuler les algorithmes |
| **Template Method** | Algorithme générique | Sous-classes définissent les étapes |
| **Visitor** | Opérations sur structures | Visiteur parcourt la structure |

---

# Patterns de Création

---

## Singleton – Une instance unique

```python
class ConfigSingleton:
    _instance = None
    
    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance

# Utilisation
config1 = ConfigSingleton()
config2 = ConfigSingleton()
assert config1 is config2  # ✓ Même instance
```

**✅ Avantages:** Instance unique, accessible globalement
**❌ Inconvénients:** Difficile à tester, dépendance globale

---

## Factory Method – Création flexible

```python
from abc import ABC, abstractmethod

class Document(ABC):
    @abstractmethod
    def open(self): pass

class PDFDocument(Document):
    def open(self): return "Ouverture PDF"

class DocumentCreator(ABC):
    @abstractmethod
    def create_document(self) -> Document: pass

class PDFCreator(DocumentCreator):
    def create_document(self) -> Document:
        return PDFDocument()
```

**Avantages:** Extensibilité, pas de dépendance aux classes concrètes
**Inconvénients:** Hiérarchie de classes supplémentaire

---

## Abstract Factory – Familles cohérentes

```python
class UIFactory(ABC):
    @abstractmethod
    def create_button(self): pass

class WindowsFactory(UIFactory):
    def create_button(self): return WindowsButton()

class MacFactory(UIFactory):
    def create_button(self): return MacButton()
```

**✅ Avantages:** Cohérence entre familles, thèmes complets
**❌ Inconvénients:** Complexité accrue

---

## Builder – Construction étape par étape

```python
class BookBuilder:
    def set_title(self, title):
        self.title = title
        return self
    def set_author(self, author):
        self.author = author
        return self
    def build(self):
        return Book(self.title, self.author)

# Utilisation (fluent interface)
book = (BookBuilder()
    .set_title("Design Patterns")
    .set_author("GoF")
    .build())
```

---

## Prototype – Clonage efficace

```python
from copy import deepcopy

class Document:
    def __init__(self, title, content):
        self.title = title
        self.content = content
    
    def clone(self):
        return deepcopy(self)

# Utilisation
doc1 = Document("Original", "Contenu")
doc2 = doc1.clone()
doc2.title = "Copie"
# doc1.title reste "Original"
```

---

# Patterns Structurels

---

## Decorator – Ajouter des responsabilités

```python
class MilkDecorator:
    def __init__(self, coffee):
        self.coffee = coffee
    def cost(self):
        return self.coffee.cost() + 0.5

# Utilisation
coffee = SimpleCoffee()
coffee = MilkDecorator(coffee)  # +0.5€
coffee = MilkDecorator(coffee)  # +0.5€
```

**✅ Avantages:** Flexibilité, composition
**❌ Inconvénients:** Cascades de décorateurs

---

## Adapter – Compatibilité d'interfaces

```python
class LegacyPaymentSystem:
    def pay_old_format(self, amount): pass

class PaymentInterface:
    def process_payment(self, amount): pass

class PaymentAdapter(PaymentInterface):
    def __init__(self, legacy_system):
        self.legacy = legacy_system
    
    def process_payment(self, amount):
        self.legacy.pay_old_format(amount)
```

**Avantages:** Intégration de systèmes hérités
**Inconvénients:** Couche supplémentaire

---

## Facade – Interface simplifiée

```python
class LibrarySystem:
    def __init__(self):
        self.catalog = CatalogService()
        self.loan = LoanService()
        self.user = UserService()

class LibraryFacade:
    def __init__(self):
        self.system = LibrarySystem()
    
    def borrow_book(self, user_id, book_id):
        user = self.system.user.get_user(user_id)
        book = self.system.catalog.find_book(book_id)
        return self.system.loan.create_loan(user, book)
```

---

## Proxy – Contrôle d'accès

```python
class DatabaseInterface:
    def query(self, sql): pass

class RealDatabase(DatabaseInterface):
    def query(self, sql):
        return "Résultat de la requête"

class DatabaseProxy(DatabaseInterface):
    def __init__(self):
        self.real_db = RealDatabase()
        self.access_count = 0
    
    def query(self, sql):
        self.access_count += 1
        if self.access_count > 100:
            raise Exception("Limite d'accès dépassée")
        return self.real_db.query(sql)
```

---

# Patterns de Comportement

---

## Observer – Notifications et abonnements

```python
class Subject:
    def __init__(self):
        self._observers = []
    
    def attach(self, observer):
        self._observers.append(observer)
    
    def notify(self, data):
        for obs in self._observers:
            obs.update(data)

class EmailObserver:
    def update(self, data):
        print(f"Email: {data}")
```

**Cas d'usage:** Événements, notifications, MVC

---

## Strategy – Familles d'algorithmes

```python
class CreditCardPayment:
    def pay(self, amount):
        return f"Carte: {amount}€"

class PayPalPayment:
    def pay(self, amount):
        return f"PayPal: {amount}€"

class ShoppingCart:
    def __init__(self, strategy):
        self.strategy = strategy
    
    def checkout(self, amount):
        return self.strategy.pay(amount)
```

---

## Command – Encapsuler les requêtes

```python
class TransferCommand:
    def __init__(self, from_acc, to_acc, amount):
        self.from_acc = from_acc
        self.to_acc = to_acc
        self.amount = amount
    
    def execute(self):
        self.from_acc.withdraw(self.amount)
        self.to_acc.deposit(self.amount)
    
    def undo(self):
        self.from_acc.deposit(self.amount)
        self.to_acc.withdraw(self.amount)
```

---

## State – Comportement selon l'état

```python
class ReadyState:
    def handle(self):
        return "Exécution..."

class RunningState:
    def handle(self):
        return "Pause..."

class Document:
    def __init__(self):
        self.state = ReadyState()
    
    def process(self):
        result = self.state.handle()
        self.state = RunningState()
        return result
```

---

## Template Method – Algorithme générique

```python
class DataProcessor:
    def process(self):
        data = self.load_data()
        data = self.transform_data(data)
        self.save_data(data)
    
    def load_data(self): pass
    def transform_data(self, data): pass
    def save_data(self, data): pass

class CSVProcessor(DataProcessor):
    def load_data(self): return "CSV data"
    def transform_data(self, data): return data.upper()
    def save_data(self, data): print(data)
```

---

# Patterns Pythonic

---

## Décorateurs – Amélioration fonctionnelle

```python
def timer_decorator(func):
    import time
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        elapsed = time.time() - start
        print(f"{func.__name__} a pris {elapsed:.2f}s")
        return result
    return wrapper

@timer_decorator
def slow_function():
    import time
    time.sleep(1)
```

**Pythonic:** Utiliser `functools.wraps`, décorateurs avec arguments

---

## Context Managers – Gestion de ressources

```python
from contextlib import contextmanager

@contextmanager
def database_connection():
    db = Database()
    db.connect()
    try:
        yield db
    finally:
        db.close()

# Utilisation
with database_connection() as db:
    db.query("SELECT * FROM users")
# Fermeture garantie
```

**Avantage:** Nettoyage sécurisé des ressources

---

## Générateurs – Itération efficace

```python
def fibonacci_generator(n):
    a, b = 0, 1
    for _ in range(n):
        yield a
        a, b = b, a + b

# Utilisation
for num in fibonacci_generator(10):
    print(num)

# Lazy evaluation, pas de liste complète en mémoire
```

---

## Protocols – Duck typing sécurisé

```python
from typing import Protocol

class Drawable(Protocol):
    def draw(self) -> str: ...

class Circle:
    def draw(self) -> str:
        return "●"

class Square:
    def draw(self) -> str:
        return "■"

def render(obj: Drawable):
    print(obj.draw())

render(Circle())   # ✓ Fonctionne
render(Square())   # ✓ Fonctionne
```

---

## Dataclasses – Réduire le boilerplate

```python
from dataclasses import dataclass

@dataclass
class Book:
    title: str
    author: str
    pages: int
    
    def summary(self) -> str:
        return f"{self.title} by {self.author}"

book = Book("Design Patterns", "GoF", 395)
# __init__, __repr__, __eq__ générés automatiquement
```

---

# Exercices Pratiques

---

## Contexte: Système de Bibliothèque

Un système complet de gestion de bibliothèque:
- 📚 Catalogue (livres, revues, DVD, ressources numériques)
- 👥 Abonnés et authentification
- 🔄 Prêts et retours
- 📋 Réservations
- 🔔 Notifications
- 💰 Paiement des amendes

---

## Exercices – Singleton & Factory

### Exercice 1: Singleton
**Objectif:** Registre de configuration unique
- Configuration centralisée
- Sérialisation JSON
- Thread-safety

### Exercice 2: Factory Method
**Objectif:** Créer différents types de documents
- Hiérarchie Document (Livre, Revue, DVD, etc.)
- Validation spécifique par type
- Empêcher l'instantiation directe

---

## Exercices – Observer & Decorator

### Exercice 3: Observer
**Objectif:** Notifier les abonnés des événements
- Disponibilité de documents réservés
- Canaux: email, SMS, app

### Exercice 4: Decorator
**Objectif:** Ajouter des frais supplémentaires
- Assurance, livraison, urgence
- Composition de décorateurs

---

## Exercice 5: Strategy

**Objectif:** Stratégies de paiement flexibles

**Implémentations:**
- Carte bancaire
- PayPal
- Virement bancaire
- Espèces

**Critères:**
- Politiques de remise par stratégie
- Ajout facile de nouvelles stratégies

---

# Conclusion

---

## Checklist de Design Pattern

**Avant d'appliquer un pattern:**

✅ Est-ce que le problème est vraiment récurrent ?
✅ Est-ce que le bénéfice dépasse la complexité ajoutée ?
✅ Existe-t-il une solution plus simple en Python ?
✅ Les autres développeurs comprendront-ils ?

**Pythonic principles:**

✅ Simplicité > Élégance
✅ Explicite > Implicite
✅ Pratique > Pureté
✅ Idiomatique > Littéral

---

## Ressources

### Références
- **Gang of Four** – "Design Patterns: Elements of Reusable Object-Oriented Software"
- **PEP 8** – Style Guide for Python Code
- **PEP 484** – Type Hints
- **Real Python** – Design Patterns

### À retenir
- Les 23 patterns GoF couvrent 80% des problèmes courants
- Adapter les patterns au paradigme Python
- Les patterns évoluent (patterns "Pythonic")
- La documentation est votre meilleur allié

---

## Questions ?

### Design Patterns en Python

📚 Pratiquez avec les exercices
🔍 Explorez le code source
💡 Identifiez les patterns dans les projets réels
🚀 Appliquez avec discernement

---

# Merci !

**Les Design Patterns en Python**
Une base solide pour une architecture robuste et maintenable
