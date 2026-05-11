# Conventions de développement

Cette page présente les conventions utilisées dans le projet afin de conserver un code homogène et maintenable.

## Langue
* code, classes, méthodes et propriétés : anglais
* Interface utilisateur : français, avec possibilité d'internationalisation future
* commentaires techniques dans le code : anglais

## PHP
Bonnes pratiques : 
* utiliser le typage strict lorsque possible
* typer les propriétés, arguments et retours
* garder les controllers légers
* placer la logique métier dans des services
* utiliser les repositories pour les requêtes spécifiques
* éviter la duplication
* nommer clairement les méthodes.

## Accolades
Les blocs conditionnels utilisent toujours des accolades, même pour une seule instruction.

<img width="580" height="89" alt="Capture d&#39;écran 2026-05-11 174128" src="https://github.com/user-attachments/assets/c6f6d0c6-5641-406b-b8ef-2dc1e949c05a" />

## Symfony
Conventions : 
* utiliser les attributs PHP pour les routes
* nommer clairement les routes
* regrouper les templates par domaine fonctionnel
* utiliser les FormType pour les formulaires
* utiliser le Validator Symfony pour les contraintes
* protéger les routes sensibles

## Doctrine
Conventions : 
* utiliser des entités explicites
* éviter les champs ambigus
* ajouter les relations nécessaires sans surcharger le modèle
* préférer la désactivation à la suppression pour les référentiels
* créer des migrations lisibles

## Twig
Conventions : 
* éviter trop de logique dans les templates
* utiliser des partials pour les blocs réutilisables
* utiliser des macros pour les composants simples
* garder les noms de fichiers explicites

## SCSS
Conventions : 
* organiser les styles par responsabilité
* utiliser des variables
* éviter les valeurs magiques répétées
* créer des composants réutilisables
* limiter la spécificité excessive
* garder une nomenclature de classes cohérente

## Git
Bonnes pratiques : 
* commits courts et explicites
* une fonctionnalité par branche si possible
* messages de commit compréhensibles
* éviter de mélanger refactor et fonctionnalité dans le même commit
* vérifier les tests avant de pousser
