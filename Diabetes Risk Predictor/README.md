# Diabetes Risk Predictor

## Overview

This folder contains an exploratory data analysis and machine learning pipeline for predicting diabetes risk based on diagnostic and medical measurement features. The project uses the Pima Indians Diabetes Database to analyze health indicators such as glucose levels, BMI, blood pressure, and age to determine diabetes outcomes.

## Tech Stack

* **Libraries:** Pandas, NumPy, Matplotlib, and Seaborn.


* **Language:** Python (Jupyter Notebooks).

## Dataset

The project utilizes the `diabetes.csv` dataset, which contains 768 patient records with 9 specific health and clinical attributes:

* **Pregnancies:** Number of times pregnant


* **Glucose:** Plasma glucose concentration a 2 hours in an oral glucose tolerance test


* **BloodPressure:** Diastolic blood pressure (mm Hg)


* **SkinThickness:** Triceps skin fold thickness (mm)


* **Insulin:** 2-Hour serum insulin (mu U/ml)


* **BMI:** Body mass index (weight in kg/(height in m)^2)


* **DiabetesPedigreeFunction:** Diabetes pedigree function (scoring likelihood based on family history)


* **Age:** Age (years)


* **Outcome:** Class variable (0 for non-diabetic, 1 for diabetic)



## Exploratory Data Analysis

The pipeline includes comprehensive data profiling and visualization steps:

* **Data Overview:** Loading data using Pandas, reviewing data types, non-null counts, and basic structural information (`head()`, `info()`, `describe()`).
* **Data Cleaning & Validation:** Checking for missing values (`isna().sum()`) and duplicate rows (`duplicated().sum()`).
* **Distribution Analysis:** Analyzing target class distributions using Seaborn count plots for the `Outcome` variable.
* **Outlier Detection:** Utilizing Seaborn box plots across all numerical features to spot distributional skews and potential outliers.
