# Installation locale

Cette page décrit les étapes nécessaires pour installer et lancer le projet Equi-Suivi en local.

## Prérequis
Avant de lancer le projet, il faut disposer de : 
* PHP compatible avec la version Symfony utilisée
* Composer
* Symfony CLI
* PostgreSQL
* Node.js
* npm
* Git

Outils recommandés : 
* PHPStorm ou VSCode
* DBeaver pour consulter la base PostgreSQL
* un terminal compatible avec les commandes Symfony et Composer

## Cloner le projet
`git clone git@github.com:Stellarya/equi-suivi.git`

`cd equi-suivi`

## Installer les dépendances PHP
`composer install`

## Installer les dépendances front-end
`npm install`

## Configurer l'environnement
Créer ou adapter le fichier `.env.local` .

> `APP_ENV=dev`
> `APP_SECRET=change_me`
> `DATABASE_URL="postgresql://postgres:password@127.0.0.1:5432/equi_suivi?serverVersion=17&charset=utf8"`

Les valeurs doivent être adaptées selon la configuration locale de PostgreSQL.

## Créer la base de données
`php bin/console doctrine:database:create`

## Exécuter les migrations
`php bin/console doctrine:migrations:migration`

## Charger les fixtures si disponibles
`php bin/console doctrine:fixtures:load`

## Compiler les assets
En développement : 
`npm run dev`

En mode watch
`npm run watch`

## Lancer le serveur Symfony
`symfony serve`
L'application est ensuite disponible dans le navigateur à l'adresse indiquée par Symfony CLI.

## Accès à l'administration
L'administration est accessible via:
`/admin`
L'accès nécessite un utilisateur possédant le rôle `ROLE_ADMIN`

## Commandes utiles
Créer une entité
`php bin/console make:entity`

Créer un controller : 
`php bin/console make:controller`

Créer un formulaire : 
`php bin/console make:form`

Créer une migration : 
`php bin/console make:migration`

Exécuter les migrations : 
`php bin/console doctrine:migrations:migrate`

Lancer les tests : 
`php bin/phpunit`

Vider le cache : 
`php bin/console cache:clear`

Voir les routes : 
`php bin/console debug:router`

Voir les services : 
`php bin/console debug:container`