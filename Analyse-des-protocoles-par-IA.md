# Analyse automatique des protocoles

Extraction automatique des notes à partir d'un protocole de compétition photographié ou scanné.

## Le besoin

Après une épreuve de dressage, chaque couple cavalier-cheval reçoit un protocole par juge, selon la position de celui-ci sur la carrière. Chaque protocole est une grille annotée à la main : une note et un coefficient par figure, un commentaire par ligne, un commentaire général et un total déclaré par le juge.

Une reprise de Grand Prix compte 27 lignes ; une épreuve en produit donc une cinquantaine à ressaisir. Cette ressaisie était le principal frein à l'usage de l'application : l'outil n'apportait rien tant que remplir les données coûtait plus cher que de ranger la feuille dans un classeur.

## Périmètre

**Extrait automatiquement** : les notes chiffrées et leurs coefficients, ligne par ligne, ainsi que le total et le pourcentage déclarés par le juge.

**Saisi manuellement** : la position du juge, le cavalier, le cheval et la date. Ces champs conditionnent le rattachement de la donnée au bon engagement ; une erreur de lecture y aurait des conséquences plus lourdes qu'une saisie de quatre champs.

**Hors périmètre** : les commentaires manuscrits des juges, testés et lisibles seulement partiellement. Les **notes artistiques** des reprises libres ne sont pas non plus traitées — voir la page « Fiabilité et limites connues ».

## Composants

| Composant | Rôle |
|---|---|
| `ProtocolController` | Réception du téléversement, affichage des états |
| `ProtocolService` | Habilitation, création du protocole, stockage du fichier |
| `AnalyzeProtocolMessage` / `AnalyzeProtocolHandler` | Traitement différé |
| `AiQuotaGuard` | Plafonnement des appels au service externe |
| `ProtocolAnalyzerInterface` | Contrat d'analyse |
| `MistralProtocolAnalyzer` | Implémentation réelle (OCR Mistral) |
| `FakeProtocolAnalyzer` | Implémentation de substitution |
| `AnalysisResult` / `FigureReading` | Objets de transfert immuables |
| `ProtocolAnalysisApplier` | Rapprochement au barème, calcul, score de l'épreuve |

## Déroulement

1. Le cavalier dépose un fichier et saisit les métadonnées dans la fenêtre d'ajout.
2. `ProtocolService::assertCanManageProtocol()` vérifie l'habilitation sur l'engagement.
3. `createFromUpload()` stocke le fichier et crée le protocole au statut `uploaded`.
4. Un `AnalyzeProtocolMessage` portant l'identifiant du protocole est déposé sur le transport `async`. **La main est rendue immédiatement à l'utilisateur.**
5. Le worker consomme le message. Le protocole passe à `analyzing`.
6. `AiQuotaGuard::assertCanCall()` vérifie le plafond — **avant tout appel**.
7. `ProtocolAnalyzerInterface::analyze()` reçoit le chemin du fichier, les figures attendues groupées par section, et la position du juge. Il retourne un `AnalysisResult`.
8. `ProtocolAnalysisApplier::apply()` rapproche les lectures des figures de la reprise.
9. `recalculate()` applique le barème et produit le total et le pourcentage.
10. `updateEntryScore()` met à jour le score de l'épreuve.
11. Le statut final est positionné et la vue reflète l'état sans action de l'utilisateur.

Le diagramme de séquence complet, cas d'échec inclus, figure dans la documentation de projet.

## Statuts d'un protocole

| Constante | Valeur | Signification | Affichage |
|---|---|---|---|
| `STATUS_UPLOADED` | `uploaded` | Fichier reçu, analyse en attente | Indicateur d'attente |
| `STATUS_ANALYZING` | `analyzing` | Analyse en cours | Indicateur de progression |
| `STATUS_ANALYZED` | `analyzed` | Analyse terminée, protocole complet | Notes, total, pourcentage |
| `STATUS_NEEDS_REVIEW` | `needs_review` | Analyse terminée, protocole partiel | Notes lues, lignes vides signalées, invitation à compléter |
| `STATUS_FAILED` | `failed` | Échec — quota atteint ou lecture inexploitable | Message explicite, relance possible |

> **Défaut connu.** Un traitement interrompu en cours d'exécution laisse le protocole au statut `analyzing`, sans qu'aucun mécanisme ne le repasse en échec. Deux protocoles ont été observés dans cet état. Le gestionnaire ne garantit pas aujourd'hui un statut terminal.

## Pourquoi un traitement asynchrone

L'analyse dépend d'un service externe : sa durée n'est pas maîtrisée et peut atteindre plusieurs dizaines de secondes.

- **L'utilisateur ne doit pas attendre.** Il dépose son fichier et continue à naviguer.
- **Un délai long dans une requête HTTP finit en timeout**, sans que l'utilisateur sache si le traitement a eu lieu.
- **Un échec doit pouvoir être rejoué.** Trois tentatives avec multiplicateur de 2 ; les messages définitivement en échec basculent sur le transport `failed`, où ils restent consultables.

Contrepartie assumée : l'interface doit refléter un état qui évolue sans action de l'utilisateur, d'où le statut porté par le modèle et l'affichage conditionnel qui en découle.

## Le découplage par interface

`ProtocolAnalyzerInterface` définit un contrat, `MistralProtocolAnalyzer` et `FakeProtocolAnalyzer` l'implémentent, et `config/services.yaml` désigne celle qui est utilisée.

Ce découplage a été conçu **avant** l'intégration réelle, pas ajouté après. Il a permis de dérouler et valider la chaîne complète sans que l'intégration du fournisseur soit commencée, de rejouer les tests sans réseau ni quota, et de rendre possible un changement de fournisseur sans toucher au reste de l'application.

C'est aussi ce qui a permis de conduire les diagnostics de fiabilité de façon reproductible.

## Le garde-fou de quota

Le projet est personnel : aucun frais n'est acceptable. Le palier gratuit du fournisseur ne suffit pas à garantir cette contrainte, il faut un dispositif côté application.

`AiQuotaGuard` compte les appels du jour dans l'entité `AiUsage` et les compare au paramètre `ai_daily_call_limit` (50 par défaut, modifiable sans toucher au code). `assertCanCall()` lève une `QuotaExceededException` dès que la limite est atteinte.

**Le contrôle est placé avant l'appel, pas après.** Un contrôle a posteriori laisserait passer le premier dépassement — c'est-à-dire précisément celui qui serait facturé.

## Lecture incomplète et protocole partiel

Deux notions distinctes, traitées différemment.

**Lecture incomplète** — l'analyseur n'a pas renvoyé de ligne pour toutes les figures de la reprise. `apply()` lève une `ProtocolAnalysisException` : rapprocher une lecture partielle d'un barème reviendrait à risquer d'attribuer une note à la mauvaise figure.

**Protocole partiel** — l'analyseur a renvoyé une ligne par figure, mais certaines n'ont pas de note. `recalculate()` accepte ce cas, laisse la ligne vide, ne calcule ni total ni pourcentage et retourne `false`.

Dans les deux cas, la règle est la même : **aucune valeur n'est jamais estimée**. Elle se lit dans le type `?float` de `FigureReading::$score`, dans le `null` de `recalculate()` et dans le retour anticipé de `updateEntryScore()`.

## Le contrat implicite avec le service

Le service renvoie du **Markdown** dont la structure n'est garantie par rien. Le parseur s'appuie sur trois régularités observées :

1. **Le numéro de figure est un entier nu**, identifié comme la première cellule de la ligne satisfaisant ce motif.
2. **La note porte une décimale** (`6,5`, `7,0`), ce qui la distingue du coefficient, entier nu.
3. **Le changement de section est annoncé** par un libellé reconnaissable, avec un filet de sécurité sur la numérotation qui repart en arrière.

Aucune de ces trois régularités n'est contractuelle. Chacune est figée par un test dans `MistralProtocolAnalyzerTest`, et chacune a été mise à l'épreuve par la campagne de mesure — voir « Fiabilité et limites connues ».

## Fiabilité mesurée

Sur une campagne de dix protocoles réels : **187 lignes lues, 187 exactes, aucune note fausse**. Le rappel varie selon les documents, de 0 à 100 %, avec des défaillances structurées et localisées plutôt que dispersées.

La propriété qui rend la fonctionnalité utilisable n'est pas un taux de réussite : c'est que **le système omet sans jamais inventer**, et qu'une omission est visible et bloquante par construction.

Détail complet : page « Fiabilité et limites connues de la lecture automatique ».
