# Project Brief: Spaceship Titanic

_Guide step 1: Define Your Goal._

## Problem statement

Predict whether a passenger was transported to an alternate dimension during the Spaceship Titanic's collision with a spacetime anomaly, using their personal records.

## Framing

| Item | Detail |
|---|---|
| **Task type** | Binary classification |
| **Target variable** | `Transported` (True / False) |
| **Evaluation metric** | Accuracy (share of passengers predicted correctly) |
| **Data source** | [Kaggle](https://www.kaggle.com/competitions/spaceship-titanic) |

## Stakeholders

- **Who will use the result:** Capstone reviewers; in the competition's story, rescue crews who need to know which passengers were displaced.
- **Who is affected by it:** Nobody directly: the dataset is synthetic.

## SMART goal

| | How this project meets it |
|---|---|
| **Specific** | Predict one yes/no outcome, transported or not, for each passenger. |
| **Measurable** | Accuracy on data the model has not seen, compared with the baseline. |
| **Achievable** | 8,693 labelled passengers and 13 attributes are enough for standard models. |
| **Relevant** | The prediction would help rescue crews identify which passengers were displaced. |
| **Time-bound** | Delivered by the capstone presentation date. |

## Success criteria

- **Baseline:** 50.4% accuracy (always predict the most common class)
- **Target:** Cross-validated accuracy of at least 80%
- **Outcome:** Met, both in cross-validation (81.1%) and on the held-out set (81.4%).

## Hypotheses

| # | Hypothesis | How it was tested | Result |
|---|---|---|---|
| H1 | Passengers in cryosleep were transported more often than those who were awake. | Chi-square | Supported (81.8% against 32.9%) |
| H2 | The transported rate differs by home planet. | Chi-square | Supported (Europa 65.9%, Mars 52.3%, Earth 42.4%) |
| H3 | Transported passengers spent less on the ship's amenities. | Mann-Whitney U | Supported (median total spend 0 against 907) |

## Constraints

- About 2% of values are missing in 12 of the 14 columns.
- Useful information is packed inside `Cabin` and `PassengerId` and must be extracted.

## Assumptions and risks

| Assumption | Effect if wrong | Mitigation |
|---|---|---|
| Gaps can be filled without distorting the patterns | Predictions for affected rows are less reliable | Fill by rule where the value is known; otherwise use typical values learned from training data |
| Patterns in synthetic data are stable | Scores may not hold on new data | Check that the held-out score matches cross-validation |

## Ethical and privacy considerations

- The data is synthetic, so no real person is described.
- The methods would need a fairness review before being applied to real passengers.

## Timeline

Fill in your own dates.

| Phase | Guide steps | Target date | Done |
|---|---|---|---|
| Frame | 1-2 | | [x] |
| Understand and prepare | 3-5 | | [x] |
| Model | 6-8 | | [x] |
| Communicate | 9-10, 14 | | [ ] |
| Improve and learn | 11-13, 15 | | [ ] |
