# House Prices: Advanced Regression Techniques

## Goal

Predict the final sale price of residential homes in Ames, Iowa, using 79 features that describe each property.

- **Task type:** Regression
- **Target variable:** `SalePrice`
- **Evaluation metric:** RMSE between the logarithm of the predicted price and the logarithm of the actual price

## Data

- **Source:** [House Prices: Advanced Regression Techniques on Kaggle](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques)
- **Details:** see the [data dictionary](./docs/data_dictionary.md)

## Folder layout

```
house_prices_project/
├── README.md
├── house_prices_notebook.ipynb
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

1. Open `house_prices_notebook.ipynb` in VS Code or Jupyter.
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
