# Cancer-drug-prediction
## Objective

Cancer cell lines can respond differently to the same drug, and experimentally testing many drug-cell line combinations can be costly. This project compares regression models as a computational way to estimate drug response and help prioritize combinations for further research.

## Dataset and features

The dataset described for this project contains **41,280 observations** and **16 variables**. Four biological or drug-related predictors are selected:

- Cancer type
- Drug name
- Putative drug target
- Associated biological pathway

The target variable is `LN_IC50`.

## Method

1. Categorical predictors are converted to numeric features with `OneHotEncoder(handle_unknown="ignore")`.
2. The data is divided into 80% training and 20% test sets.
3. The following regression models are trained and evaluated:
   - Decision Tree Regression
   - K-Nearest Neighbors (KNN) Regression
   - Support Vector Regression (SVR)
4. Predictions on the held-out test set are assessed using MAE, MSE, RMSE, and R².

Feature scaling with `StandardScaler` was not used because the encoded features are binary (0/1).

## Test-set results

| Model | MAE | MSE | RMSE | R² |
|---|---:|---:|---:|---:|
| Decision Tree | 1.45 | 3.31 | 1.82 | 0.59 |
| KNN | 1.05 | 1.96 | 1.40 | 0.76 |
| SVR | **1.01** | **1.87** | **1.37** | **0.78** |

SVR performed best among the three reported models, with the lowest MAE, MSE, and RMSE and the highest R². A predicted-versus-actual plot can be used to inspect how closely predictions follow the perfect-prediction diagonal.

## Potential applications

The predictions may help researchers prioritize drug-cancer combinations for laboratory screening, explore drug repurposing, and guide further precision oncology research. They are computational estimates and are not clinical treatment recommendations.

## Future work

Potential extensions include incorporating gene expression, mutation data, drug properties, and patient data, then assessing whether these features improve accuracy and biological relevance.
