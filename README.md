
# Predicting Corporate Bankruptcy Using Financial Ratios

**Author:** Rina Mondal  
**University:** University of Connecticut  
**Program:** M.S. in Quantitative Economics  
**Course:** ECON 5317  
**Research Guidance:** Professor Min Seong Kim  

---

## Project Links

- [Live Project – HTML Report](https://datascience-1100.github.io/Corporate-Bankruptcy-Prediction-Using-Financial-Ratios/project_bankruptcy_prediction.html)
- [Research Paper – PDF](./Bankruptcy_Research_Report_Rina_Mondal.pdf)
- [Jupyter Notebook – Python Code](https://github.com/datascience-1100/Corporate-Bankruptcy-Prediction-Using-Financial-Ratios/blob/main/Corporate_Bankruptcy_Prediction_Using%20Financial%20Ratios%20%281%29.ipynb)
- [Dataset](./5year.arff)

## Project Overview

This research examines how machine learning models can predict corporate bankruptcy one year in advance using financial ratios.

The study compares different classification algorithms, identifies important financial indicators, and investigates whether maximizing statistical predictive performance necessarily minimizes economic losses.

## Research Questions

1. How effectively can machine learning models predict corporate bankruptcy using financial ratios?
2. Which financial indicators are most important in predicting bankruptcy?
3. How does classification threshold optimization affect precision and recall?
4. Does maximizing statistical predictive performance necessarily minimize economic losses under asymmetric misclassification costs?

## Dataset

The study uses the Polish Companies Bankruptcy dataset from the UCI Machine Learning Repository.

| Description | Details |
|---|---:|
| Original observations | 5,910 |
| Cleaned observations | 5,850 |
| Original financial ratios | 64 |
| Final predictors | 63 |
| Training observations | 4,680 |
| Testing observations | 1,170 |
| Bankruptcy rate | 6.97% |

**Data source:** [UCI Machine Learning Repository](https://doi.org/10.24432/C5F600)

## Machine Learning Models

Five classification algorithms were implemented and evaluated:

- Logistic Regression
- Quadratic Discriminant Analysis (QDA)
- K-Nearest Neighbors (KNN)
- Random Forest
- XGBoost

## Research Methodology

### 1. Data Cleaning and Preprocessing

- Duplicate removal
- Missing value analysis and imputation
- Quantile transformation
- Stratified train-test splitting
- Class imbalance analysis
- Class weighting
- Data leakage prevention

### 2. Exploratory Data Analysis

- Financial ratio distributions
- Financial distress indicators
- Bankruptcy risk analysis
- Pearson and Spearman correlation
- Mutual information analysis
- Cochran-Armitage trend test

### 3. Model Development and Evaluation

- Baseline model comparison
- Five-fold stratified cross-validation
- Randomized hyperparameter search
- Training-validation performance gap analysis
- Overfitting assessment

### 4. Feature Selection and Dimensionality Reduction

- Correlation-based feature selection
- XGBoost feature importance
- Hybrid feature selection
- Principal Component Analysis (PCA)

### 5. Model Regularization and Optimization

- L1 and L2 regularization
- Constrained optimization
- Model complexity control
- Bias-variance trade-off
- Training-validation gap minimization

### 6. Statistical Inference

- Bootstrap resampling with 2,000 iterations
- 95% bootstrap confidence intervals
- Predictive performance uncertainty analysis

### 7. Economic Cost Analysis

- Classification threshold optimization
- Precision-recall trade-off
- Asymmetric misclassification costs
- Cost-sensitive decision-making
- Economic loss minimization

## Final Model Performance

Regularized XGBoost was selected as the final model.

| Evaluation Metric | Test Performance |
|---|---:|
| Accuracy | 96.41% |
| Balanced Accuracy | 87.92% |
| Precision | 72.73% |
| Recall | 78.05% |
| F1-Score | 0.7529 |
| ROC-AUC | 0.9617 |
| Average Precision | 0.8260 |

The final model correctly identified 64 out of 82 bankrupt companies in the test dataset.

## Key Research Findings

- XGBoost outperformed the other four machine learning models.
- Profitability and debt repayment capacity were among the most important predictors of bankruptcy.
- Retaining the original financial ratios performed better than PCA-based feature transformation.
- Regularization reduced the training-validation performance gap.
- Maximizing statistical predictive performance does not necessarily minimize economic losses.
- Under a hypothetical 20:1 misclassification cost ratio, cost-sensitive threshold optimization reduced estimated economic losses by 16.15%.

## Technologies and Skills

- Python
- NumPy
- Pandas
- Scikit-learn
- XGBoost
- Matplotlib
- Jupyter Notebook
- Machine Learning
- Statistical Inference
- Mathematical Optimization
- Financial Data Analysis

## Limitations and Future Research

The dataset covers Polish manufacturing companies and a single prediction horizon. The economic cost analysis uses hypothetical misclassification costs.

Future research could extend this framework by:

- Implementing deep neural networks.
- Exploring robust machine learning algorithms.
- Evaluating model performance under noisy data.
- Conducting external validation across countries and industries.
- Incorporating actual financial misclassification costs.

## Author

**Rina Mondal**

M.S. in Quantitative Economics  
University of Connecticut

- [LinkedIn](https://www.linkedin.com/in/rinamondal)
- [Portfolio](https://datascience-1100.github.io/My-Portfolio-Website/index.html)
- [GitHub](https://github.com/datascience-1100)

## References

- Altman, E. I. (1968). Financial ratios, discriminant analysis and the prediction of corporate bankruptcy. The Journal of Finance, 23(4), 589–609.
- Coface (2026). CEE insolvencies: Stability on the surface, fragility beneath and rising risks ahead.
- Tomczak, S. (2016). Polish Companies Bankruptcy Data. UCI Machine Learning Repository.
