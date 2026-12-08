<div align="center">

<img src="assets/amdor_logo.png" alt="AMDOR Analytics" width="230">

# CityRide: Predicting Hourly Bike Rental Demand

### Forecasting how many bikes a city will need each hour, so the fleet is in the right place before riders arrive

![Python](https://img.shields.io/badge/Python-3-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Random%20Forest-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Regression](https://img.shields.io/badge/Task-Regression-63A537?style=for-the-badge)
![Google Colab](https://img.shields.io/badge/Google%20Colab-Run%20all-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)

**AMDOR Analytics Data Science Capstone &nbsp;·&nbsp; Project 1 &nbsp;·&nbsp; October 2026**

[**Question**](#the-question) &nbsp;•&nbsp; [**Key results**](#key-results) &nbsp;•&nbsp; [**Evidence**](#the-evidence) &nbsp;•&nbsp; [**Method**](#method) &nbsp;•&nbsp; [**Recommendations**](#recommendations) &nbsp;•&nbsp; [**Limits**](#limits)

</div>

## The question

CityRide runs a bicycle-sharing scheme. Some stations run out of bikes while others fill up, which turns riders away and costs money in vans that move bikes around.

**How many bikes will riders want in each hour, and what drives that demand?**

## Key results

| Question | Answer |
|---|---|
| What data? | UCI Bike Sharing dataset: 17,379 hourly records from Washington, D.C., January 2011 to December 2012, with calendar and weather fields. No missing values and no duplicates. |
| How was it tested? | Trained on the earliest 80% of the timeline and tested on the latest 20% (August to December 2012), the way a real forecast works. |
| Best model | **Random forest** (200 trees). |
| How accurate? | Test **R² 0.885**, **MAE 49.6 bikes**, **RMSE 74.8**. |
| Against the baseline? | Linear regression scored R² 0.564 and MAE 106.2. The decision tree scored R² 0.836 and MAE 57.9. The forest roughly halves the linear model's error. |
| Biggest driver | **Hour of the day.** The two hour features together carry over half of the forest's importance. Temperature, year and working day come next. |
| Do working days differ from weekends? | Yes (Mann-Whitney U, p = 0.0056). Average totals are similar, but the daily shape is different. |
| Average demand | 189.5 rentals per hour (95% CI 186.8 to 192.2). |

## The evidence

**Demand follows commuter routines.** Working days show two peaks, around 8 a.m. and 5 p.m. (about 525 rentals per hour in the evening). Weekends and holidays show one broad peak around 1 p.m. (about 373).

<div align="center">
<img src="assets/01_hourly_demand.png" alt="Average rentals by hour of day" width="700">
</div>

**Flexible models beat the straight-line baseline.** The effect of the hour depends on the type of day, which a single linear relationship cannot express.

<div align="center">
<img src="assets/02_model_comparison.png" alt="Test R squared for linear regression, decision tree and random forest" width="560">
</div>

**Predictions track actual rentals closely,** with some under-prediction of the very busiest hours.

<div align="center">
<img src="assets/03_actual_vs_predicted.png" alt="Random forest actual versus predicted rentals" width="560">
</div>

**Hour of day dominates what the model uses.** Raw hour is 0.375 and its sine form 0.155. Temperature measures follow at about 0.08 each, then year (0.071) and working day (0.056).

<div align="center">
<img src="assets/04_feature_importance.png" alt="Top 15 random forest feature importances" width="680">
</div>

Seasonal and weather patterns from the exploratory analysis are in the [dashboard](assets/05_demand_dashboard.png) and the report. In the report, winter demand is less than half of summer, and light rain or snow cuts rentals by almost half compared with clear skies.

## Method

```mermaid
flowchart LR
    A[17,379 hourly records] --> B[Audit: no missing values or duplicates]
    B --> C[Features: rush hour, weekend, temperature-humidity, hour and month as cycles]
    C --> D[Chronological split 80/20]
    D --> E[Linear, decision tree, random forest]
    E --> F[R2, MAE, RMSE on unseen months]
    F --> G[Feature importance and recommendations]
```

1. **Audit** the data and keep unusually busy hours, since they are genuine commuter peaks.
2. **Prevent leakage** by dropping `casual` and `registered` riders, which add up to the target.
3. **Engineer features.** Rush-hour and weekend flags, a temperature and humidity interaction, and sine and cosine forms of hour and month so 11 p.m. and midnight sit next to each other.
4. **Split by time**, not at random, so the model never sees the future.
5. **Compare three models** and pick the random forest.

## Recommendations

1. **Plan day-ahead, hour by hour.** Forecast each evening and stage bikes at residential stations and transport hubs before 7 a.m. on working days. Use the midday lull to reposition for the 5 p.m. peak.
2. **Run different weekend and working-day schedules.** Shift bikes towards parks and leisure areas from about 10 a.m. at weekends.
3. **Tie fleet size to the weather forecast.** Fewer active bikes in winter and rain. Do maintenance on cold or wet days.
4. **Hold a buffer at peak hours,** because the model slightly under-predicts the busiest hours.
5. **Retrain regularly** (for example monthly) and extend to station-level data.

## Run it

1. Open `CityRide_Bike_Rental_Capstone_Project_1.ipynb` in Google Colab or Jupyter.
2. The data is in `data/` (`hour.csv` and `day.csv`). The notebook can also fetch it from the UCI repository.
3. Run all cells.

## Files

| File | Purpose |
|---|---|
| `CityRide_Bike_Rental_Capstone_Project_1.ipynb` | Full notebook with code, outputs and written decisions |
| `CityRide_Bike_Rental_Report_Amdor_Analytics.pdf` | Seven-page written report with references |
| `data/` | UCI Bike Sharing files (`hour.csv`, `day.csv`, `Readme.txt`) |
| `assets/` | Charts used in this README and the logo |

## Limits

- Data is city-wide hourly totals. Shortages happen at single stations, so the forecast says how many bikes, not where.
- The model was trained on recorded weather. In daily use it would depend on weather forecasts, which add error.
- The test period is late summer to winter of one year. Newer patterns such as electric bikes and post-pandemic travel are not in the data.
- Usage grew from 2011 to 2012, so the model goes stale without fresh data.
- The forest tends to under-predict the very busiest hours.

## References

- Breiman, L. (2001). Random forests. *Machine Learning, 45*(1), 5 to 32.
- Fanaee-T, H. (2013). *Bike sharing* [Data set]. UCI Machine Learning Repository. https://doi.org/10.24432/C5W894
- Pedregosa, F., et al. (2011). Scikit-learn: Machine learning in Python. *Journal of Machine Learning Research, 12*, 2825 to 2830.

The full list is in the report.

## Author

**Ogheneughwe Godwin AKISE**, Data Scientist, AMDOR Analytics capstone

[LinkedIn](https://www.linkedin.com/in/ogheneughwe-akise) · [GitHub](https://github.com/Ogheneughwe) · [X](https://x.com/ogheneughwe)
