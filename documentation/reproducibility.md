# Reproducibility record

## Data source and retrieval

The analysis uses NHANES August 2021–August 2023 public-use component files:

- `FAR_L.xpt`: red blood cell fatty acids, including EPA and DHA.
- `PFAS_L.xpt`: PFAS concentrations and PFAS subsample weight.
- `HSCRP_L.xpt`: high-sensitivity C-reactive protein.
- `DEMO_L.xpt`: demographics, income-to-poverty ratio, strata, and PSU.
- `BMX_L.xpt`: body mass index.
- `SMQ_L.xpt`: smoking questionnaire.

The notebook retrieves these files from the CDC/NCHS public data directory and records download metadata and SHA-256 checksums. See [data_sources.md](../data_sources.md).

## Recorded software environment

The accompanying analysis output package recorded:

| Component | Recorded version |
|---|---|
| Python | 3.13.18 |
| pandas | 2.2.3 |
| NumPy | 2.4.6 |
| R | 4.6.2 |
| R package `survey` | 4.5 |

The notebook also imports requests, matplotlib, seaborn, and IPython. Their exact versions were not present in the recorded environment summary and are therefore not pinned here.

## Analysis design

- Survey weight: `WTSPF2YR`.
- Strata: `SDMVSTRA`.
- Primary sampling unit: `SDMVPSU`.
- Outcome: natural logarithm of hsCRP.
- Omega-3 modifier: RBC EPA + DHA.
- PFAS compounds: PFHxS, PFNA, n-PFOA, n-PFOS, and Sm-PFOS.
- Main inferential terms: PFAS × Omega-3 Index interactions in separate survey-weighted linear regression models.
- Sensitivity analyses include additional adjustment for smoking, restriction to hsCRP ≤10 mg/L, and exploratory inverse-probability weighting.
- False-discovery-rate correction is applied to the specified families of tests, as documented in the notebook and manuscript.

## Execution checklist

Before describing the analysis as fully reproducible:

1. Open the notebook in a fresh Colab or Jupyter session.
2. Run every cell in order.
3. Confirm that all six CDC/NCHS files download successfully and the download audit is created.
4. Check merge integrity, analytic sample sizes, survey design degrees of freedom, and missingness outputs.
5. Compare the regenerated primary interaction estimates, confidence intervals, p-values, and FDR-adjusted values with the manuscript.
6. Review sensitivity analyses and model diagnostics.
7. Record the execution date and exact versions of all Python and R packages used.

## Important limitations of the repository snapshot

The notebook's section numbering and presentation were cleaned without changing the executable code cells. This formatting pass did not constitute a fresh execution or independent statistical validation.

The previously exported package contained a PFAS detection-flag table affected by a SAS sentinel-value import issue. That table is intentionally not designated as a result for reporting. The participant-level merged model-source CSV and raw NHANES XPT files are also intentionally excluded from the public repository.

Do not infer that a result has been independently reproduced solely because a previous output file is present.
