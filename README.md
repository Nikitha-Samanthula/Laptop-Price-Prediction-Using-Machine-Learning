# 💻 Laptop Price Prediction Using Machine Learning

## 📌 Project Overview

This project focuses on predicting laptop prices using Machine Learning regression techniques based on hardware specifications.

The model analyzes different laptop features, including brand, processor speed, RAM size, storage capacity, screen size, and weight, to estimate the expected price of a laptop.

The project follows a complete Machine Learning workflow, from data understanding and preprocessing to model building and deployment using Gradio.

## 🎯 Project Objective

To develop a Machine Learning regression model that predicts laptop prices based on their hardware specifications.

## 📊 Dataset Description

- **Total Records:** 992
- **Total Columns:** 7
- **Input Features:** 6
- **Target Variable:** Price

### Features Used

| Feature | Description |
|---|---|
| Brand | Laptop manufacturer |
| Processor_Speed | Processor speed |
| RAM_Size | RAM capacity |
| Storage_Capacity | Storage capacity |
| Screen_Size | Laptop screen size |
| Weight | Laptop weight |
| Price | Target variable to be predicted |

## 🛠️ Technologies & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Pickle
- Gradio

## 🔄 Project Workflow

### 1. Data Understanding
- Loaded the dataset using Pandas.
- Examined dataset dimensions and column names.
- Checked data types and dataset information.
- Understood the input features and target variable.

### 2. Exploratory Data Analysis (EDA)
- Analyzed numerical feature distributions.
- Used histograms and KDE plots to understand data distribution.
- Used boxplots to examine the spread of numerical features.
- Examined the minimum and maximum laptop prices.
- Explored the available laptop brands.

### 3. Data Preprocessing
- Checked for missing values.
- Checked for duplicate records.
- Converted the categorical Brand column into numerical values using manual mapping.

**Brand Encoding:**
- Lenovo → 0
- Acer → 1
- Asus → 2
- Dell → 3
- HP → 4

### 4. Model Building

Separated the independent variables (X) and dependent variable (Y).

- **X:** Laptop hardware specifications.
- **Y:** Laptop Price.

Split the dataset into training and testing sets using an 80:20 ratio with `random_state=29`.

### 5. Machine Learning Algorithms

Implemented and explored the following regression algorithms:

| Algorithm | Purpose |
|---|---|
| Linear Regression | Predicts price using a linear relationship between features and target |
| K-Nearest Neighbors (KNN) Regressor | Predicts price based on the nearest data points |
| Decision Tree Regressor | Predicts price using feature-based decision rules |

**Selected Model:** Linear Regression

Linear Regression was used in the prediction and deployment stages of the project.

### 6. Model Deployment

- Saved the trained Linear Regression model using Pickle.
- Loaded the saved model for making predictions.
- Created a prediction function using the trained model.
- Developed an interactive user interface using Gradio.
- Enabled users to enter laptop specifications and obtain predicted prices.

## 🚀 Application

The project uses Gradio to provide an interactive interface where users can enter:

- Brand
- Processor Speed
- RAM Size
- Storage Capacity
- Screen Size
- Weight

Based on these inputs, the trained model generates a predicted laptop price.

## 📚 Key Learnings

- Understanding regression problems in Machine Learning.
- Performing exploratory data analysis.
- Handling categorical variables through manual encoding.
- Splitting datasets into training and testing sets.
- Implementing different regression algorithms.
- Saving and loading trained models using Pickle.
- Building interactive Machine Learning applications using Gradio.

## 👩‍💻 Author

**Nikitha Samanthula**

Machine Learning | Data Analytics | Python

