# MVHE-SDA: Thyroid Cancer Recurrence Prediction

## Overview

This repository contains the source code and experimental results of 
**Multi-View Heterogeneous Ensemble with Synthetic Data Augmentation 
(MVHE-SDA)** for thyroid cancer recurrence prediction.

The proposed framework integrates:

- CTGAN-based minority-class synthetic data augmentation.
- Multi-view feature representation using PCA, TSVD, and UMAP.
- Heterogeneous classification using RF, XGBoost, and SVM.
- Equal-weight soft voting for final recurrence prediction.

## Dataset

Differentiated Thyroid Cancer Recurrence Dataset:

- 383 patients.
- 16 clinical features.
- 108 recurrence cases.
- 275 non-recurrence cases.

Dataset source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/915)

## Experimental Results

The proposed MVHE-SDA achieves the following results:

| Metric | Performance |
|---|---:|
| Balanced Accuracy | 90.18% |
| AUC | 97.20% |
| Sensitivity | 96.30% |
| Specificity | 84.06% |

## Additional Experiments

In addition to PCA, TSVD, and UMAP, this repository provides 
experimental results for eight dimensionality reduction methods:

- PCA
- FastICA
- TSVD
- NMF
- UMAP
- t-SNE
- Isomap
- LLE

Each method is evaluated using six classifiers: RF, GB, SVM, 
LR, KNN, and FNN, resulting in 48 baseline configurations.

The complete experimental results and visualization figures 
are provided in this repository.

## Experimental Settings

- Stratified train-test split: 75:25
- Random seed: 321
- Representation dimensions: 3
- CTGAN training epochs: 300 (MVHE-SDA only)
- Classification threshold: 0.5

## Evaluation Metrics

Balanced Accuracy, AUC, Sensitivity, Specificity, Accuracy, 
Precision, and F1-score.

## Requirements

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Scikit-learn
- XGBoost
- UMAP-learn
- openTSNE
- CTGAN
- Matplotlib

## Usage

Open the corresponding Jupyter notebooks and execute all cells 
to reproduce the experiments.

## Authors

- Minh-Anh H. Nguyen
- Hiep Huynh
- My-Phuong Ngo

## Paper

**Multi-View Heterogeneous Ensemble with Synthetic Data 
Augmentation for Thyroid Cancer Recurrence Prediction**

FJCAI 2027.

## Acknowledgments

This research utilizes the publicly available Differentiated 
Thyroid Cancer Recurrence dataset from the UCI Machine 
Learning Repository.