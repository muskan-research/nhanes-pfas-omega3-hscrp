# Data sources and provenance

## NHANES cycle

National Health and Nutrition Examination Survey (NHANES), August 2021–August 2023, public-use data.

Official cycle landing page: https://wwwn.cdc.gov/nchs/nhanes/continuousnhanes/default.aspx?cycle=2021-2023

## Required source files

| File | Contents used |
|---|---|
| FAR_L.xpt | Red blood cell fatty acids (EPA and DHA) |
| PFAS_L.xpt | PFAS concentrations and PFAS subsample weight |
| HSCRP_L.xpt | High-sensitivity C-reactive protein |
| DEMO_L.xpt | Age, sex, race/ethnicity, income-to-poverty ratio, strata and PSU |
| BMX_L.xpt | Body mass index |
| SMQ_L.xpt | Smoking questionnaire |

The analysis workflow downloads the source files from the CDC/NCHS public data directory. This repository does not redistribute the participant-level source files.

## Survey design variables

- Weight: `WTSPF2YR`
- Strata: `SDMVSTRA`
- Primary sampling unit: `SDMVPSU`

Retain the file download log and checksums produced by the analysis workflow because CDC/NCHS may revise public-use files over time.