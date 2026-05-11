# Tests

Les tests permettent de sécuriser les fonctionnalités existantes et de limiter les régressions lors des évolutions.

## Objectifs des tests
Les tests du projet visent à vérifier : 
* l'accès aux pages importantes*
* le bon comportement des controllers
* les redirections attendues
* les restrictions d'accès
* la création, modification et suppression de données
* les règles métier importantes
* la stabilité des formulaires

## Types de tests
Le projet peut contenir plusieurs types de tests.

### Tests unitaires
Il testent une classe ou une méthode isolée.
Exemples : 
* tester une méthode de service
* vérifier une règle de calcul
* contrôler une transformation de donnée

### Tests fonctionnels
Ils testent une fonctionnalité du point de vue HTTP.
Exemples : 
* une page répond avec un code 200
* un utilisateur non connecté est redirigé
* un formulaire valide crée bien une entité
* une page détail affiche les informations attendues

### Tests de sécurité
Ils permettent de vérifier que les droits sont correctement appliqués.
Exemples : 
* un utilisateur anonyme ne peux pas accéder à une page protégée
* un utilisateur classique ne peut pas accéder à l'administration
* un utilisateur ne peut pas modifier les données d'un autre utilisateur

## Lancer les tests
`php bin/phpunit`

Lancer un fichier de test spécifique : 
`php bin/phpunit tests/Controller/HorseControllerTest.php`

## Bonnes pratiques appliquées : 
* tester les comportements métier importants
* ne pas tester uniquement les détails d'implémentation
* garder des tests lisibles
* nommer clairement les méthodes de test
* isoler les cas critiques
* ajouter des tests à chaque nouvelle fonctionnalités structurante

## Exemple de stratégie de test pour HorseController
Cas à tester : 
* la liste des chevaux est accessible à un utilisateur connecté
* la liste n'est pas accessible à un utilisateur anonyme
* la création d'un cheval fonctionne avec des données valides
* le statut actif est appliqué par défaut à la création
* la modification permet de changer le statut
* la fiche cheval affiche le badge correspondant au statut
* la suppression ou l'archivage respecte les droits utilisateurs