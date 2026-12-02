# HemoGuard: Chemotherapy Toxicity Prediction

A machine-learning based academic project for predicting hematologic toxicity after chemotherapy.

## Project Overview

HemoGuard is designed to study the prediction of chemotherapy-related hematologic toxicity using patient and treatment-related data. The project focuses on three major toxicity outcomes:

- Anemia
- Neutropenia
- Thrombocytopenia

The planned workflow includes data preprocessing, feature selection, model training, testing, and evaluation.

## Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

## Project Structure

```text
HemoGuard-Chemotherapy-Toxicity-Prediction/
├── data/
│   └── README.md
├── src/
│   └── train_model.py
├── results/
│   └── README.md
├── requirements.txt
├── .gitignore
└── README.md
```

## Machine Learning Workflow

```text
Dataset
   ↓
Data Preprocessing
   ↓
Feature Selection
   ↓
Train/Test Split
   ↓
Model Training
   ↓
Prediction
   ↓
Evaluation
```

## Models

Add the three models actually used in your project here after confirming them in your implementation.

## How to Run

```bash
pip install -r requirements.txt
python src/train_model.py
```

## Important Note

The repository currently contains a clean starter implementation. Replace the sample/demo data and model configuration with the actual dataset and trained models used in the academic project. Do not upload confidential patient information or personally identifiable medical data.
