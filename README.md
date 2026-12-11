# Red Blood Cell Omega-3 Status, PFAS, and hsCRP

**NHANES August 2021–August 2023**  
**Author:** Muskan Kaushal · Independent Researcher

This public repository documents a cross-sectional analysis examining whether red blood cell (RBC) EPA + DHA status modifies associations between five serum per- and polyfluoroalkyl substances (PFAS) and high-sensitivity C-reactive protein (hsCRP) among US adults aged 20 years and older.

## Read the manuscript

- [Manuscript (Markdown text version)](manuscript/Manuscript_text_version.md)
- The formatted PDF manuscript and executable analysis notebook are intended companion files; see the repository's **manuscript/** and **analysis/** folders as these are added.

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

## Main findings

The primary adjusted models did not provide statistically significant evidence that RBC omega-3 status modified associations between any of the five PFAS compounds and hsCRP. In the hsCRP-restricted sensitivity analysis, the n-PFOA interaction was nominally significant but did not remain significant after false-discovery-rate correction. Exploratory inverse-probability-weighted estimates were not statistically significant and should be interpreted cautiously.

These findings are cross-sectional and should not be interpreted as evidence of causality or as proof that omega-3 status has no biological modifying effect.

## Repository structure

- `manuscript/`: manuscript text and publication files.
- `analysis/`: analysis code and computational workflow.
- `results/`: selected tables and figures.
- `documentation/`: methods, reproducibility notes, and software environment.
- `data_sources.md`: provenance for public NHANES source files.

## Data availability and privacy

The underlying NHANES public-use data are available from the [CDC/NCHS NHANES August 2021–August 2023 cycle](https://wwwn.cdc.gov/nchs/nhanes/continuousnhanes/default.aspx?cycle=2021-2023). This repository does not redistribute the source XPT files. The analysis workflow retrieves the required public-use files directly from CDC/NCHS.

Do not commit private, identifiable, licensed, or otherwise restricted data. Derived participant-level files should be reviewed for disclosure and data-use considerations before publication.

## Reproducibility

The analysis uses the NHANES files FAR_L, PFAS_L, HSCRP_L, DEMO_L, BMX_L, and SMQ_L. NHANES may revise public-use files; retain download dates, file checksums, and software versions for each analysis run. No missing biomarker or covariate values were imputed by the analysts, as described in the manuscript.

## Citation

Kaushal M. *Red Blood Cell Omega 3 Status and PFAS Associations with hsCRP in US Adults: NHANES August 2021 to August 2023.* Unpublished manuscript. See [CITATION.cff](CITATION.cff) for repository citation metadata.

## Declarations

- **Funding:** No external funding.
- **Competing interests:** The author declares no competing interests.

## Research status

This repository is a research record for transparency and reproducibility. The manuscript should be described as an unpublished manuscript or preprint unless and until it is formally posted or published. Repository availability does not imply peer review or journal acceptance.
