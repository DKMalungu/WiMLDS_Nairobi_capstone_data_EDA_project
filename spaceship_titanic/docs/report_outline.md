# Report Outline: Spaceship Titanic

_Guide step 9: Build a Presentation or Report. The content below is drawn from the notebook; expand each section into full prose and add the figures named._

## 1. Executive summary

Predict whether a passenger was transported to an alternate dimension during the Spaceship Titanic's collision with a spacetime anomaly, using their personal records. The best model, gradient boosting (tuned), achieved a cross-validated score of 81.1% accuracy (standard deviation 0.3 points), against a baseline of 50.4% accuracy (always predict the most common class). Passengers who were in cryosleep, spent little or nothing, and were berthed on certain decks were most likely to be transported.

## 2. Introduction and goal

- **Problem:** Predict whether a passenger was transported to an alternate dimension during the Spaceship Titanic's collision with a spacetime anomaly, using their personal records.
- **Why it matters:** After the collision, about half the passengers were transported to another dimension. Predicting who was affected from the ship's records would let rescue crews find them faster.
- **Success criterion:** Cross-validated accuracy of at least 80%.

## 3. Data description

- **Source:** Kaggle 'Spaceship Titanic' competition (synthetic data). <https://www.kaggle.com/competitions/spaceship-titanic>
- **Size and quality:** 8,693 passengers and 14 columns in the training data; 4,277 passengers in the test data. Twelve columns each have about 2% of values missing. There are no duplicate rows.
- **Details:** see the [data dictionary](./data_dictionary.md).

## 4. Methodology

### 4.1 Exploratory data analysis
Each variable was examined alone, then against the target, then in combination. The target is balanced (50.4%). Cryosleep, spending, home planet, destination, cabin deck and side, and group size all shift the rate. Nobody in cryosleep spent anything. Three hypotheses were tested and all were supported.

### 4.2 Cleaning and preprocessing
True/false columns are converted to 1/0. Gaps are filled by rule where the value is known (cryosleep means zero spending; spending means not in cryosleep), and otherwise with the median or most common value learned from training data only. Outliers are genuine and are kept.

### 4.3 Feature engineering
Group size from the passenger id; deck, cabin number and side from the cabin; total spending and a no-spending flag; log versions of the spending columns. These raised gradient boosting from 79.0% to 81.0%.

### 4.4 Modeling and validation
Logistic regression, random forest and gradient boosting were compared with 5-fold stratified cross-validation on 80% of the data. The two tree models were tuned with a grid search. The remaining 20% was held out and used once.

## 5. Results

| Model | Cross-validated accuracy |
|---|---|
| Baseline (most common class) | 50.4% |
| Logistic regression | 77.3% |
| Random forest | 80.1% |
| Random forest (tuned) | 80.5% |
| Gradient boosting | 81.0% |
| **Gradient boosting (tuned)** | **81.1%** |

- **Held-out result:** 81.4% accuracy on 1,739 held-out passengers.
- **Success criterion:** Met, both in cross-validation (81.1%) and on the held-out set (81.4%).

**Key findings**

- **Cryosleep is the strongest single signal:** 81.8% of passengers in cryosleep were transported against 32.9% of those awake.
- **Spending matters:** passengers who spent nothing were transported 78.6% of the time, against 29.9% of those who spent something.
- **Home planet interacts with cryosleep:** 98.9% of Europa passengers in cryosleep were transported, against 65.6% from Earth.
- **Cabin location matters:** rates differ by deck and by side of the ship.
- **The model is weakest for Earth passengers:** 73.4% accuracy, against 93.2% for Europa.

**Figures to include** (all in the notebook): the target distribution, the main bivariate charts from Step 3.3, the correlation heatmap, the held-out evaluation chart from Step 7.4 and the feature importance chart from Step 8.

## 6. Discussion and limitations

- **What the results mean:** The ship's records predict who was transported about 31 points better than guessing. The held-out score matches cross-validation, so the estimate is reliable. Passengers from Earth are the hardest to predict.

**Limitations**

- Synthetic data: the patterns do not describe real people.
- About 2% of values in most columns were filled in.
- Cryosleep and spending overlap, so their importances cannot be cleanly separated.
- Association, not cause.

## 7. Conclusion and next steps

- **Answer to the question:** Passengers who were in cryosleep, spent little or nothing, and were berthed on certain decks were most likely to be transported.

**Recommendations**

- Use the tuned gradient boosting model as the final model.
- Treat predictions for Earth passengers with more caution.

**Next steps**

- Build features from travel groups and shared surnames.
- Investigate why Earth passengers are harder to predict.

## 8. References

- Kaggle 'Spaceship Titanic' competition (synthetic data). <https://www.kaggle.com/competitions/spaceship-titanic>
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
