# Profit Management Engine: Customer Churn and Retention Prioritization

This project predicts customer churn risk and prioritizes retention spend using a dual-gate framework based on risk and estimated customer value (LTV proxy).

## Business Objective

- Predict probability of churn for each customer
- Estimate customer value using revenue and tenure signals
- Prioritize retention actions where both churn risk and value justify intervention

## Dual-Gate Framework

- Gate 1 (Risk): identify customers above a churn-probability threshold
- Gate 2 (Value): identify customers above an LTV threshold (quantile-based)

## Decision Logic

- High Risk + High Value -> `Retain`
- High Risk + Low Value -> `Let Churn`
- Low Risk + High Value -> `Monitor`
- Low Risk + Low Value -> `Minimal Priority`

## Pipeline Overview

- Data loading and cleaning (Telco churn dataset)
- Feature engineering:
  - Revenue and tenure-based ratios
  - New customer flag and tenure groups
  - Service adoption counts
- Model training and comparison:
  - Logistic Regression
  - Random Forest
  - XGBoost (if installed)
- Scoring and action assignment:
  - Churn probability
  - Estimated LTV (`MonthlyCharges * tenure`)
  - Retention segment and recommendation
- Business reporting:
  - Segment summary and revenue-at-risk insights
  - Churn trend visualizations and retention matrix

## Run

From project root:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r telco_churn/requirements.txt
python telco_churn/churn_pipeline.py \
  --data telco_churn/WA_Fn-UseC_-Telco-Customer-Churn.csv \
  --output-dir telco_churn/outputs
```

Optional thresholds:

```bash
python telco_churn/churn_pipeline.py \
  --data telco_churn/WA_Fn-UseC_-Telco-Customer-Churn.csv \
  --output-dir telco_churn/outputs \
  --churn-threshold 0.60 \
  --ltv-quantile 0.75
```

## Output Artifacts

- `model_comparison.csv`
- `customer_risk_scoring.csv`
- `customer_retention_prioritization.csv`
- `retention_segment_summary.csv`
- `business_insights.txt`
- `confusion_matrix_<best_model>.csv`
- `classification_report_<model>.txt`
- `feature_importance_<best_model>.csv` (if supported by model)
- Charts: churn by contract, churn by tenure group, retention matrix, and top feature importance

## Quick Interpretation

- Use `model_comparison.csv` (ROC-AUC, F1) to choose the best model
- Focus retention budget on `High Risk / High Value` customers
- Use segment and matrix outputs to align marketing and retention strategy with expected financial impact
