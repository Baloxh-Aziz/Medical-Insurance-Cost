# Medical Insurance Cost Prediction — ANN

## Overview

This project uses an Artificial Neural Network (ANN) to predict medical
insurance charges for an individual, based on personal and health-related
factors. This is a regression problem since the target variable (charges)
is a continuous numeric value.
## Results

MAE      : 3698.71
MSE      : 26319044.98
R2 Score : 0.82

## Observations

The model achieved an R² score of 0.82, meaning it explains about 82% of the
variation in medical insurance charges, which is a strong result.

The Mean Absolute Error (MAE) is $3,698.71, meaning the model's predictions
are off by about $3,700 on average from the actual insurance cost.

Increasing the number of training epochs from 10 to 50 significantly
improved performance. With only 10 epochs, the model had not converged and
produced a negative R² score, showing it had not learned meaningful patterns
yet. After training longer, the loss decreased properly and the model fit
the data much better.

The smoker feature is likely one of the strongest predictors of insurance
charges, since smokers typically have significantly higher medical costs
than non-smokers.

Overall, the ANN was able to capture the relationship between age, BMI,
smoking status, and other features to reasonably predict medical insurance
charges.
