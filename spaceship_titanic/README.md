# Spaceship Titanic

## Goal

Predict whether a passenger was transported to an alternate dimension during the Spaceship Titanic's collision with a spacetime anomaly, using their personal records.

- **Task type:** Binary classification
- **Target variable:** `Transported`
- **Evaluation metric:** Accuracy (share of passengers predicted correctly)

## Data

- **Source:** [Spaceship Titanic on Kaggle](https://www.kaggle.com/competitions/spaceship-titanic)
- **Details:** see the [data dictionary](./docs/data_dictionary.md)

## Folder layout

```
spaceship_titanic/
├── README.md
├── spaceship_titanic_notebook.ipynb
├── data/
│   ├── train.csv
│   ├── test.csv
│   └── sample_submission.csv
└── docs/
    ├── project_brief.md
    ├── data_dictionary.md
    ├── report_outline.md
    ├── presentation_outline.md
    ├── qa_cheatsheet.md
    └── reflection.md
```

## Setup

From the repository root:

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## How to run

1. Open `spaceship_titanic_notebook.ipynb` in VS Code or Jupyter.
2. Select the `venv` kernel.
3. Run all cells from top to bottom.

The notebook follows the 15 steps of the [capstone guide](../docs/capstone_project.md).

## Documents

| Document | Guide step | Purpose |
|---|---|---|
| [Project brief](./docs/project_brief.md) | 1 | Problem statement, success metric and hypotheses |
| [Data dictionary](./docs/data_dictionary.md) | 2 | Source, licence and meaning of every column |
| [Report outline](./docs/report_outline.md) | 9 | Structure of the final report |
| [Q&A cheat-sheet](./docs/qa_cheatsheet.md) | 13 | Likely questions and short answers |
| [Presentation outline](./docs/presentation_outline.md) | 14 | Structure and timing of the talk |
| [Reflection](./docs/reflection.md) | 15 | Lessons learned and next steps |

## Key findings

_TODO: summarise the main results once the analysis is complete._

| Item | Result |
|---|---|
| Baseline score | |
| Best model | |
| Best score | |
