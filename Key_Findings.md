<div align="center">

# Key Findings
### Heart Failure Mortality Analysis

**Patient Outcomes | Clinical Indicators | Predictive Modeling**

</div>

---

## 01. Patient Demographics and Mortality

### Age
Patients 80 years of age or older had the highest rate of death of any age group, with **72% of patients dying**. The mortality rates for patients under the age of 80 ranged from 23% to 38% for the different age groups.

### Sex
There was little difference in mortality rates between male and female patients (**31.96% vs. 32.38%**, respectively).

### Diabetes and Hypertension
Patients with both conditions had an observed mortality rate at **39.53%**, higher than several other condition profiles.

### Ejection Fraction
Patients with an ejection fraction below 30% had an observed mortality rate of **50.75%**, the highest among the ejection fraction categories.

---

## 02. Clinical Indicators

Age, ejection fraction, serum creatinine, and CPK was identified as the variables most significantly associated with patient mortality. 

Multivariable logistic regression was used to evaluate the association between clinical characteristics and patient mortality. The Wald test was used to determine significance through the P-value for each individual predictors. Odds ratios (OR) and 95% confidence intervals (CI) were also examined to understand the direction and magnitude of the association.

| Clinical Variable |
|:---|
| Age |
| Ejection Fraction |
| Serum Creatinine |
| Creatinine Phosphokinase (CPK) | 

### Additional Descriptive Findings

| Clinical Measurement | Deceased Patients | Surviving Patients |
|:---|:---:|:---:|
| Median Serum Creatinine (mg/dL) | **1.30** | 1.00 |
| Median CPK | **259** | 245 |
| Median Serum Sodium (mEq/L) | 136 | 137 |

- The median serum creatinine for patients who died was slightly higher at 1.30 mg/dL compared to 1.00 mg/dL for surviving patients.
- Median CPK was higher in deceased patients (259) compared to patients who survived (245).
- The median serum sodium level of the deceased patients was similar to that of the surviving patients, 136 mEq/L versus 137 mEq/L.

---

## 03. Additional Risk Factors

### Smoking
Mortality was similar between smokers (31.25%) and non-smokers (32.51%).

### Anemia
Patients with anemia had a higher observed mortality percentage (35.66%) compared with patients without anemia (29.41%).

### Follow-up Duration
Patients who died had a shorter median follow-up duration compared to patients who survived.

---

## 04. Predictive Model Performance

A logistic regression was used to classify mortality.

### Classification Threshold Comparison

Decreasing the threshold from 0.50 to 0.30 led to an increase in recall from **36.84% to 63.16%**.

| Recall | Threshold |
|:---:|:---:|
| 36.84% | 0.50 |
| **63.16%** | **0.30** |

Although lowering threshold improved recall, it also increased the number of false-positive classifications.

---

## 05. Overall Conclusion

Age, ejection fraction, serum creatinine, and CPK were found to have statistically significant associations with mortality in the regression analysis.

The descriptive analysis also showed higher observed mortality in patients 80 and above, patients with lower ejection fractions, and patients with both diabetes and hypertension.

The predictive model showed moderate classification performance, with threshold adjustments improving recall while adding more false positives.

The findings demonstrate how statistical analysis and predictive modeling can help to identify patterns in clinical data and further investigate the causes of heart failure mortality.

---

> **Note:** Findings are associations observed in the patient dataset analyzed and do not imply causation or validated clinical risk predictions.

---

<div align="center">

*Heart Failure Mortality Analysis | Key Findings*

</div>
