# stroke-prediction-data-analysis
using python for data visualization and preprocessing

## Project Overview

This project focuses on Exploratory Data Analysis (EDA) and data preprocessing using the Stroke Prediction Dataset.

The main objective is to explore healthcare data, identify important patterns and relationships, handle missing values and class imbalance, and prepare a clean dataset for future machine learning applications in stroke prediction.

## Dataset

- **Dataset:** Stroke Prediction Dataset
- **Source:** Kaggle
- **Target Variable:** `stroke`
- **0:** No Stroke
- **1:** Stroke

The dataset contains demographic information and medical-related features such as age, hypertension, heart disease, average glucose level, BMI, and smoking status.

## Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn

## Project Workflow

### 1. Data Loading & Initial Inspection
- Imported the required Python libraries.
- Loaded the dataset using Pandas.
- Inspected the dataset using `head()`, `info()`, and `describe()`.

### 2. Exploratory Data Analysis (EDA)
- Analyzed stroke class distribution.
- Visualized categorical features using countplots.
- Explored numerical distributions using histograms and KDE plots.
- Created a correlation heatmap to examine relationships between numerical features.

### 3. Data Cleaning
- Handled missing BMI values using median imputation.
- Removed duplicate records.
- Removed the unnecessary ID column.
- Investigated glucose-level outliers using boxplots and the IQR method.

### 4. Feature Transformation
- Applied One-Hot Encoding to categorical variables.
- Converted categorical features into numerical representations.
- Reset the DataFrame index.

### 5. Data Splitting
- Separated features (X) and target (y).
- Split the dataset into 80% training and 20% testing sets.
- Used `random_state=42` and stratification to preserve class proportions.

### 6. Feature Scaling
- Applied StandardScaler to age, average glucose level, and BMI.
- Fitted the scaler on training data only.
- Transformed both training and testing data.

### 7. Handling Class Imbalance
- Identified the imbalance between stroke and non-stroke cases.
- Applied Random Oversampling to the training data.
- Balanced the training classes from 3,888 vs. 199 to 3,888 vs. 3,888.
- Kept the testing data unchanged to ensure fair evaluation.

## Key Findings

- The dataset contains a significant imbalance between stroke and non-stroke cases.
- Age, hypertension, heart disease, and glucose levels are important features to investigate in relation to stroke.
- BMI contains missing values that require preprocessing.
- Random Oversampling successfully balanced the training classes.

## Limitations

- Random Oversampling duplicates existing minority-class records and may increase the risk of overfitting.
- Correlation does not imply causation.
- The project focuses on data analysis and preprocessing rather than building a clinically validated diagnostic system.

## Conclusion

This project demonstrates the importance of data exploration, cleaning, visualization, and preprocessing in healthcare-related machine learning applications.

The final dataset has been prepared for future machine learning experiments aimed at predicting stroke risk.

## Disclaimer

This project is for educational and research purposes only. It is not intended to provide medical diagnoses or replace professional medical advice.

## Author

Computer and Data Science Graduate  
Artificial Intelligence

## License

This project is available for educational and learning purposes.
