# 🔮 Predictive Modelling Project — Regression & Classification

This project contains two end-to-end machine learning case studies:
1. **Price prediction of cubic zirconia using Linear Regression**
2. **Holiday Package opt-in prediction using Logistic Regression and LDA**

Both problems include full EDA, preprocessing, model building, evaluation, and business recommendations.

---

# 📌 Problem 1 — Cubic Zirconia Price Prediction (Linear Regression)

Gem Stones Co. provided a dataset of **26,967 cubic zirconia stones** with 11 attributes including carat, cut, color, clarity, depth, table, and dimensions.  
Goal: **Predict stone price** and identify the **top 5 most important attributes** influencing pricing.

---

## 🔍 Steps & Methodology

### **1. Exploratory Data Analysis**
- Inspected data types, missing values, duplicates
- Univariate & bivariate analysis  
- Outlier visualization  
- Distribution skewness  
- Correlation matrix & pairplots

### **2. Data Preparation**
- Imputed missing values (median for depth)
- Fixed invalid zero values in x, y, z
- Ordinal encoding for cut, color, clarity  
- Dropped irrelevant column `Unnamed: 0`
- Checked multicollinearity using **VIF**

### **3. Model Building**
- Train–test split (70:30)  
- Linear Regression using OLS  
- Coefficient interpretation & significance (p-values)

### **4. Results**
- **Train R²:** 90.75%  
- **Test R²:** 91.03%  
- **RMSE (Test):** ~1207  

### **5. Insights**
- **Carat** is the strongest predictor  
- Clarity, Color, and Cut also significantly impact price  
- High multicollinearity exists among carat, x, y, z  
- Price varies unexpectedly with color J despite it being the "worst" quality grade

### **6. Recommendations**
- Manufacture stones with better clarity & ideal/premium cuts  
- Investigate surprising pricing trend for color J  
- Consider introducing flawless clarity stones  
- Use findings for pricing strategy & profitability planning

---

# 📌 Problem 2 — Holiday Package Purchase Prediction  
Predict whether an employee will opt for a holiday package based on demographic and family attributes.

Dataset: **872 employees** with 7 attributes.

---

## 🔍 Steps & Methodology

### **1. EDA**
- No missing or duplicate records  
- Salary highly skewed; most employees not foreigners  
- Very low correlation between variables  
- Balanced target classes (Yes/No)

### **2. Preprocessing**
- Converted object columns to categorical integers  
- Dropped `Unnamed: 0`  
- Verified no multicollinearity (VIF < 5)

### **3. Models Built**
- Logistic Regression  
- Logistic Regression (with GridSearchCV tuning)  
- Linear Discriminant Analysis (LDA)

### **4. Performance Summary**

| Metric | Logistic Regression | LDA |
|-------|---------------------|-----|
| **Train Accuracy** | 67% | 66% |
| **Test Accuracy** | 65% | 64% |
| **AUC (Test)** | 73.5% | 71.4% |
| **Best Cutoff** | 0.4 | 0.4 |

**Final Model Selected → Logistic Regression**

### **5. Insights**
- Employees with salary >150k rarely opt for packages  
- Age 30–40 group opts the most  
- Education is not a strong predictor  
- Models predict "No purchase" better than "Yes purchase"  
- Recall for positive class is low due to limited attributes

### **6. Recommendations**
- Offer spiritual/pilgrimage packages for employees above 45  
- Design premium packages for high-salary employees  
- Capture more relevant features (destination preference, duration, prior vacations)  
- Create family-focused offers for employees with older children  

---

## 🛠️ Tech Stack
- Python  
- Pandas, NumPy  
- Scikit-Learn  
- Statsmodels  
- Matplotlib, Seaborn  


⭐ *If you found this project helpful, please star the repository!*
