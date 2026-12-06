# BART Ridership Analysis & Prediction

An end-to-end data analytics and machine learning project exploring passenger demand across the San Francisco Bay Area Rapid Transit (BART) system using 2016–2017 ridership data.

The project combines exploratory data analysis, geospatial feature engineering, and regression modeling to identify travel patterns and predict hourly passenger demand between stations during morning commuting hours.

## Project Highlights

| Metric | Value |
|---|---:|
| Ridership records analyzed | 13,285,207 |
| BART stations | 46 |
| Ordered station-pair combinations | 2,116 |
| Morning commuting records | 2,156,360 |
| Final model | LightGBM |
| Test R² | 0.9319 |
| Test MAE | 5.9586 |
| Test RMSE | 14.4385 |

Each ridership record represents a station-pair observation for a particular hour, rather than an individual passenger.

## Project Objectives

- Identify the busiest BART station and the least frequently used route.
- Analyze the best times to travel from Berkeley to San Francisco when passenger demand is lower.
- Identify the busiest day of the week and measure late-night ridership.
- Calculate great-circle distances between BART stations using the Haversine formula.
- Predict hourly passenger demand between stations during morning commuting hours.
- Provide actionable insights for public transportation planning and service optimization.

## Dataset

The project uses the [BART Ridership dataset on Kaggle](https://www.kaggle.com/datasets/saulfuh/bart-ridership), containing ridership and station information.

| File | Description |
|---|---|
| `date-hour-soo-dest-2016.csv` | Hourly origin–destination ridership records for 2016 |
| `date-hour-soo-dest-2017.csv` | Available hourly origin–destination ridership records for 2017 |
| `station_info.csv` | Station abbreviations, names, descriptions, and geographic coordinates |

The notebook downloads the dataset using KaggleHub. The raw data does not need to be uploaded to this repository.

## Project Workflow

### 1. Data Preparation and Exploratory Data Analysis

- Examined data types, dimensions, and missing values.
- Combined 2016 and 2017 ridership records.
- Standardized station abbreviations and merged station metadata.
- Extracted longitude and latitude from station locations.
- Analyzed ridership by station, route, hour, and day of the week.

### 2. Key Analytical Findings

| Question | Finding |
|---|---|
| Busiest origin station | Montgomery St. (MONT), with 16,107,314 passenger entries |
| Least frequently used observed route | Warm Springs / South Fremont → San Bruno, with 40 passenger trips |
| Best daytime travel hour from Berkeley to San Francisco | Approximately 15:00, based on lower observed demand |
| Busiest day of the week | Wednesday, averaging 438,246 passenger trips |
| Late-night ridership (22:00–05:00) | 9,134,925 passenger trips, or 5.38% of all trips |
| Longest great-circle station distance | Millbrae ↔ Pittsburg/Bay Point, approximately 60.59 km |

### 3. Geospatial Feature Engineering

The Haversine formula was used to calculate great-circle distances for all 46 × 46 = 2,116 ordered station-pair combinations, including same-station pairs. These distances were merged into the ridership dataset.

The prediction features were:

- Origin station and destination station
- Hour of the day
- Day of the week
- Month
- Great-circle distance (km)

The target variable was `Throughput`, representing the passenger count in an hourly origin–destination record.

### 4. Morning Commuting Demand

Because trip purpose is unavailable, weekday trips from 06:00 up to, but not including, 10:00 were used as a proxy for morning commuting demand. Trips with the same origin and destination were excluded from modeling.

The dataset was split chronologically rather than randomly:

| Dataset | Period | Records |
|---|---|---:|
| Training | 2016 | 1,610,180 |
| Testing | Available 2017 data (through May 3) | 546,180 |
| Total | Morning commuting subset | 2,156,360 |

One-hot encoding was used for Linear Regression and LightGBM. CatBoost handled the station categories directly.

## Machine Learning Model Performance

Three regression models were evaluated on the 2017 test set using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and the coefficient of determination (R²). Negative predictions were clipped to zero because passenger counts cannot be negative.

| Model | MAE ↓ | RMSE ↓ | R² ↑ |
|---|---:|---:|---:|
| Linear Regression | 15.1180 | 36.7445 | 0.5591 |
| **LightGBM** | 5.9586 | **14.4385** | **0.9319** |
| CatBoost | **5.3477** | 14.4626 | 0.9317 |

**LightGBM was selected as the final model** due to its combination of low RMSE, high R², and short observed training time. CatBoost achieved the lowest MAE.

The LightGBM model explains approximately 93.19% of the variance in the held-out test observations. On average, its absolute prediction error is approximately 5.96 passengers per hourly station-pair record.

## Example Prediction

The selected LightGBM model was used to predict passenger demand for the following scenario:

| Feature | Value |
|---|---|
| Origin | Downtown Berkeley (DBRK) |
| Destination | Montgomery St. (MONT) |
| Time | 08:00–09:00 |
| Day | Monday |
| Month | April |
| Great-circle distance | 14.725 km |
| **Predicted passenger count** | **201** |

## Practical Applications

The findings can support:

- Adjusting train frequency in response to peak-hour demand.
- Improving transportation resource allocation.
- Providing passengers with estimates of crowding and quieter travel periods.
- Supporting future station and transportation investment decisions.

## Limitations and Future Improvements

- Trip purpose is not recorded, so morning passenger demand is a proxy for commuting rather than a verified count of people traveling to work.
- Passenger demand alone cannot determine whether a seat will be available without train capacity, service frequency, and occupancy data.
- Great-circle distances represent geographic separation, not actual rail travel distance.
- The dataset covers a historical period, with only part of 2017 available for testing. Predictions for later periods require validation and updated data.
- Additional features such as public holidays, weather, special events, population and employment density, and service disruptions could improve the model.

## Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Haversine
- Scikit-learn
- LightGBM
- CatBoost
- KaggleHub
- Jupyter Notebook

## Getting Started

Install the required Python packages:

```bash
pip install -r requirements.txt
```

Open the project notebook:

```bash
jupyter notebook BART_Ridership_Analysis_and_Prediction_EN.ipynb
```

Run the cells in order. An internet connection is required to download the dataset, and sufficient memory is needed to process the full dataset.

[View the project notebook](BART_Ridership_Analysis_and_Prediction_EN.ipynb).

## References

- [BART Ridership dataset — Kaggle](https://www.kaggle.com/datasets/saulfuh/bart-ridership)
- [BART official station abbreviations](https://api.bart.gov/docs/overview/abbrev.aspx)
- [BART official station information](https://api.bart.gov/docs/stn/stns.aspx)
