# 📊 Task 3 – Data Analysis with Pandas
## 📌 Overview

This project demonstrates fundamental data analysis skills using pandas.
It is divided into two parts:

### Creating a custom dataset
Analyzing a real-world dataset (Titanic)
🧩 Part 1: Custom Dataset
🎯 Objective

Create my own dataset using a dictionary and convert it into a DataFrame.

#### ✅ Requirements

5 columns (features)
15 rows
Custom index

#### 🛠️ Example Features

Name
Age
City
Score
Status

### 🚢 Part 2: Titanic Dataset Analysis

#### 📂 Dataset

File used: Titanic-Dataset.csv (from Kaggle)
🔍 Step 1: Data Exploration

Used basic pandas functions:

.head() → view first rows

.info() → check data types & missing values

.describe() → statistical summary

##### 🧹 Step 2: Data Cleaning

Handled missing values:

Age → filled with median
Embarked → filled with mode
Cabin → dropped

Used groupby() to analyze:

Survival rate by gender
Survival rate by passenger class
Average age per class
Survival rate by age group

#### 🔎 Step 4: Filtering

Filtered specific groups:

Female passengers who survived
Children who survived
First-class passengers with high survival

#### 💡 Step 5: Insights

Key Findings:
Gender:
Females were more likely to survive than males

Class:
Higher class (1st class) had better survival rates

Children:
Children had higher chances of survival

Best Survival Combination:
Female + 1st Class had the highest survival rate

#### ⚙️ Tools Used

Python
pandas

#### ▶️ How to Run
pip install pandas

python main.py
