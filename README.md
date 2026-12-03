# House Price Prediction

This project explores house-price prediction with two Jupyter notebooks and a bundled dataset. Both notebooks load the CSV from `data/house_price_prediction.csv`, so they can be run from the repository root without relying on a machine-specific Desktop path.

## Project contents

- `house_price_supervised_learning.ipynb` compares regression approaches including Linear, Ridge, and Lasso Regression, Decision Tree, Support Vector Regression, K-Nearest Neighbors, Random Forest, and Gradient Boosting.
- `house_price_regression_logistic_knn.ipynb` covers Linear Regression and KNN Regression for price prediction, plus Logistic Regression and KNN Classification for median-based high/low price classes.
- `data/house_price_prediction.csv` contains 2,000 records and 10 columns: `Id`, `Area`, `Bedrooms`, `Bathrooms`, `Floors`, `YearBuilt`, `Location`, `Condition`, `Garage`, and `Price`.

## Setup

Use Python 3.10 or later, then install the project dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Open either notebook from the repository root in Jupyter:

```powershell
jupyter notebook
```

Run the cells in order. The notebooks perform preprocessing, model training, evaluation, and visualizations.
