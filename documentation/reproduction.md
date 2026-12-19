# Reproduction instructions (provisional)

The [publication notebook](../notebooks/Loan_Default_Prediction_V2_Professional_Portfolio.ipynb) contains the original code and saved aggregate results. The raw dataset is excluded. Obtain an authorized copy of hmeq.csv to run the code. The notebook metadata records Python 3.12.10; saved output reports SHAP 0.54.1. Other exact historical package versions are not verified. The dependency list is not a tested lockfile.

## Running privately on Windows

From the repository root in PowerShell, create a separate private working folder containing a copy of the notebook and your authorized dataset:

```powershell
New-Item -ItemType Directory -Path private -Force
Copy-Item notebooks/Loan_Default_Prediction_V2_Professional_Portfolio.ipynb private/
Copy-Item requirements.txt private/
Set-Location private
```

Put the authorized hmeq.csv into that folder. The original notebook reads the file from the kernel working directory.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m notebook
```

Open the private copy, select the environment kernel, restart and run all cells. Compare fresh aggregate results against the [academic baseline](academic-baseline.md). The code writes loan_default_model.joblib locally. Record package versions using the selected environment's Python executable.

Do not overwrite the historical publication notebook with fresh outputs. Running all cells regenerates a borrower-level preview and the individual SHAP example, which were intentionally omitted from the publication copy. Never upload the dataset, model artifact or private execution copy.

A clean-environment run was not performed as part of this publication audit. Installation and numerical reproduction may require compatibility adjustments. Any new results should be recorded separately.
