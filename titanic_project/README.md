# Titanic: Machine Learning from Disaster

## Goal

Predict whether a passenger survived the sinking of the Titanic, using passenger attributes such as age, sex and ticket class.

- **Task type:** Binary classification
- **Target variable:** `Survived` (0 = No, 1 = Yes)
- **Evaluation metric:** Accuracy (share of passengers predicted correctly)

## Key findings

- **Sex is the strongest signal:** 74.2% of women survived against 18.9% of men.
- **Ticket class matters:** 63.0% survived in 1st class, 47.3% in 2nd and 24.2% in 3rd.
- **Sex and class interact:** 96.8% of women in 1st class survived, against 13.5% of men in 3rd class.
- **Children and small families did better:** 59.4% of children aged 10 or under survived.
- **Most important model features:** `Sex`, `Title`, `FamilySize` and `Age`.

| Item | Result |
|---|---|
| **Baseline** | 61.7% accuracy (always predict "did not survive") |
| **Best model** | Random forest (tuned) |
| **Cross-validated score** | 83.2% accuracy (standard deviation 2.8 points) |
| **Held-out score** | 79.3% accuracy on 179 held-out passengers |
| **Success criterion** | Cross-validated accuracy of at least 80%. Met in cross-validation (83.2%); narrowly missed on the single held-out set (79.3%). |

## Data

- **Source:** [Titanic: Machine Learning from Disaster on Kaggle](https://www.kaggle.com/competitions/titanic)
- **Details:** see the [data dictionary](./docs/data_dictionary.md)

## Folder layout

```
titanic_project/
├── data/
│   ├── raw/                    # original Kaggle files, never edited
│   │   ├── train.csv
│   │   ├── test.csv
│   │   └── gender_submission.csv
│   └── processed/
│       └── submission.csv      # predictions for the Kaggle test set
├── notebooks/
│   └── titanic_notebook.ipynb
├── src/                        # reusable code moved out of the notebook
├── tests/                      # data and pipeline tests
├── reports/
│   └── figures/                # saved charts for the report
├── docs/
│   ├── project_brief.md
│   ├── data_dictionary.md
│   ├── report_outline.md
│   ├── presentation_outline.md
│   ├── qa_cheatsheet.md
│   └── reflection.md
├── README.md
├── requirements.txt
└── .gitignore
```

## Setup

From the project folder:

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## How to run

1. Open `notebooks/titanic_notebook.ipynb` in VS Code or Jupyter.
2. Select the `venv` kernel.
3. Run all cells from top to bottom. It takes under a minute and rewrites `data/processed/submission.csv`.

Results are reproducible: the random seed is fixed at 42.

The notebook follows the 15 steps of the [capstone guide](../docs/capstone_project.md).

## Documents

| Document | Guide step | Purpose |
|---|---|---|
| [Project brief](./docs/project_brief.md) | 1 | Problem statement, success metric and hypotheses |
| [Data dictionary](./docs/data_dictionary.md) | 2 | Source, licence and meaning of every column |
| [Report outline](./docs/report_outline.md) | 9 | Structure and content of the final report |
| [Q&A cheat-sheet](./docs/qa_cheatsheet.md) | 13 | Likely questions and short answers |
| [Presentation outline](./docs/presentation_outline.md) | 14 | Structure and timing of the talk |
| [Reflection](./docs/reflection.md) | 15 | Lessons learned and next steps |
