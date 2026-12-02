# Customer Churn Prediction with Supervised Machine Learning

A classification workflow for identifying customers at risk of churn. The notebook cleans a customer dataset, explores churn patterns, compares supervised models, and evaluates the selected model with a held-out test set and cross-validation.

## Privacy

The source dataset contains real customer-level records and is intentionally not included. The notebook’s saved outputs have also been cleared to avoid publishing records or analysis outputs. Do not commit the source CSV or derived customer data.

To run the notebook, place an authorized local copy of `Supervised_Learning_Messy_Customer_Churn.csv` beside it. The `.gitignore` excludes the source and generated cleaned CSV files.

## Run locally

Use Python 3.10 or later. From the project directory:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter notebook customer_churn_supervised_ml.ipynb
```

Run the notebook from top to bottom. If the local dataset is missing, it stops with instructions instead of relying on a machine-specific path.

## Workflow

1. Inspect and clean missing, duplicate, inconsistent, and invalid values.
2. Explore churn patterns and prepare numeric and categorical features.
3. Use preprocessing pipelines with Logistic Regression, K-Nearest Neighbors, Decision Tree, Random Forest, and AdaBoost classifiers.
4. Compare test metrics and stratified cross-validation F1 scores.
5. Select a model and review its classification report, confusion matrix, and feature importance.

This dataset is small, so results are exploratory and should not be used for customer decisions without appropriate privacy review and validation on representative data.
