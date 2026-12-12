# Diabetes & BMI Statistical Hypothesis Testing (CDC BRFSS)

Rigorous statistical investigation of Body Mass Index (BMI) differences between non-diabetic and prediabetic/diabetic cohorts across **70,692 survey records** from the CDC BRFSS 2015 dataset.

## Methodology & Findings
- **Normality & Variance Diagnostics:** Evaluated distribution skewness and variance heterogeneity across cohorts via Shapiro-Wilk tests and visual KDE/Q-Q diagnostics.
- **Welch's Two-Sample T-Test:** Verified both via `scipy.stats.ttest_ind(..., equal_var=False)` and manual standard-error calculations, confirming a statistically significant BMI elevation in the diabetic/prediabetic cohort ($p < 0.001$).

## Tech Stack
Python, Pandas, NumPy, SciPy, Matplotlib, Seaborn
