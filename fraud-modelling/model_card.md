# Fraud Detection Model Card

**Project:** Transaction Fraud Detection & Risk Analytics  
**Model:** Random Forest Classifier  
**Status:** Experimental prototype — not approved for production  
**Dataset:** PaySim synthetic mobile-money transactions  
**Task:** Binary classification of fraudulent versus legitimate transactions

## 1. Intended purpose

The model ranks potentially fraudulent transactions for investigation prioritisation. It is an experimental decision-support model. It is not designed to autonomously decline payments, close accounts, exit customers or take other adverse customer actions.

## 2. Data

The PaySim dataset used contains 6,362,620 simulated transactions, including 8,213 fraud-labelled transactions (0.1291%). The source data is synthetic. It is not proprietary bank data and may not represent real transaction populations or real-world fraud patterns.

Initial inputs: transaction amount, log amount, cyclical time encodings and one-hot transaction-type indicators. The initial model excludes raw account identifiers, `isFlaggedFraud`, and the four old/new origin/destination balance fields.

## 3. Split design

| Partition | Steps | Transactions | Fraud cases | Fraud prevalence |
|---|---:|---:|---:|---:|
| Training | 1–445 | 6,010,937 | 5,007 | 0.0833% |
| Validation | 446–594 | 228,103 | 1,552 | 0.6804% |
| Final test | 595–743 | 123,580 | 1,654 | 1.3384% |

Chronological partitions were used to assess later-period generalisation. Target prevalence changes materially across periods and is a major interpretation caveat.

## 4. Model development

Three classifiers were compared: Logistic Regression using SGD with logistic loss, Random Forest, and XGBoost. Random Forest used 100 trees, maximum depth 12, minimum leaf size 50 and balanced class weights. For the tree models, the training sample retained all 5,007 fraud cases and 300,000 randomly sampled legitimate transactions.

## 5. Validation results

At diagnostic threshold 0.50:

| Metric | Logistic Regression | Random Forest | XGBoost |
|---|---:|---:|---:|
| ROC-AUC | 0.9245 | 0.9499 | 0.9511 |
| PR-AUC / Average Precision | 0.1665 | 0.4038 | 0.3910 |
| Precision | 2.88% | 5.18% | 4.64% |
| Recall | 90.34% | 84.99% | 86.79% |
| F1-score | 5.58% | 9.77% | 8.82% |

Random Forest was retained as provisional champion based on validation PR-AUC and investigation-capacity comparisons. XGBoost remains a challenger.

## 6. Final out-of-time test

Random Forest test results at diagnostic threshold 0.50:

| Metric | Result |
|---|---:|
| Accuracy | 89.00% |
| Precision | 9.37% |
| Recall | 83.25% |
| F1-score | 16.85% |
| ROC-AUC | 0.9473 |
| PR-AUC / Average Precision | 0.4805 |

Confusion matrix: TN 108,611; FP 13,315; FN 277; TP 1,377. The model flagged 14,692 transactions (11.89% of the test population).

## 7. Investigation-capacity analysis

| Test investigation capacity | Fraud detected | Recall | Precision |
|---:|---:|---:|---:|
| 0.5% | 503 | 30.41% | 81.39% |
| 1% | 662 | 40.02% | 53.56% |
| 2% | 873 | 52.78% | 35.32% |
| 5% | 1,107 | 66.93% | 17.92% |
| 10% | 1,329 | 80.35% | 10.75% |

These are hypothetical operational-capacity scenarios, not a selected production threshold. Expected metrics account for ties at the capacity boundary.

## 8. Explainability

Permutation feature importance and SHAP global and local explanations were used. Important features included transaction type, transaction amount/log amount and cyclical time encodings. The explanations describe model behaviour, not causality.

## 9. Monitoring

The prototype includes PSI-based input-distribution monitoring, time-window analysis of fraud prevalence and Random Forest performance, and transaction-type segmentation. Moderate PSI was observed for `hour_cos` (0.2472) and `hour_sin` (0.1178). At diagnostic threshold 0.50, TRANSFER recall was 96.39% and CASH_OUT recall was 73.58%; TRANSFER alert rate was 87.58%.

## 10. Limitations and risks

- Synthetic data; limited real-world representativeness.
- Limited feature set; no historical account behaviour, transaction velocity, beneficiary novelty or network features.
- Undersampling and class weighting alter the training distribution.
- Random Forest probabilities have not been calibrated. A separate sigmoid calibration experiment was performed on Logistic Regression only.
- Material target-prevalence changes across partitions.
- High false-alert burden at the diagnostic 0.50 threshold.
- No monetised fraud-loss or investigation-cost framework.
- No independent model validation, production testing, deployment or regulatory approval.

## 11. Further work

Investigate past-only account and beneficiary behaviour features; assess calibration and prevalence sensitivity; perform cost-based operating-point selection; expand temporal and segment testing; establish data-quality, drift, outcome and alert-volume monitoring; and obtain independent validation before any production use.

## 12. Overall assessment

Random Forest demonstrates promising ranking performance on this synthetic dataset and is retained as the provisional champion for this experiment. It remains an experimental prototype and is not suitable for production deployment without further development, independent validation and governance approval.
