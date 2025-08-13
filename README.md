# Housing Prices Prediction

Predict housing sale prices using machine learning models and feature engineering.

## Dataset
- **Train:** 1460 rows × 81 columns (79 features, target, ID)
- **Test:** 1459 rows × 80 columns (79 features, ID)
- **Target:** SalePrice
- **Features:** mix of numeric and categorical
- Missing values present in multiple columns

## Methods
- EDA and plots
- Preprocessing:
  - Remove columns with too many missing values
  - Impute missing values (mean for numeric, mode for categorical)
  - Binning for skewed/outlier numeric columns
  - Log transform target and skewed numeric features
- Models:
  - RandomForestRegressor
  - XGBRegressor
  - LGBMRegressor
  - CatBoostRegressor
  - GradientBoostingRegressor
- Tuning:
  - Hyperparameter optimization
- Evaluation:
  - RMSE (Root Mean Squared Error)

