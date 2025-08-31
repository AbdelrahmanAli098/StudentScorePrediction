# StudentScorePrediction
Predict students’ exam scores based on multiple factors.
## 📌 Overview
This project predicts students' **exam scores** based on various academic and lifestyle factors using machine learning techniques. It involves **data preprocessing**, **exploratory data analysis**, and **model building** to identify patterns that influence academic performance.

---

## 📂 Dataset
- **File**: `StudentPerformanceFactors.csv`
- **Description**: Contains features related to students' study habits, demographics, and performance.

---

## 🔍 Key Steps
1. **Data Cleaning**
   - Handled missing values and duplicates.
   - Encoded categorical variables using `LabelEncoder`.
2. **Exploratory Data Analysis (EDA)**
   - Visualized distributions, correlations, and outliers using `matplotlib` and `seaborn`.
3. **Feature Engineering**
   - Handled outliers using IQR method.
4. **Model Building**
   - **Linear Regression** (with and without outliers)
   - **Polynomial Regression**
5. **Model Evaluation**
   - Metrics: **Root Mean Squared Error (RMSE)** **Mean Squared Error (MSE)** and **R² Score**

---

## 🛠️ Technologies Used
- **Python 3**
- **pandas**, **numpy**
- **matplotlib**, **seaborn**
- **scikit-learn**

---

## 📊 Results
- **Linear Regression**: Baseline model
- **Polynomial Regression**: Improved performance for non-linear relationships
- Outlier removal improved model accuracy significantly.
