🚀 Demo: https://customerchurn99.streamlit.app/


📊 TELCO CUSTOMER CHURN PREDICTION & RETENTION PLATFORM

An end-to-end Machine Learning web platform designed to analyze customer demographics, service usage, and contract details to accurately predict churn probability. Built using Python, XGBoost, Scikit-learn, and Streamlit, this application enables business users and service managers to proactively identify at-risk customers and implement tailored retention strategies.

🎯 BUSINESS OVERVIEW & PROBLEM STATEMENT
Customer acquisition costs in the telecommunications sector are significantly higher than customer retention costs. Predicting which customers are likely to cancel their subscriptions allows businesses to deploy proactive retention campaigns, offer targeted discounts, or address service deficits before churn occurs.

This platform automates churn risk analysis by transforming raw customer attributes into actionable risk scores, confidence metrics, and strategic recommendations in real time.

✨ KEY FEATURES

🧮 Interactive Risk Calculator: Real-time evaluation of churn probability based on user-supplied parameters.

🚦 Risk Categorization: Dynamic classification into Low, Medium, or High risk levels based on probability thresholds.

📈 Data Visualization: Interactive probability distribution bar charts built with Plotly.

💡 Prescriptive Insights: Direct retention recommendations tailored to individual customer profiles (e.g., contract upgrades, service incentives).

⚖️ Imbalanced Class Handling: Robust training using SMOTE to handle class skewness effectively.

🛠️ ARCHITECTURE & TECH STACK

🎨 User Interface

Streamlit: Web framework, custom CSS styling, widget controls

🤖 Machine Learning

XGBoost Classifier: Core predictive pipeline

⚙️ Data Preprocessing

Scikit-learn & Imbalanced-learn (SMOTE): Feature scaling, label encoding, class balancing

📊 Data Processing & Visualization

Pandas & NumPy: DataFrame manipulations and vector transformations

Plotly, Matplotlib, & Seaborn: Probability charts and exploratory data analysis

💾 Model Persistence

Joblib: Serialization of model artifacts and categorical encoders

📁 REPOSITORY STRUCTURE

📄 Telco-Customer-Churn.csv: Standard Telco customer dataset (7,043 records)

📓 customer_churn.ipynb: Notebook covering EDA, training, and evaluation

🤖 customer_churn_model.pkl: Serialized XGBoost model artifact

🏷️ churn_encoders.pkl: Label encoders for categorical variables

💻 churn_app.py: Main Streamlit web application entry point

📦 requirements.txt: Environment dependencies

🙈 .gitignore: Git exclusion rules

📑 README.md: Project documentation

⚡ LOCAL SETUP & INSTALLATION

📥 Clone the Repository
git clone [https://github.com/kishorxxrv/Customer-churn-prediction-system.git](https://github.com/kishorxxrv/Customer-churn-prediction-system.git)
cd Customer-churn-prediction-system

🐍 Set Up Virtual Environment

Windows (PowerShell):
python -m venv venv
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process
.\venv\Scripts\Activate.ps1

macOS / Linux:
python3 -m venv venv
source venv/bin/activate

🔌 Install Required Dependencies
pip install -r requirements.txt

🚀 Launch the Streamlit App
streamlit run churn_app.py
Open your browser at http://localhost:8501.

📊 MODEL PERFORMANCE & INSIGHTS

📁 Dataset Size: 7,043 Telco customer records[cite: 1]

🎯 Target Feature: Churn (Yes / No)

🧠 Model Type: XGBoost Classifier[cite: 1]

🔍 Top Predictors:

Contract Type (Month-to-month vs. One/Two-Year)

Tenure Duration (Length of customer association)

Monthly Charges & Total Charges

Internet Service Type (Fiber optic vs. DSL/No Internet)

Payment Method (Electronic check vs. Automatic payments)
