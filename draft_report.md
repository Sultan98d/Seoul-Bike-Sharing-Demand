# Predicting Hourly Bike-Sharing Demand in Seoul

**Draft report — DATS 6103, Team 5**

Sultan Alharbi, Harthik Reddy, Anton Mcdonald

## Research question
How accurately can hourly bike rental demand in Seoul be predicted using observed weather conditions and temporal factors during functioning hours? Better predictions may support bicycle allocation and resource planning. Success is assessed against an hourly average baseline using MAE and RMSE.

## Data and preparation
The [UCI Seoul Bike Sharing Demand dataset](https://archive.ics.uci.edu/dataset/560/seoul+bike+sharing+demand) contains 8,760 hourly observations and 14 columns, covering December 2017 through November 2018. No missing values or duplicate rows were found. We excluded 295 non-functioning observations (3.37%), leaving 8,465 observations. The target is Rented Bike Count, representing completed rentals rather than total potential demand. Date and hour were combined into a timestamp and sorted chronologically.

## Methodology
The first ten months were used for training (7,152 observations) and October–November 2018 for testing (1,313 observations). Exploratory analysis used training data only. Calendar features are known in advance; weather variables are observed rather than forecast. Date, Datetime and Functioning Day were excluded from the predictors. Categorical predictors were one-hot encoded, and test columns were aligned with training columns.

The baseline uses the training mean rental count for each hour of the day. We compared it with Linear Regression, Random Forest (100 trees, random seed 42), and Linear Regression with a log(1 + count) target transformation. Log-model predictions were transformed back to rental counts before evaluation. RMSE and MAE are reported in bikes.

## Exploratory findings
Training data show morning and evening demand peaks, with the highest demand in the evening. Winter demand is lowest, while summer and autumn demand are higher; autumn is only partially represented in training. Demand generally increases with temperature, with a nonlinear relationship and substantial variation at higher temperatures. See the exploratory figures in the notebook.

## Results
| Model | RMSE | MAE |
|---|---:|---:|
| Hourly Average Baseline | 412.42 | 298.49 |
| Linear Regression | 414.61 | 298.56 |
| Random Forest | 405.27 | 293.29 |
| Log Linear Regression | 473.76 | 320.51 |

Random Forest has the lowest observed errors, but its improvement is modest. Neither linear model outperforms the baseline.

## Uncertainty analysis
A paired moving block bootstrap with 2,000 repetitions and blocks of 24 consecutive retained observations was used on the held-out test set. The estimated improvements (baseline minus Random Forest) are:

| Metric | Improvement | 95% CI |
|---|---:|---|
| RMSE | 7.14 | [-44.31, 60.79] |
| MAE | 5.19 | [-37.49, 50.47] |

Both intervals include zero, so there is insufficient statistical evidence that Random Forest outperforms the baseline. The intervals are conditional on the fitted models and autumn test period.

## Conclusion and limitations
The hourly average baseline remains a competitive and practical approach. The results do not establish a reliable improvement from additional model complexity. The dataset covers only one year, and the test period covers only autumn. Observed weather does not establish day-ahead forecasting performance. Findings apply only during functioning hours, and observed associations do not establish causality. Completed rentals do not measure unmet demand. Bootstrap blocks may not represent uninterrupted hours because closures were excluded.

## Source
UCI Machine Learning Repository, Seoul Bike Sharing Demand dataset. All numerical results in this draft are taken from the current notebook's saved outputs.
