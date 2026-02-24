# Environmental Data Regression Analysis

## Overview
We will use national air quality data originally sourced from the U.S. Environmental Protection Agency (EPA) and accessed through a Kaggle dataset, along with county-level health indicators from the CDC PLACES dataset obtained through Data.gov. In this notebook, we focus on county-level asthma prevalence as our primary dependent variable, with COPD prevalence considered descriptively and as a potential secondary analysis. After cleaning and merging the datasets by county, we will conduct exploratory analysis through visualizations and correlation evaluation. Our statistical models will explore whether higher PM2.5 levels are associated with higher asthma prevalence, while accounting for broad differences between counties such as population size. The results will be visualized to highlight significant patterns and potential implications for both health and the environment.

## Dataset
* PM2.5 environmental dataset (around 5.4M rows)
* CDC health dataset (around 228k rows)
* Final modeling dataset: 601 counties

## Methods
* Data preprocessing and cleaning
* Outlier removal
* Linear regression modeling
* Train/test split (80/20)

## Evaluation Metrics
* R² score
* RMSE

## Key Findings
* PM2.5 alone had limited predictive power
* Population improved performance slightly
* Project focused on exploratory analysis rather than optimization

## Tools
* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib