# Credit card fraud detection

Only about 1 in 170 transactions in this dataset is fraud. A model can get 99% accuracy by never flagging anything, so the real goal was catching fraud without flagging lots of normal purchases.

![results after tuning](Results/Result%20After%20Tuning.png)

Test results for the tuned Random Forest. Class 1 is fraud.

![dashboard](Interactive%20Dashboard.png)

## Results

Tuned Random Forest with SMOTE, tested on 259,335 transactions:

| | Precision | Recall | F1 |
|---|---|---|---|
| Not fraud | 1.00 | 1.00 | 1.00 |
| Fraud | 0.89 | 0.72 | 0.80 |

## What's in here

- `Processed and Cleaned/`: cleaning, preprocessing and EDA screenshots
- `SMOTE/`: oversampling the fraud class
- `Results/`: decision tree baseline, Random Forest + SMOTE, and the tuned model
- `Interactive Dashboard.png`: Power BI dashboard of fraud by category, age, location and state
- `Project Poster.pptx`: project poster

Built with Python, scikit-learn, imbalanced-learn and Power BI.
