## Machine Learning Workflow Assignment

### Task 1

**Label Column:**  
The label column is `repeat_purchase_flag` because it represents the target variable we are trying to predict—whether a customer will make a repeat purchase within 30 days.

**Data Leakage Column:**  
The column `discount_used_on_repeat_order` would introduce data leakage because it contains information about the repeat purchase itself, which would not be available at the time of prediction.

---

### Task 2

**1. Exploratory Data Analysis (EDA):**  
EDA should be performed first to understand the data distribution, detect missing values, identify outliers, and uncover relationships between variables. This step helps in making informed decisions before model building.

**2. Data Preprocessing and Feature Engineering:**  
Before training a model, the data should be cleaned and transformed. This includes handling missing values, scaling features, and selecting relevant variables. Proper preprocessing improves model performance and prevents errors during training.
