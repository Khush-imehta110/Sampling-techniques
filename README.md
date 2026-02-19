# Sampling Techniques on Imbalanced Credit Card Dataset

## Objective

The objective of this assignment is to analyze the importance of sampling techniques in handling imbalanced datasets and to evaluate how different statistical sampling strategies affect the performance of various machine learning models.

The dataset used is a highly imbalanced credit card dataset where fraudulent transactions are significantly fewer than normal transactions.

---

## Dataset

The dataset is loaded directly from the provided GitHub link using the RAW URL format.

Target Variable:
- Class = 0 → Normal Transaction
- Class = 1 → Fraudulent Transaction

Initial observation showed severe class imbalance.

---

## Dataset Balancing

To handle class imbalance, **Random Oversampling** was applied.

This technique increases the minority class samples by duplicating them so that both classes have equal representation.

After balancing:
- Normal Transactions = Fraud Transactions

---

## Sampling Techniques Applied

After balancing the dataset, five statistical sampling techniques were applied:

1. Random Sampling  
2. Stratified Sampling  
3. Systematic Sampling  
4. Bootstrap Sampling (Bagging)  
5. Cluster Sampling  

Each sampling method was used to create a different dataset sample for model training.

---

## Machine Learning Models Used

Five machine learning models were trained and evaluated:

- M1 – Logistic Regression  
- M2 – Decision Tree  
- M3 – Random Forest  
- M4 – Gaussian Naive Bayes  
- M5 – Support Vector Machine (SVM)  

---

## Evaluation Metric

Model performance was evaluated using:

- Accuracy Score (%)

Accuracy values were recorded for each model under each sampling technique.

---

## Results & Observations

- Bootstrap Sampling showed strong and consistent performance across multiple models.
- Random Sampling showed comparatively lower accuracy.
- Ensemble models such as Random Forest performed more robustly.
- Sampling techniques significantly influence model performance on imbalanced datasets.

---

## Conclusion

This study demonstrates that proper dataset balancing combined with appropriate statistical sampling techniques can significantly improve model performance on imbalanced datasets.

Among the tested approaches, Bootstrap Sampling produced the most stable and higher accuracy results overall.

The experiment highlights the importance of selecting suitable sampling methods when dealing with real-world imbalanced datasets.

---

## Libraries Used

- pandas  
- numpy  
- scikit-learn  
- imbalanced-learn  
- matplotlib  

---

## How to Run

1. Open the Jupyter Notebook or Google Colab file.
2. Run all cells sequentially.
3. The dataset will be automatically loaded from GitHub.
4. Results and graphs will be generated.

---

## Author

**Khushi Mehta**  
B.Tech Student – Computer Engineering [Thapar Institute of Engineering and Technology] 

---

