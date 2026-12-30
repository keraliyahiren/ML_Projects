# Machine Learning Projects

A collection of applied machine learning and data science notebooks covering classification, regression, and exploratory analysis.

## Projects

| Project | Problem type | Notebook |
|---|---|---|
| Home Loan Default | Classification | [PRCP-1006-HomeLoanDef.ipynb](PRCP-1006-HomeLoanDef.ipynb) |
| Insurance Claim Prediction | Classification | [PRCP-1010-InsClaimPred.ipynb](PRCP-1010-InsClaimPred.ipynb) |
| Vaccine Prediction | Classification | [PRCP-1014-VaccinePred.ipynb](PRCP-1014-VaccinePred.ipynb) |
| Johns Hopkins COVID-19 Analysis | Exploratory analysis / time series | [PRCP-1023-JohnsHopkinsCovid19.ipynb](PRCP-1023-JohnsHopkinsCovid19.ipynb) |
| Customer Churn Business Case | Business analysis | [Project folder](<PRCL-0017 Customer Churn Business case/>) |

## Repository structure

```text
ML_Projects/
├── PRCL-0017 Customer Churn Business case/
├── PRCP-1006-HomeLoanDef.ipynb
├── PRCP-1010-InsClaimPred.ipynb
├── PRCP-1014-VaccinePred.ipynb
├── PRCP-1023-JohnsHopkinsCovid19.ipynb
└── README.md
```

## Getting started

### Requirements
- Python 3.9 or later
- Jupyter Notebook or JupyterLab
- pandas, NumPy, Matplotlib, Seaborn
- scikit-learn (for machine learning notebooks)

Install common dependencies:

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
python -m pip install --upgrade pip
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

Launch Jupyter:

```bash
jupyter notebook
```

Open the notebook for the project you want to explore. Dataset filenames and additional dependencies may differ by notebook; read the first data-loading cells and provide the required files before running it.

## Typical workflow

1. Understand the business problem and target variable.
2. Load and validate the dataset.
3. Perform exploratory data analysis.
4. Clean data and engineer features.
5. Train suitable baseline and candidate models.
6. Evaluate using metrics appropriate to the problem.
7. Document findings, limitations, and next steps.

## Notes

- These notebooks are learning and portfolio projects, not production systems.
- Some notebooks expect datasets that are not stored in this repository. Check the notebook's data-loading cells before execution.
- Results should be interpreted in the context of each dataset and its limitations.
- Do not use model outputs as a substitute for professional decisions in high-impact domains.

## Author

**Hiren Keraliya**  
[GitHub](https://github.com/keraliyahiren) · [LinkedIn](https://linkedin.com/in/keraliyahiren/)
