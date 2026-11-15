# Q&A Cheat-Sheet: Titanic: Machine Learning from Disaster

_Guide step 13: Prepare for Questions. Answer each in two or three sentences: direct answer, brief evidence, honest caveat._

## Problem

| Question | Answer |
|---|---|
| Why this question? | It is a clear, well-documented classification problem that lets me practise the whole workflow while asking a real question: who was more likely to survive? Women, children and first-class passengers were (74.2% of women survived against 18.9% of men). Caveat: it is one historical event, so the value is educational, not predictive. |
| Who benefits from the answer? | Capstone reviewers and anyone studying what shaped survival on the Titanic. No decisions are made about real people, so nobody is affected directly. Caveat: the findings show association, not why people survived. |

## Data

| Question | Answer |
|---|---|
| Where is the data from? | The Kaggle competition 'Titanic: Machine Learning from Disaster': 891 labelled and 418 unlabelled passengers, used under the competition rules. Caveat: it covers only a subset of the people aboard. |
| What biases or gaps does it have? | `Cabin` is missing for 77.1% of passengers and `Age` for 19.9%, and the notebook notes that whether a cabin was recorded may itself be informative. Caveat: the data is a subset of those aboard, so it may not represent everyone. |
| How did you handle missing values? | `Age` was filled with the median, `Embarked` with the most common port, the one missing test `Fare` with the median, and `Cabin` was replaced by a yes/no `HasCabin` flag. The fill values are learned from training rows only, inside each cross-validation fold. Caveat: one median for 19.9% of ages blurs the effect of age. |
| How did you treat outliers? | The IQR rule flagged 11 `Age`, 116 `Fare`, 46 `SibSp` and 213 `Parch` values, but they are real passengers, so I kept them. A log transform cut the fare skewness from 4.79 to 0.39. Caveat: very high fares can still pull on the model, which scaling only partly offsets. |

## Method

| Question | Answer |
|---|---|
| Why this model and not others? | I compared logistic regression, random forest and gradient boosting on identical folds; they scored 82.0%, 81.9% and 82.4%. I chose the tuned random forest (83.2%) because limiting its depth shrank the train-versus-validation gap from 16.7 to 0.9 points. Caveat: its lead is within the 2 to 3 point fold-to-fold variation, so no model is clearly best. |
| Why accuracy? Is it suitable if the classes are imbalanced? | Accuracy is the competition metric, and the classes are only moderately imbalanced (38% survived, so the baseline is 61.7%). Caveat: it hides an uneven result: the model finds 87.3% of those who died but only 66.7% of survivors, so recall or F1 would be worth reporting too. |
| How did you avoid leakage? | I held out 20% of the labelled data and used it once. Imputers, encoders and scalers sit in a pipeline that is fitted on training rows only, inside each fold. Caveat: tuning choices were made while looking at cross-validation scores, and the held-out set is small (179 passengers). |
| How did you avoid overfitting? | The untuned random forest scored 98.6% on training data against 81.9% in cross-validation. Limiting depth to 4 and requiring 2 passengers per leaf cut the gap to 0.9 points. Caveat: the held-out score (79.3%) is below cross-validation (83.2%), so a little optimism may remain. |

## Results

| Question | Answer |
|---|---|
| How reliable is the score? | Cross-validated accuracy is 83.2% with a standard deviation of 2.8 points. On the 179 held-out passengers it is 79.3%, and each passenger is worth about 0.6 of a point. Caveat: with so little data, expect the score to move by a few points by chance. |
| How does it compare with the baseline? | Always predicting 'did not survive' scores 61.7% in cross-validation (61.5% held out). The model scores 83.2% in cross-validation and 79.3% held out, about 21 and 18 points higher. Caveat: the gain is smaller on the held-out set, and the 80% target was narrowly missed there. |
| Where does the model fail? | It misses a third of survivors: 23 survivors were predicted to die against 14 non-survivors predicted to live. It is weakest in 1st class (68.9% of 45 passengers). The cause is its heavy reliance on sex, so it struggles with men who survived and women who died. Caveat: the 1st-class group is small. |
| Which features matter most? | Sex is the top feature (shuffling it drops validation accuracy by 9.5 points), then `Title` (5.4), `FamilySize` (3.1) and `Age` (2.5). `HasCabin` did not help. Caveat: overlapping features such as `Sex` and `Title` understate each other's importance. |

## Ethics

| Question | Answer |
|---|---|
| Who could be harmed by errors? | Nobody directly, because this is a historical dataset used for learning. The risk would be reusing a model that leans on sex and class to make decisions about real people. Caveat: it reflects how people were treated in 1912, not how they should be. |
| Are there fairness concerns? | Accuracy is similar for women (82.0%) and men (78.0%), but the predictions rest mainly on sex and class, which reflect historical inequality. I use them to explain an event, not to decide anything about people. Caveat: I only checked sex and class. |

## Next steps

| Question | Answer |
|---|---|
| What would you do with more time or data? | Fill missing ages by title group instead of one median, drop `HasCabin`, and test features built from shared ticket numbers. Caveat: with fold variation of 2 to 3 points, I expect only modest gains. |

## Backup appendix

Technical detail to keep ready on a spare slide:

- [ ] Confusion matrix
- [ ] Final hyperparameters
- [ ] Extra plots
