# 📊 Non-Deductive System: Supervised Classification on UCI Datasets

This project explores **non-deductive (data-driven) learning approaches** using supervised machine learning algorithms.  
We compare **Decision Tree**, **Support Vector Machine (SVM)**, and **Random Forest** on two benchmark datasets from the **UCI Machine Learning Repository**: **Iris** and **Heart Disease**.
It was developed as a group project for the course **Foundations of Artificial Intelligence** at **Université du Québec à Montréal (UQAM)**.

---

## 📌 Project Objective

The goal is to:
- Train and evaluate multiple classifiers,
- Compare their performance across datasets with different characteristics,
- Analyze both **quantitative metrics** and **qualitative aspects** such as robustness and interpretability.

This project highlights how model performance depends strongly on dataset complexity and structure.

---

## 🗂️ Datasets

### 🌸 Iris Dataset (UCI ID: 53)
- 150 instances
- 4 numerical features
- 3 balanced classes: *setosa, versicolor, virginica*
- Task: **Multi-class classification**
- No missing values → suitable for baseline evaluation

### ❤️ Heart Disease Dataset (UCI ID: 45)
- 303 instances
- 13 numerical features
- Binary target:
  - `0` → no disease  
  - `1` → disease
- Task: **Medical diagnosis classification**
- Contains missing values → requires careful preprocessing

---

## 🔄 Preprocessing

For both datasets:
- **Train/Test split:** 80% / 20% with stratification
- **Standardization:** `StandardScaler`

For Heart Disease:
- **Missing values:** Mean imputation using `SimpleImputer`
- Leakage-safe pipeline:
  - Fit imputer & scaler on training set only
  - Apply to test set

---

## ⚙️ Models

The following classifiers are implemented using **scikit-learn**:

- 🌳 **Decision Tree (DT)**  
  Simple and interpretable, but prone to overfitting.

- 📐 **Support Vector Machine (SVM)**  
  RBF kernel with `C = 1`, `gamma = scale` to capture non-linear patterns.

- 🌲 **Random Forest (RF)**  
  Ensemble of 200 trees for robustness and reduced variance.

Default hyperparameters are mostly used to focus on algorithmic comparison.

---

## 📏 Evaluation Metrics

To obtain a comprehensive view of performance:
- **Accuracy**
- **Precision**
- **Recall**
- **F1-score**
- **Macro average**
- **Weighted average**
- **Support** (class distribution)

These metrics allow fair comparison, especially under class imbalance.

---

## 📊 Results

### 🌸 Iris Dataset
- **SVM** achieved the best performance:
  - Accuracy: **96.7%**
  - Handles overlap between *versicolor* and *virginica* effectively.
- **Random Forest** & **Decision Tree**:
  - Accuracy: **90%**
  - Perfect classification for *setosa*, slight confusion for other classes.

➡️ **Best model for Iris: SVM**

---

### ❤️ Heart Disease Dataset
- **Random Forest** performed best:
  - Accuracy: **88.5%**
  - Balanced precision and recall.
- **SVM**:
  - Accuracy: **83.6%**
  - Acceptable but weaker.
- **Decision Tree**:
  - Accuracy: **73.8%**
  - Low recall and unstable → overfitting.

➡️ **Best model for Heart Disease: Random Forest**

---

## 🎯 Key Findings

- Model performance strongly depends on dataset characteristics.
- **SVM** excels on clean, low-dimensional, well-structured data (Iris).
- **Random Forest** is more robust for noisy, complex medical data (Heart Disease).
- **Decision Tree** alone is not reliable without tuning or ensembling.

---

## 🚀 How to Run

1. Clone the repository:
`git clone https://github.com/your-username/non-deductive-system.git`
`cd non-deductive-system`
2. Install dependencies:
`pip install -r requirements.txt`
3. Train and evaluate models:
`pip install -r requirements.txt`
