# Insurance Claim Prediction

## 📌 Project Overview
This project builds a predictive machine learning model to estimate the probability that a building will experience at least one insurance claim during an insured period. The goal is to support risk assessment and underwriting decisions using building characteristics.

## 🎯 Problem Statement
Given historical insurance data, predict whether a building will have **at least one insurance claim** during the insured period.

- **1** → Building has at least one claim  
- **0** → Building has no claim

---

## 📊 Dataset
- Insurance policy and building characteristics dataset
- Provided as part of a data science capstone project
- Includes numerical and categorical variables related to buildings and occupancy
- Target variable: **Claim**

> Missing values, invalid zeros, and categorical inconsistencies were handled during preprocessing.

---

## 🛠 Tools & Technologies
- Python
- Pandas, NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Jupyter Notebook
- Git & GitHub

---

## 🧠 Machine Learning Workflow
1. Data cleaning and preprocessing  
2. Handling missing values and invalid entries  
3. Exploratory Data Analysis (EDA)  
4. Encoding categorical variables  
5. Feature scaling (where required)  
6. Model training:
   - Logistic Regression
   - Random Forest
   - XGBoost
7. Model evaluation using **ROC-AUC**
8. Model comparison and selection

---

## 📈 Model Evaluation
- **ROC-AUC** was used as the primary metric due to class imbalance in the target variable.
- XGBoost achieved the best overall performance.

---

## 📁 Project Structure
insurance_claim_prediction.ipynb
README.md
.gitignore


---

## 🚀 How to Run the Project
1. Clone the repository
2. Open `insurance_claim_prediction.ipynb`
3. Run all cells sequentially to reproduce results

> Trained model files (`.pkl`) are excluded from version control and can be regenerated from the notebook.

---

## 👤 Author
**Innocent Amadi**