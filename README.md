# SUPPORT2 Clinical Outcomes — Exploratory Data Analysis

Exploratory analysis of the [UCI SUPPORT2 dataset](https://archive.ics.uci.edu/dataset/880/support2) — 9,105 seriously ill hospitalized patients across 48 clinical and demographic variables — identifying predictors of in-hospital mortality.

## Context

Completed as coursework for Kingston University's MSc Data Science programme (CI7330 Data Analytics & Visualisation, Coursework 2).

Group project: Meraz Jalaluddin Sheikh, Ahmed Elmi, George Harakopoulos, Yahye Osman.

**My contribution:** Worked across all phases with the group — data preparation, imputation, outlier detection, visualization, and report writing. Collaborated on findings and recommendations.

## Key findings

- Low PaO₂/FiO₂ ratio associated with higher in-hospital mortality
- Mean blood pressure shows bimodal mortality risk (very high OR very low)
- Sodium levels outside the normal range correlate with in-hospital death
- Older patients had lower average hospital costs — likely reflecting DNR prevalence and less aggressive treatment
- ARF/MOSF with sepsis was the leading cause of in-hospital death

## Methods

- **Imputation:** variable-by-variable strategy — domain-recommended values for clinical measures (bilirubin, creatinine, etc.), median for skewed distributions, mean for normal distributions, "unknown" category for missing race data
- **Outlier detection:** 3σ for approximately normal variables, IQR × 1.5 for non-normal
- **Analysis:** descriptive statistics, distribution plots, correlation analysis, pre/post-COVID comparison, data binning for binary outcome variables

## Files

- `notebook.ipynb` — main analysis notebook
- `presentation.pdf` — summary deck with findings and recommendations

## Tech

Python · pandas · NumPy · matplotlib · seaborn · scipy

## Acknowledgements

Dataset courtesy of the UCI Machine Learning Repository and the SUPPORT investigators.