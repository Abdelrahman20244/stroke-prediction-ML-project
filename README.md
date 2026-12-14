# Stroke Prediction Using Machine Learning

A beginner-friendly healthcare data-science project exploring the Stroke Prediction Dataset through exploratory data analysis, data preprocessing, class-imbalance handling, and baseline machine-learning model evaluation.

> **Disclaimer:** This project is for educational purposes only. It is not a medical diagnostic tool and must not be used to make medical decisions.

## Project Overview

The objective is to explore patterns in a public stroke dataset and build baseline models to classify the target variable `stroke`:

- `0` — No stroke recorded
- `1` — Stroke recorded

The project demonstrates a typical machine-learning workflow, from initial data inspection to model evaluation and recommendations.

## Objectives

- Inspect the dataset and identify missing values and class imbalance.
- Explore target distribution and selected demographic/health-related features.
- Clean and prepare the data for modelling.
- Encode categorical variables using one-hot encoding.
- Scale selected numerical features.
- Apply random oversampling to the training data only.
- Train and compare baseline machine-learning approaches.
- Interpret results using multiple evaluation metrics.

## Dataset

**Dataset:** Stroke Prediction Dataset (Kaggle)  
**Target column:** `stroke`

The notebook expects the CSV file at:

```text
data/healthcare-dataset-stroke-data.csv
```

If the dataset's license or Kaggle terms do not permit redistribution, do not upload the CSV. Download it from its original Kaggle page and place it in the `data/` folder locally. Add the exact source URL to this README after confirming the dataset page you used.

## Repository Structure

```text
stroke-prediction-ml-project/
├── dataset/
│   └── healthcare-dataset-stroke-data.csv
├── notebook/
│   └── stroke-prediction-ml-project-professional.ipynb
├── images /
│   └── ....
├── README.md
├── requirements.txt
└── .gitignore
```

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn
- Jupyter Notebook

## Workflow

1. **Data loading and inspection** — inspect sample rows, data types, and summary statistics.
2. **Exploratory data analysis** — visualize the target distribution, selected categorical variables, numerical distributions, and correlations.
3. **Data cleaning** — inspect missing values and duplicates, remove the identifier, and review glucose-level outliers.
4. **Train-test split** — create stratified training and test sets.
5. **Categorical encoding** — apply one-hot encoding to nominal features.
6. **Feature scaling** — standardize selected numerical columns.
7. **Class imbalance handling** — apply RandomOverSampler to training data only.
8. **Model training** — train Logistic Regression, KNN, and an educational Linear Regression baseline.
9. **Evaluation** — compare accuracy, precision, recall, F1-score, ROC-AUC, and confusion matrices.
10. **Recommendations** — outline additional models and validation improvements.

## Baseline Model Results

The notebook's saved evaluation results are:

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 73.58% | 13.33% | 80.00% | 22.86% | 83.83% |
| Linear Regression* | 72.21% | 12.97% | 82.00% | 22.40% | 84.06% |
| KNN | 85.81% | 10.08% | 24.00% | 14.20% | 59.98% |

*Linear Regression is designed for continuous-value prediction, not binary classification. It is included only as an educational comparison and should not be considered a proper classifier.*

Among the two proper classifiers evaluated, Logistic Regression is the stronger initial baseline by recall, F1-score, and ROC-AUC. KNN has higher accuracy but much lower recall. Logistic Regression's low precision indicates that many predicted positive cases are false positives.

Accuracy alone is not sufficient for an imbalanced classification problem. These results are specific to this dataset and split and do not establish clinical performance.

## Machine-Learning Models: Overview

The notebook implements Logistic Regression and KNN as classifiers, and includes Linear Regression only as an educational baseline.

Additional algorithms worth testing in future work:

| Model | Overview |
|---|---|
| Decision Tree | Learns interpretable decision rules and can capture non-linear patterns. |
| Random Forest | Combines multiple decision trees to improve generalization. |
| Support Vector Machine (SVM) | Learns a decision boundary; feature scaling and tuning are important. |
| Gaussian Naive Bayes | Fast probabilistic baseline based on a feature-independence assumption. |
| Gradient Boosting | Builds an ensemble of trees sequentially. |
| XGBoost / LightGBM / CatBoost | Optimized gradient-boosting methods commonly used for structured data. |

These are recommendations for future experiments, not results already produced by this project.

## Installation and Usage

1. Clone or download this repository.
2. Create and activate a virtual environment (recommended).
3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Put the dataset CSV in the `data/` directory, if permitted by its license.
5. Launch Jupyter:

```bash
jupyter notebook
```

6. Open the notebook inside `notebooks/` and run the cells in order.

## Important Methodological Notes

- Random oversampling is applied to the training set only; the test set remains untouched.
- The original notebook fills missing BMI values before splitting. This can cause data leakage because the median uses information from the full dataset. A future revision should fit the imputer on training data only, ideally inside a preprocessing pipeline.
- The notebook's model comparison includes Linear Regression for educational continuity, but binary classification should be compared using classification algorithms.
- Threshold tuning and model selection should use validation data or cross-validation, not the final test set.
- Correlation and descriptive plots show associations, not causation.

## Future Improvements

- Add Decision Tree, Random Forest, SVM, and Gradient Boosting models.
- Use cross-validation and hyperparameter tuning.
- Build a leakage-safe preprocessing and resampling pipeline.
- Compare precision-recall curves and inspect confusion matrices.
- Evaluate probability calibration and threshold trade-offs.
- Document dataset limitations and external validation requirements.

## Author

**Abdelrhman Ahmed Fathy**  
Computer and Data Science Graduate — Artificial Intelligence

 GitHub profile " https://github.com/Abdelrahman20244 "
