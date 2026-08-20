# Décisions d'architecture

Cette page consigne les décisions structurantes du projet : leur contexte, les options envisagées, le choix retenu et ses conséquences. Elle est écrite pour qu'une reprise du projet — par moi-même plus tard ou par un tiers — n'ait pas à reconstituer ces raisonnements.

Une décision est ajoutée au moment où elle est prise, pas après coup. Une décision documentée a posteriori est déjà une reconstitution.

Le format impose de nommer les **options écartées** : une architecture ne se comprend pas seulement par ce qu'elle fait, mais par ce qu'elle a renoncé à faire.

---

## ADR-01 — Choix du fournisseur d'analyse documentaire

**Date** : 08/08/2026 · **Statut** : acceptée

**Contexte.** L'extraction des notes d'un protocole manuscrit suppose un service de reconnaissance de documents. Le projet est personnel, sans budget.

**Critères, définis avant l'examen des offres :** palier gratuit sans enregistrement de moyen de paiement (éliminatoire), qualité annoncée sur l'écriture manuscrite en tableau, sortie structurée exploitable, qualité de la documentation, simplicité d'intégration en PHP par appel HTTP.

**Décision.** Mistral OCR (`mistral-ocr-latest`), seul candidat à satisfaire les cinq critères.

**Conséquences.** La sortie est du Markdown et non un JSON métier : l'application prend en charge la conversion des tableaux en objets métier. Ce travail est assumé — il reste sous mon contrôle, contrairement à la qualité de reconnaissance. Le risque de dépendance à un fournisseur unique est traité par l'ADR-03.

**Conséquence non anticipée**, mise en évidence par la mesure : la structure du Markdown restitué n'est pas stable d'un document à l'autre. Le parseur repose donc sur des régularités observées et non garanties — voir « Fiabilité et limites connues ».

---

## ADR-02 — Traitement asynchrone de l'analyse

**Date** : 08/08/2026 · **Statut** : acceptée

**Contexte.** L'analyse dépend d'un service externe. Sa durée n'est pas maîtrisée et peut atteindre plusieurs dizaines de secondes.

| Option | Écartée parce que |
|---|---|
| Traitement synchrone dans la requête | L'utilisateur attend sans retour ; risque de timeout sans savoir si le traitement a eu lieu |
| Appel en arrière-plan depuis le navigateur | Déporte le problème côté client ; un onglet fermé interrompt le traitement |
| **File de messages** | **Retenue** |

**Décision.** Symfony Messenger, transport `async` sur Doctrine, trois tentatives avec multiplicateur de 2, transport `failed` pour les échecs définitifs. Le message ne transporte que l'identifiant du protocole : une entité sérialisée dans une file devient obsolète dès que la base évolue.

**Conséquences.** L'utilisateur récupère la main immédiatement. Un statut d'analyse doit être porté par le modèle et l'interface doit refléter un état qui évolue sans action de l'utilisateur. Un worker doit tourner — contrainte d'exploitation documentée dans la page d'installation.

**Dette identifiée** : un traitement interrompu laisse le protocole au statut `analyzing`, sans statut terminal.

---

## ADR-03 — Découplage de l'intégration derrière une interface

**Date** : 06/08/2026 · **Statut** : acceptée

**Contexte.** Trois besoins simultanés : développer la chaîne avant que l'intégration réelle existe, tester sans consommer de quota ni dépendre du réseau, et pouvoir changer de fournisseur sans reprendre l'application.

**Décision.** Un contrat, `ProtocolAnalyzerInterface`, et deux implémentations : `MistralProtocolAnalyzer` et `FakeProtocolAnalyzer`. La sélection se fait par configuration.

**Conséquences.** La chaîne complète a pu être validée avant que l'intégration réelle soit commencée : le risque technique le plus élevé du projet a été isolé du reste. La suite de tests est exécutable en intégration continue, où aucune clé d'API n'est disponible. Cette même propriété a rendu possibles les diagnostics de fiabilité, rejoués autant de fois que nécessaire à coût nul.

**Ce que cette décision a coûté.** Une couche d'indirection et un objet de transfert intermédiaire à maintenir. Sur une intégration qu'on saurait définitive, ce serait de la complexité gratuite ; sur un service non déterministe, c'est ce qui rend la fonctionnalité testable.

---

## ADR-04 — Types décimaux pour les notes et les pourcentages

**Date** : 25/04/2026 · **Statut** : acceptée

**Contexte.** Les notes de dressage se donnent au demi-point. Les types entiers initialement retenus produisaient des écarts d'arrondi sur les pourcentages calculés.

**Décision.** Migration vers des types décimaux : note en 4,2, note pondérée en 5,2, pourcentage conservé à **trois décimales**.

**Conséquences.** Les écarts d'arrondi disparaissent et les pourcentages sont comparables d'une compétition à l'autre. Une migration Doctrine a dû être écrite et rejouée sur la base existante sans perte de données. Doctrine manipule les décimaux sous forme de chaînes, ce qui impose des conversions explicites dans les calculs.

**Pourquoi trois décimales et pas deux.** Un pourcentage de dressage se compare à quelques centièmes près. Deux décimales masquaient des écarts de progression réels entre deux passages.

---

## ADR-05 — Garde-fou de quota bloquant

**Date** : 04/08/206 · **Statut** : acceptée

**Contexte.** Contrainte de projet : aucun frais acceptable. Le palier gratuit du fournisseur ne garantit pas à lui seul l'absence de facturation.

| Option | Écartée parce que |
|---|---|
| Faire confiance au palier gratuit | Aucune garantie côté application |
| Alerte au-delà d'un seuil | Une alerte n'empêche rien |
| **Blocage strict avant appel** | **Retenue** |

**Décision.** `AiQuotaGuard` compte les appels du jour dans l'entité `AiUsage`, les compare au paramètre `ai_daily_call_limit`, et lève une `QuotaExceededException` **avant** tout appel.

**Conséquences.** Aucun dépassement facturable n'est possible. Le plafond est un paramètre applicatif. Contrepartie : un utilisateur atteignant le plafond doit attendre le lendemain — comportement volontaire, la contrainte de coût prime sur la disponibilité.

**Point d'attention.** Le contrôle est placé avant l'appel et non après. Un contrôle a posteriori laisserait passer le premier dépassement, c'est-à-dire précisément celui qui serait facturé.

---

## ADR-06 — Non-estimation des données illisibles

**Date** : 05/08/2026 · **Statut** : acceptée

**Contexte.** La reconnaissance ne lit pas toujours l'intégralité d'un protocole.

| Option | Écartée parce que |
|---|---|
| Estimer la valeur manquante (moyenne, interpolation) | Un pourcentage de dressage se compare au centième ; une valeur estimée fausse toute la série sans que rien ne le signale |
| Refuser l'ensemble du protocole | Perd les lignes correctement lues, sans nécessité |
| **Laisser la ligne vide et signaler le protocole comme partiel** | **Retenue** |

**Décision.** Aucune valeur n'est jamais estimée. La ligne reste vide, le protocole est partiel, ni total ni pourcentage ne sont calculés. Le score de l'épreuve n'est pas produit tant qu'un protocole est incomplet.

**Conséquences.** La règle se traduit à trois endroits du code : le type `?float` de `FigureReading::$score`, le retour `false` de `recalculate()`, et le retour anticipé de `updateEntryScore()`. L'automatisation est donc partielle — arbitrage assumé en faveur de la fiabilité de la donnée.

**Validation par la mesure.** La campagne de fiabilité montre que le risque réel n'était pas la note fausse mais la ligne manquante : sur 187 lignes lues, aucune erreur. Ce sont donc bien les garde-fous sur l'omission qui étaient nécessaires, et ils sont placés au bon endroit.

---

## ADR-07 — Refus d'une lecture ne couvrant pas toutes les figures

**Date** : 10/07/2026 · **Statut** : acceptée

**Contexte.** Distinct de l'ADR-06 : ici, ce n'est pas une note qui manque, c'est une ligne entière absente de la réponse du service.

**Décision.** `ProtocolAnalysisApplier::apply()` lève une `ProtocolAnalysisException` si la lecture ne couvre pas toutes les figures actives de la reprise. L'analyseur doit renvoyer une ligne par figure, éventuellement sans note.

**Motif.** Le rapprochement se fait par la clé `section:numéro`. Une lecture partielle laisserait la porte ouverte à un décalage — attribuer la note d'une figure à une autre. Une note fausse mais plausible est plus dangereuse qu'une absence de résultat, parce que rien ne la signale.

**Conséquences.** Le protocole passe en échec et l'analyse est à relancer. C'est ce contrôle qui a rendu visible le défaut d'exhaustivité constaté lors de la première mesure de fiabilité.

---

## ADR-08 — Référentiels en base plutôt qu'en dur

**Date** : 24/04/2026 · **Statut** : acceptée

**Contexte.** Disciplines, types de soins, types d'équipement, reprises et leurs figures : autant de listes qui évoluent indépendamment du code.

**Décision.** Toutes ces valeurs sont des entités, administrées via EasyAdmin. Les figures d'une reprise portent un indicateur d'activité plutôt que d'être supprimées.

**Conséquences.** Ajouter une reprise ne demande aucun développement. Désactiver une figure ne casse pas l'historique des protocoles déjà saisis. Contrepartie : le jeu de données de référence doit être alimenté avant toute utilisation.

**Effet de bord observé.** Le total maximum d'un protocole est figé au moment de l'analyse — choix cohérent avec l'historisation des résultats. Mais une modification du barème rend les pourcentages calculés avant et après non comparables entre eux. Ce comportement est correct et doit simplement être connu de qui exploite l'historique.

---

## ADR-09 — Mesure de la fiabilité par gel de la lecture

**Date** : 19/08/2026 · **Statut** : acceptée

**Contexte.** Mesurer la fiabilité de la lecture automatique suppose une référence. Or `apply()` recrée les lignes de note à chaque analyse, et le formulaire de relecture met à jour ces mêmes lignes : **une correction manuelle écrase la lecture du service.** Mesurer sur l'état courant de la base revient à mesurer son propre travail de correction — biais constaté sur une première série, qui a dû être écartée.

| Option | Écartée parce que |
|---|---|
| Ressaisir une vérité terrain dans une table dédiée | Plusieurs centaines de valeurs à saisir, non tenable |
| Comparer au total déclaré par le juge | Non extrait en pratique sur les protocoles réels |
| **Geler la lecture avant correction, comparer au protocole validé** | **Retenue** |

**Décision.** Une table `mesure_lecture_ia` conserve la lecture du service immédiatement après analyse. La référence est constituée par l'état validé du protocole après vérification humaine ligne à ligne. La mesure compare les deux.

**Conséquences.** Aucune double saisie : la vérification, qui a lieu de toute façon, devient la référence. La mesure impose en revanche un ordre strict — geler, puis vérifier, puis comparer — et n'est pas rattrapable sur un protocole déjà corrigé.

