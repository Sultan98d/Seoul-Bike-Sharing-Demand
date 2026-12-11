# Seoul Bike Sharing Demand Prediction

DATS 6103 – Introduction to Data Mining | Team 5

Sultan Alharbi, Harthik Reddy, Anton Mcdonald

This project evaluates hourly bike rental predictions using
observed weather and calendar features during functioning
hours in Seoul.

The objective is to understand rental demand and help
bike-sharing operators allocate bicycles, manage resources,
and prepare for periods of high and low demand.

## Files

- `analysis.ipynb`: analysis, models, evaluation and conclusions.
- `SeoulBikeData.csv`: original UCI dataset, required in the
  same directory as the notebook.
- `draft_report.md`: draft project report.
- `requirements.txt`: Python dependencies.
- `team-seoul-report.html`: final project report containing
  the methodology, results, visualizations and conclusions.

## Run the Analysis

1. Clone the repository and open its root directory.
2. Ensure `SeoulBikeData.csv` is present. If missing,
   download the original CSV from the
   [UCI dataset page](https://archive.ics.uci.edu/dataset/560/seoul+bike+sharing+demand).
3. Install dependencies:
   `python -m pip install -r requirements.txt`.
4. Open `analysis.ipynb` in Jupyter or VS Code, select
   the environment with the installed dependencies,
   and run all cells from top to bottom.

The evaluation uses a chronological holdout covering
October–November 2018. Weather inputs are observed
conditions, not forecasts.

## Models Evaluated

- Hourly Average Baseline
- Linear Regression
- Random Forest Regression
- Log Linear Regression

Model performance is evaluated using Root Mean Squared
Error (RMSE) and Mean Absolute Error (MAE). Moving block
bootstrap is used to estimate confidence intervals
while accounting for temporal dependence.

## Key Findings

- Linear Regression achieved the lowest prediction errors
  among all evaluated models.
- Categorical hour encoding and weekday/weekend features
  substantially improved prediction performance.
- Random Forest tended to underestimate rental demand
  during the autumn testing period.
- Paired bootstrap confidence intervals supported the
  improvement of Linear Regression over the hourly
  average baseline during the testing period.
- Further validation on independent data is needed
  before applying the model in real-world operations.

## Final Report

Download and open `team-seoul-report.html` in a web
browser to view the complete analysis, visualizations,
model results, uncertainty analysis, and conclusions.

## Dataset Source

UCI Machine Learning Repository – Seoul Bike Sharing
Demand Dataset.

https://archive.ics.uci.edu/dataset/560/seoul+bike+sharing+demand
