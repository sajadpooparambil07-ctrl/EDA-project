# Healthy Diet & Calorie Intake Analysis

## Project Overview

This project performs a complete Exploratory Data Analysis (EDA), Feature Engineering, and Statistical Validation on a Healthy Diet & Calorie Intake dataset.

The objective is to understand how dietary habits, calorie consumption, BMI, activity levels, and nutritional intake influence overall health status.

---

## Project Workflow

### Day 01 – Exploratory Data Analysis (EDA Foundations)

- Dataset Understanding
- Data Exploration
- Descriptive Statistics
- Variable Identification
- Initial Observations

### Day 02 – Data Cleaning & Preprocessing

- Standardized text columns
- Checked duplicate records
- Handled missing values
- Validated data types
- Detected and handled outliers
- Saved cleaned dataset

Output:
- `cleaned_day2.csv`

### Day 03 – Exploratory Data Analysis

#### Univariate Analysis

- Age Distribution
- BMI Distribution
- Diet Type Distribution
- Health Status Distribution
- Activity Level Distribution
- Average Nutritional Intake

#### Bivariate Analysis

- Health Status vs Daily Calorie Consumed
- BMI vs Health Status & Gender
- Activity Level vs Daily Calorie Consumed
- BMI Distribution by Health Status

#### Segment Analysis

- Average BMI by Age Group
- Health Status Distribution by Diet Type

Output:
- `cleaned_day3.csv`

### Day 04 – Feature Engineering & Statistical Validation

#### Feature Engineering

Created new variables:

- Calorie_Balance
- Is_Overeating
- BMI_Category
- High_Protein_Diet
- Active_Lifestyle

#### Statistical Validation

##### T-Test

Health Status vs Daily Calorie Consumption

Result:
- Significant Difference Found

##### Chi-Square Test

Diet Type vs Health Status

Result:
- No Significant Relationship Found

##### ANOVA

Diet Type vs Daily Calorie Consumption

Result:
- No Significant Difference Found

Output:
- `cleaned_day4.csv`

---

## Key Findings

- Daily calorie consumption significantly impacts health status.
- Obese individuals consume considerably more calories than Healthy individuals.
- Diet type alone does not significantly influence health status.
- Calorie consumption remains similar across different diet groups.
- Lifestyle factors and calorie balance are stronger predictors of health outcomes.

---

## Strategic Insights

### Calorie Consumption Drives Health Outcomes

Higher calorie intake is strongly associated with obesity and higher BMI levels.

### Diet Labels Alone Are Not Enough

Health outcomes depend more on calorie balance and lifestyle than on diet categories.

### Active Lifestyle Matters

Physical activity plays a critical role in maintaining healthy body weight and overall well-being.

### Personalized Nutrition Is Important

Individuals benefit more from tailored nutrition plans than one-size-fits-all dietary approaches.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook

---

## Project Structure

```text
Healthy-Diet-Analysis/
│
├── data/
│   ├── healthy_diet_calorie_intake.csv
│   ├── cleaned_day2.csv
│   ├── cleaned_day3.csv
│   └── cleaned_day4.csv
│
├── figures/
│   ├── age_distribution.png
│   ├── bmi_distribution.png
│   ├── health_status_distribution.png
│   ├── activity_level_distribution.png
│   └── ...
│
├── notebooks/
│   ├── Day01_EDA_Foundations.ipynb
│   ├── Day02_Data_Cleaning.ipynb
│   ├── Day03_EDA.ipynb
│   └── Day04_Statistical_Validation.ipynb
│
└── README.md
```

---

## Conclusion

The analysis demonstrates that calorie management and lifestyle behaviors are more influential on health outcomes than diet type alone. Statistical testing confirms that calorie consumption is a key factor associated with health status, highlighting the importance of balanced nutrition, physical activity, and personalized health strategies.

---

### Author

**Sajad P**
Data Analytics Portfolio Project
