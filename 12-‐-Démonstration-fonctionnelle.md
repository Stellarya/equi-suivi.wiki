# Démonstration fonctionnelle

Cette page peut servir à guider un recruteur ou un développeur qui souhaite comprendre rapidement ce que montre le projet.

## Parcours 1 - Consulter ses chevaux
Objectif : montrer la partie utilisateur
Etapes : 
1. se connecter
2. accéder à la section `Mes chevaux`
3. visualiser la liste des chevaux
4. ouvrir une fiche cheval
5. consulter les informations détaillées

Ce parcours montre : 
* le routing Symfony
* l'affichage Twig
* la récupération de données Doctrine
* le design des cartes
* les composants réutilisables

## Parcours 2 - Créer ou modifier un cheval
Objectif : montrer la gestion métier.
Etapes : 
1. accéder au formulaire de création
2. saisir les informations
3. envoyer le formulaire
4. vérifier la création
5. modifier le statut
6. vérifier l'affichage du badge

Ce parcours montre : 
* les FormType Symfony
* la validation
* la persistance Doctrine
* la gestion des statuts
* les tests fonctionnels associés

## Parcours 3 - Administrer les référentiels
Objectif : montrer le back-office
Etapes : 
1. se connecter en administrateur
2. accéder à `/admin`
3. consulter les races
4. ajouter une discipline
5. désactiver une valeur de référence

Ce parcours montre : 
* EasyAdmin
* les rôles
* la sécurité
* la gestion des tables de référence

## Parcours 4 - Préparer le suivi sportif
Objectif : montrer la vision métier à venir
Etapes prévues : 
1. créer une discipline
2. créer un protocole
3. ajouter des étapes
4. associer un protocole à une compétition
5. enregistrer un résultat

Ce parcours montrera : 
* la modélisation métier
* les relations Doctrine
* la gestion d'historique
* l'évolution vers des statistiques