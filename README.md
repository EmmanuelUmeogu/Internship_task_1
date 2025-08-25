# Project 1 and 2: Titanic Survival Analysis (Jupyter)

## 📌 Overview

This project explores the Titanic dataset to understand survival patterns and build a baseline predictive model. It covers data cleaning, feature engineering, exploratory analysis, and a logistic regression baseline.

## 🎯 Objectives

- Profile dataset and handle missing values

- Calculate Summary Statistics (Mean, Median, Mode, Standard Deviation)

## 📂 Files

- Titanic_Survival_Analysis.ipynb – main notebook

- data/train.csv – training data (from Kaggle Titanic)

- data/test.csv – optional, for inference/consistency

- visualization/ – exported plots (auto-saved by notebook)

## 🛠 Requirements

- Python 3.8+

- Libraries: numpy, pandas, matplotlib, seaborn, scikit-learn, jupyter

## ▶️ How to Run

- Activate your environment and install dependencies.

- Open the notebook and execute all cells sequentially.

- Plots and metrics are displayed inline; figures are also saved to visualization/.

## 🔍 Methodology

- Data Cleaning: Impute Age (median), Embarked (mode), drop/encode Cabin if sparse
