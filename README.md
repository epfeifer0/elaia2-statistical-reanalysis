# ELAIA-2: Statistical Reanalysis

## Project Overview

This project presents a statistical reanalysis of the
ELAIA-2 randomized controlled trial involving 5,060
hospitalized patients with acute kidney injury (AKI).

The main objective is to investigate whether the effect
of automated medication-targeted alerts on progression
to stage 2 AKI differs according to baseline use of
renin–angiotensin–aldosterone system inhibitors (RAASi).

The project originated from the Good Statistical Practice
course at the University of Zurich and was subsequently
extended as an independent statistical portfolio project.

## Statistical Methods

- Automated data validation
- Descriptive statistics
- Wilson score confidence intervals
- Cochran–Mantel–Haenszel tests stratified by hospital
- Logistic regression with hospital fixed effects
- Treatment-by-subgroup interaction analysis
- Likelihood ratio testing
- Forest plot visualization

## Key Findings

The analysis provided little evidence of treatment effect
heterogeneity according to baseline RAASi use on the odds
ratio scale.

The estimated ratio of treatment odds ratios was 1.075
(95% CI: 0.740–1.562), with an interaction p-value of 0.7043.

The subgroup analysis is exploratory, and clinically
relevant treatment effect heterogeneity cannot be ruled out.

## Repository Structure

- `report.Rnw`: Reproducible statistical analysis and report
- `report.pdf`: Final scientific report
- `references.bib`: Bibliographic references
- `data/elaia2.csv`: Original trial dataset
- `data/codebook.csv`: Documentation of analysis variables
- `data/README.md`: Data source and licence information

## Reproducibility

The analysis was conducted using R, knitr and LaTeX.

Required R packages:

- knitr
- dplyr
- ggplot2
- gtsummary
- kableExtra

To reproduce the report, open `report.Rnw` in RStudio
and select Compile PDF. A working LaTeX installation
is required.

## Data Source

Wilson, Francis (2023). Automated, medication-targeted
alerts for Acute Kidney Injury – A randomized trial
[Dataset]. Dryad.

https://doi.org/10.5061/dryad.kh189327p

The original dataset is available under the CC0 1.0
public domain dedication.

## Author

Elias Pfeifer

