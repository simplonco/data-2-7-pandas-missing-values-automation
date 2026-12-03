---
title: "2.7 Pandas - Missing values automation"
description: "Automatise la jointure et le remplissage des valeurs manquantes avec des fonctions et des boucles pour construire un historique météo sur plusieurs années."
show_toc: true
---

## Objectifs

- ✅ Apprendre à automatiser le remplissage des valeurs manquantes

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "2.6 Pandas - Explode"](https://simplonco.github.io/data-2-6-pandas-explode/)

## Automatisation

Pour cette ressource, tu utiliseras l’algorithmie en Python (variables, boucles, conditions, fonctions) ainsi que les codes réalisés dans 2 anciennes ressources de Pandas :

- [2.1 Pandas - Merge and fill Missing values](https://simplonco.github.io/data-2-1-pandas-merge-and-fill-missing-values/)
- [2.4 Pandas - Apply and Concatenate](https://simplonco.github.io/data-2-4-pandas-apply-and-concatenate/)

Aucun nouveau concept ici : il s’agit de structurer et combiner tes connaissances, comme un jeu de construction. L’objectif final est d’obtenir un historique météo couvrant plusieurs années.

![](images/jeu-de-construction.jpg)

**Création de fonctions**  
Tu devras tout d'abord créer une fonction pour effectuer un certain nombre d'opérations génériques. Par exemple, si dans les ressources précédentes, tu as écrit un script pour joindre deux DataFrames :

```python
df2018 = pd.merge(left = df_main,
                  right = df_opinion,
                  left_on = 'DATE',
                  right_on = "date",
                  how = 'left')
```

Tu peux créer une fonction dédiée :

```python
def mergeDF(DF_left, DF_right):
    dfnew = pd.merge(left = DF_left,
                  right = DF_right,
                  left_on = 'DATE',
                  right_on = "date",
                  how = 'left')
    return dfnew
```

Tu peux alors utiliser cette fonction sur les deux DataFrames :

```python
df2018 = mergeDF(df_main , df_opinion)
```

Tu peux faire de même pour le remplissage des valeurs manquantes, la création de nouvelles colonnes, etc...

**Variables de sources**

Souvent, les fichiers ont des règles de nommage "logique". Par exemple, nous avions les liens suivant pour les fichiers `.csv` de 2018 :

```python
import pandas as pd

link_main = "https://raw.githubusercontent.com/simplonco/data-2-7-pandas-missing-values-automation/main/data/weather_main_2018.csv"
link_opinion = "https://raw.githubusercontent.com/simplonco/data-2-7-pandas-missing-values-automation/main/data/weather_opinion_2018.csv"
df_main = pd.read_csv(link_main)
df_opinion = pd.read_csv(link_opinion)
```

Nous pourrions donc généraliser l'import du fichier avec une variable :

```python
year = str(2018)
link_main = "https://raw.githubusercontent.com/simplonco/data-2-7-pandas-missing-values-automation/main/data/weather_main_" + year + ".csv"
link_opinion = "https://raw.githubusercontent.com/simplonco/data-2-7-pandas-missing-values-automation/main/data/weather_opinion_" + year + ".csv"
df_main = pd.read_csv(link_main)
df_opinion = pd.read_csv(link_opinion)
```

**Boucles**

Dans cette ressource l'objectif est d'obtenir un historique de plusieurs années de météo. Par conséquent, créer des fonctions nous permettra plus facilement d'utiliser une boucle et de gagner du temps.

```python
# Initiate an empty DataFrame
dftotal = pd.DataFrame()

for var_year in range(2017, 2019):
    # Collect both DataFrames each year
    year = str(var_year)
    link_main = "https://raw.githubusercontent.com/simplonco/data-2-7-pandas-missing-values-automation/main/data/weather_main_" + year + ".csv"
    link_opinion = "https://raw.githubusercontent.com/simplonco/data-2-7-pandas-missing-values-automation/main/data/weather_opinion_" + year + ".csv"
    df_main = pd.read_csv(link_main)
    df_opinion = pd.read_csv(link_opinion)

    # Apply your merge, cleaning and fillna function on the current year
    df_year = mergeDF(df_main , df_opinion)

    # Concat with the global DF
    dftotal = pd.concat([dftotal , df_year])
```

## Challenge

Dans ce défi, tu devras accomplir une nouvelle série de missions pour apprendre à utiliser Pandas.

Crée [une copie de ce notebook](https://colab.research.google.com/github/simplonco/data-2-7-pandas-missing-values-automation/blob/main/challenge.ipynb) et relève le défi.

Tu trouveras aussi toutes les missions du notebook ci-dessous. Une partie des consignes est en anglais.

```python
import pandas as pd

# Chargement des Datasets
link_main = "https://raw.githubusercontent.com/simplonco/data-2-7-pandas-missing-values-automation/main/data/weather_main_2018.csv"
link_opinion = "https://raw.githubusercontent.com/simplonco/data-2-7-pandas-missing-values-automation/main/data/weather_opinion_2018.csv"
df_main = pd.read_csv(link_main)
df_opinion = pd.read_csv(link_opinion)
```

Commence par explorer les deux DataFrames : premières lignes, nombre de lignes et de colonnes, informations sur les colonnes et nombre de valeurs nulles.

### Create the function

You have to create a function which takes 2 arguments:

- argument 1: DataFrame main
- argument 2: DataFrame opinion

Your function will return a new DataFrame which is the left merge of both DataFrames, and which has no missing values (so your function has to fill them), add new columns (FLAG, MONTH and DAY), and OPINION should be translated.

So you have to copy each useful code from the previous resources, and integrate it into a function. **This should achieve the same results as the previous resources.**

```python
# Création d'une fonction merge_and_fill qui prend en paramètre
# deux DataFrame pour les joindre avec un left join sur la colonne de date

def merge_and_fill(DataFrameMain, DataFrameOpinion):
  # MERGE BOTH DATAFRAMES
  NewDataFrame = pd.merge(?)

  # FILL IN MISSING VALUES
  # WEATHER_CODE_EVENING => mode

  # TOTAL_SNOW_MM => moyenne

  # UV_INDEX => médiane

  # SUNHOUR => bfill

  # OPINION => remplacer les nuls par "Unknown"

  # Ajout de la colonne FLAG pour OPINION nulles

  # Conversion de la colonne DATE au format Datetime

  # Création de la colonne MONTH

  # Création de la colonne DAY

  # Traduction de la colonne OPINION en français (créer une fonction)

  # Return new merged dataframe
  return NewDataFrame


df_2018 = merge_and_fill(df_main, df_opinion)
```

Affiche ensuite le nombre de lignes et de colonnes de `df_2018`, ses premières lignes et ses informations. Tu dois obtenir 365 lignes, 23 colonnes et aucune valeur manquante.

### Execution with a loop

You will execute your function in a 9-round loop, once per year, and aggregate this in a new big DataFrame with 23 columns and lots of rows.

```python
# Chaque année entre 2010 et 2018 (inclus) a deux sources : weather_main_YYYY.csv and weather_opinion_YYYY.csv
# Charger les deux datasets et joignez-les grâce à la fonction merge_and_fill
# Concaténez ce nouveau DataFrame au(x) précédent(s) pour n'obtenir qu'un long DataFrame df_weather

df_weather = pd.DataFrame()

# Créez la boucle :
```

### Les années 2019 à 2022

Les fichiers de 2019 à 2022 contiennent déjà toutes les colonnes (un seul fichier par année). Crée une fonction `clean` qui les aligne sur `df_weather`, puis concatène-les à `df_weather`.

```python
# Création d'une fonction clean qui :
# * crée une colonne FLAG indiquant une valeur manquante
# * convertit la colonne DATE au format datetime
# * traduit l'opinion en français

def clean(DataFrameYear):

  # ALIGN DATAFRAME SHAPE, DATATYPE
  # Colonne FLAG


  # Colonne DATE

  # Colonne OPINION

  # Return new cleaned dataframe
  return DataFrameYear


# On crée une liste de DataFrames pour les années 2019 à 2022 (inclus)

links = {}
for year in range(2019, 2023):
    # Collect both DataFrames each year
    year = str(year)
    links[year] = "https://raw.githubusercontent.com/simplonco/data-2-7-pandas-missing-values-automation/main/data/weather" + year + ".csv"

# Create dataframes from the links to clean
dfs = {}  # Dictionary to store dataframes
for year, link in links.items():
    dfs[year] = pd.read_csv(link)
    dfs[year] = clean(dfs[year])

# Concaténez df_weather avec df_2019 à 2022
```

Observe bien les colonnes et les valeurs de `OPINION` de chaque année avant d'écrire `clean` : les fichiers ne sont pas tous construits de la même façon. À la fin, `df_weather` doit avoir 4 748 lignes, les mêmes 23 colonnes et aucune valeur manquante.
{:.alert-warning}

### Draw a scatterplot

With Date on X-Axis and Max Temperature on Y-axis.

The result must show 13 seasonal cycles, one for each summer/winter alternation from 2010 to 2022.

Utilise Seaborn ou Plotly Express selon ta préférence.

### Best weather

Find an appropriate dataviz to answer this question:

Which year had the best weather? Are years very different or not?

Quelles années semblent avoir bénéficié des meilleures conditions météo ? Pour quelles raisons ?

### Critères de réussite

- Toutes les missions ont été effectuées

---

[Voir la solution](solution){:.alert-info}
