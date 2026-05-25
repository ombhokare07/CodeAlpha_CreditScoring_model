Credit Scoring Model using Machine Learning

 Project Overview

This project focuses on building a **Credit Scoring Model** to predict whether a customer is **creditworthy (low risk)** or **non-creditworthy (high risk)** using machine learning techniques.

The model helps financial institutions make informed decisions while approving loans by analyzing customer data.

 Objectives

* Perform data preprocessing and feature engineering
* Build a classification model for credit risk prediction
* Evaluate model performance using standard metrics
* Improve model using advanced techniques like class balancing

 Dataset

* The dataset contains customer-related financial and demographic information

* Features include:

  * Age
  * Job
  * Housing
  * Credit Amount
  * Duration
  * Purpose
  * Account details

* **Target Variable:**
  `credit_risk`

  * 1 → Low Risk (Good Customer)
  * 0 → High Risk (Bad Customer)

 Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Joblib

 Project Structure


credit_scoring_model/
│
├── data/
│   └── credit_data.csv
│
├── notebooks/
│   └── EDA_Credit.ipynb
│
├── src/
│   ├── data_preprocessing.py
│   ├── feature_engineering.py
│   ├── train_model.py
│   └── evaluate_model.py
│
├── models/
│   └── credit_model.pkl
│
├── outputs/
│   ├── confusion_matrix.png
│   ├── roc_curve.png
│   └── feature_importance.png
│
├── main.py
├── requirements.txt
└── README.md

 Workflow

1. Data Loading
2. Data Cleaning & Preprocessing
3. Feature Engineering
4. Model Training (Random Forest)
5. Model Evaluation
6. Model Saving

Model Details

* Algorithm: **Random Forest Classifier**
* Improvements applied:

  * Class imbalance handling (`class_weight='balanced'`)
  * Hyperparameter tuning
  * Train vs Test evaluation


 Results

* **Accuracy:** ~80%
* Improved detection of high-risk customers
* Generated:

  * Confusion Matrix
  * ROC Curve
  * Feature Importance


 Key Insights

* Model performs well for identifying low-risk customers
* Class imbalance affects detection of high-risk customers
* Feature importance highlights key financial indicators


 How to Run the Project

 1. Clone repository


git clone <your-repo-link>
cd credit_scoring_model


 2. Install dependencies


pip install -r requirements.txt


 3. Run the project


python main.py


 Outputs

After running, you will get:

* Trained model → `models/credit_model.pkl`
* Confusion Matrix → `outputs/confusion_matrix.png`
* ROC Curve → `outputs/roc_curve.png`
* Feature Importance → `outputs/feature_importance.png`


Future Improvements

* Use advanced algorithms (XGBoost, LightGBM)
* Perform hyperparameter tuning using GridSearchCV
* Apply SMOTE for better class balancing
* Deploy model using Flask or Streamlit

 Conclusion

This project demonstrates how machine learning can be applied to **credit risk assessment**.
The model provides a solid baseline and can be further improved for real-world financial applications.



 Author

Om bhokare


# CodeAlpha_CreditScoring_model
