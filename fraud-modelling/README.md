# Transaction Fraud Detection & Risk Analytics

**Project type:** Independent machine-learning project  
**Status:** Experimental prototype; not approved for production  
**Dataset:** PaySim synthetic mobile-money transactions  
**Tools:** Python, pandas, NumPy, scikit-learn, XGBoost, SHAP, Matplotlib and SciPy

## Overview

This project develops and compares transaction-level fraud classifiers on a highly imbalanced synthetic dataset. The objective is to assess how well models rank potentially fraudulent transactions and to understand the operational implications of investigation-capacity constraints.

The analysis covers data exploration, feature engineering, chronological splitting, Logistic Regression, Random Forest and XGBoost, threshold and capacity analysis, SHAP explanations, feature stability, time monitoring and transaction-type segmentation.

## Dataset

The PaySim dataset used in this experiment contains 6,362,620 transactions, including 8,213 records labelled as fraud (0.1291%). It is synthetic and must not be interpreted as representative of all real banking fraud patterns.

Source: [PaySim dataset page on Kaggle](https://www.kaggle.com/datasets/ealaxi/paysim1). The original CSV/ZIP is not stored in this repository.

## Methodology

### Chronological split

| Partition | Steps | Transactions | Fraud cases | Fraud prevalence |
|---|---:|---:|---:|---:|
| Training | 1–445 | 6,010,937 | 5,007 | 0.0833% |
| Validation | 446–594 | 228,103 | 1,552 | 0.6804% |
| Final test | 595–743 | 123,580 | 1,654 | 1.3384% |

The final test period was reserved for out-of-time evaluation. Fraud prevalence differs materially across partitions, so this distribution shift is an important limitation when interpreting results.

### Features

The initial feature set contains transaction amount, log-transformed amount, cyclical time features (`hour_sin`, `hour_cos`) and one-hot encoded transaction-type indicators. Raw account identifiers, the existing `isFlaggedFraud` field and four balance fields were excluded from the initial model inputs.

### Models

- Logistic Regression, implemented with stochastic gradient descent and logistic loss.
- Random Forest, trained using all 5,007 training fraud examples and a sampled subset of 300,000 legitimate transactions, with class weighting.
- XGBoost, trained on the same sampled training population with positive-class weighting.

## Results

### Validation comparison at diagnostic threshold 0.50

| Metric | Logistic Regression | Random Forest | XGBoost |
|---|---:|---:|---:|
| ROC-AUC | 0.9245 | 0.9499 | 0.9511 |
| Average Precision (PR-AUC) | 0.1665 | 0.4038 | 0.3910 |
| Precision | 2.88% | 5.18% | 4.64% |
| Recall | 90.34% | 84.99% | 86.79% |
| F1-score | 5.58% | 9.77% | 8.82% |

Random Forest was retained as the provisional champion based on its validation Average Precision and investigation-capacity results. XGBoost remains a credible challenger: its ROC-AUC was marginally higher, but its validation PR-AUC was lower.

![Validation ROC-AUC comparison](outputs/figures/model_comparison_roc_auc.png)

![Validation PR-AUC comparison](outputs/figures/model_comparison_pr_auc.png)

### Random Forest: final out-of-time test

| Metric | Result |
|---|---:|
| Accuracy | 89.00% |
| Precision | 9.37% |
| Recall | 83.25% |
| F1-score | 16.85% |
| ROC-AUC | 0.9473 |
| Average Precision (PR-AUC) | 0.4805 |

At the diagnostic threshold of 0.50, the model detected 1,377 of 1,654 fraudulent test transactions and generated 13,315 false alerts. The alert rate was 11.89%.

### Investigation-capacity analysis

On the final test set, ranking the highest-risk transactions yielded the following expected results. Ties at the capacity boundary are handled using expected random selection.

| Investigation capacity | Fraud detected | Recall | Precision |
|---:|---:|---:|---:|
| 0.5% | 503 | 30.41% | 81.39% |
| 1% | 662 | 40.02% | 53.56% |
| 2% | 873 | 52.78% | 35.32% |
| 5% | 1,107 | 66.93% | 17.92% |
| 10% | 1,329 | 80.35% | 10.75% |

These are illustrative capacity scenarios, not an approved operating policy or production threshold.

## Explainability and monitoring

Permutation importance and SHAP were used to examine global feature contributions and selected individual predictions. Feature population stability, fraud prevalence, alert rate, precision and recall were also examined over time and by transaction type.

The analysis found moderate distribution shifts in cyclical time features (`hour_cos` PSI 0.2472; `hour_sin` PSI 0.1178). At the diagnostic threshold of 0.50, segment results differed: TRANSFER recall was 96.39% and CASH_OUT recall was 73.58%. The TRANSFER alert rate was 87.58%, indicating a substantial false-alert burden in that segment.

![Random Forest SHAP summary](outputs/figures/random_forest_shap_beeswarm.png)

![Random Forest SHAP global importance](outputs/figures/random_forest_shap_importance.png)

## Limitations

- PaySim is synthetic and does not represent the complete complexity of real bank transaction behaviour.
- The initial feature set excludes historical account behaviour, transaction velocity, beneficiary novelty and network features.
- Tree models were trained on an undersampled legitimate class with class weighting; their probability outputs should not be assumed calibrated to the natural population.
- Random Forest probability calibration was not completed. The separate sigmoid-calibration experiment applied to Logistic Regression, not Random Forest.
- Fraud prevalence changed materially between training, validation and test periods.
- No monetary fraud-loss assumptions or investigation-cost data were available for economic threshold optimisation.
- The project has not undergone independent validation, production testing or regulatory approval.

## Documentation

A detailed model card is included both at the end of the notebook and as [`model_card.md`](model_card.md) for convenient review.

## Reproducibility

1. Open `01_transaction_fraud_detection.ipynb` in Google Colab.
2. Obtain the PaySim CSV separately from the dataset source; the dataset is not committed here.
3. Execute notebook cells in order.
4. The notebook uses fixed random seeds for sampling and model initialisation.

Package versions observed during development are recorded in `requirements.txt`. Google Colab's base image and dependency versions can change; a fully pinned container environment has not been established.

## Conclusion

This independent project demonstrates an experimental workflow for imbalanced fraud classification, model comparison, chronological out-of-time evaluation, investigation-capacity analysis, explainability and monitoring. Random Forest showed promising ranking performance on this synthetic dataset, but the model remains an experimental prototype and is not ready for real-world deployment.
