# Support Vector Machine (SVM) Feature Ablation Pipeline

## Overview
This repository contains an automated R pipeline designed to evaluate feature importance and model robustness through iterative feature ablation. 

When working with high-dimensional datasets, it is critical to identify the core features driving a model's predictive power and understand how the model degrades as information is removed. This script trains a baseline Support Vector Machine (SVM), ranks features by their absolute importance, and systematically strips away top features to measure the impact on predictive accuracy.

## Key Features
* **Automated Feature Ranking:** Utilizes a linear SVM to establish a baseline and extract variable importance.
* **Iterative Ablation:** Systematically removes the top `n` predictive features (customizable intervals) and retrains the model on the weakened feature set.
* **Performance Tracking:** Evaluates the retrained models against an unseen test set to track accuracy decay.
* **Visualization:** Automatically generates a publication-ready decay curve using `ggplot2`.
* **Reproducibility:** Includes a synthetic data generator to allow users to test the pipeline without requiring access to proprietary datasets.

## Prerequisites
To run this script, you will need R installed along with the following packages:
* `caret`
* `kernlab`
* `dplyr`
* `ggplot2`

You can install these dependencies using:
```R
install.packages(c("caret", "kernlab", "dplyr", "ggplot2"))