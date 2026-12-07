# Phishing Website Detection with Built-In Feature Selection

DS 4021 – Machine Learning, Final Project

**Group members:** Griff Berry, Will Boonin, Huda Mohmand

## Research question

Using all 87 features, with a feature selection step built into each model’s pipeline, which classifier (penalized logistic regression, support vector machine, random forest, gradient boosting or neural network) most accurately detects phishing websites, and what features do they select?

## Repository contents

### 1. Software and platform

- **Python:** 3.13 (Google Colab) and 3.14 (local)
- **Environment:** Jupyter notebooks, run in Google Colab and locally
- **Packages:** pandas, numpy, scikit-learn, matplotlib, PyTorch (neural network only)
- **Operating system:** Linux (Google Colab)

### 2. Folder map

```
phishing-detection-ds4021/
├── README.md
├── make_split.py                          # recreates the 80/20 split
├── final_report.pdf                       # 1–2 page final report
├── Data/
│   ├── phishing_train.csv                 # 80% training set
│   └── phishing_reporting.csv             # 20% reporting set (final evaluation only)
├── NOTEBOOKS/
│   ├── descriptive_analysis.ipynb         # exploratory visualizations + summary statistics
│   ├── Student1_LogReg_SVM_Berry.ipynb 
│   ├── Student_2_IndividualComponent.ipynb                    
│   ├── Student3_NeuralNet_Boonin.ipynb
│   └── Final_Evaluation_Notebook.ipynb    # best model on the reporting set
└── OUTPUT/                                # figures (.png) and tables (.csv) saved by the notebooks
    ├── descriptive_*                      # 6 figures + 4 tables from descriptive_analysis.ipynb
    ├── student1_*                         # Student 1 results (logistic regression, SVM)
    ├── student2_*                         # Student 2 results (random forest, gradient boosting)
    ├── student3_*                         # Student 3 results (neural network)
    └── final_*                            # final model comparison and reporting-set evaluation
```
  
### 3. Group member responsibilities

| Group member | Modeling assignment | Notebook |
|---|---|---|
| Griff | Student 1: Penalized logistic regression + Support vector machine | `NOTEBOOKS/Student1_LogReg_SVM_Berry.ipynb` |
| Huda | Student 2: Random forest + Gradient boosting | `NOTEBOOKS/Student_2_IndividualComponent.ipynb` |
| Will | Student 3: Neural network (PyTorch) | `NOTEBOOKS/Student3_NeuralNet_Boonin.ipynb` |

## Shared modeling setup

So that all models are compared fairly, every notebook uses:
- **Data:** `Data/phishing_train.csv` only; `url` dropped; outcome `status` (phishing = 1, legitimate = 0)
- **Cross-validation:** 5-fold `StratifiedKFold(shuffle=True, random_state=42)`
- **Main metric:** accuracy (best model chosen by mean CV accuracy); ROC AUC, F1 and confusion matrices also reported
- **Feature selection:** inside each model's pipeline, so it is refit within every CV fold (no data leakage)

## Data

Hannousse & Yahiouche, *Web page phishing detection*, Mendeley Data, v3 (2021),
doi: [10.17632/c2gw7fy2j4.3](https://doi.org/10.17632/c2gw7fy2j4.3), file `dataset_B_05_2020.csv`
(collected May 2020).

- 11,430 websites, balanced between 5,715 phishing, and 5,715 legitimate
- There are 87 features in three groups:
  - **URL (56):** `length_url` … `statistical_report`
  - **Page content (24):** `nb_hyperlinks` … `domain_with_copyright`
  - **External services (7):** `whois_registered_domain`, `domain_registration_length`, `domain_age`,
    `web_traffic`, `dns_record`, `google_index`, `page_rank`
- `url` is an identifier, not a feature; drop it before modeling. The outcome is `status`.

### Files in `Data/`

| File | Rows | Use |
|---|---|---|
| `phishing_train.csv` | 9,144 (80%) | All exploration, tuning, cross-validation |
| `phishing_reporting.csv` | 2,286 (20%) | Used only once, in the final evaluation notebook to evaluate our selected model. |

The split is stratified on `status` with `random_state=42`. To reproduce it:

```bash
python make_split.py
```

The script downloads the original file into `Data/raw/` (not committed, so the full dataset is never
loaded by accident), checks its SHA-256 against the published version, and rewrites the two CSVs
identically.

### Data Notes

- One URL appears twice (both labeled phishing, with different feature values); 174 rows share an
  identical feature vector with another row. All rows were kept so the reporting set is 20% of the
  original data.
- Six columns are constant across the whole dataset.
- `domain_age` and `domain_registration_length` use `-1` when the WHOIS lookup failed.
- Several features are heavy-tailed (e.g., `web_traffic`, `length_url`), so scaling matters for the SVM
  and neural network but not for the tree models.
