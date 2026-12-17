# Série d'entraînement à la certification : Langage SQL

> **Format de l'examen** : même déroulé que l'[examen blanc](examen-blanc.md), avec de nouveaux cas. À faire **après** l'examen blanc, sans le cours, en 1 h 30.
> Partie A : cas pratique sur la base `essais_cliniques` (requêtes à écrire et exécuter).
> Partie B : 15 questions. **QCU** = une seule bonne réponse ; **QCM** = une ou plusieurs bonnes réponses.
> Sauf mention contraire, les questions de la partie B portent sur le **SQL standard**.
> Corrigé expliqué pas à pas : [`entrainement-certification-corrige.md`](entrainement-certification-corrige.md)

---

## Partie A : Cas pratique (45 min)

Le promoteur **Biomédix** (études `DIAB-02` et `DERM-05`) prépare son point mensuel de sécurité et de recrutement. Écrivez les requêtes qui répondent à ses questions.

**A1.** Les événements indésirables de **grade 3 ou plus** survenus dans les études Biomédix : code de l'étude, code patient, terme, grade, gravité et date de survenue, du plus ancien au plus récent.

**A2.** Pour **chaque** étude Biomédix, y compris celles qui n'ont encore aucun patient : le nombre de patients screenés, le nombre de patients inclus et le nombre d'échecs de screening.

**A3.** Pour l'étude `DIAB-02`, le **taux d'échec de screening** de chaque centre, en pourcentage arrondi à une décimale, du plus élevé au plus faible.

**A4.** La liste des investigateurs des centres qui participent à `DIAB-02`, avec le nom de leur superviseur. Un investigateur sans superviseur doit apparaître avec la mention `(chef de service)`.

**A5.** Dans `DIAB-02`, le nombre de patients **inclus** qui n'ont eu **aucun** événement indésirable, par bras.

**A6.** La glycémie moyenne à la visite d'inclusion (`V0`) de l'étude `DIAB-02`, par bras, arrondie à deux décimales, avec le nombre de mesures prises en compte.

**A7.** Créer une vue `v_biomedix_ei_en_cours` listant les événements indésirables **non résolus** des études Biomédix : étude, centre, code patient, terme, grade et date de survenue. Puis, à partir de cette vue, le nombre d'EI en cours par grade.

**A8.** Le patient `DIAB-02-C01-018` retire son consentement le 30/06/2026. Écrire la mise à jour (date et motif de sortie) dans une transaction, la vérifier, puis **annuler** la transaction pour laisser la base intacte.

---

## Partie B : Questions (45 min)

**B1. (QCU)** On suppose que la colonne `investigateur.centre_id` accepte NULL et que la sous-requête `SELECT centre_id FROM investigateur` renvoie, entre autres, une valeur NULL. Que renvoie `SELECT * FROM centre WHERE id NOT IN (SELECT centre_id FROM investigateur)` ?
- a) Les centres sans investigateur
- b) Aucune ligne
- c) Tous les centres
- d) Une erreur

**B2. (QCU)** Quelle requête compte les études qui ont au moins un patient, en tenant compte de toutes les études (y compris celles sans patient) ?
- a) `SELECT COUNT(*) FROM etude e LEFT JOIN patient p ON p.etude_id = e.id`
- b) `SELECT COUNT(DISTINCT p.etude_id) FROM etude e LEFT JOIN patient p ON p.etude_id = e.id`
- c) `SELECT COUNT(e.id) FROM etude e LEFT JOIN patient p ON p.etude_id = e.id`
- d) `SELECT COUNT(*) FROM etude`

**B3. (QCM)** Quelles requêtes sont **refusées** par le SQL standard ?
- a) `SELECT etude_id, COUNT(*) FROM patient GROUP BY etude_id HAVING COUNT(*) > 10`
- b) `SELECT etude_id, COUNT(*) FROM patient WHERE COUNT(*) > 10 GROUP BY etude_id`
- c) `SELECT etude_id, sexe, COUNT(*) FROM patient GROUP BY etude_id`
- d) `SELECT etude_id, COUNT(*) AS nb FROM patient GROUP BY etude_id ORDER BY nb DESC`

**B4. (QCU)** Comment concaténer `nom` et `prenom` en SQL standard ?
- a) `nom + ' ' + prenom`
- b) `nom || ' ' || prenom`
- c) `nom & ' ' & prenom`
- d) `nom . ' ' . prenom`

**B5. (QCU)** Que renvoie `SELECT 7 / 2` dans PostgreSQL (le SGBD de votre e-learning) ?
- a) 3.5
- b) 3
- c) 4
- d) Une erreur

**B6. (QCM)** Quelles expressions renvoient les patients **non inclus** (`date_inclusion` vide) ?
- a) `WHERE date_inclusion IS NULL`
- b) `WHERE date_inclusion = NULL`
- c) `WHERE NOT (date_inclusion IS NOT NULL)`
- d) `WHERE COALESCE(date_inclusion, DATE '1900-01-01') = DATE '1900-01-01'`

**B7. (QCU)** Quelle est la différence entre `UNION` et `UNION ALL` ?
- a) Aucune
- b) `UNION ALL` garde les doublons, `UNION` les supprime
- c) `UNION` garde les doublons, `UNION ALL` les supprime
- d) `UNION ALL` accepte des colonnes de types différents

**B8. (QCU)** Quel opérateur renvoie les lignes de la première requête **absentes** de la seconde ?
- a) `INTERSECT`  - b) `EXCEPT`  - c) `MINUS ALL`  - d) `NOT UNION`

**B9. (QCM)** Quelles instructions vident la table `mesure` tout en **gardant** sa structure ?
- a) `DELETE FROM mesure`
- b) `TRUNCATE TABLE mesure`
- c) `DROP TABLE mesure`
- d) `ALTER TABLE mesure DROP COLUMN valeur`

**B10. (QCU)** La clé étrangère `visite.patient_id` est déclarée avec `ON DELETE CASCADE`. Que se passe-t-il quand on supprime un patient ?
- a) La suppression est refusée
- b) Ses visites sont supprimées avec lui
- c) Ses visites gardent `patient_id`, qui pointe dans le vide
- d) `patient_id` de ses visites passe à NULL

**B11. (QCU)** Quelle contrainte garantit qu'un grade est compris entre 1 et 5 ?
- a) `UNIQUE (grade)`
- b) `CHECK (grade BETWEEN 1 AND 5)`
- c) `DEFAULT 1`
- d) `FOREIGN KEY (grade)`

**B12. (QCU)** Que renvoie cette expression pour un patient dont `bras` vaut NULL ?
```sql
CASE WHEN bras = 'traitement' THEN 'T' WHEN bras = 'placebo' THEN 'P' ELSE 'non inclus' END
```
- a) NULL
- b) `'non inclus'`
- c) `'P'`
- d) Une erreur

**B13. (QCU)** Une sous-requête **corrélée** :
- a) est exécutée une seule fois pour toute la requête
- b) fait référence à une colonne de la requête principale
- c) est interdite dans un `WHERE`
- d) doit toujours renvoyer une seule ligne

**B14. (QCM)** Après `START TRANSACTION; UPDATE etude SET statut = 'terminée' WHERE id = 1;`, quelles instructions mettent fin à la transaction ?
- a) `COMMIT`  - b) `ROLLBACK`  - c) `SAVEPOINT s1`  - d) `END VIEW`

**B15. (QCU)** Dans quelle clause peut-on utiliser l'alias `nb` défini par `SELECT COUNT(*) AS nb`, en SQL standard ?
- a) `WHERE`  - b) `GROUP BY`  - c) `HAVING`  - d) `ORDER BY`

---

**Barème indicatif** : partie A sur 40 (5 points par question), partie B sur 60 (4 points par question, réponse entièrement juste exigée pour les QCM). Objectif : 70 / 100.

⬅️ [Examen blanc](examen-blanc.md) · 🏠 [Plan de la formation](../PLAN.md)
