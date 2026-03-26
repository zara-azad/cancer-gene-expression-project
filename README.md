# Cancer Detection from Gene Expression

## Overview
This project explores whether gene expression values can be used to predict cancer using machine learning.

## Dataset
The dataset contains:
- Gene One expression
- Gene Two expression
- Cancer label (0 = no cancer, 1 = cancer)

The dataset used in this project is publicly available on Kaggle:

https://www.kaggle.com/datasets/brsahan/genomic-data-for-cancer

## Method
- Visualised gene expression data
- Observed separation between cancer and non-cancer samples
- Trained a logistic regression model
- Evaluated using accuracy, confusion matrix, and classification report

## Results
- Accuracy ≈ 86%
- Balanced performance across both classes
- Misclassifications occur in overlapping regions

## Visualisation
- Scatter plot shows clustering of samples
- Decision boundary illustrates how the model separates classes

## Conclusion
Gene expression values contain meaningful predictive signal, allowing a simple model to distinguish cancer from non-cancer samples with reasonable accuracy.
