
<div align="center">

# Heart Failure Mortality Analysis

### Healthcare Analytics | Python | Power BI | Predictive Modeling

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

**An analysis of clinical risk indicators and heart failure mortality using statistical analysis and predictive modeling.**

</div>

---

## 1. Project Overview

This project identifies clinical factors associated with heart failure mortality, evaluates the statistical significance of 12 clinical predictors, and assesses the performance of a logistic regression model in predicting mortality outcomes.

Using a dataset of **299 patients**, the project investigates relationships between patient characteristics, clinical measurements, and mortality outcomes through Python and Power BI.

The objective is to demonstrate how clinical data can be transformed into meaningful insights to support patient risk assessment, clinical decision-making, and healthcare resource planning.

### Business Questions

1. Which patient characteristics are associated with mortality?
2. Which clinical indicators demonstrate statistically significant associations with mortality?
3. How accurately can patient mortality outcomes be classified?
4. How does the classification threshold influence patient risk identification?

### Project Impact

- **Healthcare Decision Support:** Demonstrated how clinical data can be transformed into meaningful insights used for health assessments.
- **Statistical Insights:** Tested clinical hypothesis to determine how strongly the variables are associated with mortality.
- **Predictive Analytics:** Evaluated logistic regression performance and the impact of classification thresholds.
- **Business Intelligence:** Consolidated clinical findings and patient outcomes into an interactive Power BI dashboard.

---

## 2. Power BI Skills Demonstrated

- **Data Preparation:** Importing, organizing, and structuring clinical datasets.
- **Dashboard Development:** Creating interactive dashboards with KPI cards and multiple visualizations.
- **Data Visualization:** Using bar charts, comparative visuals, and statistical results to communicate clinical findings.
- **DAX:** Creating calculated columns, measures, and mortality-related KPI cards.
- **Analytical Reporting:** Translating statistical findings and predictive model results.
- **Dashboard Design:** Applying consistent formatting, color schemes, and visual hierarchies to improve readability.

---

## 3. Tools & Technologies

| Category | Tools |
|---|---|
| Development Environment | Jupyter Notebook |
| Business Intelligence | Microsoft Power BI |
| Data Management | Microsoft Excel |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Statistical Modeling | Logistic Regression, Hypothesis Testing |

---

## 4. Key Performance Indicators

<div align="center">

| Total Patients | Death Events | Surviving Patients |
|:---:|:---:|:---:|
| **299** | **96** | **203** |

| Mortality Rate | Survival Rate |
|:---:|:---:|
| **32.1%** | **67.9%** |

</div>

---

## 5. Dataset Overview

The dataset contains **299 patient records, 14 variables** related to heart failure, clinical measurements, and patient outcomes. 11 predictors were used to predict patient mortality. 'Time' was excluded to avoid data leakage, record_number is a patient identifier, and DEATH_EVENT is the target variable. 

**Research Source:** Chicco, D., & Jurman, G. (2020).

### Clinical Variables

- Age
- Anemia
- Creatinine Phosphokinase (CPK)
- Diabetes
- Ejection Fraction
- High Blood Pressure
- Platelet Count
- Serum Creatinine
- Sex
- Smoking
- Follow-up Time
- Mortality Outcome

---

## 6. Statistical Analysis

A logistic regression model was used to evaluate the relationship between clinical predictors and mortality.

Statistical significance was determined using Wald test p-values with a significance threshold of α = 0.05.

![Forest Plot](images/forest_plot.png)

### Key Clinical Indicators

Four variables demonstrated statistically significant associations with mortality:

| Clinical Indicator | Significance |
|---|---|
| Age | p < 0.05 |
| Ejection Fraction | p < 0.05 |
| Serum Creatinine | p < 0.05 |
| Creatinine Phosphokinase (CPK) | p < 0.05 |

Odds ratios and 95% confidence intervals were used to evaluate the direction and magnitude of the estimated associations.

---

## 7. Predictive Model Evaluation

The logistic regression model was evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix

<div align="center">

<img src="images/confusion_matrix_1.png" width="45%">
<img src="images/confusion_matrix_2.png" width="45%">

</div>

---

## 8. Power BI Dashboard

The interactive dashboard consists of four analytical sections examining patient demographics, clinical indicators, additional risk factors, and predictive model performance.

### 8.1 Patient Demographics & Mortality Overview

Examines mortality patterns across age groups, sex, diabetes, hypertension, and ejection fraction.

<div align="center">

<img src="images/01-mortality-overview.png"
     width="85%"
     alt="Mortality Overview">

</div>

### 8.2 Clinical Indicators

Compares clinical measurements between surviving and deceased patients, including serum creatinine, platelet count, serum sodium, and CPK.

![Clinical Indicators](images/02-clinical-indicators.png)

### 8.3 Additional Risk Factors

Explores the relationship between mortality, smoking status, anemia, and patient follow-up duration.

![Additional Risk Factors](images/03-additional-risk-factors.png)

### 8.4 Predictive Model Analysis

Presents logistic regression performance, statistically significant predictors, and confusion matrix comparisons across classification thresholds.

![Predictive Analysis](images/04-predictive-analysis.png)

---

### Classification Threshold Comparison

The classification threshold was lowered from 0.50 to 0.30 to evaluate its effect on mortality identification. The original recall was high in false negatives meaning many patients who experienced mortality were predicted as survivors. The goal was to reduce false negatives. 

| Metric | Threshold 0.50 | Threshold 0.30 |
|---|:---:|:---:|
| Recall | 36.8% | 63.2% |

Lowering the threshold increased recall, improving the model's ability to identify patients who experienced mortality. However, this also increased false-positive classifications.

---

## 9. References

Chicco, D., & Jurman, G. (2020). Machine learning can predict survival of patients with heart failure from serum creatinine and ejection fraction alone. *BMC Medical Informatics and Decision Making, 20*, 16.

[https://doi.org/10.1186/s12911-020-1023-5](https://doi.org/10.1186/s12911-020-1023-5)

---

<div align="center">

*Healthcare Analytics | Data-Driven Insights | Predictive Modeling*

</div>
