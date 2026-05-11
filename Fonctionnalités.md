# Fonctionnalités

Cette page présente les fonctionnalités prévues, en cours de développement ou déjà amorcées dans le projet Equi-Suivi.

## Gestion des chevaux
La gestion des chevaux est le coeur fonctionnel de l'application.
Chaque cheval peut être associé à différentes informations : 
* nom ;
* photo ;
* race ;
* sexe ;
* date de naissance ;
* statut ;
* informations administratives ;
* informations sportives ;
* historique de suivi.

## Statuts des chevaux
Un cheval peut avoir différents statuts au cours de sa vie, par exemple : 
* actif ;
* retraité ;
* vendu ;
* décédé ;
* en pause ;
* autre statut métier défini dans l'administration.

Ces statuts permettent d'adapter l'affichage et le suivi selon la situation réelle du cheval.
Exemple d'utilisation : 
* afficher un badge de statut sur la fiche cheval ;
* distinguer visuellement les chevaux actifs des chevaux archivés ;
* filtrer les listes selon les statuts.

## Liste des chevaux
La liste des chevaux permet d'avoir une vue synthétique de l'ensemble des chevaux suivis.
Elle peut contenir : 
* la photo du cheval ;
* son nom ;
* sa race ;
* son statut ;
* des informations rapides ;
* un accès à la fiche détaillée.
L'objectif est de proposer une interface claire, visuelle et rapide à consulter.

## Fiche détaillée d'un cheval
La fiche cheval centralise les informations principales d'un cheval.
Elle peut être organisée en plusieurs blocs : 
* identité ;
* informations générales ;
* informations sportives ;
* suivi sanitaire ;
* matériel associé ;
* historique de compétition ;
* notes personnelles.
Cette fiche est pensée comme un tableau de bord individuel.

## Administration des référentiels
L'application repose sur plusieurs référentiels administrables.
Exemples : 
* races
* disciplines ;
* niveaux ;
* statuts ;
* types de soins ;
* types de matériel ;
* étapes de protocole ;
* lettres de carrière ;
* catégories d'épreuves
Ces référentiels permettent d'éviter les valeurs saisies en dur et de garder une application évolutive.

### Gestion des disciplines
Les disciplines permettent de structurer les données sportives.
Exemples : 
* dressage ;
* saut d'obstacles ;
* concours complet ;
* équitation de travail ;
* travail à pied ;
* longe ;
* autre discipline personnlisée.
Chaque discipline pourra être liée à des niveaux, des protocoles ou des épreuves.

### Gestion des protocoles
Les protocoles sont particulièrement importants pour le dressage.
Un protocole peut contenir : 
* un nom ;
* une discipline ;
* un niveau ;
* une liste d'étapes ;
* des coefficients ;
* des critères de notation ;
* des commentaires ;
* une organisation dans l'ordre de passage.

### Etapes de protocole
Une étape de protocole représente une action demandée dans une reprise.
Exemples : 
* entrer au trot de travail ;
* arrêt, immobilité, salut ;
* cercle de 20 mètres ;
* transition au pas ;
* départ au galop ;
* diagonale ;
* doubler dans la largeur ;
* allongement ;
* cession ;
* serpentine.
A terme, chaque étape pourrait être associée à une représentation visuelle sur un carré de dressage

### Visualisation des reprises de dressage
Une évolution envisagée est de permettre l'affichage d'un carré de dressage interactif.
Principe : 
* l'utilisateur lit une étape du protocole ;
* au survol ou au clic, une infobulle s'affiche ;
* l'infobulle montre un schéma simplifié du carré ;
* la trajectoire correspondant à l'étape est affichée.
Cette fonctionnalité permettrait d'aider à la compréhension et à la mémorisation des reprises.

### Suivi des compétitions
Le suivi des compétitions pourra contenir : 
* date ;
* lieu ;
* cheval concerné ;
* discipline ;
* épreuve ;
* résultat ;
* classement ;
* note ;
* protocole associé ;
* remarques personnelles ;
* axes de travail après la compétition.

### Suivi des soins
Le suivi sanitaire pourra permettre de conserver l'historique des soins et rendez-vous.
Exemples : 
* vétérinaire ;
* ostéopathe ;
* dentiste ;
* maréchal-ferrant ;
* vermifuge ;
* vaccins ;
* traitements ponctuels ;
* suivi de blessure ;
* soins récurrents.

### Gestion du matériel
La gestion du matériel permettrait de suivre les équipements associés à un cheval ou à un cavalier.
Exemples : 
* selle ;
* filet ;
* mors ;
* protections ;
* couvertures ;
* tapis ;
* matériel de pansage ;
* matériel de concours.

Informations possibles : 
* type ;
* marque ;
* taille ;
* date d'achat ;
* état ;
* cheval associé ;
* notes d'entretien.

## Tableau de bord
Le tableau de bord est prévu pour offrir une vue synthétique.
Exemples de données affichables : 
* nombre de chevaux actifs ;
* prochains soins ;
* prochaines compétitions ;
* derniers résultats ;
* alertes ou rappels ;
* derniers éléments ajoutés.

## Authentification et espace utilisateur
L'application prévoit une séparation entre les données utilisateur.
Chaque utilisateur doit pouvoir gérer ses propres chevaux et ses propres données.
Fonctionnalités associées : 
* inscription ;
* connexion ;
* déconnexion ;
* gestion du compte ;
* restrictions d'accès ;
* rôles d'administration.