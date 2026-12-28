# Lung Cancer Survival Prediction

Predicting overall survival of lung cancer patients (TCGA LUAD & LUSC) from clinical data, using Cox regression and XGBoost, with SHAP-based explanations.

## Problem statement
Using information available at diagnosis (age, gender, stage, tumor type), rank patients by their risk of death. Many patients are censored (still alive at last follow-up), so this is a survival analysis problem.

## Data
TCGA Pan-Cancer Clinical Data Resource (Liu et al., Cell 2018), from
[Hugging Face](https://huggingface.co/datasets/gabrielaltay/tcga-pancanatlas-cdr).
Download the `cdr` parquet file into `data/`.

## Structure
```
├── data/
├── notebooks/lung_survival.ipynb
├── reports/
├── requirements.txt
└── README.md
```

## Run
```bash
pip install -r requirements.txt
jupyter notebook notebooks/lung_survival.ipynb
```

## Results (5-fold cross-validation)
| Model | C-index |
|---|---|
| Cox | 0.613 ± 0.024 |
| XGBoost (Cox) | 0.613 ± 0.030 |
