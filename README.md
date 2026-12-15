# econ5200-lab19-random-forests
# Tree-Based Models: Random Forests, XGBoost and SHAP

## Objective
I evaluated the predictive performance of tree-based models and used feature importance and SHAP values to interpret their predictions.

## Methodology
- Identified and corrected a model evaluation error using the California Housing dataset.
- Compared the predictive performance of a decision tree, Ridge regression and random forest.
- Compared impurity-based feature importance (MDI) with permutation importance.
- Tuned random forest hyperparameters using cross-validation.
- Compared the tuned random forest with XGBoost on held-out test data.
- Calculated and visualized SHAP values to interpret XGBoost predictions.
- Completed two rounds of AI prompting to develop a reusable SHAP summary function.

## Key Findings
- I corrected the random forest's reported R² from 0.9735 to 0.8046 by evaluating it on the test set instead of the training set.
- The random forest outperformed the single decision tree and Ridge regression, which achieved test R² values of 0.6228 and 0.5759.
- I found that feature importance rankings depend on the measurement method and cannot establish causal relationships or justify policy recommendations.
- Hyperparameter tuning improved the random forest's test R² to 0.8094.
- XGBoost achieved the highest test R² of 0.8339.
- Latitude was the most important feature according to XGBoost's SHAP values.
- My AI-generated function reproduced all 16 SHAP summary values in each of the three Round 1 verification runs.
