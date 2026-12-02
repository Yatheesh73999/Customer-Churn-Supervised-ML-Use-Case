# Customer Churn Prediction with Supervised Machine Learning

A classification workflow for identifying customers at risk of churn. The notebook cleans a customer dataset, explores churn patterns, compares supervised models, and evaluates the selected model with a held-out test set and cross-validation.

## Dataset

The repository includes both `Supervised_Learning_Messy_Customer_Churn.csv` and the notebook-generated `Cleaned_Customer_Churn.csv`. The project owner confirmed the data is synthetic. The notebook's saved outputs have been cleared so records are not duplicated inside the notebook.

## Run locally

Use Python 3.10 or later. From the project directory:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter notebook customer_churn_supervised_ml.ipynb
```

Run the notebook from top to bottom from the repository root. It reads the source CSV beside the notebook and writes the cleaned CSV there.

## Workflow

1. Inspect and clean missing, duplicate, inconsistent, and invalid values.
2. Explore churn patterns and prepare numeric and categorical features.
3. Use preprocessing pipelines with Logistic Regression, K-Nearest Neighbors, Decision Tree, Random Forest, and AdaBoost classifiers.
4. Compare test metrics and stratified cross-validation F1 scores.
5. Select a model and review its classification report, confusion matrix, and feature importance.

These datasets are small and synthetic, so results are exploratory and do not establish real-world performance.
