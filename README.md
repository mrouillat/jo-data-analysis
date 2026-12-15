# Analyse de 120 ans d'histoire olympique

Projet d'analyse de données sur les Jeux olympiques d'été et d'hiver (1896-2016) avec Python et pandas.

## Objectifs
- Nettoyer et explorer un jeu de données de 270 000 lignes
- Étudier l'évolution du nombre d'athlètes, de la place des femmes et des médailles par pays

## Données
Jeu de données Kaggle « 120 years of Olympic history » (athlete_events.csv et noc_regions.csv), joint sur le code NOC.

## Méthode
1. Chargement et jointure des deux fichiers
2. Exploration : valeurs manquantes, doublons, types de colonnes
3. Nettoyage : 1 385 doublons supprimés, régions manquantes complétées, colonne `Medal` remplie par « No medal », colonne `notes` supprimée
4. Analyses et graphiques avec matplotlib

## Résultats

### Nombre d'athlètes par édition
![Athlètes par édition](images/athletes_par_edition.png)

(Tes 2-3 phrases : croissance, creux liés à l'histoire, etc.)

### Part des femmes
![Part des femmes](images/part_femmes.png)

(Tes 2-3 phrases : environ 2 % au début, environ 45 % en 2016 aux Jeux d'été.)

### Médailles par pays
![Top 10](images/top10_medailles.png)
![Médailles par décennie](images/medailles_par_decennie.png)

(Tes 2-3 phrases : domination américaine, montée de l'URSS puis de la Chine, etc.)

## Limites
- Les valeurs manquantes de `Height` et `Weight` (environ 22 %) n'ont pas été remplacées
- Les régions « Russia » et « Germany » regroupent plusieurs entités politiques (URSS, RDA, RFA)
- Le nombre d'éditions varie selon les décennies : les comparaisons sont indicatives
- Les médailles sont comptées une fois par pays, épreuve et édition, ce qui reste une approximation

## Outils
Python, pandas, matplotlib, Jupyter, VS Code, Git

## Structure du dépôt
- `data/` : fichiers CSV
- `notebook/jo.ipynb` : analyse complète
- `images/` : graphiques