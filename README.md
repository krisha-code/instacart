# Instacart Product Reorder Prediction

## Project Overview

This project predicts whether a customer will reorder a product in their next Instacart order.
The goal is to build machine learning models that learn customer purchasing behavior using historical order data.

## Dataset

Instacart Market Basket Analysis Dataset (Kaggle)

## Machine Learning Workflow

* Data preprocessing and cleaning
* Feature engineering (user, product, and user-product interaction features)
* Train-validation split
* Model training and evaluation
* Hyperparameter tuning using GridSearchCV
* Model comparison

## Models Implemented

* Linear Regression (baseline)
* Logistic Regression
* Decision Tree
* Random Forest
* XGBoost

## Model Comparison

| Model               | Accuracy  | F1 Score  |
| ------------------- | --------- | --------- |
| Logistic Regression | ~0.72     | ~0.77     |
| Decision Tree       | ~0.71     | ~0.75     |
| Random Forest       | ~0.72     | ~0.76     |
| XGBoost             | **~0.73** | **~0.78** |

## Best Model

XGBoost performed the best overall with the highest F1 score and accuracy.

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* XGBoost
* Jupyter Notebook

## Key Insights

* User-product interaction features significantly improved predictions.
* Tree-based models performed better than linear models for this dataset.
* Hyperparameter tuning improved model performance.

## Repository Structure

```
instacart/
│
├── main.ipynb
├── README.md
└── .gitignore
```

## Future Improvements

* Add more behavioral features
* Try LightGBM / CatBoost
* Build a recommendation system based on predictions
