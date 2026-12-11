# Red Blood Cell Omega-3 Status, PFAS, and hsCRP

**NHANES August 2021–August 2023**  
**Author:** Muskan Kaushal · Independent Researcher  
**Research status:** Unpublished manuscript

This repository contains the manuscript and analysis workflow for a cross-sectional study examining whether red blood cell (RBC) EPA + DHA status modifies associations between five serum per- and polyfluoroalkyl substances (PFAS) and high-sensitivity C-reactive protein (hsCRP) among US adults aged 20 years and older.

## Start here

1. **[Read the manuscript (PDF)](manuscript/PFAS_Omega3_hsCRP_Manuscript_Updated.pdf)** — includes the study's tables and figures.
2. **[Open the cleaned analysis notebook](analysis/NHANES_PFAS_Omega3_Analysis_Clean.ipynb)**
3. **[Review data sources and provenance](data_sources.md)**
4. **[Review reproducibility notes](documentation/reproducibility.md)**

## Research question

Does RBC omega-3 status modify the association between individual serum PFAS concentrations and circulating hsCRP?

## Study overview

- **Data source:** National Health and Nutrition Examination Survey (NHANES), August 2021–August 2023.
- **Population:** Adults aged 20 years or older.
- **Omega-3 modifier:** RBC EPA + DHA (Omega-3 Index; percentage of measured fatty acids).
- **Outcome:** Natural logarithm of hsCRP (mg/L).
- **PFAS compounds:** PFHxS, PFNA, linear PFOA (n-PFOA), linear PFOS (n-PFOS), and Sm-PFOS.
- **Models:** Separate survey-weighted linear regression models for each PFAS, including PFAS × Omega-3 Index interaction terms.
- **Survey design:** PFAS subsample weight `WTSPF2YR`, strata `SDMVSTRA`, and primary sampling units `SDMVPSU`.

## Main findings

The primary adjusted models did not provide statistically significant evidence that RBC omega-3 status modified associations between any of the five PFAS compounds and hsCRP. In the hsCRP-restricted sensitivity analysis, the n-PFOA interaction was nominally significant but did not remain significant after false-discovery-rate correction. Exploratory inverse-probability-weighted estimates were not statistically significant and should be interpreted cautiously.

These findings are cross-sectional and should not be interpreted as evidence of causality or as proof that omega-3 status has no biological modifying effect. The manuscript also discusses complete-case selection and the limited survey design degrees of freedom.

## Repository structure

| Directory / file | Contents |
|---|---|
| `manuscript/` | Manuscript PDF, which contains the study tables and figures |
| `analysis/` | Cleaned Jupyter notebook and analysis instructions |
| `results/` | Note explaining that all results are presented within the manuscript; no separate tables or figures are maintained |
| `documentation/` | Reproducibility and methods notes |
| `data_sources.md` | NHANES source files and survey design provenance |
| `CITATION.cff` | Citation metadata |

## Data availability and privacy

The underlying NHANES public-use data are available from the [CDC/NCHS NHANES August 2021–August 2023 cycle](https://wwwn.cdc.gov/nchs/nhanes/continuousnhanes/default.aspx?cycle=2021-2023). The notebook downloads the required public-use XPT files directly from CDC/NCHS. This repository does not need to redistribute those source files.

Do not commit private, identifiable, licensed, or otherwise restricted data. In particular, do not upload participant-level merged analysis files or raw NHANES XPT files simply for convenience.

## Reproducibility

The notebook documents data retrieval, merging, exclusions, survey design specification, model definitions, multiplicity correction, and sensitivity analyses. It is formatted for readability, but its current committed outputs have not been independently re-executed in a fresh environment as part of this repository organisation.

See [documentation/reproducibility.md](documentation/reproducibility.md) for the recorded software environment and execution checklist.

## Citation

Kaushal M. *Red Blood Cell Omega 3 Status and PFAS Associations with hsCRP in US Adults.* Unpublished manuscript. See [CITATION.cff](CITATION.cff) for repository citation metadata.

## Declarations

- **Funding:** No external funding.
- **Competing interests:** The author declares no competing interests.

Repository availability does not imply peer review, journal submission, or publication.
