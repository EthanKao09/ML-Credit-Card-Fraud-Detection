# Credit Card Fraud Detection

**Machine learning and data analysis project · Ethan Kao**

Fraud is rare: about **1 in 170** transactions in this data. A model can score 99% accuracy just by calling everything legitimate. This project builds a model that actually catches fraud, plus a dashboard that shows where and when it happens.

![Interactive fraud dashboard](Interactive%20Dashboard.png)

## Results (tuned Random Forest + SMOTE, 259,335 test transactions)

| Class | Precision | Recall | F1 |
|---|---|---|---|
| Legitimate | 1.00 | 1.00 | 1.00 |
| **Fraud** | **0.89** | **0.72** | **0.80** |

When the model flags a transaction as fraud, it is right **89%** of the time, and it catches **72%** of all fraud.

## Approach

1. **Cleaning and EDA:** data cleaning, preprocessing, and when and where fraud occurs ([`Processed and Cleaned/`](Processed%20and%20Cleaned), `Time Fraud occured based on data.jpg`)
2. **Feature engineering and train/test split** (`Featuring Data.png`, `Splitting Train-Test Set Code.png`)
3. **Class imbalance:** oversampled the fraud class with **SMOTE** ([`SMOTE/`](SMOTE))
4. **Models:**
   - Decision tree baseline
   - Random Forest + SMOTE
   - Hyperparameter tuning ([`Results/`](Results))
5. **Dashboard:** fraud by category, age, location and state (`Interactive Dashboard.png`)

📊 Poster: `Project Poster.pptx`

**Tech:** Python · scikit-learn · imbalanced-learn (SMOTE) · pandas · Power BI
