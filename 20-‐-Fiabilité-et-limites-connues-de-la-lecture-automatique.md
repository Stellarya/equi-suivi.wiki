# Fiabilité et limites connues de la lecture automatique

Cette page documente ce que la lecture automatique fait réellement, mesuré sur des protocoles réels. Elle est le pendant technique de la page « Analyse automatique des protocoles », qui décrit le fonctionnement nominal.

Elle existe parce qu'un service de reconnaissance ne donne aucune garantie de résultat : la même image peut produire des lectures différentes, et rien dans sa réponse n'indique si elle est juste. La seule information exploitable est donc celle qu'on mesure.

## Ce qui est établi

Sur une campagne de dix protocoles réels, gelés avant toute correction manuelle puis vérifiés ligne à ligne contre le papier :

| | Valeur |
|---|---|
| Lignes lues | 187 |
| Lignes exactes | 187 |
| **Précision** | **100 %** |
| Rappel sur le périmètre accessible au parseur | 79 % |
| Protocoles intégralement lus | 5 sur 10 |

> **Le système omet, il n'invente pas.**

C'est la propriété qui rend la fonctionnalité utilisable. Une omission laisse la ligne vide, marque le protocole comme partiel et interdit le calcul du résultat : elle est visible et bloquante. Une note inventée serait silencieuse, entrerait dans l'historique et fausserait toutes les comparaisons de progression ultérieures.

**La fonctionnalité n'est pas exploitable parce qu'elle serait fiable à 100 %, elle l'est parce que ses défaillances sont détectables par construction.**

## Ce que la mesure ne garantit pas

L'absence d'erreur silencieuse est un **constat sur dix documents**, pas une garantie apportée par le code. Le mode de défaillance B décrit ci-dessous pourrait, dans une configuration particulière, produire une note fausse. Sur cette campagne, il ne l'a pas fait parce que les numéros erronés sont tombés hors de la plage attendue — une circonstance, non une propriété.

C'est précisément ce qui justifie les corrections listées en fin de page.

## Modes de défaillance identifiés

Les défaillances observées ne sont pas dispersées : quatre d'entre elles portent sur des sections entières ou des plages contiguës.

### Mode A — section d'ensemble jamais atteinte

*Signature : figures techniques complètes, notes d'ensemble absentes en bloc.*

Deux chemins mènent à la section « notes d'ensemble » : la détection du libellé et le filet de sécurité sur la numérotation qui repart en arrière. Quand le bloc n'est pas rendu par l'OCR sous forme de tableau numéroté, l'identification du numéro échoue avant même que la question de la section se pose, et aucun des deux chemins ne se déclenche.

### Mode B — bascule de section prématurée

*Signature : plage contiguë de figures techniques perdue jusqu'à la fin de la section, notes d'ensemble correctement lues.*

La bascule s'écrit :

```php
if ($section === TECHNICAL && $lastNumber !== null && $number <= $lastNumber) {
    $section = COLLECTIVE;
}
```

Si le numéro d'une ligne est mal identifié — cellule vide ou fusionnée, auquel cas l'étape d'identification retient le coefficient, lui aussi entier nu — et se trouve inférieur au précédent, la section bascule. Les lignes techniques suivantes sont alors confrontées aux numéros attendus en section d'ensemble, n'y figurent pas, et sont abandonnées.

**La machine à états est à sens unique**, déclenchée par une heuristique, sans retour possible : une seule ligne mal rendue réinterprète tout l'aval dans la mauvaise catégorie.

**Risque associé.** Si le numéro mal identifié tombait entre 1 et 5, la ligne technique serait acceptée comme note d'ensemble ; les lectures étant affectées par `??=`, la vraie note d'ensemble arrivant plus tard serait ignorée. Ce serait une erreur silencieuse. Elle ne s'est pas produite sur la campagne mesurée, mais rien dans le code ne l'empêche.

### Mode C — aucun tableau exploitable

*Signature : aucune note extraite, dans aucune section.*

L'analyse va au bout, les lignes sont créées, mais le parseur ne trouve aucune ligne de tableau utilisable dans la transcription. C'est le mode le moins gênant : la défaillance est totale, donc immédiatement visible, et le protocole reste entièrement à saisir — la situation antérieure à la fonctionnalité.

### Mode D — omissions dispersées

*Signature : numéros manquants non contigus.*

Seul cas qui ressemble à une dégradation de lecture ligne par ligne plutôt qu'à un défaut structurel. Peut se combiner au mode B sur la fin d'un tableau.

## Limite de périmètre : les notes artistiques

`parseMarkdownTables()` ne connaît que deux sections. Aucune bascule ne produit jamais de lecture en section artistique, et le prompt ne la mentionne pas.

**Les notes artistiques des reprises libres ne peuvent donc structurellement pas être lues**, quelle que soit la qualité du document. Ce n'est pas une défaillance mais une limite de périmètre, et elle borne mécaniquement le rappel atteignable sur ces reprises.

Conséquence sur l'interprétation des chiffres : un protocole de reprise libre affichant un rappel de 66,7 % peut en réalité avoir été lu intégralement sur tout ce qui lui était accessible. Le rappel doit être rapporté au périmètre du parseur, pas au barème complet.

## Le contrat implicite avec le service

Les modes A, B et D ont une cause commune : ils ne portent pas sur le contenu du document mais sur **sa structure telle que restituée par l'OCR**. Les notes sont écrites avec décimale sur la quasi-totalité des protocoles, et le service lit correctement tout ce qu'il présente comme lu.

Le parseur s'appuie sur trois régularités du Markdown reçu :

| Régularité | Où elle est utilisée | Ce qui la met en défaut |
|---|---|---|
| Le numéro de figure est un entier nu | Identification de la ligne | Cellule vide ou fusionnée : le coefficient est retenu à la place |
| La note porte une décimale | Distinction note / coefficient | Une note écrite en entier n'est jamais reconnue |
| Le changement de section est annoncé | Bascule technique → ensemble | Libellé absent ou bloc non tabulaire |

**Aucune de ces trois régularités n'est contractuelle.** Le service ne s'engage sur aucune. Elles sont figées par des tests dans `MistralProtocolAnalyzerTest`, ce qui les rend visibles et contestables — mais les tests s'appuient sur des jeux d'essai écrits à la main, conformes à ces motifs. Un test vert garantit que le code fait ce qui était prévu, pas que ce qui était prévu correspond au document réel.

C'est la complémentarité entre la suite de tests et la mesure sur données réelles : la première protège des régressions, la seconde révèle les hypothèses.

## Autres limites connues

**La sortie brute du service n'est pas conservée.** La colonne `rawText` de l'entité `Protocol` existe avec ses accesseurs mais n'est alimentée nulle part. Chaque diagnostic exige donc soit le document papier, soit une nouvelle analyse consommant du quota.

**Le recoupement par le total du juge est inopérant.** Le parseur est censé extraire le total et le pourcentage inscrits sur le document, ce qui fournirait une vérification gratuite de la justesse. Sur les protocoles réels analysés à ce jour, ces champs sont restés vides : les motifs de reconnaissance ne correspondent pas à la mise en page des protocoles Club.

**Un traitement interrompu laisse le protocole au statut `analyzing`**, sans statut terminal.

## Comment mesurer

Le dispositif est reproductible. Attention à l'ordre : `apply()` recrée les lignes de note à chaque analyse, et le formulaire de relecture met à jour ces mêmes lignes. **Une correction manuelle écrase la lecture du service.** Mesurer sur l'état courant revient donc à mesurer son propre travail de correction.

1. Analyser le protocole.
2. **Geler** immédiatement la lecture dans une table de mesure, avant toute intervention.
3. Vérifier et compléter le protocole dans l'application, ligne à ligne contre le papier.
4. Comparer le gelé au corrigé : les écarts sont, par construction, les erreurs du service.

```sql
CREATE TABLE IF NOT EXISTS mesure_lecture_ia (
    protocol_id        INT NOT NULL,
    protocol_figure_id INT NOT NULL,
    score_lu           NUMERIC(4,2),
    releve_le          TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (protocol_id, protocol_figure_id)
);

INSERT INTO mesure_lecture_ia (protocol_id, protocol_figure_id, score_lu)
SELECT protocol_id, protocol_figure_id, score
FROM protocol_figure_score
WHERE protocol_id BETWEEN :debut AND :fin
ON CONFLICT DO NOTHING;
```

La requête la plus utile au diagnostic est celle qui localise les figures non lues : selon que les numéros manquants sont contigus ou dispersés, elle distingue une bascule de section d'une omission de lecture.

```sql
SELECT l.protocol_id, pf.section,
       count(*)                                            AS non_lues,
       string_agg(pf.number::text, ', ' ORDER BY pf.number) AS numeros
FROM mesure_lecture_ia l
JOIN protocol_figure pf ON pf.id = l.protocol_figure_id
WHERE l.score_lu IS NULL
GROUP BY l.protocol_id, pf.section
ORDER BY l.protocol_id, pf.section;
```

## Corrections identifiées

Par ordre de robustesse.

**Ancrer l'identification du numéro sur la première colonne** du tableau plutôt que sur la première cellule entière rencontrée. Traite la cause racine des modes B et D, et supprime le risque d'erreur silencieuse.

**Rendre la bascule de section non destructive**, ou la réserver à la détection explicite du libellé. Une ligne dont le numéro n'appartient à aucune section attendue devrait être signalée, non reclassée.

**Traiter la section artistique**, aujourd'hui hors périmètre.

**Alimenter `rawText`** pour rendre les diagnostics reproductibles sans quota et constituer un jeu de test issu de documents réels.

**Garantir un statut terminal** en cas d'interruption du traitement asynchrone.

**Ajouter le test symétrique** de `testAnalyzeNeverMistakesCoefficientForScore` : vérifier que le coefficient n'est jamais pris pour un numéro de figure. Ce test doit précéder la correction du parseur.
