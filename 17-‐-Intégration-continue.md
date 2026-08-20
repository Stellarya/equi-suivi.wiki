# Intégration continue et qualité

## Pourquoi ce dispositif

Le projet est mené seule : ni revue de code par un pair, ni recette par un tiers. Les deux garde-fous qui, en entreprise, empêchent une régression d'atteindre la production sont absents.

Le pipeline tient le rôle du second. Il ne remplace pas le premier — il ne dira jamais qu'une conception est discutable — mais il garantit ce qu'un relecteur vérifie avant même de lire : que le projet s'installe, que les assets compilent, que les conventions sont respectées, et que les tests passent.

Il a été mis en place tôt, sur une branche dédiée (`feat/ci_cd`, pull request n° 13), avant l'essentiel des développements métier.

## Déclenchement

Sur les pull requests vers la branche principale et sur les intégrations dans celle-ci.

**Limite actuelle** : un `push` sur une branche de fonctionnalité ne déclenche rien tant qu'aucune pull request n'est ouverte. La vérification intervient donc à l'intégration, pas en continu.

## Étapes

Job unique, `tests-and-quality`, sur `ubuntu-latest`.

### Environnement

| Étape | Détail |
|---|---|
| Service PostgreSQL | `postgres:16-alpine`, avec sonde de disponibilité |
| PHP | 8.2, extensions `mbstring`, `xml`, `ctype`, `iconv`, `intl`, `pdo_pgsql` |
| Cache Composer | Indexé sur `composer.lock` |
| Dépendances PHP | `composer install --prefer-dist --no-progress --no-scripts` |
| Fichier `.env` | Généré à la volée pour l'environnement de test |
| Node.js | Version 20, cache npm |
| Dépendances front | `npm ci` |

Le service PostgreSQL est démarré dans le job plutôt que simulé : les tests touchant la persistance s'exécutent sur un vrai moteur, avec le schéma créé par les migrations.

### Vérifications

| Étape | Commande | Bloquante |
|---|---|---|
| Compilation des assets | `npm run build` | **Oui** |
| Lint JavaScript | `npm run lint:js` | **Oui** |
| Lint SCSS | `npm run lint:scss` | **Oui** |
| Style PHP | `php-cs-fixer fix --dry-run --diff` | Non |
| Analyse statique | `phpstan analyse src --level=5` | Non |
| Tests | `phpunit` | **Oui** |

> **Limite assumée.** Les étapes de style et d'analyse statique portent `continue-on-error: true` : elles s'exécutent et leur sortie est consultable, mais ne font jamais échouer le pipeline. C'était un choix de démarrage — le niveau 5 sur une base existante aurait bloqué toute intégration pendant plusieurs jours. Le résultat est ambigu : le pipeline affiche une vérification qui n'en est pas une. Correction retenue : retirer l'option, quitte à abaisser le niveau de PHPStan à une valeur effectivement tenue. Un niveau modeste réellement bloquant vaut mieux qu'un niveau affiché mais neutralisé.

## Règle de fusion

Aucune fusion vers la branche principale sans pipeline vert.

## Périmètre des tests

83 méthodes réparties sur 15 fichiers.

| Répertoire | Fichiers | Tests | Ce qui est couvert |
|---|---|---|---|
| `tests/Service/` | 9 | 54 | Règles métier, autorisations, contrat du parseur, quota |
| `tests/Controller/` | 6 | 29 | Parcours, accès aux pages, redirections |

Les tests d'analyse s'appuient sur `FakeProtocolAnalyzer` : la chaîne complète est rejouable **sans appel réseau ni consommation de quota**. C'est ce qui rend la suite exécutable en intégration continue, où aucune clé d'API n'est disponible.

## Reproduire les vérifications en local

```bash
vendor/bin/phpunit
vendor/bin/phpunit --testdox      # sortie lisible, un cas par ligne
vendor/bin/phpstan analyse src --level=5
vendor/bin/php-cs-fixer fix --dry-run --diff
npm run lint:js
npm run lint:scss
npm run build
```

## Ce que le dispositif ne couvre pas

- **Pas de mesure de couverture** (`coverage: none`).
- **Pas de test de la couche de présentation** : les gabarits Twig ne sont vérifiés qu'indirectement.
- **Pas de contrôle d'accessibilité automatisé** : l'audit est conduit manuellement.
- **Pas de déploiement** : le pipeline vérifie, il ne livre pas. Le nom du workflow est en avance sur son contenu.
- **Aucun test sur données réelles.** Les jeux d'essai sont synthétiques, ce qui a une conséquence documentée : `testAnalyzeExtractsJudgeDeclaredTotals` passe alors que l'extraction ne fonctionne pas sur les protocoles Club réels. Un test vert garantit que le code fait ce qui était prévu, pas que ce qui était prévu correspond à la réalité. C'est la complémentarité entre la suite de tests et la mesure décrite dans « Fiabilité et limites connues ».
