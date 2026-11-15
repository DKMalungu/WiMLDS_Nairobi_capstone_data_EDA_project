# Data Dictionary: Titanic: Machine Learning from Disaster

## Source

- **Origin:** Kaggle 'Titanic - Machine Learning from Disaster' competition.
- **Link:** <https://www.kaggle.com/competitions/titanic>
- **Licence:** provided under the Kaggle competition rules. Check the competition's Rules page before sharing the data elsewhere.
- **Downloaded:** _TODO: date_

## Files

| File | Rows | Columns | Description |
|---|---|---|---|
| `data/raw/train.csv` | 891 | 12 | Training data, including the target `Survived`. |
| `data/raw/test.csv` | 418 | 11 | Test data, without the target. |
| `data/raw/gender_submission.csv` | | | Example of the submission format. |

## Columns

Types and missing counts are taken from `data/raw/train.csv`.

| Column | Role | Type | Meaning | Missing in train |
|---|---|---|---|---|
| `PassengerId` | ID | Integer | Unique identifier for each passenger. | 0 |
| `Survived` | Target | Integer | Whether the passenger survived (0 = No, 1 = Yes). | 0 |
| `Pclass` | Feature | Integer | Ticket class (1 = 1st, 2 = 2nd, 3 = 3rd); a proxy for socio-economic status. | 0 |
| `Name` | Feature | Text | Passenger name, including title. | 0 |
| `Sex` | Feature | Text | Sex of the passenger. | 0 |
| `Age` | Feature | Decimal | Age in years (fractional if under 1; estimated ages end in .5). | 177 (19.9%) |
| `SibSp` | Feature | Integer | Number of siblings or spouses aboard. | 0 |
| `Parch` | Feature | Integer | Number of parents or children aboard. | 0 |
| `Ticket` | Feature | Text | Ticket number. | 0 |
| `Fare` | Feature | Decimal | Passenger fare. | 0 |
| `Cabin` | Feature | Text | Cabin number. | 687 (77.1%) |
| `Embarked` | Feature | Text | Port of embarkation (C = Cherbourg, Q = Queenstown, S = Southampton). | 2 (0.2%) |
