# 🛒 E-Commerce Purchase Prediction

## 📊 Overview
This project applies predictive analytics and machine learning to predict whether a website visitor will make a purchase.

## 📁 Dataset
- 12,330 customer sessions
- Features include:
  - Page visits & duration
  - Bounce rate & exit rate
  - Traffic type, visitor type, etc.

## 🎯 Objective
Predict customer purchase intent (Revenue: True/False)

---

## 🔍 Key Insights

- 85% of users do not purchase (class imbalance)
- Returning visitors are more likely to convert
- High page value strongly correlates with purchases
- High bounce rates reduce conversion probability

---

## 🤖 Models Used

- Logistic Regression (baseline)
- Random Forest (best performing)

---

## 📈 Results

| Model                | Accuracy | Recall (Buyers) | F1 Score |
|---------------------|----------|-----------------|----------|
| Random Forest       | 89%      | 55%             | 0.63     |
| Logistic Regression | 87%      | 35%             | 0.46     |

---

## ⚠️ Key Insight

Accuracy is misleading due to class imbalance.  
Improving recall for buyers is more critical than overall accuracy.

---

## 💡 Business Recommendations

- Target returning visitors with personalised offers
- Reduce bounce rates via UX improvements
- Focus marketing spend on high-performing traffic sources
- Deploy model for real-time customer scoring

---

## 📊 Visualisations

![Confusion Matrix](images/confusion_matrix.png)
![ROC Curve](images/roc_curve.png)

---

## ⚙️ Tech Stack

- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn

---

## 📌 Future Improvements

- Apply SMOTE to handle class imbalance
- Hyperparameter tuning
- Feature engineering
