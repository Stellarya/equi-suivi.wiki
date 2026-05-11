# Sécurité

La sécurité est un point essentiel du projet, même pour une application personnelle.

## Authentification
L'application utilise le système de sécurité Symfony.
Fonctionnalités attendues : 
* connexion
* déconnexion
* protection des pages privées
* restriction de l'administration
* gestion des rôles

## Rôles
Exemples de rôles
* `ROLE_USER` : utilisateur connecté
* `ROLE_ADMIN` : administrateur pouvant accéder aux CRUD d'administration
* `ROLE_ECURIE` : utilisateur spécifique pouvant gérer une écurie

## Contrôle d'accès
Les pages sensibles doivent être protégées.
Exemples : 
* `/admin `réservé aux administrateurs
* `/horses` réservé aux utilisateurs connectés
* modification d'un cheval limitée à son propriétaire
* suppression ou archivage contrôlé

## Protection des données utilisateur
Un utilisateur ne doit pas pouvoir accéder aux données d'un autre utilisateur.
Cela implique : 
* filtrer les requêtes par utilisateur connecté
* vérifier les droits avant modification
* éviter d'exposer des identifiants exploitables sans contrôle
* tester les cas d'accès non autorisés

## Upload de fichiers
Certaines fonctionnalités peuvent nécessiter l'upload de fichiers.
Exemples : 
* photo d'un cheval
* document vétérinaire
* protocole de concours
* facture de matériel

Points à sécuriser : 
* extension autorisée
* type MIME
* taille maximale
* nom de fichier généré côté serveur
* répertoire de stockage contrôlé
* absence d'exécution de fichier uploadé

## Validation des formulaires
Les formulaires doivent utiliser : 
* les contraintes Symfony Validator
* des types de champs adaptés
* une validation côté serveur
* des messages d'erreur compréhensibles