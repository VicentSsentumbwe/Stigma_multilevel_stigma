# HIV-Related Stigma Profiles Among Adolescents Living with HIV in Uganda

## Project Description

This repository contains R Markdown code for identifying HIV-related 
stigma profiles and associated demographic, socioeconomic, psychosocial, 
and clinical factors among adolescents living with HIV (ALHIV) in 
southwestern Uganda.

The study uses secondary data from the Suubi+Adherence study, with an 
analytical sample of 669 adolescents recruited from 39 health clinics. 
The analysis employs a multilevel latent class analytical approach to 
identify distinct subgroups of adolescents based on their responses 
to nine HIV-related stigma indicators.

The final three-class solution identifies low, medium, and high 
HIV-related stigma profiles. A two-step latent class regression 
approach is subsequently employed to examine factors associated 
with stigma class membership while accounting for classification 
uncertainty and potential within-clinic dependence.

## Research Objectives

- Identify distinct HIV-related stigma profiles among ALHIV.
- Identify demographic, socioeconomic, psychosocial, and clinical 
  factors associated with stigma class membership.

## Files Included

| File | Description |
|------|-------------|
| `Stigma_MLCA_Analysis_organized_20nov2026.Rmd` | R Markdown file containing the statistical analysis and visualization code. |
| `Analytical_dataset_S+ADH_stigmaitems.dta` | Analytical dataset required to reproduce the analysis, subject to authorized access. |
| `README.md` | Project description, analytical workflow, and instructions for reproducing the analysis. |

## What the Code Does

### 1. Data Preparation and Cleaning

- Imports the analytical dataset in Stata (.dta) format.
- Selects relevant stigma indicators and covariates.
- Examines and handles missing values.
- Recodes HIV-related stigma indicators and categorical variables.
- Standardizes continuous covariates for regression analysis.

### 2. Descriptive Statistical Analysis

- Summarizes participants' demographic, socioeconomic, psychosocial, 
  and clinical characteristics.
- Generates descriptive statistical tables.
- Visualizes response distributions across the nine HIV-related 
  stigma indicators.

### 3. Latent Class Analysis and Model Selection

- Evaluates latent class solutions ranging from one to nine classes.
- Compares models using the following model selection criteria:
  - Akaike Information Criterion (AIC)
  - Bayesian Information Criterion (BIC)
  - Integrated Classification Likelihood–Bayesian Information 
    Criterion (ICL-BIC)
- Examines potential clinic-level heterogeneity using a multilevel 
  latent class analytical approach.
- Evaluates classification quality using entropy, classification 
  error, and average posterior probabilities.
- Identifies and characterizes the retained three-class stigma solution.

### 4. Assessment of Local Independence

- Calculates bivariate residuals for all 36 pairs of stigma indicators.
- Identifies potential residual associations between indicators.
- Generates heatmaps to visualize potential violations of the 
  local independence assumption.

### 5. Two-Step Latent Class Regression

Examines associations between HIV-related stigma class membership 
and the following covariates:

- Age
- Gender
- Orphanhood status
- Household assets
- Community satisfaction
- Family cohesion
- Depressive symptoms
- Duration of living with HIV
- Viral load status

The analysis employs two-step latent class regression to account 
for classification uncertainty and clinic-level nonparametric 
bootstrap resampling to account for potential within-clinic dependence.

The bootstrap procedure includes class-label alignment, convergence 
assessment, and estimation of adjusted odds ratios, 95% confidence 
intervals, and approximate Wald p-values.

The regression analysis examines three pairwise comparisons:

- Medium-stigma versus low-stigma class
- High-stigma versus low-stigma class
- High-stigma versus medium-stigma class

### 6. Results and Visualization

The analytical workflow generates:

- Participant characteristics tables.
- HIV-related stigma response distribution plots.
- Model selection tables and plots.
- Latent class response probability plots.
- Latent class sizes and classification diagnostics.
- Adjusted odds ratios and confidence intervals.
- CSV files containing statistical results.

## Software Requirements

The analysis was developed using R and RStudio.

### Required R Packages

| Package | Purpose |
|---------|---------|
| `haven` | Importing Stata datasets |
| `tidyverse` | Data manipulation and visualization |
| `multilevLCA` | Latent class analysis and regression |
| `table1` | Descriptive statistical tables |
| `nnet` | Multinomial logistic regression |
| `broom` | Organizing statistical model outputs |
| `scales` | Formatting graphical outputs |
| `sandwich` | Robust covariance estimation |
| `lmtest` | Statistical testing |
| `pacman` | Package management |
| `rmarkdown` | Rendering R Markdown documents |


### Data Availability and Confidentiality

The analytical dataset contains sensitive health information from adolescents living with HIV. Access to the original participant-level data is subject to applicable ethical approvals, institutional requirements, and data-sharing agreements. The analysis code is provided to promote methodological transparency and reproducibility.

### Author

Name: Vicent Ssentumbwe

Date: December 2026

