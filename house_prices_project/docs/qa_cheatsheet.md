# Q&A Cheat-Sheet: House Prices: Advanced Regression Techniques

_Guide step 13: Prepare for Questions. Answer each in two or three sentences: direct answer, brief evidence, honest caveat._

## Problem

| Question | Answer |
|---|---|
| Why this question? | Estimating a sale price is a standard regression problem with many features (79) and messy gaps, so it exercises the whole workflow. The answer is that overall quality and living area drive price most. Caveat: it covers one city and one period. |
| Who benefits from the answer? | Capstone reviewers and, in practice, buyers, sellers, agents and lenders who need a price estimate. Buyers and sellers are affected if an estimate is used to set or judge a price. Caveat: the model over-prices the cheapest houses, so it should not be used alone. |

## Data

| Question | Answer |
|---|---|
| Where is the data from? | The Kaggle competition 'House Prices: Advanced Regression Techniques' (Ames, Iowa): 1,460 labelled and 1,459 unlabelled sales with 79 features, used under the competition rules. Caveat: the sales run from 2006 to 2010 only. |
| What biases or gaps does it have? | 19 columns have gaps (for example `PoolQC` 99.5% and `MiscFeature` 96.3%), mostly meaning the house lacks the feature. The data is one city and one period, and two very large houses sold far below the price their size suggests. Caveat: some sales are abnormal or allocation sales that are priced below market for reasons the features do not capture. |
| How did you handle missing values? | I followed the data description: gaps mean 'None' for pool, alley, fence, garage and basement columns, `MasVnrArea` is 0, and `GarageYrBlt` uses the build year. After these rules only `LotFrontage` (259) and `Electrical` (1) remain, filled by the median or most common value learned inside each fold. Caveat: `LotFrontage` is genuinely unknown, so its fill is a guess. |
| How did you treat outliers? | I removed only the two very large houses that sold far below the price their size suggests. Other values flagged by the IQR rule are genuine large or expensive houses, so I kept them and log-transformed 11 skewed features. Caveat: dropping two rows is a judgement call, and it would matter if such sales were common. |

## Method

| Question | Answer |
|---|---|
| Why this model and not others? | Ridge regression scored best (RMSE 0.1105), ahead of gradient boosting (0.1209) and random forest (0.1353), because log price is close to a straight-line function of the features. I chose tuned ridge (0.1104) as simpler and less overfit. Caveat: its lead over tuned gradient boosting (0.004) is within the fold variation (0.009). |
| Why measure the error on the logarithm of the price? | It is the competition metric, and it means an error on a cheap house counts as much as the same percentage error on an expensive one. The log also makes the skewed price (skewness 1.88) almost symmetric (0.12). Caveat: the score is not in dollars; the typical error is about 9,095 dollars (median) and 13,682 dollars (mean). |
| How did you avoid leakage? | I held out 20% of the labelled data and used it once. Imputers, encoders and scalers are fitted on training rows only inside each fold, and each new feature uses only its own row's values. Caveat: the held-out RMSE (0.118) is slightly above cross-validation (0.110), which is consistent but worth stating. |
| How did you avoid overfitting? | The random forest had an RMSE of 0.051 on training data against 0.135 in cross-validation. Tuned ridge scores 0.096 on training folds and 0.110 in cross-validation, a gap of about 0.015. Caveat: that is mild overfitting, not none. |

## Results

| Question | Answer |
|---|---|
| How reliable is the score? | Cross-validated RMSE on the log price is 0.110 with a standard deviation of 0.009, and the 292 held-out houses give 0.118. The model explains 91.7% of the variation in log price. Caveat: 1,460 sales is a small sample for 79 features. |
| How does it compare with the baseline? | Always predicting the average log price gives an RMSE of 0.396 in cross-validation (0.411 held out). The model scores 0.110 and 0.118, less than a third of the baseline error. Caveat: these are log-scale errors, which are harder to read than dollars. |
| Where does the model fail? | On the cheapest houses: the lowest-priced quarter has an RMSE of 0.175 against 0.087 to 0.100 elsewhere, with prices over-predicted by 7.8% on average. The five worst predictions are all over-predictions, and three of the five are abnormal or allocation sales. Caveat: I only inspected the worst five in detail. |
| Which features matter most? | `OverallQual` (shuffling it raises RMSE by 0.043) and `GrLivArea` (0.042), then `OverallCond` (0.024), `TotalSF` (0.022), `2ndFlrSF` (0.016) and `LotArea` (0.015). Caveat: the size features overlap, so individual scores understate their shared effect. |

## Ethics

| Question | Answer |
|---|---|
| Who could be harmed by errors? | Buyers and sellers if an estimate is used to set or judge a price, and above all owners of the cheapest houses, because the model over-prices them. Caveat: I did not measure real-world harm, only the error pattern. |
| Are there fairness concerns? | Median prices range from 88,000 to 315,000 dollars between neighbourhoods and `Neighborhood` is a feature, so the model could systematically over- or under-value some areas. The worst errors were in IDOTRR, OldTown and NAmes. Caveat: I did not run a full error-by-neighbourhood check. |

## Next steps

| Question | Answer |
|---|---|
| What would you do with more time or data? | Check error rates by neighbourhood, flag unusual sale conditions, add more recent data and other cities, and try an ensemble of ridge and gradient boosting. Caveat: these are ideas I have not tested. |

## Backup appendix

Technical detail to keep ready on a spare slide:

- [ ] Plot of predicted against actual values
- [ ] Final hyperparameters
- [ ] Extra plots
