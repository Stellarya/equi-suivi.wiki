# Choix techniques

Cette page explique les principaux choix techniques du projet.

## Pourquoi Symfony ?
Symfony est un framework PHP robuste, structuré et adapté aux applications métier.
Il apporte : 
* une architecture claire
* un écosystème mature
* un système de sécurité solide
* Doctrine ORM
* le composant Form
* le Validator
* une bonne testabilité
* une structure professionnelle adaptée à un projet portfolio

## Pourquoi PostgreSQL ?
PostgreSQL est utilisé comme base relationnelle principale.
Il convient bien au projet car les données sont structurés et fortement relationnelles : 
* utilisateurs
* chevaux
* référentiels
* soins
* compétitions
* protocoles
* matériel

## Pourquoi Twig ?
Twig permet de construire rapidement des vues serveur propres et maintenables.
Pour ce projet, Twig est pertinent car : 
* l'application est majoritairement orienté CRUD et suivi métier
* le rendu serveur simplifie le développement inital
* les templates sont lisibles
* l'intégration avec Symfony est native

## Pourquoi EasyAdmin ?
EasyAdmin est utilisé pour l'administration des référentiels.
Cela permet de : 
* générer rapidement des interfaces CRUD
* éviter de développer manuellement toutes les pages d'administration
* concentrer le développement spécifique sur les fonctionnalités utilisateur
* garder un back-office propre

## Pourquoi SCSS ?
SCSS permet de structurer le style plus proprement que du CSS brut.
Avantages : 
* variables
* fichiers partiels
* mixins
* meilleures organisation
* composants maintenables
* cohérence graphique

## Pourquoi PHPUnit ?
PHPUnit permet de tester les comportements importants du projet.
Il sécurise : 
* les controllers
* les services
* les règles métier
* les droits d'accès
* les formulaires
* les évolutions futures