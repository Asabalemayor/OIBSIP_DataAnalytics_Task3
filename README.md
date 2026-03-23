#  House Price Prediction using Linear Regression

##  Project Overview

This project focuses on building a machine learning model to predict house prices based on various features such as area, number of bedrooms, bathrooms, and other property characteristics.

The goal is to understand how different factors influence house prices and to develop a predictive model that can estimate prices with reasonable accuracy.

---

##  Objective

* Understanding of linear regression concepts.

* Practical experience in implementing a predictive model.

* Model evaluation and interpretation skills

---

## 📂 Dataset

* Source: [Kaggle Housing Dataset](https://www.kaggle.com/code/ashydv/housing-price-prediction-linear-regression/input?select=Housing.csv)
* The dataset contains information about different houses, including:

| Feature          | Description                   |
| ---------------- | ----------------------------- |
| area             | Size of the house             |
| bedrooms         | Number of bedrooms            |
| bathrooms        | Number of bathrooms           |
| stories          | Number of floors              |
| parking          | Parking capacity              |
| mainroad         | Access to main road (yes/no)  |
| guestroom        | Availability of guest room    |
| basement         | Presence of basement          |
| hotwaterheating  | Hot water system              |
| airconditioning  | Air conditioning availability |
| prefarea         | Preferred area                |
| furnishingstatus | Furnishing status             |
| price            | Target variable (house price) |

---

##  Tools & Technologies

* **Python**
* **Pandas** – Data manipulation
* **NumPy** – Numerical computations
* **Matplotlib & Seaborn** – Data visualization
* **Scikit-learn** – Machine Learning

---

##  Data Preprocessing

The dataset was cleaned and prepared for modelling:

* Checked for missing values (none found)
* Converted categorical variables into numerical format:

  * Binary columns (yes/no) → converted to 1 and 0
  * `furnishingstatus` → converted using one-hot encoding
* Verified data types for compatibility with machine learning models

---

##  Exploratory Data Analysis (EDA)

EDA was performed to understand the data:

* Distribution of house prices analysed using histograms
* Relationship between features and price visualised using scatter plots
* Correlation heatmap used to identify variables

### Key Insights:

* House area has a strong positive relationship with price
* Number of bathrooms and stories also influence price
* Most features show moderate correlation with price

---

##  Model Building

A **Linear Regression model** was developed using the following steps:

1. Selected relevant features
2. Split the dataset into:

   * 80% training data
   * 20% testing data
3. Trained the model using training data
4. Made predictions on test data

---

##  Model Evaluation

The model was evaluated using:

* **Mean Squared Error (MSE)**
* **RMSE**
* **R² Score**

### Results:

* **R² Score:** 0.65
* The model explains approximately **65% of the variation in house prices**

---

##  Visualization

* Scatter plot of **Actual vs Predicted Prices**
* Heatmap showing **relationship between Variables**

These visualisations help assess model performance and relationships between variables.

---

##  Key Findings

* Larger houses tend to have higher prices
* Features like bathrooms, stories, and parking significantly affect price
* The dataset contains realistic variations, including luxury properties

---

##  Conclusion

The Linear Regression model demonstrates a **good predictive performance**, explaining a significant portion of house price variability.

While the model performs well, further improvements can be made by:

* Adding more relevant features
* Applying advanced machine learning models
* Performing feature engineering

---

##  Learning Outcome

Through this project, I gained:

* Understanding of Linear Regression
* Experience in data preprocessing and feature encoding
* Knowledge of model evaluation techniques
* Ability to interpret and visualise machine learning results

---

## Author

**Mayomi Oluwapelumi Adaramola**
Data Analyst 

---
