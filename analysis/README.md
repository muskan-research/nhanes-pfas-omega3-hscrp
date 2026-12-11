# Analysis

## Primary workflow

The main analysis is provided in [NHANES_PFAS_Omega3_Analysis_Clean.ipynb](NHANES_PFAS_Omega3_Analysis_Clean.ipynb).

The notebook downloads the six required NHANES public-use files from CDC/NCHS, checks participant identifiers, merges the component files, constructs the RBC EPA + DHA Omega-3 Index, defines the analytic samples, and fits the survey-weighted models described in the manuscript.

## Reproducibility notes

- Run the notebook from the first cell to the last in a fresh Google Colab or compatible Jupyter environment.
- The notebook expects internet access to download the NHANES XPT files.
- It writes intermediate and final outputs under `/content/omega3_pfas_outputs` in Google Colab.
- Review the generated download audit, sample-flow checks, model outputs, and diagnostics after execution.
- Do not commit raw NHANES XPT files or participant-level merged data to this public repository.
- The notebook's formatting and section numbering have been cleaned; its statistical code and analytical content were not changed during that formatting pass. A fresh end-to-end execution is still required before claiming independent reproducibility.

See [the reproducibility record](../documentation/reproducibility.md).
