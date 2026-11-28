
# 🩺 Kidney Disease Detection and Stage Prediction

### Machine Learning-Based Chronic Kidney Disease Detection and Stage Classification

---

## 📌 Project Overview

This project focuses on detecting Chronic Kidney Disease (CKD) and predicting its stages using Machine Learning algorithms.

The system uses two Machine Learning models:

- **Logistic Regression:** For binary CKD detection (Yes/No).
- **XGBoost:** For CKD stage prediction (Stage 1 to Stage 5).

The project analyzes clinical and lifestyle-related features to identify CKD and classify its stages.

---

## 🎯 Project Objectives

- Detect the presence of Chronic Kidney Disease.
- Predict the stage of kidney disease.
- Analyze clinical and lifestyle-related health parameters.
- Apply Machine Learning algorithms for disease prediction.
- Evaluate model performance using different evaluation metrics.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Google Colab | Development Environment |
| Pandas | Data Processing |
| NumPy | Numerical Operations |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Scikit-learn | Machine Learning |
| XGBoost | Stage Classification |

---

## 📂 Dataset Description

The dataset contains clinical and lifestyle-related features.

### Clinical Features
- Serum Creatinine
- GFR
- Blood Urea Nitrogen (BUN)
- Serum Calcium
- Blood Pressure
- Hematuria
- Oxalate Levels
- Urine pH
- ANA
- C3/C4

### Lifestyle Features
- Physical Activity
- Diet
- Water Intake
- Smoking
- Alcohol Consumption
- Painkiller Usage
- Family History
- Weight Changes
- Stress Level

---

## ⚙️ Project Workflow

1. Data Collection
2. Data Preprocessing
3. Data Cleaning
4. Exploratory Data Analysis
5. Feature Encoding
6. Data Splitting
7. Model Training
8. Model Evaluation
9. CKD Detection
10. CKD Stage Classification

---

## 🤖 Machine Learning Models

### 1. Logistic Regression – CKD Detection

- Used for binary classification.
- Predicts whether CKD is present or absent.
- Uses balanced class weights and feature scaling.

### 2. XGBoost – CKD Stage Prediction

- Used for multiclass classification.
- Predicts CKD stages from Stage 1 to Stage 5.
- Uses clinical and lifestyle-related features.

---

## 📊 Model Performance and Results

| Model | Prediction Task | Accuracy |
|---|---|---:|
| Logistic Regression | CKD Detection | 97.5% |
| XGBoost | CKD Stage Prediction | 99.61% |

The models are evaluated using accuracy, precision, recall, F1-score and confusion matrices.

*Note: Accuracy values represent previously reported experimental results. Refer to the notebook for complete evaluation details.*

---

## 📈 Project Output and Visualizations

### 1. Logistic Regression – CKD Detection

![Logistic Regression Output](https://github.com/shahana12-s/Kidney-Disease-Stage-Prediction/blob/main/Screenshot%202026-11-28%20134122.png?raw=true)

### 2. XGBoost – CKD Stage Prediction

![XGBoost Output](https://github.com/shahana12-s/Kidney-Disease-Stage-Prediction/blob/main/Screenshot%202026-11-28%20134355.png?raw=true)

### 3. Model Accuracy Comparison

![Model Accuracy Comparison](https://github.com/shahana12-s/Kidney-Disease-Stage-Prediction/blob/main/Screenshot%202026-11-28%20134418.png?raw=true)

### 4. Model Performance Visualization

![Model Performance Visualization](https://github.com/shahana12-s/Kidney-Disease-Stage-Prediction/blob/main/Screenshot%202026-11-28%20134432.png?raw=true)

---

## 💻 Sample Prediction Output

### CKD Detection

```text
Input: Patient Clinical Features

Predicted Result: CKD / No CKD
```

### CKD Stage Prediction

```text
Input: Patient Clinical Features

Predicted CKD Stage: Stage 1 / Stage 2 /
                     Stage 3 / Stage 4 / Stage 5
```

*The above is an illustrative output format, not an actual patient prediction.*

---

## 📁 Project Structure

```text
Kidney-Disease-Stage-Prediction/
│
├── Kidney_Disease_Prediction.ipynb
│
├── updated_ckd_dataset_with_stages.csv
│
├── README.md
│
└── Screenshots/
    ├── Screenshot 2026-11-28 134122.png
    ├── Screenshot 2026-11-28 134355.png
    ├── Screenshot 2026-11-28 134418.png
    └── Screenshot 2026-11-28 134432.png
```

---

## 🚀 How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/shahana12-s/Kidney-Disease-Stage-Prediction.git
```

### Step 2: Open Google Colab

Upload the downloaded Jupyter Notebook (`.ipynb`) to Google Colab.

### Step 3: Upload the Dataset

Upload the CSV dataset to Google Colab and update the file path if required.

### Step 4: Install Required Libraries

```python
!pip install pandas numpy scikit-learn xgboost matplotlib seaborn
```

### Step 5: Execute the Notebook

Run all notebook cells to perform data preprocessing, model training, evaluation and prediction.

---
