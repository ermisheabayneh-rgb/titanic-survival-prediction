# Titanic Survival Prediction

## Problem
Predict whether a passenger survived the Titanic using their class, sex, age, fare, and family details.

## Data
Kaggle's "Titanic - Machine Learning from Disaster" dataset (891 passengers).

## What I did
1. Explored the data and checked for missing values.
2. Filled missing ages with the median and missing ports with the most common value.
3. Dropped columns that don't help prediction (Cabin, Name, Ticket, PassengerId).
4. Converted text columns to numbers.
5. Split the data into 80% training and 20% testing.
6. Trained and compared two models.

## Results
- Logistic Regression accuracy: 81.0%
- Random Forest accuracy: 79.9%
- The difference is about 2 passengers out of 179, so the models performed about the same.
- Most important features (Random Forest): Fare, Sex, Age

## Limitations
- Small dataset (891 passengers).
- Results come from a single train/test split.

## Next steps
- Create new features (title from Name, family size).
- Try cross-validation and other models.

## Tools
Python, pandas, scikit-learn, Jupyter (Kaggle Notebooks)
