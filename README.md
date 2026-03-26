# Student Performance Analysis

Exploratory and predictive analysis of student academic performance across Math, Science, and English subjects.


## Overview

This notebook investigates how various factors — study hours, attendance, parental education, and class — relate to student scores, and builds simple regression models to predict overall performance.

## Steps

### 1. Data Loading & Inspection
- Loaded the dataset with pandas
- Previewed with `.head()`, `.info()`, `.describe()`
- Checked for null values

### 2. Exploratory Data Analysis (EDA)
- Computed mean scores for Math, Science, and English
- Grouped statistics by `Class` and `Parental_Education` level
- Calculated standard deviation for Math scores
- Engineered a `Total_Score` feature (average of the three subject scores)

### 3. Correlation Analysis
- Heatmap of Math vs. English score correlation
- Pearson correlation between `Study_Hours_Per_Day` and `Total_Score`
- Full numeric correlation heatmap across all features
- Scatter plots: study hours vs. each subject score, attendance vs. final percentage

### 4. Visualizations
- Histograms of score distributions (Math, Science, English, Final Percentage)
- Boxplots per subject
- Bar chart of average scores by parental education level
- Bar chart of performance level distribution (Poor / Average / Good / Excellent)
- Bar chart comparing previous vs. final scores by performance level

### 5. Machine Learning — Linear Regression
- Built separate simple linear regression models to predict `Total_Score` from:
  - `Math_Score`
  - `English_Score`
  - `Science_Score`
- Used an 80/20 train-test split
- Evaluated with MSE and R² score

## Libraries

`pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`, `scikit-learn`
