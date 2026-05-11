# Roadmap

Cette roadmap présente les grandes étapes envisagées pour le développement d'Equi-Suivi.

## Etape 1 - Socle technique
Objectif : disposer d'une base Symfony propre et stable.
Tâches : 
* configuration Symfony
* connexion PostgreSQL
* configuration Doctrine
* installation EasyAdmin
* mise en place de Webpack Encore
* configuration SCSS
* mise en place de l'authentification
* création d'un utilisateur administrateur
* premiers tests fonctionnels

## Etape 2 - Référentiels d'administration
Objectif : construire les données de référence.
Tâches : 
* CRUD des races
* CRUD des statuts de chevaux
* CRUD des disciplines
* CRUD des niveaux
* CRUD des types de soins
* CRUD des types de matériel
* factorisation avec un trait ou des composants communs

## Etape 3 - Gestion des chevaux
Objectif : permettre à l'utilisateur de gérer ses chevaux.
Tâches : 
* création d'un cheval
* modification d'un cheval
* affichage de la liste des chevaux
* fiche détaillée
* upload de photo
* statut actif par défaut
* changement de statut à la modification
* badge visuel selon le statut
* tests associés

## Etape 4 - Suivi sanitaire
Objectif : suivre les soins et rendez-vous.
Tâches : 
* création des types de soins
* ajout d'un soin à un cheval
* historique des soins
* prochain rendez-vous
* documents associés
* rappels visuels

## Etape 5 - Suivi sportif
Objectif : suivre les disciplines, entraînements et compétitions.
Tâches : 
* gestion des disciplines
* gestion des niveaux
* création des compétitions
* saisie des résultats
* association cheval/discipline/épreuve
* historique sportif
* statistiques de progression

## Etape 6 - Protocole de dressage
Objectif : structurer les reprises et protocoles.
Tâches : 
* CRUD des protocoles
* CRUD des étapes
* ordre des étapes
* coefficients
* critères de notation
* association aux compétitions
* affichage lisible d'un protocole

## Etape 7 - Visualisation interactive
Objectif : aider à comprendre les reprises de dressage.
Tâches : 
* représentation d'un carré de dressage
* affichage des lettres
* trajectoires simples
* infobulles au survol
* association étape/trajectoire
* amélioration progressive de l'interactivité

## Etape 8 - Import et analyse de documents
Objectif : faciliter la saisie à partir de documents existants
Tâches envisagées : 
* upload de photo ou PDF
* extraction des informations principales
* pré-remplissage d'un formulaire
* validation manuelle par l'utilisateur
* conservation du document original

## Etape 9 - Statistiques
Objectif : visualiser la progression
Exemples : 
* évolution des notes
* historique des classements
* répartition des disciplines
* fréquence des soins
* progression par cheval
* comparaison entre compétitions