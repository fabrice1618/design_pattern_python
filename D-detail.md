**D. Explication détaillée pour chaque Design Pattern**

## 1. Singleton

### Présentation théorique

- **Diagramme UML** :

  
```plaintext
  +------------------+
  |    Singleton     |
  +------------------+
  | - instance       |
  +------------------+
  | + get_instance() |
  +------------------+
  ```


- **Points forts** :
  - Assure une unique instance d'une classe.
  - Contrôle l'accès aux ressources partagées.

- **Points faibles** :
  - Peut introduire un état global caché.
  - Difficulté de testabilité due à la dépendance globale.

### Mise en œuvre en Python


```python
class Singleton:
    _instance = None

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super(Singleton, cls).__new__(cls)
        return cls._instance
```


- **Particularités de l'implémentation Python** :
  - Utilisation de la méthode `__new__` pour contrôler la création de l'instance.

### Cas d'usage, avantages, limitations

- **Exemples concrets dans l’industrie** :
  - Gestionnaire de connexion à une base de données.
  - Gestionnaire de configuration d'application.

- **Avantages** :
  - Contrôle centralisé des ressources.

- **Limitations** :
  - Peut introduire des dépendances cachées.
  - Difficulté à gérer dans un environnement multi-threadé sans précautions supplémentaires.

---

## 2. Factory Method

### Présentation théorique

- **Diagramme UML** :

  
```plaintext
  +--------------------+          +--------------------+
  |    Creator         |          |    Product         |
  +--------------------+          +--------------------+
  | + factory_method() |          |                    |
  +--------------------+          +--------------------+
            |                               ^
            |                               |
            v                               |
  +--------------------+          +--------------------+
  | ConcreteCreator    |          | ConcreteProduct    |
  +--------------------+          +--------------------+
  | + factory_method() |          |                    |
  +--------------------+          +--------------------+
  ```


- **Points forts** :
  - Encapsulation de la création d'objets.
  - Facilite l'ajout de nouveaux types de produits.

- **Points faibles** :
  - Peut introduire une complexité supplémentaire.

### Mise en œuvre en Python


```python
from abc import ABC, abstractmethod

class Product(ABC):
    @abstractmethod
    def operation(self):
        pass

class ConcreteProductA(Product):
    def operation(self):
        return "Result of ConcreteProductA"

class ConcreteProductB(Product):
    def operation(self):
        return "Result of ConcreteProductB"

class Creator(ABC):
    @abstractmethod
    def factory_method(self):
        pass

    def some_operation(self):
        product = self.factory_method()
        return f"Creator: The same creator's code has just worked with {product.operation()}"

class ConcreteCreatorA(Creator):
    def factory_method(self):
        return ConcreteProductA()

class ConcreteCreatorB(Creator):
    def factory_method(self):
        return ConcreteProductB()
```


- **Particularités de l'implémentation Python** :
  - Utilisation des classes abstraites et des méthodes abstraites pour définir des interfaces.

### Cas d'usage, avantages, limitations

- **Exemples concrets dans l’industrie** :
  - Systèmes de gestion de documents générant différents formats (PDF, DOCX, etc.).

- **Avantages** :
  - Encapsulation de la logique de création.
  - Facilite l'extension du code.

- **Limitations** :
  - Peut entraîner une prolifération de classes.

---

## 3. Abstract Factory

### Présentation théorique

- **Diagramme UML** :

  
```plaintext
  +------------------------+          +------------------------+
  |    AbstractFactory     |          |    AbstractProductA    |
  +------------------------+          +------------------------+
  | + create_product_a()   |          |                        |
  | + create_product_b()   |          +------------------------+
  +------------------------+                    ^
            |                                    |
            |                                    |
            v                                    |
  +------------------------+          +------------------------+
  | ConcreteFactory1       |          | ConcreteProductA1      |
  +------------------------+          +------------------------+
  | + create_product_a()   |          |                        |
  | + create_product_b()   |          +------------------------+
  +------------------------+                    ^
            |                                    |
            |                                    |
            v                                    |
  +------------------------+          +------------------------+
  | ConcreteFactory2       |          | ConcreteProductA2      |
  +------------------------+          +------------------------+
  | + create_product_a()   |          |                        |
  | + create_product_b()   |          +------------------------+
  +------------------------+
  ```


- **Points forts** :
  - Assure la compatibilité entre produits.
  - Facilite le remplacement de familles de produits.

- **Points faibles** :
  - Complexité accrue avec l'ajout de nouvelles familles de produits.

### Mise en œuvre en Python


```python
from abc import ABC, abstractmethod

class AbstractProductA(ABC):
    @abstractmethod
    def operation_a(self):
        pass

class AbstractProductB(ABC):
    @abstractmethod
    def operation_b(self):
        pass

class ConcreteProductA1(AbstractProductA):
    def operation_a(self):
        return "Result of ConcreteProductA1"

class ConcreteProductA2(AbstractProductA):
    def operation_a(self):
        return "Result of ConcreteProductA2"

class ConcreteProductB1(AbstractProductB):
    def operation_b(self):
        return "Result of ConcreteProductB1"

class ConcreteProductB2(AbstractProductB):
    def operation_b(self):
        return "Result of ConcreteProductB2"

class AbstractFactory(ABC):
    @abstractmethod
    def create_product_a(self):
        pass

    @abstractmethod
    def create_product_b(self):
        pass

class ConcreteFactory1(AbstractFactory):
    def create_product_a(self):
        return ConcreteProductA1()

    def create_product_b(self):
        return ConcreteProductB1()

class ConcreteFactory2(AbstractFactory):
    def create_product_a(self):
        return ConcreteProductA2()

    def create_product_b(self):
        return ConcreteProductB2()
```


- **Particularités de l'implémentation Python** :
  - Utilisation des classes abstraites pour définir des interfaces de produits et de fabriques.

### Cas d'usage, avantages, limitations

- **Exemples concrets dans l’industrie** :
  - Interfaces graphiques supportant différents thèmes ou styles.

- **Avantages** :
  - Assure la cohérence entre produits.
  - Facilite le changement de familles de produits.

- **Limitations** :
  - Ajout de nouvelles familles de produits complexe.

---

## 4. Builder

### Présentation théorique

- **Diagramme UML** :

  
```plaintext
  +------------------+          +------------------+
  |    Director      |          |    Builder       |
  +------------------+          +------------------+
  | + construct()    |          | + build_part_a() |
  |                  |          | + build_part_b() |
  +------------------+          +------------------+
            |                               ^
            |                               |
            v                               |
  +------------------+          +------------------+
  | ConcreteBuilder  |          |    Product       |
  +------------------+          +------------------+
  | + build_part_a() |          |                  |
  | + build_part_b() |          +------------------+
  | + get_result()   |
  +------------------+
  ```


- **Points forts** :
  - Séparation de la construction et de la représentation.
  - Permet de créer différentes représentations d'un objet.

- **Points faibles** :
  - Complexité accrue avec l'ajout de nombreuses étapes de construction.

### Mise en œuvre en Python


```python
class Product:
    def __init__(self):
        self.parts = []

    def add(self, part):
        self.parts.append(part)

    def list_parts(self):
        return ", ".join(self.parts)

class Builder:
    def build_part_a(self):
        pass

    def build_part_b(self):
        pass

class ConcreteBuilder(Builder):
    def __init__(self):
        self.product = Product()

    def build_part_a(self):
        self.product.add("PartA")

    def build_part_b(self):
        self.product.add("PartB")

    def get_result(self):
        return self.product

class Director:
    def __init__(self, builder):
        self.builder = builder

    def construct(self):
        self.builder.build_part_a()
        self.builder.build_part_b()
```


- **Particularités de l'implémentation Python** :
  - Utilisation de classes pour encapsuler les étapes de construction.

### Cas d'usage, avantages, limitations

- **Exemples concrets dans l’industrie** :
  - Génération de documents complexes avec différentes sections.

- **Avantages** :
  - Séparation claire entre la construction et la représentation.
  - Facilite la création de différentes représentations d'un objet.

- **Limitations** :
  - Peut devenir complexe avec de nombreuses étapes de construction.

---

## 5. Prototype

### Présentation théorique

- **Diagramme UML** :

  
```plaintext
  +------------------+
  |    Prototype     |
  +------------------+
  | + clone()        |
  +------------------+
            ^
            |
            |
  +------------------+
  | ConcretePrototype|
  +------------------+
  | + clone()        |
  +------------------+
  ```


- **Points forts** :
  - Réduit le coût de création d'objets complexes.
  - Permet de créer des objets sans dépendre de leurs classes concrètes.

- **Points faibles** :
  - Peut être difficile à implémenter avec des objets ayant des références circulaires.

### Mise en œuvre en Python


```python
import copy

class Prototype:
    def clone(self):
        return copy.deepcopy(self)

class ConcretePrototype(Prototype):
    def __init__(self, value):
        self.value = value
```


- **Particularités de l'implémentation Python** :
  - Utilisation du module `copy` pour effectuer des copies profondes.

### Cas d'usage, avantages, limitations

- **Exemples concrets dans l’industrie** :
  - Jeux vidéo nécessitant la duplication de personnages ou d'objets.

- **Avantages** :
  - Réduction du coût de création d'objets complexes.
  - Permet de créer des objets sans connaître leurs classes concrètes.

- **Limitations** :
  - Gestion complexe des objets avec des références circulaires.

---

## 6. Adapter

### Présentation théorique

- **Diagramme UML** :

  
```plaintext
  +------------------+          +------------------+
  |    Client        |          |    Target        |
  +------------------+          +------------------+
  | + request()      |          | + request()      |
  +------------------+          +------------------+
            |                               ^
            |                               |
            v                               |
  +------------------+          +------------------+
  | Adapter          |          | Adaptee          |
  +------------------+          +------------------+
  | + request()      |          | + specific_request() |
  +------------------+          +------------------+
  ```


- **Points forts** :
  - Permet l'interopérabilité entre interfaces incompatibles.
  - Facilite la réutilisation de code existant.

- **Points faibles** :
  - Peut introduire une complexité supplémentaire.

### Mise en œuvre en Python


```python
class Target:
    def request(self):
        return "Target: The default target's behavior."

class Adaptee:
    def specific_request(self):
        return ".eetpadA eht fo roivaheb laicepS"

class Adapter(Target):
    def __init__(self, adaptee):
        self.adaptee = adaptee

    def request(self):
        return f"Adapter: (TRANSLATED) {self.adaptee.specific_request()[::-1]}"
```


- **Particularités de l'implémentation Python** :
  - Utilisation de l'héritage pour adapter l'interface.

### Cas d'usage, avantages, limitations

- **Exemples concrets dans l’industrie** :
  - Intégration de bibliothèques tierces avec des interfaces différentes.

- **Avantages** :
  - Facilite l'intégration de composants existants.
  - Permet l'interopérabilité entre systèmes.

- **Limitations** :
  - Peut ajouter une couche de complexité.

---

## 7. Bridge

### Présentation théorique

- **Diagramme UML** :

  
```plaintext
  +------------------+          +------------------+
  |    Abstraction   |          |    Implementor   |
  +------------------+          +------------------+
  | + operation()    |          | + operation_impl()|
  +------------------+          +------------------+
            |                               ^
            |                               |
            v                               |
  +------------------+          +------------------+
  | RefinedAbstraction|         | ConcreteImplementor|
  +------------------+          +------------------+
  | + operation()    |          | + operation_impl()|
  +------------------+          +------------------+
  ```


- **Points forts** :
  - Sépare l'abstraction de son implémentation.
  - Permet aux deux de varier indépendamment.

- **Points faibles** :
  - Peut introduire une complexité supplémentaire.

### Mise en œuvre en Python


```python
from abc import ABC, abstractmethod

class Implementor(ABC):
    @abstractmethod
    def operation_impl(self):
        pass

class ConcreteImplementorA(Implementor):
    def operation_impl(self):
        return "ConcreteImplementorA: Here's the result on the platform A."

class ConcreteImplementorB(Implementor):
    def operation_impl(self):
        return "ConcreteImplementorB: Here's the result on the platform B."

class Abstraction:
    def __init__(self, implementor):
        self.implementor = implementor

    def operation(self):
        return f"Abstraction: Base operation with:\n{self.implementor.operation_impl()}"
```


- **Particularités de l'implémentation Python** :
  - Utilisation de la composition pour déléguer l'implémentation.

### Cas d'usage, avantages, limitations

- **Exemples concrets dans l’industrie** :
  - Systèmes de rendu graphique supportant différentes plateformes.

- **Avantages** :
  - Séparation claire entre abstraction et implémentation.
  - Facilite l'évolution indépendante des deux.

- **Limitations** :
  - Peut ajouter une couche de complexité.

---

## 8. Composite

### Présentation théorique

- **Diagramme UML** :

  
```plaintext
  +------------------+
  |    Component     |
  +------------------+
  | + operation()    |
  +------------------+
            ^
            |
  +------------------+          +------------------+
  | Leaf             |          | Composite        |
  +------------------+          +------------------+
  | + operation()    |          | + operation()    |
  |                  |          | + add()          |
  |                  |          | + remove()       |
  +------------------+          +------------------+
            ^                               ^
            |                               |
            +-------------------------------+
  ```


- **Points forts** :
  - Permet de traiter des objets individuels et des compositions de manière uniforme.
  - Facilite la construction de structures arborescentes.

- **Points faibles** :
  - Peut rendre le système trop général et difficile à restreindre.

### Mise en œuvre en Python


```python
from abc import ABC, abstractmethod

class Component(ABC):
    @abstractmethod
    def operation(self):
        pass

class Leaf(Component):
    def operation(self):
        return "Leaf"

class Composite(Component):
    def __init__(self):
        self.children = []

    def add(self, component):
        self.children.append(component)

    def remove(self, component):
        self.children.remove(component)

    def operation(self):
        results = [child.operation() for child in self.children]
        return f"Composite({'+'.join(results)})"
```


- **Particularités de l'implémentation Python** :
  - Utilisation de listes pour gérer les enfants dans les composites.

### Cas d'usage, avantages, limitations

- **Exemples concrets dans l’industrie** :
  - Systèmes de fichiers où les fichiers et les dossiers sont traités de manière uniforme.

- **Avantages** :
  - Facilite la manipulation de structures hiérarchiques.
  - Permet de traiter les objets individuels et composites de manière uniforme.

- **Limitations** :
  - Peut rendre le système trop général et difficile à restreindre.

---

## 9. Decorator

### Présentation théorique

- **Diagramme UML** :

  
```plaintext
  +------------------+
  |    Component     |
  +------------------+
  | + operation()    |
  +------------------+
            ^
            |
  +------------------+          +------------------+
  | ConcreteComponent|          | Decorator        |
  +------------------+          +------------------+
  | + operation()    |          | + operation()    |
  +------------------+          +------------------+
                                       ^
                                       |
  +------------------+          +------------------+
  | ConcreteDecorator|          | ConcreteDecorator|
  +------------------+          +------------------+
  | + operation()    |          | + operation()    |
  +------------------+          +------------------+
  ```


- **Points forts** :
  - Ajoute des responsabilités aux objets de manière dynamique.
  - Favorise une composition flexible des comportements.

- **Points faibles** :
  - Peut entraîner une complexité accrue avec de nombreux décorateurs imbriqués.

### Mise en œuvre en Python


```python
from abc import ABC, abstractmethod

class Component(ABC):
    @abstractmethod
    def operation(self):
        pass

class ConcreteComponent(Component):
    def operation(self):
        return "ConcreteComponent"

class Decorator(Component):
    def __init__(self, component):
        self.component = component

    def operation(self):
        return self.component.operation()

class ConcreteDecoratorA(Decorator):
    def operation(self):
        return f"ConcreteDecoratorA({self.component.operation()})"

class ConcreteDecoratorB(Decorator):
    def operation(self):
        return f"ConcreteDecoratorB({self.component.operation()})"
```


- **Particularités de l'implémentation Python** :
  - Utilisation de l'héritage pour étendre les fonctionnalités des composants.

### Cas d'usage, avantages, limitations

- **Exemples concrets dans l’industrie** :
  - Systèmes de gestion de fenêtres où des fonctionnalités supplémentaires sont ajoutées dynamiquement.

- **Avantages** :
  - Ajoute des responsabilités aux objets de manière dynamique.
  - Favorise une composition flexible des comportements.

- **Limitations** :
  - Peut entraîner une complexité accrue avec de nombreux décorateurs imbriqués.

---

## 10. Facade

### Présentation théorique

- **Diagramme UML** :

  
```plaintext
  +------------------+
  |    Facade        |
  +------------------+
  | + operation()    |
  +------------------+
            |
            v
  +------------------+          +------------------+
  | Subsystem1       |          | Subsystem2       |
  +------------------+          +------------------+
  | + operation1()   |          | + operation2()   |
  +------------------+          +------------------+
  ```


- **Points forts** :
  - Fournit une interface simplifiée à un ensemble de sous-systèmes.
  - Réduit la complexité pour les clients.

- **Points faibles** :
  - Peut masquer des fonctionnalités importantes des sous-systèmes.

### Mise en œuvre en Python


```python
class Subsystem1:
    def operation1(self):
        return "Subsystem1: Ready!"

class Subsystem2:
    def operation2(self):
        return "Subsystem2: Go!"

class Facade:
    def __init__(self):
        self.subsystem1 = Subsystem1()
        self.subsystem2 = Subsystem2()

    def operation(self):
        results = []
        results.append(self.subsystem1.operation1())
        results.append(self.subsystem2.operation2())
        return "\n".join(results)
```


- **Particularités de l'implémentation Python** :
  - Utilisation de la composition pour agréger les sous-systèmes.

### Cas d'usage, avantages, limitations

- **Exemples concrets dans l’industrie** :
  - Bibliothèques fournissant une API simplifiée pour des opérations complexes.

- **Avantages** :
  - Fournit une interface simplifiée à un ensemble de sous-systèmes.
  - Réduit la complexité pour les clients.

- **Limitations** :
  - Peut masquer des fonctionnalités importantes des sous-systèmes.

---

## 11. Flyweight

### Présentation théorique

- **Diagramme UML** :

  
```plaintext
  +------------------+
  |    Flyweight     |
  +------------------+
  | + operation()    |
  +------------------+
            ^
            |
  +------------------+          +------------------+
  | ConcreteFlyweight|          | UnsharedConcreteFlyweight|
  +------------------+          +------------------+
  | + operation()    |          | + operation()    |
  +------------------+          +------------------+
  ```


- **Points forts** :
  - Réduit l'utilisation de mémoire pour un grand nombre d'objets similaires.
  - Partage des états communs entre plusieurs objets.

- **Points faibles** :
  - Complexité accrue dans la gestion des états partagés et non partagés.

### Mise en œuvre en Python


```python
class Flyweight:
    def __init__(self, shared_state):
        self.shared_state = shared_state

    def operation(self, unique_state):
        return f"Flyweight: Displaying shared ({self.shared_state}) and unique ({unique_state}) state."

class FlyweightFactory:
    _flyweights = {}

    def get_flyweight(self, shared_state):
        if shared_state not in self._flyweights:
            self._flyweights[shared_state] = Flyweight(shared_state)
        return self._flyweights[shared_state]
```


- **Particularités de l'implémentation Python** :
  - Utilisation d'un dictionnaire pour stocker les objets partagés.

### Cas d'usage, avantages, limitations

- **Exemples concrets dans l’industrie** :
  - Systèmes de gestion de texte où chaque caractère est un objet partagé.

- **Avantages** :
  - Réduit l'utilisation de mémoire pour un grand nombre d'objets similaires.
  - Partage des états communs entre plusieurs objets.

- **Limitations** :
  - Complexité accrue dans la gestion des états partagés et non partagés.

---

## 12. Proxy

### Présentation théorique

- **Diagramme UML** :

  
```plaintext
  +------------------+
  |    Subject       |
  +------------------+
  | + request()      |
  +------------------+
            ^
            |
  +------------------+          +------------------+
  | RealSubject      |          | Proxy            |
  +------------------+          +------------------+
  | + request()      |          | + request()      |
  +------------------+          +------------------+
  ```


- **Points forts** :
  - Contrôle l'accès à un objet.
  - Peut ajouter des fonctionnalités supplémentaires comme la mise en cache ou la journalisation.

- **Points faibles** :
  - Peut introduire une latence supplémentaire.

### Mise en œuvre en Python


```python
from abc import ABC, abstractmethod

class Subject(ABC):
    @abstractmethod
    def request(self):
        pass

class RealSubject(Subject):
    def request(self):
        return "RealSubject: Handling request."

class Proxy(Subject):
    def __init__(self, real_subject):
        self.real_subject = real_subject

    def request(self):
        if self.check_access():
            result = self.real_subject.request()
            self.log_access()
            return result
        return "Proxy: Access denied."

    def check_access(self):
        return True

    def log_access(self):
        print("Proxy: Logging access.")
```


- **Particularités de l'implémentation Python** :
  - Utilisation de la composition pour déléguer les requêtes au sujet réel.

### Cas d'usage, avantages, limitations

- **Exemples concrets dans l’industrie** :
  - Contrôle d'accès à des ressources sensibles.
  - Mise en cache de résultats de calculs coûteux.

- **Avantages** :
  - Contrôle l'accès à un objet.
  - Peut ajouter des fonctionnalités supplémentaires comme la mise en cache ou la journalisation.

- **Limitations** :
  - Peut introduire une latence supplémentaire.

---

## 13. Chain of Responsibility

### Présentation théorique

- **Diagramme UML** :

  
```plaintext
  +------------------+
  |    Handler       |
  +------------------+
  | + set_next()     |
  | + handle()       |
  +------------------+
            ^
            |
  +------------------+          +------------------+
  | ConcreteHandlerA |          | ConcreteHandlerB |
  +------------------+          +------------------+
  | + handle()       |          | + handle()       |
  +------------------+          +------------------+
  ```


- **Points forts** :
  - Découple l'expéditeur et le destinataire d'une requête.
  - Permet de traiter des requêtes de manière flexible.

- **Points faibles** :
  - Peut entraîner une latence si la chaîne est longue.

### Mise en œuvre en Python


```python
from abc import ABC, abstractmethod

class Handler(ABC):
    def __init__(self):
        self.next_handler = None

    def set_next(self, handler):
        self.next_handler = handler
        return handler

    @abstractmethod
    def handle(self, request):
        if self.next_handler:
            return self.next_handler.handle(request)
        return None

class ConcreteHandlerA(Handler):
    def handle(self, request):
        if request == "A":
            return f"ConcreteHandlerA: Handled {request}"
        return super().handle(request)

class ConcreteHandlerB(Handler):
    def handle(self, request):
        if request == "B":
            return f"ConcreteHandlerB: Handled {request}"
        return super().handle(request)
```


- **Particularités de l'implémentation Python** :
  - Utilisation de la récursion pour passer la requête au prochain gestionnaire.

### Cas d'usage, avantages, limitations

- **Exemples concrets dans l’industrie** :
  - Systèmes de gestion des autorisations où différentes couches vérifient les permissions.

- **Avantages** :
  - Découple l'expéditeur et le destinataire d'une requête.
  - Permet de traiter des requêtes de manière flexible.

- **Limitations** :
  - Peut entraîner une latence si la chaîne est longue.

---

## 14. Command

### Présentation théorique

- **Diagramme UML** :

  
```plaintext
  +------------------+
  |    Command       |
  +------------------+
  | + execute()      |
  +------------------+
            ^
            |
  +------------------+          +------------------+
  | ConcreteCommand  |          | Receiver         |
  +------------------+          +------------------+
  | + execute()      |          | + action()       |
  +------------------+          +------------------+
            |
            v
  +------------------+
  | Invoker          |
  +------------------+
  | + set_command()  |
  | + execute_command() |
  +------------------+
  ```


- **Points forts** :
  - Encapsule une requête en tant qu'objet.
  - Permet de paramétrer des clients avec différentes requêtes.

- **Points faibles** :
  - Peut entraîner une complexité accrue avec de nombreuses commandes.

### Mise en œuvre en Python


```python
from abc import ABC, abstractmethod

class Command(ABC):
    @abstractmethod
    def execute(self):
        pass

class Receiver:
    def action(self):
        return "Receiver: Executing action."

class ConcreteCommand(Command):
    def __init__(self, receiver):
        self.receiver = receiver

    def execute(self):
        return self.receiver.action()

class Invoker:
    def __init__(self):
        self.command = None

    def set_command(self, command):
        self.command = command

    def execute_command(self):
        if self.command:
            return self.command.execute()
        return "Invoker: No command set."
```


- **Particularités de l'implémentation Python** :
  - Utilisation de classes pour encapsuler les commandes.

### Cas d'usage, avantages, limitations

- **Exemples concrets dans l’industrie** :
  - Systèmes de menus dans les interfaces utilisateur où chaque action est une commande.

- **Avantages** :
  - Encapsule une requête en tant qu'objet.
  - Permet de paramétrer des clients avec différentes requêtes.

- **Limitations** :
  - Peut entraîner une complexité accrue avec de nombreuses commandes.

---


 ## 15. Interpreter

### Présentation théorique

- **Diagramme UML** :

```plaintext
  +------------------+
  | AbstractExpression|
  +------------------+
  | + interpret()    |
  +------------------+
            ^
            |
  +------------------+          +------------------+
  | TerminalExpression|         | NonTerminalExpression|
  +------------------+          +------------------+
  | + interpret()    |          | + interpret()    |
  +------------------+          +------------------+
```

- **Points forts** :
  - Facilite l'ajout de nouvelles règles d'interprétation.
  - Permet de représenter des grammaires complexes de manière modulaire.

- **Points faibles** :
  - Peut entraîner une explosion du nombre de classes pour des grammaires complexes.
  - Moins efficace pour des langages aux syntaxes complexes.

### Mise en œuvre en Python

```python
from abc import ABC, abstractmethod

class Expression(ABC):
    @abstractmethod
    def interpret(self):
        pass

class Number(Expression):
    def __init__(self, number):
        self.number = number

    def interpret(self):
        return self.number

class Add(Expression):
    def __init__(self, left, right):
        self.left = left
        self.right = right

    def interpret(self):
        return self.left.interpret() + self.right.interpret()

class Subtract(Expression):
    def __init__(self, left, right):
        self.left = left
        self.right = right

    def interpret(self):
        return self.left.interpret() - self.right.interpret()

# Exemple d'utilisation
left = Number(10)
right = Number(5)

add_expression = Add(left, right)
print(add_expression.interpret())  # Sortie : 15
```

- **Particularités de l'implémentation Python** :
  - Utilisation de classes pour représenter chaque symbole de la grammaire.
  - Implémentation de la méthode `interpret` pour chaque classe afin de définir le comportement spécifique.

### Cas d'usage, avantages, limitations

- **Exemples concrets dans l’industrie** :
  - Évaluateurs d'expressions mathématiques.
  - Interprètes pour des langages de script simples.
  - Processus de commandes basés sur une grammaire définie.

- **Avantages** :
  - Modularité : chaque règle de grammaire est isolée dans sa propre classe.
  - Facilité d'extension : l'ajout de nouvelles règles de grammaire est direct.
  - Lisibilité du code : la structure reflète étroitement la grammaire du langage interprété.

- **Limitations** :
  - Complexité : pour des grammaires complexes, le nombre de classes peut augmenter considérablement.
  - Performance : l'interprétation du langage peut être lente si le nombre de règles de grammaire est élevé.

---

## 16. Iterator

### Présentation théorique

- **Diagramme UML** :

```plaintext
  +------------------+
  |    Iterator      |
  +------------------+
  | + has_next()     |
  | + next()         |
  +------------------+
            ^
            |
  +------------------+          +------------------+
  | ConcreteIterator |          |    Aggregate     |
  +------------------+          +------------------+
  | + has_next()     |          | + create_iterator() |
  | + next()         |          +------------------+
  +------------------+                    ^
            |                              |
            v                              |
  +------------------+          +------------------+
  | ConcreteAggregate|          |    Client        |
  +------------------+          +------------------+
  | + create_iterator()|        |                  |
  +------------------+          +------------------+
```

- **Points forts** :
  - Fournit un moyen uniforme de parcourir différentes structures de données.
  - Sépare la logique de parcours de la structure de données elle-même.

- **Points faibles** :
  - Peut introduire une complexité supplémentaire pour des structures de données simples.
  - Peut entraîner une surcharge mémoire selon l'implémentation de l'itérateur.

### Mise en œuvre en Python

```python
from collections.abc import Iterable, Iterator
from typing import Any, List

class AlphabeticalOrderIterator(Iterator):
    def __init__(self, collection: List[Any], reverse: bool = False) -> None:
        self._collection = collection
        self._reverse = reverse
        self._position = -1 if reverse else 0

    def __next__(self) -> Any:
        try:
            value = self._collection[self._position]
            self._position += -1 if self._reverse else 1
        except IndexError:
            raise StopIteration()
        return value

class WordsCollection(Iterable):
    def __init__(self, collection: List[Any] = None) -> None:
        self._collection = collection or []

    def __iter__(self) -> AlphabeticalOrderIterator:
        return AlphabeticalOrderIterator(self._collection)

    def get_reverse_iterator(self) -> AlphabeticalOrderIterator:
        return AlphabeticalOrderIterator(self._collection, True)

    def add_item(self, item: Any) -> None:
        self._collection.append(item)

# Exemple d'utilisation
collection = WordsCollection()
collection.add_item("Banane")
collection.add_item("Pomme")
collection.add_item("Cerise")

print("Parcours normal :")
for item in collection:
    print(item)

print("\nParcours inversé :")
for item in collection.get_reverse_iterator():
    print(item)
```

- **Particularités de l'implémentation Python** :
  - Utilisation des interfaces `Iterable` et `Iterator` du module `collections.abc`.
  - Implémentation des méthodes `__iter__` et `__next__` pour définir le comportement de l'itérateur.

### Cas d'usage, avantages, limitations

- **Exemples concrets dans l’industrie** :
  - Parcours de collections complexes sans exposer leur structure interne.
  - Implémentation de différentes méthodes de parcours pour une même collection.

- **Avantages** :
  - Encapsulation : cache la complexité de la structure interne de la collection.
  - Parcours personnalisés : permet d'implémenter plusieurs façons de parcourir la collection.
  - Découplage : sépare la logique de parcours de la collection, favorisant le principe de responsabilité unique.

- **Limitations** :
  - Performance : peut entraîner une surcharge mémoire selon l'implémentation de l'itérateur.
  - Complexité : ajoute une couche supplémentaire qui peut compliquer des structures de code simples.

---

## 17. Mediator

### Présentation théorique

- **Diagramme UML** :

```plaintext
  +------------------+
  |    Mediator      |
  +------------------+
  | + notify()       |
  +------------------+
            ^
            |
  +------------------+          +------------------+
  | ConcreteMediator |          |    Component     |
  +------------------+          +------------------+
  | + notify()       |          | + send()         |
  | + register()     |          | + receive()      |
  +------------------+          +------------------+
            |                              ^
            |                              |
            v                              |
  +------------------+          +------------------+
  | ConcreteComponent|          | ConcreteComponent|
  +------------------+          +------------------+
  | + send()         |          | + send()         |
  | + receive()      |          | + receive()      |
  +------------------+          +------------------+
```

- **Points forts** :
  - Réduit les dépendances directes entre les composants.
  - Facilite la maintenance et l'évolution du système.

- **Points faibles** :
  - Le médiateur peut devenir un point de congestion s'il gère trop de responsabilités.
  - Peut introduire une complexité supplémentaire dans la gestion des interactions.

### Mise en œuvre en Python

```python
from abc import ABC, abstractmethod

class Mediator(ABC):
    @abstractmethod
    def notify(self, sender: object, event: str) -> None:
        pass

class ConcreteMediator(Mediator):
    def __init__(self, component1, component2):
        self._component1 = component1
        self._component1.mediator = self
        self._component2 = component2
        self._component2.mediator = self

    def notify(self, sender: object, event: str) -> None:
        if event == "A":
            print("Mediator réagit à l'événement A et déclenche l'opération B.")
            self._component2.do_b()
        elif event == "B":
            print("Mediator réagit à l'événement B et déclenche l'opération A.")
            self._component1.do_a()

class BaseComponent:
    def __init__(self, mediator: Mediator = None) -> None:
        self._mediator = mediator

    @property
    def mediator(self) -> Mediator:
        return self._mediator

    @mediator.setter
    def mediator(self, mediator: Mediator) -> None:
        self._mediator = mediator

class Component1(BaseComponent):
    def do_a(self) -> None:
        print("Composant 1 fait A.")
        self.mediator.notify(self, "A")

class Component2(BaseComponent):
    def do_b(self) -> None:
        print("Composant 2 fait B.")
        self.mediator.notify(self, "B")

# Exemple d'utilisation
component1 = Component1()
component2 = Component2()
mediator = ConcreteMediator(component1, component2)

print("Client déclenche l'opération A.")
component1.do_a()

print("\nClient déclenche l'opération B.")
component2.do_b()
```

- **Particularités de l'implémentation Python** :
  - Utilisation de classes pour représenter le médiateur et les composants.
  - Les composants communiquent via le médiateur en appelant sa méthode `notify`.

### Cas d'usage, avantages, limitations

- **Exemples concrets dans l’industrie** :
  - Systèmes de gestion d'interfaces utilisateur où différents composants doivent interagir sans dépendances directes.
  - Systèmes de messagerie où les messages sont routés via un médiateur central.

- **Avantages** :
  - Réduction des dépendances directes entre les composants, facilitant la maintenance.
  - Centralisation de la logique de communication, simplifiant la gestion des interactions.

- **Limitations** :
  - Le médiateur peut devenir un point de congestion s'il gère trop de responsabilités.
  - Peut introduire une complexité supplémentaire dans la gestion des interactions.

---

## 18. Memento

### Présentation théorique

- **Diagramme UML** :

```plaintext
  +------------------+
  |    Originator    |
  +------------------+
  | - state          |
  +------------------+
  | + create_memento()|
  | + restore()      |
  +------------------+
            |
            v
  +------------------+
  |    Memento       |
  +------------------+
  | - state          |
  +------------------+
            ^
            |
  +------------------+
  |    Caretaker     |
  +------------------+
  | + save()         |
  | + undo()         |
  +------------------+
```

- **Points forts** :
  - Permet de capturer et de restaurer l'état interne d'un objet sans violer son encapsulation.
  - Facilite l'implémentation de fonctionnalités d'annulation (undo).

- **Points faibles** :
  - Peut consommer beaucoup de mémoire si l'état de l'objet est volumineux.
  - La gestion des mementos peut devenir complexe si de nombreux états sont sauvegardés.

### Mise en œuvre en Python

```python
class Memento:
    def __init__(self, state: str) -> None:
        self._state = state

    def get_state(self) -> str:
        return self._state

class Originator:
    def __init__(self, state: str) -> None:
        self._state = state

    def set_state(self, state: str) -> None:
        print(f"Originator: État défini à {state}")
        self._state = state

    def create_memento(self) -> Memento:
        return Memento(self._state)

    def restore(self, memento: Memento) -> None:
        self._state = memento.get_state()
        print(f"Originator: État restauré à {self._state}")

class Caretaker:
    def __init__(self, originator: Originator) -> None:
        self._mementos = []
        self._originator = originator

    def save(self) -> None:
        print("Caretaker: Sauvegarde de l'état actuel.")
        self._mementos.append(self._originator.create_memento())

    def undo(self) -> None:
        if not self._mementos:
            print("Caretaker: Aucune sauvegarde à restaurer.")
            return
        memento = self._mementos.pop()
        print("Caretaker: Restauration de l'état précédent.")
        self._originator.restore(memento)

# Exemple d'utilisation
originator = Originator("État initial")
caretaker = Caretaker(originator)

caretaker.save()
originator.set_state("État 1")

caretaker.save()
originator.set_state("État 2")

print("\nAnnulation des changements :")
caretaker.undo()
caretaker.undo()
```

- **Particularités de l'implémentation Python** :
  - Utilisation de classes pour représenter l'originator, le memento et le caretaker.
  - Le caretaker gère la sauvegarde et la restauration des états de l'originator.

### Cas d'usage, avantages, limitations

- **Exemples concrets dans l’industrie** :
  - Éditeurs de texte avec fonctionnalité d'annulation.
  - Systèmes de gestion de transactions nécessitant des points de restauration.

- **Avantages** :
  - Permet de capturer et de restaurer l'état interne d'un objet sans violer son encapsulation.
  - Facilite l'implémentation de fonctionnalités d'annulation (undo).

- **Limitations** :
  - Peut consommer beaucoup de mémoire si l'état de l'objet est volumineux.
  - La gestion des mementos peut devenir complexe si de nombreux états sont sauvegardés.

---

## 19. Observer

### Présentation théorique

- **Diagramme UML** :

```plaintext
  +------------------+
  |    Subject       |
  +------------------+
  | + attach()       |
  | + detach()       |
  | + notify()       |
  +------------------+
            |
            v
  +------------------+
  |    Observer      |
  +------------------+
  | + update()       |
  +------------------+
            ^
            |
  +------------------+
  | ConcreteObserver |
  +------------------+
  | + update()       |
  +------------------+
```

- **Points forts** :
  - Permet de définir une dépendance un-à-plusieurs entre objets.
  - Les observateurs sont notifiés automatiquement des changements d'état du sujet.

- **Points faibles** :
  - Peut entraîner des problèmes de performance si le nombre d'observateurs est élevé.
  - La gestion des dépendances peut devenir complexe.

### Mise en œuvre en Python

```python
from abc import ABC, abstractmethod
from typing import List

class Subject(ABC):
    _observers: List['Observer'] = []

    def attach(self, observer: 'Observer') -> None:
        self._observers.append(observer)

    def detach(self, observer: 'Observer') -> None:
        self._observers.remove(observer)

    def notify(self) -> None:
        for observer in self._observers:
            observer.update(self)

class ConcreteSubject(Subject):
    _state: int = None

    @property
    def state(self) -> int:
        return self._state

    @state.setter
    def state(self, value: int) -> None:
        self._state = value
        self.notify()

class Observer(ABC):
    @abstractmethod
    def update(self, subject: Subject) -> None:
        pass

class ConcreteObserver(Observer):
    def update(self, subject: Subject) -> None:
        print(f"Observateur: Réagit à l'état {subject.state}")

# Exemple d'utilisation
subject = ConcreteSubject()

observer1 = ConcreteObserver()
observer2 = ConcreteObserver()

subject.attach(observer1)
subject.attach(observer2)

subject.state = 1
subject.state = 2
```

- **Particularités de l'implémentation Python** :
  - Utilisation de classes pour représenter le sujet et les observateurs.
  - Le sujet maintient une liste d'observateurs et les notifie des changements d'état.

### Cas d'usage, avantages, limitations

- **Exemples concrets dans l’industrie** :
  - Systèmes de notification où plusieurs composants doivent réagir à des changements d'état.
  - Interfaces utilisateur où plusieurs éléments doivent être mis à jour en réponse à une action.

- **Avantages** :
  - Permet de définir une dépendance un-à-plusieurs entre objets.
  - Les observateurs sont notifiés automatiquement des changements d'état du sujet.

- **Limitations** :
  - Peut entraîner des problèmes de performance si le nombre d'observateurs est élevé.
  - La gestion des dépendances peut devenir complexe.

---

## 20. State

### Présentation théorique

- **Diagramme UML** :

```plaintext
  +------------------+
  |    Context       |
  +------------------+
  | - state          |
  +------------------+
  | + request()      |
  +------------------+
            |
            v
  +------------------+
  |    State         |
  +------------------+
  | + handle()       |
  +------------------+
            ^
            |
  +------------------+          +------------------+
  | ConcreteStateA   |          | ConcreteStateB   |
  +------------------+          +------------------+
  | + handle()       |          | + handle()       |
  +------------------+          +------------------+
```

- **Points forts** :
  - Permet à un objet de changer de comportement lorsque son état interne change.
  - Favorise l'encapsulation des comportements liés à l'état.

- **Points faibles** :
  - Peut entraîner une prolifération de classes pour chaque état possible.
  - La transition entre états peut devenir complexe à gérer.

### Mise en œuvre en Python

```python
from abc import ABC, abstractmethod

class Context:
    def __init__(self, state: 'State') -> None:
        self._state = state

    def request(self) -> None:
        self._state.handle(self)

    def change_state(self, state: 'State') -> None:
        self._state = state

class State(ABC):
    @abstractmethod
    def handle(self, context: Context) -> None:
        pass

class ConcreteStateA(State):
    def handle(self, context: Context) -> None:
        print("État A : Gérer la requête et passer à l'état B.")
        context.change_state(ConcreteStateB())

class ConcreteStateB(State):
    def handle(self, context: Context) -> None:
        print("État B : Gérer la requête et passer à l'état A.")
        context.change_state(ConcreteStateA())

# Exemple d'utilisation
context = Context(ConcreteStateA())
context.request()
context.request()
```

- **Particularités de l'implémentation Python** :
  - Utilisation de classes pour représenter le contexte et les états.
  - Le contexte délègue le traitement des requêtes à l'état actuel.

### Cas d'usage, avantages, limitations

- **Exemples concrets dans l’industrie** :
  - Machines à états finis où le comportement dépend de l'état actuel.
  - Systèmes de gestion de workflow avec différents états et transitions.

- **Avantages** :
  - Permet à un objet de changer de comportement lorsque son état interne change.
  - Favorise l'encapsulation des comportements liés à l'état.

- **Limitations** :
  - Peut entraîner une prolifération de classes pour chaque état possible.
  - La transition entre états peut devenir complexe à gérer.

---

## 21. Strategy

### Présentation théorique

- **Diagramme UML** :

```plaintext
  +------------------+
  |    Context       |
  +------------------+
  | - strategy       |
  +------------------+
  | + set_strategy() |
  | + execute()      |
  +------------------+
            |
            v
  +------------------+
  |    Strategy      |
  +------------------+
  | + execute()      |
  +------------------+
            ^
            |
  +------------------+          +------------------+
  | ConcreteStrategyA|          | ConcreteStrategyB|
  +------------------+          +------------------+
  | + execute()      |          | + execute()      |
  +------------------+          +------------------+
```

- **Points forts** :
  - Permet de définir une famille d'algorithmes interchangeables.
  - Favorise l'encapsulation des algorithmes et leur interchangeabilité.

- **Points faibles** :
  - Peut entraîner une prolifération de classes pour chaque stratégie.
  - Le choix de la stratégie appropriée peut nécessiter une logique supplémentaire.

### Mise en œuvre en Python

```python
from abc import ABC, abstractmethod

class Context:
    def __init__(self, strategy: 'Strategy') -> None:
        self._strategy = strategy

    def set_strategy(self, strategy: 'Strategy') -> None:
        self._strategy = strategy

    def execute(self) -> None:
        self._strategy.execute()

class Strategy(ABC):
    @abstractmethod
    def execute(self) -> None:
        pass

class ConcreteStrategyA(Strategy):
    def execute(self) -> None:
        print("Exécution de la stratégie A.")

class ConcreteStrategyB(Strategy):
    def execute(self) -> None:
        print("Exécution de la stratégie B.")

# Exemple d'utilisation
context = Context(ConcreteStrategyA())
context.execute()

context.set_strategy(ConcreteStrategyB())
context.execute()
```

- **Particularités de l'implémentation Python** :
  - Utilisation de classes pour représenter le contexte et les stratégies.
  - Le contexte délègue l'exécution à la stratégie actuelle.

### Cas d'usage, avantages, limitations

- **Exemples concrets dans l’industrie** :
  - Algorithmes de tri interchangeables dans une bibliothèque.
  - Différentes méthodes de paiement dans un système de commerce électronique.

- **Avantages** :
  - Permet de définir une famille d'algorithmes interchangeables.
  - Favorise l'encapsulation des algorithmes et leur interchangeabilité.

- **Limitations** :
  - Peut entraîner une prolifération de classes pour chaque stratégie.
  - Le choix de la stratégie appropriée peut nécessiter une logique supplémentaire.

---

## 22. Template Method

### Présentation théorique

- **Diagramme UML** :

```plaintext
  +------------------+
  |    AbstractClass |
  +------------------+
  | + template_method()|
  | + primitive_operation1()|
  | + primitive_operation2()|
  +------------------+
            ^
            |
  +------------------+
  | ConcreteClass    |
  +------------------+
  | + primitive_operation1()|
  | + primitive_operation2()|
  +------------------+
```

- **Points forts** :
  - Définit le squelette d'un algorithme en déléguant certaines étapes aux sous-classes.
  - Permet aux sous-classes de redéfinir certaines étapes d'un algorithme sans changer sa structure globale.

- **Points faibles** :
  - Peut restreindre la flexibilité des sous-classes si le squelette est trop rigide.
  - Les modifications du squelette peuvent impacter toutes les sous-classes.

### Mise en œuvre en Python

```python
from abc import ABC, abstractmethod

class AbstractClass(ABC):
    def template_method(self) -> None:
        self.primitive_operation1()
        self.primitive_operation2()
        self.hook()

    @abstractmethod
    def primitive_operation1(self) -> None:
        pass

    @abstractmethod
    def primitive_operation2(self) -> None:
        pass

    def hook(self) -> None:
        pass

class ConcreteClass(AbstractClass):
    def primitive_operation1(self) -> None:
        print("Opération primitive 1 de ConcreteClass.")

    def primitive_operation2(self) -> None:
        print("Opération primitive 2 de ConcreteClass.")

    def hook(self) -> None:
        print("Hook de ConcreteClass.")

# Exemple d'utilisation
concrete = ConcreteClass()
concrete.template_method()
```

- **Particularités de l'implémentation Python** :
  - Utilisation de classes abstraites pour définir le squelette de l'algorithme.
  - Les sous-classes implémentent les opérations primitives spécifiques.

### Cas d'usage, avantages, limitations

- **Exemples concrets dans l’industrie** :
  - Frameworks où la structure générale d'un algorithme est définie, mais certaines étapes sont personnalisables.
  - Systèmes de génération de rapports avec des sections standard et des sections personnalisables.

- **Avantages** :
  - Définit le squelette d'un algorithme en déléguant certaines étapes aux sous-classes.
  - Permet aux sous-classes de redéfinir certaines étapes d'un algorithme sans changer sa structure globale.

- **Limitations** :
  - Peut restreindre la flexibilité des sous-classes si le squelette est trop rigide.
  - Les modifications du squelette peuvent impacter toutes les sous-classes.

---

## 23. Visitor

### Présentation théorique

- **Diagramme UML** :

```plaintext
  +------------------+
  |    Visitor       |
  +------------------+
  | + visit_element_a()|
  | + visit_element_b()|
  +------------------+
            ^
            |
  +------------------+
  | ConcreteVisitor  |
  +------------------+
  | + visit_element_a()|
  | + visit_element_b()|
  +------------------+
            |
            v
  +------------------+
  |    Element       |
  +------------------+
  | + accept()       |
  +------------------+
            ^
            |
  +------------------+          +------------------+
  | ConcreteElementA |          | ConcreteElementB |
  +------------------+          +------------------+
  | + accept()       |          | + accept()       |
  +------------------+          +------------------+
```

- **Points forts** :
  - Permet d'ajouter de nouvelles opérations à une structure d'objets sans modifier les classes de ces objets.
  - Sépare les algorithmes des structures de données sur lesquelles ils opèrent.

- **Points faibles** :
  - Peut violer l'encapsulation des éléments en nécessitant l'accès à leurs détails internes.
  - L'ajout de nouveaux types d'éléments nécessite la modification de toutes les classes de visiteurs existantes.

### Mise en œuvre en Python

```python
from abc import ABC, abstractmethod

class Visitor(ABC):
    @abstractmethod
    def visit_element_a(self, element: 'ConcreteElementA') -> None:
        pass

    @abstractmethod
    def visit_element_b(self, element: 'ConcreteElementB') -> None:
        pass

class ConcreteVisitor(Visitor):
    def visit_element_a(self, element: 'ConcreteElementA') -> None:
        print(f"Visiteur traite {element.operation_a()}")

    def visit_element_b(self, element: 'ConcreteElementB') -> None:
        print(f"Visiteur traite {element.operation_b()}")

class Element(ABC):
    @abstractmethod
    def accept(self, visitor: Visitor) -> None:
        pass

class ConcreteElementA(Element):
    def accept(self, visitor: Visitor) -> None:
        visitor.visit_element_a(self)

    def operation_a(self) -> str:
        return "Opération A"

class ConcreteElementB(Element):
    def accept(self, visitor: Visitor) -> None:
        visitor.visit_element_b(self)

    def operation_b(self) -> str:
        return "Opération B"

# Exemple d'utilisation
elements = [ConcreteElementA(), ConcreteElementB()]
visitor = ConcreteVisitor()

for element in elements:
    element.accept(visitor)
```

- **Particularités de l'implémentation Python** :
  - Utilisation de classes pour représenter les visiteurs et les éléments.
  - Les éléments acceptent un visiteur qui effectue l'opération appropriée.

### Cas d'usage, avantages, limitations

- **Exemples concrets dans l’industrie** :
  - Compilateurs où différentes opérations sont effectuées sur des nœuds de syntaxe abstraite.
  - Systèmes de traitement de documents où différentes actions sont appliquées à différents types de contenu.

- **Avantages** :
  - Permet d'ajouter de nouvelles opérations à une structure d'objets sans modifier les classes de ces objets.
  - Sépare les algorithmes des structures de données sur lesquelles ils opèrent.

- **Limitations** :
  - Peut violer l'encapsulation des éléments en nécessitant l'accès à leurs détails internes.
  - L'ajout de nouveaux types d'éléments nécessite la modification de toutes les classes de visiteurs existantes.

---

## 24. Autres patterns utiles en Python

### Patterns “Pythonic”

- **Décorateurs** :
  - **Description** : Fonctions qui modifient le comportement d'autres fonctions ou méthodes. Utilisés pour ajouter des fonctionnalités de manière propre et réutilisable.
  - **Exemple** :

    ```python
    def decorator(func):
        def wrapper():
            print("Avant l'appel de la fonction.")
            func()
            print("Après l'appel de la fonction.")
        return wrapper

    @decorator
    def say_hello():
        print("Bonjour!")

    say_hello()
    ```

- **Gestionnaires de contexte (Context Managers)** :
  - **Description** : Utilisés pour gérer des ressources qui nécessitent une configuration et un nettoyage, comme les fichiers ou les connexions réseau, en utilisant les mots-clés `with` et `as`.
  - **Exemple** :

    ```python
    with open('fichier.txt', 'r') as fichier:
        contenu = fichier.read()
        print(contenu)
    ```

### Patterns modernes

- **Injection de Dépendances (Dependency Injection)** :
  - **Description** : Technique où un objet reçoit ses dépendances de l'extérieur plutôt que de les créer lui-même. Favorise un couplage faible et facilite les tests unitaires.
  - **Exemple** :

    ```python
    class Service:
        def operation(self):
            print("Service opérationnel.")

    class Client:
        def __init__(self, service: Service):
            self.service = service

        def do_something(self):
            self.service.operation()

    service = Service()
    client = Client(service)
    client.do_something()
    ```

- **Utilisation des `dataclasses`** :
  - **Description** : Introduites dans Python 3.7, les `dataclasses` fournissent un moyen concis de créer des classes destinées principalement à stocker des données, avec des fonctionnalités intégrées comme l'initialisation automatique et la représentation en chaîne.
  - **Exemple** :

    ```python
    from dataclasses import dataclass

    @dataclass
    class Point:
        x: float
        y: float

    p = Point(1.0, 2.0)
    print(p)  # Sortie : Point(x=1.0, y=2.0)
    ```

- **Typing** :
  - **Description** : L'utilisation d'annotations de type pour indiquer les types attendus des variables, paramètres et valeurs de retour, améliorant la lisibilité et facilitant la détection d'erreurs potentielles.
  - **Exemple** :

    ```python
    def add(a: int, b: int) -> int:
        return a + b

    result = add(1, 2)
    print(result)  # Sortie : 3
    ```
