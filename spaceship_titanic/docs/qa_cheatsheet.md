# Q&A Cheat-Sheet: Spaceship Titanic

_Guide step 13: Prepare for Questions. Answer each in two or three sentences: direct answer, brief evidence, honest caveat._

## Problem

| Question | Answer |
|---|---|
| Why this question? | Predicting who was transported is a balanced classification problem on a larger dataset (8,693 passengers) with columns that need real work, such as `Cabin` and `PassengerId`. In the competition story it would help rescue crews. Caveat: the data is synthetic, so the result is a learning exercise. |
| Who benefits from the answer? | Capstone reviewers and, in the story, rescue crews who need to know which passengers were displaced. Nobody real is affected. Caveat: the methods would need a fairness review before being used on real passengers. |

## Data

| Question | Answer |
|---|---|
| Where is the data from? | The Kaggle competition 'Spaceship Titanic': 8,693 labelled and 4,277 unlabelled passengers, used under the competition rules. Caveat: it was generated for the competition, so it is not real records. |
| What biases or gaps does it have? | About 2% of values are missing in 12 of the 14 columns (179 to 217 rows each), `CryoSleep` and `VIP` load as mixed text, and useful information is packed inside `Cabin` and `PassengerId`. Caveat: the patterns come from how the data was generated, and Earth passengers, the largest group, are the hardest to predict (73.4%). |
| How did you handle missing values? | Two rules first: spending is 0 for passengers in cryosleep, and `CryoSleep` is false for anyone who spent money. That cut missing `CryoSleep` from 217 to 98. The rest use the median or most common value, learned from training rows only inside each fold. Caveat: filling the last 2% with typical values can blur small patterns. |
| How did you treat outliers? | The IQR rule flagged 77 `Age` values (0.9%) and about 21% to 22% of each spending column. Most passengers spent nothing, so any moderate amount counts as an outlier. I kept every value and applied a log transform. Caveat: the log helps the linear model only, because tree models use the order of values. |

## Method

| Question | Answer |
|---|---|
| Why this model and not others? | Gradient boosting scored 81.0%, random forest 80.1% and logistic regression 77.3%, because the EDA patterns are interactions (such as cryosleep with home planet) that trees capture. I chose tuned gradient boosting at 81.1% (standard deviation 0.3). Caveat: it is harder to explain than a linear model, and tuning added only 0.1 points. |
| Why accuracy? Is it suitable if the classes are imbalanced? | Accuracy is the competition metric and suits this data because the classes are balanced (50.4% transported, so the baseline is 50.4%). Performance is also balanced: the model finds 82.5% of transported passengers and 80.3% of the rest. Caveat: with imbalanced classes I would use F1 or PR-AUC instead. |
| How did you avoid leakage? | I held out 20% of the labelled data and used it once. All fitting of imputers, encoders and scalers happens on training rows only, inside each fold. Evidence that nothing leaked: the held-out accuracy (81.4%) matches cross-validation (81.1%). Caveat: this checks the symptom, not every possible cause. |
| How did you avoid overfitting? | The untuned random forest scored almost 100% on training data against 80.1% in cross-validation. The final gradient boosting model scores 86.4% on training folds and 81.1% in cross-validation. Caveat: a gap of 5.2 points means some overfitting remains. |

## Results

| Question | Answer |
|---|---|
| How reliable is the score? | Cross-validated accuracy is 81.1% with a standard deviation of 0.3 points, and the 1,739 held-out passengers give 81.4%. Caveat: the data is synthetic, so the score may not hold on different data. |
| How does it compare with the baseline? | Always predicting the most common class scores 50.4%. The model scores 81.1% in cross-validation and 81.4% held out, about 31 points higher. Caveat: it clears the 80% target by only 1.1 to 1.4 points. |
| Where does the model fail? | It is weakest for passengers from Earth (73.4% of 929) against Mars (87.9%) and Europa (93.2%). Cryosleep is a far less decisive signal for Earth passengers (65.6% transported against over 90% for the other planets). Its mistakes are balanced: 170 false 'transported' and 153 false 'not transported'. Caveat: Earth is the largest group, so the weakness affects many passengers. |
| Which features matter most? | Spending dominates: `LogVRDeck` (4.9 points of accuracy), `LogFoodCourt` (4.7) and `LogSpa` (4.1), with `CryoSleep` at 4.1 and cabin features `Deck` (3.6), `CabinNum` (3.5) and `Side` (2.5). Caveat: cryosleep and spending overlap, since nobody in cryosleep spent anything, so individual scores understate their shared effect. |

## Ethics

| Question | Answer |
|---|---|
| Who could be harmed by errors? | Nobody real, since the data is synthetic. In the story, the 153 transported passengers predicted as not transported on the held-out set would be missed by a rescue crew. Caveat: this is an illustration, not a real harm assessment. |
| Are there fairness concerns? | Accuracy is the same for passengers in cryosleep (81.2%) and awake (81.6%), but it differs a lot by home planet (73.4% for Earth against 93.2% for Europa). On real passengers that gap would need review. Caveat: I did not check other groups such as age or VIP status. |

## Next steps

| Question | Answer |
|---|---|
| What would you do with more time or data? | Study the errors for Earth passengers and look for features that separate them, try an ensemble of the best models, and check the home-planet accuracy gap. Caveat: these are ideas I have not tested, and the tuning gain so far was small. |

## Backup appendix

Technical detail to keep ready on a spare slide:

- [ ] Confusion matrix
- [ ] Final hyperparameters
- [ ] Extra plots
