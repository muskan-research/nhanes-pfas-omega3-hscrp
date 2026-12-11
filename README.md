# Red Blood Cell Omega-3 Status, PFAS, and hsCRP

**NHANES August 2021–August 2023**

This repository documents an independent, cross-sectional analysis examining whether red blood cell (RBC) EPA + DHA status modifies associations between five serum per- and polyfluoroalkyl substances (PFAS) and high-sensitivity C-reactive protein (hsCRP) among US adults aged 20 years and older.

## Research question

Does RBC omega-3 status modify the association between individual serum PFAS concentrations and circulating hsCRP?

## Study overview

- **Data source:** National Health and Nutrition Examination Survey (NHANES), August 2021–August 2023.
- **Population:** Adults aged 20 years or older.
- **Omega-3 exposure modifier:** RBC EPA + DHA (Omega-3 Index; percentage of measured fatty acids).
- **Outcome:** Natural logarithm of hsCRP (mg/L).
- **PFAS compounds:** PFHxS, PFNA, linear PFOA (n-PFOA), linear PFOS (n-PFOS), and Sm-PFOS.
- **Models:** Separate survey-weighted linear regression models for each PFAS, with PFAS × Omega-3 Index interaction terms.
- **Survey design:** PFAS subsample weight `WTSPF2YR`, strata `SDMVSTRA`, and primary sampling units `SDMVPSU`.

## Main findings (current manuscript version)

The primary adjusted models did not provide statistically significant evidence that RBC omega-3 status modified associations between any of the five PFAS compounds and hsCRP. In the hsCRP-restricted sensitivity analysis, the n-PFOA interaction was nominally significant but did not remain significant after false-discovery-rate correction. Exploratory inverse-probability-weighted estimates were not statistically significant and should be interpreted cautiously.

These findings are cross-sectional and should not be interpreted as evidence of causality or as proof that omega-3 status has no biological modifying effect.

## Repository contents

- `manuscript/`: manuscript files.
- `analysis/`: analysis code and computational workflow, where available.
- `results/`: selected tables and figures.
- `documentation/`: NHANES data provenance and reproducibility information.

## Data availability

The underlying NHANES public-use data are available from the [CDC/NCHS NHANES August 2021–August 2023 cycle](https://wwwn.cdc.gov/nchs/nhanes/continuousnhanes/default.aspx?cycle=2021-2023). This repository does not redistribute the NHANES source XPT files. The analysis workflow retrieves the six required public-use files directly from CDC/NCHS.

## Reproducibility notes

The analysis uses:

- `FAR_L.xpt` — RBC fatty acids (EPA and DHA)
- `PFAS_L.xpt` — PFAS concentrations and PFAS subsample weight
- `HSCRP_L.xpt` — hsCRP
- `DEMO_L.xpt` — demographics, income-to-poverty ratio, strata, and PSU
- `BMX_L.xpt` — BMI
- `SMQ_L.xpt` — smoking questionnaire

No missing biomarker or covariate values are imputed. Results may change if CDC/NCHS revises source files; preserve the download audit and software environment for each analysis run.

## Author and declarations

**Author:** Muskan Kaushal  
**Affiliation:** Independent Researcher

**Funding:** This research received no external funding.  
**Competing interests:** The author declares no competing interests.

## Research status

This repository is a research record for transparency and reproducibility. The analysis and manuscript should be considered a work in progress until methods, results, references, and reporting details have been independently checked and the manuscript is finalized for submission.