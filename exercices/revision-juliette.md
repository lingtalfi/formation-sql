# Exercices de révision : ensemblistes, sous-requêtes, EXISTS, SELECT INTO, agrégats

> Préparation à la certification ENI SQL (RS7205), visio du 22/12/2026.
> Corrigés : [`solutions/revision-juliette.md`](solutions/revision-juliette.md)
> Niveaux : ⭐ application directe · ⭐⭐ combinaison · ⭐⭐⭐ réflexion
> Base : `essais_cliniques` ([comprendre la base](../db/comprendre-la-base.md)).

Rappel des tables utiles :
- `etude` (id, code, promoteur, objectif_inclusions, statut…)
- `centre` (id, nom, ville, pays)
- `etude_centre` (etude_id, centre_id, investigateur_principal_id, objectif_inclusions)
- `investigateur` (id, nom, prenom, centre_id, superviseur_id)
- `patient` (id, code_patient, etude_id, centre_id, annee_naissance, date_inclusion, bras, date_sortie)
- `evenement_indesirable` (id, patient_id, terme, grade, grave)

## 1. UNION, INTERSECT, EXCEPT

**R1** ⭐ : Les villes qui ont un centre participant **à la fois** à une étude des Laboratoires Alvéa **et** à une étude Biomédix. Utilisez `INTERSECT`.

**R2** ⭐ : Les centres (`id`) qui participent à au moins une étude **mais** n'ont encore aucun patient. Utilisez `EXCEPT`.

**R3** ⭐⭐ : Les patients (`patient_id`) qui ont eu au moins un événement indésirable, **mais** aucun événement grave. Combien sont-ils ?

## 2. Sous-requêtes imbriquées et corrélées

**R4** ⭐ : Les études (code, objectif) dont l'objectif d'inclusions est **supérieur à la moyenne** des objectifs. Une sous-requête qui renvoie une seule valeur.

**R5** ⭐⭐ : Le code des patients **inclus** dans un centre situé à **Lyon**. Une sous-requête avec `IN`, sans jointure.

**R6** ⭐⭐⭐ : Les couples (étude, centre) de `etude_centre` qui ont **atteint ou dépassé** leur objectif d'inclusions. Une sous-requête **corrélée** compte les patients inclus du même centre, dans la même étude.

## 3. EXISTS et NOT EXISTS

**R7** ⭐⭐ : Les investigateurs (nom, prénom) qui sont investigateur principal d'**au moins une** étude. Utilisez `EXISTS`.

**R8** ⭐⭐⭐ : Les centres (nom) qui n'ont déclaré **aucun** événement indésirable grave. Utilisez `NOT EXISTS`. *(Indice : dans la sous-requête, joignez `patient` et `evenement_indesirable`.)*

**R9** ⭐⭐⭐ : Les investigateurs qui ne supervisent personne.
1. Écrivez-la d'abord avec `NOT IN (SELECT superviseur_id FROM investigateur)`. Que renvoie-t-elle ? Pourquoi ?
2. Corrigez-la avec `NOT EXISTS`.

## 4. SELECT INTO et tables temporaires

**R10** ⭐⭐ : Créez une table `tmp_ei_graves` qui contient, pour chaque événement indésirable grave, le code du patient, le code de l'étude, le terme et le grade.
1. Écrivez la version SQL standard (`SELECT … INTO`), puis la version MySQL / PostgreSQL (`CREATE TABLE … AS SELECT`).
2. À partir de cette table, comptez les événements graves par étude.
3. Que se passe-t-il si on relance la création une deuxième fois ? La clé primaire de `evenement_indesirable` est-elle recopiée ?

## 5. Agrégats sur plusieurs tables

**R11** ⭐⭐ : Pour **chaque** étude, y compris celles sans patient : le nombre de patients inclus, l'âge moyen à l'inclusion (arrondi à l'année, calculé avec l'année d'inclusion et `annee_naissance`), la première et la dernière date d'inclusion.

**R12** ⭐⭐⭐ : Pour chaque étude : le nombre de centres participants **et** le nombre de patients screenés, dans une seule requête. Vérifiez vos chiffres : le piège de la double jointure « un à plusieurs » vous guette.

**R13** ⭐⭐ : Les centres (nom) qui ont déclaré **au moins 20** événements indésirables, avec leur nombre d'événements et le grade maximal. `WHERE` ou `HAVING` ?

## 6. Questions pièges (type examen)

**Q1** : `SELECT id, nom FROM centre EXCEPT SELECT centre_id FROM patient;` Que se passe-t-il ?

**Q2** : Sous Oracle, quel mot remplace `EXCEPT` ?

**Q3** : Après `centre c LEFT JOIN patient p ON p.centre_id = c.id … GROUP BY c.nom`, un centre sans patient obtient combien avec `COUNT(*)` ? Et avec `COUNT(p.id)` ?

**Q4** : Peut-on écrire `WHERE COUNT(*) > 5` ? Sinon, quoi à la place ?

**Q5** : Dans `EXISTS (SELECT 1 FROM …)`, que change le fait d'écrire `SELECT *` ou `SELECT ei.terme` à la place de `SELECT 1` ?
