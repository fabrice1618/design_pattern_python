
**B. Classification des Design Patterns**

Les *Design Patterns* (patrons de conception) sont généralement classés en trois catégories principales, chacune répondant à des problématiques spécifiques dans la conception logicielle. Voici une présentation de ces catégories avec une brève description de chaque pattern associé.

1. **Patterns de Création (Creational Patterns)**

   Ces patterns se concentrent sur les mécanismes de création d'objets, visant à rendre le système indépendant de la manière dont ses objets sont créés, composés et représentés.

   - **Singleton** : Assure qu'une classe n'a qu'une seule instance et fournit un point d'accès global à cette instance. Utile pour gérer des ressources partagées, comme une connexion à une base de données.

   - **Factory Method** : Définit une interface pour créer un objet, mais laisse aux sous-classes le soin de décider quelle classe concrète instancier. Permet de différer l'instanciation aux sous-classes.

   - **Abstract Factory** : Fournit une interface pour créer des familles d'objets apparentés ou dépendants sans spécifier leurs classes concrètes. Facilite la création d'ensembles d'objets cohérents.

   - **Builder** : Sépare la construction d'un objet complexe de sa représentation, permettant ainsi de créer différentes représentations d'un objet en utilisant le même processus de construction.

   - **Prototype** : Permet de créer de nouveaux objets en copiant un objet existant (prototype), évitant ainsi de passer par l'instanciation classique. Utile lorsque la création d'un objet est coûteuse ou complexe.

2. **Patterns Structurels (Structural Patterns)**

   Ces patterns concernent la composition des classes et des objets, facilitant la conception en identifiant des moyens simples d'assembler des objets pour former des structures plus grandes.

   - **Adapter** : Permet de faire collaborer des interfaces incompatibles en les adaptant. Il agit comme un pont entre deux interfaces incompatibles.

   - **Bridge** : Sépare une abstraction de son implémentation afin qu'elles puissent évoluer indépendamment. Utile pour éviter une explosion combinatoire de classes.

   - **Composite** : Permet de composer des objets en structures arborescentes pour représenter des hiérarchies partie-tout. Il permet aux clients de traiter de manière uniforme des objets individuels et des compositions d'objets.

   - **Decorator** : Attache dynamiquement des responsabilités supplémentaires à un objet. Fournit une alternative flexible à l'héritage pour étendre les fonctionnalités.

   - **Facade** : Fournit une interface unifiée pour un ensemble d'interfaces dans un sous-système. Il définit une interface de plus haut niveau qui rend le sous-système plus facile à utiliser.

   - **Flyweight** : Utilise le partage pour prendre en charge efficacement de nombreux objets de granularité fine. Réduit l'utilisation de mémoire en partageant autant que possible avec d'autres objets similaires.

   - **Proxy** : Fournit un substitut ou un espace réservé pour un autre objet afin de contrôler l'accès à celui-ci.

3. **Patterns de Comportement (Behavioral Patterns)**

   Ces patterns se concentrent sur les algorithmes et l'affectation des responsabilités entre les objets, en définissant la manière dont ils interagissent.

   - **Chain of Responsibility** : Permet de transmettre une requête le long d'une chaîne de handlers. Chaque handler décide de traiter la requête ou de la transmettre au prochain handler de la chaîne.

   - **Command** : Encapsule une requête en tant qu'objet, permettant de paramétrer des clients avec différentes requêtes, de mettre en file d'attente des requêtes ou de les enregistrer, et de prendre en charge des opérations annulables.

   - **Interpreter** : Donne une représentation grammaticale d'un langage et définit un interprète qui utilise la représentation pour interpréter des phrases dans le langage.

   - **Iterator** : Fournit un moyen d'accéder séquentiellement aux éléments d'un objet agrégé sans exposer sa représentation sous-jacente.

   - **Mediator** : Définit un objet qui encapsule la manière dont un ensemble d'objets interagit. Il favorise un couplage faible en empêchant les objets de se référencer explicitement les uns les autres, permettant ainsi de varier leurs interactions indépendamment.

   - **Memento** : Sans violer l'encapsulation, capture et externalise l'état interne d'un objet afin que l'objet puisse être restauré à cet état ultérieurement.

   - **Observer** : Définit une dépendance un-à-plusieurs entre des objets de sorte que lorsque l'un change d'état, tous ses dépendants en sont informés et mis à jour automatiquement.

   - **State** : Permet à un objet de modifier son comportement lorsque son état interne change. L'objet semble changer de classe.

   - **Strategy** : Définit une famille d'algorithmes, encapsule chacun d'eux et les rend interchangeables. Permet de varier l'algorithme indépendamment des clients qui l'utilisent.

   - **Template Method** : Définit le squelette d'un algorithme dans une opération, en déléguant certaines étapes aux sous-classes. Permet aux sous-classes de redéfinir certaines étapes d'un algorithme sans changer sa structure.

   - **Visitor** : Représente une opération à effectuer sur les éléments de la structure d'un objet. Permet de définir une nouvelle opération sans changer les classes des éléments sur lesquels elle opère.

4. **Autres patterns utiles en Python**

   En plus des patterns classiques, Python offre des idiomes et des patterns spécifiques qui tirent parti de ses caractéristiques uniques.

   - **Patterns “Pythonic”** : Ces patterns exploitent les fonctionnalités idiomatiques de Python pour écrire un code plus lisible et efficace.

     - **Décorateurs** : Fonctions qui modifient le comportement d'autres fonctions ou méthodes. Utilisés pour ajouter des fonctionnalités de manière propre et réutilisable.

     - **Context Managers** : Utilisés pour gérer des ressources qui nécessitent une configuration et un nettoyage, comme les fichiers ou les connexions réseau, en utilisant les mots-clés `with` et `as`.

   - **Patterns modernes** :

     - **Injection de Dépendances (Dependency Injection)** : Technique où un objet reçoit ses dépendances de l'extérieur plutôt que de les créer lui-même. Favorise un couplage faible et facilite les tests unitaires.

     - **Utilisation des `dataclasses`** : Introduites dans Python 3.7, les `dataclasses` fournissent un moyen concis de créer des classes destinées principalement à stocker des données, avec des fonctionnalités intégrées comme l'initialisation automatique et la représentation en chaîne.

     - **Typing** : L'utilisation d'annotations de type pour indiquer les types attendus des variables, paramètres et valeurs de retour, améliorant la lisibilité et facilitant la détection d'erreurs potentielles.

