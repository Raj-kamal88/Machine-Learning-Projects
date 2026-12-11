# Simple Linear Regression Using Python

## About the Project
This project demonstrates Simple Linear Regression using Python. It uses the Least Squares Method and Normal Equations to calculate the best-fit regression line for a given dataset.

## Objective
- Understand the concept of Simple Linear Regression.
- Calculate regression coefficients using Normal Equations.
- Predict values using the fitted regression equation.
- Visualize actual data points and the best-fit regression line.

## Technologies Used
- Python
- NumPy
- Matplotlib
- Jupyter Notebook

## Dataset
The project uses the following sample dataset:

| X | Y |
|---|---|
| 1 | 2 |
| 2 | 4 |
| 3 | 5 |
| 4 | 4 |
| 5 | 5 |

## Methodology
1. Import the required Python libraries.
2. Store the given X and Y values in NumPy arrays.
3. Calculate the required summations.
4. Form the Normal Equations.
5. Solve the equations using `np.linalg.solve()`.
6. Calculate predicted Y values.
7. Plot the actual data points and the regression line.

## Regression Equation
The fitted regression equation is:

**Y = 2.20 + 0.60X**

Where:
- 2.20 is the intercept.
- 0.60 is the slope.

## Visualization
The project generates a graph showing:
- Actual data points.
- Best-fit regression line.
- Coordinates of each data point.

## How to Run
1. Clone or download this repository.
2. Open the Jupyter Notebook.
3. Install the required libraries:

```bash
pip install numpy matplotlib
```

4. Run all notebook cells.

## Project Structure
```text
Simple-Linear-Regression-Using-Python/
│
├── README.md
└── Untitled.ipynb
```

## Conclusion
This project demonstrates how Simple Linear Regression can be implemented using Python and the Least Squares Method. It also provides a graphical representation of the relationship between the independent variable X and dependent variable Y.

## Author
**Raj Kamal**

GitHub: [Raj-kamal88](https://github.com/Raj-kamal88)
