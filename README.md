# Titanic Survival Analysis

## Overview

This project analyzes the famous Titanic dataset to identify the main factors associated with passenger survival. The analysis combines data cleaning, exploratory data analysis (EDA), feature engineering, visualization, and machine learning techniques to uncover demographic and socioeconomic patterns among passengers.

The project also includes a predictive model using a Random Forest Classifier to evaluate the importance of different survival-related variables.

---

## Objectives

- Analyze the main factors influencing passenger survival.
- Explore demographic and socioeconomic survival patterns.
- Perform data cleaning and preprocessing.
- Apply feature engineering techniques.
- Build a machine learning model to predict survival outcomes.
- Identify the most important predictive variables.

---

## Dataset Information

The dataset contains passenger information such as:

- Passenger Class
- Gender
- Age
- Fare
- Cabin Information
- Embarkation Port
- Family Relationships
- Ticket Information

Total Records: **891 passengers**

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## Project Structure

```bash
Titanic-Survival-Analysis/
│
├── Titanic_Analysis.ipynb
├── Titanic-Dataset.csv
├── README.md
└── images/
```

---

## Data Cleaning

The following preprocessing steps were applied:

- Standardized column names
- Cleaned categorical variables
- Checked duplicate records
- Handled missing values
- Imputed missing ages using median values
- Filled missing embarkation ports using mode values

---

## Feature Engineering

Several new variables were created to improve analysis quality:

- `HAS_CABIN`
- `CABIN_LETTER`
- `LAST_NAME`

Categorical variables were transformed using one-hot encoding for machine learning compatibility.

---

## Exploratory Data Analysis

The analysis explored:

- Survival distribution
- Survival by gender
- Survival by passenger class
- Age distribution
- Fare distribution
- Correlation heatmap
- Survival by sex and class combination
- Feature importance analysis

---

## Key Business Insights

- Gender was the strongest factor influencing survival outcomes.
- Female passengers showed significantly higher survival rates compared to male passengers.
- First-class passengers had much better survival probabilities than third-class passengers.
- Fare positively correlated with survival likelihood.
- Cabin availability was associated with higher survival chances.
- Socioeconomic status strongly influenced evacuation outcomes.
- The Random Forest model achieved approximately 80% accuracy.

---

## Machine Learning Model

### Model Used

- Random Forest Classifier

### Model Performance

| Metric | Value |
|---|---|
| Accuracy | ~80% |

### Most Important Features

- Sex
- Age
- Fare
- Passenger Class
- Cabin Availability

---

## Example Prediction

The project includes simulated passenger predictions using the trained model.

| Passenger Profile | Prediction | Survival Probability |
|---|---|---|
| First-class young female | Survived | 98% |
| Third-class older male | Did Not Survive | 6% |

---

## Conclusion

This project demonstrates how exploratory data analysis and machine learning techniques can uncover historical, demographic, and socioeconomic patterns from real-world datasets.

The results confirmed that gender, socioeconomic status, passenger class, and fare played critical roles in survival outcomes aboard the Titanic.

The project also highlights the importance of feature engineering and data preprocessing when building predictive models.

---

## Author

José Alejandro Gutiérrez Ruiz

- GitHub: https://github.com/alejandrogruiz10-ppg
- LinkedIn: https://linkedin.com/in/jose-alejandro-gutierrez
