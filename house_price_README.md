# 🏠 House Price Prediction using Machine Learning

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Latest-orange.svg)
![XGBoost](https://img.shields.io/badge/XGBoost-Latest-green.svg)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen.svg)

## 📌 Project Overview
A Machine Learning project to predict house prices in the Indian real estate market using regression algorithms. The model takes key property features as input and predicts the price in lakhs (₹).

## 🎯 Problem Statement
Real estate pricing is complex and depends on many factors. This project builds an ML model that:
- Predicts house prices based on features like area, location, bedrooms etc.
- Compares multiple regression models to find the best performer
- Helps buyers and sellers make informed decisions

## 🔧 Tech Stack
- **Language:** Python 3.8+
- **Libraries:** Pandas, NumPy, Scikit-learn, XGBoost
- **Visualization:** Matplotlib, Seaborn

## 📊 Models Compared
| Model | R² Score | MAE (Lakhs) | RMSE (Lakhs) |
|-------|---------|-------------|--------------|
| Linear Regression | ~0.75 | ~8.2 | ~12.5 |
| Random Forest | ~0.92 | ~4.1 | ~7.3 |
| **XGBoost** | **~0.94** | **~3.8** | **~6.9** |

## 🏠 Features Used
- Area (sqft)
- Number of Bedrooms & Bathrooms
- Age of House
- Distance from City Center (km)
- Floor Number
- Parking Availability
- Furnished Status (Unfurnished/Semi/Fully)
- Locality Tier (Premium/Mid-range/Budget)

## 🚀 How to Run

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/house-price-prediction.git
cd house-price-prediction
```

### 2. Install dependencies
```bash
pip install pandas numpy scikit-learn xgboost matplotlib seaborn
```

### 3. Run the notebook
```bash
jupyter notebook house_price_prediction.ipynb
```

## 📁 Project Structure
```
house-price-prediction/
│
├── house_price_prediction.ipynb    # Main project notebook
├── eda_plots.png                    # Exploratory Data Analysis charts
├── correlation_heatmap.png          # Feature correlation heatmap
├── actual_vs_predicted.png          # Model evaluation plots
├── feature_importance.png           # Feature importance chart
└── README.md                        # Project documentation
```

## 🔍 Key Steps
1. **Data Generation** - Simulated realistic Indian housing dataset with 5,000 properties
2. **EDA** - Analyzed price distribution, area vs price, locality impact
3. **Preprocessing** - Feature scaling using StandardScaler
4. **Model Training** - Trained Linear Regression, Random Forest, XGBoost
5. **Evaluation** - Compared using R², MAE, RMSE metrics
6. **Prediction** - Real-time price prediction for new properties

## 💡 Key Learnings
- **Area and locality tier** are the strongest predictors of house price
- **XGBoost outperforms** Linear Regression by ~25% in R² score
- **R² Score, MAE and RMSE** are key metrics for regression problems
- **Distance from city** has a strong negative correlation with price

## 👤 Author
**Abhishek Mehta**
- LinkedIn: [linkedin.com/in/abhishek-mehta-890599239](https://linkedin.com/in/abhishek-mehta-890599239)
- Email: abhishekaps999@gmail.com

## 📄 License
MIT License
