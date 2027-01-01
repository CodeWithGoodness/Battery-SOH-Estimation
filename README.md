# Estimating Lithium-Ion Battery Health from Early Discharge Data

A machine learning model that estimates the state of health of lithium-ion batteries using only the first 1,000 seconds of a discharge, tested on batteries it has never seen.

## Why this matters
Backup power systems in banks, clinics and homes often fail without warning because battery wear goes unnoticed. Measuring capacity directly requires a full discharge, which is impractical in the field. This project explores whether health can be estimated from a short window of ordinary voltage and temperature readings.

## Data
NASA Prognostics Center of Excellence Li-ion Battery Aging Dataset (batteries B0005, B0006, B0007 and B0018): 18650 cells with a rated capacity of 2 Ah, repeatedly charged and discharged at 24°C until they reached end of life.

I parsed the raw MATLAB files into two tables: one row per discharge cycle (636 cycles) and one row per measurement (185,721 readings).

## Method
- **Target:** state of health = measured capacity ÷ rated capacity (2 Ah).
- **Features** from the first 1,000 seconds of each discharge: voltage at 200, 500 and 1,000 s, voltage drop from 200 to 1,000 s, temperature rise, and mean temperature.
- **Avoiding leakage:** I did not use total discharge time as a feature. At constant current, capacity equals current × time, so it would give the answer away.
- **Testing:** leave-one-battery-out. Each model was trained on three batteries and tested on the fourth, repeated for all four.
- **Models:** a baseline linear regression using voltage drop alone, linear regression with all features, Random Forest and XGBoost.

## Results
Mean absolute error in state-of-health percentage points, on each unseen battery:

| Model | B0005 | B0006 | B0007 | B0018 | Average |
|---|---|---|---|---|---|
| Baseline (voltage drop only) | 1.88 | 2.98 | 1.59 | 2.08 | **2.13** |
| XGBoost | 1.77 | 4.11 | 0.67 | 2.80 | 2.34 |
| Random Forest | 1.68 | 4.41 | 0.77 | 3.49 | 2.59 |
| Linear Regression (all features) | 2.61 | 7.93 | 2.44 | 4.07 | 4.26 |

**Key findings**
- How fast the voltage drops early in a discharge is the strongest indicator of battery health (correlation −0.98). Used alone, it estimates health within about 2 percentage points on unseen batteries.
- Tree-based models performed best on B0005 and B0007 but could not predict health outside the range they were trained on. B0006 degraded further (to 57.7%) than any training battery, so XGBoost's predictions flattened at about 64%.
- Adding more correlated features made linear regression worse, not better.

![Predicted vs actual state of health for B0006](pred_vs_actual_B0006.png)

![XGBoost feature importance](feature_importance.png)

## Limitations
- The data comes from lab tests with full, constant-current discharges. Real backup systems see partial discharges, varying loads and simultaneous charging.
- Only four cells of one chemistry, tested at one temperature.
- Capacity temporarily recovers after rest periods, which creates jumps the models only partly capture.

## Next steps
- Build features from partial discharges and net current, to work with real-world data.
- Add charging behaviour and internal resistance as health indicators.
- Test on batteries of other chemistries and temperatures, and on field data from backup power systems.

## Tools
Python, pandas, NumPy, SciPy, scikit-learn, XGBoost, Matplotlib
