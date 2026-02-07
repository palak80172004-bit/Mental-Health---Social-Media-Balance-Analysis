# Mental Health and Social Media Balance Analysis

## Abstract

This research study explores the relationship between social media usage patterns and mental well-being indicators using a structured survey-based dataset. Key mental health metrics such as sleep quality, stress level, happiness index, and lifestyle factors are analyzed through exploratory data analysis and predictive modeling. A Random Forest regression model is employed to predict the Happiness Index based on behavioral and health-related features. The study aims to identify meaningful correlations and provide data-driven insights into how digital habits influence mental health outcomes.

---

## 1. Introduction

The rapid growth of social media has significantly transformed communication, entertainment, and daily routines. While social platforms provide connectivity and information access, excessive usage has raised concerns regarding mental health, sleep quality, stress, and overall happiness.

This project investigates:

* Patterns in social media usage and lifestyle habits
* Relationships between screen time, sleep, stress, and happiness
* The feasibility of predicting happiness levels using machine learning

The analysis is implemented using Python with a reproducible and transparent workflow suitable for academic and portfolio presentation.

---

## 2. Dataset Description

The dataset *Mental_Health_and_Social_Media_Balance_Dataset.csv* contains individual-level survey data capturing demographic, behavioral, and psychological attributes.

### Key Features

* **Age**
* **Gender**
* **Daily Screen Time (hours)**
* **Sleep Quality (1–10)**
* **Stress Level (1–10)**
* **Days Without Social Media**
* **Exercise Frequency (per week)**
* **Happiness Index (1–10)** (Target Variable)

The dataset is tab-delimited and encoded using ASCII for compatibility.

---

## 3. Data Cleaning and Preprocessing

The preprocessing stage ensures data quality and consistency:

* Removal of leading/trailing whitespace in column names
* Conversion of numeric fields using type coercion
* Identification and handling of missing values
* Separation of numeric and categorical attributes

Any missing numeric values are handled using mean imputation to preserve dataset size for modeling.

---

## 4. Exploratory Data Analysis (EDA)

### 4.1 Correlation Analysis

A correlation heatmap is generated to examine linear relationships among numeric variables. Notable observations include:

* Negative correlation between stress level and happiness index
* Positive relationship between sleep quality and happiness
* Moderate associations between screen time and stress

### 4.2 Pairwise Relationships

Pair plots provide a multivariate view of feature interactions, revealing trends, clustering behavior, and potential non-linear relationships.

### 4.3 Distribution Analysis

Histograms with kernel density estimates are used to analyze distributions of:

* Daily screen time
* Sleep quality
* Stress levels
* Happiness index

These visualizations highlight central tendencies and variability within the population.

### 4.4 Categorical Feature Analysis

Count plots are used to study:

* Gender distribution
* Preferred social media platforms

A box plot further examines sleep quality variations across genders.

---

## 5. Predictive Modeling

### 5.1 Model Objective

The objective is to predict the **Happiness Index (1–10)** using behavioral and lifestyle features.

### 5.2 Feature Selection

The following numeric features are used as predictors:

* Age
* Daily Screen Time
* Sleep Quality
* Stress Level
* Days Without Social Media
* Exercise Frequency

Categorical variables and identifiers are excluded to maintain model simplicity.

### 5.3 Model Choice

A **Random Forest Regressor** is selected due to its:

* Ability to capture non-linear relationships
* Robustness to outliers
* Interpretability through ensemble learning

### 5.4 Training and Evaluation

* Train-test split: 80% training, 20% testing
* Evaluation metric: **R² Score**

The trained model achieves a satisfactory R² score, indicating that lifestyle and digital behavior variables explain a significant portion of the variance in happiness levels.

---

## 6. Results and Discussion

Key findings from the analysis include:

* Higher sleep quality is strongly associated with higher happiness levels
* Increased stress negatively impacts happiness
* Moderate screen time combined with regular exercise correlates with better mental well-being

The Random Forest model confirms that stress and sleep-related variables are among the most influential predictors of happiness.

---

## 7. Limitations

* The dataset is survey-based and may contain self-reporting bias
* Causal relationships cannot be established
* Categorical features were not encoded for modeling

Future studies could integrate longitudinal data, sentiment analysis, or deep learning approaches.

---

## 8. Conclusion

This project demonstrates how data science techniques can be applied to study mental health trends in the context of social media usage. Through EDA and machine learning, meaningful insights were derived regarding the balance between digital habits and psychological well-being. The results highlight the importance of sleep, stress management, and controlled screen time in maintaining happiness.

---

## 9. Reproducibility and Tools

* **Language:** Python
* **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn
* **Model:** Random Forest Regressor

All experiments are reproducible, and the complete source code and dataset are available in this GitHub repository.

---

## 10. Future Work

* Encoding categorical features for enhanced modeling
* Feature importance visualization
* Comparison with linear and deep learning models
* Deployment as a mental health analytics dashboard
