# Transaction Fraud Detection & Risk Analytics

An independent machine learning project exploring transaction fraud detection, model development, explainability and model monitoring.

## Project overview

This project uses the PaySim synthetic mobile-money transaction dataset to develop and compare three fraud classification models:

- Logistic Regression
- Random Forest
- XGBoost

The objective is to assess fraud detection performance under severe class imbalance and examine the operational trade-offs between fraud detection, false-positive alerts and investigation capacity.

## Key results

**Selected model: Random Forest**

| Metric | Validation | Out-of-time test |
|---|---:|---:|
| ROC-AUC | 0.9499 | 0.9473 |
| PR-AUC | 0.4038 | 0.4805 |
| Precision | 5.18% | 9.37% |
| Recall | 84.99% | 83.25% |

The final test evaluation covers 123,580 transactions, including 1,654 fraudulent transactions.

## Technical approach

- Exploratory data analysis and feature engineering.
- Chronological training, validation and test separation.
- Imbalanced classification and class weighting.
- Threshold sensitivity and investigation-capacity analysis.
- Permutation importance and SHAP explainability.
- Population Stability Index and temporal performance monitoring.
- Segment-level fraud performance analysis.

## Project files

The complete project is available in the `fraud-modelling/` directory.

- [Open the modelling notebook](fraud-modelling/01_transaction_fraud_detection.ipynb)
- [Project documentation](fraud-modelling/README.md)
- [Fraud model card](fraud-modelling/model_card.md)
- [Python dependencies](fraud-modelling/requirements.txt)
- [Model evaluation and monitoring outputs](fraud-modelling/outputs/)

## Dataset

PaySim synthetic mobile-money transactions.

The original dataset is not included in this repository. Refer to the [PaySim dataset](https://www.kaggle.com/datasets/ealaxi/paysim1).

## Disclaimer

This is an independent experimental modelling project using synthetic data. It is not affiliated with or endorsed by any financial institution.

The model is not production-approved or independently validated. Further feature engineering, calibration, economic threshold optimisation and independent validation would be required before real-world deployment.
