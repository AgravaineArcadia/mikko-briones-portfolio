[← Back to T1 Win Prediction](../README.md)

# Methodology

## 1. Data collection

- **Scope:** every T1 game found in the covered 2024–2025 competitions (LCK regular seasons and playoffs, LCK Cup, Road to MSI, regional finals and international events), 345 games in total.
- **Source:** public match histories on Leaguepedia (lol.fandom.com) and game VODs.
- **Snapshot time:** all statistics are taken at exactly **14:00** game time, so the model only uses information available early in the game.
- **Encoding:** values were entered manually into a spreadsheet and exported to CSV. Each row is one game, identified by date and game number in the series (e.g. `2024-01-17 - 2`).

## 2. Features

39 predictors in five groups:

| Group | Count | Examples | Meaning |
|---|---|---|---|
| Kills | 4 | `killdiff14`, `first_blood_time` | Kill lead and first-blood timing (seconds) |
| Objectives | 6 | `first_dragon`, `drdiff14`, `grubcount14` | Dragon and void-grub control |
| Lane state | 20 | `mcsdiff14`, `jlvl14` | Creep score and level for each of the five roles, absolute and relative to the opposing player |
| Gold | 2 | `gold14` (thousands), `golddiff14` | Team gold and gold lead |
| Vision | 7 | `svs14`, `teamvsdiff14` | Vision score per role and for the team |

**Feature engineering:** for most quantities both T1's absolute value and the difference against the opponent were recorded. The difference features encode relative advantage, which is what decides a game; the absolute values preserve the overall game tempo. No scaling was applied because tree ensembles are insensitive to monotonic feature scaling.

**Feature selection:** all 39 features were kept; relevance was assessed afterwards through feature importance rather than removed beforehand. The identifier and opponent-name columns are excluded from training.

## 3. Train / validation / test split

```
345 games ── stratified 70/30 ──► 241 train
                                  104 temp ── stratified 50/50 ──► 52 validation
                                                                   52 test
```
`random_state=42`; stratification preserves the 63.5 % win rate in every split.

## 4. Models

1. **Baseline:** `RandomForestClassifier()` with scikit-learn defaults, trained on the training split, evaluated on the validation and test splits.
2. **Tuned (Optuna):** 100 trials with the default TPE sampler. Each trial trains a forest with the suggested parameters and returns the mean accuracy of 5-fold cross-validation on the training split. The best parameters are then used to train a final forest on the full training split (`random_state=42`), which is evaluated once on the test split.

| Hyperparameter | Search range | Selected |
|---|---|---|
| `n_estimators` | 100 – 400 | 258 |
| `max_depth` | 4 – 15 | 14 |
| `min_samples_split` | 2 – 10 | 2 |
| `min_samples_leaf` | 1 – 5 | 5 |
| `max_features` | sqrt, log2 | sqrt |

Best mean cross-validated accuracy during the search: **74.3 %**.

The project report additionally describes a RandomizedSearchCV comparison (100 sampled combinations, 5-fold CV). That code is not part of the published notebook.

## 5. Interpretation

- **Feature importance:** mean decrease in impurity from the tuned forest (see the bar chart in the README).
- **Tree visualisation:** the first three trees of each forest are exported with Graphviz (depth limited to 3) to show example decision paths, e.g. splits on `golddiff14` near the root.

## 6. Environment

Google Colab (Python 3.12), pandas, NumPy, scikit-learn, Optuna 4.6, Matplotlib, Graphviz.
