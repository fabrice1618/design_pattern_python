**E. Focus sur les Patterns majeurs**

## 1. Singleton

### Description approfondie

Le *Singleton* est un patron de conception qui garantit qu'une classe n'a qu'une seule instance et fournit un point d'accès global à cette instance. Il est particulièrement utile pour gérer des ressources partagées, telles que des connexions à une base de données ou des gestionnaires de configuration.

**Points clés** :
- **Unicité** : Assure qu'une seule instance de la classe existe.
- **Accès global** : Fournit un point d'accès global à cette instance.
- **Contrôle de l'instanciation** : Empêche la création d'instances supplémentaires.

### Exemples de code Python

Une implémentation idiomatique et thread-safe du *Singleton* en Python peut être réalisée en utilisant une métaclasse :

```python
class SingletonMeta(type):
    """
    Métaclasse pour implémenter le pattern Singleton.
    """
    _instances = {}

    def __call__(cls, *args, **kwargs):
        if cls not in cls._instances:
            # Création et stockage de l'instance unique
            cls._instances[cls] = super().__call__(*args, **kwargs)
        return cls._instances[cls]

class Logger(metaclass=SingletonMeta):
    """
    Exemple de classe utilisant le Singleton pour un logger.
    """
    def log(self, message: str) -> None:
        print(f"[LOG]: {message}")

# Utilisation
logger1 = Logger()
logger2 = Logger()

assert logger1 is logger2  # Vérifie que les deux références pointent vers la même instance

logger1.log("Singleton pattern en action.")
```

**Explication** :
- La classe `SingletonMeta` est une métaclasse qui contrôle la création des instances.
- Lorsqu'une classe utilise `SingletonMeta` comme métaclasse, elle ne peut avoir qu'une seule instance.
- La méthode `__call__` de la métaclasse vérifie si une instance existe déjà ; sinon, elle en crée une nouvelle.

### Exercice pratique pour l’étudiant

**Énoncé du problème** :
Implémentez une classe `DatabaseConnection` en utilisant le pattern *Singleton*. Cette classe doit simuler une connexion à une base de données et garantir qu'une seule connexion est active à tout moment.

**Spécifications** :
- La classe doit avoir une méthode `connect()` qui affiche un message indiquant que la connexion est établie.
- Une méthode `disconnect()` doit afficher un message indiquant que la connexion est fermée.
- Assurez-vous qu'il n'est pas possible de créer plusieurs instances de `DatabaseConnection`.

**Critères d'évaluation** :
- Vérification de l'unicité de l'instance.
- Fonctionnalité correcte des méthodes `connect()` et `disconnect()`.
- Code propre et conforme aux conventions Python.

---

## 2. Factory Method

### Description approfondie

Le *Factory Method* est un patron de conception qui définit une interface pour créer des objets dans une classe mère, mais permet aux sous-classes de modifier le type d'objets créés. Il est utile lorsque la classe mère ne peut anticiper la classe exacte des objets à créer.

**Points clés** :
- **Encapsulation de la création** : Délègue la création d'objets aux sous-classes.
- **Extensibilité** : Facilite l'ajout de nouveaux types de produits sans modifier le code existant.
- **Découplage** : Réduit les dépendances entre les classes.

### Exemples de code Python

Une implémentation idiomatique du *Factory Method* en Python peut être réalisée en utilisant des classes abstraites :

```python
from abc import ABC, abstractmethod

class Product(ABC):
    """
    Classe abstraite représentant un produit.
    """
    @abstractmethod
    def operation(self) -> str:
        pass

class ConcreteProductA(Product):
    """
    Implémentation concrète du produit A.
    """
    def operation(self) -> str:
        return "Résultat du produit A"

class ConcreteProductB(Product):
    """
    Implémentation concrète du produit B.
    """
    def operation(self) -> str:
        return "Résultat du produit B"

class Creator(ABC):
    """
    Classe créatrice abstraite déclarant la factory method.
    """
    @abstractmethod
    def factory_method(self) -> Product:
        pass

    def some_operation(self) -> str:
        """
        Opération qui utilise le produit créé par la factory method.
        """
        product = self.factory_method()
        return f"Créateur : {product.operation()}"

class ConcreteCreatorA(Creator):
    """
    Créateur concret qui retourne le produit A.
    """
    def factory_method(self) -> Product:
        return ConcreteProductA()

class ConcreteCreatorB(Creator):
    """
    Créateur concret qui retourne le produit B.
    """
    def factory_method(self) -> Product:
        return ConcreteProductB()

# Utilisation
creator_a = ConcreteCreatorA()
print(creator_a.some_operation())  # Sortie : Créateur : Résultat du produit A

creator_b = ConcreteCreatorB()
print(creator_b.some_operation())  # Sortie : Créateur : Résultat du produit B
```

**Explication** :
- `Product` est une classe abstraite définissant l'interface des produits.
- `ConcreteProductA` et `ConcreteProductB` sont des implémentations concrètes des produits.
- `Creator` est une classe abstraite déclarant la factory method `factory_method()`.
- `ConcreteCreatorA` et `ConcreteCreatorB` implémentent la factory method pour retourner des produits spécifiques.

### Exercice pratique pour l’étudiant

**Énoncé du problème** :
Créez un système de gestion de documents où différents types de documents (par exemple, `PDFDocument`, `WordDocument`) peuvent être créés en utilisant le pattern *Factory Method*.

**Spécifications** :
- Définissez une classe abstraite `Document` avec une méthode `display()` qui affiche le type de document.
- Implémentez des classes concrètes `PDFDocument` et `WordDocument` qui héritent de `Document`.
- Créez une classe `Application` avec une factory method `create_document()` qui retourne une instance de `Document`.
- Implémentez des sous-classes de `Application` pour créer des documents spécifiques.

**Critères d'évaluation** :
- Utilisation correcte du pattern *Factory Method*.
- Implémentation correcte des classes de documents et de l'application.
- Code propre et conforme aux conventions Python.

---

## 3. Strategy

### Description approfondie

Le *Strategy* est un patron de conception comportemental qui permet de définir une famille d'algorithmes, de les encapsuler dans des classes séparées et de les rendre interchangeables. Il permet de modifier le comportement d'un objet en changeant son algorithme à la volée.

**Points clés** :
- **Encapsulation des algorithmes** : Chaque algorithme est encapsulé dans une classe distincte.
- **Interchangeabilité** : Les algorithmes peuvent être remplacés dynamiquement.
- **Ouvert pour extension** : Facilité d'ajouter de nouvelles stratégies sans modifier le code existant.

### Exemples de code Python

Une implémentation idiomatique du *Strategy* en Python peut être réalisée en définissant une interface pour les stratégies et en permettant au contexte de les utiliser :

```python
from abc import ABC, abstractmethod
from typing import List

class SortStrategy(ABC):
    """
    Interface pour les stratégies de tri.
    """
    @abstractmethod
    def sort(self, data: List[int]) -> List[int]:
        pass

class BubbleSortStrategy(SortStrategy):
    """
    Implémentation de la stratégie de tri par bulle.
    """
    def sort(self, data: List[int]) -> List[int]:
        n = len(data)
        for i in range(n):
            for j in range(0, n-i-1):
                if data[j] > data[j+1]:
                    data[j], data[j+1] = data[j+1], data[j]
        return data

class QuickSortStrategy(SortStrategy):
    """
    Implémentation de la stratégie de tri rapide.
    """
    def sort(self, data: List[int]) -> List[int]:
        if len(data) <= 1:
            return data
        pivot = data[len(data) // 2]
        left = [x for x in data if x < pivot]
        middle = [x for x in data if x == pivot]
        right = [x for x in data if x > pivot]
        return self.sort(left) + middle + self.sort(right)

class Context:
    """
    Contexte qui utilise une stratégie de tri.
    """
    def __init__(self, strategy: SortStrategy) -> None:
        self._strategy = strategy

    def set_strategy(self, strategy: SortStrategy) -> None:
        self._strategy = strategy

    def sort_data(self, data: List[int]) -> List[int]:
        return self._strategy.sort(data)

# Utilisation
data = [5, 2, 9, 1, 5, 6]

context = Context(BubbleSortStrategy())
print("Tri par bulle :", context.sort_data(data.copy()))

context.set_strategy(QuickSortStrategy())
print("Tri rapide :", context.sort_data(data.copy()))
```

**Explication** :
- `SortStrategy` est une classe abstraite définissant l'interface pour les stratégies de tri.
- `BubbleSortStrategy` et `QuickSortStrategy` sont des implémentations concrètes des stratégies de tri.
- `Context` utilise une instance de `SortStrategy` pour trier les données.

### Exercice pratique pour l’étudiant

**Énoncé du problème** :
Implémentez un système de calcul de taxes où différentes stratégies de calcul peuvent être appliquées en fonction du pays.

**Spécifications** :
- Définissez une interface `TaxStrategy` avec une méthode `calculate(amount: float) -> float`.
- Implémentez des stratégies concrètes pour différents pays (par exemple, `FranceTaxStrategy`, `UKTaxStrategy`).
- Créez une classe `TaxCalculator` qui utilise une instance de `TaxStrategy` pour calculer la taxe sur un montant donné.

**Critères d'évaluation** :
- Utilisation correcte du pattern *Strategy*.
- Implémentation correcte des stratégies de calcul de taxes.
- Code propre et conforme aux conventions Python.

---

## 4. Observer

### Description approfondie

Le *Observer* est un patron de conception comportemental qui définit une relation de dépendance un-à-plusieurs entre des objets, de sorte que lorsque l'état d'un objet change, tous ses dépendants en sont informés et mis à jour automatiquement. Il est couramment utilisé pour implémenter des systèmes de notification.

**Points clés** :
- **Découplage** : Sépare le sujet (objet observé) de ses observateurs.
- **Notification automatique** : Les observateurs sont informés des changements d'état du sujet.
- **Extensibilité** : Permet d'ajouter de nouveaux observateurs sans modifier le sujet.

### Exemples de code Python

Une implémentation idiomatique du *Observer* en Python peut être réalisée en définissant une classe sujet et des classes observateurs :

```python
from typing import List

class Subject:
    """
    Sujet observé qui maintient une liste d'observateurs.
    """
    def __init__(self) -> None:
        self._observers: List[Observer] = []

    def attach(self, observer: 'Observer') -> None:
        self._observers.append(observer)

    def detach(self, observer: 'Observer') -> None:
        self._observers.remove(observer)

    def notify(self, message: str) -> None:
        for observer in self._observers:
            observer.update(message)

class Observer:
    """
    Interface pour les observateurs.
    """
    def update(self, message: str) -> None:
        pass

class ConcreteObserverA(Observer):
    """
    Observateur concret A.
    """
    def update(self, message: str) -> None:
        print(f"Observateur A reçu : {message}")

class ConcreteObserverB(Observer):
    """
    Observateur concret B.
    """
    def update(self, message: str) -> None:
        print(f"Observateur B reçu : {message}")

# Utilisation
subject = Subject()

observer_a = ConcreteObserverA()
observer_b = ConcreteObserverB()

subject.attach(observer_a)
subject.attach(observer_b)

subject.notify("Nouvelle mise à jour disponible.")
```

**Explication** :
- `Subject` maintient une liste d'observateurs et fournit des méthodes pour les attacher, les détacher et les notifier.
- `Observer` est une interface pour les observateurs avec une méthode `update()`.
- `ConcreteObserverA` et `ConcreteObserverB` sont des implémentations concrètes des observateurs.

### Exercice pratique pour l’étudiant

**Énoncé du problème** :
Créez un système de notifications pour une application de messagerie où plusieurs utilisateurs peuvent s'abonner pour recevoir des messages.

**Spécifications** :
- Définissez une classe `MessageService` qui agit comme le sujet.
- Implémentez une interface `User` avec une méthode `receive_message(message: str)`.
- Créez des classes concrètes `UserA` et `UserB` qui implémentent l'interface `User`.
- Permettez aux utilisateurs de s'abonner et de se désabonner du `MessageService`.

**Critères d'évaluation** :
- Utilisation correcte du pattern *Observer*.
- Implémentation correcte des classes sujet et observateurs.
- Code propre et conforme aux conventions Python.

---

## 5. Decorator

### Description approfondie

Le *Decorator* est un patron de conception structurel qui permet d'ajouter dynamiquement des comportements supplémentaires à un objet sans modifier sa structure. Il est souvent utilisé pour respecter le principe de responsabilité unique en évitant de créer des sous-classes avec des fonctionnalités multiples.

**Points clés** :
- **Extension dynamique** : Ajoute des fonctionnalités à un objet au moment de l'exécution.
- **Transparence** : Les objets décorés conservent l'interface de l'objet original.
- **Combinabilité** : Les décorateurs peuvent être empilés pour ajouter plusieurs fonctionnalités.

### Exemples de code Python

Une implémentation idiomatique du *Decorator* en Python peut être réalisée en utilisant des classes décoratrices :

```python
from abc import ABC, abstractmethod

class Component(ABC):
    """
    Interface pour les composants.
    """
    @abstractmethod
    def operation(self) -> str:
        pass

class ConcreteComponent(Component):
    """
    Composant concret de base.
    """
    def operation(self) -> str:
        return "Composant de base"

class Decorator(Component):
    """
    Classe décoratrice de base.
    """
    def __init__(self, component: Component) -> None:
        self._component = component

    def operation(self) -> str:
        return self._component.operation()

class ConcreteDecoratorA(Decorator):
    """
    Décorateur concret A ajoutant une fonctionnalité.
    """
    def operation(self) -> str:
        return f"Décorateur A ({self._component.operation()})"

class ConcreteDecoratorB(Decorator):
    """
    Décorateur concret B ajoutant une autre fonctionnalité.
    """
    def operation(self) -> str:
        return f"Décorateur B ({self._component.operation()})"

# Utilisation
simple = ConcreteComponent()
print("Simple :", simple.operation())

decorated_a = ConcreteDecoratorA(simple)
print("Décoré A :", decorated_a.operation())

decorated_b = ConcreteDecoratorB(decorated_a)
print("Décoré B :", decorated_b.operation())
```

**Explication** :
- `Component` est une interface pour les composants.
- `ConcreteComponent` est une implémentation concrète du composant de base.
- `Decorator` est une classe de base pour les décorateurs qui délègue les appels à l'objet décoré.
- `ConcreteDecoratorA` et `ConcreteDecoratorB` sont des décorateurs concrets ajoutant des fonctionnalités spécifiques.

### Exercice pratique pour l’étudiant

**Énoncé du problème** :
Implémentez un système de notification où des messages peuvent être envoyés via différents canaux (email, SMS, push) en utilisant le pattern *Decorator*.

**Spécifications** :
- Définissez une interface `Notifier` avec une méthode `send(message: str)`.
- Implémentez une classe `BaseNotifier` qui envoie des notifications de base.
- Créez des décorateurs `EmailNotifier`, `SMSNotifier` et `PushNotifier` qui ajoutent des canaux de notification supplémentaires.

**Critères d'évaluation** :
- Utilisation correcte du pattern *Decorator*.
- Implémentation correcte des classes de notification et des décorateurs.
- Code propre et conforme aux conventions Python.

---

## 6. Command

### Description approfondie

Le *Command* est un patron de conception comportemental qui transforme une requête en un objet autonome contenant toutes les informations sur la requête. Cette transformation permet de paramétrer des clients avec différentes requêtes, de mettre en file d'attente ou d'enregistrer des requêtes, et de prendre en charge des opérations annulables.

**Points clés** :
- **Encapsulation** : Encapsule une requête en tant qu'objet.
- **Paramétrabilité** : Permet de paramétrer des clients avec différentes requêtes.
- **Historique et annulation** : Facilite la mise en file d'attente, l'enregistrement et l'annulation des requêtes.

### Exemples de code Python

Une implémentation idiomatique du *Command* en Python peut être réalisée en définissant des classes de commande et un invocateur :

```python
from abc import ABC, abstractmethod

class Command(ABC):
    """
    Interface pour les commandes.
    """
    @abstractmethod
    def execute(self) -> None:
        pass

    @abstractmethod
    def undo(self) -> None:
        pass

class Light:
    """
    Récepteur représentant une lumière.
    """
    def turn_on(self) -> None:
        print("Lumière allumée.")

    def turn_off(self) -> None:
        print("Lumière éteinte.")

class LightOnCommand(Command):
    """
    Commande pour allumer la lumière.
    """
    def __init__(self, light: Light) -> None:
        self._light = light

    def execute(self) -> None:
        self._light.turn_on()

    def undo(self) -> None:
        self._light.turn_off()

class LightOffCommand(Command):
    """
    Commande pour éteindre la lumière.
    """
    def __init__(self, light: Light) -> None:
        self._light = light

    def execute(self) -> None:
        self._light.turn_off()

    def undo(self) -> None:
        self._light.turn_on()

class RemoteControl:
    """
    Invocateur représentant une télécommande.
    """
    def __init__(self) -> None:
        self._command = None

    def set_command(self, command: Command) -> None:
        self._command = command

    def press_button(self) -> None:
        if self._command:
            self._command.execute()

    def press_undo(self) -> None:
        if self._command:
            self._command.undo()

# Utilisation
light = Light()
light_on = LightOnCommand(light)
light_off = LightOffCommand(light)

remote = RemoteControl()
remote.set_command(light_on)
remote.press_button()  # Sortie : Lumière allumée.
remote.press_undo()    # Sortie : Lumière éteinte.

remote.set_command(light_off)
remote.press_button()  # Sortie : Lumière éteinte.
remote.press_undo()    # Sortie : Lumière allumée.
```

**Explication** :
- `Command` est une interface pour les commandes avec des méthodes `execute()` et `undo()`.
- `Light` est le récepteur qui effectue les actions réelles.
- `LightOnCommand` et `LightOffCommand` sont des implémentations concrètes des commandes pour allumer et éteindre la lumière.
- `RemoteControl` est l'invocateur qui déclenche les commandes.

### Exercice pratique pour l’étudiant

**Énoncé du problème** :
Créez un système de gestion de tâches où des commandes pour ajouter, supprimer et afficher des tâches peuvent être exécutées et annulées en utilisant le pattern *Command*.

**Spécifications** :
- Définissez une interface `TaskCommand` avec des méthodes `execute()` et `undo()`.
- Implémentez des commandes concrètes `AddTaskCommand`, `RemoveTaskCommand` et `ShowTasksCommand`.
- Créez une classe `TaskManager` qui agit comme l'invocateur et maintient une liste de tâches.

**Critères d'évaluation** :
- Utilisation correcte du pattern *Command*.
- Implémentation correcte des commandes et de l'invocateur.
- Code propre et conforme aux conventions Python.

---

## 7. Adapter

### Description approfondie

Le *Adapter* est un patron de conception structurel qui permet à des interfaces incompatibles de fonctionner ensemble. Il agit comme un pont entre deux interfaces, permettant à des classes avec des interfaces incompatibles de collaborer.

**Points clés** :
- **Compatibilité** : Permet à des classes avec des interfaces différentes de travailler ensemble.
- **Réutilisation** : Facilite la réutilisation de classes existantes sans modification.
- **Découplage** : Sépare l'interface d'une classe de son implémentation.

### Exemples de code Python

Une implémentation idiomatique du *Adapter* en Python peut être réalisée en créant une classe adaptatrice :

```python
class EuropeanPlug:
    """
    Prise européenne avec une méthode spécifique.
    """
    def connect_european(self) -> None:
        print("Connecté avec une prise européenne.")

class USPlug:
    """
    Prise américaine avec une méthode spécifique.
    """
    def connect_us(self) -> None:
        print("Connecté avec une prise américaine.")

class EuropeanToUSAdapter:
    """
    Adaptateur permettant de connecter une prise européenne à une prise américaine.
    """
    def __init__(self, european_plug: EuropeanPlug) -> None:
        self._european_plug = european_plug

    def connect_us(self) -> None:
        print("Adaptateur en cours d'utilisation.")
        self._european_plug.connect_european()

# Utilisation
european_plug = EuropeanPlug()
adapter = EuropeanToUSAdapter(european_plug)
adapter.connect_us()  # Sortie : Adaptateur en cours d'utilisation. Connecté avec une prise européenne.
```

**Explication** :
- `EuropeanPlug` et `USPlug` sont des classes avec des interfaces incompatibles.
- `EuropeanToUSAdapter` est l'adaptateur qui permet à `EuropeanPlug` de se connecter comme une `USPlug`.

### Exercice pratique pour l’étudiant

**Énoncé du problème** :
Implémentez un système où des lecteurs multimédias avec des interfaces différentes peuvent être utilisés de manière interchangeable en utilisant le pattern *Adapter*.

**Spécifications** :
- Définissez une interface `MediaPlayer` avec une méthode `play(file: str)`.
- Implémentez des classes `MP3Player` et `MP4Player` avec des méthodes spécifiques `play_mp3(file: str)` et `play_mp4(file: str)`.
- Créez des adaptateurs `MP3Adapter` et `MP4Adapter` qui permettent à `MP3Player` et `MP4Player` d'implémenter l'interface `MediaPlayer`.

**Critères d'évaluation** :
- Utilisation correcte du pattern *Adapter*.
- Implémentation correcte des lecteurs multimédias et des adaptateurs.
- Code propre et conforme aux conventions Python.

---

## 8. Facade

### Description approfondie

Le *Facade* est un patron de conception structurel qui fournit une interface simplifiée à un ensemble de sous-systèmes complexes. Il masque la complexité des sous-systèmes et fournit une interface unifiée pour les clients.

**Points clés** :
- **Simplicité** : Fournit une interface simple pour interagir avec des sous-systèmes complexes.
- **Encapsulation** : Masque la complexité des sous-systèmes.
- **Découplage** : Réduit les dépendances entre les clients et les sous-systèmes.

### Exemples de code Python

Une implémentation idiomatique du *Facade* en Python peut être réalisée en créant une classe façade qui encapsule les sous-systèmes :

```python
class SubsystemA:
    """
    Sous-système A avec une opération spécifique.
    """
    def operation_a(self) -> None:
        print("Opération A du sous-système A.")

class SubsystemB:
    """
    Sous-système B avec une opération spécifique.
    """
    def operation_b(self) -> None:
        print("Opération B du sous-système B.")

class Facade:
    """
    Façade fournissant une interface simplifiée aux sous-systèmes.
    """
    def __init__(self) -> None:
        self._subsystem_a = SubsystemA()
        self._subsystem_b = SubsystemB()

    def operation(self) -> None:
        print("Façade initialise les sous-systèmes.")
        self._subsystem_a.operation_a()
        self._subsystem_b.operation_b()

# Utilisation
facade = Facade()
facade.operation()
```

**Explication** :
- `SubsystemA` et `SubsystemB` sont des sous-systèmes avec des opérations spécifiques.
- `Facade` est la classe façade qui fournit une interface simplifiée pour interagir avec les sous-systèmes.

### Exercice pratique pour l’étudiant

**Énoncé du problème** :
Créez un système de gestion de commandes où une façade simplifie l'interaction avec les sous-systèmes de traitement des paiements, de gestion des stocks et de notification des clients.

**Spécifications** :
- Implémentez des sous-systèmes `PaymentProcessor`, `InventoryManager` et `NotificationService` avec des méthodes spécifiques.
- Créez une classe `OrderFacade` qui fournit une méthode `place_order()` pour gérer l'ensemble du processus de commande en interagissant avec les sous-systèmes.

**Critères d'évaluation** :
- Utilisation correcte du pattern *Facade*.
- Implémentation correcte des sous-systèmes et de la façade.
- Code propre et conforme aux conventions Python.

