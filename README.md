# Mathematical Modelling Project

How to model the relationship between life expectancy in Barcelona and the city's
transportation system?

This project explores whether life expectancy varies across areas of Barcelona and how
transport-related factors might correlate with those differences. The notebooks load CSVs,
perform spatial joins, compute densities, run regressions, and apply clustering to compare
neighborhoods and districts.

## Intro and question

The main aim is to relate life expectancy to Barcelona's transportation system. We examine
whether life expectancy is higher or lower depending on where people live and test possible
correlations with transportation-related variables, such as:

- Life expectancy is minimized where the concentration of transport installations (bus stops,
  for instance) is maximal.
- Life expectancy decreases as the percentage of night bus stops increases.
- Air quality levels (likely higher where people drive the most) impact life expectancy
  negatively.
- Accidents occur most where population density is high.

## Approach and math methodology

We first divide the city into districts and neighborhoods to evaluate how transportation features
relate to different life expectancy outcomes. We also discuss a modeling direction using
differential equations to connect transportation variables (number of buses/stops, accident
rates, emissions) to a city-wide health index linked to life expectancy. Barcelona's open-data
initiatives enable access to large datasets and additional sources at multiple geographic scales.

## What we want to discuss ultimately

We aim to discuss how life expectancy in urban areas is influenced by a wide range of
environmental and social factors. In Barcelona, the design and density of public transportation,
accident rates, and air quality could all interact to shape population health outcomes. While
studies have examined these factors independently, we aim to provide a combined view and
modeling insights.

## Contents

- Notebooks
  - `AM50 Final Project.ipynb`: Regression between transport counts and life expectancy.
  - `Barcelona Accidents - Neighborhoods.ipynb`: Neighborhood accident mapping and density.
  - `Barcelona Accidents - Districts.ipynb`: District aggregation, regression, and clustering.
  - `Life Expectancy, Accidents Barcelona.ipynb`: Life expectancy vs accidents analysis.
  - `CURE_style_Hierarchical_Clustering.ipynb`: CURE-style clustering on density features.
- Data files
  - `accidents_projected.csv`
  - `neighborhoods_simplified.csv`
  - `life_expectancy_modified.csv`
  - `transports_modified_neighborhood.csv`

## Missing inputs

Some notebooks reference CSVs that are not included in this folder:

- `population.csv`
- `life_expectancy.csv`

Add these files to the project directory before running those notebooks.

## Requirements

These notebooks typically use:

- Python 3.9+
- pandas, numpy
- matplotlib, seaborn
- geopandas, shapely
- scikit-learn, scipy, statsmodels

## Run locally

1. Create and activate a virtual environment.
2. Install dependencies.
3. Open a notebook in Jupyter and run all cells.

Example:

```shell
python -m venv .venv
source .venv/bin/activate
pip install pandas numpy matplotlib seaborn geopandas shapely scikit-learn scipy statsmodels
jupyter notebook
```

## Run in Colab

Some notebooks use `files.upload()` for manual CSV upload. In Colab:

1. Open the notebook.
2. Upload the required CSVs when prompted.
3. Run all cells.

## Data sources

Sources referenced for public transport and related data:

- Barcelona public datasets (transport, air quality, and related data):
  [Kaggle Barcelona datasets](https://www.kaggle.com/datasets/xvivancos/barcelona-data-sets?select=air_quality_Nov2017.csv)
- Ajuntament de Barcelona open data (transport):
  [Barcelona Open Data - Transport](https://opendata-ajuntament.barcelona.cat/data/en/organization/transport?page=1)
