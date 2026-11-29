# 🏡 House Price Prediction Using Machine Learning

## 📌 Project Overview

This project predicts residential house prices using Machine Learning techniques based on various house features.

The main objective is to develop an accurate prediction model and provide an interactive web application where users can enter house details and receive an estimated house price.

## 🎯 Project Objectives

- Analyze housing data and identify important features affecting house prices.
- Perform data cleaning and preprocessing.
- Apply feature engineering techniques.
- Train and compare Machine Learning models.
- Optimize model performance.
- Develop an interactive end-user prediction website.

## 📊 Dataset Information

- **Dataset:** Ames Housing Dataset
- **Total Records:** 1,460
- **Total Columns:** 81
- **Target Variable:** `SalePrice`

## ⚙️ Selected Features

The final prediction model uses 10 important features:

1. OverallQual
2. TotalSF
3. GarageCars
4. BsmtQual
5. TotalBathrooms
6. KitchenQual
7. ExterQual
8. FireplaceQu
9. HouseAge
10. LotArea

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Streamlit
- Jupyter Notebook
- GitHub

## 🤖 Machine Learning Model

**Selected Best Model: Gradient Boosting Regressor**

The model was optimized using RandomizedSearchCV to improve prediction performance.

### Model Evaluation Results

| Evaluation Metric | Result |
|---|---:|
| MAE | 17,265.09 |
| RMSE | 26,833.97 |
| R² Score | 90.61% |
| MAPE | 10.87% |

The model achieved an R² score of 90.61% on the test dataset.

## 🌐 Live Web Application

**Try the House Price Prediction Application:**

https://house-price-prediction-2026-vandhana.streamlit.app/

Users can enter house details and receive an estimated house price through the interactive Streamlit application.

## 📁 Project Structure

```text
House-Price-Prediction-ML/
│
├── Data/
│
├── Models/
│   └── final_house_price_model.pkl
│
├── House_Price_Prediction.ipynb
├── app.py
├── train_model.py
├── requirements.txt
└── README.md
```

## ▶️ How to Run the Project Locally

**Step 1: Clone the repository**

```bash
https://house-price-prediction-2026-vandhana.streamlit.app/
```

**Step 2: Install dependencies**

```bash
pip install -r requirements.txt
```

**Step 3: Run the Streamlit application**

```bash
streamlit run app.py
```

**Step 4:** Open the local application in your browser.

```text
http://localhost:8501
```

## 📈 Key Highlights

- End-to-end Machine Learning workflow.
- Feature engineering and data preprocessing.
- Hyperparameter optimization.
- Model evaluation and validation.
- Saved Machine Learning model using Joblib
