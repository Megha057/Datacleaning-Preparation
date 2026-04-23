# 📊 Data Cleaning & Preparation Project

## 📌 Overview

This project focuses on cleaning and preparing a raw dataset using **Python** and **pandas** to improve data quality and ensure it is ready for analysis.

---

## 🎯 Objectives

* Handle missing values
* Remove duplicate records
* Fix data types
* Validate and ensure consistency

---

## 🛠️ Tools Used

* Python
* Pandas
* Jupyter Notebook / VS Code

---

## 🔍 Data Cleaning Steps

* Filled missing values in `CouponCode` with **"No Coupon"**
* Removed duplicate rows
* Converted `Date` column to datetime format
* Validated and recalculated `TotalPrice`
* Standardized text columns

---

## 💻 Code

```python
import pandas as pd

# Load dataset
df = pd.read_csv("Dataset for Data Analytics - Sheet1.csv")

# 1. Inspect data
print(df.head())
print(df.info())
print(df.isnull().sum())

# 2. Handle missing values
df['CouponCode'].fillna('No Coupon', inplace=True)

# 3. Remove duplicates
print("Duplicates before:", df.duplicated().sum())
df = df.drop_duplicates()

# 4. Fix data types
df['Date'] = pd.to_datetime(df['Date'], errors='coerce')

# 5. Validate TotalPrice
incorrect = df[df['TotalPrice'] != df['Quantity'] * df['UnitPrice']]
print("Incorrect TotalPrice rows:", len(incorrect))

df['TotalPrice'] = df['Quantity'] * df['UnitPrice']

# 6. Clean text columns
cols = ['PaymentMethod', 'OrderStatus', 'ReferralSource']
for col in cols:
    df[col] = df[col].astype(str).str.strip().str.title()

# 7. Final checks
print(df.isnull().sum())
print("Duplicates after:", df.duplicated().sum())

# 8. Save cleaned dataset
df.to_csv("cleaned_dataset.csv", index=False)

print("✅ Data cleaning completed successfully!")
```

---

## ✅ Results

* No missing values
* No duplicate records
* Correct data types
* Consistent and validated dataset

---

## 📁 Output

* `cleaned_dataset.csv`

---

## 🚀 Conclusion

The dataset has been successfully cleaned and is now ready for further analysis and visualization. This project highlights the importance of data preprocessing in ensuring accurate insights.
