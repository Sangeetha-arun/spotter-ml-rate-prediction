# Spotter Freight Rate Prediction

## Project Overview

This project develops a machine learning solution to predict freight rates using historical load information, including pickup and delivery locations, distance, equipment type, weight, and other available features.

## Objectives

- Explore and validate the training data.
- Perform preprocessing and feature engineering.
- Train and evaluate regression models.
- Select a model using validation metrics.
- Generate predictions for the supplied validation dataset.
- Produce December freight rate predictions for the assessment's visualization script.

## Models Evaluated

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting Regressor

The final model is selected based on the evaluation results.

## Evaluation Metrics

The models are evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

## Project Structure

- `rate_prediction_script.ipynb` — Data preprocessing, model training, evaluation, and validation predictions.
- `requirements.txt` — Python dependencies.
- `validation_predictions.csv` — Predictions for the supplied validation records.
- `report/` — Assessment report.
- `scorer_results/` — Generated December prediction chart.

## Setup

1. Install a compatible Python version.
2. Clone this repository.
3. Install the required packages:

   `pip install -r requirements.txt`

4. Place the assessment datasets in the expected local data directory, following the assessment instructions.
5. Run the model pipeline

## Data and Reproducibility

The assessment datasets are not included in this repository.
