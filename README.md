# Credit Card Consumption — Behavioral & Financial Prediction Analysis

## Project Overview
This project predicts customer credit card consumption (cc_cons) using behavioral, demographic, and transactional data. It includes rigorous data preparation, anomaly treatment, feature selection, and application of multiple regression models to accurately estimate customer-level credit card usage patterns.

---

## Dataset Summary
- Combined records: 20,000  
- Final usable records: 14,993 for training + 4,996 imputed  
- Target variable: cc_cons (credit card consumption)  
- Includes demographic, transaction volume, and financial indicators

### Core Features
| Column | Description |
|--------|-------------|
| age | Customer age |
| Income | Income group (Low/Medium/High) |
| Emp_Tenure_Years | Work tenure in years |
| cc_cons_apr | Credit card usage in April |
| cc_cons_may | Credit card usage in May |
| cc_cons_jun | Credit card usage in June |
| dc_cons_apr | Debit usage in April |
| investment_1 | First investment type amount |
| debit_amount_apr | Total April debit amount |
| credit_count_apr | Number of credit transactions in April |
| emi_active | Current EMI amount |
| cc_cons | Final target (missing values to predict) |

---

## Data Preparation & Processing
- Merged three datasets: consumer + behavior + demographic  
- Standardized column types  
- Converted transaction fields to numeric  
- Removed invalid categorical values  
- No duplicate rows in final dataset  
- Dropped irrelevant variables:  
  - ID  
  - Tenure_with_Bank  
  - region_code  
  - personal_loan_active  
  - vehicle_loan_active  
  - personal_loan_closed  
  - vehicle_loan_closed  

---

## Missing Value Treatment
- Missing values were dropped for all features except cc_cons  
- Missing target values were later predicted & imputed using the final regression model

---

## Exploratory Data Analysis (EDA)
Performed distribution and relationship analysis:
- Trend comparison across months (Apr/May/Jun)  
- Extreme value detection  
- Boxplot-based outlier visualization  
- Feature-wise histograms  
- Correlation heatmap for numerical variables  
- Dependency evaluation between financial attributes and cc_cons  

---

## Outlier Processing
- Applied IQR method  
- Capped values beyond acceptable thresholds  
- Ensured statistical stability for modelling  
- Post-treatment visual verification using box-plots  

---

## Encoding & Scaling
- One-hot encoding for categorical features  
- StandardScaler applied to normalized values  

---

## Feature Selection
Methods used:  
- SelectKBest  
- RFE (Recursive Feature Elimination)  
- VIF (Variance Inflation Factor)

### Final Selected Predictive Features
- cc_cons_apr  
- cc_cons_may  
- cc_cons_jun  
- dc_cons_apr  
- dc_cons_may  
- investment_1  
- investment_3  
- credit_count_apr  
- debit_amount_apr  
- dc_count_apr  
- Income_MEDIUM  
- Emp_Tenure_Years  

---

## Modelling & Evaluation
Regression models trained:
- Linear Regression  
- Ridge Regression  
- Lasso Regression  
- Elastic Net  
- Hyperparameter tuned variants

### Model Performance Metrics

| Model | Train RMSE | Test RMSE | Train R² | Test R² |
|--------|------------|-----------|----------|---------|
| Linear Regression | 2982.72 | 3104.60 | 0.68027 | 0.66340 |
| Ridge | 2982.72 | 3104.59 | 0.68027 | 0.66340 |
| Lasso | 2982.72 | 3104.58 | 0.68027 | 0.66340 |
| ElasticNet | 3321.13 | 3420.85 | 0.60360 | 0.59133 |
| Ridge (Tuned) | 2982.72 | 3104.55 | 0.68027 | 0.66341 |
| Lasso (Tuned) | 2982.97 | 3104.60 | 0.68021 | 0.66340 |
| ElasticNet (Tuned) | 2982.73 | 3104.54 | 0.68027 | 0.66341 |

---

## Final Model & Results
- ElasticNet (Tuned) used for final consumption imputation  
- Missing cc_cons values successfully estimated  
- Final dataset contains **no missing values for target variable**  
- Dataset ready for segmentation, forecasting, credit scoring, and customer analytics  

---

## Author
**Sumit Pant**  
Email: sumitpant2004@gmail.com  
GitHub: https://github.com/sumitpant13  
LinkedIn: https://linkedin.com/in/sumitpant13  
