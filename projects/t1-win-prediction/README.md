[← Back to portfolio](../../README.md)

# T1 Win Prediction – Random Forest Analysis of 2024–2025 Matches

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-data-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Random%20Forest-F7931E?logo=scikitlearn&logoColor=white)
![Optuna](https://img.shields.io/badge/Optuna-tuning-6E4FBF)
![Type](https://img.shields.io/badge/project-group%20(3)-blue)

A Python data-science project that estimates whether the professional League of Legends team **T1** will win a game, using only the game state at the **14-minute mark**. A Random Forest classifier was trained on a manually compiled dataset of **345 T1 games** (January 2024 – November 2025) described by **39 early-game features**, and tuned with **Optuna**.

- **Source repository (notebook, dataset, report):** https://github.com/eienbshiro/rf-analysis-lol-t1-24-25 (hosted under the `eienbshiro` account, not my primary GitHub account)
- **Context:** course project for *CS Elective 2 – Machine Learning*, A.Y. 2025–2026, completed by a team of three students.

---

## Results at a Glance

Tuned model (Optuna), held-out test split of 52 games:

| Metric | Value |
|---|---|
| Accuracy | **80.8 %** (42 / 52) |
| Recall (wins) | **90.9 %** (30 / 33) |
| Precision (wins) | 81.1 % (30 / 37) |
| F1-score | 85.7 % *(derived from the confusion matrix; not reported in the original project)* |
| Majority-class baseline ("always predict win") | 63.5 % |

All values above were checked against the saved outputs of the project notebook. The confusion matrix is shown below. See [docs/evaluation.md](docs/evaluation.md) for how to read these numbers – particularly the small test set.

## Problem Statement

Early-game advantages are widely believed to decide professional League of Legends games, but how strongly, and which advantages matter most, is usually argued from intuition. The project asks: *given T1's statistics at 14 minutes, how well can the outcome of the game be predicted, and which early-game factors carry the most weight?*

## Objectives

1. Build a structured dataset of T1's early-game statistics from official match records.
2. Train an interpretable classifier that outputs a win probability.
3. Compare default and tuned hyperparameters.
4. Identify the early-game features most associated with winning.

## Dataset

| Property | Value |
|---|---|
| Games | 345 (2024-01-17 to 2025-11-09) |
| Target | `win` (1 = T1 won, 0 = lost); 219 wins = **63.5 %** |
| Features | 39 numeric/binary features recorded at 14:00 |
| Collection | Manually encoded from public match histories (Leaguepedia / lol.fandom.com) and VODs |
| Opponents | 23 distinct teams; most frequent: Gen.G (51 games), HLE (46), KT (42), DK (38) |

**Feature groups** (each "diff" feature is T1 minus opponent):

| Group | Features |
|---|---|
| Kills | `killcount14`, `killdiff14`, `first_blood`, `first_blood_time` |
| Objectives | `first_dragon`, `drcount14`, `drdiff14`, `first_grub`, `grubcount14`, `grubdiff14` |
| Per-role creep score and level (top, jungle, mid, bot, support) | `tcs14`, `tcsdiff14`, `tlvl14`, `tlvldiff14`, … `slvldiff14` (20 features) |
| Gold | `gold14`, `golddiff14` |
| Vision | per-role vision score (5), `teamvs14`, `teamvsdiff14` |

## Methodology

```mermaid
flowchart LR
    A[Match histories<br/>and VODs] --> B[Manual encoding<br/>at 14:00] --> C[CSV dataset<br/>345 × 39]
    C --> D[Stratified split<br/>70 / 15 / 15]
    D --> E[Baseline Random Forest<br/>default parameters]
    D --> F[Optuna search<br/>100 trials, 5-fold CV<br/>on training set]
    F --> G[Tuned Random Forest]
    E --> H[Evaluate on test split]
    G --> H
    H --> I[Confusion matrix,<br/>feature importance,<br/>tree visualisation]
```

- **Split:** 241 training / 52 validation / 52 test games, stratified on the outcome (`random_state=42`).
- **Search space (Optuna):** `n_estimators` 100–400, `max_depth` 4–15, `min_samples_split` 2–10, `min_samples_leaf` 1–5, `max_features` ∈ {sqrt, log2}; objective = mean 5-fold cross-validated accuracy on the training set.
- **Best parameters found:** `n_estimators=258`, `max_depth=14`, `min_samples_split=2`, `min_samples_leaf=5`, `max_features='sqrt'` (best CV accuracy 74.3 %).
- **Interpretation:** impurity-based feature importances and exported decision trees (Graphviz).

Full details: [docs/methodology.md](docs/methodology.md).

## Technologies and Tools

Python · pandas · NumPy · scikit-learn (`RandomForestClassifier`, `train_test_split`, `cross_val_score`, metrics) · Optuna · Matplotlib · Graphviz · Google Colab

## Key Findings

- **Gold difference at 14 minutes is by far the strongest single predictor** (importance ≈ 0.18), followed by kill difference and T1's total gold.
- The model detects wins well (recall 90.9 %) but is weaker on losses: 7 of 19 losses in the test split were predicted as wins.
- The project report also compares Optuna with RandomizedSearchCV (78.85 % accuracy, 82.35 % precision, 84.85 % recall). That RandomizedSearchCV run is described in the report but is **not** in the published notebook, so only the Optuna figures could be checked against code output.
- Tuning with Optuna did **not** improve test accuracy in the saved run: the untuned forest scored 82.7 % accuracy (precision 81.6 %, recall 93.9 %) on the same 52 test games. With a test set this small, the two results are statistically indistinguishable (one game ≈ 1.9 percentage points).

## Screenshots

| Confusion matrix (tuned model, test split) | Feature importance (tuned model) |
|---|---|
| ![Confusion matrix](screenshots/confusion-matrix-optuna.png) | ![Feature importance](screenshots/feature-importance-optuna.png) |

Confusion matrix: rows = actual (0 = loss, 1 = win), columns = predicted. TN 12, FP 7, FN 3, TP 30.

## Limitations

- **Small test set (52 games):** metrics have wide uncertainty; a single different prediction changes accuracy by ~1.9 points.
- **Single team, single era:** the model describes T1 in 2024–2025 and is not expected to transfer to other teams or patches.
- **Correlated games:** games from the same series share opponent and conditions; a random split can place games from one series in both training and test sets, which may make results optimistic. A series- or time-based split would be stricter.
- **Missing context:** champion picks, side (blue/red), patch and roster changes are not included.
- **Reproducibility:** the baseline forest and the Optuna study were not seeded, so re-running the notebook can give slightly different numbers.
- **Manual data entry:** values were transcribed by hand and may contain errors.
- The output is a probability estimate, **not a certainty**; a strong early lead does not guarantee a win.

## Future Improvements

- Series-aware or chronological train/test split; repeated cross-validation with confidence intervals.
- Seed the model and the Optuna sampler; save the tuned model.
- Add F1, ROC-AUC, calibration curves and permutation/SHAP importances.
- Add contextual features (side, patch, draft) and compare with gradient boosting (e.g. XGBoost).

## Suggested README improvements for the original repository

The original repository was **not modified**. Its current README is a two-sentence description. Suggested additions (for the author to apply if desired):
1. A results table (accuracy, precision, recall, confusion matrix) with the test-set size.
2. A short dataset description and data dictionary (or a link to the report's table).
3. "How to run" instructions (open in Colab, upload the CSV) and a `requirements.txt`.
4. A limitations section (small test set, correlated games, unseeded runs).
5. Fix the "Open in Colab" badge, which points to the repository's previous name.
6. Credit all three co-authors.

## My Contributions

This was a three-person group project; the model and results on this page are the team's work.

- **Primary responsibility – the dataset.** My main role was handling and working with the project's dataset (345 games × 39 early-game features).
- **Secondary contribution – machine learning.** I also contributed to the machine-learning component, to a lesser extent. I was not the sole developer of the Random Forest model and did not handle the full machine-learning pipeline on my own.

## Credits

Course project for *CS Elective 2 – Machine Learning* (A.Y. 2025–2026), co-authored by **Mikko Erron C. Briones**, **Althea Louise B. Ocomen** and **Donn Ronniel G. Salapong**, as listed in the project report. Match data sourced from public Leaguepedia (lol.fandom.com) match histories.
