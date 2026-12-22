# 🚢 Titanic Survival Prediction Using Machine Learning

## 📌 Project Overview

This project focuses on predicting whether a passenger survived the Titanic disaster using Machine Learning.

A Logistic Regression classification model is developed using Python and Scikit-learn to predict passenger survival based on different passenger characteristics.

## 🎯 Objective

To build a predictive model that classifies passengers into two categories:

- 0 – Did Not Survive
- 1 – Survived

## 📂 Dataset

**Dataset:** Titanic Dataset

**Source:** Kaggle – Yasser H.

Dataset Link: https://www.kaggle.com/datasets/yasserh/titanic-dataset

### Features Used

| Feature | Description |
|---|---|
| Pclass | Passenger class |
| Sex | Passenger gender |
| Age | Passenger age |
| SibSp | Siblings/spouses aboard |
| Parch | Parents/children aboard |
| Fare | Ticket fare |
| Embarked | Port of embarkation |

**Target Variable:** Survived

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Joblib

## ⚙️ Project Workflow

1. Dataset loading and exploration.
2. Exploratory Data Analysis (EDA).
3. Missing value handling.
4. Categorical feature encoding.
5. Feature selection.
6. Train-test splitting (80:20).
7. Feature scaling using StandardScaler.
8. Model training using Logistic Regression.
9. Model evaluation.

## 🤖 Machine Learning Model

**Algorithm:** Logistic Regression

The model was trained using 80% of the dataset and evaluated using the remaining 20%.

## 📊 Model Performance

**Accuracy: 80.45%**

### Classification Report

| Metric | Did Not Survive | Survived |
|---|---:|---:|
| Precision | 0.81 | 0.79 |
| Recall | 0.89 | 0.67 |
| F1-Score | 0.85 | 0.72 |

### Confusion Matrix

| Actual / Predicted | 0 | 1 |
|---|---:|---:|
| 0 | 98 | 12 |
| 1 | 23 | 46 |

## 📈 Key Observations

- The Logistic Regression model achieved 80.45% accuracy.
- The model performed better at identifying passengers who did not survive.
- Survival recall was 67%.
- The model provides a reasonable baseline for Titanic survival classification.

## 🚀 How to Run the Project

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to Project Folder

```bash
cd titanic-survival-prediction
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run Jupyter Notebook

```bash
jupyter notebook
```

Open `titanic_prediction.ipynb` and execute the cells.

## 📁 Project Structure

```text
titanic-survival-prediction/
│
├── dataset/
│   └── Titanic-Dataset.csv
│
├── outputs/
│   ├── titanic_model.pkl
│   └── scaler.pkl
│
├── titanic_prediction.ipynb
├── requirements.txt
├── README.md
└── Titanic_Survival_Prediction_Project_Report.docx
```

## 📝 Conclusion

This project demonstrates the implementation of a basic supervised machine learning classification model using Scikit-learn.

The Logistic Regression model achieved 80.45% accuracy in predicting Titanic passenger survival.

The project provided practical experience in data preprocessing, exploratory data analysis, feature engineering, model training and evaluation.

## 👨‍💻 Author

**Divya Devikar**

Machine Learning | Data Science | Python

---