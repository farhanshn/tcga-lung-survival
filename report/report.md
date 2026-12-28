# Report: Lung Cancer Survival Prediction

## 1. Problem
Can four simple features known at diagnosis rank lung cancer patients by risk of death? Which features matter most, and does XGBoost improve on Cox regression?

## 2. Data
TCGA-CDR has 11,160 patients from 33 cancer types. After selecting LUAD and LUSC and keeping patients with a positive follow-up time, 1,006 patients and 398 deaths remain.

## 3. Method
- Stage grouped into I to IV; unclear values treated as missing.
- Median (age) and most frequent (categorical) imputation, fitted on training folds only.
- Post-diagnosis columns excluded to avoid data leakage.
- Ridge-penalized Cox regression and XGBoost with a Cox objective, 5-fold cross-validation.
- XGBoost explained with SHAP.

## 4. Results
| Model | Mean C-index | Std |
|---|---|---|
| Cox | 0.613 | 0.024 |
| XGBoost | 0.613 | 0.030 |

![Kaplan-Meier](kaplan_meier.png)

![SHAP](shap_summary.png)

Stage I and age were the most important features.

## 5. Limitations
- No treatment or smoking information.
- No external validation.
- No hyperparameter tuning.
- Not suitable for clinical decisions.

## 6. Conclusion
Discrimination is modest (about 0.61), and XGBoost showed no advantage over Cox. Next steps: add clinical and gene expression data, then validate on an independent cohort.
