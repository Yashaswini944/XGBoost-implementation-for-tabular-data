### XGBoost Classifier on Tabular Data

This project demonstrates how to apply XGBoost (Extreme Gradient Boosting) to a simulated tabular dataset for a binary classification task. XGBoost is known for its high performance, scalability, and ability to handle structured data efficiently. The implementation highlights model training, prediction, and evaluation using standard machine learning workflows.

### 📌 Project Overview

The goal of this project is to:

Generate a synthetic tabular dataset suitable for classification

Train an XGBoost model using optimized gradient boosting

Evaluate model performance using standard metrics

Visualize results with a confusion matrix

### 🧠 Model: XGBoost Classifier

params = {
    'objective': 'binary:logistic',
    'eval_metric': 'logloss',
    'max_depth': 4,
    'eta': 0.1,
    'seed': 42
}

### 🔧 Workflow

Generate synthetic tabular data

Split into training and testing sets

Convert data into XGBoost DMatrix format

Train the XGBoost model

Predict class probabilities and labels

Evaluate using classification metrics

Visualize confusion matrix

### 📦 Dependencies

xgboost

numpy

pandas

scikit‑learn

matplotlib

seaborn
