# Decision Trees and Random Forests - Heart Disease Prediction

This project applies Decision Tree and Random Forest classifiers to predict heart disease using the `heart_disease.csv` dataset.

## What Was Done

### 1. Data Exploration

- Loaded and inspected the heart-disease dataset.
- Checked data types, missing values, summary statistics, and duplicate records.
- Added descriptive column names for clearer analysis.
- Exported the renamed dataset to `datasets/heart_diseases.xlsx`.
- Created histograms, box plots, and a correlation heatmap.

### 2. Data Preparation

- Removed 723 duplicate records to prevent data leakage.
- Prepared 302 unique patient records for modeling.
- Separated the `Heart Disease` target column from the feature columns.
- Split the data into an 80% training set and 20% test set using stratification.

### 3. Decision Tree

- Trained a baseline Decision Tree classifier.
- Tuned the maximum depth, minimum leaf size, and pruning parameter using GridSearchCV.
- Visualized the tuned Decision Tree and saved it as `tuned_decision_tree.png`.
- Compared training and test accuracy to identify overfitting.
- Tested tree depths from 1 to 15 and saved the result as `decision_tree_depth_analysis.png`.

### 4. Random Forest

- Trained and tuned a Random Forest classifier.
- Compared Random Forest and Decision Tree accuracy, precision, recall, F1-score, and ROC-AUC.
- Created confusion matrices for both models.
- Saved the comparison as `model_confusion_matrices.png`.

### 5. Feature Importance

- Extracted feature-importance values from the tuned Random Forest.
- Identified the features that contribute most to the predictions.
- Saved the chart as `random_forest_feature_importance.png`.

### 6. Cross-Validation

- Used five-fold stratified cross-validation for both models.
- Recorded mean accuracy and standard deviation.
- Compared the models using `cross_validation_comparison.png`.

## Results

| Model | Hold-out Test Accuracy | 5-Fold CV Mean Accuracy |
|---|---:|---:|
| Tuned Decision Tree | 72.13% | 78.13% |
| Tuned Random Forest | 76.71% | 81.48% |

The Random Forest performed better in cross-validation and was the stronger model.

The strongest feature was **Chest Pain Type**, followed by **Maximum Heart Rate**, **Number of Major Vessels**, and **Thalassemia Test Results**.

## Key Files

- `main.ipynb` - Complete analysis and model implementation
- `heart_disease.csv` - Original dataset
- `tuned_decision_tree.png` - Decision Tree visualization
- `decision_tree_depth_analysis.png` - Overfitting and depth analysis
- `model_confusion_matrices.png` - Model performance comparison
- `random_forest_feature_importance.png` - Feature-importance chart
- `cross_validation_comparison.png` - Cross-validation comparison

## How to Run

1. Open `main.ipynb` in Jupyter Notebook or VS Code.
2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl graphviz nbformat nbconvert
```

3. Run all notebook cells from top to bottom.
