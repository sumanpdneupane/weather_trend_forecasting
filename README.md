# Weather Trend Forecasting

## PM Accelerator Tech Assessment

This project was completed as part of the PM Accelerator Tech Assessment. The objective of the 
project is to analyze global weather data, clean and preprocess the dataset, perform exploratory 
data analysis, build forecasting models, and complete advanced weather-related analyses using 
machine learning and statistical techniques.

The project is divided into two major sections:

1. **Basic Assessment**
2. **Advanced Assessment**

Both the Basic and Advanced Assessment reports are included in this README file so that the 
complete project methodology, analysis, results, and conclusions can be reviewed in one place.

---

## PM Accelerator Mission

PM Accelerator’s mission is to break down financial barriers and achieve educational fairness.

Through PMA Kids, PM Accelerator supports free Product Management education for teenagers from 
underserved families and aims to empower students for better future opportunities.

---

## Project Objective

The main objective of this project is to perform weather trend forecasting using historical 
and current weather data from the Global Weather Repository dataset.

The project focuses on:

* Cleaning and preprocessing weather data
* Handling missing values, duplicates, and outliers
* Normalizing selected numerical features
* Performing exploratory data analysis
* Identifying weather trends and patterns
* Building a basic forecasting model
* Comparing multiple advanced forecasting models
* Creating ensemble forecasting models
* Detecting weather anomalies
* Analyzing climate patterns
* Studying the relationship between weather and air quality
* Performing feature importance analysis
* Exploring spatial and geographical weather patterns

---

## Assessment Coverage

This README contains the full explanation of both the Basic and Advanced Assessment requirements.

### Basic Assessment Coverage

| Requirement                                            | Completed |
| ------------------------------------------------------ | --------- |
| Data cleaning and preprocessing                        | Yes       |
| Missing value handling                                 | Yes       |
| Duplicate checking                                     | Yes       |
| Outlier analysis                                       | Yes       |
| Feature normalization                                  | Yes       |
| Exploratory Data Analysis                              | Yes       |
| Temperature visualizations                             | Yes       |
| Precipitation visualizations                           | Yes       |
| Correlation and trend analysis                         | Yes       |
| Basic forecasting model                                | Yes       |
| Model evaluation using metrics                         | Yes       |
| Use of `last_updated` feature for time-series analysis | Yes       |

### Advanced Assessment Coverage

| Requirement                            | Completed |
| -------------------------------------- | --------- |
| Advanced EDA                           | Yes       |
| Anomaly detection and outlier analysis | Yes       |
| Multiple forecasting models            | Yes       |
| Model comparison                       | Yes       |
| Ensemble forecasting                   | Yes       |
| Climate analysis                       | Yes       |
| Environmental impact analysis          | Yes       |
| Feature importance analysis            | Yes       |
| Spatial analysis                       | Yes       |
| Geographical pattern analysis          | Yes       |

---

## Project Structure

The project is organized into Basic and Advanced folders so that the work remains clean, 
readable, and easy to evaluate.

```text
weather_forecasting/
│
├── data/
│   └── GlobalWeatherRepository.csv
│
├── basic/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_eda.ipynb
│   ├── 03_forecasting.ipynb
│   └── outputs/
│       ├── cleaned_weather.csv
│       ├── predictions.csv
│       ├── figures/
│       └── tables/
│
├── advanced/
│   ├── 01_advanced_eda_anomaly_detection.ipynb
│   ├── 02_multiple_forecasting_models.ipynb
│   ├── 03_ensemble_forecasting.ipynb
│   ├── 04_unique_analyses.ipynb
│   └── outputs/
│       ├── figures/
│       └── tables/
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

## Notebooks Overview

| Notebook | What it contains |
|---|---|
| [`basic/01_data_cleaning.ipynb`](basic/01_data_cleaning.ipynb) | Dataset loading, missing value checks, duplicate handling, outlier analysis, time feature creation, and normalization of selected columns. |
| [`basic/02_eda.ipynb`](basic/02_eda.ipynb) | Basic exploratory data analysis using temperature, precipitation, country-level patterns, hourly trends, monthly trends, and correlation analysis. |
| [`basic/03_forecasting.ipynb`](basic/03_forecasting.ipynb) | Basic Linear Regression forecasting model using time-series features created from `last_updated`, with model evaluation using MAE, RMSE, and R² Score. |
| [`advanced/01_advanced_eda_anomaly_detection.ipynb`](advanced/01_advanced_eda_anomaly_detection.ipynb) | Advanced EDA and anomaly detection using Isolation Forest to identify unusual weather records. |
| [`advanced/02_multiple_forecasting_models.ipynb`](advanced/02_multiple_forecasting_models.ipynb) | Multiple forecasting models built and compared using MAE, RMSE, and R² Score. |
| [`advanced/03_ensemble_forecasting.ipynb`](advanced/03_ensemble_forecasting.ipynb) | Simple average ensemble and validation-weighted ensemble forecasting models to improve prediction performance. |
| [`advanced/04_unique_analyses.ipynb`](advanced/04_unique_analyses.ipynb) | Climate analysis, environmental impact analysis, feature importance analysis, spatial analysis, and geographical weather pattern analysis. |
---

## Technologies Used

The project was implemented using Python and common data science libraries.

| Tool / Library   | Purpose                                                                                        |
| ---------------- | ---------------------------------------------------------------------------------------------- |
| Python           | Main programming language                                                                      |
| Pandas           | Data loading, cleaning, aggregation, and analysis                                              |
| NumPy            | Numerical operations                                                                           |
| Matplotlib       | Data visualization                                                                             |
| Seaborn          | Statistical visualization                                                                      |
| Scikit-learn     | Preprocessing, forecasting models, anomaly detection, <br/>model evaluation, and feature importance |
| XGBoost          | Advanced forecasting model                                                                     |
| LightGBM         | Advanced forecasting model                                                                     |
| Jupyter Notebook | Development and analysis environment                                                           |

---

## Evaluation Metrics

The forecasting models were evaluated using the following metrics:

| Metric   | Meaning                                                                                          |
| -------- | ------------------------------------------------------------------------------------------------ |
| MAE      | Mean Absolute Error measures the average absolute difference <br/>between actual and predicted values |
| RMSE     | Root Mean Squared Error gives higher penalty to larger prediction errors                         |
| R² Score | Measures how well the model explains variation in the target variable                            |

Lower MAE and RMSE values indicate better prediction accuracy. A higher R² Score indicates better model performance.

---

## Target Variable

The main forecasting target used in this project is:

```text
avg_temperature_celsius
```

This represents the daily average temperature calculated from the original weather records.

---

## Time-Series Feature

The `last_updated` column was used as the main time-based feature. It was converted into a 
datetime format and used to create daily weather trends, time-based features, lag features, 
and rolling average features.

This ensured that the forecasting work followed a proper time-series structure instead 
of treating the data as random independent rows.

---

# Dataset Description

## Dataset Used

The dataset used in this project is the **Global Weather Repository** dataset.

The dataset contains weather-related information from different countries, locations, 
and geographical coordinates. It includes temperature, precipitation, humidity, wind,
atmospheric pressure, cloud cover, UV index, visibility, air quality indicators, and
time-based information.

The dataset was used for both Basic and Advanced Assessment tasks.

---

## Dataset Size

The original dataset contains:

| Item          |   Value |
| ------------- | ------: |
| Total rows    | 148,125 |
| Total columns |      41 |

Each row represents a weather record for a specific location and timestamp.

---

## Important Columns in the Dataset

The dataset contains several types of features. These features were grouped into 
different categories for easier analysis.

### 1. Location-Based Columns

These columns provide geographical and location information.

| Column          | Description                          |
| --------------- | ------------------------------------ |
| `country`       | Country name                         |
| `location_name` | Name of the city/location            |
| `latitude`      | Latitude coordinate of the location  |
| `longitude`     | Longitude coordinate of the location |
| `timezone`      | Timezone of the location             |

These columns were mainly used for spatial analysis, geographical pattern analysis, 
country-level comparisons, and climate-zone analysis.

---

### 2. Time-Based Columns

| Column               | Description                                        |
| -------------------- | -------------------------------------------------- |
| `last_updated`       | Timestamp when the weather record was last updated |
| `last_updated_epoch` | Unix timestamp version of the update time          |

The `last_updated` column was one of the most important columns in the project because it 
was used to create a proper time-series structure.

It was converted into datetime format and used to generate:

* Date
* Year
* Month
* Day
* Hour
* Weekday
* Day of week
* Day of year
* Daily weather trends
* Lag features
* Rolling average features

This helped convert the raw weather records into a structured time-series dataset suitable 
for forecasting.

---

### 3. Weather Condition Columns

| Column                   | Description                            |
| ------------------------ | -------------------------------------- |
| `temperature_celsius`    | Temperature in Celsius                 |
| `temperature_fahrenheit` | Temperature in Fahrenheit              |
| `condition_text`         | Weather condition description          |
| `wind_mph`               | Wind speed in miles per hour           |
| `wind_kph`               | Wind speed in kilometers per hour      |
| `wind_degree`            | Wind direction in degrees              |
| `wind_direction`         | Wind direction as text                 |
| `pressure_mb`            | Atmospheric pressure in millibars      |
| `pressure_in`            | Atmospheric pressure in inches         |
| `precip_mm`              | Precipitation in millimeters           |
| `precip_in`              | Precipitation in inches                |
| `humidity`               | Humidity percentage                    |
| `cloud`                  | Cloud cover percentage                 |
| `feels_like_celsius`     | Feels-like temperature in Celsius      |
| `feels_like_fahrenheit`  | Feels-like temperature in Fahrenheit   |
| `visibility_km`          | Visibility in kilometers               |
| `visibility_miles`       | Visibility in miles                    |
| `uv_index`               | UV index                               |
| `gust_mph`               | Wind gust speed in miles per hour      |
| `gust_kph`               | Wind gust speed in kilometers per hour |

The main weather features used in this project were:

```text
temperature_celsius
precip_mm
humidity
wind_kph
pressure_mb
cloud
uv_index
```

These columns were used for cleaning, exploratory data analysis, forecasting, anomaly 
detection, environmental analysis, and feature importance analysis.

---

### 4. Air Quality Columns

The dataset also contains air quality indicators.

| Column                         | Description                |
| ------------------------------ | -------------------------- |
| `air_quality_Carbon_Monoxide`  | Carbon monoxide level      |
| `air_quality_Ozone`            | Ozone level                |
| `air_quality_Nitrogen_dioxide` | Nitrogen dioxide level     |
| `air_quality_Sulphur_dioxide`  | Sulphur dioxide level      |
| `air_quality_PM2.5`            | Fine particulate matter    |
| `air_quality_PM10`             | Coarse particulate matter  |
| `air_quality_us-epa-index`     | US EPA air quality index   |
| `air_quality_gb-defra-index`   | UK DEFRA air quality index |

These columns were used in the Advanced Assessment for environmental impact analysis.

The goal was to understand how air quality indicators relate to weather parameters 
such as humidity, temperature, wind speed, precipitation, pressure, cloud cover, and UV index.

---

## Dataset Consistency Note

Country names and location names were retained as provided in the original dataset.

For example, if the dataset contains country names such as:

```text
Saudi Arabien
Letonia
```

they were not manually changed in the analysis. This was done to preserve consistency 
between the original dataset, generated tables, charts, and final summaries.

---

# Overall Project Methodology

The project followed a structured data science workflow.

The complete workflow was divided into the following stages:

```text
1. Data loading
2. Data cleaning and preprocessing
3. Exploratory Data Analysis
4. Basic forecasting model
5. Advanced anomaly detection
6. Multiple forecasting models
7. Ensemble forecasting
8. Unique advanced analyses
9. Result interpretation
10. Final reporting
```

---

## Methodology Overview

| Stage               | Description                                                                              |
| ------------------- | ---------------------------------------------------------------------------------------- |
| Data Loading        | Loaded the Global Weather Repository dataset using Pandas                                |
| Data Cleaning       | Checked missing values, duplicates, data types, and outliers                             |
| Feature Engineering | Created time-based, lag, rolling, climate-zone, and regional features                    |
| Normalization       | Applied Min-Max scaling to selected numerical weather features                           |
| Basic EDA           | Explored weather trends, distributions, patterns, and correlations                       |
| Basic Forecasting   | Built a Linear Regression model for daily average temperature forecasting                |
| Advanced EDA        | Used Isolation Forest to detect unusual weather records                                  |
| Multiple Models     | Compared several regression models for forecasting                                       |
| Ensemble Modeling   | Combined top models using simple average and validation-weighted ensemble methods        |
| Unique Analyses     | Performed climate, environmental, feature importance, spatial, and geographical analysis |
| Evaluation          | Used MAE, RMSE, and R² Score for model evaluation                                        |
| Reporting           | Combined Basic and Advanced Assessment explanations in this README                       |

---

# Data Cleaning and Preprocessing Methodology

## 1. Loading the Dataset

The dataset was loaded using Pandas.

```python
df = pd.read_csv("../data/GlobalWeatherRepository.csv")
```

After loading the dataset, the shape of the data was checked to understand the number of rows and columns.

```python
df.shape
```

The dataset contained 148,125 rows and 41 columns.

---

## 2. Data Type Conversion

The `last_updated` column was originally stored as an object/string type.

It was converted into datetime format using:

```python
df["last_updated"] = pd.to_datetime(df["last_updated"])
```

This conversion was important because the forecasting task required time-series analysis.

After conversion, the `last_updated` column was used to create additional time-based features.

---

## 3. Time-Based Feature Engineering

The following features were created from `last_updated`:

```python
df["year"] = df["last_updated"].dt.year
df["month"] = df["last_updated"].dt.month
df["day"] = df["last_updated"].dt.day
df["hour"] = df["last_updated"].dt.hour
df["weekday"] = df["last_updated"].dt.day_name()
```

These features helped in understanding temporal weather patterns such as:

* Monthly temperature variation
* Hourly temperature behavior
* Daily weather trends
* Time-series forecasting structure

---

## 4. Missing Value Handling

Missing values were checked using:

```python
df.isnull().sum()
```

No missing values were found in the dataset.

Because the dataset did not contain missing values, no imputation method was required.

However, the missing value check was still important because it verified the completeness 
of the dataset before analysis and modeling.

---

## 5. Duplicate Handling

Duplicate rows were checked using:

```python
df.duplicated().sum()
```

If duplicate rows were found, they were removed to avoid repeated records influencing the 
analysis.

Duplicate checking was necessary because duplicate records can distort:

* Summary statistics
* Visualizations
* Correlation values
* Model training results
* Forecasting performance

---

## 6. Outlier Analysis

Outliers were analyzed using the Interquartile Range method.

The following columns were checked for outliers:

```text
temperature_celsius
precip_mm
humidity
wind_kph
pressure_mb
```

The outlier detection method used the following logic:

```text
IQR = Q3 - Q1
Lower Bound = Q1 - 1.5 * IQR
Upper Bound = Q3 + 1.5 * IQR
```

The outlier counts were:

| Feature               | Outlier Count |
| --------------------- | ------------: |
| `temperature_celsius` |         2,646 |
| `precip_mm`           |        29,903 |
| `humidity`            |             0 |
| `wind_kph`            |         2,489 |
| `pressure_mb`         |         4,200 |

The outliers were not removed because weather data naturally contains extreme values.

For example:

* Very high precipitation may represent heavy rainfall.
* Very low or high temperature may represent real climate conditions.
* High wind speed may represent stormy weather.
* Unusual pressure values may indicate meaningful atmospheric patterns.

Therefore, these outliers were treated as meaningful weather extremes rather than errors.

---

## 7. Normalization

Selected numerical weather features were normalized using Min-Max Scaling.

The columns normalized were:

```text
temperature_celsius
precip_mm
humidity
wind_kph
pressure_mb
cloud
uv_index
```

Min-Max Scaling converts values into a range between 0 and 1.

The formula is:

```text
scaled value = (value - minimum value) / (maximum value - minimum value)
```

This helped make numerical columns comparable on a similar scale.

The following new scaled columns were created:

```text
temperature_celsius_scaled
precip_mm_scaled
humidity_scaled
wind_kph_scaled
pressure_mb_scaled
cloud_scaled
uv_index_scaled
```

The cleaned dataset was saved as:

```text
basic/outputs/cleaned_weather.csv
```

---

# Forecasting Dataset Preparation

For forecasting, the original row-level weather records were converted into a daily 
time-series dataset.

The `last_updated` column was used to extract the date.

```python
df["date"] = df["last_updated"].dt.date
df["date"] = pd.to_datetime(df["date"])
```

Then, weather records were aggregated by date.

```python
daily_weather = (
    df.groupby("date")
      .agg(
          avg_temperature_celsius=("temperature_celsius", "mean"),
          avg_precip_mm=("precip_mm", "mean"),
          avg_humidity=("humidity", "mean"),
          avg_wind_kph=("wind_kph", "mean"),
          avg_pressure_mb=("pressure_mb", "mean"),
          avg_cloud=("cloud", "mean"),
          avg_uv_index=("uv_index", "mean")
      )
      .reset_index()
)
```

This created one record per day.

The target variable for forecasting was:

```text
avg_temperature_celsius
```

---

## Forecasting Time Range

The daily time-series dataset covered the following date range:

| Item       | Value      |
| ---------- | ---------- |
| Start date | 2024-05-16 |
| End date   | 2026-06-18 |
| Total days | 763        |

---

## Time-Series Features Used for Forecasting

The following time-based features were created:

```text
year
month
day
day_of_week
day_of_year
```

These features help the model understand calendar-based weather patterns.

---

## Lag Features

Lag features were created using previous temperature values.

```text
temp_lag_1
temp_lag_3
temp_lag_7
```

These features represent:

| Feature      | Meaning                            |
| ------------ | ---------------------------------- |
| `temp_lag_1` | Temperature from the previous day  |
| `temp_lag_3` | Temperature from three days before |
| `temp_lag_7` | Temperature from seven days before |

Lag features are useful because weather conditions often depend on previous 
weather conditions.

---

## Rolling Average Features

Rolling average features were also created using only past values.

```text
temp_rolling_mean_3
temp_rolling_mean_7
```

These features represent:

| Feature               | Meaning                                    |
| --------------------- | ------------------------------------------ |
| `temp_rolling_mean_3` | Average temperature of the previous 3 days |
| `temp_rolling_mean_7` | Average temperature of the previous 7 days |

The rolling averages were shifted by one day before calculating the rolling mean.

This was done to avoid data leakage.

Example:

```python
daily_weather["temp_rolling_mean_3"] = (
    daily_weather["avg_temperature_celsius"]
    .shift(1)
    .rolling(window=3)
    .mean()
)
```

This ensures that the model only uses past values to predict future values.

---

## Data Leakage Prevention

Data leakage was carefully avoided during forecasting.

In time-series forecasting, it is important that future information is not used 
to predict past or current values.

To avoid leakage:

* Lag features were created using `.shift()`
* Rolling averages were calculated after shifting the target column
* Train-test splitting was done chronologically
* The test set represented future unseen data
* Ensemble weights were selected using validation performance, not test performance

This made the forecasting evaluation more realistic and reliable.

---

# Train-Test Splitting Strategy

A time-based split was used instead of a random split.

This is important because weather forecasting is a time-series problem.

The data was split chronologically:

```text
First 80% of records  -> Training data
Last 20% of records   -> Testing data
```

This ensures that the model learns from earlier dates and is evaluated on later dates.

For ensemble modeling, a train-validation-test split was used:

```text
First 70% of records  -> Training data
Next 10% of records   -> Validation data
Last 20% of records   -> Testing data
```

The validation set was used to select the top models and calculate ensemble weights.

---

# Model Evaluation Methodology

All forecasting models were evaluated using three metrics:

## 1. Mean Absolute Error

MAE measures the average absolute difference between actual and predicted temperature values.

Lower MAE means better prediction accuracy.

## 2. Root Mean Squared Error

RMSE measures the square root of the average squared prediction error.

It gives higher penalty to larger errors.

Lower RMSE means better model performance.

## 3. R² Score

R² Score measures how much variation in the target variable is explained by the model.

A higher R² Score indicates better performance.

---

# Output Management

The project generated output files in structured folders.

## Basic Output Folders

```text
basic/outputs/
├── cleaned_weather.csv
├── predictions.csv
├── figures/
└── tables/
```

## Advanced Output Folders

```text
advanced/outputs/
├── figures/
└── tables/
```

All charts were saved in the `figures` folders, and all CSV summaries, predictions, 
and text summaries were saved in the `tables` folders.

This makes the project easier to review, reproduce, and submit.

---

# Reproducibility

The project was designed to be reproducible.

To reproduce the work:

1. Clone the repository.
2. Install the required dependencies.
3. Place the dataset inside the `data/` folder.
4. Run the notebooks in order.
5. Review the generated outputs in the `outputs/` folders.

The recommended notebook execution order is:
- [`basic/01_data_cleaning.ipynb`](basic/01_data_cleaning.ipynb)
- [`basic/02_eda.ipynb`](basic/02_eda.ipynb)
- [`basic/03_forecasting.ipynb`](basic/03_forecasting.ipynb)
- [`advanced/01_advanced_eda_anomaly_detection.ipynb`](advanced/01_advanced_eda_anomaly_detection.ipynb)
- [`advanced/02_multiple_forecasting_models.ipynb`](advanced/02_multiple_forecasting_models.ipynb)
- [`advanced/03_ensemble_forecasting.ipynb`](advanced/03_ensemble_forecasting.ipynb)
- [`advanced/04_unique_analyses.ipynb`](advanced/04_unique_analyses.ipynb)

---

# Basic Assessment Report

The Basic Assessment focused on cleaning the weather dataset, performing exploratory data 
analysis, and building a basic forecasting model using the `last_updated` time feature.

The Basic Assessment was completed using the following notebooks:

| Notebook                       | Purpose                         |
| ------------------------------ | ------------------------------- |
| [`basic/01_data_cleaning.ipynb`](basic/01_data_cleaning.ipynb) | Data cleaning and preprocessing |
| [`basic/02_eda.ipynb`](basic/02_eda.ipynb)          | Exploratory data analysis       |
| [`basic/03_forecasting.ipynb`](basic/03_forecasting.ipynb)  | Basic forecasting model         |

---

## Basic Assessment Objectives

The Basic Assessment required the following tasks:

| Requirement                                         | Completed |
| --------------------------------------------------- | --------- |
| Handle missing values                               | Yes       |
| Handle outliers                                     | Yes       |
| Normalize data                                      | Yes       |
| Perform basic EDA                                   | Yes       |
| Uncover trends, correlations, and patterns          | Yes       |
| Generate temperature visualizations                 | Yes       |
| Generate precipitation visualizations               | Yes       |
| Build a basic forecasting model                     | Yes       |
| Evaluate model performance using metrics            | Yes       |
| Use `last_updated` feature for time-series analysis | Yes       |

---

# 1. Basic Data Cleaning and Preprocessing

## 1.1 Purpose of Data Cleaning

Data cleaning was performed to prepare the raw weather dataset for analysis and forecasting.

The main goals of this step were to:

* Load the raw dataset
* Check the shape of the dataset
* Inspect column names and data types
* Convert time-related columns into proper datetime format
* Check missing values
* Check duplicate records
* Analyze outliers
* Normalize selected numerical features
* Save the cleaned dataset for later notebooks

The cleaned dataset was saved as:

`basic/outputs/cleaned_weather.csv`

---

## 1.2 Dataset Loading

The original dataset was loaded from the `data/` folder.

```python
df = pd.read_csv("../data/GlobalWeatherRepository.csv")
```

After loading, the dataset contained:

| Item    |   Value |
| ------- | ------: |
| Rows    | 148,125 |
| Columns |      41 |

This confirmed that the dataset was large enough for meaningful weather trend analysis and forecasting.

---

## 1.3 Datetime Conversion

The `last_updated` column was converted into datetime format.

```python
df["last_updated"] = pd.to_datetime(df["last_updated"])
```

This was an important step because the assessment required the use of `last_updated` for time-series analysis.

After conversion, the column was used to create time-based features such as:

* Year
* Month
* Day
* Hour
* Weekday

These features helped in later EDA and forecasting steps.

---

## 1.4 Time-Based Feature Engineering

The following new time features were created from `last_updated`:

| Feature   | Description                        |
| --------- | ---------------------------------- |
| `year`    | Year extracted from the timestamp  |
| `month`   | Month extracted from the timestamp |
| `day`     | Day extracted from the timestamp   |
| `hour`    | Hour extracted from the timestamp  |
| `weekday` | Name of the weekday                |

These features allowed the analysis to explore patterns over time.

For example:

* Monthly temperature patterns
* Hourly temperature variation
* Daily weather changes
* Seasonal-like weather behavior
* Time-series forecasting structure

---

## 1.5 Missing Value Handling

Missing values were checked across all columns.

```python
df.isnull().sum()
```

The dataset did not contain missing values.

Because no missing values were found, no imputation technique was required.

However, this step was still necessary because missing values can affect:

* Statistical summaries
* Visualizations
* Correlation analysis
* Model training
* Forecasting accuracy

---

## 1.6 Duplicate Handling

Duplicate records were checked using:

```python
df.duplicated().sum()
```

Duplicate checking was performed to ensure that repeated rows would not distort the analysis.

Duplicate records can create problems because they may:

* Overrepresent certain weather conditions
* Bias summary statistics
* Mislead correlation analysis
* Affect model training
* Make results less reliable

After checking duplicates, the cleaned dataset was prepared for further processing.

---

## 1.7 Outlier Analysis

Outlier analysis was performed using the Interquartile Range method.

The following weather columns were analyzed for outliers:

| Feature               | Reason for Checking                             |
| --------------------- | ----------------------------------------------- |
| `temperature_celsius` | To detect extremely hot or cold weather records |
| `precip_mm`           | To detect unusually high rainfall               |
| `humidity`            | To detect abnormal humidity levels              |
| `wind_kph`            | To detect unusual wind speed                    |
| `pressure_mb`         | To detect abnormal atmospheric pressure         |

The IQR method uses the following logic:

```text
IQR = Q3 - Q1
Lower Bound = Q1 - 1.5 × IQR
Upper Bound = Q3 + 1.5 × IQR
```

The outlier counts were:

| Feature               | Outlier Count |
| --------------------- | ------------: |
| `temperature_celsius` |         2,646 |
| `precip_mm`           |        29,903 |
| `humidity`            |             0 |
| `wind_kph`            |         2,489 |
| `pressure_mb`         |         4,200 |

---

## 1.8 Outlier Treatment Decision

The detected outliers were not removed.

This decision was made because weather data naturally contains extreme values.

For example:

* High precipitation can represent heavy rainfall.
* High wind speed can represent stormy weather.
* Very high or low temperature can represent real climate conditions.
* Abnormal pressure values can represent meaningful atmospheric changes.

Removing these records could remove important weather events from the dataset.

Therefore, outliers were retained and analyzed as part of the weather behavior.

---

## 1.9 Feature Normalization

Selected numerical features were normalized using Min-Max Scaling.

The normalized columns were:

| Original Feature      | Scaled Feature               |
| --------------------- | ---------------------------- |
| `temperature_celsius` | `temperature_celsius_scaled` |
| `precip_mm`           | `precip_mm_scaled`           |
| `humidity`            | `humidity_scaled`            |
| `wind_kph`            | `wind_kph_scaled`            |
| `pressure_mb`         | `pressure_mb_scaled`         |
| `cloud`               | `cloud_scaled`               |
| `uv_index`            | `uv_index_scaled`            |

Min-Max Scaling converts values into a range between 0 and 1.

This was useful because the weather features had different units and scales.

For example:

* Temperature is measured in Celsius.
* Precipitation is measured in millimeters.
* Humidity is measured in percentage.
* Wind speed is measured in kilometers per hour.
* Pressure is measured in millibars.

Scaling helped make these features easier to compare.

---

## 1.10 Data Cleaning Output

After cleaning and preprocessing, the final cleaned dataset was saved as:

`basic/outputs/cleaned_weather.csv`

This cleaned dataset was then used for:

* Basic EDA
* Basic forecasting
* Advanced anomaly detection
* Advanced forecasting
* Unique advanced analyses

---

# 2. Basic Exploratory Data Analysis

## 2.1 Purpose of EDA

Exploratory Data Analysis was performed to better understand the weather dataset before modeling.

The main goals of EDA were to:

* Understand temperature patterns
* Understand precipitation patterns
* Identify country-level weather differences
* Explore weather condition frequency
* Study relationships between weather variables
* Analyze hourly and monthly weather patterns
* Generate visualizations for interpretation

The EDA notebook used the cleaned dataset from the data cleaning step.

---

## 2.2 Summary Statistics

Summary statistics were generated for key numerical columns.

These statistics helped understand:

* Average values
* Minimum and maximum values
* Spread of the data
* Potential extreme values
* General distribution of weather variables

The key weather variables analyzed included:

* Temperature
* Precipitation
* Humidity
* Wind speed
* Pressure
* Cloud cover
* UV index

The summary table was saved as:
[`basic/outputs/tables/basic_weather_summary.csv`](basic/outputs/tables/basic_weather_summary.csv)

---

## 2.3 Temperature Analysis

Temperature was one of the main variables analyzed in the Basic Assessment.

The analysis included:

* Temperature distribution
* Daily average temperature trend
* Hottest countries
* Coldest countries
* Hourly temperature patterns
* Monthly temperature patterns

This helped identify how temperature varied across time, location, and country.

---

## 2.4 Temperature Visualizations

The following temperature visualizations were created.

| Temperature Distribution                                                        | Average Temperature Trend                                                         |
| ------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| ![Temperature Distribution](basic/outputs/figures/temperature_distribution.png) | ![Average Temperature Trend](basic/outputs/figures/average_temperature_trend.png) |

| Top Hot Countries                                                 | Top Cold Countries                                                  |
| ----------------------------------------------------------------- | ------------------------------------------------------------------- |
| ![Top Hot Countries](basic/outputs/figures/top_hot_countries.png) | ![Top Cold Countries](basic/outputs/figures/top_cold_countries.png) |

| Hourly Temperature                                                  | Monthly Temperature                                                   |
| ------------------------------------------------------------------- | --------------------------------------------------------------------- |
| ![Hourly Temperature](basic/outputs/figures/hourly_temperature.png) | ![Monthly Temperature](basic/outputs/figures/monthly_temperature.png) |

---

## 2.5 Temperature Insights

The temperature analysis helped reveal several important patterns:

* Temperature varied across countries and locations.
* Some countries had consistently higher average temperatures.
* Some countries had lower average temperatures.
* Temperature showed variation across different hours of the day.
* Monthly patterns helped show broader weather variation over time.
* Daily average temperature trends provided a useful foundation for forecasting.

These insights supported the decision to use daily average temperature as the forecasting target.

---

## 2.6 Precipitation Analysis

Precipitation was also analyzed in the Basic Assessment.

The analysis included:

* Precipitation distribution
* Daily average precipitation trend
* Countries with the highest average precipitation

This helped identify rainfall behavior across the dataset.

Precipitation is important because it can affect:

* Humidity
* Cloud cover
* Weather condition category
* Air quality
* Temperature behavior
* Forecasting patterns

---

## 2.7 Precipitation Visualizations

The following precipitation visualizations were created.

| Precipitation Distribution                                                          | Average Precipitation Trend                                                           |
| ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| ![Precipitation Distribution](basic/outputs/figures/precipitation_distribution.png) | ![Average Precipitation Trend](basic/outputs/figures/average_precipitation_trend.png) |

| Top Rain Countries                                                  | Top Weather Conditions                                                      |
| ------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| ![Top Rain Countries](basic/outputs/figures/top_rain_countries.png) | ![Top Weather Conditions](basic/outputs/figures/top_weather_conditions.png) |

---

## 2.8 Precipitation Insights

The precipitation analysis showed that rainfall was not evenly distributed across all locations.

Some countries and locations had much higher average precipitation than others.

The precipitation distribution also showed that many records had low or zero precipitation, 
while some records had much higher rainfall values.

This is expected in weather data because rainfall usually occurs irregularly and can vary 
strongly by region.

---

## 2.9 Relationship Between Weather Variables

The Basic EDA also explored relationships between selected weather variables.

The main relationships analyzed were:

* Temperature vs humidity
* Temperature vs wind speed
* Correlation between numerical weather variables

These relationships helped identify how different weather variables interact with each other.

---

## 2.10 Relationship Visualizations

| Temperature vs Humidity                                                       | Temperature vs Wind Speed                                                         |
| ----------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| ![Temperature vs Humidity](basic/outputs/figures/temperature_vs_humidity.png) | ![Temperature vs Wind Speed](basic/outputs/figures/temperature_vs_wind_speed.png) |

| Correlation Heatmap                                                   |   |
| --------------------------------------------------------------------- | - |
| ![Correlation Heatmap](basic/outputs/figures/correlation_heatmap.png) |   |

---

## 2.11 Correlation Analysis

A correlation heatmap was created to understand the relationships between numerical weather variables.

The correlation analysis helped identify:

* Which variables move together
* Which variables move in opposite directions
* Which variables have weak relationships
* Whether any features may be useful for forecasting

Correlation analysis was useful for understanding the structure of the dataset before model building.

---

## 2.12 Basic EDA Output Files

The Basic EDA generated both figures and tables.

### Basic EDA Figure Outputs

The Basic EDA figure outputs are stored inside the `basic/outputs/figures/` folder.

| Figure File                                                                                | Description                                               |
| ------------------------------------------------------------------------------------------ | --------------------------------------------------------- |
| [`temperature_distribution.png`](basic/outputs/figures/temperature_distribution.png)       | Shows the distribution of temperature values              |
| [`average_temperature_trend.png`](basic/outputs/figures/average_temperature_trend.png)     | Shows daily average temperature trend over time           |
| [`top_hot_countries.png`](basic/outputs/figures/top_hot_countries.png)                     | Shows countries with the highest average temperatures     |
| [`top_cold_countries.png`](basic/outputs/figures/top_cold_countries.png)                   | Shows countries with the lowest average temperatures      |
| [`precipitation_distribution.png`](basic/outputs/figures/precipitation_distribution.png)   | Shows the distribution of precipitation values            |
| [`average_precipitation_trend.png`](basic/outputs/figures/average_precipitation_trend.png) | Shows daily average precipitation trend over time         |
| [`top_rain_countries.png`](basic/outputs/figures/top_rain_countries.png)                   | Shows countries with the highest average precipitation    |
| [`top_weather_conditions.png`](basic/outputs/figures/top_weather_conditions.png)           | Shows the most frequent weather conditions                |
| [`temperature_vs_humidity.png`](basic/outputs/figures/temperature_vs_humidity.png)         | Shows the relationship between temperature and humidity   |
| [`temperature_vs_wind_speed.png`](basic/outputs/figures/temperature_vs_wind_speed.png)     | Shows the relationship between temperature and wind speed |
| [`correlation_heatmap.png`](basic/outputs/figures/correlation_heatmap.png)                 | Shows correlations between numerical weather variables    |
| [`hourly_temperature.png`](basic/outputs/figures/hourly_temperature.png)                   | Shows average temperature by hour                         |
| [`monthly_temperature.png`](basic/outputs/figures/monthly_temperature.png)                 | Shows average temperature by month                        |

### Basic EDA Table Outputs

| File | Description |
|---|---|
| [`basic_weather_summary.csv`](basic/outputs/tables/basic_weather_summary.csv) | Summary statistics of the cleaned weather dataset, including temperature, humidity, precipitation, wind speed, and other numerical features. |
| [`daily_temperature_trend.csv`](basic/outputs/tables/daily_temperature_trend.csv) | Daily average temperature trend calculated from the weather data. |
| [`daily_precipitation_trend.csv`](basic/outputs/tables/daily_precipitation_trend.csv) | Daily precipitation trend showing how rainfall changes over time. |
| [`top_hot_countries.csv`](basic/outputs/tables/top_hot_countries.csv) | Countries with the highest average temperatures. |
| [`top_cold_countries.csv`](basic/outputs/tables/top_cold_countries.csv) | Countries with the lowest average temperatures. |
| [`top_rain_countries.csv`](basic/outputs/tables/top_rain_countries.csv) | Countries with the highest average precipitation levels. |
| [`top_weather_conditions.csv`](basic/outputs/tables/top_weather_conditions.csv) | Most frequently occurring weather conditions in the dataset. |
| [`correlation_matrix.csv`](basic/outputs/tables/correlation_matrix.csv) | Correlation values between major numerical weather variables. |
| [`hourly_temperature.csv`](basic/outputs/tables/hourly_temperature.csv) | Average temperature grouped by hour of the day. |
| [`monthly_temperature.csv`](basic/outputs/tables/monthly_temperature.csv) | Average temperature grouped by month. |
| [`basic_eda_insights.txt`](basic/outputs/tables/basic_eda_insights.txt) | Key EDA insights generated from the weather analysis. |

---

# 3. Basic Forecasting Model

## 3.1 Purpose of Forecasting

The goal of the Basic Forecasting section was to build a simple forecasting model 
for predicting daily average temperature.

The model used the `last_updated` column to create a time-series structure.

The Basic Assessment required a forecasting model and evaluation using performance metrics.

A Linear Regression model was selected as the basic forecasting model because it is 
simple, interpretable, and appropriate for a basic baseline forecasting approach.

---

## 3.2 Forecasting Target

The target variable was:

`avg_temperature_celsius`

This variable represents the daily average temperature after aggregating weather records by date.

---

## 3.3 Daily Time-Series Dataset

The original dataset contained multiple weather records across locations and timestamps.

For forecasting, the data was aggregated by date.

The daily dataset included:

| Feature                   | Description                              |
| ------------------------- | ---------------------------------------- |
| `date`                    | Daily date extracted from `last_updated` |
| `avg_temperature_celsius` | Daily average temperature                |
| `avg_precip_mm`           | Daily average precipitation              |
| `avg_humidity`            | Daily average humidity                   |
| `avg_wind_kph`            | Daily average wind speed                 |
| `avg_pressure_mb`         | Daily average pressure                   |
| `avg_cloud`               | Daily average cloud cover                |
| `avg_uv_index`            | Daily average UV index                   |

The daily time-series dataset covered:

| Item       | Value      |
| ---------- | ---------- |
| Start date | 2024-05-16 |
| End date   | 2026-06-18 |
| Total days | 763        |

---

## 3.4 Forecasting Features

The forecasting model used time-based, lag-based, and rolling average features.

### Time-Based Features

| Feature       | Description                 |
| ------------- | --------------------------- |
| `year`        | Year of the record          |
| `month`       | Month of the record         |
| `day`         | Day of the month            |
| `day_of_week` | Day of the week as a number |
| `day_of_year` | Day number within the year  |

### Forecasting Lag Features

| Feature      | Description                        |
| ------------ | ---------------------------------- |
| `temp_lag_1` | Temperature from one day before    |
| `temp_lag_3` | Temperature from three days before |
| `temp_lag_7` | Temperature from seven days before |

### Forecasting Rolling Average Features

| Feature               | Description                                |
| --------------------- | ------------------------------------------ |
| `temp_rolling_mean_3` | Average temperature of the previous 3 days |
| `temp_rolling_mean_7` | Average temperature of the previous 7 days |

These features helped the model use previous temperature behavior to forecast future 
daily average temperature.

---

## 3.5 Data Leakage Prevention

To avoid data leakage, lag and rolling features were created using only past values.

For example, rolling averages were calculated after shifting the temperature column by one day.

```python
daily_weather["temp_rolling_mean_3"] = (
    daily_weather["avg_temperature_celsius"]
    .shift(1)
    .rolling(window=3)
    .mean()
)
```

This ensured that the model did not use the current day's actual temperature to predict the current day's value.

This is important because using future or current target information would make the model performance unrealistic.

---

## 3.6 Train-Test Split

A chronological train-test split was used.

The data was split as:

| Dataset      | Percentage | Purpose                                        |
| ------------ | ---------: | ---------------------------------------------- |
| Training set |        80% | Used to train the model                        |
| Testing set  |        20% | Used to evaluate future prediction performance |

A random split was not used because this is a time-series forecasting problem.

Using a time-based split ensured that the model was trained on earlier dates and tested on later dates.

---

## 3.7 Model Used

The Basic Forecasting model used:

`Linear Regression`

The model was built using a Scikit-learn pipeline.

The pipeline included:

| Step               | Purpose                            |
| ------------------ | ---------------------------------- |
| `StandardScaler`   | Standardizes feature values        |
| `LinearRegression` | Predicts daily average temperature |

This helped make the model simple, reproducible, and easy to interpret.

---

## 3.8 Evaluation Metrics

The model was evaluated using:

| Metric   | Purpose                                                        |
| -------- | -------------------------------------------------------------- |
| MAE      | Measures average absolute prediction error                     |
| RMSE     | Measures prediction error with higher penalty for large errors |
| R² Score | Measures how well the model explains target variation          |

---

## 3.9 Basic Forecasting Results

The Linear Regression model achieved the following performance:

| Metric   |  Value |
| -------- | -----: |
| MAE      | 0.4181 |
| RMSE     | 1.0495 |
| R² Score | 0.8663 |

---

## 3.10 Basic Forecasting Interpretation

The Basic Linear Regression model performed well for a simple forecasting model.

The R² Score of 0.8663 means the model was able to explain a large portion of the 
variation in daily average temperature.

The RMSE value of 1.0495 indicates that the model's average prediction error was relatively 
low in terms of daily average temperature.

This result shows that time-based features, lag features, and rolling average features were 
useful for temperature forecasting.

---

## 3.11 Basic Forecasting Visualizations

| Actual vs Predicted                                                         | Prediction Error Distribution                                                                   |
| --------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| ![Actual vs Predicted](basic/outputs/figures/basic_actual_vs_predicted.png) | ![Prediction Error Distribution](basic/outputs/figures/basic_prediction_error_distribution.png) |

| Residual Plot                                                   | Linear Regression Coefficients                                                                    |
| --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| ![Residual Plot](basic/outputs/figures/basic_residual_plot.png) | ![Linear Regression Coefficients](basic/outputs/figures/basic_linear_regression_coefficients.png) |

---

## 3.12 Basic Forecasting Output Files

### Basic Forecasting Tables

| Output File | Description |
|---|---|
| [`basic_model_evaluation.csv`](basic/outputs/tables/basic_model_evaluation.csv) | Stores model evaluation metrics including MAE, RMSE, and R² Score. |
| [`predictions.csv`](basic/outputs/predictions.csv) | Stores actual and predicted temperature values generated by the forecasting model. |
| [`basic_linear_regression_coefficients.csv`](basic/outputs/tables/basic_linear_regression_coefficients.csv) | Stores feature coefficients learned by the Linear Regression model. |
| [`basic_forecasting_summary.txt`](basic/outputs/tables/basic_forecasting_summary.txt) | Contains a summary of the Basic Linear Regression forecasting model and its results. |

### Basic Forecasting Figures

| Output File | Description |
|---|---|
| [`basic_actual_vs_predicted.png`](basic/outputs/figures/basic_actual_vs_predicted.png) | Line chart comparing actual temperature values with predicted temperature values. |
| [`basic_prediction_error_distribution.png`](basic/outputs/figures/basic_prediction_error_distribution.png) | Shows the distribution of prediction errors made by the model. |
| [`basic_residual_plot.png`](basic/outputs/figures/basic_residual_plot.png) | Residual plot used to analyze model prediction errors. |
| [`basic_linear_regression_coefficients.png`](basic/outputs/figures/basic_linear_regression_coefficients.png) | Visualizes the Linear Regression feature coefficients. |

---

# 4. Basic Assessment Conclusion

The Basic Assessment was successfully completed.

The data cleaning step verified that the dataset had no missing values, checked 
duplicates, analyzed outliers, created time features, normalized selected numerical
variables, and saved a cleaned dataset.

The EDA step explored temperature patterns, precipitation behavior, weather conditions,
correlations, hourly patterns, monthly patterns, and country-level differences.

The forecasting step used `last_updated` to create a daily time-series dataset and 
built a Linear Regression model using time-based, lag-based, and rolling average features.

The model achieved:

| Metric   |  Value |
| -------- | -----: |
| MAE      | 0.4181 |
| RMSE     | 1.0495 |
| R² Score | 0.8663 |

Overall, the Basic Assessment demonstrated that the weather dataset could be cleaned, analyzed, 
visualized, and used for basic temperature forecasting successfully.

---

# Advanced Assessment Report

The Advanced Assessment focused on deeper analysis and stronger forecasting methods beyond 
the Basic Assessment.

This section includes:

* Advanced EDA with anomaly detection
* Multiple forecasting models
* Ensemble forecasting
* Climate analysis
* Environmental impact analysis
* Feature importance analysis
* Spatial analysis
* Geographical weather pattern analysis

The Advanced Assessment was completed using the following notebooks:

| Notebook                                                                                               | Purpose                                                                        |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| [`advanced/01_advanced_eda_anomaly_detection.ipynb`](advanced/01_advanced_eda_anomaly_detection.ipynb) | Advanced EDA and anomaly detection                                             |
| [`advanced/02_multiple_forecasting_models.ipynb`](advanced/02_multiple_forecasting_models.ipynb)       | Multiple forecasting model comparison                                          |
| [`advanced/03_ensemble_forecasting.ipynb`](advanced/03_ensemble_forecasting.ipynb)                     | Ensemble forecasting                                                           |
| [`advanced/04_unique_analyses.ipynb`](advanced/04_unique_analyses.ipynb)                               | Climate, environmental, feature importance, spatial, and geographical analysis |

---

## Advanced Assessment Objectives

The Advanced Assessment required the following tasks:

| Requirement                                                           | Completed |
| --------------------------------------------------------------------- | --------- |
| Implement anomaly detection                                           | Yes       |
| Analyze outliers                                                      | Yes       |
| Build multiple forecasting models                                     | Yes       |
| Compare multiple forecasting models                                   | Yes       |
| Create an ensemble model                                              | Yes       |
| Analyze long-term climate patterns                                    | Yes       |
| Analyze environmental impact and air quality                          | Yes       |
| Assess feature importance using different techniques                  | Yes       |
| Analyze spatial weather patterns                                      | Yes       |
| Analyze geographical weather differences across countries and regions | Yes       |

---

# 1. Advanced EDA and Anomaly Detection

## 1.1 Purpose of Advanced EDA

The purpose of the Advanced EDA section was to go beyond basic descriptive analysis 
and identify unusual weather records.

In weather data, unusual records may represent:

* Extreme temperature events
* Heavy rainfall
* Abnormal wind speed
* Unusual atmospheric pressure
* High cloud cover
* Strong UV index patterns
* Rare combinations of weather conditions

Instead of removing these records, the goal was to detect and analyze them because extreme 
weather values may represent meaningful weather behavior.

---

## 1.2 Method Used for Anomaly Detection

The anomaly detection method used was:

`Isolation Forest`

Isolation Forest is an unsupervised machine learning algorithm used to identify unusual observations.

It works by isolating data points that behave differently from the majority of the dataset.

This method was suitable for this project because weather anomalies may not always be 
visible through simple outlier rules alone.

---

## 1.3 Features Used for Anomaly Detection

The following weather features were used:

| Feature               | Description                       |
| --------------------- | --------------------------------- |
| `temperature_celsius` | Temperature in Celsius            |
| `precip_mm`           | Precipitation in millimeters      |
| `humidity`            | Humidity percentage               |
| `wind_kph`            | Wind speed in kilometers per hour |
| `pressure_mb`         | Atmospheric pressure in millibars |
| `cloud`               | Cloud cover percentage            |
| `uv_index`            | UV index                          |

These features were selected because they represent major weather conditions and can help 
detect unusual weather combinations.

---

## 1.4 Anomaly Detection Results

The anomaly detection process produced the following results:

| Item                     |            Value |
| ------------------------ | ---------------: |
| Total records analyzed   |          148,125 |
| Total anomalies detected |            4,444 |
| Anomaly percentage       |            3.00% |
| Method used              | Isolation Forest |

The anomaly percentage was controlled using the Isolation Forest contamination setting.

This means that approximately 3% of the weather records were identified as unusual compared 
to the overall dataset.

---

## 1.5 Interpretation of Anomalies

The detected anomalies represent unusual weather records.

These may include:

* Extremely high or low temperature values
* High precipitation values
* Unusual humidity levels
* Strong wind speeds
* Abnormal pressure conditions
* Rare weather combinations

The anomalies were not removed from the dataset.

They were analyzed separately because extreme weather conditions are important in weather trend analysis.

Removing them could remove meaningful real-world events from the dataset.

---

## 1.6 Advanced Anomaly Detection Visualizations

| Temperature vs Precipitation Anomalies                                                                     | Temperature Distribution by Anomaly                                                                |
| ---------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| ![Anomaly Temperature vs Precipitation](advanced/outputs/figures/anomaly_temperature_vs_precipitation.png) | ![Anomaly Temperature Distribution](advanced/outputs/figures/anomaly_temperature_distribution.png) |

| Top Anomaly Countries                                                        | Daily Anomaly Rate                                                     |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| ![Top Anomaly Countries](advanced/outputs/figures/top_anomaly_countries.png) | ![Daily Anomaly Rate](advanced/outputs/figures/daily_anomaly_rate.png) |

---

## 1.7 Advanced Anomaly Detection Output Files

### Anomaly Detection Tables

| Output File                                                                                              | Description                                             |
| -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| [`anomaly_count_summary.csv`](advanced/outputs/tables/anomaly_count_summary.csv)                         | Summary of normal and anomalous record counts           |
| [`detected_weather_anomalies.csv`](advanced/outputs/tables/detected_weather_anomalies.csv)               | Full list of detected anomalous weather records         |
| [`top_anomaly_countries.csv`](advanced/outputs/tables/top_anomaly_countries.csv)                         | Countries with the highest number of detected anomalies |
| [`daily_anomaly_trend.csv`](advanced/outputs/tables/daily_anomaly_trend.csv)                             | Daily trend of anomaly occurrence                       |
| [`normal_vs_anomaly_feature_summary.csv`](advanced/outputs/tables/normal_vs_anomaly_feature_summary.csv) | Comparison of normal records and anomaly records        |
| [`advanced_eda_anomaly_summary.txt`](advanced/outputs/tables/advanced_eda_anomaly_summary.txt)           | Text summary of anomaly detection results               |

### Anomaly Detection Figures

| Output File                                                                                                     | Description                                                              |
| --------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| [`anomaly_temperature_vs_precipitation.png`](advanced/outputs/figures/anomaly_temperature_vs_precipitation.png) | Scatter plot showing anomalies using temperature and precipitation       |
| [`anomaly_temperature_distribution.png`](advanced/outputs/figures/anomaly_temperature_distribution.png)         | Temperature distribution comparison between normal and anomalous records |
| [`top_anomaly_countries.png`](advanced/outputs/figures/top_anomaly_countries.png)                               | Countries with the highest anomaly counts                                |
| [`daily_anomaly_rate.png`](advanced/outputs/figures/daily_anomaly_rate.png)                                     | Daily anomaly percentage trend                                           |

---

# 2. Forecasting with Multiple Models

## 2.1 Purpose of Multiple Model Forecasting

The purpose of this section was to build and compare multiple forecasting models.

While the Basic Assessment used only Linear Regression, the Advanced Assessment tested 
several machine learning models to identify which model performed best for daily average 
temperature forecasting.

This helped evaluate whether more advanced models could improve prediction performance.

---

## 2.2 Forecasting Target

The target variable remained:

`avg_temperature_celsius`

This represents the daily average temperature.

---

## 2.3 Features Used

The same leakage-free forecasting features were used.

| Feature               | Type                    |
| --------------------- | ----------------------- |
| `year`                | Time-based feature      |
| `month`               | Time-based feature      |
| `day`                 | Time-based feature      |
| `day_of_week`         | Time-based feature      |
| `day_of_year`         | Time-based feature      |
| `temp_lag_1`          | Lag feature             |
| `temp_lag_3`          | Lag feature             |
| `temp_lag_7`          | Lag feature             |
| `temp_rolling_mean_3` | Rolling average feature |
| `temp_rolling_mean_7` | Rolling average feature |

The lag and rolling features were created using only past values to avoid data leakage.

---

## 2.4 Models Evaluated

The following forecasting models were evaluated:

| Model                       | Description                                    |
| --------------------------- | ---------------------------------------------- |
| Linear Regression           | Basic linear model                             |
| Ridge Regression            | Regularized linear regression model            |
| Random Forest Regressor     | Tree-based ensemble model using bagging        |
| Extra Trees Regressor       | Extremely randomized tree-based ensemble model |
| Gradient Boosting Regressor | Boosting-based tree model                      |
| XGBoost Regressor           | Advanced gradient boosting model               |
| LightGBM Regressor          | Efficient gradient boosting model              |

These models were compared using the same train-test split and the same evaluation metrics.

---

## 2.5 Evaluation Metrics

The models were evaluated using:

| Metric   | Purpose                                               |
| -------- | ----------------------------------------------------- |
| MAE      | Measures average absolute prediction error            |
| RMSE     | Penalizes larger prediction errors more strongly      |
| R² Score | Measures how well the model explains target variation |

The best model was selected mainly based on the lowest RMSE, while also considering MAE and R² Score.

---

## 2.6 Best Individual Model

The best individual model was:

`Random Forest Regressor`

The result was:

| Metric   |  Value |
| -------- | -----: |
| MAE      | 0.4182 |
| RMSE     | 0.9920 |
| R² Score | 0.8805 |

This means Random Forest performed better than the Basic Linear Regression model in terms of RMSE and R² Score.

---

## 2.7 Multiple Model Forecasting Visualizations

| RMSE Comparison                                                                                | MAE Comparison                                                                               |
| ---------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| ![Advanced Model RMSE Comparison](advanced/outputs/figures/advanced_model_rmse_comparison.png) | ![Advanced Model MAE Comparison](advanced/outputs/figures/advanced_model_mae_comparison.png) |

| R² Score Comparison                                                                        | Best Model Actual vs Predicted                                                                                   |
| ------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| ![Advanced Model R2 Comparison](advanced/outputs/figures/advanced_model_r2_comparison.png) | ![Best Advanced Model Actual vs Predicted](advanced/outputs/figures/best_advanced_model_actual_vs_predicted.png) |

| Best Model Error Distribution                                                                                  | Best Model Residual Plot                                                                             |
| -------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| ![Best Advanced Model Error Distribution](advanced/outputs/figures/best_advanced_model_error_distribution.png) | ![Best Advanced Model Residual Plot](advanced/outputs/figures/best_advanced_model_residual_plot.png) |

| Top Models Actual vs Predicted                                                                 |   |
| ---------------------------------------------------------------------------------------------- | - |
| ![Top Models Actual vs Predicted](advanced/outputs/figures/top_models_actual_vs_predicted.png) |   |

---

## 2.8 Multiple Model Output Files

### Multiple Model Tables

| Output File                                                                                          | Description                                                        |
| ---------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| [`advanced_model_comparison.csv`](advanced/outputs/tables/advanced_model_comparison.csv)             | Comparison of all forecasting models using MAE, RMSE, and R² Score |
| [`advanced_model_predictions.csv`](advanced/outputs/tables/advanced_model_predictions.csv)           | Actual and predicted values from multiple forecasting models       |
| [`advanced_multiple_model_summary.txt`](advanced/outputs/tables/advanced_multiple_model_summary.txt) | Text summary of the multiple model forecasting results             |

### Multiple Model Figures

| Output File                                                                                                           | Description                                                  |
| --------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| [`advanced_model_rmse_comparison.png`](advanced/outputs/figures/advanced_model_rmse_comparison.png)                   | RMSE comparison across models                                |
| [`advanced_model_mae_comparison.png`](advanced/outputs/figures/advanced_model_mae_comparison.png)                     | MAE comparison across models                                 |
| [`advanced_model_r2_comparison.png`](advanced/outputs/figures/advanced_model_r2_comparison.png)                       | R² Score comparison across models                            |
| [`best_advanced_model_actual_vs_predicted.png`](advanced/outputs/figures/best_advanced_model_actual_vs_predicted.png) | Actual vs predicted chart for the best individual model      |
| [`best_advanced_model_error_distribution.png`](advanced/outputs/figures/best_advanced_model_error_distribution.png)   | Error distribution of the best individual model              |
| [`best_advanced_model_residual_plot.png`](advanced/outputs/figures/best_advanced_model_residual_plot.png)             | Residual plot for the best individual model                  |
| [`top_models_actual_vs_predicted.png`](advanced/outputs/figures/top_models_actual_vs_predicted.png)                   | Actual vs predicted chart showing multiple model predictions |

---

# 3. Ensemble Forecasting

## 3.1 Purpose of Ensemble Forecasting

The purpose of ensemble forecasting was to combine multiple strong models and test whether
combined predictions could improve forecast accuracy.

An ensemble model can be useful because different models may capture different patterns in the data.

Instead of depending on only one model, ensemble forecasting combines multiple model predictions
to improve robustness.

---

## 3.2 Ensemble Strategy

The ensemble notebook used a chronological train-validation-test split:

| Dataset        | Percentage | Purpose                                         |
| -------------- | ---------: | ----------------------------------------------- |
| Training set   |        70% | Used to train base models                       |
| Validation set |        10% | Used to select top models and calculate weights |
| Testing set    |        20% | Used for final model evaluation                 |

This strategy avoided using test data for model selection.

---

## 3.3 Top Models Selected for Ensemble

The top three models selected based on validation RMSE were:

| Selected Model              |
| --------------------------- |
| Linear Regression           |
| Ridge Regression            |
| Gradient Boosting Regressor |

These models were selected automatically based on validation performance.

---

## 3.4 Ensemble Methods Created

Two ensemble methods were created:

| Ensemble Method              | Description                                               |
| ---------------------------- | --------------------------------------------------------- |
| Simple Average Ensemble      | Averages predictions from the selected top models equally |
| Validation Weighted Ensemble | Gives higher weight to models with lower validation RMSE  |

The validation-weighted ensemble used validation performance to assign weights.

Models with lower validation RMSE received higher weights.

---

## 3.5 Ensemble Forecasting Results

The best final ensemble model was:

`Simple Average Ensemble`

The result was:

| Metric   |  Value |
| -------- | -----: |
| MAE      | 0.3714 |
| RMSE     | 0.9839 |
| R² Score | 0.8825 |

This result showed a slight improvement over the best individual model from the multiple
model comparison section.

The best individual model had RMSE 0.9920, while the Simple Average Ensemble achieved RMSE 0.9839.

---

## 3.6 Ensemble Interpretation

The ensemble model improved forecasting performance slightly.

This suggests that combining predictions from multiple models helped reduce dependence on a 
single forecasting algorithm.

The Simple Average Ensemble performed better than the best individual model in terms of RMSE and R² Score.

This satisfies the Advanced Assessment requirement to create an ensemble model to improve forecast accuracy.

---

## 3.7 Ensemble Forecasting Visualizations

| Ensemble RMSE Comparison                                                           | Best Ensemble Actual vs Predicted                                                                    |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| ![Ensemble RMSE Comparison](advanced/outputs/figures/ensemble_rmse_comparison.png) | ![Best Ensemble Actual vs Predicted](advanced/outputs/figures/best_ensemble_actual_vs_predicted.png) |

| Best Ensemble Error Distribution                                                                   | All Ensemble Models Actual vs Predicted                                                                          |
| -------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| ![Best Ensemble Error Distribution](advanced/outputs/figures/best_ensemble_error_distribution.png) | ![All Ensemble Models Actual vs Predicted](advanced/outputs/figures/all_ensemble_models_actual_vs_predicted.png) |

---

## 3.8 Ensemble Output Files

### Ensemble Tables

| Output File                                                                                      | Description                                                    |
| ------------------------------------------------------------------------------------------------ | -------------------------------------------------------------- |
| [`ensemble_validation_results.csv`](advanced/outputs/tables/ensemble_validation_results.csv)     | Validation performance of base models                          |
| [`advanced_ensemble_comparison.csv`](advanced/outputs/tables/advanced_ensemble_comparison.csv)   | Comparison of selected models and ensemble methods             |
| [`advanced_ensemble_predictions.csv`](advanced/outputs/tables/advanced_ensemble_predictions.csv) | Actual and predicted values from selected models and ensembles |
| [`advanced_ensemble_summary.txt`](advanced/outputs/tables/advanced_ensemble_summary.txt)         | Text summary of ensemble forecasting results                   |

### Ensemble Figures

| Output File                                                                                                           | Description                                                     |
| --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| [`ensemble_rmse_comparison.png`](advanced/outputs/figures/ensemble_rmse_comparison.png)                               | RMSE comparison of selected models and ensembles                |
| [`best_ensemble_actual_vs_predicted.png`](advanced/outputs/figures/best_ensemble_actual_vs_predicted.png)             | Actual vs predicted chart for the best ensemble result          |
| [`best_ensemble_error_distribution.png`](advanced/outputs/figures/best_ensemble_error_distribution.png)               | Error distribution of the best ensemble model                   |
| [`all_ensemble_models_actual_vs_predicted.png`](advanced/outputs/figures/all_ensemble_models_actual_vs_predicted.png) | Actual vs predicted chart showing selected models and ensembles |

---

# 4. Unique Advanced Analyses

The final Advanced Assessment notebook focused on unique analyses using the weather dataset.

This section covered:

* Climate analysis
* Environmental impact analysis
* Feature importance analysis
* Spatial analysis
* Geographical pattern analysis

---

# 4.1 Climate Analysis

## Climate Analysis Purpose

The purpose of climate analysis was to study long-term climate patterns and weather
variation across different regions.

The analysis focused on:

* Monthly climate trends
* Climate zones
* Geographical regions
* Temperature differences
* Precipitation differences
* Humidity and wind differences

---

## Climate Zone Creation

Climate zones were created using latitude values.

The climate-zone logic was:

| Latitude Range                       | Climate Zone |
| ------------------------------------ | ------------ |
| Less than 23.5° absolute latitude    | Tropical     |
| 23.5° to 35° absolute latitude       | Subtropical  |
| 35° to 66.5° absolute latitude       | Temperate    |
| Greater than 66.5° absolute latitude | Polar        |

The climate zones found in the dataset were:

| Climate Zone |
| ------------ |
| Tropical     |
| Subtropical  |
| Temperate    |

No Polar zone appeared in the final summary because the available dataset records did not
produce a Polar category in the analyzed output.

---

## Climate Analysis Results

The climate analysis showed that weather patterns varied across climate zones and geographical regions.

Temperature, precipitation, humidity, and wind speed showed differences depending on the climate zone and region.

---

## Climate Analysis Visualizations

| Monthly Temperature Climate Trend                                                                    | Temperature by Climate Zone                                                              |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| ![Monthly Temperature Climate Trend](advanced/outputs/figures/monthly_temperature_climate_trend.png) | ![Temperature by Climate Zone](advanced/outputs/figures/temperature_by_climate_zone.png) |

| Regional Temperature Patterns                                                                |   |
| -------------------------------------------------------------------------------------------- | - |
| ![Regional Temperature Patterns](advanced/outputs/figures/regional_temperature_patterns.png) |   |

---

## Climate Analysis Output Files

| Output File                                                                                               | Description                                    |
| --------------------------------------------------------------------------------------------------------- | ---------------------------------------------- |
| [`monthly_climate_trend.csv`](advanced/outputs/tables/monthly_climate_trend.csv)                          | Monthly climate trend summary                  |
| [`climate_zone_summary.csv`](advanced/outputs/tables/climate_zone_summary.csv)                            | Weather summary grouped by climate zone        |
| [`regional_climate_summary.csv`](advanced/outputs/tables/regional_climate_summary.csv)                    | Weather summary grouped by geographical region |
| [`monthly_temperature_climate_trend.png`](advanced/outputs/figures/monthly_temperature_climate_trend.png) | Monthly average temperature climate trend      |
| [`temperature_by_climate_zone.png`](advanced/outputs/figures/temperature_by_climate_zone.png)             | Average temperature by climate zone            |
| [`regional_temperature_patterns.png`](advanced/outputs/figures/regional_temperature_patterns.png)         | Average temperature by geographical region     |

---

# 4.2 Environmental Impact Analysis

## Environmental Impact Analysis Purpose

The purpose of environmental impact analysis was to study the relationship between 
weather parameters and air quality indicators.

The analysis explored how weather conditions such as humidity, temperature, wind speed,
pressure, precipitation, cloud cover, and UV index relate to air pollution indicators.

---

## Weather Features Used

| Weather Feature       |
| --------------------- |
| `temperature_celsius` |
| `precip_mm`           |
| `humidity`            |
| `wind_kph`            |
| `pressure_mb`         |
| `cloud`               |
| `uv_index`            |

---

## Air Quality Features Used

| Air Quality Feature            |
| ------------------------------ |
| `air_quality_Carbon_Monoxide`  |
| `air_quality_Ozone`            |
| `air_quality_Nitrogen_dioxide` |
| `air_quality_Sulphur_dioxide`  |
| `air_quality_PM2.5`            |
| `air_quality_PM10`             |
| `air_quality_us-epa-index`     |
| `air_quality_gb-defra-index`   |

Negative air quality pollutant values were treated as invalid and excluded 
from the correlation analysis.

---

## Strongest Weather-Air Quality Relationship

The strongest relationship found was:

| Weather Feature | Air Quality Feature | Correlation |
| --------------- | ------------------- | ----------: |
| `humidity`      | `air_quality_Ozone` |     -0.4020 |

This indicates a moderate negative relationship between humidity and ozone in the dataset.

As humidity increased, ozone values tended to decrease.

---

## Environmental Impact Visualizations

| Weather-Air Quality Correlation Heatmap                                                                          | PM2.5 by Humidity Level                                                         |
| ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| ![Weather Air Quality Correlation Heatmap](advanced/outputs/figures/weather_air_quality_correlation_heatmap.png) | ![PM2.5 by Humidity Level](advanced/outputs/figures/pm25_by_humidity_level.png) |

---

## Environmental Impact Output Files

| Output File                                                                                                           | Description                                            |
| --------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| [`environmental_correlation_matrix.csv`](advanced/outputs/tables/environmental_correlation_matrix.csv)                | Correlation matrix of weather and air quality features |
| [`top_weather_air_quality_correlations.csv`](advanced/outputs/tables/top_weather_air_quality_correlations.csv)        | Ranked weather-air quality relationships               |
| [`air_quality_by_humidity_level.csv`](advanced/outputs/tables/air_quality_by_humidity_level.csv)                      | Air quality summary grouped by humidity level          |
| [`weather_air_quality_correlation_heatmap.png`](advanced/outputs/figures/weather_air_quality_correlation_heatmap.png) | Heatmap of weather and air quality correlations        |
| [`pm25_by_humidity_level.png`](advanced/outputs/figures/pm25_by_humidity_level.png)                                   | Average PM2.5 by humidity level                        |

---

# 4.3 Feature Importance Analysis

## Feature Importance Analysis Purpose

Feature importance analysis was performed to understand which features had the strongest 
influence on daily average temperature forecasting.

This helps interpret the forecasting models and identify which time-series features were most useful.

---

## Feature Importance Methods Used

Three feature importance techniques were applied:

| Method                               | Description                                                           |
| ------------------------------------ | --------------------------------------------------------------------- |
| Random Forest Feature Importance     | Uses feature importance values from a trained Random Forest model     |
| Gradient Boosting Feature Importance | Uses feature importance values from a trained Gradient Boosting model |
| Permutation Feature Importance       | Measures performance decrease when each feature is randomly shuffled  |

Using multiple techniques made the feature importance analysis more reliable.

---

## Feature Importance Results

The top features were:

| Method                               | Top Feature           |
| ------------------------------------ | --------------------- |
| Random Forest Feature Importance     | `temp_rolling_mean_3` |
| Gradient Boosting Feature Importance | `temp_rolling_mean_3` |
| Permutation Feature Importance       | `temp_lag_1`          |

These results show that recent past temperature values were very important for forecasting daily average temperature.

---

## Feature Importance Interpretation

The most important features were lag and rolling temperature features.

This makes sense because weather conditions are usually related to recent past weather conditions.

The result supports the forecasting methodology because the model relied on recent 
temperature behavior to predict future daily average temperature.

---

## Feature Importance Visualizations

| Random Forest Feature Importance                                                                   | Gradient Boosting Feature Importance                                                                       |
| -------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| ![Random Forest Feature Importance](advanced/outputs/figures/random_forest_feature_importance.png) | ![Gradient Boosting Feature Importance](advanced/outputs/figures/gradient_boosting_feature_importance.png) |

| Permutation Feature Importance                                                                 |   |
| ---------------------------------------------------------------------------------------------- | - |
| ![Permutation Feature Importance](advanced/outputs/figures/permutation_feature_importance.png) |   |

---

## Feature Importance Output Files

| Output File                                                                                                     | Description                                           |
| --------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| [`random_forest_feature_importance.csv`](advanced/outputs/tables/random_forest_feature_importance.csv)          | Feature importance values from Random Forest          |
| [`gradient_boosting_feature_importance.csv`](advanced/outputs/tables/gradient_boosting_feature_importance.csv)  | Feature importance values from Gradient Boosting      |
| [`permutation_feature_importance.csv`](advanced/outputs/tables/permutation_feature_importance.csv)              | Feature importance values from permutation importance |
| [`random_forest_feature_importance.png`](advanced/outputs/figures/random_forest_feature_importance.png)         | Random Forest feature importance chart                |
| [`gradient_boosting_feature_importance.png`](advanced/outputs/figures/gradient_boosting_feature_importance.png) | Gradient Boosting feature importance chart            |
| [`permutation_feature_importance.png`](advanced/outputs/figures/permutation_feature_importance.png)             | Permutation feature importance chart                  |

---

# 4.4 Spatial and Geographical Analysis

## Spatial and Geographical Analysis Purpose

Spatial and geographical analysis was performed to understand how weather conditions 
differ across locations, countries, climate zones, and geographical regions.

The dataset contains latitude and longitude values, which made it possible to analyze spatial weather patterns.

---

## Spatial Features Used

| Feature               | Purpose                                       |
| --------------------- | --------------------------------------------- |
| `latitude`            | Used to analyze north-south location patterns |
| `longitude`           | Used to analyze east-west location patterns   |
| `country`             | Used for country-level weather comparison     |
| `location_name`       | Used for location-level weather summary       |
| `climate_zone`        | Used for climate-zone comparison              |
| `geographical_region` | Used for regional weather comparison          |

---

## Location-Level Weather Summary

A location-level weather summary was created using:

* Country
* Location name
* Latitude
* Longitude
* Climate zone
* Geographical region

The summary included:

* Average temperature
* Average precipitation
* Average humidity
* Average wind speed
* Average air quality index
* Record count

---

## Country-Level Weather Summary

A country-level weather summary was also created.

This helped identify:

* Hottest countries
* Rainiest countries
* Country-level weather differences
* Geographic variation in weather patterns

Country names were retained exactly as provided in the dataset to preserve consistency 
between raw data, charts, tables, and summary outputs.

---

## Spatial and Geographical Results

The analysis found:

| Result               | Value         |
| -------------------- | ------------- |
| Top hottest country  | Saudi Arabien |
| Top rainiest country | Letonia       |

These names were retained from the original dataset.

---

## Spatial and Geographical Visualizations

| Spatial Temperature Distribution                                                                   | Spatial Precipitation Distribution                                                                     |
| -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| ![Spatial Temperature Distribution](advanced/outputs/figures/spatial_temperature_distribution.png) | ![Spatial Precipitation Distribution](advanced/outputs/figures/spatial_precipitation_distribution.png) |

| Hottest Countries                                                                      | Rainiest Countries                                                                       |
| -------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| ![Hottest Countries Advanced](advanced/outputs/figures/hottest_countries_advanced.png) | ![Rainiest Countries Advanced](advanced/outputs/figures/rainiest_countries_advanced.png) |

---

## Spatial and Geographical Output Files

| Output File                                                                                                 | Description                                                                     |
| ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| [`location_weather_summary.csv`](advanced/outputs/tables/location_weather_summary.csv)                      | Location-level weather summary using country, location, latitude, and longitude |
| [`country_weather_summary.csv`](advanced/outputs/tables/country_weather_summary.csv)                        | Country-level weather summary                                                   |
| [`hottest_countries_advanced.csv`](advanced/outputs/tables/hottest_countries_advanced.csv)                  | Countries with highest average temperature                                      |
| [`rainiest_countries_advanced.csv`](advanced/outputs/tables/rainiest_countries_advanced.csv)                | Countries with highest average precipitation                                    |
| [`spatial_temperature_distribution.png`](advanced/outputs/figures/spatial_temperature_distribution.png)     | Spatial temperature visualization using latitude and longitude                  |
| [`spatial_precipitation_distribution.png`](advanced/outputs/figures/spatial_precipitation_distribution.png) | Spatial precipitation visualization using latitude and longitude                |
| [`hottest_countries_advanced.png`](advanced/outputs/figures/hottest_countries_advanced.png)                 | Top countries by average temperature                                            |
| [`rainiest_countries_advanced.png`](advanced/outputs/figures/rainiest_countries_advanced.png)               | Top countries by average precipitation                                          |

---

# 5. Advanced Assessment Conclusion

The Advanced Assessment was successfully completed.

The advanced anomaly detection section used Isolation Forest to identify unusual weather records. 
A total of 4,444 anomalies were detected, representing 3.00% of the dataset.

The multiple forecasting model section compared several models, including Linear Regression, Ridge 
Regression, Random Forest, Extra Trees, Gradient Boosting, XGBoost, and LightGBM. The best individual 
model was Random Forest Regressor with RMSE 0.9920 and R² Score 0.8805.

The ensemble forecasting section combined top-performing models using simple average and validation-weighted 
ensemble methods. The best final model was the Simple Average Ensemble, which achieved RMSE 0.9839 
and R² Score 0.8825.

The unique analyses section completed climate analysis, environmental impact analysis, feature 
importance analysis, spatial analysis, and geographical pattern analysis.

Overall, the Advanced Assessment demonstrated that the weather dataset could be used not only 
for forecasting but also for deeper climate, environmental, spatial, and geographical insights.

---

# Overall Results Summary

This project successfully completed both the Basic and Advanced Assessment requirements.

The Basic Assessment focused on preparing the dataset, performing exploratory analysis, 
and building a simple forecasting model.

The Advanced Assessment extended the project by applying anomaly detection, comparing 
multiple forecasting models, building ensemble models, and performing deeper climate, 
environmental, feature importance, spatial, and geographical analyses.

---

## Basic Assessment Result Summary

| Area                                   | Result                                      |
| -------------------------------------- | ------------------------------------------- |
| Dataset cleaned                        | Yes                                         |
| Missing values handled                 | Yes                                         |
| Duplicate records checked              | Yes                                         |
| Outliers analyzed                      | Yes                                         |
| Outliers removed                       | No, retained as meaningful weather extremes |
| Normalization applied                  | Yes                                         |
| EDA completed                          | Yes                                         |
| Temperature visualizations generated   | Yes                                         |
| Precipitation visualizations generated | Yes                                         |
| Basic forecasting model built          | Yes                                         |
| Time-series feature used               | `last_updated`                              |
| Basic model used                       | Linear Regression                           |

### Basic Forecasting Performance

| Metric   |  Value |
| -------- | -----: |
| MAE      | 0.4181 |
| RMSE     | 1.0495 |
| R² Score | 0.8663 |

The Basic Linear Regression model performed well and showed that time-based, lag-based, 
and rolling average features were useful for daily average temperature forecasting.

---

## Advanced Assessment Result Summary

| Area                                    | Result                  |
| --------------------------------------- | ----------------------- |
| Anomaly detection completed             | Yes                     |
| Anomaly detection method                | Isolation Forest        |
| Multiple models compared                | Yes                     |
| Best individual model                   | Random Forest Regressor |
| Ensemble model created                  | Yes                     |
| Best ensemble model                     | Simple Average Ensemble |
| Climate analysis completed              | Yes                     |
| Environmental impact analysis completed | Yes                     |
| Feature importance completed            | Yes                     |
| Spatial analysis completed              | Yes                     |
| Geographical pattern analysis completed | Yes                     |

### Advanced Anomaly Detection Results

| Metric                   |   Value |
| ------------------------ | ------: |
| Total records            | 148,125 |
| Total anomalies detected |   4,444 |
| Anomaly percentage       |   3.00% |

### Best Individual Forecasting Model

| Metric   |                   Value |
| -------- | ----------------------: |
| Model    | Random Forest Regressor |
| MAE      |                  0.4182 |
| RMSE     |                  0.9920 |
| R² Score |                  0.8805 |

### Best Ensemble Forecasting Model

| Metric   |                   Value |
| -------- | ----------------------: |
| Model    | Simple Average Ensemble |
| MAE      |                  0.3714 |
| RMSE     |                  0.9839 |
| R² Score |                  0.8825 |

The ensemble model slightly improved performance compared to the best individual model.

---

# Key Findings

The project produced several important findings:

1. The dataset contained no missing values, making it suitable for direct cleaning, analysis, and modeling.
2. Outliers were present in temperature, precipitation, wind speed, and pressure, but they were 
retained because they may represent real weather extremes.
3. Temperature and precipitation patterns varied across countries, locations, and time periods.
4. The `last_updated` column was useful for creating a time-series forecasting structure.
5. Lag features and rolling average temperature features were important for forecasting daily 
average temperature.
6. Random Forest Regressor performed best among individual advanced forecasting models.
7. The Simple Average Ensemble achieved the best final forecasting result.
8. Isolation Forest detected 4,444 unusual weather records.
9. Climate-zone analysis showed weather variation across Tropical, Subtropical, and Temperate zones.
10. Environmental analysis showed the strongest weather-air quality relationship between humidity and ozone.
11. Feature importance analysis showed that recent past temperature values were the most 
influential forecasting features.
12. Spatial and geographical analysis showed that weather conditions differed across locations, 
countries, and geographical regions.

---

# How to Run the Project

## 1. Clone the Repository

```bash
git clone https://github.com/sumanpdneupane/weather_forecasting.git
cd weather_forecasting
```

---

## 2. Create a Virtual Environment

For macOS or Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

For Windows:

```bash
python -m venv .venv
.venv\Scripts\activate
```

---

## 3. Install Required Libraries

```bash
pip install -r requirements.txt
```

---

## 4. Add the Dataset

Place the dataset inside the `data/` folder:

```text
data/GlobalWeatherRepository.csv
```

---

## 5. Run the Notebooks in Order

Run the notebooks in the following order:

```text
basic/01_data_cleaning.ipynb
basic/02_eda.ipynb
basic/03_forecasting.ipynb
advanced/01_advanced_eda_anomaly_detection.ipynb
advanced/02_multiple_forecasting_models.ipynb
advanced/03_ensemble_forecasting.ipynb
advanced/04_unique_analyses.ipynb
```

Running the notebooks in this order is important because later notebooks depend 
on cleaned data and outputs generated by earlier notebooks.

---

# Requirements

The project uses the following main Python libraries:

```text
pandas
numpy
matplotlib
seaborn
scikit-learn
xgboost
lightgbm
jupyter
notebook
```

These dependencies are listed in the `requirements.txt` file.

---

# GitHub Repository Notes

The repository is structured to make the project easy to review.

Important files and folders include:

| File / Folder               | Purpose                                      |
| --------------------------- | -------------------------------------------- |
| `README.md`                 | Full project report and documentation        |
| `requirements.txt`          | Python dependencies                          |
| `.gitignore`                | Files and folders excluded from Git tracking |
| `data/`                     | Dataset location                             |
| `basic/`                    | Basic Assessment notebooks and outputs       |
| `advanced/`                 | Advanced Assessment notebooks and outputs    |
| `basic/outputs/figures/`    | Basic visualization outputs                  |
| `basic/outputs/tables/`     | Basic table and summary outputs              |
| `advanced/outputs/figures/` | Advanced visualization outputs               |
| `advanced/outputs/tables/`  | Advanced table and summary outputs           |

---

# Submission Checklist

Before final submission, the following items should be checked:

| Item                                       | Status   |
| ------------------------------------------ | -------- |
| README includes project overview           | Complete |
| README includes PM Accelerator mission     | Complete |
| README includes Basic Assessment report    | Complete |
| README includes Advanced Assessment report | Complete |
| Dataset description included               | Complete |
| Methodology explained                      | Complete |
| Basic outputs generated                    | Complete |
| Advanced outputs generated                 | Complete |
| Visualizations included in README          | Complete |
| Notebook links added                       | Complete |
| Output file links added                    | Complete |
| Requirements file added                    | Complete |
| `.gitignore` added                         | Complete |
| Repository structure clean                 | Complete |
| Code notebooks run successfully            | Complete |

---

# Final Conclusion

This project successfully demonstrates a complete weather trend forecasting workflow using 
the Global Weather Repository dataset.

The Basic Assessment showed that the dataset could be cleaned, analyzed, visualized, and 
used to build a simple Linear Regression forecasting model.

The Advanced Assessment extended the analysis by detecting anomalies, comparing multiple 
machine learning models, creating ensemble forecasting models, and performing climate, 
environmental, feature importance, spatial, and geographical analyses.

The final ensemble model achieved the best forecasting performance with:

| Metric   |  Value |
| -------- | -----: |
| MAE      | 0.3714 |
| RMSE     | 0.9839 |
| R² Score | 0.8825 |

Overall, the project shows that weather data can be used not only for forecasting daily 
average temperature but also for understanding broader climate patterns, environmental 
relationships, and geographical weather differences.
