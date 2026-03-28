# USA Housing Linear Regression Model

This project trains a multiple linear regression model to predict house prices using the `USA_Housing.csv` dataset and the notebook `dvenv/linearReg.ipynb`.

## Project Overview

The notebook walks through a basic supervised learning workflow:

- load and inspect the USA Housing dataset
- explore feature relationships with pairplots, histograms, and correlation analysis
- remove the non-numeric `Address` column
- split the data into training and test sets
- train a `LinearRegression` model from `scikit-learn`
- evaluate the model with common regression error metrics
- make a sample prediction for a new house

## Dataset

The dataset contains `5000` rows and the following numeric columns:

- `Avg. Area Income`
- `Avg. Area House Age`
- `Avg. Area Number of Rooms`
- `Avg. Area Number of Bedrooms`
- `Area Population`
- `Price`

`Price` is the target variable. The model uses the first five columns as input features.

## Model

The notebook fits a multiple linear regression model with this structure:

```text
Price =
-2640159.80
+ 21.53 * Avg. Area Income
+ 164883.28 * Avg. Area House Age
+ 122368.68 * Avg. Area Number of Rooms
+ 2233.80 * Avg. Area Number of Bedrooms
+ 15.15 * Area Population
```

### Coefficients

Saved model coefficients from the notebook:

| Feature | Coefficient |
| --- | ---: |
| Avg. Area Income | 21.528276 |
| Avg. Area House Age | 164883.282027 |
| Avg. Area Number of Rooms | 122368.678027 |
| Avg. Area Number of Bedrooms | 2233.801864 |
| Area Population | 15.150420 |

## Exploratory Findings

The strongest correlations with `Price` in the notebook are:

- `Avg. Area Income`: `0.640`
- `Avg. Area House Age`: `0.453`
- `Area Population`: `0.409`
- `Avg. Area Number of Rooms`: `0.336`
- `Avg. Area Number of Bedrooms`: `0.171`

## Evaluation Results

The saved notebook reports these test-set metrics:

- Mean Absolute Error: `82288.22`
- Mean Squared Error: `10460958907.21`
- Root Mean Squared Error: `102278.83`

These values indicate the average prediction error is roughly in the tens of thousands of dollars, with RMSE around `$102k`.

## Example Prediction

For this sample input:

```python
new_house = {
    'Avg. Area Income': [75000],
    'Avg. Area House Age': [5],
    'Avg. Area Number of Rooms': [7],
    'Avg. Area Number of Bedrooms': [4],
    'Area Population': [35000]
}
```

the model predicts:

```text
$1,194,657.93
```

## Requirements

Install the Python packages used in the notebook:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

## How to Run

1. Open the project directory.
2. Start Jupyter:

```bash
jupyter notebook
```

3. Open `dvenv/linearReg.ipynb`.
4. Run the cells in order.

## Files

- `README.md`
- `USA_Housing.csv`
- `dvenv/linearReg.ipynb`
