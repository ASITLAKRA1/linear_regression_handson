# linear_regression_handson
Performed Linear Regression on an Insurance dataset to predict medical charges based on features like age, BMI, smoking status, and region. Conducted data preprocessing, EDA, model training, and performance evaluation using R² and RMSE.

# 🏥 Insurance Charges Prediction using Linear Regression

This project demonstrates an end-to-end implementation of a **Linear Regression model** to predict medical insurance charges based on customer demographic and health-related attributes.

The goal of this project is to understand how regression models are built, evaluated, and validated in real-world business scenarios.

---

## 📌 Problem Statement

Insurance companies determine medical charges based on various factors such as:

* Age
* BMI
* Smoking status
* Number of children
* Region
* Gender

This project builds a machine learning model to predict **insurance charges** using these features.

---

## 🛠️ Technologies & Libraries Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn
* Statsmodels

---

## 📊 Project Workflow

### 1️⃣ Import Required Libraries

All necessary Python libraries for data manipulation, visualization, and modeling were imported.

---

### 2️⃣ Data Reading & Exploration (EDA)

* Loaded the insurance dataset
* Checked dataset shape and structure
* Performed statistical summary
* Visualized feature distributions
* Analyzed correlation between variables
* Detected and removed outliers

Exploratory Data Analysis helped in understanding:

* Relationship between smoking and charges
* Impact of BMI on insurance cost
* Age vs medical expenses trend

---

### 3️⃣ Data Preprocessing

* Handled categorical variables using encoding techniques
* Checked for missing values
* Split dataset into training and testing sets

---

### 4️⃣ Model Building – Linear Regression

Applied the **Linear Regression algorithm** on the processed dataset.

Steps included:

* Training the model on training data
* Making predictions on test data

---

### 5️⃣ Model Evaluation

The regression model was evaluated using the following performance metrics:

* **R² Score**
* **Adjusted R²**
* **Mean Squared Error (MSE)**
* **Root Mean Squared Error (RMSE)**

These metrics helped measure model accuracy and prediction error.

---

### 6️⃣ Multicollinearity Check (VIF)

To ensure model reliability, Variance Inflation Factor (VIF) was calculated to detect multicollinearity among independent variables.

This step improves:

* Model stability
* Interpretability
* Statistical reliability

---

## 📈 Key Learnings

* Understanding the complete Machine Learning lifecycle
* Importance of Exploratory Data Analysis
* Detecting and handling outliers
* Evaluating regression models properly
* Checking multicollinearity using VIF
* Translating business problems into ML problems

---

## 🚀 Future Improvements

* Apply Regularization (Ridge & Lasso Regression)
* Feature engineering for better accuracy
* Hyperparameter tuning
* Compare with other regression algorithms

---

## 📂 How to Run the Project

1. Clone the repository
2. Install required libraries:

   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn statsmodels
   ```
3. Open the Jupyter Notebook:

   ```bash
   jupyter notebook
   ```
4. Run `Linear_Regression_Handson.ipynb`

---

## 👨‍💻 Author

**Asit Emmanuel Lakra**


* Or optimize this README to look more professional with badges & structure**

