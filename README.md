# Store demand forecasting

This project predicts weekly sales for each department across 50 retail stores over a 13-week period. It was built on Databricks and covers the entire process, from importing and cleaning raw CSV files to feature engineering, training and evaluating two machine learning models, and presenting the results through an interactive dashboard.

## The data

The dataset consists of three CSV files covering 156 weeks of historical data, from 1 January 2022 to 21 December 2024, with each weekly reporting period dated on a Saturday.

| File | Rows | One row is | What's in it |
|---|---|---|---|
| `sales.csv` | 156,000 | one department in one store for one week | weekly sales, holiday flag |
| `features.csv` | 7,800 | one store for one week | temperature, fuel price, five markdowns, CPI, unemployment, holiday name, season |
| `stores.csv` | 50 | one store | store type (A, B or C), size, region |

There are 20 departments per store, which gives 1,000 store and department combinations.

## How it works

### Bronze

`notebooks/bronze/bronze_store.py`

Reads the three CSV files as text and saves each one as a Delta table, with the load time and source file name added.

### Silver

`notebooks/silver/silver_clean.py`

Assigns appropriate data types, standardises column names and removes duplicate records based on unique keys. Data quality checks are then carried out to validate row counts, date ranges and missing values.

### Gold

`notebooks/gold/gold_features.py`

Combines the three tables into a single dataset with one record per store, department and week, and extends the calendar by 13 weeks for future forecasting.

The following features are then generated:
- Historical sales from 13, 26 and 52 weeks earlier.
- Four-week and 13-week rolling sales averages.
- Thirteen-week rolling standard deviation to capture sales variability.
- Calendar features, including holidays, season, month and week of year.

The lag features and rolling calculations use sales data from at least 13 weeks before the target week. This ensures that predictions rely only on historical sales information available at the time of forecasting, preventing data leakage.

### Training

`notebooks/model/model_train.py`

Splits the historical data chronologically into training, validation and test sets. The LightGBM and CatBoost models are trained and evaluated, with their parameters and performance metrics tracked using MLflow. Both models are registered in Unity Catalog, with CatBoost assigned the `champion` alias based on its superior forecasting performance and LightGBM retained as the `challenger`.

### Forecasting

`notebooks/model/store_forecast.py`

Loads the registered `champion` model and generates weekly sales forecasts for the 13-week period from 28 December 2024 to 22 March 2025. The resulting 13,000 forecast records are saved to `store_demand.store_gold.forecast_13_wks`.

The markdown, temperature, fuel price, CPI and unemployment columns are kept in Silver but are not used by the models because their future values are unavailable at the time of forecasting.

## How the models were tested

| Split | Dates | Weeks |
|---|---|---|
| Training | 1 January 2022 to 22 June 2024 | 130 |
| Validation | 29 June 2024 to 21 September 2024 | 13 |
| Test | 28 September 2024 to 21 December 2024 | 13 |

The validation period is used to determine the optimal number of trees for each model through early stopping. Both models are then retrained on the combined training and validation datasets before their performance is evaluated on the unseen test period.

Model performance is primarily assessed using Weighted Mean Absolute Error (WMAE), which measures the average forecasting error while giving holiday weeks five times more weight than ordinary weeks. Lower WMAE values indicate better forecasting performance.

A seasonal naïve baseline is established for comparison, using sales from 52 weeks earlier as the prediction. This provides a simple benchmark against which the performance of both machine learning models can be measured.

## Results

| Model | WMAE | Improvement on baseline |
|---|---|---|
| Baseline | 49,694.91 | |
| LightGBM | 37,187.08 | 25.2% |
| CatBoost | 36,947.35 | 25.7% |

CatBoost marginally outperformed LightGBM during model evaluation and was selected to generate the 13-week sales forecast.

## Dashboard

The dashboard `docs/Sales Dashboard.lvdash.json` comprises:

- The EDA page which shows historical sales trends across seasons, holidays, regions and stores, alongside a correlation heatmap showing relationships between numerical features
- The Forecast page which presents model performance comparisons, feature importance and projected sales for the next 13 weeks.
- The Global Filters page filters by date, store, store type and department

## Forecasting Analysis
The analysis document, `docs/Store Demand Forecasting Analysis` provides a detailed breakdown of the dashboard visualisations, highlights key findings from historical sales and forecast results, and presents recommendations based on the observed demand patterns and model performance. 

## Getting Started
To reproduce the project in Databricks, follow these steps:

1. Create a catalog named store_demand with three schemas: store_bronze, store_silver and store_gold.
2. Create a volume named stage_load within the Bronze schema.
3. Upload the three source files (sales.csv, features.csv and stores.csv) to the volume.
4. Execute the notebooks in the following order:
   - Bronze — Raw Data Ingestion
   - Silver — Data Cleaning and Validation
   - Gold — Feature Engineering
   - Model Training and Evaluation
   - Sales Forecasting
5. Import the dashboard file into Databricks, connect it to a SQL warehouse and refresh the datasets to explore the results.

## Tools

Databricks, PySpark, SQL, Delta Lake, Unity Catalog, MLflow, LightGBM, CatBoost, pandas.
