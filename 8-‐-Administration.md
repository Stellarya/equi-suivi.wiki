# Administration

l'administration permet de gérer les données de référence utilisées dans l'application.
Elle repose sur EasyAdmin.

## Objectifs
L'espace d'administration permet de : 
* gérer les référentiels
* ajouter ou désactiver des valeurs
* contrôler les listes utilisées dans les formulaires
* éviter les valeurs codées en dur
* préparer l'application à évoluer proprement

## Accès
L'administration est accessible via : `/admin`

Elle est réservée aux utilisateurs possédant le rôle : `ROLE_ADMIN`

## Référentiels administrables
Exemples de référentiels : 
* races
* statuts de chevaux
* disciplines
* niveaux
* types de soins
* types de matériel
* catégories de concours
* étapes de protocole

## Structure commune des référentiels
Plusieurs tables de référence partagent une structure commune : 
* `mnemonique `: code technique ou identifiant lisible
* `estActif `: permet de masquer une valeur sans la supprimer

Cette structure permet : 
* de trier les listes
* de désactiver une valeur obsolète
* de garder l'historique des données
* de maintenir une cohérence fonctionnelle

## Pourquoi ne pas supprimer directement ?
Dans une application de suivi, il est souvent préférable de désactiver une valeur plutôt que de la supprimer.
Exemple : 
* une race est utilisée par un cheval existant
* un statut est utilisé dans l'historique
* un type de soin est lié à un ancien rendez-vous

La suppression pourrait casser l'historique ou rendre certaines données incohérentes.
