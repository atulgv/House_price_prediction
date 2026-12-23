# 🏠 House Price Prediction Using Machine Learning

##  Project Overview

This project focuses on predicting house prices using Machine Learning techniques based on various property features such as area, number of bedrooms, bathrooms, parking availability, furnishing status, and other amenities.

The objective is to develop a regression model that can estimate house prices accurately by analyzing the relationship between property characteristics and their selling prices.

The project involves Exploratory Data Analysis (EDA), data preprocessing, feature engineering, model training, hyperparameter tuning, and performance evaluation.

##  Objectives

- Analyze the factors influencing house prices.
- Perform Exploratory Data Analysis (EDA).
- Identify relationships between property features and prices.

##  Dataset Description

The dataset is downloaded from [Kaggle](https://www.kaggle.com/datasets/yasserh/housing-prices-dataset) and contains information about residential properties, including their physical characteristics, available facilities, and selling prices.

### Dataset Features

| Feature | Description |
|---------|-------------|
| price | Selling price of the house (Target Variable) |
| area | Total area of the house |
| bedrooms | Number of bedrooms |
| bathrooms | Number of bathrooms |
| stories | Number of floors |
| mainroad | Whether the house is connected to the main road |
| guestroom | Availability of a guest room |
| basement | Availability of a basement |
| hotwaterheating | Availability of a hot water heating system |
| airconditioning | Availability of air conditioning |
| parking | Number of parking spaces |
| prefarea | Whether the house is located in a preferred area |
| furnishingstatus | Furnishing status (Furnished, Semi-Furnished, Unfurnished) |

### Target Variable

**price**: The selling price of the house.

### Input Features

The remaining 12 columns are used as independent variables to predict house prices.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

##  Project Workflow

### 1. Data Exploration

- Loaded the dataset using Pandas.
- Examined dataset dimensions and column information.
- Analyzed descriptive statistics.
- Checked for missing values and duplicate records.
- Identified numerical and categorical features.

### 2. Exploratory Data Analysis (EDA)

Performed exploratory analysis to understand the relationships between different features and house prices.

Techniques include:

- Distribution plots
- Histograms
- Box plots
- Count plots
- Scatter plots
- Correlation heatmaps

### 3. Statistical Analysis

Applied statistical techniques to investigate relationships between features and house prices.

- Pearson Correlation for numerical features.
- Chi-Square Test for categorical features and categorized prices.
- Correlation analysis for feature selection.

### 4. Data Preprocessing

Preprocessing techniques include:

- Handling missing values where necessary.
- Encoding categorical variables.
- Separating independent and dependent variables.
- Splitting the dataset into training and testing sets.
- Applying StandardScaler for feature scaling.

### 5. Feature Engineering

Polynomial feature transformation was explored to capture nonlinear relationships between house characteristics and prices.

Polynomial Features:

- Degree 2 polynomial transformation.
- Interaction features between independent variables.

Ridge regularization was applied to control model complexity and reduce overfitting.

### 6. Machine Learning Models

The following regression models were evaluated:

#### Linear Regression

Linear Regression was used as a baseline model to establish the relationship between property features and house prices.

#### Polynomial Ridge Regression

Polynomial Ridge Regression combines:

- PolynomialFeatures
- StandardScaler
- Ridge Regression
- Lasso Regression
- ElasticNet Regression

This approach captures nonlinear relationships while using regularization to control overfitting.

### 7. Hyperparameter Tuning

Hyperparameter optimization was performed using cross-validation.

Parameters explored include:

- Polynomial degree
- Ridge regularization strength (alpha)

GridSearchCV was used to identify suitable hyperparameter combinations.

### 8. Model Evaluation

The models were evaluated using:

**R² Score**

Measures how much variation in house prices is explained by the model.

**Mean Absolute Error (MAE)**

Measures the average absolute difference between actual and predicted prices.

**Root Mean Squared Error (RMSE)**

Measures prediction error while penalizing larger errors more heavily.

**Cross-Validation R²**

Measures model performance across multiple training and validation splits.

##  Model Performance

| Model | Test R² | MAE | RMSE |
|-------|---------|-----|------|
| Linear Regression | 0.6631 | 915,955.89 | 1,245,949 |
| Polynomial Ridge Regression | 0.6719 | 907,848.65 | 1,229,625 |

### Cross-Validation Results

| Model | Mean CV R² | Standard Deviation |
|-------|------------|-------------------|
| Linear Regression | 0.6515 | 0.0181 |
| Polynomial Ridge Regression | 0.6825 | 0.0292 |

### Key Observations

- Polynomial Ridge Regression achieved a slightly higher test R² score than Linear Regression.
- Polynomial Ridge Regression also produced lower MAE and RMSE values.
- Cross-validation helped assess the generalization performance of both models.
- Regularization helped control the complexity introduced by polynomial features.

##  Key Learnings

Through this project, I gained practical experience in:

- Regression-based machine learning.
- Exploratory Data Analysis.
- Statistical feature analysis.
- Categorical feature encoding.
- Feature scaling and transformation.
- Polynomial feature engineering.
- Ridge regularization.
- Hyperparameter tuning with GridSearchCV.
- Cross-validation.
- Evaluating and comparing regression models.
- Understanding the trade-off between model complexity and generalization.

##  Future Improvements

- Experiment with Random Forest Regressor.
- Implement Gradient Boosting algorithms.
- Explore XGBoost and CatBoost.
- Apply advanced feature engineering techniques.
- Perform residual analysis.
- Improve prediction accuracy through additional relevant features.
- Deploy the trained model using Streamlit.

##  How to Run the Project

### 1. Clone the Repository

```bash
git clone <repository-url>
```

### 2. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 4. Run the Notebook

Open the project notebook and execute the cells sequentially.

##  Conclusion

This project demonstrates how regression techniques can be applied to predict residential property prices.

Linear Regression provided a useful baseline, while Ridge Regression achieved slightly better predictive performance by capturing nonlinear relationships between housing features.

The project highlights the importance of exploratory analysis, feature engineering, regularization, hyperparameter optimization, and cross-validation in building reliable machine learning models.

##  Author

**Atul Gaurav**

Machine Learning & Data Science Enthusiast

GitHub: [atulgv](https://github.com/atulgv)

Website: [atulgaurav.com](https://atulgaurav.com)

---

⭐ If you found this project useful, consider giving the repository a star!
