# Report Outline: Titanic: Machine Learning from Disaster

_Guide step 9: Build a Presentation or Report. The content below is drawn from the notebook; expand each section into full prose and add the figures named._

## 1. Executive summary

Predict whether a passenger survived the sinking of the Titanic, using passenger attributes such as age, sex and ticket class. The best model, random forest (tuned), achieved a cross-validated score of 83.2% accuracy (standard deviation 2.8 points), against a baseline of 61.7% accuracy (always predict "did not survive"). Women, children, first-class passengers and people travelling in small families were more likely to survive.

## 2. Introduction and goal

- **Problem:** Predict whether a passenger survived the sinking of the Titanic, using passenger attributes such as age, sex and ticket class.
- **Why it matters:** The Titanic disaster is a well-documented case where survival was far from random. Understanding which groups survived shows how social factors shaped the outcome.
- **Success criterion:** Cross-validated accuracy of at least 80%.

## 3. Data description

- **Source:** Kaggle 'Titanic - Machine Learning from Disaster' competition. <https://www.kaggle.com/competitions/titanic>
- **Size and quality:** 891 passengers and 12 columns in the training data; 418 passengers in the test data. `Cabin` (77.1%), `Age` (19.9%) and `Embarked` (2 rows) have missing values. There are no duplicate rows.
- **Details:** see the [data dictionary](./data_dictionary.md).

## 4. Methodology

### 4.1 Exploratory data analysis
Each variable was examined alone, then against survival, then in combination. Survival was 38.4% overall. Sex, ticket class, age group and family size all shift the rate, and sex interacts with class. Three hypotheses were tested and all were supported.

### 4.2 Cleaning and preprocessing
Missing ages and fares are filled with the median and missing ports with the most common value. `Cabin` is replaced by a yes/no flag. Outliers are genuine and are kept. All fill values are learned from training data only.

### 4.3 Feature engineering
`Title` (from the name), `FamilySize`, `IsAlone`, `HasCabin` and `LogFare`. `Title` and `FamilySize` proved useful; `HasCabin` did not.

### 4.4 Modeling and validation
Logistic regression, random forest and gradient boosting were compared with 5-fold stratified cross-validation on 80% of the data. The two tree models were tuned with a grid search. The remaining 20% was held out and used once.

## 5. Results

| Model | Cross-validated accuracy |
|---|---|
| Baseline (most common class) | 61.7% |
| Logistic regression | 82.0% |
| Random forest | 81.9% |
| Gradient boosting | 82.4% |
| Gradient boosting (tuned) | 82.7% |
| **Random forest (tuned)** | **83.2%** |

- **Held-out result:** 79.3% accuracy on 179 held-out passengers.
- **Success criterion:** Met in cross-validation (83.2%); narrowly missed on the single held-out set (79.3%).

**Key findings**

- **Sex is the strongest signal:** 74.2% of women survived against 18.9% of men.
- **Ticket class matters:** 63.0% survived in 1st class, 47.3% in 2nd and 24.2% in 3rd.
- **Sex and class interact:** 96.8% of women in 1st class survived, against 13.5% of men in 3rd class.
- **Children and small families did better:** 59.4% of children aged 10 or under survived.
- **Most important model features:** `Sex`, `Title`, `FamilySize` and `Age`.

**Figures to include** (all in the notebook): the target distribution, the main bivariate charts from Step 3.3, the correlation heatmap, the held-out evaluation chart from Step 7.4 and the feature importance chart from Step 8.

## 6. Discussion and limitations

- **What the results mean:** A simple set of passenger attributes predicts survival about 20 points better than guessing the most common outcome. The model is weakest for passengers who go against the main pattern, and it misses a third of survivors.

**Limitations**

- Small dataset: scores can move by a few points by chance.
- Missing ages filled with a single value.
- One historical event: the model should not be applied elsewhere.
- Association, not cause.

## 7. Conclusion and next steps

- **Answer to the question:** Women, children, first-class passengers and people travelling in small families were more likely to survive.

**Recommendations**

- Use the tuned random forest as the final model.
- Report the cross-validated score with its spread, not a single number.

**Next steps**

- Fill missing ages by title group.
- Drop `HasCabin`.
- Test features built from shared ticket numbers.

## 8. References

- Kaggle 'Titanic - Machine Learning from Disaster' competition. <https://www.kaggle.com/competitions/titanic>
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
