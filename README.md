# Early Warning for Late Deliveries

[Русская версия](README_RU.md) · [Russian notebook](delivery_delay_risk_prediction_RU.ipynb) · [English notebook](delivery_delay_risk_prediction_EN.ipynb)

## Business objective

The project ranks orders by delay risk to support dispatch prioritization. It tests whether geography and customer behavior improve prediction over a model based on order characteristics. The target is **ROC-AUC above 0.75** on a held-out sample.

## Machine learning task

This is binary order classification with late delivery as the positive class. ROC-AUC evaluates the risk ranking. The operating threshold determines which orders are flagged for review.

## Data and evaluation design

The source tables have **180,519 orders** and **20,652 customer profiles**. Profiles include coordinates and behavioral measures. Orders include date, shipping mode, price, and the delay label. About 55% of orders were delayed. After preparation, a customer-grouped split yielded **107,721**, **35,355**, and **36,013** orders for training, validation, and test. Customers do not overlap across splits. This tests generalization to different customers, while changing delivery operations call for a chronological assessment.

## Experiments

1. **Order-only baselines.** Logistic regression and CatBoost use order characteristics. CatBoost crossed the validation target before the customer segmentation was added.
2. **Add cluster information.** After checking the geographic and behavioral data, each customer receives two cluster assignments. CatBoost uses them either as numbers or as categories. The categorical version reached ROC-AUC 0.7651 versus 0.7615 for the numeric version.
3. **Select granularity.** Cluster counts were selected on validation. The 12-and-8 configuration was then assessed on the test data. Shipping mode and order hour lead the saved feature-importance comparison.

## Results

The selected **CatBoost** model uses 12 geographic and 8 behavioral clusters as categorical variables. It reached **0.7637 ROC-AUC** on the test set.

| Configuration | Split | ROC-AUC |
| --- | --- | ---: |
| Order-only logistic regression | Validation | 0.7343 |
| Order-only CatBoost | Validation | 0.7581 |
| CatBoost with initial segmentation | Validation | 0.7651 |
| CatBoost after cluster-count selection | Validation | **0.7756** |
| Selected model | Test | **0.7637** |

The notebooks include original saved results. Selected outputs that expose individual records or private environment details are omitted.

![Confusion matrix for late-delivery classification](results.png)

## Interpretation

The recorded decision threshold yields **8,053 missed delays** and **2,294 false alarms**. Risk ranking supports prioritization, while an intervention threshold depends on dispatcher capacity and the relative cost of misses and alerts. Source data are excluded.

**Tools.** CatBoost, scikit-learn, GeoPandas, pandas, and PhiK.

## Project materials

- [English notebook](delivery_delay_risk_prediction_EN.ipynb)
