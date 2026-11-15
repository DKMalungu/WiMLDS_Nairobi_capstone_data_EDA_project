# Report Outline: House Prices: Advanced Regression Techniques

_Guide step 9: Build a Presentation or Report. The content below is drawn from the notebook; expand each section into full prose and add the figures named._

## 1. Executive summary

Predict the final sale price of residential homes in Ames, Iowa, using 79 features that describe each property. The best model, ridge regression (tuned), achieved a cross-validated score of RMSE 0.110 (standard deviation 0.009), against a baseline of RMSE 0.396 (always predict the average price). Price is driven mainly by overall quality, size, condition, age and neighbourhood.

## 2. Introduction and goal

- **Problem:** Predict the final sale price of residential homes in Ames, Iowa, using 79 features that describe each property.
- **Why it matters:** A house price depends on many features at once. A reliable estimate helps buyers, sellers and lenders judge whether a price is fair.
- **Success criterion:** Cross-validated RMSE (log scale) of 0.15 or lower.

## 3. Data description

- **Source:** Kaggle 'House Prices - Advanced Regression Techniques' competition, based on the Ames Housing dataset compiled by Dean De Cock. <https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques>
- **Size and quality:** 1,460 house sales and 81 columns in the training data; 1,459 sales in the test data. 19 columns have gaps; in most, a gap means the house does not have that feature. There are no duplicate rows.
- **Details:** see the [data dictionary](./data_dictionary.md).

## 4. Methodology

### 4.1 Exploratory data analysis
Each variable was examined alone, then against price, then in combination. Price is right-skewed and its logarithm is close to symmetric. Overall quality, living area and neighbourhood are the strongest signals. Three hypotheses were tested and all were supported.

### 4.2 Cleaning and preprocessing
`MSSubClass` is converted from a number to a category. Gaps that mean "no such feature" are filled with "None" or 0; the rest are filled with the median or most common value learned from training data only. Two very large, partially completed houses that sold far below the usual price are removed from the training data.

### 4.3 Feature engineering
`TotalSF`, `TotalBath`, `HouseAge`, `YearsSinceRemodel`, `TotalPorchSF` and yes/no flags for a garage, fireplace and second floor. Eleven skewed features are log-transformed. The new features helped gradient boosting slightly and made no difference to ridge regression.

### 4.4 Modeling and validation
Ridge regression, random forest and gradient boosting were compared with 5-fold cross-validation on 80% of the data, predicting the log of the price. Ridge and gradient boosting were tuned with a grid search. The remaining 20% was held out and used once.

## 5. Results

| Model | Cross-validated RMSE (log price) |
|---|---|
| Baseline (average price) | 0.3963 |
| Random forest | 0.1353 |
| Gradient boosting | 0.1209 |
| Gradient boosting (tuned) | 0.1144 |
| Ridge regression | 0.1105 |
| **Ridge regression (tuned)** | **0.1104** |

- **Held-out result:** RMSE 0.118 on 292 held-out houses; median error 9,095 dollars.
- **Success criterion:** Met, both in cross-validation (0.110) and on the held-out set (0.118).

**Key findings**

- **Quality and size drive price:** `OverallQual` (correlation 0.79) and `GrLivArea` (0.71) are the strongest predictors.
- **Neighbourhood matters:** median prices range from 88,000 to 315,000 dollars.
- **Sale price is right-skewed:** its logarithm is close to symmetric, so the models predict the log price.
- **Most missing values mean "no such feature":** no pool, alley, fence, garage or basement.
- **The model is weakest on cheap houses and unusual sales,** which it over-prices.

**Figures to include** (all in the notebook): the target distribution, the main bivariate charts from Step 3.3, the correlation heatmap, the held-out evaluation chart from Step 7.4 and the feature importance chart from Step 8.

## 6. Discussion and limitations

- **What the results mean:** The model's error is less than a third of the baseline's, and the typical error is about 9,000 dollars on a median price of 163,000. It explains 91.7% of the variation in log price on held-out data.

**Limitations**

- One city (Ames, Iowa) and one period (2006 to 2010).
- Unusual sales are priced by factors not in the data.
- Ordered quality ratings are treated as plain categories.
- Association, not cause.

## 7. Conclusion and next steps

- **Answer to the question:** Price is driven mainly by overall quality, size, condition, age and neighbourhood.

**Recommendations**

- Use tuned ridge regression as the final model.
- Do not rely on it for the cheapest houses or unusual sales.

**Next steps**

- Encode ordered quality ratings as numbers.
- Model unusual sale conditions more carefully.
- Try averaging ridge regression with gradient boosting.

## 8. References

- Kaggle 'House Prices - Advanced Regression Techniques' competition, based on the Ames Housing dataset compiled by Dean De Cock. <https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques>
- Tools: pandas, NumPy, matplotlib, seaborn, SciPy and scikit-learn (versions in `requirements.txt`).

## 9. Appendix

- Full model comparison table (notebook Step 7).
- Tuned settings of the final model (notebook Step 7.2).
- Hypothesis test results (notebook Step 3.6).

---

**Before sharing, check that:**
- [ ] The executive summary reads in under a minute.
- [ ] Every figure and table is numbered, captioned and referenced in the text.
- [ ] Numbers in the text match the notebook output.
- [ ] Sources and the data licence are cited.
- [ ] The text is proofread.
