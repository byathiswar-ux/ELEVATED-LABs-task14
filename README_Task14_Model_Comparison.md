# AI & ML Internship - Task 14

## Model Comparison & Best Model Selection

###  Objective

The goal of this task is to compare multiple machine learning models and
select the best performing model based on evaluation metrics and
generalization ability.

------------------------------------------------------------------------

##  Dataset Used

Breast Cancer Dataset (from Scikit-learn)

-   Total Samples: 569
-   Features: 30
-   Target: Malignant (0) / Benign (1)

------------------------------------------------------------------------

##  Tools & Libraries Used

-   Python
-   Pandas
-   NumPy
-   Matplotlib
-   Scikit-learn
-   Joblib

------------------------------------------------------------------------

##  Steps Performed

1.  Loaded the Breast Cancer dataset.
2.  Split the dataset into training (80%) and testing (20%) sets.
3.  Applied feature scaling using StandardScaler.
4.  Trained the following models:
    -   Logistic Regression
    -   Decision Tree
    -   Random Forest
    -   Support Vector Machine (SVM)
5.  Evaluated models using:
    -   Accuracy
    -   Precision
    -   Recall
    -   F1-Score
6.  Created a comparison table using Pandas.
7.  Plotted a bar chart comparing all models.
8.  Compared Train vs Test scores to detect overfitting.
9.  Selected the best performing model and saved it as `best_model.pkl`.

------------------------------------------------------------------------

##  Model Evaluation Metrics

  Metric      Purpose
  ----------- ------------------------------------
  Accuracy    Overall correctness of model
  Precision   Correct positive predictions
  Recall      Ability to detect positives
  F1-Score    Balance between Precision & Recall

------------------------------------------------------------------------

##  Overfitting Detection

Overfitting is detected by comparing training and testing scores.

-   If Train Score \>\> Test Score → Overfitting
-   If Train Score ≈ Test Score → Good Generalization

------------------------------------------------------------------------

##  Best Model Selection

The best model is selected based on:

-   Highest F1-Score
-   Balanced Precision & Recall
-   Minimal difference between Train and Test scores
-   Business requirement

## Output
<img width="1009" height="383" alt="Image" src="https://github.com/user-attachments/assets/d4eda202-834f-4723-b2d8-9c93e8c0d950" />
<img width="780" height="653" alt="Image" src="https://github.com/user-attachments/assets/b836a2eb-e4e3-4f09-9f82-b178b6c945d5" />
