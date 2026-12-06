# Customer Churn Prediction: Data & Model Versioning with DVC

A small project focused on **versioning data and models with DVC** alongside code in Git. The pipeline generates a synthetic customer dataset, trains a simple churn model, and tracks both the dataset and the trained model with DVC so every model can be traced back to the exact data it was trained on.

The model itself is intentionally minimal: the point of the project is the versioning workflow, not predictive performance.

## What's in the pipeline

1. **`src/generate_data.py`** creates a seeded, reproducible synthetic dataset of 5,000 customers (age, tenure, monthly and total charges, contract type, payment method, support tickets) with a ~26% churn rate. Churn is made more likely for month-to-month contracts, high monthly charges and short tenure.
2. **`src/train.py`** splits the data 80/20 and fits a hand-built rule-based model: the churn rate per contract type, plus thresholds on tenure and monthly charges. It then reports accuracy, precision and recall, and saves the model and metrics.
3. **DVC** tracks `data/raw/customers.csv` and `models/churn_model.pkl`. Git stores only the small `.dvc` pointer files (an MD5 hash and size), while `.gitignore` keeps the actual data and model files out of Git.

## Results

| Metric | Value |
|---|---|
| Accuracy | 0.682 |
| Precision | 0.396 |
| Recall | 0.427 |

Test set: 1,000 customers.

These numbers are deliberately unimpressive. A rule-based model with hand-picked thresholds doesn't beat simply predicting "no churn" for everyone (~74% accuracy at a 26% churn rate). That is the expected result for a placeholder model, and it shows why accuracy alone is a misleading metric on imbalanced data.

## Run it

```bash
git clone https://github.com/lesteryau88/churn-prediction.git
cd churn-prediction
pip install -r requirements.txt

python src/generate_data.py   # writes data/raw/customers.csv
python src/train.py           # trains, evaluates, saves models/churn_model.pkl
```

Both scripts use only the Python standard library. The data generator is seeded, so it recreates the same dataset every time.

### Versioning with DVC

```bash
dvc add data/raw/customers.csv
dvc add models/churn_model.pkl
git add data/raw/customers.csv.dvc models/churn_model.pkl.dvc
git commit -m "Track data and model with DVC"
dvc push
```

The DVC remote in `.dvc/config` pointed to a local folder on the machine where the project was built, so `dvc pull` won't work after cloning. Regenerate the data with `generate_data.py` instead, or point DVC at your own remote with `dvc remote add -d myremote <path-or-url>`.

## Next steps

- Replace the rule-based model with a scikit-learn pipeline (e.g. logistic regression or gradient boosting) and compare it against a majority-class baseline
- Use `dvc.yaml` stages so `dvc repro` reruns only what changed
- Move the remote to cloud storage (S3 or Google Drive) so `dvc pull` works anywhere

For a fuller MLOps pipeline with MLflow experiment tracking, tests, CI/CD and drift monitoring, see [mlops-employee-attrition](https://github.com/lesteryau88/mlops-employee-attrition).
