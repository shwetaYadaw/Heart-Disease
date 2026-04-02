# Heart Disease Prediction and Analysis

## Overview
This project focuses on analyzing a heart disease dataset and preparing it for machine learning. It includes Exploratory Data Analysis (EDA), data preprocessing, and feature engineering to understand the factors affecting heart disease.

The goal is to identify important features and build a foundation for prediction models.

---

## Dataset
The dataset contains medical attributes used to predict heart disease:

- **age**: Age of the patient  
- **sex**: Gender  
- **cp**: Chest pain type  
- **trestbps**: Resting blood pressure  
- **chol**: Cholesterol level  
- **fbs**: Fasting blood sugar  
- **restecg**: Resting electrocardiographic results  
- **thalach**: Maximum heart rate achieved  
- **exang**: Exercise induced angina  
- **oldpeak**: ST depression  
- **slope**: Slope of peak exercise ST segment  
- **ca**: Number of major vessels  
- **thal**: Thalassemia  
- **target**: Presence of heart disease (0 = No, 1 = Yes)  

---

## Project Workflow

### 1. Import Libraries
- NumPy, Pandas  
- Matplotlib, Seaborn  
- Scikit-learn  

---

### 2. Data Loading
- Dataset loaded using pandas  
- Checked structure using:
  - `.head()`
  - `.info()`
  - `.describe()`

---

### 3. Exploratory Data Analysis (EDA)

- Count plots for target variable  
- Distribution plots for numerical features  
- Correlation heatmap  
- Analysis of features like age, cholesterol, chest pain  

---

### 4. Data Cleaning

- Checked missing values  
- Removed duplicates (if any)  
- Verified data types  

---

### 5. Feature Engineering

- Converted categorical features into numeric  
- Selected important features  
- Prepared input (X) and output (y)  

---

### 6. Data Splitting

- Split dataset into:
  - Training set  
  - Testing set  

---

### 7. Model Building (if applied)

- Applied basic machine learning models such as:
  - Logistic Regression  
  - Decision Tree  
  - Other classifiers  

---

### 8. Model Evaluation

- Accuracy score  
- Confusion matrix  
- Performance comparison  

---

## Technologies Used

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  

---

## How to Run

1. Install dependencies:
2.  pip install pandas numpy matplotlib seaborn scikit-learn


3. Run the notebook:

jupyter notebook Heart.ipynb


3. Execute all cells step by step

---

## Key Insights

- Chest pain type is a strong indicator of heart disease  
- Maximum heart rate and cholesterol impact prediction  
- Age plays an important role  
- Some features have strong correlation with target  

---

## Conclusion
This project helps in understanding medical data and applying machine learning techniques to predict heart disease. It shows how data preprocessing and EDA improve model performance.

---

## Future Improvements

- Apply advanced models (Random Forest, XGBoost)  
- Hyperparameter tuning  
- Feature selection optimization  
- Deploy model using Flask or Streamlit  
