# Titanic Survival Prediction using KNN

A machine learning classification project that predicts whether a passenger survived the Titanic disaster using the **K-Nearest Neighbors (KNN)** algorithm.

This project follows a complete classification workflow, including data preprocessing, feature preparation, feature scaling, KNN model implementation, prediction, and classification model evaluation.

## Project Overview

The Titanic dataset is used to predict passenger survival.

The target variable is:

* `0` → Did not survive
* `1` → Survived

The project focuses on implementing **K-Nearest Neighbors (KNN)** and applying **feature scaling** before training the model.

## Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

## Machine Learning Workflow

1. Load the Titanic dataset
2. Explore the dataset
3. Clean and preprocess the data
4. Handle missing values
5. Encode categorical features
6. Separate features and target
7. Split the dataset into training and testing sets
8. Apply feature scaling
9. Implement the KNN classifier
10. Make predictions
11. Evaluate the model using classification metrics

## Feature Scaling

Feature scaling is applied before implementing KNN.

This is important for KNN because the algorithm calculates distances between data points. Features with larger numerical ranges can otherwise have a greater influence on the distance calculation.

The scaled features are then used to train the KNN model.

## K-Nearest Neighbors

The project uses the **K-Nearest Neighbors (KNN)** classification algorithm.

KNN predicts the class of a data point based on the classes of its nearest neighboring data points.

The model is trained using the scaled training data and then used to predict survival on the test data.

## Model Performance

The KNN model achieved approximately **79% accuracy** on the test dataset.

### Classification Report

```text
              precision    recall  f1-score   support

           0       0.82      0.84      0.83       106
           1       0.75      0.72      0.74        72

    accuracy                           0.79       178
   macro avg       0.79      0.78      0.78       178
weighted avg       0.79      0.79      0.79       178
```

### Performance Summary

| Metric              |    Score |
| ------------------- | -------: |
| Accuracy            | **0.79** |
| Precision — Class 0 |     0.82 |
| Recall — Class 0    |     0.84 |
| F1-Score — Class 0  |     0.83 |
| Precision — Class 1 |     0.75 |
| Recall — Class 1    |     0.72 |
| F1-Score — Class 1  |     0.74 |

The evaluation was performed on **178 test samples**.

## Project Structure

```text
titanic-survival-prediction-knn/
│
├── titanic_survival_prediction_knn.ipynb
├── README.md
└── requirements.txt
```

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/MD-ANIKS/titanic-survival-prediction-knn.git
```

### 2. Navigate to the project

```bash
cd titanic-survival-prediction-knn
```

### 3. Install dependencies


### 4. Open the Jupyter Notebook

```bash
jupyter notebook
```

Then open:

```text
titanic_survival_prediction_knn.ipynb
```

##  Outcomes

Through this project:

* Data preprocessing
* Handling missing values
* Feature preparation
* Categorical feature encoding
* Train-test splitting
* Feature scaling
* K-Nearest Neighbors classification
* Making predictions
* Classification reports
* Precision
* Recall
* F1-score
* Model accuracy evaluation

##  Future Improvements

* Experiment with different `K` values
* Compare KNN with Logistic Regression
* Use cross-validation to find the optimal `K`
* Tune KNN hyperparameters
* Compare multiple classification algorithms
* Analyze the effect of different feature combinations

---

**Machine Learning Project | KNN Classification**
