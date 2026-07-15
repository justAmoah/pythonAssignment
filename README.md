🚢 Titanic Survival Analysis using Machine Learning

A comprehensive data analysis and machine learning project that explores the factors influencing passenger survival on the RMS Titanic. This project performs data cleaning, exploratory data analysis (EDA), statistical analysis, and predictive modeling using Logistic Regression.

---

📖 Project Overview

The sinking of the RMS Titanic remains one of history's most studied maritime disasters. Using the famous Titanic dataset from Kaggle, this project investigates the relationship between passenger characteristics and survival outcomes.

The project demonstrates a complete data science workflow, including:

- Data preprocessing
- Exploratory Data Analysis (EDA)
- Statistical analysis
- Data visualization
- Machine Learning model development
- Model evaluation
- Interpretation of results

---

🎯 Objectives

- Clean and preprocess the Titanic dataset.
- Explore passenger demographics and survival patterns.
- Perform descriptive and correlation analysis.
- Visualize important relationships within the data.
- Build a Logistic Regression model to predict passenger survival.
- Evaluate model performance using classification metrics.

---

📂 Dataset

**Dataset:** Titanic Training Dataset (`train.csv`)

- **Source:** Kaggle Titanic: Machine Learning from Disaster
- **Records:** 891 passengers
- **Features:** 12 variables

Key variables include:

- Passenger Class (Pclass)
- Name
- Sex
- Age
- Fare
- Number of siblings/spouses aboard (SibSp)
- Number of parents/children aboard (Parch)
- Cabin
- Embarked
- Survival (Target Variable)

---

🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

📊 Project Workflow

1. Data Cleaning

- Checked for duplicate records
- Handled missing values
- Filled missing Age values using the median
- Filled missing Fare values using the median
- Filled missing Embarked values using the mode
- Replaced missing Cabin values with `"Unknown"`

---

2. Exploratory Data Analysis (EDA)

Visualizations include:

- Passenger Age Distribution
- Passenger Class Distribution
- Age Distribution by Passenger Class
- Age vs Fare Scatter Plot
- Correlation Heatmap
- Pairplot of Numerical Variables

---

3. Statistical Analysis

Performed:

- Descriptive statistics
- Frequency distributions
- Pearson correlation analysis
- Identification of strongest positive and negative correlations

---

4. Machine Learning

A Logistic Regression classifier was trained using the following features:

- Passenger Class
- Sex
- Age
- SibSp
- Parch
- Fare
- Embarked

The dataset was split into:

- **80% Training**
- **20% Testing**

Evaluation metrics:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

---

📈 Results

Data Cleaning

- No duplicate records found
- Missing values successfully handled
- Dataset retained all 891 records

Key Insights

- Women had significantly higher survival rates.
- First-class passengers were more likely to survive.
- Higher ticket fares were associated with greater survival probability.
- Family relationships influenced survival outcomes.

Correlation Findings

Strongest Positive Correlation:

- **SibSp ↔ Parch**

Strongest Negative Correlation:

- **Pclass ↔ Fare**

---

🤖 Model Performance

| Metric | Score |
|---------|-------|
| Accuracy | **81%** |
| Precision (Non-Survivors) | 0.83 |
| Recall (Non-Survivors) | 0.86 |
| Precision (Survivors) | 0.79 |
| Recall (Survivors) | 0.74 |
| Weighted F1 Score | 0.81 |

The Logistic Regression model achieved approximately **81% prediction accuracy**, making it a solid baseline classification model.

---

📷 Visualizations

The project includes:

- Histogram of Passenger Ages
- Passenger Class Count Plot
- Age by Passenger Class Boxplot
- Age vs Fare Scatter Plot
- Correlation Heatmap
- Pairplot of Selected Features

---

📌 Limitations

- Large number of missing Cabin values.
- Median imputation may not fully capture age variations.
- Relatively small dataset.
- No advanced feature engineering.
- Only Logistic Regression was evaluated.

---

🚀 Future Improvements

- Engineer Family Size features.
- Extract passenger titles from names.
- Compare with Random Forest and Gradient Boosting models.
- Apply Cross Validation.
- Handle class imbalance using weighting techniques.
- Perform hyperparameter tuning.

---

📁 Project Structure
