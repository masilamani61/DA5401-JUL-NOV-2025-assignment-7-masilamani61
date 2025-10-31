

# DA5401 A7: Multi-Class Model Selection using ROC and Precision-Recall Curves

---



* **Name:** V G Masilamani
* **Roll No:** DA25S005

---

### Project Overview

This notebook addresses **Multi-Class Model Selection** for a remote sensing dataset. The objective is to rigorously evaluate and select the best classifier by analyzing **ROC (Receiver Operating Characteristic) Curves** and **Precision-Recall (PR) Curves**, ensuring robust performance across all classes.

#### Dataset
* **Source:** Landsat Satellite Data (`sat.trn` and `sat.tst`).
* **Classification Task:** Multi-class (6 distinct classes).

---

### Methodology and Key Findings

The project proceeded in five main parts, comparing ten different classification models.

#### Part A: Data Preparation and Baseline Evaluation
1.  **Data Preparation:** The training and testing data were loaded, checked for missing values (none found), and features were **standardized using `StandardScaler`**.
2.  **Initial Models:** Six classical classifiers were evaluated using **Accuracy** and **Weighted F1-Score**:
    * KNN
    * SVC (RBF Kernel)
    * Decision Tree Classifier
    * Gaussian Naive Bayes
    * Logistic Regression
    * Dummy Classifier (Prior)
3.  **Top Baseline Performers:** KNN (Accuracy: 0.907) and SVC (RBF) (Accuracy: 0.895).

#### Part B: ROC Analysis (Discriminative Power)
* Evaluated model separation capability by plotting TPR vs. FPR.
* **Metric:** **Macro AUC** (Area Under the Curve).
* **Result:** **SVC (RBF)** showed the best Macro AUC among the classical models at **0.986**.

#### Part C: Precision-Recall (PR) Analysis (Focus on Positive Classes)
* Evaluated the trade-off between Precision and Recall, preferred for multi-class classification.
* **Metric:** **Macro Average Precision (AP)**.
* **Result:** **SVC (RBF)** performed strongest with a **Macro AP of 0.9298**.

#### Part E: Extended Models
* Two powerful ensemble models, **Random Forest** and **XGBoost**, were introduced for final comparison.

---

### Final Model Comparison and Conclusion

| Model | Accuracy | Weighted F1 | Macro AUC |
| :--- | :---: | :---: | :---: |
| **XGBoost** | **0.920** | **0.919** | **0.993** |
| Random Forest | 0.918 | 0.915 | 0.991 |
| SVC (RBF) | 0.895 | 0.891 | 0.986 |
| KNN | 0.906 | 0.906 | 0.981 |

#### Final Conclusion

**XGBoost** is the superior model for this classification task. It achieves the highest scores across all key metrics (Accuracy, F1-Score, and Macro AUC), demonstrating **superior discriminative power, high accuracy, and stable recall** across all six classes. The analysis concludes that **boosting methods** are the most effective approach for this type of multi-class remote sensing data.
