# 📌 SVM & Decision Tree – Practice Exercises

This project contains **hands-on exercises** with Support Vector Machines (SVM) and Decision Trees using small synthetic datasets.  
The focus is on understanding **classification, kernels, decision boundaries, tree depth, and regression trees** through practical experiments.

---

## 📝 Questions & Tasks

### 🔹 Q1) Linear Separability (Binary Classification)
- **Dataset:** `svm_linear.csv` (200 rows, 2 features)
- **Task:** Train an SVM with a **linear kernel** to classify two classes.
- **Output:** Report accuracy and visualize the decision boundary.

📷 Example:  
![Q1 Linear SVM](Images\SVM_linear.png)

---

### 🔹 Q2) Effect of Kernel (Binary Classification)
- **Dataset:** `svm_kernel.csv` (200 rows, circular pattern)
- **Task:** Train SVM with **linear** and **RBF** kernels and compare results.
- **Output:** Show accuracy and decision boundaries for both kernels.

📷 Example:  
Linear Kernel  
![Q2 Linear Kernel](Images\SVM_linear_kernel.png)  

RBF Kernel  
![Q2 RBF Kernel](Images\SVM_with_RBF_kernel.png)

---

### 🔹 Q3) Multiclass Classification with SVM
- **Dataset:** `svm_multi.csv` (3 classes, 2 features, 300 rows)
- **Task:** Use SVM (RBF kernel) to classify 3 classes.
- **Output:** Confusion matrix and accuracy score.

📷 Example:  
![Q3 Confusion Matrix](Images\Multiclass_SVM.png)

---

### 🔹 Q4) Simple Classification Tree
- **Dataset:** `dt_class.csv` (200 rows, 2 features + label)
- **Task:** Train a **Decision Tree Classifier**.
- **Output:** Visualize the tree and report test accuracy.

📷 Example:  
![Q4 Decision Tree](Images\Decision_tree.png)

---

### 🔹 Q5) Effect of Tree Depth
- **Dataset:** `dt_depth.csv` (200 rows, 2 features)
- **Task:** Train decision trees with depths **2, 5, None**.
- **Output:** Compare training vs testing accuracy.

📷 Example (depth comparison output):  

---

### 🔹 Q6) Regression Tree
- **Dataset:** `dt_reg.csv` (200 rows, noisy relation x → y)
- **Task:** Train **DecisionTreeRegressor** with depths **2, 5, None**.
- **Output:** Compare RMSE for each depth.

📷 Example (RMSE comparison output):  

---

## 📊 Key Learnings

- **SVM (Linear vs. RBF)**  
  - Linear kernel works well only when data is linearly separable.  
  - RBF kernel handles non-linear, circular patterns effectively.  

- **Decision Trees**  
  - Depth directly impacts **bias-variance tradeoff**.  
  - Shallow trees → underfitting.  
  - Deep trees → overfitting.  

- **Regression Trees**  
  - Increasing depth reduces error but risks overfitting.  
  - Best performance lies in **balanced tree depth**.  

---

## ✅ Conclusion

This practice set demonstrates the importance of **model choice, kernel selection, and depth control** in SVMs and Decision Trees.  
By visualizing boundaries, confusion matrices, and regression fits, we gain intuition on how these algorithms behave on different datasets.  

---
# SVM-Decision-Tree-Practice-Questions
