# Real-Time Fraud Detection

## Overview
Scores single transactions. No streaming infrastructure is included.

The project generates 2,000 synthetic records and predicts `is_fraud` (classification). Scores show how well models recover simulated patterns, not real-world performance.

## Features
- Inputs: amount, account_age_days, txns_last_hour, distance_km
- Engineered features: `amount_per_age = amount/account_age_days`, `velocity_amount = txns_last_hour*amount`
- Compares Logistic Regression, Random Forest, Extra Trees and Gradient Boosting
- Picks the best model by 3-fold cross-validated ROC-AUC, then reports held-out test scores
- Saves a leaderboard, results CSV, charts and the best model to `outputs/`
- Streamlit dashboard with prediction form, analytics and CSV download

## Project structure
```
Real-Time-Fraud-Detection/
├── README.md
├── app.py
├── main.py
├── requirements.txt
├── LICENSE
├── .gitignore
├── outputs/.gitkeep
└── src/
    ├── __init__.py
    ├── generate_data.py
    ├── data_loader.py
    └── model.py
```

## Run
Requires Python 3.10 or newer.
```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python -m src.generate_data
python main.py
streamlit run app.py
```

## Tech stack
Python, pandas, NumPy, scikit-learn, Matplotlib, Streamlit, joblib

## Author
Divytosh Upadhyay, [GitHub](https://github.com/Divya-techie-cmd)
