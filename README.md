# Freight Rate Prediction

## Overview

The goal of this project is to predict freight rates for 12,000 loads using historical shipment data and generate a prediction chart for December 2025.

## Approach

- Explored the data to check for missing values, duplicates and unusual values.
- Replaced negative weights with missing values and filled them using the median weight.
- Extracted month, day of the week and weekend information from the date.
- Used January to August data for training and September to October data for testing.
- Compared Linear Regression and CatBoost to find which model performed better.
- Trained the final model on all 48,000 labeled records and generated predictions.

## Model Results

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 196.95 | 654.42 | 0.8161 |
| CatBoost | 111.88 | 634.59 | 0.8271 |

I selected CatBoost because it performed better than Linear Regression and reduced the mean absolute error by approximately 43%.

## How to Run

1. Install the required libraries:

   `pip install -r requirements.txt`

2. Place the provided datasets in the `data` folder.

3. Open Jupyter Notebook:

   `jupyter notebook`

4. Open `solution.ipynb` and run all cells in order.

## Output

- `validation_predictions.csv` – Predictions for all 12,000 loads.
- `december_predictions.csv` – Predictions for December.
- `scorer_results/candidate_december.png` – December chart generated using the provided `score.py`.

## Limitations

I used features that were available in all three datasets so that the same model could be used for both prediction tasks. Since November and December were not part of the training data, the model may not fully capture seasonal changes during these months.