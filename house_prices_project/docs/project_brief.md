# Project Brief: House Prices: Advanced Regression Techniques

_Guide step 1: Define Your Goal._

## Problem statement

Predict the final sale price of residential homes in Ames, Iowa, using 79 features that describe each property.

## Framing

| Item | Detail |
|---|---|
| **Task type** | Regression |
| **Target variable** | `SalePrice` (in dollars) |
| **Evaluation metric** | RMSE between the logarithm of the predicted price and the logarithm of the actual price (lower is better) |
| **Data source** | [Kaggle](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques) |

## Stakeholders

- **Who will use the result:** Capstone reviewers; in practice, buyers, sellers, agents and lenders who need a price estimate.
- **Who is affected by it:** Buyers and sellers, if an estimate is used to set or judge a price.

## SMART goal

| | How this project meets it |
|---|---|
| **Specific** | Predict one number, the sale price, for each house. |
| **Measurable** | RMSE on the log of the price, on data the model has not seen, compared with the baseline. |
| **Achievable** | 1,460 labelled sales and 79 descriptive features are enough for standard models. |
| **Relevant** | Accurate price estimates help buyers, sellers and lenders. |
| **Time-bound** | Delivered by the capstone presentation date. |

## Success criteria

- **Baseline:** RMSE 0.396 (always predict the average price)
- **Target:** Cross-validated RMSE (log scale) of 0.15 or lower
- **Outcome:** Met, both in cross-validation (0.110) and on the held-out set (0.118).

## Hypotheses

| # | Hypothesis | How it was tested | Result |
|---|---|---|---|
| H1 | Houses with a higher overall quality rating sell for more. | Spearman correlation | Supported (correlation 0.81) |
| H2 | Houses with more above-ground living area sell for more. | Pearson correlation | Supported (correlation 0.70 with log price) |
| H3 | Sale prices differ between neighbourhoods. | Kruskal-Wallis | Supported (medians from 88,000 to 315,000 dollars) |

## Constraints

- Only 1,460 labelled sales for 79 features.
- 19 columns have missing values, and many features overlap.

## Assumptions and risks

| Assumption | Effect if wrong | Mitigation |
|---|---|---|
| A missing value means the house lacks the feature | Wrong fill values would mislead the model | Follow the data description column by column |
| Past sales in one city predict new ones | The model fails outside Ames or after 2010 | State the scope clearly; do not apply elsewhere |

## Ethical and privacy considerations

- A price model can disadvantage people if it systematically under- or over-values some neighbourhoods.
- The model over-prices the cheapest houses, so it should not be used alone to set prices.

## Timeline

Fill in your own dates.

| Phase | Guide steps | Target date | Done |
|---|---|---|---|
| Frame | 1-2 | | [x] |
| Understand and prepare | 3-5 | | [x] |
| Model | 6-8 | | [x] |
| Communicate | 9-10, 14 | | [ ] |
| Improve and learn | 11-13, 15 | | [ ] |
