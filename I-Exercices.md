# Exercices Python – Design Patterns (GoF)

## Contexte général
- Vous travaillez sur le système d’information d’une bibliothèque: gestion du catalogue, des abonnés, des prêts/retours, des réservations, des notifications et du paiement des amendes.
- Chaque exercice cible un pattern GoF. Les énoncés demandent un design orienté objet; vous écrirez vos propres classes, interfaces (protocols/ABC), et tests.
- Interdiction explicite: ne pas utiliser de framework externe; limitez-vous à la bibliothèque standard Python.

---

## 1) Singleton – Registre de configuration de la bibliothèque
Objectif
- Garantir une source unique de vérité pour la configuration (heures d’ouverture, quotas de prêt, politique d’amende).

Tâches
- Concevoir une classe de configuration accessible partout avec une instance unique.
- Prévoir le chargement depuis un dict (simulé) et des méthodes de lecture/écriture contrôlées.
- Assurer la sérialisation/désérialisation JSON.

Contraintes
- Thread-safety minimale lors de la création de l’instance.
- Prévenir la création par copie ou pickle si possible.

Critères de réussite
- Deux accès différents retournent la même instance et partagent l’état.

Bonus
- Version plugin: permettre l’enregistrement de sections de configuration par module (catalogue, prêt, paiement).

---

## 2) Factory Method – Création d’objets “Document”
Objectif
- Encapsuler la création de plusieurs types de documents: Livre, Revue, DVD, RessourceNumérique.

Tâches
- Définir une hiérarchie Document (titre, auteur, cote).
- Implémenter un créateur abstrait avec Factory Method; les sous-classes décident du type concret en fonction de métadonnées (ex: “format”).
- Gérer des validations spécifiques (ex: durée pour DVD, ISSN pour Revue).

Contraintes
- Interdire au code client d’instancier directement les classes concrètes.

Critères de réussite
- L’ajout d’un nouveau type de document n’exige pas de modifier le code client existant.

Bonus
- Journaliser la création (hook) et compter le nombre d’instances par type.

---

## 3) Abstract Factory – Familles d’objets “UI” pour rôles
Objectif
- Produire des ensembles cohérents de composants UI (console/texte) selon le rôle: Usager, Bibliothécaire, Gestionnaire.

Tâches
- Définir une factory abstraite fournissant: MenuPrincipal, FormRecherche, ÉcranPrêt.
- Trois factories concrètes génèrent des variantes compatibles (différents libellés/permissions).
- Le client choisit la factory selon le rôle connecté.

Contraintes
- Aucune condition “if role” dans le code client: l’abstraction doit suffire.

Critères de réussite
- Le remplacement de la factory change tout l’ensemble d’écrans sans modifier le client.

Bonus
- Ajouter un thème “Accessibilité” comme nouvelle famille.

---

## 4) Adapter – Intégrer un service d’ISBN externe
Objectif
- Uniformiser un service tiers (API simulée) qui renvoie des métadonnées de livres dans un format incompatible.

Tâches
- Définir une interface locale MetadataProvider.
- Écrire un adaptateur qui traduit les appels (recherche par ISBN) et mappe les champs (titre, auteurs, éditeur).
- Gérer les erreurs réseau simulées et le cache local.

Contraintes
- L’appelant ne doit pas connaître le service tiers.

Critères de réussite
- Remplacer l’adaptateur par un stub de test sans toucher au code client.

Bonus
- Supporter plusieurs fournisseurs via un Registry d’adaptateurs.

---

## 5) Facade – Simplifier “Emprunter un document”
Objectif
- Offrir une API simple pour un cas d’usage complexe (prêt) qui implique plusieurs sous-systèmes: Auth, Catalogue, Prêts, Notifications, Paiements.

Tâches
- Concevoir une classe Facade avec une unique méthode “emprunter(abonne_id, document_id)”.
- Orchestrer: vérification d’éligibilité, disponibilité, enregistrement du prêt, envoi d’un reçu.
- Gérer les échecs intermédiaires de manière atomique (rollback simple).

Contraintes
- Masquer complètement la complexité des sous-systèmes.

Critères de réussite
- Un test d’acceptation appelle une seule méthode pour effectuer un prêt complet.

Bonus
- Ajouter “retourner(document_id)” et “renouveler(document_id)”.

---

## 6) Decorator – Règles d’amende modulaires
Objectif
- Empiler des règles de pénalité (retard, ouvrage “best-seller”, support DVD, jours fériés) sans explosion de sous-classes.

Tâches
- Définir une interface CalculAmende avec une implémentation de base.
- Créer des décorateurs qui ajoutent des surcoûts selon des critères.
- Composer dynamiquement les décorateurs en fonction des politiques en vigueur.

Contraintes
- Les décorateurs doivent être interchangeables et cumulables.

Critères de réussite
- Un même calculateur peut être enrichi/simplifié à l’exécution.

Bonus
- Ajouter un décorateur “plafond journalier”.

---

## 7) Composite – Catalogue hiérarchique
Objectif
- Représenter une arborescence: Collection > Rayon > Étagère > Document, avec opérations communes (compter, lister).

Tâches
- Définir un composant abstrait avec opérations uniformes (add/remove/list/count).
- Implémenter des feuilles (Document) et des composites (Collection, Rayon, Étagère).
- Permettre l’itération sur tout ou partie du sous-arbre.

Contraintes
- Les clients traitent uniformément feuilles et composites.

Critères de réussite
- Un appel “count()” sur la racine retourne le nombre total de documents.

Bonus
- Filtrer par attribut (langue, année) au niveau du composite.

---

## 8) Proxy – Contrôle d’accès et fainéantise de chargement
Objectif
- Protéger des opérations sensibles (suppression, modification de cotes) et différer le chargement de gros objets (PDF).

Tâches
- Définir un proxy d’accès autour de DocumentService qui vérifie les droits du rôle courant.
- Implémenter un Virtual Proxy pour RessourceNumérique qui charge le contenu à la première demande.

Contraintes
- Les clients utilisent l’interface du sujet sans savoir si c’est un proxy.

Critères de réussite
- Les accès non autorisés lèvent une exception cohérente; le contenu n’est chargé qu’une fois.

Bonus
- Logger les opérations via un “Protection Proxy” chaîné.

---

## 9) Strategy – Algorithmes de recherche paramétrables
Objectif
- Changer à chaud la stratégie de recherche dans le catalogue (titre exact, préfixe, fuzzy).

Tâches
- Définir une interface StrategieRecherche avec plusieurs implémentations.
- Le composant Catalogue accepte une stratégie injectée et expose “rechercher(critere)”.
- Comparer la pertinence (score) fournie par chaque stratégie.

Contraintes
- Pas de “if type”; sélection par composition.

Critères de réussite
- On peut modifier la stratégie au runtime sans redémarrer le Catalogue.

Bonus
- Chaîner plusieurs stratégies avec pondérations.

---

## 10) Observer – Notifications d’échéance et de disponibilité
Objectif
- Diffuser des événements (échéance de prêt proche, document rendu) vers plusieurs abonnés (email, SMS, tableau d’affichage).

Tâches
- Concevoir un sujet (GestionPrêts) et des observateurs (notificateurs).
- Gérer l’abonnement/désabonnement dynamique.
- Publier des événements typés avec charge utile (abonné, document, date).

Contraintes
- Faible couplage: le sujet ignore les détails des observateurs.

Critères de réussite
- Ajout d’un nouveau canal (ex: webhook) sans modifier GestionPrêts.

Bonus
- Tamponner/agréger des événements pour éviter le spam.

---

## 11) Command – Opérations annulables (Undo/Redo)
Objectif
- Encapsuler des actions utilisateur (emprunter, rendre, réserver) avec annulation et réexécution.

Tâches
- Définir une interface Command avec do/undo.
- Implémenter au moins trois commandes concrètes.
- Gérer une pile d’historique et le redo.

Contraintes
- Les commandes sont sérialisables (mémento simple de l’état minimal).

Critères de réussite
- Une séquence d’actions peut être annulée puis rejouée correctement.

Bonus
- Macro-commandes (enchaîner plusieurs commandes atomiquement).

---

## 12) Template Method – Calcul du score de priorité de réservation
Objectif
- Standardiser le squelette du calcul, avec étapes variables selon le type d’abonné (Étudiant, Senior, Premium).

Tâches
- Définir une classe abstraite contenant l’algorithme (poids de l’historique, nombre de retards, statut).
- Implémenter des hooks optionnels (bonus fidélité, période de forte demande).
- Spécialiser pour chaque profil d’abonné.

Contraintes
- Les étapes fixes sont non surchargeables; les variables sont protégées.

Critères de réussite
- Le résultat varie par profil à règles identiques.

Bonus
- Ajouter un “audit log” des étapes exécutées.

---

## 13) Iterator – Parcours du catalogue avec filtres
Objectif
- Itérer sur des sous-ensembles (par langue, par année, disponibles uniquement) sans exposer la structure interne.

Tâches
- Définir des itérateurs dédiés et un agrégat Catalogue fournissant begin()/end() style Python (__iter__).
- Proposer au moins deux itérateurs: séquentiel et par lot (batch).

Contraintes
- Respecter le protocole d’itération Python.

Critères de réussite
- Les for/comp list fonctionnent sur les différents itérateurs.

Bonus
- Itérateur “fenêtré” avec pagination et reprise.

---

## 14) State – Cycle de vie d’un document
Objectif
- Modéliser les états d’un document: Disponible, Emprunté, Réservé, Perdu, en Réparation.

Tâches
- Définir une interface d’état avec actions: emprunter(), retourner(), réserver(), signaler_perdu(), réparer().
- Implémenter les transitions valides et erreurs explicites pour transitions interdites.
- L’objet Document délègue son comportement à l’état courant.

Contraintes
- Pas de conditions massives: la logique réside dans les classes d’état.

Critères de réussite
- Les transitions suivent un diagramme clair; les messages d’erreur sont informatifs.

Bonus
- Ajouter des “actions d’entrée/sortie” d’état (notifications automatiques).

---

## 15) Chain of Responsibility – Validation d’un prêt
Objectif
- Enchaîner plusieurs validateurs: abonné en règle, amendes impayées, quotas, disponibilité, restrictions d’âge.

Tâches
- Implémenter des maillons chaînables; chacun décide de traiter, transmettre, ou bloquer.
- La chaîne est configurable à l’exécution (ordre, activation).

Contraintes
- Les validateurs sont ouverts à l’extension, fermés à la modification.

Critères de réussite
- Un rapport de validation explique quel maillon a bloqué et pourquoi.

Bonus
- Branches parallèles (plusieurs sous-chaînes combinées).

---

## 16) Memento – Sauvegarde/restauration d’un panier de réservations
Objectif
- Permettre à un usager de “mettre de côté” un ensemble de documents en gardant la possibilité de revenir à un état antérieur.

Tâches
- Définir un Originator (Panier), un Memento (état immuable), et un Caretaker (historique).
- Supporter plusieurs checkpoints et restauration.

Contraintes
- Le Memento n’expose pas l’état interne aux autres objets.

Critères de réussite
- Restaurer un panier à un état précédent sans effet de bord.

Bonus
- Limiter la taille de l’historique (politique FIFO ou LRU).

---

## 17) Builder – Émission d’un reçu de prêt
Objectif
- Construire pas à pas un reçu (texte/HTML/JSON) avec sections optionnelles (logo, détail des pénalités, QR code).

Tâches
- Définir un Builder abstrait et des builders concrets.
- Un Director orchestre l’ordre de construction (entête, corps, pied).
- Autoriser l’assemblage partiel (sections manquantes).

Contraintes
- Le client ne manipule pas directement la représentation finale pendant la construction.

Critères de réussite
- Changer de builder change le format sans toucher au Director.

Bonus
- Ajout d’un builder “Markdown”.

---

## 18) Prototype – Duplication de profils de paramétrage
Objectif
- Cloner des profils de bibliothèque (règles de prêt, seuils d’amende) pour créer rapidement des variantes.

Tâches
- Définir des prototypes modifiables et un registre.
- Gérer copie profonde de structures imbriquées (listes de règles).

Contraintes
- La modification d’un clone n’impacte pas le prototype.

Critères de réussite
- Création efficace de variantes locales pour des bibliothèques “en réseau”.

Bonus
- Sérialiser/désérialiser le registre de prototypes.

---

Conseils généraux d’implémentation
- Séparez “interface” et “implémentation”; privilégiez l’injection de dépendances.
- Écrivez au moins un test d’acceptation par exercice (scénario utilisateur).
- Documentez les classes (docstrings) et fournissez des diagrammes simples au besoin.

Livrables attendus par exercice
- Un court README.md décrivant le design choisi (classes, collaborations).
- Le code Python des classes et des tests.
- Un ou deux cas de test d’acceptation démontrant le pattern en situation réelle de bibliothèque.