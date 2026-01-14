# 🩺 Dermatology Disease Classification using Machine Learning

## 📌 Project Overview
This project builds a **machine learning–based dermatology disease classification system** using clinical and histopathological features.  
The goal is to accurately diagnose **6 erythemato-squamous skin diseases** that exhibit similar symptoms but require different treatments.

The notebook performs:
- Comprehensive **Exploratory Data Analysis (EDA)**
- **Data cleaning & preprocessing**
- **Model training, comparison, and tuning**
- **Feature importance analysis**
- **Robust evaluation using cross-validation and test data**

---

## 🧬 Diseases Classified
The dataset includes the following skin conditions:

1. Psoriasis  
2. Seborrheic Dermatitis  
3. Lichen Planus  
4. Pityriasis Rosea  
5. Chronic Dermatitis  
6. Pityriasis Rubra Pilaris  

---

## 📊 Dataset Information
- **Source:** UCI Dermatology Dataset (via Kaggle)  
- **Samples:** 366 patients  
- **Features:** 34  
  - 11 Clinical features  
  - 22 Histopathological features  
  - 1 Demographic feature (age)  
- **Target:** Disease class (1–6)  

> Feature values range from **0–3**, representing severity levels.

---

## 🧹 Data Preprocessing
- Handled missing values (`?`) in the **age** column  
- Converted age to numeric format  
- Imputed missing ages using **median imputation**  
- Applied **StandardScaler** for scale-sensitive models  
- Used **stratified train–test split** to handle class imbalance  

---

## 📈 Exploratory Data Analysis (EDA)
Key analyses include:
- Disease distribution & class imbalance  
- Age distribution by disease  
- Feature prevalence across patients  
- Feature–disease heatmap  
- Correlation analysis to detect redundancy  
- Disease-specific feature correlation (one-vs-rest)  

---

## 🤖 Machine Learning Models Used
- Logistic Regression  
- K-Nearest Neighbors (KNN)  
- Decision Tree  
- Random Forest  
- Gradient Boosting  
- Support Vector Machine (RBF Kernel)  

Evaluation metrics:
- **5-Fold Stratified Cross-Validation**  
- Accuracy  
- F1 Score (Macro & Weighted)  

---

## 🏆 Best Model Performance
| Model | Test Accuracy | F1 (Macro) |
|-------|---------------|------------|
| **SVM (RBF Kernel)** | **97.3%** | **96.9%** |
| Random Forest (Tuned) | 95.9% | 95.4% |

✔ Hyperparameter tuning via **GridSearchCV**  
✔ No data leakage  
✔ Balanced performance across minority classes  

---

## 🔍 Feature Importance (Random Forest)
Top predictive features:
- Clubbing of rete ridges  
- Fibrosis of papillary dermis  
- Thinning of suprapapillary epidermis  
- Koebner phenomenon  
- Spongiosis  

Both **clinical and histopathological features** contribute significantly.

---

## 📦 Technologies Used
- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-learn  
- KaggleHub  

---

## 🚀 How to Run
```bash .
pip install pandas numpy scikit-learn matplotlib seaborn kagglehub
