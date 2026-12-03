# A Semi-Parametric Mixed Model for Fasting Blood Sugar Trends.    

## Project Overview
This project focuses on analyzing longitudinal Fasting Blood Sugar (FBS) measurements among diabetic patients to understand how blood sugar levels change over time.

Traditional linear mixed-effects models may not fully capture nonlinear changes in FBS. Therefore, this project compares parametric Linear Mixed Models and Semi-Parametric Mixed Models using spline functions to model changing FBS trends.

## Problem Statement
A single FBS measurement provides only a snapshot of a patient's condition. Understanding how FBS changes over time is important for monitoring diabetes progression and evaluating patient trends.

The objective is to identify nonlinear FBS patterns, account for individual differences between patients, and examine the influence of patient characteristics.

## Dataset
The study uses longitudinal diabetes data containing:
- 534 adult diabetic patients
- 4,390 repeated FBS observations
- Follow-up period of up to 36 months

Patient characteristics include age, weight, gender, diabetes type, and family history.

## Methodology

1. **Data Exploration:** Examined FBS measurements, patient characteristics, and trends over time.

2. **Mixed-Effects Modeling:** Used fixed effects to study common patterns and random effects to account for patient-specific differences.

3. **Parametric Model:** Developed a Linear Mixed Model using polynomial time terms, including a quadratic trend.

4. **Semi-Parametric Model:** Used penalized spline functions to capture nonlinear changes in FBS over time.

5. **Model Estimation and Selection:**
   - REML (Restricted Maximum Likelihood)
   - RLRT (Restricted Likelihood Ratio Test)
   - AIC (Akaike Information Criterion)
   - BIC (Bayesian Information Criterion)

6. **Rate of Change Analysis:** Used the first derivative of the spline function to understand how quickly FBS levels increased or decreased over time.

## Key Results
- The Semi-Parametric Mixed Model provided a better fit based on lower AIC and BIC values.
- FBS levels showed a noticeable decline during the first five months.
- The trend became relatively stable during the subsequent follow-up period, with greater fluctuations later.
- Weight was significantly associated with FBS levels in the reported model.
- Random intercepts and slopes captured differences in FBS trajectories between patients.

## Model Comparison

| Model | AIC | BIC |
|---|---:|---:|
| Linear Mixed Model (M4) | 50,601.51 | 50,658.98 |
| Semi-Parametric Mixed Model (M5) | 50,527.09 | 50,590.96 |

The lower AIC and BIC values support the Semi-Parametric Mixed Model.

## Business Impact
This analysis demonstrates how longitudinal statistical modeling can support better understanding of diabetes progression and patient-specific FBS trends.

The approach could help healthcare professionals:
- Understand individual blood sugar trends.
- Identify periods of significant changes.
- Support more informed patient monitoring and follow-up decisions.
- Evaluate patterns over time when assessing clinical interventions.

## Technologies Used
- R Programming
- Statistical Modeling
- Linear Mixed-Effects Models
- Semi-Parametric Mixed Models
- Penalized Splines
- Longitudinal Data Analysis
- Statistical Model Selection

## Repository Contents
- `FBS_Analysis.R` – R code for data analysis and statistical modeling.
- `Project_Report.pdf` – Detailed project report.
- `Project_Presentation.pptx` – Project presentation.

## Project Type
Academic Research | Statistical Modeling | Longitudinal Data Analysis

## Disclaimer
This project is for academic and research purposes. The analysis is intended to support statistical understanding of FBS trends and does not provide medical diagnosis or treatment recommendations.
