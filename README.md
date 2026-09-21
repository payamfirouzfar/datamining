# Data-Mining Project: Speech Emotion Features

This repository contains notebooks and reports from a data-mining project based on acoustic features derived from the RAVDESS speech-emotion dataset.

The work explores several stages of a typical data-mining pipeline rather than presenting one final packaged model.

## Topics explored

- exploratory analysis and missing-value checks
- preprocessing of numerical and categorical features
- variance-based and univariate feature selection
- principal component analysis
- clustering and silhouette analysis
- outlier detection with several algorithms
- class balancing and oversampling
- classification with methods such as k-nearest neighbours, Naive Bayes, support-vector machines, logistic regression, and decision trees
- regression and ensemble experiments in the broader analysis notebooks

## Files

- `datamining2_featureselection_(1).ipynb` — feature selection, anomaly detection, and classification experiments
- `project_firouzfar (3).ipynb` and `projjjj-Copy2.ipynb` — broader exploratory and modelling work
- `DDAM (1).pdf`, `DM2_3.pdf`, and `Data_Mining (19).pdf` — supporting project reports

## Before running

The notebooks expect files such as `ravdess_features.csv`, `RavdessAudioOnlyFeatures_TRAIN.csv`, and `RavdessAudioOnlyFeatures_TEST.csv`. These datasets are not included, and one notebook still contains an original local Windows path. Update the paths and provide the feature files before running the analysis.

Dependencies include pandas, NumPy, Matplotlib, Seaborn, scikit-learn, XGBoost, Plotly, and additional packages used in individual experiments.

## Note

These are research and course notebooks preserved with their exploratory branches. Results should be reproduced from the same data split before they are compared or reused.
