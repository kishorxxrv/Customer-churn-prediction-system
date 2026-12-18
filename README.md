Telco Customer Churn Prediction

A machine learning web app that predicts whether a telecom customer is likely to churn, shows the risk level, and suggests a retention action.

Live demo: https://customerchurn99.streamlit.app/

Overview

Keeping an existing telecom customer costs far less than acquiring a new one. This app turns a customer's demographics, services and contract details into a churn probability, a risk level (Low, Medium, High) and a recommended retention step, so a service team can act before the customer leaves.

Features
Interactive calculator: enter customer details and get the churn probability instantly
Risk categories: Low, Medium or High, based on probability thresholds
Probability chart built with Plotly
Retention recommendations per customer profile (for example, a contract upgrade or a service incentive)
Class imbalance handled with SMOTE during training
How it works
Prediction flow
Low
Medium
High
Customer details entered in Streamlit
Encode categorical features
XGBoost model
Churn probability
Risk level
Low risk
Medium risk
High risk
Chart and retention advice
Training pipeline
Telco dataset 7,043 records
EDA
Label encoding and scaling
SMOTE class balancing
Train XGBoost classifier
Evaluate
Save model and encoders with Joblib
Tech stack
Area	Tools
Interface	Streamlit
Model	XGBoost
Preprocessing	Scikit-learn, Imbalanced-learn (SMOTE)
Data and charts	Pandas, NumPy, Plotly, Matplotlib, Seaborn
Persistence	Joblib
Dataset

Telco Customer Churn dataset: 7,043 customer records. Target: Churn (Yes / No).

Top predictors: contract type, tenure, monthly and total charges, internet service type, payment method.

Project structure
Customer-churn-prediction-system/
├── churn_app.py                # Streamlit app (entry point)
├── customer_churn.ipynb        # EDA, training and evaluation
├── customer_churn_model.pkl    # Trained XGBoost model
├── churn_encoders.pkl          # Label encoders for categorical features
├── Telco-Customer-Churn.csv    # Dataset
├── requirements.txt
└── README.md
Setup
bash
git clone https://github.com/kishorxxrv/Customer-churn-prediction-system.git
cd Customer-churn-prediction-system

python -m venv venv
# Windows (PowerShell):
#   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process
#   .\venv\Scripts\Activate.ps1
# macOS / Linux:
#   source venv/bin/activate

pip install -r requirements.txt
streamlit run churn_app.py

Open http://localhost:8501.

Author

Kishor Karki - @kishorxxrv
