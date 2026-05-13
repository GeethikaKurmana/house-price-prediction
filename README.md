# House Price Prediction Using Machine Learning

### Author
Geethika Kurmana  
Master of Data Science, RMIT University

## Project Overview

This project focuses on predicting residential house sale prices using machine learning techniques. The dataset contains various housing-related features such as property size, basement area, garage capacity, number of rooms, overall construction quality, and year built.

The main objective of this project is to analyse housing data, perform data preprocessing and exploratory data analysis (EDA), and build regression models capable of predicting house sale prices accurately.

The project demonstrates a complete end-to-end machine learning workflow including:
- Data cleaning
- Missing value handling
- Exploratory data analysis
- Feature preprocessing
- Regression modelling
- Model evaluation
- Prediction generation

---

## Dataset Source

Dataset used in this project:

https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques

The dataset contains:
- 1460 training observations
- 79 predictive features
- Target variable: `SalePrice`

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Machine Learning Models Used

The following regression models were developed and compared:

1. Linear Regression  
2. Random Forest Regressor  
3. Gradient Boosting Regressor  

---

## Exploratory Data Analysis (EDA)

Several visualisations were created to analyse housing trends and feature relationships, including:

- Sale price distribution
- Missing value analysis
- Correlation heatmap
- Overall quality vs sale price
- Living area vs sale price
- Garage capacity vs sale price
- Basement area vs sale price
- Year built vs sale price

---

## Data Preprocessing

The following preprocessing techniques were applied:

- Missing value handling
- Median imputation for numerical features
- Most frequent value imputation for categorical features
- One-hot encoding for categorical variables
- Train-validation split
- Preprocessing pipelines using Scikit-learn

---

## Model Evaluation Metrics

The models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

### Final Model Performance (Gradient Boosting)

| Metric | Value |
|---|---|
| MAE | 16,535 |
| RMSE | 26,328 |
| R² Score | 0.91 |

The Gradient Boosting Regressor achieved the best overall performance among all evaluated models.

---

## Project Structure

```text
HOUSE-PRICE-PREDICTION/
│
├── data/
│   ├── train.csv
│   ├── test.csv
│   ├── data_description.txt
│   └── sample_submission.csv
│
├── house_price_prediction.ipynb
├── house_price_predictions.csv
├── README.md
└── requirements.txt
```

---

## How to Run the Project

### 1. Clone the repository

```bash
git clone <repository_link>
```

### 2. Install required libraries

```bash
pip install -r requirements.txt
```

### 3. Open Jupyter Notebook

```bash
jupyter notebook
```

### 4. Run the notebook

Open:

```text
house_price_prediction.ipynb
```

Run all cells step by step.

---

## Key Learning Outcomes

This project helped strengthen understanding of:

- Exploratory data analysis
- Regression modelling
- Preprocessing pipelines
- Missing value handling
- Feature relationships
- Machine learning evaluation metrics
- Predictive analytics workflows

---

## Conclusion

This project successfully developed machine learning models capable of predicting residential house prices using housing-related features. Among the evaluated models, Gradient Boosting achieved the strongest predictive performance on the validation dataset.

Overall, the project demonstrates practical machine learning skills using Python and Scikit-learn for real-world predictive modelling tasks.