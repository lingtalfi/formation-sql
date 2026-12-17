# Corrigés : révision ensemblistes, sous-requêtes, EXISTS, SELECT INTO, agrégats

> Énoncés : [`../revision-juliette.md`](../revision-juliette.md)

## 1. UNION, INTERSECT, EXCEPT

**R1**

```sql
SELECT c.ville
FROM centre c
JOIN etude_centre ec ON ec.centre_id = c.id
JOIN etude e ON e.id = ec.etude_id
WHERE e.promoteur = 'Laboratoires Alvéa'
INTERSECT
SELECT c.ville
FROM centre c
JOIN etude_centre ec ON ec.centre_id = c.id
JOIN etude e ON e.id = ec.etude_id
WHERE e.promoteur = 'Biomédix';
```
<!-- resultat -->
```text
+-------------+
| ville       |
+-------------+
| Montpellier |
| Tours       |
+-------------+
2 lignes
```
<!-- /resultat -->

Les deux `SELECT` renvoient une seule colonne, du même type. `INTERSECT` retire aussi les doublons.

**R2**

```sql
SELECT centre_id FROM etude_centre
EXCEPT
SELECT centre_id FROM patient;
```
<!-- resultat -->
```text
+-----------+
| centre_id |
+-----------+
| 8         |
+-----------+
1 ligne
```
<!-- /resultat -->

L'ordre compte : `patient EXCEPT etude_centre` donnerait les centres qui ont des patients sans participer à une étude (aucun).

**R3**

```sql
SELECT patient_id FROM evenement_indesirable
EXCEPT
SELECT patient_id FROM evenement_indesirable WHERE grave = TRUE;
```
<!-- resultat:5 -->
```text
+------------+
| patient_id |
+------------+
| 1          |
| 6          |
| 10         |
| 12         |
| 13         |
+------------+
… 118 lignes au total (5 affichées)
```
<!-- /resultat -->

On part de `evenement_indesirable` (et non de `patient`) car l'énoncé demande ceux qui ont eu **au moins un** événement. Et on compare bien `patient_id` des deux côtés : `id` serait l'identifiant de l'événement.

Pour les compter :

```sql
SELECT COUNT(*) AS nb
FROM (SELECT patient_id FROM evenement_indesirable
      EXCEPT
      SELECT patient_id FROM evenement_indesirable WHERE grave = TRUE) t;
```
<!-- resultat -->
```text
+-----+
| nb  |
+-----+
| 118 |
+-----+
1 ligne
```
<!-- /resultat -->

## 2. Sous-requêtes imbriquées et corrélées

**R4**

```sql
SELECT code, objectif_inclusions
FROM etude
WHERE objectif_inclusions > (SELECT AVG(objectif_inclusions) FROM etude);
```
<!-- resultat -->
```text
+-----------+---------------------+
| code      | objectif_inclusions |
+-----------+---------------------+
| CARDIO-01 | 120                 |
| DIAB-02   | 80                  |
| DERM-05   | 100                 |
+-----------+---------------------+
3 lignes
```
<!-- /resultat -->

La sous-requête tourne une seule fois (moyenne = 78) : elle est **imbriquée**, non corrélée.

**R5**

```sql
SELECT code_patient
FROM patient
WHERE date_inclusion IS NOT NULL
  AND centre_id IN (SELECT id FROM centre WHERE ville = 'Lyon');
```
<!-- resultat:5 -->
```text
+-------------------+
| code_patient      |
+-------------------+
| CARDIO-01-C04-002 |
| CARDIO-01-C04-003 |
| CARDIO-01-C04-004 |
| CARDIO-01-C04-005 |
| CARDIO-01-C04-007 |
+-------------------+
… 21 lignes au total (5 affichées)
```
<!-- /resultat -->

**R6**

```sql
SELECT ec.etude_id, ec.centre_id, ec.objectif_inclusions
FROM etude_centre ec
WHERE ec.objectif_inclusions <= (SELECT COUNT(*)
                                 FROM patient p
                                 WHERE p.etude_id = ec.etude_id
                                   AND p.centre_id = ec.centre_id
                                   AND p.date_inclusion IS NOT NULL);
```
<!-- resultat -->
```text
+----------+-----------+---------------------+
| etude_id | centre_id | objectif_inclusions |
+----------+-----------+---------------------+
| 1        | 1         | 30                  |
| 1        | 3         | 25                  |
| 4        | 1         | 15                  |
| 4        | 2         | 15                  |
+----------+-----------+---------------------+
4 lignes
```
<!-- /resultat -->

La sous-requête cite `ec`, une table de la requête du dessus : elle est **corrélée**, recalculée pour chaque ligne de `etude_centre`.

## 3. EXISTS et NOT EXISTS

**R7**

```sql
SELECT i.nom, i.prenom
FROM investigateur i
WHERE EXISTS (SELECT 1
              FROM etude_centre ec
              WHERE ec.investigateur_principal_id = i.id);
```
<!-- resultat:20 -->
```text
+----------+---------+
| nom      | prenom  |
+----------+---------+
| Martin   | Claire  |
| Bernard  | Hugo    |
| Petit    | Inès    |
| Robert   | Lucas   |
| Durand   | Sophie  |
| Moreau   | Thomas  |
| Lefèvre  | Camille |
| Garcia   | Antoine |
| Roux     | Léa     |
| Fournier | Julien  |
| Girard   | Manon   |
| Lambert  | Emma    |
| Favre    | Nicolas |
| Müller   | Anna    |
| López    | Carmen  |
| Dubois   | Marc    |
+----------+---------+
16 lignes
```
<!-- /resultat -->

Lecture : « garde l'investigateur s'il **existe** une ligne de `etude_centre` où il est principal ». Équivalent : `WHERE i.id IN (SELECT investigateur_principal_id FROM etude_centre)`.

**R8**

```sql
SELECT c.nom
FROM centre c
WHERE NOT EXISTS (SELECT 1
                  FROM patient p
                  JOIN evenement_indesirable ei ON ei.patient_id = p.id
                  WHERE p.centre_id = c.id
                    AND ei.grave = TRUE);
```
<!-- resultat -->
```text
+-----------------------------+
| nom                         |
+-----------------------------+
| Hospital del Sol            |
| Centre Médical des Ardennes |
+-----------------------------+
2 lignes
```
<!-- /resultat -->

**R9**

1. Avec `NOT IN` :

```sql
SELECT nom, prenom
FROM investigateur
WHERE id NOT IN (SELECT superviseur_id FROM investigateur);
```
<!-- resultat -->
```text
+-----+--------+
| nom | prenom |
+-----+--------+
+-----+--------+
0 ligne
```
<!-- /resultat -->

Aucune ligne ! Les chefs de service ont `superviseur_id` à NULL, donc la liste contient des NULL. `id NOT IN (1, 2, NULL)` revient à `id <> 1 AND id <> 2 AND id <> NULL` ; or `id <> NULL` n'est jamais vrai (il vaut « inconnu »). Toute la condition échoue, pour toutes les lignes.

2. Avec `NOT EXISTS`, pas de piège :

```sql
SELECT i.nom, i.prenom
FROM investigateur i
WHERE NOT EXISTS (SELECT 1 FROM investigateur s WHERE s.superviseur_id = i.id);
```
<!-- resultat:20 -->
```text
+---------+---------+
| nom     | prenom  |
+---------+---------+
| Bernard | Hugo    |
| Petit   | Inès    |
| Robert  | Lucas   |
| Moreau  | Thomas  |
| Lefèvre | Camille |
| Roux    | Léa     |
| Girard  | Manon   |
| Bonnet  | Paul    |
| Lambert | Emma    |
| Müller  | Anna    |
| Sánchez | Javier  |
| Dubois  | Marc    |
+---------+---------+
12 lignes
```
<!-- /resultat -->

Autre correction possible : `NOT IN (SELECT superviseur_id FROM investigateur WHERE superviseur_id IS NOT NULL)`. Règle à retenir : pour « ceux qui n'ont pas de… », préférez `NOT EXISTS`.

## 4. SELECT INTO et tables temporaires

**R10**

1. SQL standard (et SQL Server) : `SELECT … INTO` crée la table et la remplit.

```text
SELECT p.code_patient, e.code AS code_etude, ei.terme, ei.grade
INTO tmp_ei_graves
FROM evenement_indesirable ei
JOIN patient p ON p.id = ei.patient_id
JOIN etude e ON e.id = p.etude_id
WHERE ei.grave = TRUE;
```

MySQL et PostgreSQL :

<!-- exec -->
```sql
CREATE TABLE tmp_ei_graves AS
SELECT p.code_patient, e.code AS code_etude, ei.terme, ei.grade
FROM evenement_indesirable ei
JOIN patient p ON p.id = ei.patient_id
JOIN etude e ON e.id = p.etude_id
WHERE ei.grave = TRUE;
```

Pour une table qui disparaît à la fin de la session : `CREATE TEMPORARY TABLE tmp_ei_graves AS SELECT …`.

2. Comptage par étude :

```sql
SELECT code_etude, COUNT(*) AS nb_graves
FROM tmp_ei_graves
GROUP BY code_etude
ORDER BY nb_graves DESC;
```
<!-- resultat -->
```text
+------------+-----------+
| code_etude | nb_graves |
+------------+-----------+
| CARDIO-01  | 11        |
| DIAB-02    | 6         |
| NEURO-04   | 5         |
| ONCO-03    | 4         |
+------------+-----------+
4 lignes
```
<!-- /resultat -->

3. Une deuxième création échoue : la table existe déjà. Pour ajouter des lignes à une table existante : `INSERT INTO tmp_ei_graves SELECT …`. Seuls les colonnes et les données sont copiées : ni la clé primaire, ni les clés étrangères, ni les index.

Attention en MySQL : `SELECT … INTO` existe, mais range une valeur dans une **variable** (`SELECT COUNT(*) INTO @nb FROM patient;`).

## 5. Agrégats sur plusieurs tables

**R11**

```sql
SELECT e.code,
       COUNT(p.id)                                          AS nb_inclus,
       ROUND(AVG(EXTRACT(YEAR FROM p.date_inclusion) - p.annee_naissance)) AS age_moyen,
       MIN(p.date_inclusion)                                AS premiere,
       MAX(p.date_inclusion)                                AS derniere
FROM etude e
LEFT JOIN patient p ON p.etude_id = e.id AND p.date_inclusion IS NOT NULL
GROUP BY e.code
ORDER BY nb_inclus DESC;
```
<!-- resultat -->
```text
+-----------+-----------+-----------+------------+------------+
| code      | nb_inclus | age_moyen | premiere   | derniere   |
+-----------+-----------+-----------+------------+------------+
| CARDIO-01 | 112       | 65        | 2024-04-20 | 2025-10-13 |
| DIAB-02   | 49        | 58        | 2025-03-03 | 2026-06-04 |
| NEURO-04  | 30        | 32        | 2023-02-04 | 2023-07-14 |
| ONCO-03   | 21        | 70        | 2025-07-28 | 2026-06-11 |
| DERM-05   | 0         | NULL      | NULL       | NULL       |
+-----------+-----------+-----------+------------+------------+
5 lignes
```
<!-- /resultat -->

- `LEFT JOIN` pour garder `DERM-05`, qui n'a aucun patient.
- La condition `date_inclusion IS NOT NULL` va dans le `ON` : dans le `WHERE`, elle éliminerait la ligne de `DERM-05` (où `p.date_inclusion` vaut NULL).
- `COUNT(p.id)` donne 0 à `DERM-05` ; `COUNT(*)` donnerait 1 (la ligne complétée par des NULL).

**R12**

La version fausse, qui multiplie les lignes :

```sql
SELECT e.code, COUNT(ec.centre_id) AS nb_centres, COUNT(p.id) AS nb_patients
FROM etude e
LEFT JOIN etude_centre ec ON ec.etude_id = e.id
LEFT JOIN patient p ON p.etude_id = e.id
GROUP BY e.code;
```
<!-- resultat -->
```text
+-----------+------------+-------------+
| code      | nb_centres | nb_patients |
+-----------+------------+-------------+
| CARDIO-01 | 680        | 680         |
| DERM-05   | 2          | 0           |
| DIAB-02   | 256        | 256         |
| NEURO-04  | 64         | 64          |
| ONCO-03   | 90         | 90          |
+-----------+------------+-------------+
5 lignes
```
<!-- /resultat -->

Chaque centre est répété autant de fois qu'il y a de patients dans l'étude (et inversement) : les deux comptages valent le produit. Correction avec `DISTINCT` :

```sql
SELECT e.code,
       COUNT(DISTINCT ec.centre_id) AS nb_centres,
       COUNT(DISTINCT p.id)         AS nb_patients
FROM etude e
LEFT JOIN etude_centre ec ON ec.etude_id = e.id
LEFT JOIN patient p ON p.etude_id = e.id
GROUP BY e.code;
```
<!-- resultat -->
```text
+-----------+------------+-------------+
| code      | nb_centres | nb_patients |
+-----------+------------+-------------+
| CARDIO-01 | 5          | 136         |
| DERM-05   | 2          | 0           |
| DIAB-02   | 4          | 64          |
| NEURO-04  | 2          | 32          |
| ONCO-03   | 3          | 30          |
+-----------+------------+-------------+
5 lignes
```
<!-- /resultat -->

`DISTINCT` sauve les comptages, pas les sommes ni les moyennes : pour celles-là, agrégez chaque table à part dans une sous-requête.

**R13**

```sql
SELECT c.nom, COUNT(*) AS nb_ei, MAX(ei.grade) AS grade_max
FROM centre c
JOIN patient p ON p.centre_id = c.id
JOIN evenement_indesirable ei ON ei.patient_id = p.id
GROUP BY c.nom
HAVING COUNT(*) >= 20
ORDER BY nb_ei DESC;
```
<!-- resultat -->
```text
+-----------------------------+-------+-----------+
| nom                         | nb_ei | grade_max |
+-----------------------------+-------+-----------+
| Clinique du Val de Loire    | 57    | 4         |
| Hôpital Saint-Roch          | 44    | 4         |
| CHU Atlantique              | 43    | 4         |
| Centre Hospitalier du Rhône | 28    | 4         |
+-----------------------------+-------+-----------+
4 lignes
```
<!-- /resultat -->

`HAVING` : la condition porte sur un agrégat, calculé **après** le regroupement. `WHERE` filtre les lignes **avant**.

## 6. Questions pièges

**Q1** : Erreur. Les deux `SELECT` n'ont pas le même nombre de colonnes (2 et 1).

**Q2** : `MINUS`.

**Q3** : `COUNT(*)` donne 1 (la ligne complétée par des NULL est comptée) ; `COUNT(p.id)` donne 0 (les NULL sont ignorés).

**Q4** : Non, un agrégat ne va jamais dans le `WHERE`. On écrit `HAVING COUNT(*) > 5` après le `GROUP BY` (ou on passe par une sous-requête).

**Q5** : Rien. `EXISTS` ne regarde que l'existence d'au moins une ligne, jamais son contenu. `SELECT 1` est une convention.
