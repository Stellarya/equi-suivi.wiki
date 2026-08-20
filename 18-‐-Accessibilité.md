# Accessibilité

> 【Canevas. Les sections « Résultats » et « Écarts » se remplissent après l'audit. Le reste est rédigé.】

## Objectif

Rendre l'application utilisable par une personne naviguant au clavier, utilisant un lecteur d'écran, ou percevant mal les contrastes. L'application est utilisée en écurie, dans des conditions de luminosité variables et parfois avec des gants — des contraintes qui rejoignent celles de l'accessibilité au sens strict.

## Référentiels

- **RGAA 4.1** — Référentiel Général d'Amélioration de l'Accessibilité
- **WCAG 2.1**, niveau **AA**

Le niveau AA est retenu comme cible : c'est le niveau exigé par la réglementation française pour les services publics, et le seuil au-delà duquel les contraintes deviennent difficilement compatibles avec une interface dense.

## Critères suivis

| Domaine | Ce qui est vérifié |
|---|---|
| Contrastes | Rapport minimal de 4,5:1 pour le texte courant, 3:1 pour le texte large et les éléments d'interface |
| Formulaires | Chaque champ possède une étiquette associée ; les erreurs sont annoncées et liées au champ concerné |
| Navigation clavier | Tous les parcours sont réalisables sans souris ; l'ordre de tabulation suit l'ordre de lecture |
| Focus | L'élément actif est visible en permanence |
| Composants dynamiques | Modales et blocs dépliables portent les rôles et attributs ARIA appropriés ; le focus est géré à l'ouverture et à la fermeture |
| Images | Texte alternatif pertinent, ou alternative vide pour les images décoratives |
| Structure | Hiérarchie de titres cohérente, sans niveau sauté ; langue du document déclarée |
| Tableaux | En-têtes associés aux cellules |

## Méthode d'audit

**Automatisé** : 【outil】 sur quatre pages représentatives — connexion, tableau de bord, fiche cheval, liste des protocoles. Ces quatre pages couvrent les types d'interface de l'application : formulaire simple, agrégation de cartes, contenu dense avec images, et tableau à nombreuses colonnes avec modale.

**Manuel** : parcours d'ajout d'un protocole intégralement au clavier, vérification de l'ordre de tabulation, de la visibilité du focus, de la fermeture de la modale par Échap et de la restitution du focus à l'élément d'origine.

L'audit automatisé ne suffit pas : il détecte l'absence d'un attribut, pas la pertinence d'un texte alternatif ni la cohérence d'un ordre de tabulation. Les deux approches sont complémentaires.

## Résultats

| Page | Avant | Après |
|---|---|---|
| Connexion | 【】 | 【】 |
| Tableau de bord | 【】 | 【】 |
| Fiche cheval | 【】 | 【】 |
| Liste des protocoles | 【】 | 【】 |

Rapports complets, datés, conservés dans le dossier d'audit du projet.

## Écarts corrigés

【Liste des corrections réellement apportées.】

## Écarts assumés

【Ce qui reste non conforme et pourquoi. Section à ne pas supprimer, même courte.】

## Dans la démarche de conception

L'accessibilité a été traitée comme une passe distincte sur ce projet, après le développement des interfaces. C'est efficace pour rattraper l'existant, mais coûteux : certaines corrections auraient été gratuites si elles avaient été prises en compte au maquettage — le choix des couleurs de la charte, en particulier, conditionne les contrastes de toute l'application.

Les contrastes et la taille des cibles interactives sont désormais vérifiés dès la maquette, avant tout développement.
