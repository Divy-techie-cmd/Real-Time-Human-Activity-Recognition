 <div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=230&color=0:050816,30:172554,70:7C3AED,100:06B6D4&text=REAL-TIME%20FRAUD%20DETECTION&fontSize=38&fontColor=ffffff&fontAlignY=38&desc=INTELLIGENT%20TRANSACTION%20RISK%20PREDICTION&descSize=14&descAlignY=60&animation=fadeIn" width="100%"/>

<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=700&size=19&duration=2500&pause=900&color=00D4FF&center=true&vCenter=true&width=850&lines=Welcome+to+Real-Time+Fraud+Detection;Detecting+Suspicious+Transactions+with+ML;Synthetic+Data+%7C+Classification+%7C+Feature+Engineering;Turning+Transaction+Data+into+Risk+Insights" />

<br/>

<img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white"/>
<img src="https://img.shields.io/badge/Streamlit-Dashboard-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white"/>
<img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white"/>

<br/>

<img src="https://img.shields.io/github/stars/Divy-techie-cmd/Real-Time-Fraud-Detection?style=for-the-badge&logo=github&color=yellow"/>
<img src="https://img.shields.io/github/forks/Divy-techie-cmd/Real-Time-Fraud-Detection?style=for-the-badge&logo=github&color=blue"/>
<img src="https://img.shields.io/github/last-commit/Divy-techie-cmd/Real-Time-Fraud-Detection?style=for-the-badge&color=success"/>
<img src="https://img.shields.io/badge/ML-Classification-8B5CF6?style=for-the-badge"/>

<br/><br/>

**An end-to-end machine learning system for identifying potentially fraudulent financial transactions using synthetic transaction data.**

<br/>

<a href="https://github.com/Divy-techie-cmd/Real-Time-Fraud-Detection">
<img src="https://img.shields.io/badge/EXPLORE%20PROJECT-181717?style=for-the-badge&logo=github&logoColor=white"/>
</a>

</div>

---

## 🚨 01. PROJECT OVERVIEW

**Real-Time Fraud Detection** is a machine learning classification project designed to identify potentially fraudulent transactions by analyzing transaction-related characteristics.

The system evaluates transaction amount, account age, recent transaction activity, and geographical distance to predict the probability of fraud.

It demonstrates how feature engineering and supervised machine learning can transform structured financial transaction data into predictive risk insights.

> **Research Disclaimer:** This project uses 2,000 synthetically generated records. It scores individual transactions and does not include live transaction streaming, banking integrations, payment processing, or production fraud monitoring. Predictions demonstrate simulated patterns, not validated real-world fraud detection performance.

---

## ⚡ 02. PROJECT HIGHLIGHTS

<div align="center">

| <img src="https://img.shields.io/badge/2,000-Synthetic%20Records-06B6D4?style=for-the-badge"/> | <img src="https://img.shields.io/badge/4-ML%20Algorithms-8B5CF6?style=for-the-badge"/> | <img src="https://img.shields.io/badge/3--Fold-Cross%20Validation-22C55E?style=for-the-badge"/> |
|:---:|:---:|:---:|
| **Dataset Generation** | **Model Comparison** | **Model Selection** |
| Simulated transactions | Four classification algorithms | ROC-AUC optimization |

</div>

### Key Capabilities

- Generate 2,000 synthetic financial transaction records.
- Engineer transaction velocity and account-age features.
- Compare four machine learning classification algorithms.
- Select the best model using cross-validated ROC-AUC.
- Evaluate model performance on held-out test data.
- Export model results, charts, and trained model artifacts.
- Interactive Streamlit dashboard for transaction risk prediction.
- CSV download for generated results.

---

## 🏗️ 03. SYSTEM ARCHITECTURE

<div align="center">

```mermaid
flowchart TD
    A["💳 Synthetic Transaction Generation"]
    B["📥 Dataset Loading"]
    C["⚙️ Feature Engineering"]
    D["🤖 Classification Model Training"]
    E["🔄 3-Fold Cross Validation"]
    F["🏆 Best Model Selection"]
    G["📊 Test Evaluation"]
    H["💾 Save Model & Results"]
    I["🖥️ Streamlit Dashboard"]
    J["🚨 Fraud Risk Prediction"]

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J

    style A fill:#172554,stroke:#38bdf8,color:#fff
    style B fill:#1e3a8a,stroke:#60a5fa,color:#fff
    style C fill:#312e81,stroke:#818cf8,color:#fff
    style D fill:#4c1d95,stroke:#c084fc,color:#fff
    style E fill:#164e63,stroke:#22d3ee,color:#fff
    style F fill:#064e3b,stroke:#34d399,color:#fff
    style G fill:#713f12,stroke:#facc15,color:#fff
    style H fill:#1e293b,stroke:#94a3b8,color:#fff
    style I fill:#7f1d1d,stroke:#f87171,color:#fff
    style J fill:#134e4a,stroke:#2dd4bf,color:#fff
```

</div>

---

## 🧬 04. DATASET & FEATURE ENGINEERING

The project generates **2,000 synthetic transaction records** representing different simulated financial activity patterns.

### Input Features

| Feature | Description |
|:---|:---|
| `amount` | Transaction amount |
| `account_age_days` | Age of the account in days |
| `txns_last_hour` | Number of transactions in the previous hour |
| `distance_km` | Simulated geographical distance associated with the transaction |

### Engineered Features

| Feature | Formula | Purpose |
|:---|:---|:---|
| `amount_per_age` | `amount / account_age_days` | Transaction amount relative to account age |
| `velocity_amount` | `txns_last_hour * amount` | Combined transaction frequency and amount indicator |

### Prediction Target

<div align="center">

<img src="https://img.shields.io/badge/PREDICTION%20TARGET-is__fraud-8B5CF6?style=for-the-badge"/>

<br/>

<img src="https://img.shields.io/badge/1-FRAUD-EF4444?style=for-the-badge"/>
<img src="https://img.shields.io/badge/0-LEGITIMATE-22C55E?style=for-the-badge"/>

<br/>

**Binary Classification — Fraudulent vs. Non-Fraudulent Transaction**

</div>

---

## 🤖 05. MACHINE LEARNING MODELS

The project evaluates four classification algorithms to identify the best-performing fraud prediction model.

| Algorithm | Model Family | Purpose |
|:---|:---|:---|
| Logistic Regression | Linear Model | Baseline classification |
| Random Forest | Bagging Ensemble | Robust tree-based learning |
| Extra Trees | Randomized Ensemble | Randomized decision trees |
| Gradient Boosting | Boosting Ensemble | Sequential error correction |

### 🏆 Model Training & Selection Pipeline

1. Generate the synthetic transaction dataset.
2. Load and preprocess the data.
3. Perform feature engineering.
4. Train four classification algorithms.
5. Perform 3-fold cross-validation.
6. Compare models using ROC-AUC.
7. Select the best-performing model.
8. Evaluate on held-out test data.
9. Save the trained model and evaluation outputs.

**Evaluation Strategy:** Cross-validated ROC-AUC for model selection, followed by held-out test evaluation.

Actual performance metrics are generated when the training pipeline runs.

---

## 📊 06. TECHNOLOGY STACK

<div align="center">

### Programming Language

<img src="https://skillicons.dev/icons?i=python&theme=dark"/>

### Data Science & Machine Learning

<img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white"/>
<img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white"/>
<img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white"/>
<img src="https://img.shields.io/badge/Joblib-3776AB?style=for-the-badge"/>

### Visualization & Dashboard

<img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white"/>

### Development Tools

<img src="https://skillicons.dev/icons?i=git,github,vscode&theme=dark"/>

</div>

---

## 🖥️ 07. INTERACTIVE STREAMLIT DASHBOARD

The project includes a Streamlit dashboard for exploring synthetic transactions, analyzing model performance, and predicting individual transaction fraud risk.

### Dashboard Features

| Feature | Functionality |
|:---|:---|
| 🎯 Prediction Interface | Enter transaction details and predict fraud risk |
| 📊 Transaction Analytics | Explore synthetic transaction records |
| 📈 Model Evaluation | Compare classification model performance |
| 🚨 Risk Assessment | Display individual transaction prediction |
| 📥 CSV Export | Download generated results |

<div align="center">

### Dashboard Preview

<img src="https://placehold.co/1000x480/0B1020/00D4FF?text=REAL-TIME+FRAUD+DETECTION+DASHBOARD" width="90%" alt="Real-Time Fraud Detection dashboard placeholder"/>

<sub>Replace this placeholder with a screenshot of your actual Streamlit dashboard.</sub>

</div>

---

## 📁 08. PROJECT STRUCTURE

```text
Real-Time-Fraud-Detection/
│
├── README.md
├── app.py
├── main.py
├── requirements.txt
├── LICENSE
├── .gitignore
│
├── outputs/
│   └── .gitkeep
│
└── src/
    ├── __init__.py
    ├── generate_data.py
    ├── data_loader.py
    └── model.py
```

### Main Components

| File | Responsibility |
|:---|:---|
| `app.py` | Streamlit dashboard |
| `main.py` | Training and evaluation pipeline |
| `generate_data.py` | Synthetic transaction generation |
| `data_loader.py` | Data loading and feature engineering |
| `model.py` | Model training and selection |
| `requirements.txt` | Python dependencies |
| `outputs/` | Generated models, charts and results |

---

## 🚀 09. INSTALLATION & EXECUTION

### Prerequisites

- Python 3.10 or newer
- pip
- Git

### Step 1 — Clone Repository

```bash
git clone https://github.com/Divy-techie-cmd/Real-Time-Fraud-Detection.git

cd Real-Time-Fraud-Detection
```

### Step 2 — Create Virtual Environment

```bash
python -m venv .venv
```

### Step 3 — Activate Environment

**Windows**

```bash
.venv\Scripts\activate
```

**macOS / Linux**

```bash
source .venv/bin/activate
```

### Step 4 — Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5 — Generate Synthetic Dataset

```bash
python -m src.generate_data
```

### Step 6 — Train & Evaluate Models

```bash
python main.py
```

### Step 7 — Launch Dashboard

```bash
streamlit run app.py
```

<div align="center">

<img src="https://img.shields.io/badge/PYTHON-READY%20TO%20RUN-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/STREAMLIT-INTERACTIVE%20DASHBOARD-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white"/>

</div>

---

## 📤 10. GENERATED OUTPUTS

After executing `main.py`, the `outputs/` directory stores generated artifacts.

| Artifact | Description |
|:---|:---|
| Model Leaderboard | Classification model comparison |
| Results CSV | Model evaluation results |
| Charts | Generated performance visualizations |
| Best Model | Serialized trained classifier |

---

## 🔮 11. FUTURE ROADMAP

- [ ] Hyperparameter tuning using GridSearchCV and Optuna.
- [ ] SHAP-based model explainability.
- [ ] Precision-recall curve and confusion matrix analysis.
- [ ] Class imbalance handling using SMOTE.
- [ ] Validation with real-world, appropriately authorized transaction datasets.
- [ ] MLflow experiment tracking.
- [ ] FastAPI prediction service.
- [ ] Real-time event-streaming architecture using Kafka.
- [ ] Advanced fraud analytics and monitoring.

---

## 👨‍💻 12. ABOUT THE DEVELOPER

<div align="center">

<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=700&size=27&duration=2500&pause=1000&color=00D4FF&center=true&vCenter=true&width=650&lines=DIVYTOSH+UPADHYAY;AI+ENGINEER;MACHINE+LEARNING+ENTHUSIAST;DATA+SCIENCE+%7C+GENERATIVE+AI"/>

**AI Engineer | Machine Learning | Data Science | Generative AI**

Building practical AI, automation, and data-driven solutions.

<br/>

<a href="https://github.com/Divy-techie-cmd">
<img src="https://img.shields.io/badge/GitHub-FOLLOW%20ME-181717?style=for-the-badge&logo=github"/>
</a>

<a href="https://linkedin.com/in/divytosh-upadhyay-250387290">
<img src="https://img.shields.io/badge/LinkedIn-CONNECT-0A66C2?style=for-the-badge&logo=linkedin"/>
</a>

</div>

---

## ⭐ SUPPORT THIS PROJECT

<div align="center">

<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=700&size=19&duration=2500&pause=1000&color=FACC15&center=true&vCenter=true&width=650&lines=If+you+like+this+project%2C+give+it+a+STAR!;Explore+%7C+Fork+%7C+Contribute+%7C+Innovate"/>

<br/>

⭐ Star this repository.

🍴 Fork the project.

🐛 Report issues.

💡 Suggest improvements.

<br/>

<img src="https://komarev.com/ghpvc/?username=Divy-techie-cmd&repo=Real-Time-Fraud-Detection&style=for-the-badge&color=blueviolet&label=PROJECT+VISITORS"/>

</div>

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:06B6D4,50:4F46E5,100:050816&height=150&section=footer&animation=fadeIn"/>

### ⚡ TURNING TRANSACTION DATA INTO FRAUD INTELLIGENCE.

**BUILT WITH PYTHON • MACHINE LEARNING • DATA SCIENCE**

<sub>© 2026 Divytosh Upadhyay | Real-Time Fraud Detection</sub>

</div>
