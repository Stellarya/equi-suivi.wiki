# Règles de gestion : barème de dressage

Formalisation des règles de notation implémentées dans l'application, issues du règlement de dressage de la Fédération Française d'Équitation.

## Vocabulaire

| Terme | Définition | Entité |
|---|---|---|
| Reprise | Enchaînement imposé de mouvements, propre à un niveau d'épreuve | `DressageTest` |
| Figure | Ligne notée du protocole | `ProtocolFigure` |
| Mouvement | Élément exécuté à l'intérieur d'une figure | `ProtocolMovement` |
| Protocole | Grille remplie par un juge pour un passage | `Protocol` |
| Note | Valeur attribuée à une figure sur un protocole | `ProtocolFigureScore` |
| Engagement | Participation d'un couple cavalier-cheval à une épreuve | `CompetitionEntry` |

## Structure d'une reprise

Une reprise est composée de figures, chacune rattachée à une **section** :

| Section | Constante | Ce qu'elle recouvre |
|---|---|---|
| Figure technique | `SECTION_TECHNICAL` | Chaque mouvement imposé de la reprise |
| Note d'ensemble | `SECTION_COLLECTIVE` | Allures, impulsion, soumission, position et emploi des aides |
| Note artistique | `SECTION_ARTISTIC` | Reprises libres en musique |

Chaque figure porte un **numéro** et un ordre d'affichage, un **coefficient** (décimal 4,2), une **note maximale**, un **libellé** et des **idées directrices**, et un **indicateur d'activité** permettant de la désactiver sans casser l'historique des protocoles déjà saisis.

**Toutes les reprises ne comportent pas les trois sections.** La numérotation repart à 1 dans chaque section : une ligne « 3 » n'est identifiable que rapportée à sa section.

**Conséquence de conception** : ajouter une reprise ne demande aucune modification de structure. On crée un `DressageTest` et ses `ProtocolFigure` depuis l'administration.

## Exemples de barèmes

| Reprise | Techniques | Notes d'ensemble | Notes artistiques | Total lignes |
|---|---|---|---|---|
| Grand Prix (référence internationale) | 22, coefficient 1 | 5, coefficients 1·1·2·2·2 | — | 27 |
| Club 2 Grand Prix | 22 | 5 | — | 27 |
| Club 2 Libre | 10 | — | 5 | 15 |

【Confirmer et compléter avec la requête ci-dessous, puis retirer cette note.】

```sql
SELECT dt.libelle AS reprise, pf.section,
       count(*)                            AS figures,
       sum(pf.max_points * pf.coefficient) AS points_max
FROM protocol_figure pf
JOIN dressage_test dt ON dt.id = pf.dressage_test_id
WHERE pf.est_actif
GROUP BY dt.libelle, pf.section
ORDER BY dt.libelle, pf.section;
```

## Positions de juge

| Constante | Valeur |
|---|---|
| `JUDGE_C` | Juge en C |
| `JUDGE_H` | Juge en H |

Une épreuve donne un protocole par juge, selon sa position sur la carrière.

> 【Le juge en B est possible en dressage mais absent de `JUDGE_POSITION_CHOICES`. À ajouter, ou à ne pas mentionner dans les documents qui accompagnent le projet.】

## Calcul du résultat d'un protocole

Implémenté dans `ProtocolAnalysisApplier::recalculate()`.

```
noteFinale  = note × coefficient
maxPoints   = Σ (noteMaximale × coefficient)   sur toutes les figures actives
totalPoints = Σ (note × coefficient)           sur toutes les figures notées
pourcentage = totalPoints / maxPoints × 100
```

**Exemple, Grand Prix** : 22 figures techniques en coefficient 1 (220 points) et 5 notes d'ensemble en coefficients 1, 1, 2, 2, 2 (80 points), soit 300 points maximum. Un protocole totalisant 200 points donne **66,667 %**.

## Précision et arrondis

| Donnée | Type | Précision | Motif |
|---|---|---|---|
| Note | décimal | 4,2 | Les notes se donnent au demi-point |
| Note pondérée | décimal | 5,2 | Coefficients jusqu'à 2 |
| Pourcentage | décimal | **3 décimales** | Deux décimales masquaient des écarts de progression significatifs |

Le passage aux types décimaux a fait l'objet d'une migration : les types entiers initialement retenus produisaient des écarts d'arrondi.

## Règle de non-estimation

**Une note manquante ou illisible n'est jamais estimée.**

- `FigureReading::$score` est de type `?float` — l'absence de note est une valeur légitime, pas une erreur ;
- `recalculate()` détecte la première note absente, met `totalPoints` et `percentage` à `null`, et retourne `false` ;
- le protocole est présenté comme partiel, avec les lignes non lues signalées visuellement ;
- l'utilisateur complète manuellement ; le recalcul est déclenché à chaque correction.

Le motif est métier avant d'être technique : un pourcentage de dressage se compare à quelques centièmes près d'une compétition à l'autre. Une valeur estimée, même plausible, rendrait toute la série de comparaisons inexploitable — et rien dans l'affichage ne signalerait qu'elle l'est.

## Score d'une épreuve

Implémenté dans `ProtocolAnalysisApplier::updateEntryScore()`.

```
scoreEpreuve = moyenne des pourcentages des juges
```

**Condition stricte** : le score n'est calculé que si tous les protocoles de l'engagement sont au statut `analyzed` et disposent d'un pourcentage. Si un seul juge est incomplet, `scorePercent` est mis à `null`.

Une moyenne calculée sur un seul juge serait mathématiquement correcte et fonctionnellement fausse : elle s'afficherait comme un résultat d'épreuve alors qu'elle n'en est pas un. Mieux vaut ne rien afficher qu'afficher un chiffre dont l'utilisateur ne peut pas deviner qu'il est partiel.

## Total déclaré par le juge

Le protocole conserve, en plus du total calculé, le **total déclaré** et le **pourcentage déclaré** lus sur le document. Ces valeurs ne servent pas au calcul : elles permettent de recouper. Un écart signale soit une erreur de lecture, soit une erreur d'addition du juge — les deux existent, et l'application ne doit trancher ni l'une ni l'autre à la place du cavalier.

> **En pratique**, ces deux champs ne sont pas alimentés sur les protocoles Club : les motifs de reconnaissance ne correspondent pas à leur mise en page. Le recoupement reste manuel.

## Couverture par les tests

`tests/Service/ProtocolAnalysisApplierTest.php`

| Test | Règle vérifiée |
|---|---|
| `testRecalculateAppliesCoefficients` | Pondération par les coefficients |
| `testRecalculateRefusesToScoreAnIncompleteProtocol` | Non-estimation : pas de total sur un protocole partiel |
| `testUpdateEntryScoreAveragesJudgePercentages` | Moyenne des juges |
| `testUpdateEntryScoreClearsAverageWhenAJudgeIsIncomplete` | Pas de moyenne si un juge est incomplet |

> 【À ajouter : `testGrandPrixCompleteProtocolScores200OutOf300()` — 22 figures en coefficient 1, 5 notes d'ensemble en 1/1/2/2/2, assertion sur 200 et 66,667. Le chiffre du barème documenté ici se retrouverait alors dans la suite de tests.】
