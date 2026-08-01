# 💳 Credit Risk & Loan Default Intelligence Engine

An enterprise-grade Fintech Credit Scoring & Risk Decisioning Platform engineered to predict borrower default probabilities, convert risk metrics into a standardized 300–850 Credit Score, and provide itemized Explainable AI (SHAP) audit trails for regulatory compliance (FCRA / RBI Guidelines).

---

## 📊 Executive Summary & Key Achievements
* Model Accuracy: Achieved 0.87 ROC-AUC utilizing XGBoost Classifier trained on financial risk profiles.
* Feature Scoring: Implemented Weight of Evidence (WoE) and Information Value (IV) binning to identify top risk drivers (Debt-to-Income, Credit Utilization, Inquiries).
* Regulatory Compliance: Transformed raw ML probabilities into a traditional 300–850 Credit Scorecard scale for credit underwriters.
* Model Explainability (XAI): Integrated SHAP (SHapley Additive exPlanations) waterfall analysis to eliminate black-box decisioning and generate human-readable rejection reasons.

---

## 🏗️ Technical Pipeline & Architecture

1. Raw Borrower Data Ingestion (Financial & Credit History Attributes)
2. WoE & IV Feature Scoring Engine (Rank-orders Predictive Strength)
3. XGBoost Risk Classifier (Predicts Probability of Default - PD)
4. Credit Scorecard Engine (Transforms PD to 300-850 Standard Scale)
5. SHAP Audit Engine (Generates Itemized Regulatory Rejection Explanations)
6. Interactive Underwriter Simulator (In-Notebook Real-time Testing)

---

## 🛠️ Tech Stack
* Core Language: Python 3.10+
* Data Processing & Analytics: Pandas, NumPy
* Feature Engineering: Category Encoders, Weight of Evidence (WoE), Information Value (IV)
* Machine Learning: XGBoost, Scikit-Learn
* Explainable AI (XAI): SHAP (SHapley Additive exPlanations)
* Interactive Prototyping: IPyWidgets, Matplotlib

---

## 📈 Key Methodology & Financial Metrics

### 1. Weight of Evidence (WoE) & Information Value (IV)
WoE measures the predictive strength of an independent feature in relation to the target default variable. Features are filtered using Information Value (IV) thresholds:
* IV < 0.02: Unpredictive (Dropped)
* 0.1 to 0.3: Medium Predictive Strength
* > 0.3: High Predictive Strength (Retained for Modeling)

### 2. Credit Scorecard Transformation
Raw default probabilities (P) are mapped to a standardized credit scale (300 to 850) using log-odds transformation:
* Credit Score = 850 - (P * 550)
* Score >= 650: Approved (Low Risk)
* Score < 650: Rejected (High Risk / Auto-Decline)

---

## 🚀 How to Run Locally

1. Clone this repository:
   git clone https://github.com/YOUR_GITHUB_USERNAME/Credit-Risk-Loan-Default-Intelligence-Engine.git

2. Open in Google Colab or Jupyter:
   Upload Credit_Risk_Intelligence_Engine.ipynb and run all cells.

---
*Developed for High-Value Financial Data Science & Analytics Portfolios.*
