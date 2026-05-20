# 🚢 Titanic EDA Project — Exploratory Data Analysis

## 📌 Project Overview
This project performs Exploratory Data Analysis (EDA) on the Titanic dataset
to uncover patterns and trends that influenced passenger survival.
It is the 3rd project in a data science learning series.

---

## 🎯 Objectives
- Analyze the Titanic dataset using statistical summaries
- Identify correlations and key factors influencing survival
- Visualize insights using charts and dashboards
- Present findings in a structured, readable format

---

## 🗂️ Project Structure

titanic-eda-project/
├── titanic_eda.ipynb            # Main analysis notebook
├── titanic_cleaned.csv          # Cleaned dataset (from Project 1)
├── univariate_analysis.png      # Age, Fare, Class, Survival distributions
├── bivariate_analysis.png       # Survival vs Gender, Class, Age, Fare
├── correlation_heatmap.png      # Feature correlation matrix
├── multivariate_class_gender.png  # Survival by Class & Gender
├── age_group_survival.png       # Survival by Age Group
├── eda_dashboard.png            # Final summary dashboard
└── README.md

---

## 🛠️ Technologies Used

- Python 3.x
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📊 Analysis Performed

### 1. Statistical Summary
- Dataset shape, data types, missing values
- Descriptive statistics (mean, median, std)
- Overall survival rate

### 2. Univariate Analysis
- Age distribution
- Fare distribution
- Passenger class count
- Survived vs Not Survived count

### 3. Bivariate Analysis
- Survival by Gender
- Survival by Passenger Class
- Age vs Survival (boxplot)
- Fare vs Survival (boxplot)

### 4. Correlation Heatmap
- Numeric feature correlations
- Identifying strongest predictors of survival

### 5. Multivariate Analysis
- Survival rate by Class AND Gender combined
- Survival by Age Group (Child, Teen, Adult, Middle-aged, Senior)

### 6. Final Dashboard
- Combined 6-panel visual summary of all key findings

---

## 🔑 Key Findings

1. **Gender** — Females had ~74% survival rate vs ~19% for males
2. **Class** — 1st class survived at ~63%, 3rd class only ~24%
3. **Age** — Children had higher survival; elderly passengers fared worse
4. **Fare** — Higher fare positively correlated with survival
5. **Strongest predictors** — Sex, Pclass, and Fare most correlated with Survived
6. **Family Size** — Small families (1-2 members) survived better than solo travelers

---

## 📁 Dataset
- Source: Titanic dataset (cleaned version from Project 1)
- Rows: ~890 passengers
- Key columns: Survived, Pclass, Sex, Age, Fare, SibSp, Parch, Embarked
---
## 👩‍💻 Author
**Pruthika Dobariya**
https://github.com/pruthikadobariya1104-eng/titanic-eda-project
