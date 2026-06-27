# 🩺 Diabetes Dataset — Exploratory Data Analysis (EDA)

A comprehensive EDA on the **Pima Indians Diabetes Database** using Python,
covering data cleaning, statistical analysis, and rich visualisations.

---

## 📁 Project Structure

```
.
├── EDA.ipynb                        # Main analysis notebook (44 cells, fully executed)
├── diabetes.csv                     # Source dataset
├── README.md                        # This file
├── fig_01_histograms.png            # KDE-overlaid histograms by outcome
├── fig_02_countplot.png             # Target class distribution
├── fig_03_heatmap.png               # Pearson correlation heatmap
├── fig_04_pairplot.png              # Pairplot of key features
├── fig_05_boxplots.png              # Boxplots for outlier detection
├── fig_06_violins.png               # Violin plots (KDE + IQR)
├── fig_07_glucose_bmi_scatter.png   # Glucose vs BMI scatter
├── fig_08_age_glucose_scatter.png   # Age vs Glucose scatter
├── fig_09_pregnancies_countplot.png # Pregnancies count by outcome
└── fig_10_mean_features.png         # Normalised mean feature comparison
```

---

## 📊 Dataset

| Property     | Value |
|--------------|-------|
| Source       | Pima Indians Diabetes Database (UCI / Kaggle) |
| Rows         | 768 patients |
| Columns      | 9 (8 features + 1 target) |
| Target       | `Outcome` — 0 = Non-Diabetic, 1 = Diabetic |
| Class split  | 65.1% Non-Diabetic / 34.9% Diabetic |

### Features

| Feature                    | Type    | Description                                      |
|----------------------------|---------|--------------------------------------------------|
| `Pregnancies`              | int     | Number of times pregnant                         |
| `Glucose`                  | int     | Plasma glucose concentration (2-hr OGTT)         |
| `BloodPressure`            | int     | Diastolic blood pressure (mm Hg)                 |
| `SkinThickness`            | int     | Triceps skin-fold thickness (mm)                 |
| `Insulin`                  | int     | 2-hour serum insulin (µU/mL)                     |
| `BMI`                      | float   | Body mass index (kg/m²)                          |
| `DiabetesPedigreeFunction` | float   | Genetic diabetes risk score                      |
| `Age`                      | int     | Age in years                                     |
| `Outcome`                  | int     | Diabetes diagnosis (0 = No, 1 = Yes)             |

---

## 🛠 Libraries Used

| Library      | Version  | Purpose                                    |
|-------------|----------|--------------------------------------------|
| `pandas`    | ≥ 1.5    | Data loading, cleaning, and manipulation   |
| `numpy`     | ≥ 1.23   | Numerical operations and IQR calculations  |
| `matplotlib`| ≥ 3.6    | Base plotting framework                    |
| `seaborn`   | ≥ 0.12   | Statistical visualisations                 |
| `nbformat`  | ≥ 5.7    | Notebook creation                          |

---

## ▶️ How to Run

### 1. Install dependencies
```bash
pip install pandas numpy matplotlib seaborn notebook nbformat
```

### 2. Place the dataset
Make sure `diabetes.csv` is in the same folder as `EDA.ipynb`.

### 3. Open the notebook
```bash
jupyter notebook EDA.ipynb
```
Then **Kernel → Restart & Run All**.

### Or run headlessly (re-execute)
```bash
jupyter nbconvert --to notebook --execute EDA.ipynb --output EDA.ipynb
```

---

## 📋 Analysis Outline

| Section | Contents |
|---------|----------|
| **1 · Dataset Overview** | Shape, dtypes, missing values, duplicates, summary statistics |
| **2 · Data Cleaning** | Biologically impossible zero imputation (stratified median), dtype fixes |
| **3 · EDA** | Histograms, countplot, heatmap, pairplot, boxplots, violin plots, scatterplots, bar charts |
| **4 · Insights** | Correlation ranking, mean feature comparison, IQR outlier counts, glucose thresholds, BMI categories |
| **5 · Conclusion** | Key findings summary + prioritised next-step recommendations |

---

## 💡 Key Findings

1. **Glucose** is the strongest single predictor of diabetes (r = 0.49).  
2. **BMI > 30** (obese) dramatically increases diabetes risk.  
3. **Age** and **Pregnancies** are meaningful secondary factors.  
4. **Insulin** and **SkinThickness** had severe missing-value encoding (~49% and ~30% zeros).  
5. The **34.9% / 65.1% class imbalance** should be addressed with SMOTE or stratified CV before training classifiers.

---

## 🔭 Recommended Next Steps

- [ ] Train Logistic Regression / Decision Tree baseline classifiers  
- [ ] Handle class imbalance with SMOTE or class weights  
- [ ] Engineer features: Glucose/Insulin ratio, BMI × Age interaction  
- [ ] Evaluate ensemble models (Random Forest, XGBoost, LightGBM)  
- [ ] Tune hyperparameters; use AUROC as primary metric  

---

*Analysis performed with Python 3 · Pandas · NumPy · Matplotlib · Seaborn*
