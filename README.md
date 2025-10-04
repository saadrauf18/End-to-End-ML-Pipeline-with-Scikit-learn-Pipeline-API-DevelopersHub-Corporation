# End-to-End-ML-Pipeline-with-Scikit-learn-Pipeline-API-DevelopersHub-Corporation
📑 Customer Churn Prediction Pipeline (Scikit-learn)
📌 Overview

This project builds an end-to-end Machine Learning pipeline to predict whether a telecom customer will churn (cancel service) using the Telco Customer Churn dataset.
The goal is to create a reusable, production-ready ML pipeline that automates data preprocessing, model training, and evaluation.

🎯 Objectives

Construct a complete ML pipeline using Scikit-learn Pipeline and ColumnTransformer

Apply preprocessing for numerical & categorical features

Train and tune Logistic Regression and Random Forest models

Evaluate model performance with accuracy and classification report

Export the trained pipeline for future reuse with joblib

🛠️ Tech Stack

Python 3

pandas, NumPy – data processing

Scikit-learn – pipelines, modeling, evaluation

joblib – model serialization

Matplotlib / Seaborn (optional for visualization)

📂 Repository Structure
├── Task2_TelcoChurn_Pipeline.ipynb   # Colab notebook (training + evaluation)
├── telco_churn_pipeline.pkl           # Saved best pipeline model
├── README.md                          # Project documentation

⚡ How to Run
1️⃣ Clone the repository
git clone https://github.com/yourusername/telco-churn-pipeline.git
cd telco-churn-pipeline

2️⃣ Install dependencies
pip install -U scikit-learn pandas joblib

3️⃣ Run the notebook in Google Colab or locally

Enable GPU/CPU runtime (not required but recommended).

Execute all cells in Task2_TelcoChurn_Pipeline.ipynb.

The notebook will:

Download the Telco Customer Churn dataset

Build preprocessing steps

Train Logistic Regression and Random Forest models

Tune hyperparameters via GridSearchCV

Evaluate performance

Save the best pipeline as telco_churn_pipeline.pkl

📊 Results Summary
Model	Best Params (Example)	CV Accuracy	Test Accuracy
Logistic Regression	C=1.0	~0.80	~0.79
Random Forest	n_estimators=200, max_depth=10	~0.83	~0.82

(Replace these with your actual results from GridSearchCV and classification_report.)

✨ Key Features

Fully automated preprocessing (encoding + scaling)

Integrated model selection and hyperparameter tuning

Easy deployment via serialized .pkl file

Modular design for real-world production use

📈 Example Output
Best Random Forest Params: {'n_estimators': 200, 'max_depth': 10}
Accuracy on Test Data: 0.82

              precision    recall  f1-score   support
0 (No Churn)       0.85      0.88      0.86      1033
1 (Churn)          0.66      0.61      0.63       374

📌 Author

Developed as part of the AI/ML Engineering Advanced Internship by DevelopersHub Corporation 
