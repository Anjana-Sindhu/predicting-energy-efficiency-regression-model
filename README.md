# Predicting Energy Efficiency Using Regression Models

This project predicts the energy efficiency of residential building designs using regression models.
The notebook uses the UCI Energy Efficiency dataset (`ENB2012_data.xlsx`) and focuses only on regression because the targets are continuous numeric values.

## Project Goal

The goal is to predict:

- `Y1`: Heating Load
- `Y2`: Cooling Load

from eight building design features:

- `X1`: Relative compactness
- `X2`: Surface area
- `X3`: Wall area
- `X4`: Roof area
- `X5`: Overall height
- `X6`: Orientation
- `X7`: Glazing area
- `X8`: Glazing area distribution

## Regression Model Explanation

This is a regression problem because the model predicts numerical outputs, not categories.
Heating load and cooling load are measured as continuous values, so algorithms are trained to estimate how much energy a building needs for heating and cooling.

The notebook compares several regression approaches:

- **Random Forest Regression**: an ensemble model that combines many decision trees. It performs best in this project because it captures nonlinear relationships between building features and energy load.
- **Ridge Regression**: a linear regression model with L2 regularization. It reduces overfitting by shrinking coefficients but still keeps all features.
- **Lasso Regression**: a linear regression model with L1 regularization. It can reduce some coefficients strongly and is useful for feature selection, although in this dataset it did not remove important features.
- **Linear Regression**: a baseline model used to compare whether simple linear relationships are enough.
- **Polynomial Regression**: extends linear regression by adding interaction and squared feature terms. It improves performance when the relationship between design features and energy load is nonlinear.

The model quality is mainly evaluated using the **R-squared score**:

- A score close to `1.0` means the model explains most of the variation in heating or cooling load.
- A lower score means the model predictions are less accurate.

In the notebook results, Random Forest Regression gives the strongest performance, followed by Polynomial Regression. Ridge and Lasso perform reasonably but are less accurate because the dataset contains nonlinear relationships.

## Files

- `Building_Energy_Efficiency.ipynb`: main notebook containing data analysis, model training, and evaluation.
- `ENB2012_data.xlsx`: dataset used by the notebook.
- `requirements.txt`: Python packages needed to run the notebook.

## How To Run

Create or activate a Python environment, install the requirements, then open the notebook:

```bash
pip install -r requirements.txt
jupyter notebook Building_Energy_Efficiency.ipynb
```

