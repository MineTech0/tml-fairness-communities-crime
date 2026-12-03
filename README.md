# Fairness-aware ML: Communities and Crime

Course project for *Trustworthy Machine Learning 2026*, Task 3 (fairness-aware machine learning).
This repo covers **Presentation 1** (the dataset, the setting, fairness in the data, and baseline models
without any fairness intervention) and **Presentation 2** (fairness interventions and their effect).

## Contents

| Path | What it is |
|---|---|
| `assignment1_communities_crime.ipynb` | Presentation 1 notebook: data analysis, baseline models and their discrimination (already executed, so the outputs are visible on GitHub) |
| `assignment2_fairness_intervention.ipynb` | Presentation 2 notebook: reweighing, exponentiated gradient (FPR parity, equalised odds) and group-specific thresholds, compared with 5 × 5-fold CV |
| `results_interventions_cv.csv` | Per-fold results of every intervention (written by notebook 2) |
| `results_interventions_rf_cv.csv` | The same for the random-forest versions of the interventions |
| `figures/` | Figures for the slides: baseline model table, method overview, intervention comparison, trade-off, group error rates, decision changes, logistic regression vs. random forest |
| `figures/methods/` | One figure per intervention: what it changes, its effect on group error rates, and which decisions change |
| `data/communities.data` | The raw UCI Communities and Crime data (1 994 communities × 128 attributes) |
| `data/communities.names` | The original dataset documentation, with variable descriptions |
| `map.html` | Interactive map of the model's predictions on an OpenStreetMap background. Download it and open it in a browser; you can zoom and switch views from the dropdown |
| `data/geo/Gaz_places_national.txt` | US Census Bureau 2010 place gazetteer, used for community coordinates |
| `requirements.txt` | Python packages |

## What notebook 1 does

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

## What notebook 2 does

Uses the same data, label, sensitive attribute and evaluation protocol as notebook 1, and compares a logistic regression
baseline with:

- **Pre-processing:** reweighing (Kamiran & Calders 2012)
- **In-processing:** Fairlearn's exponentiated gradient with an FPR-parity constraint (ε = 0.10, 0.05, 0.02) or an equalised-odds constraint (Agarwal et al. 2018)
- **Post-processing:** group-specific thresholds for FPR parity or equalised odds (Hardt et al. 2016)
- **Fairness through unawareness:** the same baseline with the race columns removed

All methods are evaluated on the same 25 cross-validation splits. The notebook reports accuracy, balanced accuracy, SPD,
DI, FPRD and EOD, shows the accuracy–fairness trade-off and group-level error rates, runs paired significance tests
against the baseline, and shows which communities' decisions change for every method. It also repeats the interventions with
the most accurate baseline (random forest) to check that the conclusions do not depend on the base model.

**Prediction task:** `y = 1` if `ViolentCrimesPerPop` is in the top 30 %.
**Sensitive attribute:** `A = 1` if `racepctblack > 0.06` (normalised).

## Running it

```bash
pip install -r requirements.txt
jupyter notebook
```

Run the notebooks from the repository root, because they read data from `data/`. Notebook 2 needs `fairlearn`, which
upgrades scikit-learn, so it is easiest to use a virtual environment:

```bash
python3 -m venv --system-site-packages .venv
.venv/bin/pip install -r requirements.txt
```

## Data source and license

Redmond, M. (2009). *Communities and Crime* [Dataset]. UCI Machine Learning Repository.
https://doi.org/10.24432/C53W3X. The dataset is licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The files in `data/` are redistributed
unchanged.

The community coordinates come from the US Census Bureau 2010 Gazetteer (places), which is in the public domain:
https://www.census.gov/geographies/reference-files/time-series/geo/gazetteer-files.html.
Map tiles are © OpenStreetMap contributors.
