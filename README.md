# 📌 Fraud Detection – Task 8  

## 📖 Project Overview  
This project is part of **Data Analysis and Data Science with Python**.  
The goal is to improve model performance using **feature engineering** and **hyperparameter tuning**.  

We build a **Decision Tree Classifier** to detect fraudulent transactions and evaluate it using precision, recall, and F1-score.  

---

## 📊 Dataset  
- **File:** `fraud_detection.csv`  
- **Columns:**  
  - Transaction ID  
  - Amount  
  - Type (Credit/Debit)  
  - Is Fraud (1 = Fraud, 0 = Legitimate)  

---

## 🛠 Steps Implemented  
1. **Data Preprocessing**  
   - Handle missing values  
   - Label encoding for categorical variables  

2. **Feature Engineering**  
   - `Log_Amount`: log transformation of transaction amount  
   - `Transaction_ID_Num`: extracted numeric part of transaction ID  

3. **Model Training**  
   - Train baseline **Decision Tree**  
   - Evaluate model performance  

4. **Hyperparameter Tuning**  
   - Applied **GridSearchCV**  
   - Tuned parameters: `max_depth`, `min_samples_split`, `min_samples_leaf`, `criterion`  

5. **Evaluation**  
   - Accuracy, Precision, Recall, F1-score  
   - Confusion Matrix heatmap  
   - Feature Importance visualization  

---

## 📈 Results  
- Baseline Decision Tree gave a starting performance.  
- After **GridSearchCV tuning**, model performance improved significantly.  
- Fraud detection accuracy and F1-score were enhanced.  

---

## 🚀 How to Run  

### Option 1: Run Locally  
1. Clone the repo:  
   ```bash
   git clone https://github.com/prachisuman253-tech/fraud-detection-task8.git
   cd fraud-detection-task8
   ```
2. Install dependencies:  
   ```bash
   pip install -r requirements.txt
   ```
3. Run Jupyter Notebook:  
   ```bash
   jupyter notebook Task_8_Feature_Engineering_and_Model_Tuning.ipynb
   ```

### Option 2: Run in Google Colab  
- Open the notebook directly in Google Colab using this badge:  

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/prachisuman253-tech/fraud-detection-task8/blob/main/Task_8_Feature_Engineering_and_Model_Tuning.ipynb)  

---

## 📚 Learning Outcome  
- Improved understanding of **feature engineering**.  
- Hands-on practice with **Decision Trees**.  
- Experience with **GridSearchCV** hyperparameter tuning.  
- Applied **evaluation metrics** for fraud detection.  

---

✨ **Next Steps:** Try **Random Forest** or **Anomaly Detection** methods to further improve fraud detection.  
