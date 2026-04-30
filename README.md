# Heart Disease Prediction

This project implements a complete machine learning pipeline for binary classification of heart disease using the Cleveland Heart Disease dataset.

The goal is to compare the performance of a neural network with classical machine learning models and evaluate their effectiveness on a relatively small clinical dataset.

---

## Project Overview

The pipeline includes:

- Data loading and inspection  
- Data cleaning and preprocessing  
- Feature scaling  
- Neural network training (Deep Learning)  
- Classical machine learning models (Logistic Regression, Random Forest, SVM)  
- Model evaluation using:
  - Accuracy  
  - Classification report  
  - Confusion matrix  
  - ROC curve  
  - ROC-AUC score  
- Cross-validation for robust performance estimation  
- Hyperparameter tuning (Random Forest)

---

## Dataset

The dataset used is the Cleveland Heart Disease dataset, which contains clinical features such as:

- Age  
- Sex  
- Chest pain type  
- Blood pressure  
- Cholesterol  
- Maximum heart rate  
- And other medical indicators  

The task is to predict the presence or absence of heart disease.

---

## Results

- Classical machine learning models achieved performance comparable to the neural network  
- Random Forest provided the best overall performance  
- Cross-validation confirmed model stability across different splits  
- Hyperparameter tuning slightly improved the Random Forest ROC-AUC  

This highlights that **model complexity does not always lead to better performance**, especially for small datasets.

---

## Project Structure
heart-disease-prediction/
│
├── data/
│ └── raw/
│ └── ClevelandData.xlsx
│
├── notebooks/
│ └── heart_disease_prediction.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore


---

## Installation

Clone the repository:

```bash
git clone https://github.com/anto-silve/heart-disease-prediction.git
cd heart-disease-prediction
```

---

## Dependencises
pip install -r requirements.txt




