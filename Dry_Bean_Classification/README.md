# Dry Bean Classification

A multi-class machine learning project that predicts the variety of a dry bean using numerical measurements describing its shape and size.

## Project Overview

The project explores and compares five classification algorithms on the Dry Bean dataset. It includes data inspection, exploratory data analysis, preprocessing, model training, evaluation, cross-validation, and a learning curve.

## Dataset

The dataset contains **13,611 rows**, **16 numerical input features**, and one target column (`Class`) representing seven dry bean varieties.

The data preparation section:
- Checks for missing values.
- Identifies and removes duplicate rows (68 duplicates).
- Leaves **13,543 records** for model development.
- Uses a stratified 80/20 train-test split to preserve class proportions.

### Target classes

- BARBUNYA
- BOMBAY
- CALI
- DERMASON
- HOROZ
- SEKER
- SIRA

## Workflow

1. **Data loading and inspection** – inspect rows, columns, data types, and descriptive statistics.
2. **Data quality** – check missing values and remove duplicate records.
3. **Exploratory Data Analysis** – visualize class distribution, selected feature distributions, and feature correlations.
4. **Preprocessing** – separate features and target, split the data, and scale features where appropriate.
5. **Model training** – train and evaluate five classifiers.
6. **Model comparison** – compare accuracy, macro precision, macro recall, and macro F1-score.
7. **Further evaluation** – plot confusion matrices, perform stratified cross-validation, and visualize the KNN learning curve.

## Machine Learning Models

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Gaussian Naive Bayes
- Support Vector Machine (SVM) with an RBF kernel

For KNN, the number of neighbors is selected using cross-validation on the training set. Scaling is performed inside pipelines during cross-validation to avoid data leakage.

## Test-Set Results

The following metrics are from the notebook's 20% held-out test set. Precision, recall, and F1-score are macro averages.

| Model | Accuracy | Macro Precision | Macro Recall | Macro F1-score |
|---|---:|---:|---:|---:|
| Support Vector Machine (SVM) | 0.9210 | 0.9342 | 0.9317 | 0.9328 |
| Logistic Regression | 0.9192 | 0.9307 | 0.9300 | 0.9302 |
| K-Nearest Neighbors (KNN) | 0.9129 | 0.9273 | 0.9236 | 0.9251 |
| Decision Tree | 0.8996 | 0.9128 | 0.9135 | 0.9129 |
| Gaussian Naive Bayes | 0.8970 | 0.9081 | 0.9082 | 0.9072 |

**Best test accuracy:** SVM, with approximately **92.10%**.

## Technologies and Libraries

- Python
- Jupyter Notebook
- pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-learn
- openpyxl

## How to Run

1. Clone or download this repository.
2. Make sure Python is installed.
3. Install the required libraries:

   ```bash
   pip install -r requirements.txt
   ```

4. Open `Dry_Bean_Classification.ipynb` in Jupyter Notebook or JupyterLab.
5. Run the notebook cells from top to bottom.

Keep `Dry_Bean_Dataset.xlsx` in the same folder as the notebook.

## Repository Structure

```text
Dry-Bean-Classification/
├── Dry_Bean_Classification.ipynb
├── Dry_Bean_Dataset.xlsx
├── README.md
├── requirements.txt
└── .gitignore
```

## Notes

- The notebook uses `random_state=42` for reproducible train-test splitting and cross-validation.
- The reported test metrics are based on the notebook's existing run. Re-running with different library versions may cause small numerical differences.
