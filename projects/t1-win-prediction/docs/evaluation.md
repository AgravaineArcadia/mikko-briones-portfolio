[← Back to T1 Win Prediction](../README.md)

# Evaluation

All numbers come from the saved cell outputs of `final_t1winprobab_rf_optuna.ipynb` in the source repository (run in Google Colab, December 2025). Values marked *derived* were calculated from those outputs for this document.

## Results

| Model | Split | n | Accuracy | Precision | Recall | F1 (*derived*) |
|---|---|---|---|---|---|---|
| Default Random Forest | Validation | 52 | 75.0 % | 73.8 % | 93.9 % | 82.7 % |
| Default Random Forest | Test | 52 | 82.7 % | 81.6 % | 93.9 % | 87.3 % |
| **Optuna-tuned Random Forest** | **Test** | **52** | **80.8 %** | **81.1 %** | **90.9 %** | **85.7 %** |
| Majority class (always "win") | Test | 52 | 63.5 % | 63.5 % | 100 % | 77.6 % |

Positive class = T1 win.

### Confusion matrix – tuned model, test split

| | Predicted loss | Predicted win |
|---|---|---|
| **Actual loss (19)** | 12 (TN) | 7 (FP) |
| **Actual win (33)** | 3 (FN) | 30 (TP) |

- Specificity (losses correctly identified): 12 / 19 = 63.2 % (*derived*).
- The model is much better at recognising wins than losses. This fits the data: T1 won 63.5 % of the games, and an early lead is a stronger signal for a win than an early deficit is for a loss.

## How to read these numbers

- **Small sample.** With 52 test games, one prediction is worth ≈ 1.9 accuracy points. The difference between the default (82.7 %) and the tuned forest (80.8 %) is a single game and should not be read as tuning making the model worse – or better.
- **Cross-validation is a better guide than the single test split.** The best 5-fold CV accuracy on the training data was 74.3 %, noticeably below both test scores, which suggests that the 52-game test split happened to be on the easier side.
- **Compare against the baseline.** Predicting "win" every time already gives 63.5 % accuracy, so the meaningful gain from the model is roughly 15–20 percentage points, not 80.

## Potential sources of bias

| Source | Effect |
|---|---|
| Games from the same series in train and test | Shared opponent, patch and form can make test results optimistic |
| Class imbalance (63.5 % wins) | Pushes the model towards predicting wins; visible in the false-positive count |
| One team only | Learned relationships reflect T1's play style and opponents |
| Manual data entry | Possible transcription errors |
| Unseeded baseline and Optuna sampler | Re-runs produce slightly different numbers |
| Impurity-based feature importance | Can favour continuous, high-variance features (e.g. gold) over binary ones (e.g. first blood) |

## Interpretation

Gold difference at 14 minutes dominates the feature importances, followed by kill difference and total gold. Binary objectives such as first blood and first dragon rank low. This agrees with the common view that early resource advantage matters more than any single early event, but it is an association within this dataset, not a causal claim.
