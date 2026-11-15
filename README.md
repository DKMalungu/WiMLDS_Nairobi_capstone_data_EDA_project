# WiMLDS Nairobi Capstone Data Project

Three worked examples of a complete data science capstone project, from defining the goal to reflecting on the result. Each one follows the 15 steps of the [A to Z of a Capstone Data Project](docs/capstone_project.md) guide, so you can use any of them as a template for your own project.

## Projects

| Project | Task | Metric | Result |
|---|---|---|---|
| [Titanic](titanic_project/) | Classification: did a passenger survive? | Accuracy | 83.2% cross-validated, 79.3% on held-out data (target 80%) |
| [Spaceship Titanic](spaceship_titanic/) | Classification: was a passenger transported? | Accuracy | 81.1% cross-validated, 81.4% on held-out data (target 80%) |
| [House Prices](house_prices_project/) | Regression: what was the sale price? | RMSE of the log price | 0.110 cross-validated, 0.118 on held-out data (target 0.15 or lower) |

All three use data from Kaggle competitions. Each project's README links to its source, and its `docs/data_dictionary.md` gives the licence note and describes every column.

## Repository layout

```
.
├── docs/
│   ├── capstone_project.md     # the 15-step guide
│   └── capstone_project.pdf    # PDF export of the guide
├── titanic_project/
├── spaceship_titanic/
├── house_prices_project/
└── requirements.txt
```

Every project uses the guide's suggested layout:

```
<project>/
├── data/
│   ├── raw/                    # original Kaggle files, never edited
│   └── processed/              # submission.csv
├── notebooks/                  # the analysis, following the 15 steps
├── src/                        # reusable code moved out of the notebook
├── tests/                      # data and pipeline tests
├── reports/figures/            # saved charts for the report
├── docs/                       # brief, data dictionary, report and talk outlines, Q&A, reflection
├── README.md
├── requirements.txt
└── .gitignore
```

`src/`, `tests/` and `reports/figures/` are empty placeholders for you to fill as the project grows.

## Setup

The packages are pinned to the versions used here (Python 3.14).

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Each project folder also has its own copy of `requirements.txt`, so a project can be used on its own.

## How to run

1. Open a project's notebook in VS Code or Jupyter, for example `titanic_project/notebooks/titanic_notebook.ipynb`.
2. Select the `venv` kernel.
3. Run all cells from top to bottom. Each takes under a minute and rewrites `data/processed/submission.csv`.

Results are reproducible: every notebook fixes the random seed at 42.

## Where to start

- Read the [guide](docs/capstone_project.md) to see what each step asks for.
- Open a project's `README.md` for its goal, data and findings, then its notebook for the full analysis.
- To start your own project, copy one project folder and replace the data, brief and notebook.
