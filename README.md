# Medical Cost Prediction Project

**Machine Learning Project | Regression | Python**

Predict individual medical insurance costs using machine learning regression models with Python.

---

## ❓ Problem Statement

**What Problem?** Insurance companies need to accurately predict individual medical costs based on patient demographics and health factors to optimize pricing, risk assessment, and resource allocation.

**Challenge:** Build a regression model to predict continuous medical cost values with high accuracy using patient data (age, BMI, smoker status, region, family size, sex).

---

## 🎯 Solution & Results

**What Model?** Trained & compared 6 regression models using scikit-learn:
- Linear Regression, Lasso, Ridge, ElasticNet, LassoCV, RidgeCV with hyperparameter tuning (GridSearchCV)

**What Result?** 
- **Best Model:** Linear Regression  
- **R² Score:** 0.7673 (explains 76.73% of medical cost variance)
- **Mean Absolute Error:** $4,243.65 per prediction
- **Dataset:** 1,338 insurance records, 75-25 train-test split

---

## ⚙️ Workflow

1. **Data Cleaning** - Handle missing values, remove duplicates, categorical encoding (one-hot encoding for sex & region)
2. **EDA** - Exploratory analysis with correlation plots, distributions, relationship visualizations
3. **Feature Engineering** - Select numeric features, standardize using StandardScaler (Z-score normalization)
4. **Model Training** - Train 6 regression models on preprocessed data
5. **Evaluation** - Compare models using R², MAE, MSE metrics; identify best performer

---

## 🤖 Machine Learning

**Supervised Learning Approach:** Regression analysis to predict continuous medical cost values based on patient demographics and health factors. Uses exploratory data analysis (EDA), feature engineering, and model evaluation with multiple regression techniques.

**Dataset:** 1,338 insurance records with 7 features (age, BMI, children, smoker status, region, sex) predicting medical charges.

---

## 📊 Regression Models

**Models Trained & Compared:**
- Linear Regression
- Lasso Regression  
- Ridge Regression
- Ridge with GridSearchCV (hyperparameter tuning)
- ElasticNet Regression
- LassoCV & RidgeCV (cross-validation variants)

## 🎯 Model Performance Results

**Test Set Evaluation (25% of data):**

| Model | R² Score | MAE ($) | MSE |
|-------|----------|---------|-----|
| Linear Regression | **0.7673** | **4,243.65** | 35.12M |
| Lasso | 0.7673 | 4,243.63 | 35.12M |
| Ridge | 0.7672 | 4,245.21 | 35.12M |
| Ridge (GridCV) | 0.7671 | 4,248.31 | 35.13M |
| ElasticNet | 0.6744 | 5,242.62 | 49.14M |

**Best Model:** Linear Regression explains 76.73% of medical cost variance with MAE of $4,243.65

---

## 🐍 Python & Technologies

**Core Libraries:**
- `scikit-learn`: ML models (Linear, Ridge, Lasso, ElasticNet, GridSearchCV)
- `pandas`: Data manipulation & preprocessing
- `numpy`: Numerical computations
- `matplotlib & seaborn`: Data visualization

**Pipeline:**
1. Data Loading & Cleaning
2. EDA (Exploratory Data Analysis)
3. Feature Scaling (StandardScaler)
4. Train-Test Split (75-25)
5. Model Training & Evaluation
6. Hyperparameter Tuning (GridSearchCV)


---

## 📂 Project Files

- `notebooks/eda_medical_cost.ipynb` - Data exploration & visualization
- `notebooks/model_training.ipynb` - Regression model comparison
- `data/medical_cost_cleaned_dataset.csv` - Preprocessed data

## 👤 Author

**Anushka Sharma** | Personal learning project for machine learning practice

