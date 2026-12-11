# Multiple Linear Regression Using Python

## About the Project
This project demonstrates Multiple Linear Regression using Python and Scikit-learn. It analyzes the relationship between one dependent variable (Y) and three independent variables (X1, X2, X3).

## Objective
- Understand Multiple Linear Regression.
- Build a regression model using Python.
- Calculate regression coefficients and intercept.
- Evaluate model performance using R² Score and Mean Squared Error.
- Visualize relationships between variables.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Dataset
The project uses a sample dataset containing 20 observations and four variables:

| Variable | Description |
|---|---|
| Y | Dependent Variable |
| X1 | Independent Variable 1 |
| X2 | Independent Variable 2 |
| X3 | Independent Variable 3 |

## Methodology
1. Import the required Python libraries.
2. Create the dataset using Pandas.
3. Separate independent and dependent variables.
4. Create a Multiple Linear Regression model.
5. Train the model using `LinearRegression()`.
6. Predict the output values.
7. Calculate regression coefficients and intercept.
8. Evaluate the model using R² Score and Mean Squared Error.
9. Visualize the results using graphs and a correlation heatmap.

## Regression Equation

The general form of Multiple Linear Regression is:

**Y = a + b1X1 + b2X2 + b3X3**

Where:
- a = Intercept
- b1 = Coefficient of X1
- b2 = Coefficient of X2
- b3 = Coefficient of X3

## Visualizations
The project generates:
- Scatter plots of Y vs X1, X2 and X3.
- Correlation heatmap.
- Actual vs Predicted values graph.

## Model Evaluation
The model is evaluated using:
- R² Score
- Mean Squared Error (MSE)

Note: The current implementation evaluates the model on the same dataset used for training. These are training-set metrics.

## How to Run
1. Clone or download this repository.
2. Open `Multiple_Linear_Regression.ipynb` in Jupyter Notebook.
3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

4. Run all notebook cells.

## Conclusion
This project demonstrates how Multiple Linear Regression can be implemented using Python to analyze the relationship between multiple independent variables and a dependent variable.

## Author
**Raj Kamal**

GitHub: [Raj-kamal88](https://github.com/Raj-kamal88)
