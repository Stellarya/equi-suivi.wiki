# Architecture technique

Equi-Suivi suit une architecture Symfony classique, avec une séparation claire entre les responsabilités.

## Vue globale
L'application repose sur plusieurs couches : 

<img width="572" height="405" alt="Capture d&#39;écran 2026-05-11 150235" src="https://github.com/user-attachments/assets/d1ff2a41-b5da-4365-81e5-10902b6ea5bd" />


## Principes d'architecture
Le projet cherche à respecter plusieurs principes : 
* contrôleurs légers ;
* logique métier placée dans des services ;
* entités Doctrine responsables de la structure des données ;
* repositories utilisés pour les requêtes spécifiques ;
* templates Twig dédiés à l'affichage ;
* SCSS organisé par composants et variables ;
* tests pour sécuriser les comportements importants

## Controllers
<img width="572" height="405" alt="Capture d&#39;écran 2026-05-11 150235" src="https://github.com/user-attachments/assets/19b24752-4c1c-4e30-9fd2-6c6d7f97fb5c" />

Les controllers ont pour rôle de : 
* recevoir la requête HTTP ;
* vérifier les droits d'accès ;
* appeler les services nécessaires ;
* préparer les données pour la vue ;
* retourner une réponse HTTP.

Ils ne doivent pas contenir de logique métier complexe.
Exemple de responsabilité correcte pour un controller : 
<img width="569" height="204" alt="Capture d&#39;écran 2026-05-11 150221" src="https://github.com/user-attachments/assets/aaec317e-ac09-4e35-973f-fb569f4a93c4" />

## Services
Les services portent la logique métier.
Ils peuvent gérer : 
* la création d'un cheval ;
* la modification d'un statut ;
* la préparation de données pour une vue ;
* l'application de règles métier ;
* la génération d'un fichier ;
* l'analyse ou la transformation de données.

Exemple de logique métier placée dans un service : 

<img width="715" height="335" alt="Capture d&#39;écran 2026-05-11 150551" src="https://github.com/user-attachments/assets/8746eb4a-c978-4c52-9e5f-5401879c84be" />

## Entities
Les entités représentent les objets métier persistés en base.
Exemples : 
* Horse ;
* Breed ;
* Discipline ;
* HorseStatus ;
* Protocol ;
* ProtocolStep ;
* Competition ;
* Care ;
* Equipment ;
* User.

## Repositories
Les repositories sont utilisés pour centraliser les requêtes spécifiques.
Exemples : 
* récupérer uniquement les chevaux actifs ;
* trier les référentiels actifs par ordre d'affichage ;
* rechercher les compétitions d'un cheval ;
* récupérer les prochains soins prévus.

## Templates Twig
Twig est utilisé pour générer les pages HTML.
L'organisation recommandée : 

<img width="587" height="269" alt="Capture d&#39;écran 2026-05-11 150933" src="https://github.com/user-attachments/assets/1a635c93-87e6-4de4-be98-947f9f56dd5a" />

## Macros Twig
Les macros permettent de mutualiser certains composants réutilisables.
Exemples : 
* bouton d'ouverture de modal ;
* badge ;
* carte d'information ;
* bouton d'action ;
* icône avec libellé.

## Assets front-end
Les assets sont gérés avec Webpack Encore.
Organisation possible : 

<img width="585" height="314" alt="Capture d&#39;écran 2026-05-11 151138" src="https://github.com/user-attachments/assets/e9cf2bb1-4c87-4f48-8a45-46b8c2a219f8" />

## Design system
Le projet utilise une approche design system avec : 
* variables de couleurs ;
* variables typographiques ;
* composants réutilisables ;
* classes d'espacement ;
* badges ;
* cartes ;
* boutons ;
* modales ;
* layouts communs.

L'objectif est de garder une interface cohérente, maintenable et agréable à faire évoluer.