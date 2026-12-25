# 🌱 Dry Bean Classification

A Machine Learning classification project that predicts dry bean varieties based on their physical characteristics using multiple classification algorithms.

## 📌 Project Overview

The goal of this project is to classify dry beans into seven different varieties using numerical features extracted from images of dry beans.

Five machine learning algorithms were implemented, evaluated, and compared to identify the best-performing model.

## 📊 Dataset

The dataset contains 13,611 instances and 16 numerical features describing the physical characteristics of dry beans.

After removing duplicate records, the dataset contains **13,543 instances**.

**Target Variable:** `Class`

The seven bean varieties are:

- BARBUNYA
- BOMBAY
- CALI
- DERMASON
- HOROZ
- SEKER
- SIRA

## ⚙️ Project Workflow

### 1. Exploratory Data Analysis (EDA)
- Dataset overview and statistical analysis.
- Checking missing values and duplicate records.
- Analyzing class distribution.
- Visualizing feature distributions.
- Correlation heatmap.

### 2. Data Preprocessing
- Separating features and target variable.
- Removing duplicate records.
- Splitting data into training and testing sets (80/20).
- Applying StandardScaler.
- Using stratified splitting to preserve class distribution.

### 3. Machine Learning Models

Five classification algorithms were implemented:

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Decision Tree
4. Gaussian Naive Bayes
5. Support Vector Machine (SVM)

For KNN, the best value of K was selected using Cross Validation.

### 4. Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report
- Stratified 5-Fold Cross Validation
- Learning Curve

## 📈 Model Performance

The following table shows the test-set performance of the five classification models.

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| SVM | 92.10% | 93.42% | 93.17% | 93.28% |
| Logistic Regression | 91.92% | 93.07% | 93.00% | 93.02% |
| KNN | 91.29% | 92.73% | 92.36% | 92.51% |
| Decision Tree | 89.96% | 91.28% | 91.35% | 91.29% |
| Gaussian Naive Bayes | 89.70% | 90.81% | 90.82% | 90.72% |

*Precision, Recall, and F1-Score are calculated using macro averaging.*

### 🏆 Best Model

**Support Vector Machine (SVM)** achieved the highest test accuracy of **92.10%**, making it the best-performing model among the five evaluated algorithms.

## 🛠️ Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 📁 Project Structure

```text
Dry-Bean-Classification/
│
├── README.md
│
└── Dry_Bean_Classification/
    │
    ├── Dry_Bean_Dataset.xlsx
    ├── Dry_Bean_V3.ipynb
    ├── requirements.txt
    └── Bean model explorer.html
```

## 🚀 How to Run

1. Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
```

2. Navigate to the project folder:

```bash
cd Dry-Bean-Classification/Dry_Bean_Classification
```

3. Install the required libraries:

```bash
pip install -r requirements.txt
```

4. Open the Jupyter Notebook:

```bash
jupyter notebook Dry_Bean_V3.ipynb
```

5. Run the notebook cells to explore the dataset, train the models, and evaluate their performance.

---

**Project Type:** Machine Learning – Multi-Class Classification
