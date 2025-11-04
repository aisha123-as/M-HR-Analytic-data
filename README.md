# 🏢 Employee Attrition Data Preprocessing & Feature Engineering

## 📘 Project Overview
This project focuses on **cleaning, preprocessing, and feature engineering** using the **IBM HR Analytics Employee Attrition Dataset**.  
The objective is to prepare the dataset for machine learning models that can predict whether an employee will leave the company.

This project is part of my **4-week Data Science Practice Plan (Week 2: Data Cleaning & Feature Engineering)**.

---

## 📂 Dataset Information
**Source:** [IBM HR Analytics Employee Attrition & Performance (Kaggle)](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)  
**File Used:** `WA_Fn-UseC_-HR-Employee-Attrition.csv`

### Sample Columns
| Column | Description |
|:--|:--|
| Age | Age of the employee |
| Department | Employee department |
| MonthlyIncome | Monthly income of the employee |
| JobRole | Employee’s job role |
| Attrition | Target variable (Yes/No) |

---

## ⚙️ Steps Performed

### 1️⃣ Data Loading & Inspection
- Loaded dataset using **Pandas**
- Checked structure, data types, and missing values

### 2️⃣ Handling Missing Values
- Filled numerical missing values with **median**
- Replaced categorical missing values with **mode**

### 3️⃣ Encoding Categorical Variables
- Applied **Label Encoding** for text-based columns

### 4️⃣ Feature Scaling
- Used **StandardScaler** to normalize numerical features

### 5️⃣ Data Visualization
- Attrition distribution using **Seaborn countplot**
- **Correlation heatmap** to identify relationships
- Department-wise attrition rate visualization

### 6️⃣ Train-Test Split
- Split data into **training (80%)** and **testing (20%)** sets

### 7️⃣ Save Processed Data
- Exported cleaned dataset as `cleaned_employee_attrition.csv`

---

## 📊 Visualizations
- **Attrition Distribution Plot**  
- **Correlation Heatmap of HR Features**  
- **Department-wise Attrition Rate Bar Plot**

---

## 📈 Key Insights
- Employees with lower income and fewer years at the company are more likely to leave.  
- Attrition rate varies slightly by department.  
- Data is now standardized and ready for machine learning.

---

## 🛠️ Tools & Libraries Used
- **Python**
- **Pandas** – Data manipulation
- **NumPy** – Numerical computations
- **Matplotlib & Seaborn** – Visualization
- **Scikit-learn** – Encoding, scaling, and train-test splitting

---

## 🧠 Learnings
- How to preprocess and clean HR data for ML models  
- Handling mixed data types (categorical + numerical)  
- Understanding relationships between employee attributes and attrition  
- Preparing data pipelines for real-world datasets

---

## 📁 Repository Structure
