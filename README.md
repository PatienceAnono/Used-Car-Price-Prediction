# 🚗 Used Car Price Prediction

![Python](https://img.shields.io/badge/Python-272D78?style=flat-square&logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-272D78?style=flat-square&logo=scikitlearn&logoColor=white)
![Gradient Boosting](https://img.shields.io/badge/Gradient_Boosting-3386C7?style=flat-square)
![Regression](https://img.shields.io/badge/Regression-2EC4B6?style=flat-square)

**6,712 used car listings. A Gradient Boosting model explains 91% of price variation, and half of its estimates land within 12% of the real selling price. Age and engine power drive over 80% of a car's value.**

---

## 📌 Business Problem

A used-car marketplace wants to suggest a fair asking price the moment a seller lists a car. Overpriced listings sit unsold, and underpriced ones lose the seller money. The goal is a model that:

1. Estimates a car's selling price from its age, mileage, specifications and ownership history.
2. Shows which features drive value, so sellers and dealers can price and present cars better.

---

## 📁 Data

| Item | Detail |
|:--|:--|
| Source | CarDekho used car listings, India (`Car details v3.csv`) |
| Raw listings | 8,128 |
| Clean listings | 6,712, after removing 1,202 duplicates, incomplete rows and test-drive cars |
| Target | Selling price (INR) |
| Features | Year, km driven, fuel, seller type, transmission, owners, fuel economy, engine size, power, seats and brand |

---

## 🧠 Approach

1. **Cleaning:** removed duplicates, turned text fields such as "23.4 kmpl", "1248 CC" and "74 bhp" into numbers, extracted the brand and calculated car age.
2. **Exploratory analysis:** price by transmission, seller type, fuel and age.
3. **Modelling:** trained Linear Regression, Random Forest and Gradient Boosting on log price (prices are heavily skewed) with an 80/20 train/test split.
4. **Validation:** 5-fold cross-validation and a predicted vs actual check.
5. **Interpretation:** feature importance to explain what drives value.

---

## 📊 Key Findings

### What drives price

| Factor | Median selling price (INR) |
|:--|--:|
| Automatic | **850,000** |
| Manual | 400,000 |
| Dealer / Trustmark Dealer | 625,000 / 650,000 |
| Individual seller | 400,000 |
| Diesel | 525,000 |
| Petrol | 320,000 |

### Depreciation

| Car age | Median price (INR) |
|:--|--:|
| 0 to 2 years | 693,500 |
| 3 to 5 years | 573,000 |
| 6 to 8 years | 380,000 |
| 9 to 12 years | 225,000 |
| Over 12 years | 116,500 |

A 6 to 8 year old car sells for about half the price of a nearly new one.

### Model performance (test set)

| Model | R squared | Mean abs. error (INR) | Median % error |
|:--|--:|--:|--:|
| **Gradient Boosting** | **0.91** | **72,278** | **12.1%** |
| Random Forest | 0.90 | 72,605 | 11.7% |
| Linear Regression | 0.85 | 93,376 | 15.9% |

5-fold cross-validated R squared (log price): **0.92**, with very low variation between folds.

### Top price drivers

Age (47%) and engine power (35%) account for over 80% of the Random Forest's importance, followed by engine size (6%), km driven (3%) and fuel economy (2%).

---

## 💡 Recommendations

1. **Show an instant price suggestion** at listing time, with a range of about plus or minus 12%.
2. **Flag listings priced well above the estimate,** since they are likely to sit unsold.
3. **Highlight automatic transmission and recent registration** in listings, because buyers pay most for them.
4. **Price older trade-ins to move quickly.** Value drops fastest in the first eight years.

---

## ⚠️ Limitations

- Data comes from one Indian marketplace up to 2020.
- Condition, accident history and location are not in the data and explain part of the remaining error.
- Luxury and very old cars are rare, so estimates for them are less reliable.

---

## 📂 Repository Contents

| File | Description |
|:--|:--|
| [`used_car_price_model.ipynb`](used_car_price_model.ipynb) | Final cleaning, analysis, modelling and evaluation |
| [`exploratory_analysis.ipynb`](exploratory_analysis.ipynb) | Original exploratory notebook with the first OLS baseline |
| `Car details v3.csv` | Dataset |

---

## 🛠️ Tools

- **Python (Pandas, NumPy, Matplotlib, Seaborn)**
- **Scikit-learn** for regression models and cross-validation
- **Jupyter Notebook**

---

<sub>Part of Patience Anono's analytics portfolio. See more at [padataanalytics.com](https://www.padataanalytics.com) and [github.com/PatienceAnono](https://github.com/PatienceAnono).</sub>
