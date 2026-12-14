# Linear Regression Using Gradient Descent

## About the Project
This project demonstrates Linear Regression using the Gradient Descent optimization algorithm in Python.

Gradient Descent is used to find the optimal values of the intercept and slope by minimizing the cost function.

## Objectives
- Understand Linear Regression.
- Implement Gradient Descent.
- Minimize the cost function.
- Visualize loss reduction over iterations.
- Analyze prediction errors using a box plot.

## Technologies Used
- Python
- NumPy
- Matplotlib
- Jupyter Notebook

## Dataset
- 100 randomly generated data points.
- Linear relationship with added random noise.
- Random seed: 42.

## Algorithm
1. Initialize weights w0 and w1 to zero.
2. Calculate predicted values.
3. Calculate prediction errors.
4. Calculate the cost function.
5. Compute gradients.
6. Update weights using Gradient Descent.
7. Repeat for 1000 iterations.

## Cost Function

J = 1/(2m) × Sum of (Predicted Value - Actual Value)²

## Visualizations

### 1. Loss Graph
Shows how the cost decreases over 1000 iterations.

### 2. Error Box Plot
Compares prediction errors at iterations 1, 100, and 1000.

## How to Run

Install the required libraries:

```bash
pip install numpy matplotlib
```

Open the notebook:

`Linear_Regression_Using_Gradient_Descent.ipynb`

Run all cells in Jupyter Notebook.

## Conclusion
The project demonstrates how Gradient Descent minimizes the cost function and improves the predictions of a Linear Regression model.

## Author
Raj Kamal
