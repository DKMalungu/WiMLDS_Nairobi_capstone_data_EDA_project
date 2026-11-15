# Data Dictionary: House Prices: Advanced Regression Techniques

## Source

- **Origin:** Kaggle 'House Prices - Advanced Regression Techniques' competition, based on the Ames Housing dataset compiled by Dean De Cock.
- **Link:** <https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques>
- **Licence:** provided under the Kaggle competition rules. Check the competition's Rules page before sharing the data elsewhere.
- **Downloaded:** _TODO: date_

## Files

| File | Rows | Columns | Description |
|---|---|---|---|
| `data/raw/train.csv` | 1460 | 81 | Training data, including the target `SalePrice`. |
| `data/raw/test.csv` | 1459 | 80 | Test data, without the target. |
| `data/raw/sample_submission.csv` | | | Example of the submission format. |

## Columns

Types and missing counts are taken from `data/raw/train.csv`.

> **Note on missing values:** for many columns (for example `Alley`, `PoolQC`, `Fence`, `FireplaceQu` and the garage and basement columns) the value `NA` means the house **does not have that feature**, not that the value is unknown. These are read in as missing values. The full list of category codes is in [`data/data_description.txt`](../data/data_description.txt).

| Column | Role | Type | Meaning | Missing in train |
|---|---|---|---|---|
| `Id` | ID | Integer | Unique identifier for each house sale. | 0 |
| `MSSubClass` | Feature | Integer | Identifies the type of dwelling involved in the sale. | 0 |
| `MSZoning` | Feature | Text | Identifies the general zoning classification of the sale. | 0 |
| `LotFrontage` | Feature | Decimal | Linear feet of street connected to property | 259 (17.7%) |
| `LotArea` | Feature | Integer | Lot size in square feet | 0 |
| `Street` | Feature | Text | Type of road access to property | 0 |
| `Alley` | Feature | Text | Type of alley access to property | 1369 (93.8%) |
| `LotShape` | Feature | Text | General shape of property | 0 |
| `LandContour` | Feature | Text | Flatness of the property | 0 |
| `Utilities` | Feature | Text | Type of utilities available | 0 |
| `LotConfig` | Feature | Text | Lot configuration | 0 |
| `LandSlope` | Feature | Text | Slope of property | 0 |
| `Neighborhood` | Feature | Text | Physical locations within Ames city limits | 0 |
| `Condition1` | Feature | Text | Proximity to various conditions | 0 |
| `Condition2` | Feature | Text | Proximity to various conditions (if more than one is present) | 0 |
| `BldgType` | Feature | Text | Type of dwelling | 0 |
| `HouseStyle` | Feature | Text | Style of dwelling | 0 |
| `OverallQual` | Feature | Integer | Rates the overall material and finish of the house | 0 |
| `OverallCond` | Feature | Integer | Rates the overall condition of the house | 0 |
| `YearBuilt` | Feature | Integer | Original construction date | 0 |
| `YearRemodAdd` | Feature | Integer | Remodel date (same as construction date if no remodeling or additions) | 0 |
| `RoofStyle` | Feature | Text | Type of roof | 0 |
| `RoofMatl` | Feature | Text | Roof material | 0 |
| `Exterior1st` | Feature | Text | Exterior covering on house | 0 |
| `Exterior2nd` | Feature | Text | Exterior covering on house (if more than one material) | 0 |
| `MasVnrType` | Feature | Text | Masonry veneer type | 872 (59.7%) |
| `MasVnrArea` | Feature | Decimal | Masonry veneer area in square feet | 8 (0.5%) |
| `ExterQual` | Feature | Text | Evaluates the quality of the material on the exterior | 0 |
| `ExterCond` | Feature | Text | Evaluates the present condition of the material on the exterior | 0 |
| `Foundation` | Feature | Text | Type of foundation | 0 |
| `BsmtQual` | Feature | Text | Evaluates the height of the basement | 37 (2.5%) |
| `BsmtCond` | Feature | Text | Evaluates the general condition of the basement | 37 (2.5%) |
| `BsmtExposure` | Feature | Text | Refers to walkout or garden level walls | 38 (2.6%) |
| `BsmtFinType1` | Feature | Text | Rating of basement finished area | 37 (2.5%) |
| `BsmtFinSF1` | Feature | Integer | Type 1 finished square feet | 0 |
| `BsmtFinType2` | Feature | Text | Rating of basement finished area (if multiple types) | 38 (2.6%) |
| `BsmtFinSF2` | Feature | Integer | Type 2 finished square feet | 0 |
| `BsmtUnfSF` | Feature | Integer | Unfinished square feet of basement area | 0 |
| `TotalBsmtSF` | Feature | Integer | Total square feet of basement area | 0 |
| `Heating` | Feature | Text | Type of heating | 0 |
| `HeatingQC` | Feature | Text | Heating quality and condition | 0 |
| `CentralAir` | Feature | Text | Central air conditioning | 0 |
| `Electrical` | Feature | Text | Electrical system | 1 (0.1%) |
| `1stFlrSF` | Feature | Integer | First Floor square feet | 0 |
| `2ndFlrSF` | Feature | Integer | Second floor square feet | 0 |
| `LowQualFinSF` | Feature | Integer | Low quality finished square feet (all floors) | 0 |
| `GrLivArea` | Feature | Integer | Above grade (ground) living area square feet | 0 |
| `BsmtFullBath` | Feature | Integer | Basement full bathrooms | 0 |
| `BsmtHalfBath` | Feature | Integer | Basement half bathrooms | 0 |
| `FullBath` | Feature | Integer | Full bathrooms above grade | 0 |
| `HalfBath` | Feature | Integer | Half baths above grade | 0 |
| `BedroomAbvGr` | Feature | Integer | Bedrooms above grade (does NOT include basement bedrooms) | 0 |
| `KitchenAbvGr` | Feature | Integer | Kitchens above grade | 0 |
| `KitchenQual` | Feature | Text | Kitchen quality | 0 |
| `TotRmsAbvGrd` | Feature | Integer | Total rooms above grade (does not include bathrooms) | 0 |
| `Functional` | Feature | Text | Home functionality (Assume typical unless deductions are warranted) | 0 |
| `Fireplaces` | Feature | Integer | Number of fireplaces | 0 |
| `FireplaceQu` | Feature | Text | Fireplace quality | 690 (47.3%) |
| `GarageType` | Feature | Text | Garage location | 81 (5.5%) |
| `GarageYrBlt` | Feature | Decimal | Year garage was built | 81 (5.5%) |
| `GarageFinish` | Feature | Text | Interior finish of the garage | 81 (5.5%) |
| `GarageCars` | Feature | Integer | Size of garage in car capacity | 0 |
| `GarageArea` | Feature | Integer | Size of garage in square feet | 0 |
| `GarageQual` | Feature | Text | Garage quality | 81 (5.5%) |
| `GarageCond` | Feature | Text | Garage condition | 81 (5.5%) |
| `PavedDrive` | Feature | Text | Paved driveway | 0 |
| `WoodDeckSF` | Feature | Integer | Wood deck area in square feet | 0 |
| `OpenPorchSF` | Feature | Integer | Open porch area in square feet | 0 |
| `EnclosedPorch` | Feature | Integer | Enclosed porch area in square feet | 0 |
| `3SsnPorch` | Feature | Integer | Three season porch area in square feet | 0 |
| `ScreenPorch` | Feature | Integer | Screen porch area in square feet | 0 |
| `PoolArea` | Feature | Integer | Pool area in square feet | 0 |
| `PoolQC` | Feature | Text | Pool quality | 1453 (99.5%) |
| `Fence` | Feature | Text | Fence quality | 1179 (80.8%) |
| `MiscFeature` | Feature | Text | Miscellaneous feature not covered in other categories | 1406 (96.3%) |
| `MiscVal` | Feature | Integer | $Value of miscellaneous feature | 0 |
| `MoSold` | Feature | Integer | Month Sold (MM) | 0 |
| `YrSold` | Feature | Integer | Year Sold (YYYY) | 0 |
| `SaleType` | Feature | Text | Type of sale | 0 |
| `SaleCondition` | Feature | Text | Condition of sale | 0 |
| `SalePrice` | Target | Integer | Sale price of the property in dollars. | 0 |
