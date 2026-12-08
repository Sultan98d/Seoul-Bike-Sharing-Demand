# Seoul Bike Sharing Demand Prediction

DATS 6103 – Introduction to Data Mining | Team 5

Sultan Alharbi, Harthik Reddy, Anton Mcdonald

This project evaluates hourly bike rental predictions using observed weather and calendar features during functioning hours in Seoul.

## Files
- `analysis.ipynb`: analysis, models, evaluation and conclusions.
- `SeoulBikeData.csv`: original UCI dataset, required in the same directory as the notebook.
- `draft_report.md`: draft project report.
- `requirements.txt`: Python dependencies.

## Run the analysis
1. Clone the repository and open its root directory.
2. Ensure `SeoulBikeData.csv` is present. If missing, download the original CSV from the [UCI dataset page](https://archive.ics.uci.edu/dataset/560/seoul+bike+sharing+demand).
3. Install dependencies: `python -m pip install -r requirements.txt`.
4. Open `analysis.ipynb` in Jupyter or VS Code, select the environment with the installed dependencies, and run all cells from top to bottom.

The evaluation uses a chronological holdout covering October–November 2018. Weather inputs are observed conditions, not forecasts.
