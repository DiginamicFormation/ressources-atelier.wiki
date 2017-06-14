Durée: 1 journée

**Déroulement:**
* Présentation des sujets 
  * vision globale
  * architecture fonctionnelle
  * architecture technique
* Formation des groupes / sujets
* Mise en place des outils de la méthodologie SCRUM
* Mise en place des environnements de développement
* Conception du modèle métier

## Rôles et formations des groupes

Les Formateurs jouent le rôle de Product Owner et Backup des Scrum Masters

* Formation des équipes (3 groupes de 4)
  * Groupe A: Quentin, Pierre, Warsama, Mounzer
  * Groupe B: Franc, Jean-Gabriel, Guillaume, Abdelmoutaleb
  * Groupe C: Mustapha, Benjamin, Marc, Estelle
* Identification du Scrum Master
  * Source : https://www.unow.fr/blog/gestion-de-projet-agilite/role-scrum-master-4-points
  * Garant du cadre méthodologique Scrum
    * Veille au bon déroulement des réunions
    * Veille au respect du processus (du done)
    * Vérification des issues
    * Vérification de l’application en intégration
    * Fait un rappel si jenkins est KO et s'il n'y a pas de réaction de l’équipe
    * Vérification que pas de déviation Sonar
  * Coach
    * Ne décide pas du rôle chacun
    * Aide son équipe dans la recherche de solution
    * Est au même niveau hiérarchique
  * Compétences humaines
  * Rôle analogue à celui d'un maître de jeu

## Mise en place des outils de la méthodologie SCRUM

A partir de cette phase, tout se déroule en équipe

**1. Création du backlog produit**
* Prise de connaissance des fonctionnalités à développer
* Suggestion de nouvelles fonctionnalités
* Mettre sur des post-it les US

Attention à l'issue de cette première phase, on doit avoir la liste exhaustive des fonctionnalités ou User Stories (US)

**2. Planning Poker**
* Lecture de la fonctionnalité
* Énoncé à l’oral le travail que ça représente (front/back, bdd, …)
* Chiffrage à reporter sur le post-it de l’US

Attention à l'issue de cette seconde phase Toutes les US doivent être chiffrées

**3. Priorisation**

3 niveaux :
* Priorité 1 : Indispensable
* Priorité 2 : Souhaitable avec forte valeur métier
* Priorité 3 : c’est bien

Attention à l'issue de cette troisième phase Toutes les US sont réorganisées sur le Scrum Board

**4. Sprint Planning**

* Choix des US du Sprint 1
* Définition du Done:
  * Conception
    * Liste des briques applicatives (composants techniques)
    * Liste des API REST
  * Code Fait
  * Tests unitaires Java fait
  * Sonar OK
  * Déploiement intégration OK
  * Label Github Fait

**5. Création des boards**

* Backlog Produit
* Suivi du Sprint
  * A FAIRE
  * EN CONCEPTION
  * EN COURS
  * EN REVUE
  * FAIT
* Burndown Chart

## Partie Technique

**1. Conception Technique des apps**

Définition du modèle métier
 
**2. Workflow Git/Github**

Unique branche master (désactiver le rebase lors du pull)
Synchronisation quotidienne

Gestion des issues
* 1 issue par User Story
* Titre : USXXX001 - Commande où XXX c’est le trigramme de l’application.
* Le commit doit contenir l’identifiant de l’issue et le titre


**3. Installation du socle de développement**

Socle de développement 
Applications Spring et Angular séparées : 
* dépôt unique, 
* répartition par répertoire