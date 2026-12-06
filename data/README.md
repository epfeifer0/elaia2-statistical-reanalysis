# ELAIA-2 Dataset

## 1. Data Source

The data originate from the ELAIA-2 randomized controlled
trial, which investigated the effectiveness of automated
medication-targeted alerts in hospitalized patients with
acute kidney injury (AKI).

The dataset contains 5,060 patients and 82 variables.
Each observation represents one patient enrolled in the trial.

## 2. Data Processing

The original dataset is stored as `elaia2.csv`.

Data preparation and validation are integrated into
`report.Rnw`. The analysis includes automated checks for:

- Required variables
- Missing values
- Duplicate patient identifiers
- Valid categorical encodings
- Plausible age values

No missing values were identified among the ten variables
used in the analysis.

## 3. Codebook

The file `codebook.csv` documents the ten variables used
in the statistical analysis, including their descriptions,
types, values, and missing-value counts.

## 4. Citation

Wilson, Francis (2023). Automated, medication-targeted
alerts for Acute Kidney Injury – A randomized trial
[Dataset]. Dryad.

https://doi.org/10.5061/dryad.kh189327p

## 5. License

The original dataset is published on Dryad under the
Creative Commons Zero (CC0 1.0) public domain dedication.