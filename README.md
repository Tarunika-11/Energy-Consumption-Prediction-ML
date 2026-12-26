# Energy Consumption Prediction Using Machine Learning

## Project Overview

This project predicts household electricity consumption using Linear Regression and classifies energy consumption into High and Low categories using Logistic Regression.

The model uses temperature and previous energy consumption as input features.

## Objectives

- Predict household energy consumption.
- Classify consumption as High or Low.
- Evaluate machine learning model performance.
- Visualize actual and predicted consumption.

## Technologies Used

- Python
- Google Colab
- Scikit-learn
- Pandas
- NumPy
- Matplotlib

## Machine Learning Algorithms

### 1. Linear Regression
Predicts numerical energy consumption in kWh.

### 2. Logistic Regression
Classifies energy consumption into High and Low categories.

## Dataset

A sample household electricity dataset containing 20 records.

### Input Features
- Temperature (°C)
- Previous Consumption (kWh)

### Target
- Current Consumption (kWh)

## Model Performance

| Evaluation Metric | Result |
|---|---|
| Linear Regression R² Score | 0.9861 |
| Mean Absolute Error | 0.2165 |
| Mean Squared Error | 0.0611 |
| Logistic Regression Accuracy | 100% |

Results are based on a small sample dataset and five testing records.

## Visualizations

- Actual vs Predicted Energy Consumption
- Temperature vs Energy Consumption
- Prediction Error
- Confusion Matrix
- High Consumption Probability

## How to Run

1. Download the Jupyter Notebook.
2. Open it in Google Colab.
3. Run all the cells.
4. View the predictions and visualizations.

## Future Improvements

- Use a larger real-world electricity dataset.
- Include additional environmental features.
- Compare different machine learning algorithms.
- Develop an interactive prediction dashboard.

## Author

Tarunika P S
