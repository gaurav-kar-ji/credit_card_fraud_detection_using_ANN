# Credit Card Fraud Detection Ensemble(ANN and xgboost)

Fraud Sentinel is a Kaggle-powered fraud detection pipeline built using an **Aggressive Ensemble System (ANN + XGBoost)**.  
It identifies fraudulent credit card transactions with extremely high recall using a hybrid model that merges deep neural learning with gradient-boosted tree logic: **Pattern Model + Decision Model**.

---

## Features

- ✔️ ANN + XGBoost dual-stage ensemble execution
- ✔️ High-recall fraud classification with threshold tuning
- ✔️ Memory-optimized preprocessing using float32 encoding
- ✔️ GPU-assisted training where supported
- ✔️ Fully reproducible in Kaggle notebooks
- ✔️ Handles severe class imbalance with SMOTE and under-sampling

---

## Run in Kaggle

Click the link below to open and run the notebook instantly:

https://www.kaggle.com/code/gaurav11062002/creditcard-fraud-detection-using-ann/edit/run/283944298

---

## Tech Stack

| Component | Version |
|----------|---------|
| TensorFlow/Keras | Latest |
| XGBoost | Latest |
| Scikit-Learn | Latest |
| Imbalanced-Learn | Latest |
| Pandas | Latest |
| NumPy | Latest |
| Matplotlib/Seaborn | Included |

---

## How It Works

The notebook follows these steps:

1. Load the dataset and standardize column formats
2. Encode categorical features with frequency-based mapping
3. Balance fraud distribution using hybrid resampling
4. Train the **ANN Pattern Model** to learn transaction behavior
5. Train the **XGBoost Decision Model** for strict rule enforcement
6. Combine predictions and apply a configurable suspicion threshold

---

## Example Use Case

Transaction flagged with risk probability above the configured level.  
This approach ensures nearly every fraudulent attempt is detected, even when disguised among millions of valid transactions.

---

## Future Improvements

- Add live-streaming transaction inputs
- Batch scoring for real-time deployments
- Model explainability with SHAP values
- API-based integration for banks and fintech firms

---

## Support

If you like this project, please ⭐ the repository, it motivates future development!
