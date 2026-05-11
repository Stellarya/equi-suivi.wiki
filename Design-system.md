# Design system

Equi-Suivi intègre progressivement un design system afin de garantir une interface cohérente, maintenable et agréable à utiliser.

## Objectifs
Le design system vise à : 
* uniformiser les composanst
* faciliter les évolutions graphiques
* limiter les duplications CSS
* rendre l'interface plus professionnelle
* améliorer la lisibilité
* conserver une cohérence entre les pages

## Principes visuels
L'interface cherche à être : 
* claire
* douce
* lisible
* structurée
* adaptée à une application de suivi
* plus professionnelle qu'un simple CRUD brut

## SCSS
Les styles sont organisés en SCSS pour bénéficier : 
* des variables
* des fichiers partiels
* des mixins
* d'une meilleure organisation par composants
* d'une maintenance plus simple

Organisation possible : 

<img width="587" height="515" alt="Capture d&#39;écran 2026-05-11 170525" src="https://github.com/user-attachments/assets/b9c23d24-05a6-4aff-9189-d0b3abffcfde" />

## Composants réutilisables
Composants prévus ou en cours : 
* boutons
* cartes
* badges
* modales
* blocs d'informations
* avatars
* listes
* formulaires
* messages d'état
* sidebar

## Badges de statut
Les badges permettent d'afficher une information importante.
Exemples : 
* cheval actif
* cheval retraité
* cheval vendu
* soin à venir
* compétition passée
* donnée archivée

Un badge doit être : 
* lisible
* court
* visuellement distinct
* cohérent avec les couleurs du design system

## Accessibilité
Même si le projet est personnel, l'accessibilité doit rester une préoccupation.
Point d'attention : 
* contraste suffisant
* taille de police lisible
* textes alternatifs sur les images
* boutons explicites
* focus visibles
* icônes accompagnées d'un texte ou d'un label accessible
