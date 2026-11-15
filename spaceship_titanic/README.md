# Spaceship Titanic

## Goal

Predict whether a passenger was transported to an alternate dimension during the Spaceship Titanic's collision with a spacetime anomaly, using their personal records.

- **Task type:** Binary classification
- **Target variable:** `Transported` (True / False)
- **Evaluation metric:** Accuracy (share of passengers predicted correctly)

## Key findings

- **Cryosleep is the strongest single signal:** 81.8% of passengers in cryosleep were transported against 32.9% of those awake.
- **Spending matters:** passengers who spent nothing were transported 78.6% of the time, against 29.9% of those who spent something.
- **Home planet interacts with cryosleep:** 98.9% of Europa passengers in cryosleep were transported, against 65.6% from Earth.
- **Cabin location matters:** rates differ by deck and by side of the ship.
- **The model is weakest for Earth passengers:** 73.4% accuracy, against 93.2% for Europa.

| Item | Result |
|---|---|
| **Baseline** | 50.4% accuracy (always predict the most common class) |
| **Best model** | Gradient boosting (tuned) |
| **Cross-validated score** | 81.1% accuracy (standard deviation 0.3 points) |
| **Held-out score** | 81.4% accuracy on 1,739 held-out passengers |
| **Success criterion** | Cross-validated accuracy of at least 80%. Met, both in cross-validation (81.1%) and on the held-out set (81.4%). |

## Data

- **Source:** [Spaceship Titanic on Kaggle](https://www.kaggle.com/competitions/spaceship-titanic)
- **Details:** see the [data dictionary](./docs/data_dictionary.md)

## Folder layout

```
spaceship_titanic/
├── data/
│   ├── raw/                    # original Kaggle files, never edited
│   │   ├── train.csv
│   │   ├── test.csv
│   │   └── sample_submission.csv
│   └── processed/
│       └── submission.csv      # predictions for the Kaggle test set
├── notebooks/
│   └── spaceship_titanic_notebook.ipynb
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

1. Open `notebooks/spaceship_titanic_notebook.ipynb` in VS Code or Jupyter.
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
