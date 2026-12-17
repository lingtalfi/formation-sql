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

**Comment la lire**
- Premier `SELECT` : les villes qui ont au moins un centre dans une étude Alvéa. Deux jointures, car la ville est dans `centre`, le promoteur dans `etude`, et `etude_centre` fait le lien.
- Second `SELECT` : la même requête, avec Biomédix.
- `INTERSECT` ne garde que les villes présentes dans les deux listes.

**À expliquer**
- Les deux `SELECT` doivent renvoyer le même nombre de colonnes, de types compatibles (ici une seule : `ville`).
- `INTERSECT` retire les doublons : Tours n'apparaît qu'une fois, même avec plusieurs centres.
- Piège : `WHERE e.promoteur IN ('Laboratoires Alvéa', 'Biomédix')` veut dire **OU**, pas ET (presque toutes les villes sortent). Et `promoteur = 'Alvéa' AND promoteur = 'Biomédix'` renvoie toujours 0 ligne : une ligne n'a qu'un promoteur. Il faut comparer **plusieurs lignes**, d'où `INTERSECT`.
- Autre écriture acceptée, sans `INTERSECT` : filtrer avec ce `IN`, puis `GROUP BY c.ville HAVING COUNT(DISTINCT e.promoteur) = 2`.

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

**Comment la lire**
- Premier `SELECT` : les centres qui participent à une étude.
- Second `SELECT` : les centres qui ont au moins un patient.
- `EXCEPT` garde ceux de la première liste absents de la seconde.

**À expliquer**
- **L'ordre compte** : `patient EXCEPT etude_centre` donnerait les centres qui ont des patients sans participer à une étude (aucun).
- Sous Oracle, `EXCEPT` s'appelle **`MINUS`**.
- Même résultat avec `NOT EXISTS` (voir R8) :

```sql
SELECT DISTINCT ec.centre_id FROM etude_centre ec
WHERE NOT EXISTS (SELECT 1 FROM patient p WHERE p.centre_id = ec.centre_id);
```
- Troisième écriture, avec `LEFT JOIN` : on garde les lignes de gauche restées sans patient.

```sql
SELECT DISTINCT ec.centre_id
FROM etude_centre ec
LEFT JOIN patient p ON p.centre_id = ec.centre_id
WHERE p.id IS NULL;
```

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

**Comment la lire**
- Premier `SELECT` : les patients qui ont eu au moins un événement.
- Second `SELECT` : ceux qui ont eu au moins un événement grave.
- `EXCEPT` : ceux qui n'ont eu que des événements non graves.
- Pour compter, la requête passe dans le `FROM` : c'est une **table dérivée**, l'alias (`t`) y est obligatoire.

**Les deux pièges**
- **Partir de la bonne table** : avec `SELECT id FROM patient`, on prendrait aussi les patients sans aucun événement.
- **Comparer la bonne colonne** : dans `evenement_indesirable`, `id` est le numéro de l'événement, pas du patient. Le SGBD ne vérifie que le nombre et le type des colonnes, pas leur sens : la requête tournerait sans erreur, avec un résultat faux.

**Ce que contient `evenement_indesirable`**
- Une ligne = **un événement**. Tout patient qui y figure a donc eu au moins un événement.
- Un patient y apparaît **une fois par événement** : pour lister des patients, il faut retirer les doublons (`DISTINCT`, ou `EXCEPT` / `INTERSECT` qui le font d'office).
- Un patient sans événement **n'y figure pas** : pour le trouver, partir de `patient` (`NOT EXISTS` ou `LEFT JOIN … IS NULL`).
- « A eu un événement » ne veut pas dire « grave » : la gravité est dans la colonne `grave`, ligne par ligne.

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

**Comment la lire**
- La sous-requête calcule la moyenne des objectifs. Elle renvoie **une seule valeur** : 78.
- La requête principale garde les études au-dessus : c'est comme écrire `WHERE objectif_inclusions > 78`.

**À expliquer**
- `WHERE objectif_inclusions > AVG(objectif_inclusions)` est **interdit** : pas d'agrégat dans le `WHERE`. La sous-requête contourne cette interdiction.
- Une sous-requête à une seule valeur s'utilise avec `=`, `>`, `<`. Si elle renvoyait plusieurs lignes, ces opérateurs provoqueraient une erreur : il faudrait `IN` (R5).
- Elle est **imbriquée** (non corrélée) : elle ne dépend pas de la requête du dessus et tourne une seule fois.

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

**Comment la lire**
- La sous-requête renvoie la **liste** des `id` des centres de Lyon, d'où le `IN`.
- La requête principale garde les patients dont le `centre_id` est dans cette liste.
- `date_inclusion IS NOT NULL` : seulement les patients **inclus** (les autres sont sélectionnés, pas encore inclus).

**À expliquer**
- **`=` au lieu de `IN`** : ça marche tant que Lyon n'a qu'un centre, puis ça plante (« la sous-requête renvoie plus d'une ligne ») dès qu'il y en a deux. Avec une sous-requête, `IN` est le choix sûr.
- Même résultat avec une jointure ; à l'examen, on impose parfois l'une ou l'autre forme :

```sql
SELECT p.code_patient
FROM patient p
JOIN centre c ON c.id = p.centre_id
WHERE c.ville = 'Lyon' AND p.date_inclusion IS NOT NULL;
```
- Encore une sous-requête **imbriquée**. R6 sera **corrélée**.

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

**Comment la lire**
- La requête principale parcourt `etude_centre` ligne par ligne : un couple (étude, centre) et son objectif.
- La sous-requête compte les patients inclus **pour ce couple-là** : elle cite `ec.etude_id` et `ec.centre_id`, qui viennent de la requête du dessus.
- Pour chaque ligne, on compare l'objectif au nombre compté ; la ligne est gardée si l'objectif est atteint.

**Imbriquée ou corrélée (la notion clé)**
- **Imbriquée** (R4, R5) : la sous-requête ne dépend de rien, on peut l'exécuter seule. Elle tourne **une fois**.
- **Corrélée** (R6) : elle cite une table de la requête du dessus (ici `ec`). Exécutée seule, elle plante (`ec` n'existe pas). Elle tourne **une fois par ligne**.
- Pour la reconnaître : un alias venu de l'extérieur dans la sous-requête.

**À quoi sert une corrélée** : poser une question **différente pour chaque ligne**. Une non corrélée pose une seule question pour tout le monde. Exemple : les patients nés avant la moyenne **de leur propre étude** (le seuil change à chaque ligne) :

```sql
SELECT p.code_patient
FROM patient p
WHERE p.annee_naissance < (SELECT AVG(p2.annee_naissance)
                           FROM patient p2
                           WHERE p2.etude_id = p.etude_id);
```
Trois usages typiques : `EXISTS` / `NOT EXISTS` (de loin le plus fréquent), comparer une ligne à son propre groupe, comparer à un compte propre à la ligne (R6). Défaut : en principe recalculée pour chaque ligne, donc parfois lente (les SGBD l'optimisent souvent).

Phrase à retenir : une non corrélée se calcule **une fois, avant** la requête ; une corrélée se calcule **pour chaque ligne**, avec les valeurs de cette ligne.

**À expliquer**
- Les alias sont indispensables : sans `ec` et `p`, on ne sait pas de quel `etude_id` on parle.
- `COUNT(*)` renvoie toujours une valeur (0 si aucun patient) : la comparaison marche aussi pour un couple sans patient.
- `EXISTS` (R7) s'utilise presque toujours avec une sous-requête corrélée.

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

**Comment la lire**
- « Garde l'investigateur s'il **existe** au moins une ligne de `etude_centre` où il est investigateur principal. »
- La sous-requête est **corrélée** : elle cite `i.id`, l'investigateur en cours d'examen.

**À expliquer**
- `EXISTS` répond seulement vrai ou faux : il ne regarde pas les valeurs renvoyées. `SELECT 1` est une convention ; `SELECT *` donnerait le même résultat (question piège Q5).
- La sous-requête renvoie **des lignes**, pas une valeur : une ligne `1` par correspondance trouvée, ou **zéro ligne** (pas NULL). `EXISTS` vaut vrai s'il y a **au moins une ligne**, même une ligne qui contient NULL (`SELECT NULL …`). C'est pour ça que les NULL ne le piègent pas.
- Ne pas confondre avec R4 : une sous-requête placée après `=` ou `>` renvoie une **valeur**, et NULL si elle ne trouve rien.
- Le SGBD s'arrête dès la première ligne trouvée : un investigateur principal de 3 études n'apparaît qu'une fois, sans `DISTINCT`. Une jointure, elle, le répéterait 3 fois.
- Équivalent avec `IN` : `WHERE i.id IN (SELECT investigateur_principal_id FROM etude_centre)`.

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

**Comment la lire**
- « Garde le centre s'il **n'existe aucun** patient de ce centre avec un événement grave. »
- La sous-requête joint `patient` et `evenement_indesirable`, puis se rattache au centre en cours par `p.centre_id = c.id` (corrélée).

**À expliquer**
- `NOT EXISTS` est la forme naturelle de « ceux qui n'ont pas de… ».
- Un centre sans aucun patient sort aussi : il n'existe chez lui aucun événement grave. C'est logique, mais à signaler.
- Erreur fréquente : oublier la condition de corrélation (`p.centre_id = c.id`). La sous-requête cherche alors un événement grave n'importe où dans la base : elle en trouve, et aucun centre ne sort.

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

**À expliquer**
- Faire écrire la version `NOT IN` **avant** d'expliquer, et demander pourquoi elle renvoie 0 ligne. C'est la question d'examen la plus probable.
- Le raisonnement : la liste contient des NULL (les chefs de service n'ont pas de superviseur) ; `id <> NULL` vaut « inconnu », jamais vrai ; un seul « inconnu » dans un `AND` suffit à faire échouer la condition, pour toutes les lignes.
- `NOT EXISTS` n'a pas ce problème : il cherche une ligne, il ne compare pas à une liste.
- `IN` (sans `NOT`) n'a pas ce piège : un NULL dans la liste ne gêne pas.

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

**À expliquer**
- `SELECT … INTO t` est la syntaxe du **SQL standard et de SQL Server** ; en **PostgreSQL** (la base de l'e-learning) et MySQL, on écrit `CREATE TABLE t AS SELECT …`. À l'examen ENI, les deux peuvent apparaître.
- La table **ne doit pas exister** avant ; pour ajouter des lignes à une table existante : `INSERT INTO … SELECT`.
- Seules les colonnes et les données sont copiées : **ni clé primaire, ni clés étrangères, ni index**.
- `TEMPORARY` : la table disparaît à la fin de la session (utile pour un calcul intermédiaire).
- Intérêt : on fait une fois la requête lourde (3 tables), puis on interroge le résultat simplement.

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

**À expliquer**
- Chaque agrégat se calcule **par groupe** (une ligne par étude grâce au `GROUP BY`).
- Règle du `GROUP BY` : toute colonne du `SELECT` qui n'est pas dans un agrégat doit être dans le `GROUP BY` (ici `e.code`).
- `MIN` et `MAX` marchent aussi sur les dates (la plus ancienne, la plus récente).
- Les agrégats ignorent les NULL (sauf `COUNT(*)`) : `AVG` ne divise que par les valeurs présentes ; pour `DERM-05`, tout est NULL, sauf `COUNT(p.id)` qui vaut 0.
- `EXTRACT(YEAR FROM …)` marche en PostgreSQL et en MySQL ; `YEAR()` est propre à MySQL.
- **`JOIN` ou `LEFT JOIN` ?** Se demander : « est-ce que je veux voir aussi les lignes de gauche qui n'ont **aucune** correspondance ? » Oui (« y compris les études sans patient », « 0 pour… ») : `LEFT JOIN`. Non : `JOIN`. Un `LEFT JOIN` mis par réflexe ajoute des lignes pleines de NULL, fausse un `COUNT(*)` et cache l'intention de la requête.
- Piège : une condition sur la table de droite dans le `WHERE` (`WHERE p.bras = 'A'`) élimine les lignes NULL et transforme le `LEFT JOIN` en simple `JOIN`. Pour garder le `LEFT JOIN`, elle va dans le `ON`.
- **Table de gauche** = celle écrite **avant** `LEFT JOIN` (celle du `FROM`) ; table de droite = celle écrite après. L'ordre dans le `ON` ne compte pas. Avec plusieurs jointures, « la gauche » est tout ce qui a été construit avant. Test : « je veux tous les **quoi** ? » → cette table dans le `FROM`.
- **La question que chacune pose** : `FROM centre c JOIN patient p` = « les patients, avec le nom de leur centre » (un centre sans patient n'apparaît pas) ; `FROM centre c LEFT JOIN patient p` = « tous les centres, avec leurs patients s'ils en ont » (le centre sans patient apparaît une fois, avec NULL). Ajouter `WHERE p.id IS NULL` donne les centres sans patient.
- `RIGHT JOIN` garde toute la table de droite ; on préfère inverser les tables et écrire un `LEFT JOIN`.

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

**À expliquer**
- Faire lancer la version fausse d'abord : 680 centres pour CARDIO-01, c'est absurde, et c'est ce qui fait comprendre.
- Pourquoi : chaque centre de l'étude est combiné avec chaque patient de l'étude (5 centres × 136 patients = 680 lignes). Les deux tables sont liées à `etude`, pas entre elles.
- Le réflexe : avant d'agréger, se demander « combien de lignes ma jointure produit-elle par étude ? ».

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

**Comment la lire**
- Les jointures donnent une ligne par événement, avec son centre.
- `GROUP BY c.nom` : un groupe par centre ; `COUNT(*)` compte ses événements, `MAX(ei.grade)` donne le pire grade.
- `HAVING` ne garde que les groupes d'au moins 20 événements.

**À expliquer**
- `HAVING` car la condition porte sur un agrégat, calculé **après** le regroupement ; `WHERE` filtre les lignes **avant**. `WHERE COUNT(*) >= 20` est une erreur (question piège Q4).
- Ordre d'exécution à donner : `FROM` / `JOIN` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `ORDER BY`. C'est pour ça que l'alias `nb_ei` est accepté dans `ORDER BY`, pas dans `WHERE`.
- Ici `COUNT(*)` est juste : jointures internes, donc pas de ligne complétée par des NULL.
- On combine les deux filtres : `WHERE ei.grave = TRUE` (les lignes, avant) puis `HAVING COUNT(*) >= 5` (les groupes, après) donne les centres qui ont au moins 5 événements **graves**.

## 6. Questions pièges

**Q1** : Erreur. Les deux `SELECT` n'ont pas le même nombre de colonnes (2 et 1).

**Q2** : `MINUS`.

**Q3** : `COUNT(*)` donne 1 (la ligne complétée par des NULL est comptée) ; `COUNT(p.id)` donne 0 (les NULL sont ignorés).

**Q4** : Non, un agrégat ne va jamais dans le `WHERE`. On écrit `HAVING COUNT(*) > 5` après le `GROUP BY` (ou on passe par une sous-requête).

**Q5** : Rien. `EXISTS` ne regarde que l'existence d'au moins une ligne, jamais son contenu. `SELECT 1` est une convention.
