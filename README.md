# Analyse de 120 ans d'histoire olympique

Projet d'analyse de données sur les Jeux olympiques d'été et d'hiver (1896-2016), réalisé avec Python et pandas.

## Objectifs
- Nettoyer et explorer un jeu de données de près de 270 000 lignes
- Étudier l'évolution du nombre d'athlètes, de la place des femmes et des médailles par pays

## Données
Jeu de données Kaggle « 120 years of Olympic history » : `athlete_events.csv` (une ligne par athlète et par épreuve) et `noc_regions.csv` (correspondance entre codes NOC et pays), joints sur le code NOC.

## Méthode
1. Chargement et jointure des deux fichiers
2. Exploration : valeurs manquantes, doublons, types de colonnes
3. Nettoyage : 1 385 doublons supprimés, régions manquantes complétées (Singapour, équipe olympique des réfugiés, Tuvalu), colonne `Medal` remplie par « No medal », colonne `notes` supprimée
4. Analyses et graphiques avec matplotlib

## Résultats

### Nombre d'athlètes par édition
![Athlètes par édition](images/athletes_par_edition.png)

Le nombre d'athlètes a fortement augmenté : environ 200 aux premiers Jeux d'été de 1896, plus de 11 000 en 2016. Les Jeux d'hiver, créés en 1924, restent plus petits (moins de 3 000 athlètes) mais suivent la même tendance. Plusieurs creux coïncident avec des événements historiques, comme le boycott des Jeux de 1980 ou l'absence d'éditions pendant les guerres mondiales. Ce lien reste une hypothèse : les données montrent le creux, pas sa cause.

### Part des femmes
![Part des femmes](images/part_femmes.png)

La part des femmes passe d'environ 2 % au début du XXe siècle à environ 45 % aux Jeux d'été de 2016 (environ 40 % aux Jeux d'hiver de 2014). La hausse s'accélère à partir des années 1980. La parité n'est pas encore atteinte, et on observe un léger tassement aux Jeux d'hiver en fin de période.

### Médailles par pays
![Top 10 des pays](images/top10_medailles.png)

Les États-Unis dominent le classement cumulé (environ 2 800 médailles), devant la Russie et l'Allemagne.

![Médailles par décennie](images/medailles_par_decennie.png)

L'évolution par décennie montre des périodes de domination différentes : les États-Unis sont en tête presque partout, la Russie (URSS) apparaît dans les années 1950 et dépasse les États-Unis dans les années 1960, et l'Allemagne atteint son maximum dans les années 1980. Les creux des années 1990 pour ces deux pays coïncident avec la fin de l'URSS et la réunification allemande.

## Limites
- Les valeurs manquantes de `Height` et `Weight` (environ 22 %) n'ont pas été remplacées, pour ne pas fausser les analyses
- Les régions « Russia » et « Germany » regroupent plusieurs entités politiques (URSS, RDA, RFA)
- Le nombre d'éditions varie selon les décennies, donc les comparaisons entre décennies sont indicatives
- Les médailles sont comptées une fois par pays, épreuve et édition : c'est une approximation

## Outils
Python, pandas, matplotlib, Jupyter, VS Code, Git

## Installation
```bash
git clone https://github.com/mrouillat/jo-data-analysis.git
cd jo-data-analysis
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```
Puis ouvrir `01_exploration.ipynb`.

## Structure du dépôt
- `data/` : fichiers CSV
- `notebook/01_exploration.ipynb` : analyse complète
- `images/` : graphiques