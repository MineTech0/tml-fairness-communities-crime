# Fairness-aware ML: Communities and Crime

Course project for *Trustworthy Machine Learning 2026*, Task 3 (fairness-aware machine learning).
This repo covers **Presentation 1**: the dataset, the setting, fairness in the data, and baseline models
without any fairness intervention.

## Contents

| Path | What it is |
|---|---|
| `assignment1_communities_crime.ipynb` | The notebook, already executed, so the outputs are visible on GitHub |
| `data/communities.data` | The raw UCI Communities and Crime data (1 994 communities × 128 attributes) |
| `data/communities.names` | The original dataset documentation, with variable descriptions |
| `map.html` | Interactive map of the model's predictions on an OpenStreetMap background. Download it and open it in a browser; you can zoom and switch views from the dropdown |
| `data/geo/Gaz_places_national.txt` | US Census Bureau 2010 place gazetteer, used for community coordinates |
| `requirements.txt` | Python packages |

## What the notebook does

0. Describes the dataset and lists all 128 variables in a table
1. Setting and story: a state public-safety office flags "high violent crime risk" communities for extra patrols
2. Loads and cleans the data (drops identifiers and the police variables that are 84 % missing)
3. Descriptive statistics
4. Correlation analysis: correlations with the target, a heatmap, multicollinearity and PCA
5. Statistical tests of the link between race and crime (t-test, Mann–Whitney, χ², adjusted logit)
6. Measures fairness in the labels and explains the choice of fairness measure (predictive equality, i.e. FPR difference)
7. Proxy analysis: can race be predicted from the other features?
8. Trains 8 baseline classifiers and a dummy model, and reports accuracy and discrimination for each
9. Tests "fairness through unawareness" by retraining without the race columns
10. Checks robustness with repeated CV and bootstrap confidence intervals
11. Builds an interactive map of out-of-fold predictions and false positives (OpenStreetMap, Plotly)

**Prediction task:** `y = 1` if `ViolentCrimesPerPop` is in the top 30 %.
**Sensitive attribute:** `A = 1` if `racepctblack > 0.06` (normalised).

## Running it

```bash
pip install -r requirements.txt
jupyter notebook assignment1_communities_crime.ipynb
```

Run the notebook from the repository root, because it reads data from `data/`.

## Data source and license

Redmond, M. (2009). *Communities and Crime* [Dataset]. UCI Machine Learning Repository.
https://doi.org/10.24432/C53W3X. The dataset is licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The files in `data/` are redistributed
unchanged.

The community coordinates come from the US Census Bureau 2010 Gazetteer (places), which is in the public domain:
https://www.census.gov/geographies/reference-files/time-series/geo/gazetteer-files.html.
Map tiles are © OpenStreetMap contributors.
