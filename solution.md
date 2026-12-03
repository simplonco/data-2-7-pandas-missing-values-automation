---
title: "2.7 Pandas - Missing values automation - Solution"
description: "Automatise la jointure et le remplissage des valeurs manquantes avec des fonctions et des boucles pour construire un historique météo sur plusieurs années."
show_toc: true
parent: "2.7 Pandas - Missing values automation"
---

Voici une solution pour chaque mission du [notebook du challenge](https://colab.research.google.com/github/simplonco/data-2-7-pandas-missing-values-automation/blob/main/challenge.ipynb). Ce n'est pas la seule possible : si tu obtiens les mêmes DataFrames, ton code est tout aussi valable !

## Chargement et exploration des datasets 2018

```python
import pandas as pd

link_main = "https://raw.githubusercontent.com/simplonco/data-2-7-pandas-missing-values-automation/main/data/weather_main_2018.csv"
link_opinion = "https://raw.githubusercontent.com/simplonco/data-2-7-pandas-missing-values-automation/main/data/weather_opinion_2018.csv"
df_main = pd.read_csv(link_main)
df_opinion = pd.read_csv(link_opinion)

print(df_main.shape)
# (365, 15)
print(df_main.isnull().sum().sum())
# 0

print(df_opinion.shape)
# (341, 6)
print(df_opinion.isnull().sum().sum())
# 0
```

Aucun des deux fichiers ne contient de valeur manquante. Mais `df_opinion` n'a que 341 lignes, contre 365 jours dans `df_main` : après la jointure à gauche, 24 jours n'auront pas de données d'opinion. Ce sont ces valeurs manquantes que la fonction doit remplir.

## Create the function

> Create a function which takes 2 arguments (DataFrame main, DataFrame opinion). It returns the left merge of both DataFrames, with no missing values, new columns (FLAG, MONTH and DAY), and OPINION translated.

On reprend le code des ressources précédentes, en commençant par la fonction de traduction. Elle renvoie la valeur d'origine quand elle ne la connaît pas (par exemple `Unknown`) :

```python
def translate(opinion):
    translate_dict = {
        "very bad": "très mauvais",
        "bad": "mauvais",
        "not good not bad": "ni bon ni mauvais",
        "good": "bon",
        "very good": "très bon",
    }
    return translate_dict.get(opinion, opinion)


def merge_and_fill(DataFrameMain, DataFrameOpinion):
    # MERGE BOTH DATAFRAMES
    NewDataFrame = pd.merge(left=DataFrameMain, right=DataFrameOpinion,
                            left_on='DATE', right_on='date', how='left')
    # La colonne 'date' fait doublon avec 'DATE'
    NewDataFrame = NewDataFrame.drop(columns='date')

    # FLAG : à créer AVANT de remplir les valeurs manquantes
    NewDataFrame['FLAG'] = NewDataFrame['OPINION'].isna()

    # FILL IN MISSING VALUES
    # WEATHER_CODE_EVENING => mode (la valeur la plus fréquente)
    weather_code_mode = NewDataFrame['WEATHER_CODE_EVENING'].mode()[0]
    NewDataFrame['WEATHER_CODE_EVENING'] = NewDataFrame['WEATHER_CODE_EVENING'].fillna(weather_code_mode)
    # TOTAL_SNOW_MM => moyenne
    snow_mean = NewDataFrame['TOTAL_SNOW_MM'].mean()
    NewDataFrame['TOTAL_SNOW_MM'] = NewDataFrame['TOTAL_SNOW_MM'].fillna(snow_mean)
    # UV_INDEX => médiane
    uv_median = NewDataFrame['UV_INDEX'].median()
    NewDataFrame['UV_INDEX'] = NewDataFrame['UV_INDEX'].fillna(uv_median)
    # SUNHOUR => valeur du jour suivant
    NewDataFrame['SUNHOUR'] = NewDataFrame['SUNHOUR'].bfill()
    # OPINION => "Unknown"
    NewDataFrame['OPINION'] = NewDataFrame['OPINION'].fillna('Unknown')

    # NEW COLUMNS
    NewDataFrame['DATE'] = pd.to_datetime(NewDataFrame['DATE'])
    NewDataFrame['MONTH'] = NewDataFrame['DATE'].apply(lambda date: date.month)
    NewDataFrame['DAY'] = NewDataFrame['DATE'].apply(lambda date: date.day)

    # TRANSLATE OPINION
    NewDataFrame['OPINION'] = NewDataFrame['OPINION'].apply(translate)

    return NewDataFrame
```

L'ordre des étapes compte : la colonne `FLAG` sert à repérer les lignes que tu as remplies. Si tu la crées après le `fillna()` de `OPINION`, il n'y a plus aucune valeur manquante et `FLAG` vaut `False` partout.

```python
df_2018 = merge_and_fill(df_main, df_opinion)

print(df_2018.shape)
# (365, 23)
print(df_2018.isnull().sum().sum())
# 0
print(df_2018['FLAG'].sum())
# 24
print(df_2018['OPINION'].value_counts())
# OPINION
# bon                  91
# très mauvais         82
# mauvais              79
# ni bon ni mauvais    68
# Unknown              24
# très bon             21
# Name: count, dtype: int64
```

On retrouve bien 365 lignes, aucune valeur manquante et les 24 jours sans opinion signalés par `FLAG`. Les 23 colonnes sont les 15 de `df_main`, les 5 de `df_opinion` (sans `date`), plus `FLAG`, `MONTH` et `DAY`.

## Execution with a loop

> Execute your function in a 9-round loop, once per year from 2010 to 2018, and aggregate this in a new big DataFrame.

```python
df_weather = pd.DataFrame()

for year in range(2010, 2019):
    year = str(year)
    link_main = "https://raw.githubusercontent.com/simplonco/data-2-7-pandas-missing-values-automation/main/data/weather_main_" + year + ".csv"
    link_opinion = "https://raw.githubusercontent.com/simplonco/data-2-7-pandas-missing-values-automation/main/data/weather_opinion_" + year + ".csv"
    df_main = pd.read_csv(link_main)
    df_opinion = pd.read_csv(link_opinion)

    df_year = merge_and_fill(df_main, df_opinion)

    df_weather = pd.concat([df_weather, df_year], ignore_index=True)

print(df_weather.shape)
# (3287, 23)
print(df_weather.isnull().sum().sum())
# 0
```

9 années, dont 2 bissextiles (2012 et 2016) : 7 × 365 + 2 × 366 = 3 287 lignes.

## La fonction `clean` et les années 2019 à 2022

> Create a function `clean` which creates a FLAG column, converts the DATE column to datetime and translates the opinion into French. Then concatenate `df_weather` with the 2019 to 2022 DataFrames.

Les fichiers de 2019 à 2022 contiennent déjà les données d'opinion : il n'y a pas de jointure à faire et aucune valeur manquante. En revanche, ils ne sont pas tous construits de la même façon. Regardons les opinions :

```python
for year in range(2019, 2023):
    df = pd.read_csv("https://raw.githubusercontent.com/simplonco/data-2-7-pandas-missing-values-automation/main/data/weather" + str(year) + ".csv")
    print(year, df.shape, sorted(df['OPINION'].unique()))
# 2019 (365, 24) ['bad', 'good', 'not good not bad', 'very bad', 'very good']
# 2020 (366, 24) ['bad', 'good', 'not good not bad', 'very bad', 'very good']
# 2021 (365, 25) ['météo correcte', 'météo défavorable', 'météo favorable', 'météo idéale', 'météo très défavorable']
# 2022 (365, 25) ['météo correcte', 'météo défavorable', 'météo favorable', 'météo idéale', 'météo très défavorable']
```

2019 et 2020 utilisent la même échelle en anglais que 2010 à 2018. 2021 et 2022 utilisent une autre échelle, déjà en français. Pour pouvoir comparer les années, `clean` ramène tout sur l'échelle `très mauvais` → `très bon` : on complète la traduction avec les 5 valeurs de la nouvelle échelle.

Les colonnes diffèrent aussi : `MONTH` et `DAY` n'existent qu'en 2019 et 2020, et ces fichiers ont des colonnes en plus (`WEATHER_CODE_MORNING`, `SUNRISE`…). Pour aligner la forme des DataFrames, `clean` recrée `MONTH` et `DAY`, puis ne garde que les colonnes de `df_weather`, dans le même ordre.

```python
def clean(DataFrameYear):
    DataFrameYear = DataFrameYear.copy()

    # Colonne FLAG : aucune opinion ne manque, elle vaut donc False partout
    DataFrameYear['FLAG'] = DataFrameYear['OPINION'].isna()

    # Colonne DATE, puis MONTH et DAY
    DataFrameYear['DATE'] = pd.to_datetime(DataFrameYear['DATE'])
    DataFrameYear['MONTH'] = DataFrameYear['DATE'].apply(lambda date: date.month)
    DataFrameYear['DAY'] = DataFrameYear['DATE'].apply(lambda date: date.day)

    # Colonne OPINION : anglais => français, puis nouvelle échelle => ancienne échelle
    new_scale = {
        "météo très défavorable": "très mauvais",
        "météo défavorable": "mauvais",
        "météo correcte": "ni bon ni mauvais",
        "météo favorable": "bon",
        "météo idéale": "très bon",
    }
    DataFrameYear['OPINION'] = DataFrameYear['OPINION'].apply(translate)
    DataFrameYear['OPINION'] = DataFrameYear['OPINION'].apply(lambda opinion: new_scale.get(opinion, opinion))

    # ALIGN DATAFRAME SHAPE : mêmes colonnes, dans le même ordre que df_weather
    return DataFrameYear[df_weather.columns]


links = {}
for year in range(2019, 2023):
    year = str(year)
    links[year] = "https://raw.githubusercontent.com/simplonco/data-2-7-pandas-missing-values-automation/main/data/weather" + year + ".csv"

dfs = {}
for year, link in links.items():
    dfs[year] = pd.read_csv(link)
    dfs[year] = clean(dfs[year])

print(dfs['2019'].shape)
# (365, 23)
```

```python
df_weather = pd.concat([df_weather, dfs['2019'], dfs['2020'], dfs['2021'], dfs['2022']], ignore_index=True)

print(df_weather.shape)
# (4748, 23)
print(df_weather.isnull().sum().sum())
# 0
print(sorted(df_weather['OPINION'].unique()))
# ['Unknown', 'bon', 'mauvais', 'ni bon ni mauvais', 'très bon', 'très mauvais']
```

Sans l'étape `df_weather.columns`, `concat` garderait toutes les colonnes et remplirait de `NaN` celles qui manquent à certaines années : on recréerait des valeurs manquantes.

## Draw a scatterplot

> With Date on X-Axis and Max Temperature on Y-axis. The result must show 13 seasonal cycles, one for each summer/winter alternation from 2010 to 2022.

```python
import matplotlib.pyplot as plt
import seaborn as sns

plt.figure(figsize=(15, 8))
sns.scatterplot(data=df_weather, x='DATE', y='MAX_TEMPERATURE_C',
                hue='MAX_TEMPERATURE_C', palette='coolwarm')
plt.title("Évolution de la température maximale")
plt.xlabel("Date")
plt.ylabel("Température max. (°C)")
plt.show()
```

Chaque année forme une vague : les températures montent en été et redescendent en hiver. On compte 13 vagues, une par année de 2010 à 2022.

## Which year had the best weather?

> Find an appropriate dataviz to answer this question: which year had the best weather? Are years very different or not?

Pour comparer les années entre elles, on calcule la part de chaque opinion dans l'année, en pourcentage. `pd.crosstab()` compte les combinaisons année / opinion, et `normalize='index'` transforme chaque ligne en proportions :

```python
df_weather['YEAR'] = df_weather['DATE'].apply(lambda date: date.year)

order = ['très mauvais', 'mauvais', 'ni bon ni mauvais', 'bon', 'très bon', 'Unknown']
opinions_by_year = pd.crosstab(df_weather['YEAR'], df_weather['OPINION'], normalize='index')[order] * 100

opinions_by_year.plot(kind='bar', stacked=True, figsize=(15, 8),
                      color=['darkred', 'orangered', 'gold', 'yellowgreen', 'darkgreen', 'lightgrey'])
plt.title("Répartition des opinions météo par année")
plt.xlabel("Année")
plt.ylabel("Part des jours (%)")
plt.legend(loc='upper left', bbox_to_anchor=(1, 1))
plt.show()

good_days = opinions_by_year['bon'] + opinions_by_year['très bon']
bad_days = opinions_by_year['mauvais'] + opinions_by_year['très mauvais']
print(pd.DataFrame({'bons jours (%)': good_days, 'mauvais jours (%)': bad_days}).round(1))
#       bons jours (%)  mauvais jours (%)
# YEAR
# 2010            28.5               46.6
# 2011            30.4               38.9
# 2012            24.0               47.3
# 2013            27.7               48.8
# 2014            35.3               31.8
# 2015            27.9               40.0
# 2016            18.6               49.2
# 2017            29.6               42.5
# 2018            30.7               44.1
# 2019            26.6               52.6
# 2020            24.0               53.3
# 2021            28.5               43.6
# 2022            37.3               40.0
```

## Quelles années semblent avoir bénéficié des meilleures conditions météo ?

**2014** et **2022** se détachent : ce sont les deux années avec le plus de jours jugés bons ou très bons (plus d'un tiers de l'année). 2014 est aussi l'année avec le moins de mauvais jours, et la seule où les bons jours sont plus nombreux que les mauvais. À l'inverse, 2016, 2019 et 2020 sont les années les plus défavorables.

Les écarts restent toutefois limités : chaque année, entre 32 % et 53 % des jours sont jugés mauvais ou très mauvais. Le graphique en nuage de points montre la même chose pour les températures, avec des cycles très réguliers d'une année à l'autre.

L'opinion est un ressenti, et l'échelle a changé en 2021 : compare aussi des mesures objectives (`SUNHOUR`, `MAX_TEMPERATURE_C`…) avec `df_weather.groupby('YEAR').mean(numeric_only=True)` pour confirmer ton analyse.
{:.alert-info}
