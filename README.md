# Multi-Case Data Warehousing & Data Mining Pipeline

End-to-end ETL and data mining project covering association rule mining, supervised classification, and unsupervised clustering across job postings, environmental time series, and vehicle datasets using **Python** and **Altair AI Studio**.

## Overview

This repository documents three distinct data mining case studies, each structured around data preparation (ETL), model building/configuration, evaluation or segmentation, and domain-specific recommendations:

1. **Case 1 — AI & IT Skill Co-occurrence (Association Mining):** Analyzes skill combinations and AI skill prevalence across IT job roles using FP-Growth and Association Rules.
2. **Case 2 — Next-Year CO2 Emission Growth-Risk Prediction (Classification):** Predicts a country's next-year CO2 emission growth-risk tier (`Low`, `Moderate`, `High`) from historical emissions and population growth, comparing Decision Tree, Naive Bayes, and k-NN.
3. **Case 3 — Used-Car Market Segmentation (Clustering):** Groups vehicles into segments based on numerical specifications and pricing using Z-transformation normalization and X-Means clustering.

## Tech Stack & Tools

* **ETL & Data Wrangling:** Python (`pandas`, `re`, `collections.Counter`), Altair AI Studio
* **Data Mining & Modeling:** FP-Growth, Association Rules, Decision Tree, Naive Bayes, k-NN, X-Means
* **Data Formats:** CSV datasets, AI Studio process workflows

## Case Studies

### 1. AI & IT Skill Co-occurrence Analysis (FP-Growth)
* **Source Data:** Kaggle *1.3M LinkedIn Jobs & Skills (2024)* (`linkedin_job_postings.csv` and `job_skills.csv`, ~1.05M records per file; 928,926 matched on `job_link`).
* **ETL Pipeline (Python):**
  * Inner-joined postings and skills on `job_link` and filtered to IT-related roles via regex keyword matching and exclusion filters.
  * Mapped raw job titles into consolidated IT categories (such as Software Engineer/Developer, Data/BI Analyst, ML/AI Engineer, and Data Engineer).
  * Tokenized comma-separated skill strings into lists, tagged skills as `AI` or `Traditional`, flagged postings with `has_ai_skill`, removed empty skill lists, stripped stray quotes, and exported the cleaned dataset.
* **Mining Setup (Altair AI Studio):** Configured `Set Role`, `Select Attributes` (`job_skills`), `FP-Growth` (`min support = 0.01`, itemset size up to 4, producing 2,005 frequent itemsets), and `Create Association Rules` (`min confidence = 0.3`).
* **Key Findings:** Python and SQL anchor frequent IT skill combinations, while AI skills appear most heavily in AI/ML and data-focused roles and co-occur strongly with related analytics/ML terms.

### 2. Country CO2 Emission Growth-Risk Classification
* **Source Data:** Kaggle historical CO2 emissions and country population growth datasets, filtered to the **1970–2020** window.
* **ETL & Feature Engineering (Altair AI Studio):**
  * Filtered attributes and years, de-pivoted wide year columns in the population growth dataset into long country-year rows, and inner-joined on country and year.
  * Used `Lag` and `Generate Attributes` to compute annual `CO2 Growth (%)` and filtered out invalid/mismatched-country lag rows.
  * Shifted growth forward to create `Next Year CO2 Growth (%)`, discretized it into three balanced frequency bins (`Low`: $\le 3.366\%$, `Moderate`: $3.366\%\text{–}5.587\%$, `High`: $\ge 5.587\%$), and set it as the target label using `CO2 Emission (Tons)`, `Population Growth (%)`, and `CO2 Growth (%)` as predictors (8,664 final observations, 70:30 train-test split).
* **Model Comparison (70/30 Split):**
  * **Decision Tree** (gain ratio, pruning enabled): **88.72%** test accuracy.
  * **k-NN** ($k = 5$, weighted vote, Euclidean distance, Z-transformation normalization): **86.53%** test accuracy.
  * **Naive Bayes** (Laplace correction): **75.44%** test accuracy.
* **Key Findings:** Decision Tree achieved the highest overall accuracy and balanced recall across risk tiers, making it the strongest candidate among the tested models for early-warning risk monitoring.

### 3. Vehicle Segmentation Using X-Means Clustering
* **Source Data:** Kaggle used-car dataset (41,919 cleaned records; sampled to **5,000 records** for clustering).
* **ETL & Mining Setup (Altair AI Studio):**
  * Removed duplicates, corrected invalid values, parsed numeric fields, imputed missing values, sampled 5,000 rows, and selected five numerical features (`car_engine_capacity`, `car_age`, `car_price`, `car_mileage`, `car_engine_hp`).
  * Applied Z-transformation normalization so large-scale attributes (such as price and mileage) would not dominate distance calculations, then ran **X-Means** clustering.
* **Key Findings:** X-Means identified **2 clusters** across the 5,000 vehicles—a larger group (**Cluster 0**, 4,051 vehicles / 81.02%) with below-average engine capacity, price, and horsepower, and a smaller group (**Cluster 1**, 949 vehicles / 18.98%) with above-average engine capacity, price, and horsepower alongside lower age and mileage.
