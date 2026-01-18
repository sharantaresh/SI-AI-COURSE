# Module 1 Assignment: Customer Churn Prediction - Data Preparation

## 🎯 Assignment Overview

In this assignment, you'll apply everything you've learned in Module 1 to prepare a real-world dataset for machine learning. You'll analyze customer data and prepare it for building a churn prediction model (predicting which customers might leave).

**Skills You'll Practice:**
- NumPy array operations
- Pandas data manipulation
- Data cleaning and preprocessing
- Feature engineering
- Data visualization with Matplotlib
- Preparing ML-ready datasets

**Estimated Time:** 4-6 hours

---

## 📊 Dataset Description

You'll work with a telecom customer dataset containing:
- **Customer Demographics**: Age, Gender, Location
- **Service Information**: Contract type, Payment method, Tenure
- **Usage Metrics**: Monthly charges, Total charges, Services subscribed
- **Target Variable**: Churn (Yes/No) - whether customer left

---

## 📝 Tasks

### Part 1: Data Loading and Exploration (20 points)

1. **Load the Data** (5 points)
   - Create a synthetic customer dataset with 2000 rows
   - Include at least 10 features (mix of numerical and categorical)
   - Add realistic missing values (5-10% in some columns)

2. **Initial Exploration** (15 points)
   - Display first 10 and last 10 rows
   - Show dataset shape, column names, and data types
   - Generate statistical summary
   - Check for missing values and duplicates
   - Display distribution of the target variable (Churn)

**Expected Output:**
```
Dataset shape: (2000, 11)
Missing values:
  - TotalCharges: 147 (7.35%)
  - MonthlyCharges: 0 (0%)
  ...
Churn distribution:
  - No: 1455 (72.75%)
  - Yes: 545 (27.25%)
```

---

### Part 2: Data Cleaning (20 points)

1. **Handle Missing Values** (10 points)
   - Identify columns with missing values
   - Decide appropriate strategy for each column (mean/median/mode/drop)
   - Implement and document your decisions
   - Verify no missing values remain

2. **Handle Duplicates and Outliers** (10 points)
   - Check for and remove duplicate rows
   - Identify outliers using IQR method or Z-score
   - Visualize outliers using box plots
   - Document how you handled outliers

**Expected Output:**
- No missing values
- Outlier detection visualization
- Summary of data cleaning steps

---

### Part 3: Exploratory Data Analysis (EDA) (30 points)

1. **Univariate Analysis** (10 points)
   - Create histograms for all numerical features
   - Create bar charts for categorical features
   - Calculate and display key statistics

2. **Bivariate Analysis** (10 points)
   - Correlation heatmap for numerical features
   - Scatter plots showing relationships between key features
   - Group analysis: Compare churned vs. non-churned customers

3. **Visualization Dashboard** (10 points)
   - Create a comprehensive dashboard with 6-8 plots
   - Include: distributions, correlations, comparisons, trends
   - Use subplots with proper titles and labels
   - Make it publication-ready

**Expected Visualizations:**
- Age distribution by churn status
- Monthly charges vs. tenure scatter plot (colored by churn)
- Contract type vs. churn rate bar chart
- Correlation heatmap
- Multi-feature dashboard

---

### Part 4: Feature Engineering (20 points)

1. **Create New Features** (10 points)
   - Create at least 5 new meaningful features:
     * Average monthly spending (TotalCharges / Tenure)
     * Customer lifetime value estimation
     * Age groups (Young, Middle-aged, Senior)
     * Spending category (Low, Medium, High)
     * Engagement score (combine multiple features)

2. **Feature Transformation** (10 points)
   - Encode categorical variables (One-Hot or Label Encoding)
   - Normalize/standardize numerical features
   - Handle skewed distributions (log transform if needed)
   - Document all transformations

**Expected Output:**
```
New features created:
  - avg_monthly_spending
  - clv_estimate
  - age_group
  - spending_category
  - engagement_score

Encoded features:
  - contract_type_onehot (3 columns)
  - payment_method_onehot (4 columns)
  - gender_encoded (1 column)
```

---

### Part 5: Data Preparation for ML (10 points)

1. **Prepare Final Dataset** (5 points)
   - Select relevant features
   - Separate features (X) and target (y)
   - Ensure all values are numerical
   - Verify no missing values

2. **Data Split** (5 points)
   - Split into train (70%), validation (15%), and test (15%) sets
   - Ensure balanced split (check churn distribution in each set)
   - Save shapes and statistics of each split

**Expected Output:**
```
Final dataset:
  - Features (X): (2000, 25)
  - Target (y): (2000,)

Train set: (1400, 25) - Churn: 28.2%
Val set:   (300, 25)  - Churn: 26.7%
Test set:  (300, 25)  - Churn: 27.3%

All sets are balanced!
```

---

## 📥 Deliverables

Submit the following:

1. **Jupyter Notebook** (`module1_assignment.ipynb`)
   - All code with clear comments
   - Output cells showing results
   - Markdown cells explaining your approach

2. **Summary Report** (in notebook or separate PDF)
   - Key findings from EDA
   - Data cleaning decisions and rationale
   - Feature engineering choices
   - Challenges faced and how you solved them
   - 2-3 key insights about customer churn

3. **Visualizations**
   - At least 10 distinct plots
   - One comprehensive dashboard figure
   - All plots should be properly labeled

---

## 🏆 Evaluation Criteria

| Category | Points | Criteria |
|----------|--------|----------|
| Code Quality | 20 | Clean, commented, follows best practices |
| Data Cleaning | 20 | Proper handling of missing values, outliers |
| EDA & Visualization | 30 | Comprehensive, insightful, well-presented |
| Feature Engineering | 20 | Creative, meaningful, well-documented |
| Final Preparation | 10 | ML-ready, properly formatted |
| **Total** | **100** | |

**Bonus Points (up to 10):**
- Extra creative features (+3)
- Advanced visualizations (3D, interactive) (+3)
- Statistical tests (t-test, chi-square) (+4)

---

## 💡 Hints and Tips

### Data Generation Template:
```python
import numpy as np
import pandas as pd

np.random.seed(42)
n_samples = 2000

# Generate synthetic customer data
data = {
    'customer_id': range(1, n_samples + 1),
    'age': np.random.randint(18, 80, n_samples),
    'gender': np.random.choice(['Male', 'Female'], n_samples),
    'tenure_months': np.random.randint(0, 72, n_samples),
    'monthly_charges': np.random.uniform(20, 120, n_samples),
    # Add more features...
    'churn': np.random.choice(['Yes', 'No'], n_samples, p=[0.27, 0.73])
}

df = pd.DataFrame(data)
# Add missing values, correlations, etc.
```

### Useful Functions:
- `df.isnull().sum()` - Check missing values
- `df.describe()` - Statistical summary
- `df.corr()` - Correlation matrix
- `pd.get_dummies()` - One-hot encoding
- `StandardScaler()` - Normalize features
- `plt.subplots()` - Create multiple plots

### Common Pitfalls:
- ❌ Not checking for data leakage
- ❌ Forgetting to handle missing values in test set
- ❌ Not documenting feature engineering decisions
- ❌ Creating unbalanced train/test splits
- ❌ Not verifying data types before ML

---

## 🚀 Getting Started

```python
# Import required libraries
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.preprocessing import StandardScaler, LabelEncoder
from sklearn.model_selection import train_test_split

# Set random seed for reproducibility
np.random.seed(42)

# Set plotting style
plt.style.use('seaborn-v0_8')

print("Let's start the assignment!")
```

---

## 📚 Resources

- **NumPy Documentation**: https://numpy.org/doc/
- **Pandas Documentation**: https://pandas.pydata.org/docs/
- **Matplotlib Gallery**: https://matplotlib.org/stable/gallery/
- **Scikit-learn Preprocessing**: https://scikit-learn.org/stable/modules/preprocessing.html

---

## ❓ Questions?

If you get stuck:
1. Review the corresponding notebook (NumPy, Pandas, or Matplotlib)
2. Check the hints section above
3. Google the specific error message
4. Ask in the course forum

**Good luck! 🎉**

---

**Course:** Deep Learning & AI Fundamentals  
**Module 1:** Python for AI/ML  
**Assignment:** Customer Churn Prediction - Data Preparation  
**Due Date:** End of Week 2  
**Total Points:** 100 + 10 bonus
