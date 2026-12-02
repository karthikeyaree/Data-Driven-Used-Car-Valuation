# 🚗 Data-Driven Used Car Valuation and Intelligent Recommendation System Using Machine Learning
 Dashborad link : https://eclectic-gumdrop-320193.netlify.app
 
 Google colab:https://colab.research.google.com/drive/1KxFtRsXz-cOSfpUA8N7JCNO33Cru2-6P#scrollTo=ZUhqt_uifuwx
## 📌 Project Overview

This project focuses on predicting the selling prices of used cars using Machine Learning algorithms. It analyses vehicle details such as manufacturing year, kilometres driven, fuel type, transmission, seller type and previous ownership to estimate a car's market value.

The system also aims to provide intelligent price recommendations, car comparisons and market insights through interactive dashboards and a web application.

## 🎯 Project Objectives

- Predict used-car selling prices using Machine Learning.
- Analyse factors that influence used-car prices.
- Perform data cleaning and exploratory data analysis.
- Compare multiple Machine Learning regression algorithms.
- Identify the best-performing prediction model.
- Develop an interactive Power BI dashboard.
- Build a Streamlit application for price prediction.
- Provide smart car recommendations and comparison features.

## 📂 Dataset Information

**Dataset:** CarDekho Used Car Dataset

**Dataset size:** 2,000 records before cleaning.

**Original columns:** 8

| Column | Description |
|---|---|
| Car_Name | Name of the car |
| Manufacturing_Year | Year of manufacture |
| Selling_Price | Selling price of the car |
| Kilometers_Driven | Total kilometres driven |
| Fuel_Type | Type of fuel |
| Seller_Type | Category of seller |
| Transmission | Manual or Automatic |
| Previous_Owners | Previous ownership category |

**Target Variable:** `Selling_Price`

## ⚙️ Project Workflow

### 1. Dataset Understanding
- Loaded the CarDekho dataset.
- Examined dataset dimensions and column names.
- Analysed numerical and categorical variables.
- Identified the target variable.

### 2. Data Cleaning
- Checked missing values.
- Identified and removed duplicate records.
- Checked invalid numerical values.
- Cleaned unnecessary spaces in text columns.
- Prepared the dataset for further analysis.

### 3. Exploratory Data Analysis (EDA)
- Selling price distribution.
- Brand-wise average selling price.
- Manufacturing year vs selling price.
- Kilometres driven vs selling price.
- Fuel type analysis.
- Transmission analysis.
- Seller type analysis.
- Previous owner analysis.
- Correlation heatmap.

### 4. Feature Engineering

Created additional features:

| New Feature | Description |
|---|---|
| Brand | Extracted car brand from car name |
| Car_Age | Calculated car age |
| KM_Per_Year | Average kilometres driven per year |
| Price_Category | Budget, Mid-Range and Premium |
| Usage_Category | Low, Medium and High Usage |

### 5. Machine Learning Model Building

Implemented four regression algorithms:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor
4. Gradient Boosting Regressor

The dataset was divided into:
- 80% Training Data
- 20% Testing Data

Categorical variables were transformed using One-Hot Encoding.

### 6. Model Evaluation and Comparison

Evaluated the models using:

- MAE – Mean Absolute Error
- RMSE – Root Mean Squared Error
- R² Score – Coefficient of Determination

The best-performing model is selected based on test-set performance.

### 7. Power BI Dashboard

Planned dashboard pages:

- Executive Overview
- Used Car Market Analysis
- Machine Learning Model Performance

### 8. Streamlit Web Application

Planned application features:

- User input for car specifications.
- Used-car selling price prediction.
- Interactive prediction interface.
- Estimated selling price display.

### 9. Smart Recommendation and Car Comparison

Planned additional features:

- Budget-based car recommendations.
- Comparison between two cars.
- Predicted price comparison.
- Smart price recommendation based on asking price.

### 10. Final Report and Viva Preparation

- Project documentation.
- Algorithm explanations.
- Model evaluation results.
- Dashboard screenshots.
- Application demonstration.
- Viva questions and answers.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data processing |
| NumPy | Numerical operations |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| Scikit-learn | Machine Learning |
| Jupyter Notebook | Development environment |
| Power BI | Interactive dashboard |
| Streamlit | Web application |
| Git & GitHub | Version control and project hosting |

## 📁 Project Structure

```text
Used-Car-Price-Prediction/
│
├── Dataset/
│   ├── car_dekho_2000_records.csv
│   └── cleaned_used_car_data.csv
│
├── Notebooks/
│   └── Used_Car_Price_Prediction.ipynb
│
├── Models/
│   └── best_used_car_model.pkl
│
├── Dashboard/
│   └── Used_Car_Dashboard.pbix
│
├── App/
│   └── app.py
│
├── Reports/
│   └── Project_Report.pdf
│
├── model_evaluation_results.csv
├── requirements.txt
└── README.md
```

## 🚀 Installation and Execution

### 1. Clone the repository

```bash
git clone https://github.com/your-username/Used-Car-Price-Prediction.git
```

### 2. Navigate to the project directory

```bash
cd Used-Car-Price-Prediction
```

### 3
