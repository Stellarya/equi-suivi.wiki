# Modèle de données

Cette page présente une vision fonctionnelle du modèle de données prévu pour Equi-Suivi.

## Vue d'ensemble
Le modèle de données est centré autour du cheval.

<img width="587" height="248" alt="Capture d&#39;écran 2026-05-11 151529" src="https://github.com/user-attachments/assets/f3164007-5caa-4aba-879a-d068428a5853" />

## User
L'entité `User` représente un utilisateur de l'application.
Champs possibles : 
* id
* email
* password
* roles
* createdAt
* updatedAt

Relations : 
* un utilisateur peut posséder plusieurs chevaux
* un utilisateur peut avoir un rôle d'administration

## Horse
L'entité `Horse` représente un cheval suivi dans l'application.
Champs possibles : 
* id
* name
* birthDate
* photoFilename
* sex
* coat
* breed
* status
* owner
* riders

Relations : 
* un cheval appartient à un utilisateur
* un cheval peut avoir une race
* un cheval possède un statut
* un cheval peut avoir plusieurs soins
* un cheval peut avoir plusieurs compétitions
* un cheval peut être associé à du matériel.

## Breed
L'entité `Breed` représente une race de cheval.
Elle peut utiliser un trait commun pour les tables de référence.
Champs possibles : 
* id
* libelle
* mnemonique
* estActif

## Coat
L'entité `Coat` représente une robe de cheval.
Elle peut utiliser un trait commun pour les tables de référence.
Champs possibles : 
* id
* libelle
* mnemonique
* estActif

## Discipline
L'entité `Discipline` représente une discipline équestre.
Champ possibles : 
* id
* libelle
* mnemonique
* estActif

## Protocol
L'entité `Protocol` représente un protocole ou une reprise
Champs possibles : 
* id
* name
* discipline
* level
* description
* isActive

Relations : 
* un protocole appartient à une discipline
* un protocole contient plusieurs étapes

## ProtocolStep
L'entité `ProtocolStep` représente une étape d'un protocole.
Champs possibles : 
* id
* protocol
* orderNumber
* movementLabel
* description
* coefficient
* judgeCriteria
* startMarker
* endMarker
* pathData

Le champ `pathData` pourrait permettre plus tard de stocker des informations de trajectoire pour afficher l'étape sur un carré de dressage.

## Competition
L'entité `Competition` représente une sortie en concours.
Champs possibles : 
* id
* horse
* date
* location
* discipline
* testName
* protocol
* score
* ranking
* comment

## Care
L'entité `Care` représente un soin ou un rendez-vous de suivi.
Champs possibles : 
* id
* horse
* careType
* date
* practitionerName
* description
* nextDueDate
* documentFilename

## Equipment
L'entité `Equipment` représente un équipement.
Champs possibles : 
* id
* horse
* type
* brand
* model
* size
* purchaseDate
* condition
* comment

## Tables de référence
Plusieurs entités peuvent utiliser une structure commune : 
* mnémonique
* estActif

Cela permet de gérer des listes administrables, triées et activables/désactivables.
Exemples :
* Breed
* Discipline
* HorseStatus
* CareType
* EquipmentType
* CompetitionLevel