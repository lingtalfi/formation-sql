# Examen blanc : corrigé expliqué

> Pour chaque requête : la **démarche**, la solution avec son résultat sur la base, et le **piège** à éviter. Pour chaque question : la bonne réponse et pourquoi les autres sont fausses.
> **La certification évalue le SQL standard** : c'est la réponse attendue à l'examen. Les variantes propres à MySQL (ou à un autre logiciel) citées dans les pièges sont données en complément.
> Pour aller plus loin : la [série d'entraînement](entrainement-certification.md), au même format, avec son [corrigé expliqué](entrainement-certification-corrige.md).

## Partie A : Cas pratique

**A1.**

*Démarche.* Tout est dans la table `etude` : aucune jointure. On filtre sur le promoteur et on trie par date de début.

```sql
SELECT code, titre, phase, statut
FROM etude
WHERE promoteur = 'Laboratoires Alvéa'
ORDER BY date_debut;
```
<!-- resultat -->
```text
+-----------+-------------------------------------------------------------+-------+-------------+
| code      | titre                                                       | phase | statut      |
+-----------+-------------------------------------------------------------+-------+-------------+
| CARDIO-01 | Effet de la molécule KX-12 sur l'hypertension artérielle    | III   | suivi       |
| ONCO-03   | Tolérance de l'immunothérapie OX-3 dans le cancer du poumon | II    | recrutement |
+-----------+-------------------------------------------------------------+-------+-------------+
2 lignes
```
<!-- /resultat -->

*Piège.* Le texte comparé doit être exact, accents compris : `'Laboratoires Alvéa'`. Les textes s'écrivent entre apostrophes ; les guillemets doubles désignent des noms de colonnes en SQL standard et dans PostgreSQL.

**A2.**

*Démarche.* Deux comptages sur deux tables différentes : les centres sont dans `etude_centre`, les patients dans `patient`. Le plus sûr est une **sous-requête par comptage** dans le `SELECT`, reliée à l'étude en cours par `e.id` (sous-requête corrélée). `COUNT(date_inclusion)` ne compte que les patients inclus, car il ignore les NULL des échecs de screening.

```sql
SELECT e.code,
       (SELECT COUNT(*) FROM etude_centre ec WHERE ec.etude_id = e.id)          AS nb_centres,
       (SELECT COUNT(date_inclusion) FROM patient p WHERE p.etude_id = e.id)    AS nb_inclus
FROM etude e
WHERE e.promoteur = 'Laboratoires Alvéa'
ORDER BY e.code;
```
<!-- resultat -->
```text
+-----------+------------+-----------+
| code      | nb_centres | nb_inclus |
+-----------+------------+-----------+
| CARDIO-01 | 5          | 112       |
| ONCO-03   | 3          | 21        |
+-----------+------------+-----------+
2 lignes
```
<!-- /resultat -->

*Piège.* Avec deux `JOIN` dans la même requête (vers `etude_centre` et vers `patient`), les lignes se multiplient : chaque centre serait compté autant de fois qu'il y a de patients. Il faudrait alors `COUNT(DISTINCT …)` partout. Les sous-requêtes évitent le problème.

**A3.**

*Démarche.* « Sorti prématurément » = une date de sortie renseignée **et** un motif autre que la fin normale de l'étude. Le promoteur est dans `etude`, la ville dans `centre` : deux jointures depuis `patient`.

```sql
SELECT p.code_patient, e.code AS etude, c.ville, p.date_sortie, p.motif_sortie
FROM patient p
JOIN etude  e ON p.etude_id  = e.id
JOIN centre c ON p.centre_id = c.id
WHERE e.promoteur = 'Laboratoires Alvéa'
  AND p.date_sortie IS NOT NULL
  AND p.motif_sortie <> 'fin d''étude'
ORDER BY p.date_sortie, p.code_patient;
```
<!-- resultat:30 -->
```text
+-------------------+-----------+-------------+-------------+-------------------------+
| code_patient      | etude     | ville       | date_sortie | motif_sortie            |
+-------------------+-----------+-------------+-------------+-------------------------+
| CARDIO-01-C03-003 | CARDIO-01 | Montpellier | 2024-07-27  | événement indésirable   |
| CARDIO-01-C03-004 | CARDIO-01 | Montpellier | 2024-08-07  | retrait du consentement |
| CARDIO-01-C02-002 | CARDIO-01 | Nantes      | 2024-10-29  | perdu de vue            |
| CARDIO-01-C03-018 | CARDIO-01 | Montpellier | 2025-03-10  | retrait du consentement |
| CARDIO-01-C02-009 | CARDIO-01 | Nantes      | 2025-03-25  | retrait du consentement |
| CARDIO-01-C03-017 | CARDIO-01 | Montpellier | 2025-04-02  | retrait du consentement |
| CARDIO-01-C01-018 | CARDIO-01 | Tours       | 2025-06-02  | perdu de vue            |
| CARDIO-01-C01-010 | CARDIO-01 | Tours       | 2025-06-13  | retrait du consentement |
| CARDIO-01-C01-016 | CARDIO-01 | Tours       | 2025-07-06  | perdu de vue            |
| CARDIO-01-C06-011 | CARDIO-01 | Genève      | 2025-07-11  | retrait du consentement |
| CARDIO-01-C01-014 | CARDIO-01 | Tours       | 2025-08-21  | retrait du consentement |
| ONCO-03-C02-002   | ONCO-03   | Nantes      | 2025-09-11  | événement indésirable   |
| CARDIO-01-C01-037 | CARDIO-01 | Tours       | 2025-09-15  | perdu de vue            |
| CARDIO-01-C01-028 | CARDIO-01 | Tours       | 2025-09-24  | retrait du consentement |
| CARDIO-01-C01-033 | CARDIO-01 | Tours       | 2025-11-01  | retrait du consentement |
| CARDIO-01-C03-023 | CARDIO-01 | Montpellier | 2025-11-13  | retrait du consentement |
| CARDIO-01-C03-027 | CARDIO-01 | Montpellier | 2025-11-14  | retrait du consentement |
| ONCO-03-C06-001   | ONCO-03   | Genève      | 2025-11-26  | événement indésirable   |
| ONCO-03-C02-006   | ONCO-03   | Nantes      | 2025-12-24  | perdu de vue            |
| ONCO-03-C04-004   | ONCO-03   | Lyon        | 2026-02-16  | retrait du consentement |
| ONCO-03-C04-008   | ONCO-03   | Lyon        | 2026-06-12  | événement indésirable   |
+-------------------+-----------+-------------+-------------+-------------------------+
21 lignes
```
<!-- /resultat -->

*Piège.* L'apostrophe dans un texte se double : `'fin d''étude'`. Et la condition `date_sortie IS NOT NULL` est utile : elle rend l'intention claire, même si `motif_sortie <> …` exclut déjà les NULL (une comparaison avec NULL n'est jamais vraie).

**A4.**

*Démarche.* « En incluant les combinaisons à 0 » : il faut fabriquer toutes les combinaisons étude × bras, même celles sans aucun EI. On crée la liste des deux bras (une petite table dérivée avec `UNION`), on la croise avec les études (`CROSS JOIN`), puis on rattache patients et EI graves par des `LEFT JOIN`. On compte enfin `COUNT(ei.id)`, qui vaut 0 quand aucun EI n'est rattaché.

```sql
SELECT e.code AS etude, b.bras, COUNT(ei.id) AS nb_ei_graves
FROM etude e
CROSS JOIN (SELECT 'traitement' AS bras UNION SELECT 'placebo') b
LEFT JOIN patient p                ON p.etude_id = e.id AND p.bras = b.bras
LEFT JOIN evenement_indesirable ei ON ei.patient_id = p.id AND ei.grave = TRUE
WHERE e.promoteur = 'Laboratoires Alvéa'
GROUP BY e.code, b.bras
ORDER BY e.code, b.bras;
```
<!-- resultat -->
```text
+-----------+------------+--------------+
| etude     | bras       | nb_ei_graves |
+-----------+------------+--------------+
| CARDIO-01 | placebo    | 5            |
| CARDIO-01 | traitement | 6            |
| ONCO-03   | placebo    | 4            |
| ONCO-03   | traitement | 0            |
+-----------+------------+--------------+
4 lignes
```
<!-- /resultat -->

*Piège.* Le filtre `ei.grave = TRUE` doit être dans le `ON` du `LEFT JOIN`, pas dans le `WHERE`. Dans le `WHERE`, il éliminerait les lignes sans EI (où `ei.grave` est NULL) : le `LEFT JOIN` redeviendrait une jointure interne et les combinaisons à 0 disparaîtraient.

**A5.**

*Démarche.* L'objectif d'inclusion **par centre** est dans `etude_centre` : on part de cette table. On rattache les patients par un `LEFT JOIN` sur les **deux** colonnes (étude et centre), car un même centre participe à plusieurs études. Taux = inclus / objectif × 100, trié du plus fort au plus faible, et on garde la première ligne.

```sql
SELECT e.code AS etude, c.nom AS centre, ec.objectif_inclusions,
       COUNT(p.date_inclusion) AS inclus,
       ROUND(100.0 * COUNT(p.date_inclusion) / ec.objectif_inclusions, 1) AS atteinte_pct
FROM etude_centre ec
JOIN etude  e ON ec.etude_id  = e.id
JOIN centre c ON ec.centre_id = c.id
LEFT JOIN patient p ON p.etude_id = ec.etude_id AND p.centre_id = ec.centre_id
WHERE e.promoteur = 'Laboratoires Alvéa'
GROUP BY e.code, c.nom, ec.objectif_inclusions
ORDER BY atteinte_pct DESC
LIMIT 1;
```
<!-- resultat -->
```text
+-----------+--------------------------+---------------------+--------+--------------+
| etude     | centre                   | objectif_inclusions | inclus | atteinte_pct |
+-----------+--------------------------+---------------------+--------+--------------+
| CARDIO-01 | Clinique du Val de Loire | 30                  | 33     | 110.0        |
+-----------+--------------------------+---------------------+--------+--------------+
1 ligne
```
<!-- /resultat -->

*Pièges.* 1) Écrivez `100.0 *` : dans PostgreSQL, un entier divisé par un entier donne un entier (le résultat est tronqué, sans erreur). 2) `LIMIT 1` est propre à MySQL et PostgreSQL ; en SQL standard : `FETCH FIRST 1 ROWS ONLY`. 3) En cas d'égalité entre deux centres, `FETCH FIRST 1 ROWS WITH TIES` les garde tous les deux.

**A6.**

*Démarche.* Une visite manquée = une date prévue passée (avant le 30/06/2026) **et** aucune date de réalisation. Il faut quatre tables : `visite` (dates), `patient` (code), `etude` (promoteur, code), `centre` (nom). Le retard est l'écart en jours entre le 30/06/2026 et la date prévue.

<!-- exec -->
```sql
CREATE OR REPLACE VIEW v_alvea_visites_manquees AS
SELECT e.code AS etude, c.nom AS centre, p.code_patient, v.type_visite, v.date_prevue,
       DATEDIFF('2026-06-30', v.date_prevue) AS jours_retard
FROM visite v
JOIN patient p ON v.patient_id = p.id
JOIN etude   e ON p.etude_id   = e.id
JOIN centre  c ON p.centre_id  = c.id
WHERE e.promoteur = 'Laboratoires Alvéa'
  AND v.date_prevue < '2026-06-30'
  AND v.date_realisee IS NULL;
```

```sql
SELECT * FROM v_alvea_visites_manquees ORDER BY jours_retard DESC, code_patient LIMIT 5;
```
<!-- resultat -->
```text
+-----------+--------------------------+-------------------+-------------+-------------+--------------+
| etude     | centre                   | code_patient      | type_visite | date_prevue | jours_retard |
+-----------+--------------------------+-------------------+-------------+-------------+--------------+
| CARDIO-01 | CHU Atlantique           | CARDIO-01-C02-002 | V1          | 2024-05-20  | 771          |
| CARDIO-01 | Clinique du Val de Loire | CARDIO-01-C01-003 | V2          | 2024-06-15  | 745          |
| CARDIO-01 | Clinique du Val de Loire | CARDIO-01-C01-004 | V1          | 2024-07-08  | 722          |
| CARDIO-01 | Hôpital Saint-Roch       | CARDIO-01-C03-004 | V2          | 2024-08-07  | 692          |
| CARDIO-01 | Clinique du Val de Loire | CARDIO-01-C01-007 | V2          | 2024-08-27  | 672          |
+-----------+--------------------------+-------------------+-------------+-------------+--------------+
5 lignes
```
<!-- /resultat -->

*Pièges.* `DATEDIFF` est une fonction MySQL. Dans PostgreSQL, on soustrait directement deux dates : `DATE '2026-06-30' - v.date_prevue` donne le nombre de jours. `CREATE OR REPLACE VIEW` n'est pas standard non plus : à l'examen, `CREATE VIEW` suffit.

**A7.**

*Démarche.* La vue s'interroge comme une table. On regroupe par centre, puis on ne garde que les groupes d'au moins 5 visites : un filtre sur un résultat de comptage, donc `HAVING`.

```sql
SELECT centre, COUNT(*) AS nb_manquees
FROM v_alvea_visites_manquees
GROUP BY centre
HAVING COUNT(*) >= 5
ORDER BY nb_manquees DESC, centre;
```
<!-- resultat -->
```text
+-----------------------------+-------------+
| centre                      | nb_manquees |
+-----------------------------+-------------+
| CHU Atlantique              | 18          |
| Clinique du Val de Loire    | 14          |
| Centre Hospitalier du Rhône | 9           |
| Clinique du Léman           | 8           |
| Hôpital Saint-Roch          | 8           |
+-----------------------------+-------------+
5 lignes
```
<!-- /resultat -->

*Piège.* `WHERE COUNT(*) >= 5` est refusé : le `WHERE` agit avant le regroupement, quand les comptages n'existent pas encore. Et « au moins 5 » s'écrit `>= 5`.

**A8.**

*Démarche.* On ouvre une transaction, on met à jour **une seule** étude en la ciblant par son code (unique), on vérifie avec un `SELECT`, puis on valide par `COMMIT`.

<!-- exec -->
```sql
START TRANSACTION;
```

```sql
UPDATE etude SET objectif_inclusions = 75 WHERE code = 'ONCO-03';
```
<!-- resultat -->
```text
Requête OK, 1 ligne affectée
```
<!-- /resultat -->

```sql
SELECT code, objectif_inclusions FROM etude WHERE code = 'ONCO-03';
```
<!-- resultat -->
```text
+---------+---------------------+
| code    | objectif_inclusions |
+---------+---------------------+
| ONCO-03 | 75                  |
+---------+---------------------+
1 ligne
```
<!-- /resultat -->

<!-- exec -->
```sql
COMMIT;
```

*Piège.* Un `UPDATE` sans `WHERE` modifie toutes les lignes, sans erreur. Tant que le `COMMIT` n'est pas fait, les autres sessions ne voient pas la modification, et un `ROLLBACK` l'annulerait.

---

## Partie B : Réponses expliquées

**B1. c.** Le LDD (langage de définition des données) crée ou modifie la **structure** : `CREATE`, `ALTER`, `DROP`. `SELECT` interroge les données, `UPDATE` les modifie (langage de manipulation), `COMMIT` valide une transaction.

**B2. b, c.** Une clé primaire identifie chaque ligne de façon unique et n'est **jamais** NULL (a faux). Elle peut être composée de plusieurs colonnes, comme `(etude_id, centre_id)` dans `etude_centre`. Une table n'a qu'**une** clé primaire (d faux), mais peut avoir plusieurs contraintes `UNIQUE`.

**B3. c.** (0,n) des deux côtés = une association plusieurs-à-plusieurs. Une clé étrangère ne peut contenir qu'une valeur : il faut une table d'association, dont la clé primaire est le couple des deux identifiants. C'est exactement `etude_centre`.

**B4. b.** `DECIMAL(8,2)` : 8 chiffres dont 2 après la virgule, valeur **exacte**. `FLOAT` est approché (des erreurs d'arrondi apparaissent dans les sommes), `VARCHAR` empêche les calculs, `INT` perd les centimes.

**B5. a, c.** `NOT NULL` interdit NULL, et `PRIMARY KEY` l'implique. `UNIQUE` accepte NULL ; une clé étrangère aussi, pour un lien facultatif (comme `investigateur.superviseur_id`, NULL pour un chef de service).

**B6. b) 7.** `COUNT(colonne)` ignore les NULL : 10 lignes - 3 NULL = 7. `COUNT(*)` aurait donné 10.

**B7. b) 10.** `AVG` ignore aussi les NULL : 70 / 7 = 10, et non 70 / 10. Pour compter les NULL comme des zéros : `AVG(COALESCE(montant, 0))`, qui donnerait 7.

**B8. c) Aucune ligne.** Une comparaison avec NULL (`= NULL`, `<> NULL`) vaut toujours « inconnu », jamais « vrai » : aucune ligne n'est retenue, et sans erreur. La bonne écriture : `IS NULL`.

**B9. a, b, d.** `BETWEEN` inclut ses deux bornes : a) est sa définition. b) est équivalent pour un entier. d) « pas en dehors des bornes » revient au même. c) exclut 2 et 4 : faux.

**B10. b.** Dans `LIKE`, `_` remplace exactement un caractère et `%` une suite quelconque (même vide). `'_a%'` = un caractère, puis « a », puis n'importe quoi.

**B11. b) HAVING.** `WHERE` filtre les lignes **avant** le regroupement ; `HAVING` filtre les groupes **après**, et peut donc utiliser `COUNT`, `SUM`…

**B12. b.** Après `GROUP BY etude_id`, il reste une ligne par étude : quel `sexe` afficher, alors que l'étude a des hommes et des femmes ? Toute colonne du `SELECT` doit être dans le `GROUP BY` ou dans une fonction d'agrégat.

**B13. b.** Ordre logique : `FROM` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `ORDER BY`. Cet ordre explique deux règles : pas d'agrégat dans le `WHERE`, et un alias du `SELECT` n'est connu que dans l'`ORDER BY`.

**B14. c.** `FETCH FIRST 5 ROWS ONLY` est la syntaxe standard. `LIMIT` : MySQL et PostgreSQL ; `TOP` : SQL Server ; `ROWNUM` : Oracle.

**B15. d) 24.** Le `CROSS JOIN` (produit cartésien) associe chaque ligne de A à chaque ligne de B : 4 × 6.

**B16. b.** Le `LEFT JOIN` garde toutes les lignes de la table de gauche, ici `etude`, même sans patient. a) perd les études sans patient, c) garde tous les patients (pas toutes les études), d) est un produit cartésien.

**B17. a, b, c.** a) anti-jointure : on garde les centres où le `LEFT JOIN` n'a rien trouvé. b) fonctionne ici parce que `patient.centre_id` n'est jamais NULL (sinon `NOT IN` ne renverrait rien). c) `NOT EXISTS`, la forme la plus sûre. d) une jointure interne ne produit jamais `p.id` NULL : aucune ligne.

**B18. c.** Le `FULL OUTER JOIN` garde toutes les lignes des deux tables, avec des NULL là où il n'y a pas de correspondance. MySQL ne le connaît pas (on combine un `LEFT JOIN` et un `RIGHT JOIN` avec `UNION`) ; PostgreSQL oui.

**B19. b.** La table est jointe avec elle-même grâce à deux alias. Exemple : un investigateur et son superviseur, tous deux dans `investigateur`.

**B20. b.** `UNION` supprime les doublons : chaque ville une seule fois. `UNION ALL` les garderait (chaque ville deux fois).

**B21. b.** `SELECT … INTO nouvelle_table` crée une table en SQL Server (et dans PostgreSQL) ; MySQL réserve `SELECT … INTO` aux variables et aux fichiers. L'écriture portable est `CREATE TABLE archive AS SELECT …`.

**B22. b.** Une table temporaire n'existe que pour la session qui l'a créée, et disparaît à la fin de cette session.

**B23. b.** Le `WHERE` n'est pas obligatoire : sans lui, **toutes** les lignes sont modifiées, sans erreur ni avertissement.

**B24. a, c.** a) `id` est automatique et `pays` prend sa valeur par défaut. c) donne toutes les valeurs explicitement. b) sans liste de colonnes, il faut une valeur pour **chaque** colonne (4) : 2 valeurs, erreur. d) `INSERT … SET` est propre à MySQL.

**B25. b.** C'est l'intégrité référentielle : des patients et des lignes d'`etude_centre` référencent cette étude par clé étrangère. Il faut d'abord supprimer ou rattacher ailleurs ces lignes (ou avoir déclaré `ON DELETE CASCADE`).

**B26. b.** `ROLLBACK` annule tout ce qui a été fait depuis `START TRANSACTION` : la table est inchangée. Attention : en MySQL, `TRUNCATE` et `DROP` valident implicitement et ne s'annulent pas.

**B27. b, c, d.** Une vue est une requête enregistrée : elle ne stocke pas de données (a faux), s'interroge comme une table, reflète toujours l'état actuel des tables et peut contenir jointures et agrégats. Seule une vue « matérialisée » stocke une copie.

**B28. b.** `WITH CHECK OPTION` refuse toute insertion ou modification via la vue qui sortirait du `WHERE` de la vue. `WITH READ ONLY` (Oracle) interdit toute modification ; `WITH GRANT OPTION` concerne les droits d'accès.

**B29. b.** `COALESCE` renvoie la première valeur non NULL, de gauche à droite : `'a'`.

**B30. b.** Après `IN`, la sous-requête renvoie une liste de valeurs : **une** colonne, et autant de lignes qu'on veut. « Une seule valeur » n'est exigé qu'après `=`, `<`, `>`…

**Barème (format de la certification ENI RS7205)** : note sur 1000. Partie A : 87,5 points par cas pratique (700 points) ; partie B : 10 points par question (300 points, réponse entièrement juste exigée pour les QCM). Certificat à partir de 700 / 1000. Sources : fiche France compétences RS7205 et fiche ENI (liens en tête de l'examen blanc).
