# Hospital Readmission Prediction

Predicting whether a diabetes patient will be readmitted to hospital within 30 days of discharge.

**Status:** Phase 1 (data cleaning, preprocessing and numerical analysis) is complete. It uses no machine learning. Modelling has not started yet.

## Problem statement

An early readmission is costly for the hospital and often a sign that the patient needed more support after discharge. If high-risk patients can be identified before they leave, hospitals can focus follow-up care on them.

This is a binary classification problem: was the patient readmitted in fewer than 30 days, or not? Only about 11% of stays were, so the target is strongly unbalanced.

## Dataset

**Diabetes 130-US Hospitals for Years 1999-2008**: 101,766 hospital stays and 50 columns covering demographics, diagnoses, lab tests, medications and previous visits.

- [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008) (includes both files used here)
- [Kaggle](https://www.kaggle.com/datasets/brandao/diabetes)

**Permitted use:** the dataset is published under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/legalcode) license, which allows sharing and adaptation for any purpose as long as credit is given. Patients are identified only by code numbers.

The CSV files are not stored in this repository because of their size. See [How to run](#how-to-run) for access instructions.

## Phase 1: cleaning workflow

The full analysis, with the reason for each decision, is in [`notebooks/01_initial_exploration.ipynb`](notebooks/01_initial_exploration.ipynb). It uses only Pandas and NumPy.

| Finding | Action |
|---|---|
| `None` in the lab columns means "not tested", but Pandas reads it as missing | Changed the loading settings and relabelled it `Not tested` |
| `weight` is 97% missing; `payer_code` is 40% missing and not clinical | Dropped both columns |
| `medical_specialty`, `race` and the diagnosis columns have missing values | Kept and labelled `Unknown` |
| 1,652 stays ended in death and 771 in hospice care | Removed, using the official code mapping |
| 3 rows have an invalid gender | Removed |
| `examide` and `citoglipton` contain a single value | Dropped both columns |
| 23.5% of patients have more than one stay | Kept; data must later be split by patient to avoid leakage |

### Cleaning result

| | Before | After |
|---|---:|---:|
| Rows | 101,766 | 99,340 |
| Columns | 50 | 46 |
| Missing cells | 192,849 | 0 |
| Expired or hospice stays | 2,423 | 0 |
| Readmitted within 30 days | 11.16% | 11.39% |

Of the missing cells, 52,641 were labelled `Unknown` rather than filled with estimated values. The others were in removed rows or columns.

### Preprocessing

Five columns are added after cleaning. The original columns are kept.

| New column | Description |
|---|---|
| `readmitted_30d` | Binary target: `1` if `readmitted` is `<30`, otherwise `0` |
| `age_mid` | Midpoint of the age range as a number, for example `[70-80)` becomes `75` |
| `diag_1_group`, `diag_2_group`, `diag_3_group` | ICD-9 diagnosis codes grouped into the categories of Strack et al. (2014), such as `Circulatory` or `Diabetes`, plus `Unknown` |

The exported file has **99,340 rows x 51 columns**.

## Phase 1: numerical analysis

The analysis is in [`notebooks/02_analysis.ipynb`](notebooks/02_analysis.ipynb), and its results are saved in [`outputs/`](outputs/). "Early readmission rate" is the percentage of stays followed by a readmission in fewer than 30 days. The overall rate is 11.39%.

**NumPy:** descriptive statistics for eight columns, total previous visits per stay, z-scores with broadcasting, and correlation with early readmission.

**Pandas filtering and `groupby`:**

| Question | Answer |
|---|---|
| Do patients with more previous inpatient visits return more often? | Yes. The rate rises from 8.59% with none to 37.13% with five or more. |
| Does early readmission rise with age? | Only partly. It rises slowly from age 50 to 90, but patients aged 20 to 30 have the highest rate (14.31%). |
| Among non-elective diabetes stays, does the rate differ when HbA1c was tested? | Yes: 9.36% tested, 14.51% not tested. Part of the gap exists because untested patients had more previous visits. |

These results are descriptive and do not prove a cause.

## Reproducibility

| Tool | How it helps |
|---|---|
| Git | Records what changed, when and why, so any earlier version can be recovered |
| `venv` and `requirements.txt` | Install the same package versions, separate from other projects |
| Pandas DataFrames | Keep named columns and types together, so each cleaning step is readable code instead of a manual edit |
| NumPy vectorized operations | Apply one rule to every row in the same way, with less code and much faster than a loop |

## Project structure

```text
hospital-readmission-prediction/
├── data/
│   ├── raw/                  # Original files (CSVs not tracked)
│   └── processed/            # Cleaned output (not tracked)
├── notebooks/
│   ├── 01_initial_exploration.ipynb   # Raw data -> clean data
│   └── 02_analysis.ipynb              # Clean data -> results
├── outputs/                  # Analysis results (CSV and text)
├── docs/                     # Report, presentation and Git evidence
├── requirements.txt
└── README.md
```

## How to run

Tested with Python 3.14 on Windows.

1. Clone the repository and open its folder in a terminal.
2. Create the folder `data/raw/` if it does not exist. Download the dataset from UCI and place `diabetic_data.csv` and `IDS_mapping.csv` in it.
3. Create the environment and install the packages:

   ```powershell
   py -3.14 -m venv .venv
   .\.venv\Scripts\Activate.ps1
   python -m pip install -r requirements.txt
   ```

   On macOS or Linux, use `python3.14 -m venv .venv` and `source .venv/bin/activate`.
4. Open `notebooks/01_initial_exploration.ipynb` in VS Code, select the `.venv` kernel, and choose **Run All**. The clean file is saved to `data/processed/diabetic_data_cleaned.csv`.
5. Open `notebooks/02_analysis.ipynb` and do the same. The results are saved to `outputs/`.

The notebooks must be run in this order, because the second one reads the file created by the first.

## Next steps

- Split the data by patient
- Train and compare models with metrics suited to unbalanced data

## AI assistance

Claude (Anthropic) was used as an AI assistant in this project, including for code, documentation, the report and the presentation.

## References

Clore, J., Cios, K., DeShazo, J., & Strack, B. (2014). *Diabetes 130-US Hospitals for Years 1999-2008* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5230J

Strack, B., DeShazo, J. P., Gennings, C., Olmo, J. L., Ventura, S., Cios, K. J., & Clore, J. N. (2014). Impact of HbA1c Measurement on Hospital Readmission Rates: Analysis of 70,000 Clinical Database Patient Records. *BioMed Research International*, 2014, Article ID 781670.
