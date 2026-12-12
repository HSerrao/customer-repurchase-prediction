# Feature engineering v7: CV F1 summary (temporal CV, 4 folds, 90-day gap)

## Decision Tree and Random Forest, before vs after

| Model | Features + selector | CV F1 @0.5 | CV F1 tuned thr | CV ROC AUC | Holdout F1 | Holdout ROC AUC |
|---|---|---|---|---|---|---|
| Decision Tree | v6 + RF importance (before) | 0.7214 | 0.7256 | 0.7525 | 0.7803 | 0.7890 |
| Decision Tree | v7 + ANOVA F top 25% (after) | 0.7279 | 0.7374 | 0.7656 | 0.7537 | 0.7670 |
| Random Forest | v6 + RF importance (before) | 0.7362 | 0.7412 | 0.7831 | 0.7790 | 0.7976 |
| Random Forest | v7 + RF importance (after) | 0.7378 | 0.7445 | 0.7865 | 0.7825 | 0.8011 |
| Logistic Regression (reference) | v6 + RF importance | 0.7456 | 0.7467 | 0.7863 | n/a | n/a |

## Feature selection methods on v7 (CV F1 @0.5, Δ vs no selection, folds better)

| Method | Kept (of 136) | Decision Tree | Random Forest |
|---|---|---|---|
| none | 136 | 0.7100 | 0.7371 |
| filter: MI top 50% | 68 | 0.7104 (+0.0003, 1/4) | 0.7357 (−0.0014, 1/4) |
| filter: MI top 25% | 34 | 0.7053 (−0.0047, 2/4) | 0.7290 (−0.0081, 0/4) |
| filter: ANOVA F top 50% | 68 | 0.7145 (+0.0045, 2/4) | 0.7405 (+0.0034, 3/4) |
| **filter: ANOVA F top 25%** | 34 | **0.7279 (+0.0178, 4/4)** | 0.7372 (+0.0001, 2/4) |
| wrapper: RFE-LR 50% | 68 | 0.7132 (+0.0032, 3/4) | 0.7338 (−0.0033, 1/4) |
| wrapper: RFE-DT 50% | 68 | 0.7093 (−0.0007, 1/4) | 0.7351 (−0.0020, 2/4) |
| embedded: L1 (C=0.05) | 33 | 0.7101 (+0.0001, 1/4) | 0.7368 (−0.0003, 1/4), best AUC 0.7892 |
| embedded: L1 (C=0.1) | 48 | 0.7085 (−0.0016, 2/4) | 0.7371 (0.0000, 3/4) |
| embedded: RF importance (median) | 69 | 0.7100 (0.0000, 0/4) | 0.7378 (+0.0007, 1/4) |
| embedded: RF importance (mean) | 43 | 0.7079 (−0.0021, 0/4) | 0.7374 (+0.0004, 2/4) |
