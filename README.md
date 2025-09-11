# Predictive Analytics Case Studies: Credit Card Fraud Detection & U.S. Nursing Home Quality Analytics

Two end-to-end predictive analytics case studies built in RapidMiner for a Deakin University data mining unit (MIS272 — Predictive Analytics). Each project takes a real dataset through data cleaning, exploratory pattern discovery, iterative model building, and rigorous evaluation, producing boardroom-ready recommendations grounded in validated metrics (not just notebook output).

- **Case Study 1** — classification models to flag fraudulent credit card transactions for a financial services firm.
- **Case Study 2** — clustering, regression, and association rule mining to explain and predict U.S. nursing home quality ratings.

## Case Study 1: Credit Card Fraud Detection

**Business problem:** A financial services firm needs to identify fraudulent credit card transactions in near real time, understand which transaction circumstances carry the highest fraud risk, and support fraud-prevention strategy with an interpretable, validated classifier.

**Dataset:** 9,196 credit card transactions with transaction type, card count, date/time, amount, merchant category code (MCC), and merchant name.

**Methodology:**
- Data cleaning: removed the low-signal "Errors?" column, mean-imputed "Use Chip" (missing in only 0.15% of records), engineered dummy variables for swipe/chip/online transactions, and converted the fraud flag to a binomial target.
- Exploratory analysis surfaced class imbalance (8,769 legitimate vs. 427 fraudulent transactions), seasonal spikes in fraud during months 10–11, and elevated fraud rates for online and swipe transactions versus chip transactions.
- Modelling: decision tree (with depth optimized across 100 iterations from 1–100), k‑NN, random forest, gradient boosted trees, and voting/stacking ensembles (decision tree + k‑NN + naive Bayes), each evaluated with both a 70/30 hold-out split and 10-fold cross-validation.

**Results** (cross-validation sampling; see `assets/fraud-model-performance-table.png`):

| Model | Parameters | Accuracy | Kappa |
|---|---|---|---|
| Decision Tree | Depth = 10 | 98.13% ± 0.36% | 0.757 ± 0.051 |
| k-NN | k = 5 | 96.80% ± 0.22% | 0.566 ± 0.053 |
| Optimized Decision Tree | Depth = 19 | 98.70% ± 0.49% | 0.851 ± 0.056 |
| Random Forest | 100 trees, Depth = 5 | 98.33% ± 0.36% | 0.771 ± 0.063 |
| Gradient Boosted Tree | 100 iterations, Depth = 5 | 98.42% ± 0.42% | 0.807 ± 0.060 |
| Voting | Decision Tree + k-NN + Naive Bayes | 98.18% ± 0.25% | 0.766 ± 0.042 |
| **Stacking (selected model)** | Decision Tree + k-NN + Naive Bayes | **98.95% ± 0.37%** | **0.879 ± 0.044** |

The selected cross-validated stacking model achieved a **99.52% recall on legitimate transactions** and an **87.12% recall on fraudulent transactions**, with MCC (information gain = 0.052) and online-transaction flag (information gain = 0.042) as the strongest predictors.

**Deliverables in this folder:** final report (PDF) and the supporting exploratory charts used in it (`case-study-1-fraud-detection/`).

## Case Study 2: U.S. Nursing Home Quality Analytics

**Business problem:** Identify which operational factors distinguish high-rated nursing homes, build a model that predicts a facility's overall quality rating from its operational metrics, and surface regional ownership patterns that inform strategic planning for operators and regulators.

**Dataset:** 9,998 U.S. nursing home records (25 attributes covering ownership type, staffing, health inspection scores, quality measures, fines, and location); 302 records (3.02%) with missing attributes were removed.

**Methodology:**
- **Regression:** an M5 Prime linear regression predicting overall facility rating, tuned via a multicollinearity-tolerance grid search (0.1–0.5) across hold-out and 10-fold cross-validation sampling, then compared against a generalized linear model and a linear regression + k‑NN + GLM stacking ensemble.
- **Clustering:** K-means clustering (grid-searched k = 3–22, with both range and proportion normalization, plus a randomized k-search) to segment facilities by quality-driving attributes.
- **Association rule mining:** facilities were segmented by state and ownership type, then mined with W-Apriori, FP-Growth (support thresholds of 0.05 and 0.03, confidence 0.8), and W-Predictive Apriori to uncover ownership co-occurrence patterns across states.

**Results:**

| Model | Parameters | R² (Squared Correlation) | RMSE |
|---|---|---|---|
| 10-fold CV M5 Prime Linear Regression | Min tolerance = 0.3 | 0.878 ± 0.010 | 0.492 ± 0.024 |
| **Optimized Hold-out M5 Prime Linear Regression (selected model)** | Min tolerance = 0.1, 70/30 split | **0.898** | **0.454 ± 0.000** |
| Generalized Linear Model (weight selection) | Min tolerance = 0.3, 10-fold CV | 0.896 ± 0.005 | 0.454 ± 0.009 |
| Stacking — Linear Regression, k-NN, GLM | Optimized tolerance = 0.1 | 0.940 ± 0.005 (flagged as likely overfit) | 0.344 ± 0.015 |

The selected model explains **89.8% of the variance in overall nursing home rating** using health inspection rating, quality measure rating, staffing rating, RN staffing rating, and reported RN staffing hours per resident per day as predictors.

For clustering, **k = 8 produced the best separation** (Davies-Bouldin = 1.191, WCSS = 0.131), while k = 5 offered comparable, more interpretable segmentation for operational use.

The strongest association rule (FP-Growth, min support = 0.03) found that states with **government-city and government-federal facilities show a lift of 4.727** for also containing for-profit individual, government-hospital, and government city/county facilities — indicating that government nursing home infrastructure tends to co-locate with private providers at the state level.

**Deliverables in this folder:** final report (PDF) and the complete, numbered sequence of 19 RapidMiner process files (`.rmp`) used to build and iterate the models (`case-study-2-nursing-home-analytics/pipeline/`).

## Tech Stack

RapidMiner Studio (data cleaning, M5 Prime linear regression, decision tree / k-NN / random forest / gradient boosted tree / naive Bayes classifiers, voting & stacking ensembles, K-means clustering, W-Apriori, FP-Growth, W-Predictive Apriori), Microsoft Excel (data sourcing).

## Repository Structure

```
README.md
LICENSE
case-study-1-fraud-detection/
    Rattu_Rafael_s224634748_MIS272_A1.pdf   — final report
    *.png                                    — exploratory data visualizations
case-study-2-nursing-home-analytics/
    Rattu_Rafael_224634748_MIS272_A2.pdf    — final report
    pipeline/                                — 19 numbered RapidMiner (.rmp) process files
assets/                                      — key figures extracted from the reports
```

## Author

Rafael Justin Rattu — Business Analytics, Deakin University
