# Fremont Bridge Traffic Analysis & Forecasting
### Data Science Campus Drive | Task 1 & Task 2

COLLAB : https://colab.research.google.com/drive/1zpmjvyNL4rN70TlVO9jlLDPVcFa8AKf2?usp=sharing


## Project Overview

This project investigates traffic patterns at Seattle's Fremont Bridge using historical hourly counter data from January 2023 to November 2026.

The objective was to go beyond basic data exploration and investigate what the data was actually revealing, identify data-quality problems, uncover meaningful patterns, and forecast daily crossings for the first seven days of December 2026.

The project is divided into two parts:

- **Task 1 – Data Insights:** Exploratory analysis, data-quality investigation and interpretation of traffic patterns.
- **Task 2 – Forecasting:** Seven-day daily crossing forecast, model evaluation and comparison against a seasonal naive baseline.

## Task 1: Data Insights

Rather than treating the dataset as clean and immediately calculating averages, I investigated three issues that could affect the conclusions.



### Key Findings

**1. Identifying a suspected counter failure**

- Identified 133 consecutive hourly zero readings during November 2026.
- Treated the affected readings as a suspected recording failure rather than genuine zero traffic.
- Excluding the affected period changed the November daily average from approximately 2,062 to 2,507 crossings.

**2. Understanding missing observations**

- Identified 15 missing hourly readings.
- Recognised four spring daylight-saving clock changes.
- Retained the valid clock-change days and excluded April 18, 2023, which had 11 missing hourly readings.

**3. Investigating changes in the counting system**

- Identified a sudden change in the West sidewalk share.
- Investigated the historical counter replacement in 2025.
- Avoided interpreting changes between different counter systems as straightforward traffic growth.

### Traffic Insights

| Finding | Result |
|---|---:|
| Higher weekday traffic | 54% more than weekends |
| Busiest month | July |
| July vs December traffic | 2.7 times higher |
| Raw 2026 vs 2023 increase | 39% |

The year-on-year comparison needs to be interpreted carefully because the counting system changed in 2025.

The analysis also identified morning and evening commuting peaks, suggesting that the bridge has distinct daily usage patterns.

## Task 2: Time Series Forecasting

**Objective:** Forecast daily crossings for December 1–7, 2026, using the `Total` column and compare the predictions against a seasonal naive baseline.

### Modelling Approach

The forecasting approach combined:

- Weekday patterns.
- Seasonal and calendar effects.
- Recent historical observations from comparable weekdays.
- Holiday-aware treatment of unusual calendar dates.

The final approach blended a calendar-based model with recent same-weekday historical medians, excluding holidays from the comparable-day calculation.

### Model Evaluation

The model was evaluated through rolling historical forecast tests, comparing predictions against the same-weekday-last-week baseline.

| Evaluation | Seasonal naive | Final model |
|---|---:|---:|
| MAE – all evaluated days | 703 | 546 |
| MAE – holiday-affected days | 1,030 | 601 |

The final model achieved approximately **22% lower average forecasting error** across the full evaluation and approximately **42% lower error** on holiday-affected days.

Forecast ranges were also evaluated against historical prediction errors. The intended 80% ranges covered approximately 85% of the evaluated 2026 observations.

### Final Seven-Day Forecast

| Date | Day | Predicted crossings |
|---|---|---:|
| Dec 1 | Tuesday | 2,776 |
| Dec 2 | Wednesday | 3,099 |
| Dec 3 | Thursday | 3,086 |
| Dec 4 | Friday | 2,200 |
| Dec 5 | Saturday | 1,795 |
| Dec 6 | Sunday | 1,525 |
| Dec 7 | Monday | 2,397 |
| **Total** | | **16,878** |

The forecast reflects higher weekday activity and lower weekend traffic, while accounting for seasonal patterns and the effect of unusual calendar dates.

## Key Takeaways

This project reinforced three important aspects of practical data science:

1. Data quality must be investigated before drawing conclusions.
2. Historical patterns should be interpreted in context, especially when measurement systems change.
3. A forecasting model should be evaluated against a meaningful baseline, not judged by predictions alone.

The most important part of this analysis was not simply building a forecasting model, but questioning the data, testing assumptions and understanding why certain forecasting approaches performed better than others.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Time Series Forecasting
- Exploratory Data Analysis
- Rolling-Origin Backtesting
- Forecast Evaluation (MAE and RMSE)

## Dataset & References

**Dataset:** Fremont Bridge bicycle counter – City of Seattle Open Data.

Dataset period: January 2023 – November 2026.

Additional counter-history context: Seattle Bike Blog, as referenced in the Task 1 report.

## Project Deliverables

- `Task-1.pdf` – Exploratory Data Analysis and Key Insights
- `Task-2.pdf` – Seven-Day Forecasting Report

---
