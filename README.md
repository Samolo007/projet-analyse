# Projet d'analyse : TMDB Top 10 000 films

## Questions étudiées

Ce projet analyse 10 000 films du jeu de données TMDB Top Rated. Il répond à quatre questions :

1. Quels genres de films obtiennent la meilleure note moyenne, et lesquels attirent le plus de votes ?
2. Un film très voté est-il aussi mieux noté ?
3. À quel mois sortent le plus de films, et la note moyenne varie-t-elle selon le mois de sortie ?
4. Les films non anglophones sont-ils mieux notés que les films anglophones ?

## Source des données

- **Jeu de données :** « TMDB Top Rated 10000 MOVIES DATASET 2026 », Kaggle
- **Lien :** https://www.kaggle.com/datasets/dhritisisodia/tmdb-top-10000-movies-dataset-2026
- **Licence :** CC0 (domaine public)
- **Date de téléchargement :** 23 novembre 2026
- **Fichier d'origine :** `tmdb_top_10k_movies_2026_csv.csv` sur Kaggle. Dans ce dépôt, il est enregistré sous le nom `data/raw/tmdb_top_10k_movies_2026.csv.csv`.

## Structure du dépôt

```
projet-analyse/
├── data/
│   ├── raw/          fichier d'origine, jamais modifié
│   └── processed/    fichier nettoyé, produit par 02_nettoyage.ipynb
├── notebooks/
│   ├── 01_exploration.ipynb
│   ├── 02_nettoyage.ipynb
│   └── 03_analyse.ipynb
├── figures/          graphiques enregistrés
├── requirements.txt
└── README.md
```

## Installation

Sous Windows (PowerShell) :

```
git clone https://github.com/Samolo007/projet-analyse.git
cd projet-analyse
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Le projet a été réalisé avec Python 3.14.2.

## Ordre d'exécution

Dans VS Code, choisir le kernel `.venv`, puis faire **Restart** et **Run All** dans chaque notebook, dans cet ordre :

1. `01_exploration.ipynb` : chargement et inspection des données brutes.
2. `02_nettoyage.ipynb` : nettoyage, enregistré dans `data/processed/films_propres.csv`.
3. `03_analyse.ipynb` : réponses aux quatre questions, à partir du fichier nettoyé.

## Accès aux données

Le fichier d'origine (3,4 Mo) est inclus dans `data/raw/`. Pour le télécharger à nouveau : ouvrir le lien Kaggle ci-dessus, télécharger le fichier CSV, le placer dans `data/raw/` et le renommer `tmdb_top_10k_movies_2026.csv.csv`. Le fichier `data/processed/films_propres.csv` est régénéré par `02_nettoyage.ipynb`.

## Nettoyage

Le jeu passe de 10 000 à 9 964 lignes et de 10 à 9 colonnes.

- Colonne `Unnamed: 0` supprimée (simple numéro de ligne).
- `genre_ids` convertie de texte en listes.
- 3 `release_date` et 2 `overview` manquants conservés : les films ont des notes et des votes valides.
- 36 `id` en double supprimés (32 paires identiques, 4 qui diffèrent) : on garde la ligne avec le plus de votes.
- Valeurs extrêmes de `popularity` et titres répétés conservés : ce sont des films réels et distincts.

Chaque décision est justifiée et chiffrée dans `02_nettoyage.ipynb`.

## Principaux résultats

- **Genres :** *War*, *Animation* et *History* sont les mieux notés (7,09 à 7,08), mais les écarts entre genres sont faibles. *Adventure*, *Science Fiction* et *Action* reçoivent le plus de votes par film.
- **Votes et note :** la note moyenne passe de 6,59 (300 à 500 votes) à 7,17 (plus de 5 000 votes), avec une forte dispersion.
- **Mois de sortie :** septembre, octobre et décembre comptent le plus de sorties. Décembre a la meilleure note moyenne (6,89), janvier la plus faible (6,60).
- **Langue :** les films non anglophones sont mieux notés (7,02 contre 6,65).

![Votes et note](figures/votes_et_note.png)

![Note moyenne par genre](figures/note_par_genre.png)

![Note selon la langue](figures/note_selon_langue.png)

## Limites

- **Biais de sélection :** tous les films ont au moins 300 votes. Les conclusions ne valent que pour des films déjà connus.
- **Déséquilibre des langues :** 7 761 films anglophones contre 2 203 non anglophones, répartis en plus de 40 langues.
- **Genres multiples :** un film compte dans plusieurs genres, donc les totaux par genre dépassent 9 964.
- **Date de sortie :** c'est la date de sortie du film, pas celle des votes. 3 films n'ont pas de date.
- **Causalité :** les différences observées sont descriptives et ne prouvent pas une cause.