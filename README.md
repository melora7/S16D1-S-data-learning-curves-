# Learning Curves and Polynomial Regression

## Project Overview

This project explores how training data size and model complexity affect the performance of a regression model. Using NBA player statistics, the goal is to understand underfitting, overfitting, and the impact of polynomial features on predictive performance.

The project focuses on predicting `win_rating` using different player statistics and evaluating model performance through cross-validation and learning curves.

## Dataset

The project uses an NBA dataset containing player statistics and performance indicators.

**Features used:**
- `mp`: Minutes played
- `poss`: Possessions
- `do_ratio`: Do ratio
- `pacing`: Pacing

**Target variable:**
- `win_rating`

## Objectives

- Evaluate a baseline Linear Regression model using cross-validation.
- Analyze learning curves to understand model performance as training data increases.
- Investigate the effect of adding more input features.
- Apply Polynomial Regression to capture nonlinear relationships.
- Compare different polynomial degrees to identify an appropriate level of model complexity.
- Examine underfitting and overfitting through learning curves.
- Compare model predictions using Mean Squared Error (MSE).

## Methodology

### 1. Baseline Linear Regression

A Linear Regression model was trained using `mp` as the only feature. Five-fold cross-validation was used to evaluate its performance.

### 2. Learning Curves

Learning curves were generated with different training set sizes to compare training and validation scores and identify potential underfitting.

### 3. Feature Expansion

Additional features (`poss`, `do_ratio`, and `pacing`) were introduced to investigate whether more information could improve predictive performance.

### 4. Polynomial Regression

Polynomial features were generated to capture nonlinear relationships between the input variables and the target.

Different polynomial degrees, from 1 to 10, were evaluated using cross-validation.

### 5. Model Complexity and Overfitting

Learning curves were used to examine the impact of model complexity. Degree-2 and degree-5 polynomial models were compared to illustrate the balance between underfitting and overfitting.

### 6. Model Comparison

Linear Regression and degree-2 Polynomial Regression were compared using Mean Squared Error (MSE).

## Key Concepts

- Linear Regression
- Cross-Validation
- Learning Curves
- Polynomial Features
- Bias and Variance
- Underfitting and Overfitting
- Model Complexity
- Mean Squared Error (MSE)

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Structure

```text
S16D1-S-data-learning-curves-/
│
├── Learning_Curves.ipynb
├── README.md
├── Makefile
├── .gitignore
└── tests/
```

## Conclusion

This project demonstrates how training set size, feature selection, and model complexity influence regression performance.

Learning curves provide insight into whether a model is underfitting or overfitting, while polynomial features offer a way to capture nonlinear patterns.

The exercise highlights the importance of selecting an appropriate model complexity and evaluating models systematically rather than relying on training performance alone.
