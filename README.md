# 🚢 Titanic Survival Prediction (Feature Engineering Project)

## 📌 Project Overview
This project analyzes the Titanic dataset to understand survival patterns and build a strong feature engineering pipeline for machine learning.

The goal is to clean the data, create meaningful features, and prepare the dataset for predictive modeling of passenger survival.

---

## 📂 Dataset
The dataset used is from the Kaggle competition:

- Train dataset: `train.csv` (contains target variable `Survived`)
- Test dataset: `test.csv` (used for prediction)

Source: Titanic - Machine Learning from Disaster

---

## 🧠 Objective
- Perform data cleaning
- Handle missing values and outliers
- Engineer new meaningful features
- Encode categorical variables
- Perform feature selection
- Prepare dataset for machine learning models

---

## 🧹 Data Cleaning Steps

- Filled missing `Age` values using median
- Filled missing `Embarked` values using mode
- Dropped `Cabin` due to excessive missing values
- Handled outliers in `Fare` using IQR method
- Standardized `Sex` column values
- Removed duplicate records

---

## ⚙️ Feature Engineering

New features created:

- **FamilySize** = SibSp + Parch + 1
- **IsAlone** = 1 if passenger is alone, else 0
- **Title** extracted from Name (Mr, Mrs, Miss, etc.)
- **AgeGroup** (Child, Teen, Adult, Senior)
- **FarePerPerson** = Fare / FamilySize

---

## 🔄 Feature Transformations

- One-hot encoding applied to:
  - Sex
  - Embarked
  - Title
  - AgeGroup

- Log transformation applied to:
  - Age
  - Fare

---

## 📊 Feature Selection

Feature selection was performed using:

- Correlation analysis (removal of highly correlated features)
- Random Forest feature importance ranking

### Key Important Features:
- Sex
- Pclass
- Fare
- Age
- Title
- FamilySize
- IsAlone

---

## 📈 Key Insights

- Female passengers had a significantly higher survival rate
- Higher class (Pclass 1) passengers survived more
- Passengers traveling alone had lower survival chances
- Family size had a noticeable impact on survival

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## 📁 Project Structure
