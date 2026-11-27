# Bank Marketing Classification

## a. Problem Statement

The objective of this project is to predict whether a
customer will subscribe to a bank term deposit using
five machine learning classification models and
compare their performance using six evaluation metrics.

## b. Dataset Description

- Dataset: Bank Marketing Dataset
- Source: UCI Machine Learning Repository
- Total instances: 4521
- Input features: 16
- Numerical features: 7
- Categorical features: 9
- Target variable: y
- Classification type: Binary Classification

Dataset source:
https://archive.ics.uci.edu/dataset/222/bank+marketing

### Reason for Dataset Selection

The dataset satisfies the minimum instance and feature
requirements. It contains numerical and categorical
features, unknown values and class imbalance, making
it suitable for comparing classification algorithms.

### Class Distribution

| Class | Count | Percentage |
|---|---:|---:|
| No | 4000 | 88.48% |
| Yes | 521 | 11.52% |

### Data Preprocessing

- Explicit missing values: 0
- Duplicate records: 0
- Unknown values retained as separate categories.
- Numerical missing value handling: Median imputation.
- Categorical missing value handling: Constant imputation.
- Categorical encoding: One-Hot Encoding.
- Numerical scaling: StandardScaler.
- Target encoding: No = 0, Yes = 1.
- Train-test split: 80:20.
- Training instances: 3616.
- Testing instances: 905.
- Random seed: 42.
- Stratified sampling used to maintain class distribution.
- Preprocessing fitted exclusively on training data.

## c. GitHub Repository Link

https://github.com/Shambhavi-Vashisth/Bank-Marketing-ML-Classification

## d. Models Used

### Model Configurations

| Model | Configuration |
|---|---|
| Logistic Regression | max_iter=1000, random_state=42 |
| Decision Tree | criterion=gini, random_state=42 |
| KNN | n_neighbors=5, metric=euclidean |
| Gaussian Naive Bayes | Default parameters |
| Random Forest | n_estimators=100, criterion=gini, random_state=42 |

### Evaluation Metrics Comparison

| ML Model Name | Accuracy | AUC | Precision | Recall | F1 | MCC |
|---|---:|---:|---:|---:|---:|---:|
| Logistic Regression | 0.8928 | 0.8913 | 0.5636 | 0.2981 | 0.3899 | 0.3579 |
| Decision Tree | 0.8586 | 0.6942 | 0.4032 | 0.4808 | 0.4386 | 0.3602 |
| KNN | 0.8840 | 0.7692 | 0.4872 | 0.1827 | 0.2657 | 0.2477 |
| Naive Bayes | 0.8210 | 0.7881 | 0.3092 | 0.4519 | 0.3672 | 0.2737 |
| Random Forest (Ensemble) | 0.8895 | 0.8940 | 0.5417 | 0.2500 | 0.3421 | 0.3167 |

### Graphical Representation

#### Consolidated Model Comparison

![Model Comparison](model_comparison.png)

#### Individual Evaluation Metrics

![Individual Metrics](individual_metrics.png)

### Model Performance Observations

| ML Model Name | Observation about model performance |
|---|---|
| Logistic Regression | Highest accuracy and precision with strong AUC, but relatively low recall. |
| Decision Tree | Highest recall, F1 score and MCC, indicating better minority-class detection. |
| KNN | Lowest recall, F1 score and MCC, indicating difficulty in identifying subscribers. |
| Naive Bayes | Second-highest recall but lowest accuracy and precision. |
| Random Forest | Highest AUC and second-highest accuracy, but relatively low recall. |

### Overall Winner

Decision Tree is selected as the overall winner for
this experiment because it achieved the highest
recall, F1 score and MCC.

Since the dataset is imbalanced, accuracy alone is
not sufficient to determine the best-performing model.
Decision Tree is preferred when minority-class
detection is the primary objective.

### Limitations

The models use baseline configurations without
hyperparameter tuning or class rebalancing.
The duration feature is retained, so predictions
use information available after the marketing call.

## Execution Instructions

1. Download or clone the GitHub repository.
2. Install the required dependencies using:

   pip install -r requirements.txt

3. Open model/Bank_Marketing_Classification.ipynb
   in Jupyter Notebook.
4. Execute all cells sequentially.
5. Review the evaluation metrics and generated graphs.
