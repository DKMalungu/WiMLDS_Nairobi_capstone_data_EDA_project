# Project Brief: Titanic: Machine Learning from Disaster

_Guide step 1: Define Your Goal._

## Problem statement

Predict whether a passenger survived the sinking of the Titanic, using passenger attributes such as age, sex and ticket class.

## Framing

| Item | Detail |
|---|---|
| **Task type** | Binary classification |
| **Target variable** | `Survived` (0 = No, 1 = Yes) |
| **Evaluation metric** | Accuracy (share of passengers predicted correctly) |
| **Data source** | [Kaggle](https://www.kaggle.com/competitions/titanic) |

## Stakeholders

- **Who will use the result:** Capstone reviewers and anyone studying what determined survival on the Titanic.
- **Who is affected by it:** Nobody directly: this is a historical dataset used for learning.

## SMART goal

| | How this project meets it |
|---|---|
| **Specific** | Predict one yes/no outcome, survival, for each passenger. |
| **Measurable** | Accuracy on data the model has not seen, compared with the baseline. |
| **Achievable** | 891 labelled passengers and 11 attributes are enough for standard models. |
| **Relevant** | It answers the project question: what sort of people were more likely to survive? |
| **Time-bound** | Delivered by the capstone presentation date. |

## Success criteria

- **Baseline:** 61.7% accuracy (always predict "did not survive")
- **Target:** Cross-validated accuracy of at least 80%
- **Outcome:** Met in cross-validation (83.2%); narrowly missed on the single held-out set (79.3%).

## Hypotheses

| # | Hypothesis | How it was tested | Result |
|---|---|---|---|
| H1 | Women had a higher survival rate than men. | Chi-square | Supported (74.2% against 18.9%) |
| H2 | Passengers in a higher ticket class had a higher survival rate. | Chi-square | Supported (63.0%, 47.3%, 24.2%) |
| H3 | Survivors paid higher fares than those who died. | Mann-Whitney U | Supported (median 26.00 against 10.50) |

## Constraints

- Only 891 labelled passengers.
- `Cabin` is missing for 77.1% of passengers and `Age` for 19.9%.

## Assumptions and risks

| Assumption | Effect if wrong | Mitigation |
|---|---|---|
| Missing ages can be filled sensibly | The effect of age is blurred | Fill with the median; test filling by title group later |
| A small held-out set gives a stable score | Results move by a few points by chance | Report cross-validation scores with their spread |

## Ethical and privacy considerations

- The data describes real people who died in 1912; findings should be reported respectfully.
- Sex and class are used as predictors to explain a historical event, not to make decisions about people.

## Timeline

Fill in your own dates.

| Phase | Guide steps | Target date | Done |
|---|---|---|---|
| Frame | 1-2 | | [x] |
| Understand and prepare | 3-5 | | [x] |
| Model | 6-8 | | [x] |
| Communicate | 9-10, 14 | | [ ] |
| Improve and learn | 11-13, 15 | | [ ] |
