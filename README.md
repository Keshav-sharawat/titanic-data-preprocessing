Titanic Dataset – Data Preprocessing for Machine Learning (Level 1)
📌 Project Overview

This project focuses on preprocessing a real-world raw dataset to make it suitable for machine learning models. The Titanic dataset is used to demonstrate essential data cleaning and preprocessing techniques commonly applied in ML pipelines.

📊 Dataset Information

Dataset Name: Titanic Dataset

Source: Kaggle

Records: 891

Features: 12 (before preprocessing)

Target Variable: Survived

🎯 Objectives

The main objectives of this task are:

Handle missing values in the dataset

Encode categorical variables into numerical form

Normalize numerical features

Split the dataset into training and testing sets

🔧 Data Preprocessing Steps
1️⃣ Handling Missing Values

Age: Filled using median value to avoid the effect of outliers

Embarked: Filled using mode (most frequent value)

Cabin: Dropped due to excessive missing values

✔ Result: Dataset with no missing values

2️⃣ Encoding Categorical Variables

Categorical columns were converted into numerical form using Label Encoding:

Sex → Male / Female → 0 / 1

Embarked → C / Q / S → Encoded numerically

✔ Result: All features converted into machine-readable format

3️⃣ Feature Scaling

StandardScaler was applied to numerical features:

Age

Fare

This ensures:

Mean = 0

Standard Deviation = 1

✔ Result: Features scaled for better model performance

4️⃣ Train-Test Split

Dataset split into:

Training Set: 80%

Testing Set: 20%

random_state = 42 used for reproducibility

✔ Result: Model-ready dataset

📁 Project Structure
titanic_data_preprocessing/
│
├── data/
│   ├── raw/
│   │   └── titanic_raw_data.csv
│   └── cleaned/
│       └── titanic_cleaned_data.csv
│
├── titanic_data_preprocess.ipynb
└── README.md

🛠️ Tools & Technologies Used

Python

pandas

NumPy

scikit-learn

Google Colab

📈 Final Outcome

✅ Missing values handled

✅ Categorical encoding completed

✅ Feature scaling applied

✅ Dataset split for ML training

The cleaned dataset is now fully prepared for use in machine learning models.