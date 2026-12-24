# Predicting Student Performance

I tested how early a student's final grade can be predicted, and whether a model beats a simple guess. The data covers 395 students in math and 649 in Portuguese language at two public schools in Portugal. Some students take both.

**The second-period grade predicted the final grade almost as well as any model.** Before any grades were available, lasso explained very little.

| R^2 | Math | Portuguese |
|---|---|---|
| Baseline: repeat the second-period grade | 0.81 | 0.83 |
| Best model | 0.86 (kNN) | 0.84 (lasso) |
| Lasso, first-period grade only | 0.63 | 0.67 |
| Lasso, no grades | 0.08 | 0.25 |

## How It Works
- Compares linear regression, kNN, lasso and SVM with the baseline
- Analyzes each subject separately
- Averages every score over 25 train and test splits
- Removes earlier grades one at a time to test how early a prediction works

## Run It
Install Python 3, then run:

```
pip install -r requirements.txt
jupyter notebook PortugueseStudents.ipynb
```

## Data
Cortez, P. (2008). [Student Performance](https://doi.org/10.24432/C5TG7T), UCI Machine Learning Repository. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The two files in `data` are unchanged.
