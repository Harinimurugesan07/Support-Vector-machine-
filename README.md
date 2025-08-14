# 🖥️ Support Vector Machine (SVM) Classification task 7  

## 🎯 Objective  
Implement **Support Vector Machines** for **linear** and **non-linear** classification using the **Breast Cancer dataset**.  
This project covers **margin maximization**, **kernel trick**, **hyperparameter tuning**, and **model evaluation**.  

---

## 📌 Tools & Libraries Used  
- Python  
- Scikit-learn  
- NumPy  
- Pandas  
- Matplotlib  
- mlxtend (for decision boundary visualization)  

---

## 📂 Dataset  
- **Name:** Breast Cancer Dataset (from `sklearn.datasets`)  
- **Features:** 30 numerical attributes describing cell nuclei  
- **Target:**  
  - `0` = Malignant  
  - `1` = Benign  

---

## 🔍 Steps Performed  

1. **Import Libraries** – Loaded all necessary Python packages.  
2. **Load Dataset** – Used `load_breast_cancer()` from scikit-learn.  
3. **Data Preprocessing** – Standardized features with `StandardScaler`.  
4. **Train-Test Split** – 80% Training, 20% Testing.  
5. **Model Training** –  
   - SVM with **Linear Kernel**  
   - SVM with **RBF Kernel**  
6. **Hyperparameter Tuning** – Used `GridSearchCV` to optimize `C` and `gamma`.  
7. **Cross-Validation** – Applied 5-fold CV to check stability.  
8. **Visualization** – Plotted 2D decision boundaries using `mlxtend.plotting.plot_decision_regions`.  
9. **Model Evaluation** – Confusion matrix & classification report.  
