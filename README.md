# Chronic Disease Burden and Cognitive Performance in Older Adults

## BMEN 600  
## Group 16
## Abbey Currie, Danyang Chen, Karen Thomas, Kurt Yang

**Research question:** Among adults aged 65 or older, how much does adding a count of chronic conditions improve prediction of cognitive performance at the same interview beyond demographics, smoking status, and body mass index (BMI)?

The project used Health and Retirement Study (HRS) interviews from 2016, 2018, 2020, and 2022. The final sample contained **13,053 participants**, each represented by their latest eligible interview. The midterm analysis predicted the **cognition score itself**. The final project extended that analysis to predict **which score group a participant belonged to**.

## What the models compare

| Predictor set | Variables |
|---|---|
| **Model 1 — baseline** | Age, sex, race/ethnicity, education, marital status, smoking status, and BMI |
| **Model 2 — baseline plus disease burden** | All Model 1 variables plus an unweighted count of hypertension, diabetes, cancer, chronic lung disease, heart disease, stroke, and arthritis (0–7) |

For **regression**, linear regression, random forest, XGBoost, and CatBoost predicted the continuous cognition score from 0 to 27. The main comparison was test-set root mean squared error (RMSE): a lower RMSE for Model 2 meant that adding the disease count reduced prediction error.

For **classification**, logistic regression replaced linear regression, and the three tree methods were fitted as classifiers. The outcome was defined using the published [Langa–Weir cutoffs for self-respondents](https://hrsdata.isr.umich.edu/data-products/langa-weir-classification-cognitive-function-1995-2022):

| Cognition score | HRS survey category | Participants |
|---|---|---:|
| 0–6 | Probable dementia | 1,160 |
| 7–11 | Cognitive impairment without dementia | 3,023 |
| 12–27 | Normal cognition | 8,870 |

These categories describe performance at the selected interview; they are not clinical diagnoses. Because most participants scored in the highest group, the team compared training with and without extra weight for the smaller groups. Five-fold cross-validation on the training data was used to compare weighting options for logistic regression and tune the tree classifiers.

The primary classification measure was **test macro-F1**, which averages the three groups’ F1 scores equally. Within each method, Model 1 and Model 2 were tested on the same participants. A higher macro-F1 for Model 2 indicated that adding disease burden improved classification by this measure. **Recall by group** showed which score ranges the models identified correctly or frequently missed.

## Dataset access

[Register with the University of Michigan’s HRS portal](https://hrsdata.isr.umich.edu/user/register) and download the **Stata** versions of both releases. The team accessed these datasets on October 3, 2026.

| Dataset | File after extraction |
|---|---|
| [RAND HRS Longitudinal File 2022, Version 1](https://hrsdata.isr.umich.edu/data-products/rand-hrs-archived-data-products) — select **1992–2022 (V1)** in the archive | `randhrs1992_2022v1.dta` |
| [HRS Cross-Wave Imputation of Cognitive Functioning Measures 1992–2022, Final Version 2.0](https://hrsdata.isr.umich.edu/data-products/cross-wave-imputation-cognitive-functioning-measures-1992-2022) | `cogimp9222a_r.dta` |

Obtain participant data directly from HRS. Keep source files, derived participant CSVs, and notebook outputs showing individual records in a private location outside GitHub and AI services. See the [HRS Conditions of Use](https://hrsdata.isr.umich.edu/data-products/conditions-of-use) and [AI and LLM policy](https://hrsdata.isr.umich.edu/data-products/ai-llm-use-policy).

## File map

| File or folder | What to open it for |
|---|---|
| [Extract Data Notebook](Data%20Preparation/Extract%20Data%20Notebook.ipynb) | Links the RAND health and demographic variables to cognition measures across the four interview waves. |
| [Data Cleaning Notebook](Data%20Preparation/Data%20Cleaning%20Notebook.ipynb) | Checks eligibility and measurement quality, keeps one interview per participant, and generates demographic summaries. |
| **Regression notebooks:** [Linear regression](Machine%20Learning/Regression%20Code/linear%20regression.ipynb), [Random forest](Machine%20Learning/Regression%20Code/Random_forest_regression_final.ipynb), [XGBoost](Machine%20Learning/Regression%20Code/XGBoost.ipynb), [CatBoost](Machine%20Learning/Regression%20Code/CatBoost.ipynb) | Generate the continuous-score performance measures for **Table 4.2**. |
| **Classification notebooks:** [Logistic regression](Machine%20Learning/Classification%20Code/logistics%20regression%20classification.ipynb), [Random forest](Machine%20Learning/Classification%20Code/Random_forest_classification_final.ipynb), [XGBoost](Machine%20Learning/Classification%20Code/xg%20classification.ipynb), [CatBoost](Machine%20Learning/Classification%20Code/catboost%20classification.ipynb) | Generate the score-group performance measures for **Table 4.3**, including macro-F1, accuracy, macro ROC-AUC, and recall by group. |
| [Exploratory Analysis](Exploratory%20Analysis/) | Aggregate demographic tables and the demographic distributions figure. |
| [Midterm Results](Midterm%20Results/) | Preliminary regression comparisons, diagnostic plots, and the data summary. |
| [Project Milestones](Project%20Milestones.docx) | Project timeline and team responsibilities. |
| `Data/` | Project exports. These are not needed when reproducing the analysis from the HRS source files. |

## Software and setup

The notebooks use Python, JupyterLab, pandas, NumPy, Matplotlib, scikit-learn, XGBoost, and CatBoost. From a private working directory containing local copies of the notebooks, run the following on macOS or Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab pandas numpy matplotlib "scikit-learn>=1.2" xgboost catboost jinja2
jupyter lab
```

## Run the analysis and reproduce a final figure

1. **Extract the records.** Open **Extract Data Notebook**. Set `folder` to your private data directory. Set `rand_file` and `cog_file` to the two extracted Stata files. Select **Restart Kernel and Run All Cells**. The notebook writes `hrs_full_data.csv`.

2. **Create the analysis sample.** Open **Data Cleaning Notebook**. Set `folder` to the same directory and `rand_file` to the same RAND file. Restart the kernel and run all cells. The notebook excludes proxy interviews and incomplete or invalid records, checks BMI plausibility, and retains the latest eligible interview per person. Confirm that `cleaned_latest_data.csv` contains **13,053 rows**.

3. **Run a model.** Open a regression or classification notebook from the file map. For the non-forest notebooks, set `folder` to the directory containing `cleaned_latest_data.csv` and redirect any `output_dir` to your private workspace. For random forest, use the local loader below. Keep the cleaned CSV in its original row order. Each notebook uses **9,137 training and 3,916 test participants** (70/30 split, seed 3). The logistic and random forest classifiers stratify the split by score group; the XGBoost and CatBoost classifiers do not.

4. **Reproduce Figure 4.2.** Run the **Random forest classification** notebook from the beginning. In **Section 11**, the first pair of plots shows the tuned baseline model. The **second pair**, labeled **Model 2 — After tuning**, shows the ROC and precision–recall curves for the model that includes disease burden. This second pair is Figure 4.2 in the final report.

<details>
<summary>Local data loader for the random forest notebooks</summary>

In your local copy of either random forest notebook, replace the first **code** cell with the following. Change `csv_path` to the file generated in Step 2. This lets the notebook run in local Jupyter without mounting Google Drive.

```python
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from IPython.display import display

csv_path = Path.home() / "HRS-private" / "cleaned_latest_data.csv"
data = pd.read_csv(csv_path, dtype={"Participant ID": "string"}, low_memory=False)
data.columns = data.columns.str.strip()
df = data  # The regression notebook uses df; the classification notebook uses data.
```

</details>


