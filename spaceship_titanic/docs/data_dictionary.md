# Data Dictionary: Spaceship Titanic

## Source

- **Origin:** Kaggle 'Spaceship Titanic' competition (synthetic data).
- **Link:** <https://www.kaggle.com/competitions/spaceship-titanic>
- **Licence:** provided under the Kaggle competition rules. Check the competition's Rules page before sharing the data elsewhere.
- **Downloaded:** _TODO: date_

## Files

| File | Rows | Columns | Description |
|---|---|---|---|
| `data/raw/train.csv` | 8693 | 14 | Training data, including the target `Transported`. |
| `data/raw/test.csv` | 4277 | 13 | Test data, without the target. |
| `data/raw/sample_submission.csv` | | | Example of the submission format. |

## Columns

Types and missing counts are taken from `data/raw/train.csv`.

| Column | Role | Type | Meaning | Missing in train |
|---|---|---|---|---|
| `PassengerId` | ID | Text | Unique id in the form `gggg_pp`: `gggg` is the travel group and `pp` the passenger's number within it. | 0 |
| `HomePlanet` | Feature | Text | Planet the passenger departed from, typically their planet of permanent residence. | 201 (2.3%) |
| `CryoSleep` | Feature | Text | Whether the passenger chose suspended animation for the voyage. Passengers in cryosleep are confined to their cabins. | 217 (2.5%) |
| `Cabin` | Feature | Text | Cabin in the form `deck/num/side`, where side is P (Port) or S (Starboard). | 199 (2.3%) |
| `Destination` | Feature | Text | Planet the passenger will debark to. | 182 (2.1%) |
| `Age` | Feature | Decimal | Age of the passenger. | 179 (2.1%) |
| `VIP` | Feature | Text | Whether the passenger paid for special VIP service. | 203 (2.3%) |
| `RoomService` | Feature | Decimal | Amount billed for room service. | 181 (2.1%) |
| `FoodCourt` | Feature | Decimal | Amount billed at the food court. | 183 (2.1%) |
| `ShoppingMall` | Feature | Decimal | Amount billed at the shopping mall. | 208 (2.4%) |
| `Spa` | Feature | Decimal | Amount billed at the spa. | 183 (2.1%) |
| `VRDeck` | Feature | Decimal | Amount billed at the VR deck. | 188 (2.2%) |
| `Name` | Feature | Text | First and last name of the passenger. | 200 (2.3%) |
| `Transported` | Target | True/False | Whether the passenger was transported to another dimension. | 0 |
