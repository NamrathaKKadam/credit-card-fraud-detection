
# Credit Card Fraud Detection

This project implements a machine learning model to detect fraudulent credit card transactions using a real-world dataset.

## Dataset

- Dataset source: [Kaggle - Fraud Detection](https://www.kaggle.com/datasets/kartik2112/fraud-detection)
- Contains transaction details, merchant info, and customer demographics.

## Features

- Numeric features: amt, lat, long, merch_lat, merch_long, city_pop, zip, unix_time
- Categorical features: merchant, category, gender, state, job
- Target: is_fraud (0 = Legitimate, 1 = Fraud)

## Preprocessing

- Label Encoding for categorical features
- Scaling numeric features
- Handling class imbalance using SMOTE

## Models Used

- Logistic Regression
- Decision Tree
- Random Forest

## Evaluation Metrics

- Precision, Recall, F1-Score
- ROC-AUC, PR-AUC

## Usage

1. Run the notebook Credit_Card_Fraud_Detection.ipynb in Google Colab or locally.
2. The trained model is saved as final_model.joblib.
3. Use the model to predict new transactions.


## Download Pre-trained Model

The trained model can be downloaded [here](https://drive.google.com/your-model-link).


## Requirements

pandas
scikit-learn
imbalanced-learn
joblib
seaborn

## Author

Namratha Kadam
