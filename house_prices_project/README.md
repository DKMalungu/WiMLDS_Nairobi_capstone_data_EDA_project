# House Prices: Advanced Regression Techniques

## Goal

Predict the final sale price of residential homes in Ames, Iowa, using 79 features that describe each property.

- **Task type:** Regression
- **Target variable:** `SalePrice` (in dollars)
- **Evaluation metric:** RMSE between the logarithm of the predicted price and the logarithm of the actual price (lower is better)

## Key findings

- **Quality and size drive price:** `OverallQual` (correlation 0.79) and `GrLivArea` (0.71) are the strongest predictors.
- **Neighbourhood matters:** median prices range from 88,000 to 315,000 dollars.
- **Sale price is right-skewed:** its logarithm is close to symmetric, so the models predict the log price.
- **Most missing values mean "no such feature":** no pool, alley, fence, garage or basement.
- **The model is weakest on cheap houses and unusual sales,** which it over-prices.

| Item | Result |
|---|---|
| **Baseline** | RMSE 0.396 (always predict the average price) |
| **Best model** | Ridge regression (tuned) |
| **Cross-validated score** | RMSE 0.110 (standard deviation 0.009) |
| **Held-out score** | RMSE 0.118 on 292 held-out houses; median error 9,095 dollars |
| **Success criterion** | Cross-validated RMSE (log scale) of 0.15 or lower. Met, both in cross-validation (0.110) and on the held-out set (0.118). |

## Data

- **Source:** [House Prices: Advanced Regression Techniques on Kaggle](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques)
- **Details:** see the [data dictionary](./docs/data_dictionary.md)

## Folder layout

```
house_prices_project/
├── data/
│   ├── raw/                    # original Kaggle files, never edited
│   │   ├── train.csv
│   │   ├── test.csv
│   │   └── sample_submission.csv
│   └── processed/
│       └── submission.csv      # predictions for the Kaggle test set
├── notebooks/
│   └── house_prices_notebook.ipynb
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

1. Open `notebooks/house_prices_notebook.ipynb` in VS Code or Jupyter.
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
