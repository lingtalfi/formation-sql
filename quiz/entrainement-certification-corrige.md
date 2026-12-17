# Série d'entraînement : corrigé expliqué

> Pour chaque requête : la **démarche** (comment on la construit), la **solution** avec son résultat sur la base, et le **piège** à éviter le jour de l'examen.
> Méthode générale : partir du `FROM` (quelles tables contiennent l'information ?), puis `WHERE` (quelles lignes ?), `GROUP BY` / `HAVING` (quels groupes ?), `SELECT` (quelles colonnes ?), `ORDER BY`.
> Les requêtes sont écrites en SQL standard ; quand PostgreSQL ou MySQL s'en écartent, c'est signalé.

⬅️ [Énoncé](entrainement-certification.md)

---

## Partie A : Cas pratique

**A1.** EI de grade 3 ou plus des études Biomédix.

*Démarche.* Le grade est dans `evenement_indesirable`, le promoteur dans `etude`. Il n'y a pas de lien direct entre les deux : on passe par `patient`, qui porte `etude_id`. Chemin : `evenement_indesirable` → `patient` → `etude`. Deux jointures internes suffisent, puisqu'on ne veut que les EI qui existent.

```sql
SELECT e.code AS etude, p.code_patient, ei.terme, ei.grade, ei.grave, ei.date_survenue
FROM evenement_indesirable ei
JOIN patient p ON ei.patient_id = p.id
JOIN etude   e ON p.etude_id    = e.id
WHERE e.promoteur = 'Biomédix'
  AND ei.grade >= 3
ORDER BY ei.date_survenue;
```
<!-- resultat:12 -->
```text
+---------+-----------------+------------------------+-------+-------+---------------+
| etude   | code_patient    | terme                  | grade | grave | date_survenue |
+---------+-----------------+------------------------+-------+-------+---------------+
| DIAB-02 | DIAB-02-C03-001 | Céphalées              | 4     | 1     | 2025-08-04    |
| DIAB-02 | DIAB-02-C03-001 | Nausées                | 3     | 0     | 2025-08-25    |
| DIAB-02 | DIAB-02-C01-011 | Infection respiratoire | 3     | 1     | 2025-10-04    |
| DIAB-02 | DIAB-02-C05-008 | Céphalées              | 4     | 1     | 2025-11-02    |
| DIAB-02 | DIAB-02-C05-011 | Diarrhée               | 4     | 1     | 2025-11-28    |
| DIAB-02 | DIAB-02-C07-001 | Douleur abdominale     | 3     | 0     | 2026-01-24    |
| DIAB-02 | DIAB-02-C01-008 | Diarrhée               | 3     | 1     | 2026-02-21    |
| DIAB-02 | DIAB-02-C01-020 | Fatigue                | 3     | 0     | 2026-03-16    |
| DIAB-02 | DIAB-02-C05-008 | Douleur abdominale     | 3     | 1     | 2026-05-31    |
+---------+-----------------+------------------------+-------+-------+---------------+
9 lignes
```
<!-- /resultat -->

*Piège.* « 3 ou plus » s'écrit `>= 3` et non `> 3`. Relisez toujours les bornes : « au moins », « plus de », « jusqu'à » ne donnent pas le même opérateur.

---

**A2.** Patients screenés, inclus et échecs de screening, pour chaque étude Biomédix.

*Démarche.* « Pour **chaque** étude, y compris celles sans patient » impose de partir de `etude` et de faire un `LEFT JOIN` vers `patient` : une jointure interne ferait disparaître `DERM-05`, qui n'a encore aucun patient. On compte ensuite :
- les screenés : tous les patients de l'étude, donc `COUNT(p.id)` ;
- les inclus : ceux qui ont une date d'inclusion, donc `COUNT(p.date_inclusion)`, car `COUNT(colonne)` ignore les NULL ;
- les échecs : la différence des deux.

```sql
SELECT e.code AS etude,
       COUNT(p.id)                               AS screenes,
       COUNT(p.date_inclusion)                   AS inclus,
       COUNT(p.id) - COUNT(p.date_inclusion)     AS echecs_screening
FROM etude e
LEFT JOIN patient p ON p.etude_id = e.id
WHERE e.promoteur = 'Biomédix'
GROUP BY e.code
ORDER BY e.code;
```
<!-- resultat -->
```text
+---------+----------+--------+------------------+
| etude   | screenes | inclus | echecs_screening |
+---------+----------+--------+------------------+
| DERM-05 | 0        | 0      | 0                |
| DIAB-02 | 64       | 49     | 15               |
+---------+----------+--------+------------------+
2 lignes
```
<!-- /resultat -->

*Piège.* Avec `COUNT(*)`, `DERM-05` afficherait **1** screené au lieu de 0. Le `LEFT JOIN` produit une ligne pour l'étude, avec des NULL côté patient ; `COUNT(*)` compte cette ligne, `COUNT(p.id)` ne la compte pas. Après un `LEFT JOIN`, comptez toujours une colonne de la table de droite.

---

**A3.** Taux d'échec de screening par centre, pour `DIAB-02`.

*Démarche.* On regroupe les patients de `DIAB-02` par centre. Le taux, c'est le nombre d'échecs divisé par le nombre de screenés, fois 100. Pour compter les échecs, deux écritures sont possibles : `COUNT(*) - COUNT(p.date_inclusion)` comme en A2, ou un `CASE` qui vaut 1 pour un échec et 0 sinon, que l'on additionne. Le `CASE` est plus lisible et sert dans beaucoup d'indicateurs.

```sql
SELECT c.nom AS centre,
       COUNT(*) AS screenes,
       ROUND(100.0 * SUM(CASE WHEN p.date_inclusion IS NULL THEN 1 ELSE 0 END) / COUNT(*), 1) AS taux_echec_pct
FROM patient p
JOIN etude  e ON p.etude_id  = e.id
JOIN centre c ON p.centre_id = c.id
WHERE e.code = 'DIAB-02'
GROUP BY c.nom
ORDER BY taux_echec_pct DESC;
```
<!-- resultat -->
```text
+--------------------------+----------+----------------+
| centre                   | screenes | taux_echec_pct |
+--------------------------+----------+----------------+
| Clinique du Val de Loire | 21       | 28.6           |
| Hospital del Sol         | 8        | 25.0           |
| Clinique des Flandres    | 24       | 20.8           |
| Hôpital Saint-Roch       | 11       | 18.2           |
+--------------------------+----------+----------------+
4 lignes
```
<!-- /resultat -->

*Piège.* Écrivez `100.0 *` et pas `100 *`. Dans PostgreSQL, un entier divisé par un entier donne un entier : `100 * 3 / 16` vaut 18, pas 18,75, et le taux est faux sans message d'erreur. Ici, `COUNT(*)` est juste, car on part de `patient` avec des jointures internes : chaque ligne est un vrai patient.

---

**A4.** Investigateurs des centres de `DIAB-02`, avec leur superviseur.

*Démarche.* Le superviseur d'un investigateur est lui-même un investigateur : c'est une **auto-jointure**, la table `investigateur` utilisée deux fois avec deux alias (`i` pour l'investigateur, `s` pour son superviseur). Le chef de service n'a pas de superviseur (`superviseur_id` NULL) : une jointure interne le ferait disparaître, il faut un `LEFT JOIN`. `COALESCE` remplace ensuite le NULL par le texte demandé. Les centres de `DIAB-02` se trouvent dans la table d'association `etude_centre`.

```sql
SELECT c.nom AS centre, i.nom, i.prenom,
       COALESCE(s.nom, '(chef de service)') AS superviseur
FROM etude_centre ec
JOIN etude  e         ON ec.etude_id     = e.id
JOIN centre c         ON ec.centre_id    = c.id
JOIN investigateur i  ON i.centre_id     = c.id
LEFT JOIN investigateur s ON i.superviseur_id = s.id
WHERE e.code = 'DIAB-02'
ORDER BY c.nom, i.nom;
```
<!-- resultat:12 -->
```text
+--------------------------+---------+---------+-------------------+
| centre                   | nom     | prenom  | superviseur       |
+--------------------------+---------+---------+-------------------+
| Clinique des Flandres    | Lambert | Emma    | (chef de service) |
| Clinique du Val de Loire | Bernard | Hugo    | Martin            |
| Clinique du Val de Loire | Martin  | Claire  | (chef de service) |
| Clinique du Val de Loire | Petit   | Inès    | Martin            |
| Clinique du Val de Loire | Robert  | Lucas   | Martin            |
| Hôpital Saint-Roch       | Garcia  | Antoine | (chef de service) |
| Hôpital Saint-Roch       | Roux    | Léa     | Garcia            |
| Hospital del Sol         | López   | Carmen  | (chef de service) |
| Hospital del Sol         | Sánchez | Javier  | López             |
+--------------------------+---------+---------+-------------------+
9 lignes
```
<!-- /resultat -->

*Piège.* Sans les alias, la requête est ambiguë (quel `nom` ?) et refusée. Et avec `JOIN` à la place de `LEFT JOIN` sur `s`, les chefs de service disparaissent du résultat sans aucun message.

---

**A5.** Patients inclus de `DIAB-02` sans aucun EI, par bras.

*Démarche.* « Aucun » appelle `NOT EXISTS` : pour chaque patient, on vérifie qu'il n'existe aucune ligne dans `evenement_indesirable` qui le concerne. La sous-requête fait référence à `p.id`, la ligne en cours de la requête principale : c'est une **sous-requête corrélée**. On ne garde que les inclus (`date_inclusion IS NOT NULL`), puis on regroupe par bras.

```sql
SELECT p.bras, COUNT(*) AS inclus_sans_ei
FROM patient p
JOIN etude e ON p.etude_id = e.id
WHERE e.code = 'DIAB-02'
  AND p.date_inclusion IS NOT NULL
  AND NOT EXISTS (SELECT 1
                  FROM evenement_indesirable ei
                  WHERE ei.patient_id = p.id)
GROUP BY p.bras
ORDER BY p.bras;
```
<!-- resultat -->
```text
+------------+----------------+
| bras       | inclus_sans_ei |
+------------+----------------+
| placebo    | 13             |
| traitement | 3              |
+------------+----------------+
2 lignes
```
<!-- /resultat -->

*Autre solution juste* : `LEFT JOIN evenement_indesirable ei ON ei.patient_id = p.id` puis `WHERE ei.id IS NULL`.

*Piège.* `NOT IN (SELECT patient_id FROM …)` marche ici, car `patient_id` n'est jamais NULL. Mais si la sous-requête renvoie un seul NULL, `NOT IN` ne renvoie plus rien (voir B1). `NOT EXISTS` n'a pas ce problème : c'est le réflexe à prendre.

---

**A6.** Glycémie moyenne à V0, par bras, dans `DIAB-02`.

*Démarche.* La valeur est dans `mesure`, le type de visite dans `visite`, le bras dans `patient`, le code de l'étude dans `etude`. Chemin : `mesure` → `visite` → `patient` → `etude`, soit trois jointures. On filtre sur l'étude, la visite `V0` et le paramètre `glycemie`, puis on regroupe par bras.

```sql
SELECT p.bras,
       ROUND(AVG(m.valeur), 2) AS glycemie_moyenne_v0,
       COUNT(*)                AS nb_mesures
FROM mesure m
JOIN visite  v ON m.visite_id  = v.id
JOIN patient p ON v.patient_id = p.id
JOIN etude   e ON p.etude_id   = e.id
WHERE e.code = 'DIAB-02'
  AND v.type_visite = 'V0'
  AND m.parametre = 'glycemie'
GROUP BY p.bras
ORDER BY p.bras;
```
<!-- resultat -->
```text
+------------+---------------------+------------+
| bras       | glycemie_moyenne_v0 | nb_mesures |
+------------+---------------------+------------+
| placebo    | 1.7                 | 26         |
| traitement | 1.63                | 23         |
+------------+---------------------+------------+
2 lignes
```
<!-- /resultat -->

*Piège.* Oublier le filtre sur `parametre` : la moyenne mélangerait alors poids, tension et glycémie, et donnerait un chiffre sans aucun sens, sans erreur. Quand une table stocke plusieurs sortes de valeurs dans une même colonne, filtrez toujours la sorte voulue.

---

**A7.** Vue des EI non résolus, puis décompte par grade.

*Démarche.* Un EI non résolu, c'est `date_resolution IS NULL`. La vue enregistre la requête (pas les données) : on l'écrit comme un `SELECT` ordinaire, précédé de `CREATE VIEW … AS`. Ensuite, la vue s'interroge comme une table.

<!-- exec -->
```sql
CREATE VIEW v_biomedix_ei_en_cours AS
SELECT e.code AS etude, c.nom AS centre, p.code_patient,
       ei.terme, ei.grade, ei.date_survenue
FROM evenement_indesirable ei
JOIN patient p ON ei.patient_id = p.id
JOIN etude   e ON p.etude_id    = e.id
JOIN centre  c ON p.centre_id   = c.id
WHERE e.promoteur = 'Biomédix'
  AND ei.date_resolution IS NULL;
```

```sql
SELECT grade, COUNT(*) AS nb_ei_en_cours
FROM v_biomedix_ei_en_cours
GROUP BY grade
ORDER BY grade;
```
<!-- resultat -->
```text
+-------+----------------+
| grade | nb_ei_en_cours |
+-------+----------------+
| 1     | 3              |
| 2     | 4              |
+-------+----------------+
2 lignes
```
<!-- /resultat -->

*Piège.* Une vue ne contient pas d'`ORDER BY` utile : le tri se fait dans la requête qui l'interroge. Et `CREATE OR REPLACE VIEW` (MySQL, PostgreSQL) n'est pas du SQL standard : à l'examen, `CREATE VIEW` suffit.

---

**A8.** Sortie du patient `DIAB-02-C01-018`, dans une transaction annulée.

*Démarche.* On ouvre la transaction, on fait la mise à jour en ciblant **un seul** patient par son code (clé unique), on vérifie, puis `ROLLBACK` annule tout ce qui a été fait depuis le début de la transaction.

<!-- exec -->
```sql
START TRANSACTION;
```

```sql
UPDATE patient
SET date_sortie = '2026-06-30',
    motif_sortie = 'retrait du consentement'
WHERE code_patient = 'DIAB-02-C01-018';
```
<!-- resultat -->
```text
Requête OK, 1 ligne affectée
```
<!-- /resultat -->

```sql
SELECT code_patient, date_sortie, motif_sortie FROM patient WHERE code_patient = 'DIAB-02-C01-018';
```
<!-- resultat -->
```text
+-----------------+-------------+-------------------------+
| code_patient    | date_sortie | motif_sortie            |
+-----------------+-------------+-------------------------+
| DIAB-02-C01-018 | 2026-06-30  | retrait du consentement |
+-----------------+-------------+-------------------------+
1 ligne
```
<!-- /resultat -->

<!-- exec -->
```sql
ROLLBACK;
```

```sql
SELECT code_patient, date_sortie, motif_sortie FROM patient WHERE code_patient = 'DIAB-02-C01-018';
```
<!-- resultat -->
```text
+-----------------+-------------+--------------+
| code_patient    | date_sortie | motif_sortie |
+-----------------+-------------+--------------+
| DIAB-02-C01-018 | NULL        | NULL         |
+-----------------+-------------+--------------+
1 ligne
```
<!-- /resultat -->

*Piège.* Un `UPDATE` sans `WHERE` modifie **toutes** les lignes, sans erreur. Avant de lancer une mise à jour, lancez le même `WHERE` dans un `SELECT` pour voir exactement les lignes touchées. `START TRANSACTION` est la syntaxe standard ; PostgreSQL accepte aussi `BEGIN`.

---

## Partie B : Questions

**B1. b) Aucune ligne.** `id NOT IN (x, y, NULL)` revient à `id <> x AND id <> y AND id <> NULL`. Or toute comparaison avec NULL vaut « inconnu », jamais « vrai » : la condition n'est vraie pour aucune ligne. Aucune erreur n'est signalée, d'où le danger. Réflexe : `NOT EXISTS`, ou ajouter `WHERE centre_id IS NOT NULL` dans la sous-requête.

**B2. b.** `COUNT(DISTINCT p.etude_id)` ne compte que les identifiants d'étude réellement trouvés côté patient, une fois chacun ; les études sans patient donnent NULL et sont ignorées. a) et c) comptent les lignes de la jointure (une par patient, plus une par étude sans patient). d) compte toutes les études, avec ou sans patient.

**B3. b, c.** b) `WHERE` filtre les lignes **avant** le regroupement : un agrégat comme `COUNT(*)` n'y existe pas encore, il faut `HAVING`. c) `sexe` n'est ni dans le `GROUP BY` ni dans une fonction d'agrégat : pour une étude, quel sexe afficher ? Le standard refuse. a) et d) sont correctes.

**B4. b.** `||` est l'opérateur de concaténation standard (PostgreSQL, Oracle). `+` est propre à SQL Server ; MySQL utilise `CONCAT()`. Attention : en MySQL sans réglage particulier, `||` est un OU logique.

**B5. b) 3.** Dans PostgreSQL, un entier divisé par un entier donne un entier, la partie décimale est tronquée. MySQL renverrait 3.5000. Pour obtenir 3,5 : `7.0 / 2` ou `CAST(7 AS DECIMAL) / 2`. C'est le piège des taux et pourcentages (voir A3).

**B6. a, c, d.** a) est la forme normale. c) « non (non vide) » est équivalent. d) fonctionne aussi, puisqu'aucune date réelle ne vaut le 1er janvier 1900, mais c'est une écriture détournée à éviter. b) `= NULL` vaut toujours « inconnu » : aucune ligne.

**B7. b.** `UNION` supprime les doublons (donc un tri, plus coûteux) ; `UNION ALL` garde tout. Dans les deux cas, les deux requêtes doivent avoir le même nombre de colonnes, de types compatibles.

**B8. b) EXCEPT.** C'est l'opérateur standard de différence (MySQL 8.0.31+, PostgreSQL). Oracle l'appelle `MINUS`. `INTERSECT` donne les lignes communes aux deux requêtes.

**B9. a, b.** `DELETE FROM mesure` supprime toutes les lignes (instruction de manipulation, annulable dans une transaction). `TRUNCATE TABLE` vide la table d'un coup, plus vite, sans `WHERE` possible. `DROP TABLE` supprime la table elle-même, structure comprise ; d) supprime une colonne, pas les données.

**B10. b.** `ON DELETE CASCADE` propage la suppression aux lignes qui référencent le patient. Sans option (comportement par défaut), la suppression serait refusée (réponse a). `ON DELETE SET NULL` donnerait la réponse d. La réponse c) est justement ce qu'une clé étrangère empêche : c'est l'intégrité référentielle.

**B11. b.** `CHECK` impose une condition à chaque ligne insérée ou modifiée. `UNIQUE` interdirait deux EI de même grade, `DEFAULT` ne donne qu'une valeur par défaut, et une clé étrangère référence une autre table.

**B12. b) 'non inclus'.** `bras = 'traitement'` vaut « inconnu » quand `bras` est NULL : ce n'est pas « vrai », donc la branche n'est pas prise ; idem pour la deuxième. On tombe dans le `ELSE`. Sans `ELSE`, le `CASE` renverrait NULL.

**B13. b.** Une sous-requête corrélée utilise une colonne de la requête principale (comme `p.id` en A5). Elle est donc évaluée, en principe, pour chaque ligne de la requête principale (pas une seule fois, d'où a faux). Elle est permise dans un `WHERE`, notamment avec `EXISTS`.

**B14. a, b.** `COMMIT` valide la transaction, `ROLLBACK` l'annule : les deux la terminent. `SAVEPOINT` pose un point de retour **à l'intérieur** de la transaction, sans la terminer. d) n'existe pas.

**B15. d) ORDER BY.** L'ordre logique d'évaluation est `FROM` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `ORDER BY`. L'alias est créé par le `SELECT` : seul `ORDER BY`, évalué après, le connaît. MySQL et PostgreSQL l'acceptent aussi dans `GROUP BY`, et MySQL dans `HAVING`, mais ce n'est pas standard : à l'examen, répétez l'expression (`HAVING COUNT(*) > 5`).

---

**Barème indicatif** : partie A sur 40, partie B sur 60. En dessous de 70, reprenez dans le cours les modules liés à vos erreurs (le numéro du module est dans le [plan](../PLAN.md)), puis refaites l'examen blanc.

⬅️ [Énoncé](entrainement-certification.md) · 🏠 [Plan de la formation](../PLAN.md)
