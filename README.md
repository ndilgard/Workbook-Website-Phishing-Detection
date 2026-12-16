# Workbook: Website Phishing Detection

A Google Colab notebook that classifies website URLs as phishing or legitimate using a
Random Forest classifier, trained on structural and lexical features extracted from URLs.

## How it works

The model trains on the [Phishing Dataset for Machine Learning](https://www.kaggle.com/datasets/shashwatwork/phishing-dataset-for-machine-learning)
(10,000 URLs, 48 features) and predicts a binary label: phishing or legitimate.

**Results:** 98.5% accuracy, 98.5% precision, 98.6% recall on the held-out test set, with
a balanced error rate (18 false positives, 20 false negatives out of 2,500 test samples).

**Feature importance:** the model relies most heavily on structural mismatches between what
a page claims to be and what it actually links to or loads from — e.g. the percentage of
external hyperlinks, redirect patterns, and domain-name mismatches — rather than simple
surface traits like raw URL length. This lines up with how phishing kits actually work:
cloning a legitimate site's appearance while routing forms, scripts, and resources elsewhere.

## Setup

1. Open the notebook in [Google Colab](https://colab.research.google.com/).
2. Run all cells (Runtime → Run all). The dataset downloads automatically via `kagglehub` —
   no manual upload or Kaggle account needed, since it's a public dataset.

## Possible future features

- **Cross-validation** in place of a single train/test split, to confirm the reported
  accuracy holds up across different data splits rather than one lucky split.
- **Model comparison** — benchmark Random Forest against logistic regression and/or
  XGBoost on the same data, to compare tradeoffs (accuracy, interpretability, speed).
- **Hyperparameter tuning** (e.g. `GridSearchCV` over `n_estimators`, `max_depth`) to see
  whether the default Random Forest settings are actually close to optimal.
- **A simple URL-input demo** — take a raw URL, extract the same 48 features live, and
  return a prediction, rather than only evaluating on the pre-built dataset.
