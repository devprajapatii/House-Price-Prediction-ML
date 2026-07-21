# 🏠 House Price Prediction using Machine Learning

An end-to-end Machine Learning project that predicts house prices based on various property features using regression algorithms. This project demonstrates the complete ML workflow, including data preprocessing, exploratory data analysis (EDA), feature engineering, model training, evaluation, and prediction.

---

## 📌 Project Overview

The objective of this project is to build a regression model that accurately predicts the selling price of a house using features such as area, number of bedrooms, bathrooms, parking spaces, furnishing status, and other amenities.

Three regression algorithms were trained and compared:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

---

## 📂 Dataset

- **Dataset:** Housing Price Prediction Dataset
- **Records:** 545
- **Features:** 13
- **Target Variable:** `price`

### Features

- Area
- Bedrooms
- Bathrooms
- Stories
- Main Road
- Guest Room
- Basement
- Hot Water Heating
- Air Conditioning
- Parking
- Preferred Area
- Furnishing Status

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Google Colab

---

## 📊 Exploratory Data Analysis

The following analyses were performed:

- Dataset overview
- Missing value check
- Duplicate value check
- Data type inspection
- Correlation Heatmap
- Area vs Price analysis
- Boxplot for outlier detection
- Feature importance analysis

---

## ⚙️ Machine Learning Workflow

1. Import Libraries
2. Load Dataset
3. Data Cleaning
4. Feature Engineering
5. Exploratory Data Analysis
6. Train-Test Split
7. Model Training
8. Model Evaluation
9. Feature Importance
10. House Price Prediction
11. Save Trained Model

---

## 🤖 Models Used

| Model | MAE | RMSE | R² Score |
|------|------:|------:|------:|
| Linear Regression | 970043 | 1324507 | **0.6529** |
| Decision Tree Regressor | 1195266 | 1625670 | 0.4771 |
| Random Forest Regressor | 1022560 | 1401497 | 0.6114 |

### ✅ Best Performing Model

**Linear Regression**

- Highest R² Score
- Lowest MAE
- Lowest RMSE

---

## 📈 Business Insights

- House area has the strongest positive impact on house prices.
- Houses with air conditioning generally have higher prices.
- More bathrooms and parking spaces increase property value.
- Houses located in preferred areas tend to be more expensive.
- Furnishing status influences selling price.
- A few luxury houses appear as outliers but represent valid observations.

---

## 📷 Project Screenshots

### Correlation Heatmap

![Heatmap](images/heatmap.png)

---

### Area vs Price

![Area vs Price](images/area_vs_price.png)

---

### Feature Importance

![Feature Importance](images/feature_importance.png)

---

### Actual vs Predicted Prices

![Actual vs Predicted](images/actual_vs_predicted.png)

---

## 📁 Project Structure

```
House-Price-Prediction-ML/
│
├── House_Price_Prediction.ipynb
├── house_price_model.pkl
├── requirements.txt
├── README.md
└── images/
    ├── heatmap.png
    ├── area_vs_price.png
    ├── feature_importance.png
    └── actual_vs_predicted.png
```

---

## 🚀 How to Run

1. Clone this repository.

```
git clone https://github.com/devprajapatii/House-Price-Prediction-ML.git

```

2. Install the required libraries.

```
pip install -r requirements.txt
```

3. Download the Housing dataset and place it in the project folder.

4. Open the notebook in Google Colab or Jupyter Notebook.

5. Run all cells sequentially.

---

## 👨‍💻 Author

**Dev Prajapati**

---

## ⭐ If you found this project useful, consider giving it a star!